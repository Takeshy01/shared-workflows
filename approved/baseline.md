# Production Baseline

## Purpose
This document defines the current approved production baseline and serves as the official reference for deployments, audits, rollback decisions, and change validation.

## Baseline Information

| Item | Value |
|--------|--------|
| Baseline ID | BL-001 |
| Status | Approved |
| Effective Date | YYYY-MM-DD |
| Approved By | CAB |
| Environment | Production |
| Repository | librarian-shared-library |
| Version Tag | v1.0.0 |

---

## Approved Components

| Component | Version | Source Repository | Status |
|------------|----------|-------------------|---------|
| Jenkins Shared Library | v1.0.0 | librarian-shared-library | Approved |
| Deployment Standards | v1.0.0 | governance-repo | Approved |
| Release Templates | v1.0.0 | governance-repo | Approved |
| Rollback Procedures | v1.0.0 | governance-repo | Approved |

---

## Mandatory Controls

The following controls are required for any release:

- Approved CAB record.
- Traceable Git commit.
- Signed release package.
- Tested rollback procedure.
- Release evidence stored in repository.
- Deployment executed through Jenkins pipeline.
- Production approval before execution.

---

## Approved Standards

### Source Control

- All code must reside in Git.
- Direct commits to the main branch are prohibited.
- Pull Request approval required.
- Version tags must follow Semantic Versioning.

### Jenkins Standards

- Pipelines must use approved shared libraries.
- Hardcoded credentials are prohibited.
- All credentials stored in Jenkins Credentials Store.
- Build logs retained for audit purposes.

### Release Standards

- Every release requires a unique Release ID.
- Release notes must be generated.
- Rollback plan must be documented.
- Production deployment window must be approved.

---

## Reference Artifacts

### Current Approved Release

| Artifact | Version |
|-----------|----------|
| Shared Library | v1.0.0 |
| Pipeline Template | v1.0.0 |
| Deployment Framework | v1.0.0 |

### Release Documentation

- Release Notes
- Deployment Checklist
- Rollback Checklist
- CAB Approval Evidence

---

## Change History

| Version | Date | Author | Description |
|----------|------|----------|-------------|
| 1.0 | YYYY-MM-DD | Librarian | Initial approved baseline |

---

## Approval

| Role | Name | Date |
|--------|--------|--------|
| Release & Configuration Library Manager | | |
| CAB Chair | | |
| IT Operations Manager | | |

---

**Baseline Status:** APPROVED

Any change to this baseline requires CAB approval and creation of a new baseline version.
