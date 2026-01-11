# EKS Backup Portal

**Owner:** Harshit  
**Team:** SRE India  
**Status:** 🟡 Design Phase  

---

## Goals

- Enable self-service EKS backups via Port
- Support cluster upgrades with pre-upgrade backup safety net
- Generic solution that works across all products (BYTE, AIDA, etc.)
- Allow disaster recovery and environment cloning

---

## Use Cases

1. **Pre-Upgrade Backup** - Backup before K8s version upgrade
2. **Disaster Recovery** - Restore if something breaks
3. **Environment Migration** - Move resources between clusters
4. **Dev/Test Cloning** - Copy prod data for debugging

---

## Scope

- 9 EKS clusters across 6 AWS accounts
- 3 regions: us-east-1, us-west-2, eu-central-1
- Backup level: Cluster-level (all namespaces)
- Tool: Velero (open-source)

---

## Backup Workflow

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

## Restore Workflow

**Step 1: User triggers restore in Port**
- Selects cluster
- Selects backup to restore from (dropdown)
- Clicks "Restore"

**Step 2: Pipeline runs**
- Authenticates to correct AWS account
- Gets kubeconfig for the EKS cluster
- Runs: `velero restore create <name> --from-backup <backup>`
- Waits for completion
- Reports status back to Port

**Step 3: Velero restores**
- All K8s resources from the backup
- Recreates Persistent Volumes from EBS snapshots

Note: Even with cluster-level backup, users can restore specific namespaces using `--include-namespaces` flag.

---

## Open Decisions

1. **Allow restore to different cluster?** - Enables "clone prod to dev" use case
2. **Allow namespace selection during restore?** - User may only want to restore one app
3. **Require approval for production restores?** - Restoring to prod is high-risk
4. **What happens if resources already exist?** - Skip, overwrite, or fail?

---

## Tech Stack

- **UI:** Port (self-service portal)
- **Backup Tool:** Velero
- **Storage:** S3 (per-account buckets)
- **Pipeline:** GitHub Actions / GitLab CI
- **Auth:** OIDC + STS (temporary credentials)

---

## Contact

- **Owner:** Harshit
- **Mentor:** Rohit Singh
