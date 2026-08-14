# IKB42603 Cloud Computing Security Essentials

## Lab 2 - Secure Isolation & Multi-Tenancy

**Student ID:** 52215124778  
**Environment:** Kali Linux, Docker Engine, kind, kubectl, and Calico

---

## Objective

This lab demonstrates secure multi-tenancy using Docker and Kubernetes. It covers compute isolation with namespaces and resource quotas, network isolation with Calico-enforced NetworkPolicy, storage and secret isolation with RBAC, and data remanence with secure deletion.

---

## Cluster Setup

A kind cluster named `ccse-lab2` was created with the default CNI disabled. Calico was installed because the default kind network does not enforce Kubernetes NetworkPolicy rules.

```bash
cat <<EOF | kind create cluster --name ccse-lab2 --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
   disableDefaultCNI: true
   podSubnet: 192.168.0.0/16
EOF

kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
kubectl -n kube-system rollout status daemonset/calico-node --timeout=180s
```

The final Calico verification result was:

```text
daemon set "calico-node" successfully rolled out
```

---

## Task 1 - Two Tenants on One Cluster

Two tenants were modelled as separate Kubernetes namespaces. Each tenant received an independent Nginx Deployment and ClusterIP Service.

```bash
kubectl create namespace tenant-a
kubectl create namespace tenant-b

kubectl -n tenant-a create deployment web --image=nginx
kubectl -n tenant-b create deployment web --image=nginx

kubectl -n tenant-a expose deployment web --port=80
kubectl -n tenant-b expose deployment web --port=80

kubectl get pods,svc -n tenant-a
kubectl get pods,svc -n tenant-b
```

Both namespaces had a running web pod and a separate `web` ClusterIP service.

![Task 1 - Pods and services for Tenant A and Tenant B](<Task1_ Pods and services for Tenant A and Tenant B.jpeg>)

**Result:** Namespaces separated the tenants' Kubernetes resources while both tenants shared one cluster.

---

## Task 2 - Default-Open Risk

The Tenant B Service ClusterIP was obtained and a temporary probe pod was launched from Tenant A.

```bash
kubectl get svc web -n tenant-b -o jsonpath='{.spec.clusterIP}'; echo

kubectl -n tenant-a run probe --rm -it --image=curlimages/curl --restart=Never \
  -- curl -s -m 5 http://10.96.235.237 -o /dev/null -w 'HTTP %{http_code}\n'
```

The probe returned:

```text
HTTP 200
```

![Task 2 - Default-open cross-tenant probe](<Task2_ Default-open cross-tenant probe from Tenant A to Tenant B (HTTP 200).jpeg>)

**Result:** The Tenant A pod reached Tenant B's service. Kubernetes namespaces do not automatically block network communication; this is a multi-tenancy risk because it permits cross-tenant access and possible lateral movement.

---

## Task 3 - Resource Quota

A ResourceQuota was applied to limit Tenant A's consumption of shared resources.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-a-quota
  namespace: tenant-a
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 512Mi
    pods: "5"
EOF

kubectl describe resourcequota tenant-a-quota -n tenant-a
```

The quota limits Tenant A to one total requested CPU core, 512 MiB of total requested memory, and five pods. It mitigates the noisy-neighbour risk by preventing one tenant from exhausting shared capacity.

![Task 3 - ResourceQuota verification](Task3_ResourceQuota_Verification.jpeg)

---

## Task 4 - Default-Deny Network Isolation

A default-deny ingress policy was applied to all Tenant B pods.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: tenant-b
spec:
  podSelector: {}
  policyTypes: [Ingress]
EOF
```

The Task 3 ResourceQuota requires CPU and memory requests for new pods. Therefore, the temporary probe included resource requests before testing the same Tenant B service. The result was:

```text
HTTP 000
```

![Task 4 - NetworkPolicy blocks the cross-tenant probe](Task4_After_NetworkPolicy_HTTP000.jpeg)

**Result:** Before the policy, the result was `HTTP 200`. After the default-deny ingress policy, the same Tenant B service could not be reached and returned `HTTP 000`. The NetworkPolicy selected all pods in Tenant B and denied ingress unless explicitly allowed.

---

## Task 5 - Storage and Secret Isolation

Each tenant received its own secret. A Tenant A service account was granted permission to get secrets only inside `tenant-a`.

```bash
kubectl -n tenant-a create secret generic data --from-literal=value=SECRET_A
kubectl -n tenant-b create secret generic data --from-literal=value=SECRET_B

kubectl -n tenant-a create serviceaccount app-a
kubectl -n tenant-a create role reader --verb=get --resource=secrets
kubectl -n tenant-a create rolebinding rb --role=reader --serviceaccount=tenant-a:app-a

SA=system:serviceaccount:tenant-a:app-a
kubectl auth can-i get secrets -n tenant-a --as=$SA
kubectl auth can-i get secrets -n tenant-b --as=$SA
```

Authorization results:

```text
yes
no
```

![Task 5 - RBAC secret isolation](Task5_RBAC_Secret_Isolation.jpeg)

**Result:** The Role and RoleBinding were scoped to `tenant-a`, so `app-a` could access Tenant A secrets but could not access Tenant B secrets.

---

## Task 6 - Data Remanence and Secure Deletion

The named Docker volume `ccse-vol` was used to demonstrate normal deletion and secure overwrite.

```bash
docker run --rm -v ccse-vol:/data alpine sh -c \
  'echo SENSITIVE-PATIENT-RECORD > /data/phi.txt; sync; rm /data/phi.txt; \
   grep -a SENSITIVE /data/* 2>/dev/null; echo scan-done'
```

![Task 6 - Data remanence scan](Task6_Data_Remanence_Scan.jpeg)

```bash
docker run --rm -v ccse-vol:/data alpine sh -c \
  'echo SENSITIVE > /data/phi2.txt; sync; \
   dd if=/dev/zero of=/data/phi2.txt bs=1k count=1 conv=notrunc; rm /data/phi2.txt; \
   echo wiped'
```

![Task 6 - Secure wipe output](Task6_Secure_Wipe_Output.jpeg)

**Result:** Normal deletion removes a file reference but does not guarantee that its underlying bytes are erased. Secure overwrite writes replacement bytes before deletion. In cloud storage, where physical blocks are rarely directly controlled, cryptographic erasure by destroying the encryption key is the practical solution.

---

## Verification

```bash
kubectl get networkpolicy -A
kubectl describe resourcequota tenant-a-quota -n tenant-a
```

The first command confirmed that `default-deny-ingress` exists in `tenant-b`. The second confirmed Tenant A's pod, CPU-request, and memory-request limits.

![NetworkPolicy verification](Verification_NetworkPolicy_AllNamespaces.jpeg)

![ResourceQuota verification](Verification_ResourceQuota_TenantA.jpeg)

---

## Short-Answer Questions

### Q1. Why can containers in different namespaces reach each other by default, and why is that dangerous in multi-tenant cloud?

Namespaces separate and organise Kubernetes resources, but they do not automatically block network traffic. This is dangerous because one tenant can reach another tenant's service, permitting unauthorised access or lateral movement in shared infrastructure.

### Q2. Explain the default-deny principle and how your NetworkPolicy implements it.

Default-deny means traffic is denied unless it is explicitly permitted. The `default-deny-ingress` policy selects all pods in `tenant-b` and defines Ingress as the policy type without allowing any ingress rules. Therefore, inbound cross-tenant traffic was blocked.

### Q3. How do virtual machines and containers differ in isolation strength? When would you add a VM boundary?

The lab manual does not provide a VM-versus-container comparison or state when a VM boundary should be added. It does state that a runtime sandbox such as gVisor can strengthen compute isolation beyond a shared kernel. The Week 3 lecture should be used if a VM-specific comparison is required.

### Q4. What is data remanence, and why is cryptographic erasure the preferred cloud solution?

Data remanence is residual data that may remain after normal deletion. Normal deletion does not guarantee physical bytes are erased. Cloud users rarely control physical storage blocks, so destroying the encryption key through cryptographic erasure is the practical solution.

### Q5. Which of the three isolation dimensions did each task exercise?

| Task | Isolation dimension |
| --- | --- |
| Task 1 | Compute isolation through namespaces |
| Task 2 | Network isolation risk: default-open traffic |
| Task 3 | Compute/resource isolation through ResourceQuota |
| Task 4 | Network isolation through NetworkPolicy and Calico |
| Task 5 | Storage and secret isolation through RBAC |
| Task 6 | Storage isolation through remanence and secure deletion |

---

## Conclusion

This lab demonstrated that namespace separation alone is insufficient for secure multi-tenancy. ResourceQuota constrained shared resource consumption, Calico-enforced NetworkPolicy blocked cross-tenant ingress, RBAC restricted tenant secret access, and secure deletion concepts addressed data remanence.
