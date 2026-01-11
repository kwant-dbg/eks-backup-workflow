# EKS Restore Workflow Design

## Overview

Self-service EKS cluster restore via Port, using Velero to restore from previously created backups.

---

## Restore Flow

**Step 1: User triggers restore in Port**
- Selects cluster
- Selects backup to restore from (dropdown of available backups)
- Clicks "Restore"

**Step 2: Pipeline runs**
- Authenticates to correct AWS account
- Gets kubeconfig for the EKS cluster
- Runs: `velero restore create <restore_name> --from-backup <backup_name>`
- Waits for completion
- Reports status back to Port

**Step 3: Velero restores**
- All K8s resources from the backup
- Recreates Persistent Volumes from EBS snapshots
- Resources are restored to the cluster

---

## Port UI Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Cluster | Dropdown | Yes | Select target EKS cluster |
| Backup | Dropdown | Yes | Select from available backups for that cluster |

---

## Pipeline Steps (Detailed)

### Step 1: Receive Request
- Port sends JSON payload:
```json
{
  "cluster": "yc-commerce-nonprod-dev-7bbb",
  "backup_name": "pre-deploy-2026-01-10"
}
```

### Step 2: Authenticate to AWS
- Use OIDC or IAM role assumption
- Same as backup workflow

### Step 3: Get Kubeconfig
```bash
aws eks update-kubeconfig --name <cluster> --region <region>
```

### Step 4: Run Velero Restore
```bash
velero restore create restore-<timestamp> --from-backup <backup_name>
```

### Step 5: Wait for Completion
```bash
velero restore wait restore-<timestamp>
```

### Step 6: Report Status
- On success: Update Port with restore details
- On failure: Notify Port + alert

---

## Restore Options

| Option | Description | Command Flag |
|--------|-------------|--------------|
| Full restore | Restore everything | (default) |
| Specific namespace | Restore only one namespace | `--include-namespaces <ns>` |
| Exclude namespace | Skip certain namespaces | `--exclude-namespaces <ns>` |

Note: Even with cluster-level backup, user can restore specific namespaces.

---

## Getting Available Backups

To populate the backup dropdown in Port:
```bash
velero backup get --output json
```

Returns list of backups with:
- Backup name
- Timestamp
- Status
- Expiration date

---

## Open Decisions

**1. Allow restore to different cluster? (migration use case)**
- Reason: Dev might want to restore production backup to staging for debugging. Enables "clone prod to dev" use case.

**2. Allow namespace selection during restore?**
- Reason: Even with cluster-level backup, user may only want to restore ONE app. Restoring entire cluster when only one app broke could overwrite other teams' work.

**3. Require approval for production restores?**
- Reason: Restoring to production is high-risk. Should SRE approve before restore runs? Or is self-service okay for prod too?

**4. What happens if resources already exist?**
- Reason: Velero has options - skip existing, overwrite, or fail. Need to decide default behavior.
