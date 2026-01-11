# EKS Backup Workflow Project - Prep Document

**Date:** January 9, 2026  
**Project:** EKS Backup Workflow on Port - Generic for any product

---

## ✅ What We've Already Figured Out

### Understanding the Problem
This project enables **self-service EKS backups via Port** so that:
1. Teams can backup before cluster upgrades (safety net)
2. Disaster recovery if something breaks
3. Migrate resources between environments (dev → staging → prod)
4. Clone production to dev/test for debugging

### Cluster Inventory (Reviewed ✅)
| Account | Cluster | Region | Version |
|---------|---------|--------|---------|
| YC-Commerce-NonProd | yc-commerce-nonprod-dev-7bbb | us-east-1 | 1.31 |
| YC-Commerce-NA-Prod | yc-commerce-prod-cb0a | us-east-1 | ⚠️ **1.30** |
| YC-Commerce-NA-Prod | yc-commerce-prod-staging-438e | us-east-1 | 1.31 |
| YCE-Hopper-Prod | yce-hopper-production-83d3 | eu-central-1 | 1.31 |
| YC-Commerce-SharedServices | yc-commerce-sharedservices-5cf2 | us-east-1 | 1.31 |
| YCE-Curie-Prod | yce-curie-prod-23bd | us-east-1 | 1.31 |
| YCE-Curie-Prod | yce-curie-usw2-prod-803c | us-west-2 | 1.31 |
| YCE-Nonprod | yce-tdome-sre-performance-0a50 | us-east-1 | 1.31 |
| YCE-Nonprod | yce-tdome-usw2-performance-e52e | us-west-2 | 1.31 |

**Urgent:** `yc-commerce-prod-cb0a` is on K8s 1.30 (support ends July 2025) → needs backup before upgrade!

---

## 🏗️ Proposed Architecture

### High-Level Flow
```
┌─────────────────────────────────────────────────────────────────┐
│                         PORT UI                                  │
│                                                                  │
│   User selects:                                                  │
│   • Cluster: [dropdown]                                          │
│   • Namespace: [optional - all or specific]                      │
│   • Backup name: [auto-generated or custom]                      │
│   • Retention: [7/30/90 days]                                    │
│                                                                  │
│                    [Trigger Backup]                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AUTOMATION PIPELINE                           │
│                  (GitHub Actions / GitLab CI)                    │
│                                                                  │
│   1. Authenticate to correct AWS account (based on cluster)     │
│   2. Get kubeconfig for the EKS cluster                         │
│   3. Run: velero backup create <name> --include-namespaces <ns> │
│   4. Wait for backup completion                                  │
│   5. Update Port with status (success/failed)                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         VELERO                                   │
│                   (installed on each cluster)                    │
│                                                                  │
│   Backs up:                                                      │
│   • Kubernetes resources (Deployments, Services, Secrets, etc.) │
│   • Persistent Volume snapshots (EBS snapshots)                  │
│                                                                  │
│   Stores to: S3 bucket (in same account for compliance)         │
└─────────────────────────────────────────────────────────────────┘
```

### What Gets Backed Up
| Resource Type | Backed Up? | Notes |
|---------------|------------|-------|
| Deployments, Services, ConfigMaps | ✅ Yes | K8s resource definitions |
| Secrets | ✅ Yes | Encrypted in backup |
| Persistent Volumes (EBS) | ✅ Yes | Via EBS snapshots |
| Nodes | ❌ No | Nodes are disposable, not needed |
| Container images | ❌ No | Already stored in ECR |

### Storage Assumption (Pending Confirmation)
```
Each account stores its own backups (for compliance):

Account 1                   Account 2                   Account 3
┌────────────────┐         ┌────────────────┐         ┌────────────────┐
│ EKS Cluster    │         │ EKS Cluster    │         │ EKS Cluster    │
│      │         │         │      │         │         │      │         │
│      ▼         │         │      ▼         │         │      ▼         │
│ S3: backups/   │         │ S3: backups/   │         │ S3: backups/   │
└────────────────┘         └────────────────┘         └────────────────┘

No cross-account data movement = simpler compliance ✅
```

### Restore Flow (Similar)
```
Port UI → User selects backup to restore → Pipeline runs velero restore → Done
```

### Migration Flow (Same Account)
```
Backup from Cluster A (dev) → Restore to Cluster B (staging)
Both in same account, same S3 bucket = simple!
```

---

## 🎯 Key Design Decisions (Our Assumptions)

| Decision | Our Assumption | Needs Confirmation? |
|----------|---------------|---------------------|
| Backup tool | Velero | ✅ Confirm with mentor |
| Storage location | Each account's own S3 | ✅ Confirm (compliance) |
| Backup scope | Namespace-level (user's choice) | ✅ Confirm |
| Migration | Within same account only | ✅ Confirm |
| Port triggers | GitHub Actions / GitLab CI | ✅ Confirm which |
| "Generic" means | Works for BYTE, AIDA, any EKS product | ✅ Confirm |

---

## 📚 What I Understand About K8s/EKS

### Infrastructure Overview
- **9 EKS clusters** across **6 AWS accounts**
- **3 regions:** us-east-1, us-west-2, eu-central-1
- **Stacks:** Curie, Hopper (named after scientists)
- **Products:** BYTE Platform, AIDA (Data/AI), possibly more

### Cluster Inventory
| Account | Cluster | Region | Version |
|---------|---------|--------|---------|
| YC-Commerce-NonProd | yc-commerce-nonprod-dev-7bbb | us-east-1 | 1.31 |
| YC-Commerce-NA-Prod | yc-commerce-prod-cb0a | us-east-1 | ⚠️ **1.30** |
| YC-Commerce-NA-Prod | yc-commerce-prod-staging-438e | us-east-1 | 1.31 |
| YCE-Hopper-Prod | yce-hopper-production-83d3 | eu-central-1 | 1.31 |
| YC-Commerce-SharedServices | yc-commerce-sharedservices-5cf2 | us-east-1 | 1.31 |
| YCE-Curie-Prod | yce-curie-prod-23bd | us-east-1 | 1.31 |
| YCE-Curie-Prod | yce-curie-usw2-prod-803c | us-west-2 | 1.31 |
| YCE-Nonprod | yce-tdome-sre-performance-0a50 | us-east-1 | 1.31 |
| YCE-Nonprod | yce-tdome-usw2-performance-e52e | us-west-2 | 1.31 |

### Key Concepts You Understand
- **Nodes** = Physical machines (EC2) that RUN pods - disposable, no backup needed
- **Namespaces** = Logical grouping of app resources - THIS is what we backup
- **What we backup:**
  - K8s resource definitions (Deployments, Services, ConfigMaps, Secrets)
  - Persistent Volume data (databases, files)
- **Why namespace-level:** Nodes come and go, but app definitions + data are what matters

### Urgent Context
- `yc-commerce-prod-cb0a` is on K8s **1.30** (support ends July 23, 2025)
- This cluster needs backup BEFORE upgrade = your project's first use case!

---

## 🧠 High-IQ Questions to Ask

### 1. Scope & Architecture

> **"What backup tool should I use - Velero, Kasten K10, or something else? Is anything already deployed?"**

*Why this matters:* Don't reinvent the wheel if Velero is already installed somewhere.

> **"Should this be cluster-level backup, namespace-level, or both options available to users?"**

*Why this matters:* Affects the entire design. Cluster = simpler, Namespace = more granular self-service.

> **"Are all 9 clusters in scope, or should I start with a subset?"**

*Why this matters:* Helps you prioritize. Maybe start with nonprod for testing.

---

### 2. Port Integration

> **"Can you show me an existing Port self-service workflow I can reference as a pattern?"**

*Why this matters:* Learn the conventions before building.

> **"What inputs should users provide in Port? I'm thinking: cluster name, namespace (optional), backup name, retention period - anything else?"**

*Why this matters:* Shows you've thought about UX.

> **"Who can trigger backups and restores? Any team, or only SRE? Should restore require approval?"**

*Why this matters:* Security/governance concern.

---

### 3. Storage & Cross-Account

> **"Where should backup data be stored - a central S3 bucket in SharedServices account, or per-account?"**

*Why this matters:* Affects IAM complexity and cost.

> **"How does Port authenticate to 6 different AWS accounts? IAM roles with trust? OIDC?"**

*Why this matters:* You'll need to configure this for Velero.

> **"For EU clusters (Hopper in eu-central-1) - do backups need to stay in EU for GDPR/data residency?"**

*Why this matters:* Compliance requirement that affects design.

---

### 4. Persistent Volumes & Data

> **"Do the EKS clusters have stateful workloads with Persistent Volumes? Or is state mostly in RDS/external databases?"**

*Why this matters:* If no PVs, backup is simpler (just K8s resources). If PVs exist, need EBS snapshots too.

> **"Are there any workloads with sensitive data (PII, payments) that need special handling?"**

*Why this matters:* Might need encryption or access controls on backup bucket.

---

### 5. Namespace Structure

> **"What namespaces exist in each cluster? Is there a naming convention?"**

*Why this matters:* Helps design the Port UI dropdown options.

> **"Are namespaces consistent across environments (dev/staging/prod same structure)?"**

*Why this matters:* Affects restore-to-different-environment feature.

---

### 6. Technical Details

> **"Is there a dev/sandbox cluster I can test on without breaking anything?"**

*Why this matters:* You need a safe playground.

> **"What's the expected RPO (how much data loss is acceptable) and RTO (how fast must restore complete)?"**

*Why this matters:* Affects backup frequency and storage tier (standard vs glacier).

> **"Is `yc-commerce-prod-cb0a` the priority for backup before the 1.30 → 1.31 upgrade?"**

*Why this matters:* Shows you identified the urgent use case.

---

### 7. "Generic" Scope Clarification

> **"When you say 'generic and can be used in any product' - does that include AIDA platform too? Any other platforms besides BYTE?"**

*Why this matters:* Ensures you're not building something too narrow.

> **"Should the solution be reusable across BYTE, AIDA, and future products on EKS?"**

*Why this matters:* Confirms the "build once, use everywhere" goal.

---

### 8. Deliverables & Timeline

> **"What does 'done' look like - working code, documentation, runbooks, demo?"**

*Why this matters:* Sets clear expectations.

> **"Is there a deadline or milestone this needs to align with?"**

*Why this matters:* Helps you prioritize.

> **"Should I document this as a reusable pattern for other teams?"**

*Why this matters:* If yes, you'll need better docs.

---

## 📝 Slack Canvas Entry

Copy-paste this into your Slack canvas:

```
## EKS Backup Workflow Project - Initial Questions

### Project Understanding
I'm building a **self-service EKS backup/restore workflow** integrated with Port that should be:
- Generic (works for BYTE, AIDA, any product)
- Self-service (teams can trigger without DevOps help)
- Supports cluster upgrades, disaster recovery, and environment cloning

### Cluster Inventory Reviewed ✅
- 9 EKS clusters across 6 AWS accounts and 3 regions
- Identified `yc-commerce-prod-cb0a` on K8s 1.30 as urgent (upgrade needed)

### Questions for Discussion

**Scope**
- [ ] Backup tool to use? (Velero, Kasten, other?)
- [ ] Cluster-level, namespace-level, or user's choice?
- [ ] All 9 clusters in scope or subset to start?

**Port Integration**
- [ ] Reference workflow to follow?
- [ ] User inputs needed? (cluster, namespace, retention?)
- [ ] RBAC - who can backup/restore?

**Storage & Compliance**
- [ ] Central S3 bucket or per-account?
- [ ] Cross-account IAM setup?
- [ ] EU data residency requirements?

**Data**
- [ ] Persistent Volumes in use?
- [ ] Sensitive data handling?
- [ ] Namespace structure across clusters?

**Practicalities**
- [ ] Sandbox cluster for testing?
- [ ] RPO/RTO requirements?
- [ ] Deliverables & timeline?
```

---

## 🚀 Your Prep Checklist for Tomorrow

- [ ] Read Velero documentation basics (30 min)
- [ ] Understand how Port self-service actions work (ask for docs/examples)
- [ ] Have this document ready during the meeting
- [ ] Take notes on answers to update this doc

---

## 💡 Impress Points

Things that will make you look prepared:

1. **You identified the urgent cluster** - `yc-commerce-prod-cb0a` needs backup before upgrade
2. **You understand namespace vs cluster backup** - shows K8s knowledge
3. **You're thinking about cross-account complexity** - shows AWS knowledge
4. **You asked about GDPR for EU** - shows enterprise awareness
5. **You want a reference pattern** - shows you learn from existing code

Good luck tomorrow! 🎯
