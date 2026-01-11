# Questions for Mentor (Rohit Singh)

## Access & Permissions

1. **Port.io Admin Access**
   - Can I get admin access to create Blueprints and Actions?
   - Or should I work with an existing admin to set them up?

2. **GitLab Repo Access**
   - Which GitLab repo should I use for the backup pipelines?
   - Do I need to create a new repo or use an existing one?

3. **AWS Credentials**
   - How are AWS credentials configured in our GitLab CI?
   - Are we using IAM access keys or OIDC?

---

## Velero Setup

4. **Which clusters have Velero installed?**
   - I found Velero on `kvantum-dev-qa`
   - Is it installed on all clusters, or just some?
   - If not all, should I add Velero installation to my scope?

5. **Velero Configuration**
   - Is the BackupStorageLocation (S3) already configured on each cluster?
   - Is the VolumeSnapshotLocation (EBS) configured?

---

## Design Decisions

6. **Backup Naming**
   - Should backup names be auto-generated or user-provided?
   - Current design: user provides the name

7. **Cross-cluster Restore**
   - Should we allow restoring a backup to a different cluster?
   - Use case: clone prod to dev for debugging

8. **Namespace Selection**
   - Should users be able to restore specific namespaces?
   - Or always restore the full cluster?

9. **Production Approvals**
   - Should production restores require approval?
   - If yes, who approves?

---

## Scope & Timeline

10. **Which clusters are in scope?**
    - All 9 clusters across 6 accounts?
    - Or start with a subset (e.g., non-prod only)?

11. **Timeline**
    - When should the MVP be ready?
    - Any upcoming cluster upgrades that need this?

---

## Current Progress

**Completed:**
- GitLab CI backup pipeline (`.gitlab-ci.yml`)
- GitLab CI restore pipeline (`.gitlab-ci-restore.yml`)
- Cluster config file (`clusters.yml`)
- Design documentation

**Blocked on:**
- Port.io admin access
- GitLab repo access
- Confirmation of Velero installation on clusters
