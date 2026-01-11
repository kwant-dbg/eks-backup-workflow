# EKS Backup Workflow Design

## Overview

Self-service EKS cluster backup via Port, using Velero as the backup engine.

---

## Backup Flow

**Step 1: User triggers backup in Port**
- Selects cluster, enters backup name, chooses retention period
- Clicks "Create Backup"

**Step 2: Pipeline runs**
- Authenticates to correct AWS account
- Gets kubeconfig for the EKS cluster
- Runs: `velero backup create <name> --ttl <retention>`
- Waits for completion
- Reports status back to Port

**Step 3: Velero backs up**
- All K8s resources (Deployments, Services, Secrets, etc.)
- All Persistent Volume snapshots (EBS)
- Stores to S3 bucket in same AWS account

---

## Port UI Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Cluster | Dropdown | Yes | Select from available EKS clusters |
| Backup Name | Text | Yes | Unique name (or auto-generate with timestamp) |
| Retention | Dropdown | Yes | How long to keep: 7, 30, or 90 days |

---

## Pipeline Steps (Detailed)

### Step 1: Receive Request
- Port sends JSON payload:
```json
{
  "cluster": "yc-commerce-nonprod-dev-7bbb",
  "backup_name": "pre-deploy-2026-01-10",
  "retention_days": 30
}
```

### Step 2: Authenticate to AWS
- Use OIDC or IAM role assumption
- Each cluster maps to an AWS account
- Pipeline assumes correct role for that account

### Step 3: Get Kubeconfig
```bash
aws eks update-kubeconfig --name <cluster> --region <region>
```

### Step 4: Run Velero Backup
```bash
velero backup create <backup_name> --ttl <retention>h
```
- `--ttl 720h` = 30 days
- Cluster-level backup (all namespaces)

### Step 5: Wait for Completion
```bash
velero backup wait <backup_name>
```

### Step 6: Report Status
- On success: Update Port entity with backup details
- On failure: Notify Port + alert via Slack/PagerDuty

---

## Cluster to Account Mapping

| Cluster | AWS Account | Region |
|---------|-------------|--------|
| yc-commerce-nonprod-dev-7bbb | YC-Commerce-NonProd | us-east-1 |
| yc-commerce-prod-cb0a | YC-Commerce-NA-Prod | us-east-1 |
| yce-curie-prod-23bd | YCE-Curie-Prod | us-east-1 |
| yce-hopper-production-83d3 | YCE-Hopper-Prod | eu-central-1 |

(Full list in cluster inventory)

---

## Storage

- Each account has its own S3 bucket for backups
- Bucket name pattern: `<account>-eks-velero-backups`
- Lifecycle policy: Auto-delete based on retention

---

## What Gets Backed Up

| Resource | Included | Notes |
|----------|----------|-------|
| Deployments | ✅ | |
| Services | ✅ | |
| ConfigMaps | ✅ | |
| Secrets | ✅ | Encrypted |
| PersistentVolumeClaims | ✅ | |
| PersistentVolume data | ✅ | EBS snapshots |
| CRDs | ✅ | Custom resources |
| Nodes | ❌ | Not needed |
| Container images | ❌ | In ECR |

---

## Open Decisions

- [ ] Auto-generate backup names or let user input?
- [ ] Add optional "description" field?
- [ ] Slack notification on backup complete?
