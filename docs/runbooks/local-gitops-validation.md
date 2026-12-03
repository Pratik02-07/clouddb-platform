# Local GitOps Validation Runbook (`GT-001` – `GT-007`)

**Cluster:** `kind-clouddb-lab` (Local Kind Cluster + Argo CD)  
**GitOps Repository:** `Pratik02-07/clouddb-gitops`  
**Argo CD Application:** `clouddb-local-demo`  
**Target Namespace:** `clouddb-demo`  
**Workload:** `deployment.apps/nginx-demo`  
**Validation Date:** 2026-12-04  

---

## Summary Matrix

| Test ID | Test | Expected Outcome | Git Commit SHA | Result |
| :--- | :--- | :--- | :--- | :--- |
| **GT-001** | Initial deployment | 1 healthy Pod | `aa0bbab` | PASS |
| **GT-002** | HTTP endpoint | HTTP 200 | `aa0bbab` | PASS |
| **GT-003** | Git replica update | 1 → 2 replicas | `fcd0a6b` (`95b26f4`) | PASS |
| **GT-004** | Manual drift | Drift detected | `95b26f4` | PASS |
| **GT-005** | Argo CD self-healing | 3 → 2 replicas | `95b26f4` | PASS |
| **GT-006** | Pod failure | Replacement Pod created | `95b26f4` | PASS |
| **GT-007** | Git revert | 2 → 1 replicas | `74bc3e0` / `5fedf12` | PASS |

---

## Detailed Test Execution & Evidence

### GT-001: Initial Deployment
* **Objective:** Verify Argo CD bootstraps and syncs the initial `nginx-demo` workload to a single healthy Pod.
* **Git Commit SHA:** `aa0bbab` (`Merge pull request #1 from Pratik02-07/feature/local-demo-workload`)
* **Command Executed:**
  ```bash
  kubectl get applications -n argocd
  kubectl get deploy,pods -n clouddb-demo
  ```
* **Observed Outcome:**
  * `clouddb-local-demo` reached `Synced` and `Healthy` status in Argo CD.
  * `deployment.apps/nginx-demo` scaled to `1/1` `Running` Pod in the `clouddb-demo` namespace.
* **Status:** **PASS**

---

### GT-002: HTTP Endpoint Reachability
* **Objective:** Confirm the deployed `nginx-demo` service responds to HTTP traffic with status `200 OK`.
* **Git Commit SHA:** `aa0bbab`
* **Command Executed:**
  ```bash
  kubectl port-forward svc/nginx-demo -n clouddb-demo 8080:80
  curl -I http://localhost:8080/
  ```
* **Observed Outcome:**
  ```text
  HTTP/1.1 200 OK
  Server: nginx
  ```
* **Status:** **PASS**

---

### GT-003: Git-Driven Replica Update (1 → 2 Replicas)
* **Objective:** Update `replicas` from `1` to `2` in Git, merge via Pull Request, and confirm Argo CD reconciles the cluster state.
* **Git Commit SHA:** `fcd0a6b` (`test(gitops): scale demo deployment to two replicas`, merged via `95b26f4`)
* **Command Executed:**
  ```bash
  kubectl get deployment nginx-demo -n clouddb-demo
  kubectl get pods -n clouddb-demo
  ```
* **Observed Outcome:**
  * Argo CD detected the new commit on `main`, synced the manifest, and scaled `deployment.apps/nginx-demo` from `1/1` to `2/2` `Running` Pods.
* **Status:** **PASS**

---

### GT-004: Manual Configuration Drift Detection
* **Objective:** Manually scale the live deployment (`replicas=3`) out-of-band using `kubectl` and verify Argo CD detects configuration drift.
* **Git Commit SHA:** `95b26f4` (Git desired state: `replicas: 2`)
* **Command Executed:**
  ```bash
  kubectl scale deployment nginx-demo -n clouddb-demo --replicas=3
  kubectl get application clouddb-local-demo -n argocd
  ```
* **Observed Outcome:**
  * Live cluster replica count diverged from the Git desired state (`3` vs `2`), and Argo CD flagged `clouddb-local-demo` as `OutOfSync` upon detecting drift.
* **Status:** **PASS**

---

### GT-005: Argo CD Self-Healing (3 → 2 Replicas)
* **Objective:** Confirm Argo CD automated self-healing reverts manual out-of-band scaling (`3` replicas) back to the Git-defined state (`2` replicas).
* **Git Commit SHA:** `95b26f4`
* **Command Executed:**
  ```bash
  kubectl get deployment nginx-demo -n clouddb-demo
  kubectl get application clouddb-local-demo -n argocd
  ```
* **Observed Outcome:**
  * Argo CD reconciled `deployment.apps/nginx-demo` back to `2/2` `READY` replicas and restored `Synced` / `Healthy` status without manual intervention.
* **Status:** **PASS**

---

### GT-006: Pod Failure & Kubernetes Reconciliation
* **Objective:** Delete an active `nginx-demo` Pod to simulate unexpected container/Pod termination and verify automatic replacement.
* **Git Commit SHA:** `95b26f4`
* **Command Executed:**
  ```bash
  kubectl delete pod -l app=nginx-demo -n clouddb-demo --wait=false
  kubectl get pods -n clouddb-demo
  ```
* **Observed Outcome:**
  * The Kubernetes ReplicaSet controller immediately detected the missing Pod, terminated the deleted instance, and scheduled a healthy replacement Pod (`Running`, `0` restarts) while Argo CD maintained `Healthy` status.
* **Status:** **PASS**

---

### GT-007: Git-Based Rollback (→ 1 Replica)
* **Objective:** Revert the replica scaling commits via Git (`test/gitops-rollback`) and verify Argo CD reconciles `nginx-demo` back down to `1` replica.
* **Git Commit SHAs:**
  * `74bc3e0` (`Revert "test(gitops): scale demo deployment to 3 replicas"`)
  * `5fedf12` (`Revert "test(gitops): scale demo deployment to two replicas"`)
* **Command Executed:**
  ```bash
  git -C E:\PRATIK\Project\CloudDB\CloudDB-gitops log -n 2 --oneline
  kubectl get applications -n argocd
  kubectl get deploy,pods -n clouddb-demo
  ```
* **Observed Output:**
  ```text
  5fedf12 (HEAD -> test/gitops-rollback, origin/test/gitops-rollback) Revert "test(gitops): scale demo deployment to two replicas"
  74bc3e0 Revert "test(gitops): scale demo deployment to 3 replicas"

  NAME                 SYNC STATUS   HEALTH STATUS
  clouddb-local-demo   Synced        Healthy

  NAMESPACE      NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
  clouddb-demo   deployment.apps/nginx-demo   1/1     1            1           19m

  NAMESPACE      NAME                              READY   STATUS    RESTARTS   AGE
  clouddb-demo   pod/nginx-demo-5b899796b7-4rgjr   1/1     Running   0          13m
  ```
* **Status:** **PASS**
