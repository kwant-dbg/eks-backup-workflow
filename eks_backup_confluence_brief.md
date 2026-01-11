# EKS Backup Portal

**Owner:** Harshit | **Team:** SRE India | **Status:** 🟡 In Development

---

## Goals

- Self-service EKS backups via Port
- Pre-upgrade safety net for cluster upgrades
- Generic solution for all products (BYTE, AIDA, etc.)
- Disaster recovery and environment cloning

---

## Use Cases

| Use Case | Description |
|----------|-------------|
| Pre-Upgrade Backup | Backup before K8s version upgrade |
| Disaster Recovery | Restore if something breaks |
| Migration | Move resources between dev/staging/prod |
| Dev/Test Cloning | Copy prod data for debugging |

---

## Tool Selection: Velero ✅

| | Velero | Kasten K10 |
|--|--------|------------|
| Cost | $0 | ~$242/node/year |
| UI | CLI | Dashboard |
| Scheduling | CronJobs | Built-in |

**Decision:** Velero - free, widely adopted, sufficient for our needs.

> Kasten suits compliance-heavy scenarios but is costly and excessive otherwise. Other commercial solutions like Trilio are inferior. Open-source options like Stash are less preferred due to smaller communities.

---

## Architecture

```
Port.io → GitLab CI → Velero (on cluster) → S3 + EBS
```

| Component | Purpose |
|-----------|---------|
| Port.io | Self-service UI (Blueprint + Actions) |
| GitLab CI | Pipeline triggers Velero commands |
| Velero | Backs up K8s objects + PV snapshots |
| S3 | Stores cluster metadata |
| EBS | Stores PersistentVolume snapshots |

---

## GitLab CI Pipelines (Created)

| File | Purpose |
|------|---------|
| `.gitlab-ci.yml` | Backup pipeline |
| `.gitlab-ci-restore.yml` | Restore pipeline |
| `clusters.yml` | Cluster → region mapping |

---

## Backup Flow

1. **User** selects cluster, backup name, retention in Port → Clicks "Create Backup"
2. **Pipeline** authenticates to AWS, runs `velero backup create <name> --ttl <retention>`
3. **Velero** backs up K8s resources + EBS snapshots → Stores in S3

**User Inputs:** Cluster (dropdown), Backup Name (text)

---

## Restore Flow

1. **User** selects cluster and backup in Port → Clicks "Restore"
2. **Pipeline** authenticates to AWS, runs `velero restore create <name> --from-backup <backup>`
3. **Velero** restores K8s resources + recreates EBS volumes

**User Inputs:** Cluster (dropdown), Backup (dropdown)

> Can restore specific namespaces from cluster-level backup using `--include-namespaces`

---

## Prerequisites

- [ ] Velero must be installed on target cluster
- [ ] AWS credentials configured in GitLab CI/CD variables
- [ ] Port admin access for Blueprint/Action creation

---

## Storage

- Each AWS account has its own S3 bucket
- Bucket pattern: `velero-<cluster>-backups`
- Auto-delete based on retention policy

---

## Open Decisions

- [ ] Allow restore to different cluster? (migration)
- [ ] Allow namespace selection during restore?
- [ ] Require approval for production restores?
- [ ] Which clusters need Velero installation?

---

## Contact

**Owner:** Harshit | **Mentor:** Rohit Singh
