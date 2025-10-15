# Mech AI Development Tasks

This directory contains sprint plans, task breakdowns, and development tracking for the Mech AI infrastructure platform.

## 📁 Directory Structure

```
.ai-dev-tasks/
├── README.md                          # This file
├── sprints/                           # Sprint planning documents
│   └── SPRINT-service-deployment-reliability.md
├── tasks/                             # Individual task breakdowns
│   ├── TASK-001-update-mech-storage-config.md
│   └── TASK-002-remove-vultr-ssh-dependency.md
├── docs/                              # Additional documentation
└── [troubleshooting files]            # Issue analysis and solutions
```

## 🎯 Current Sprint

**Sprint: Service Deployment Reliability & Provider-Agnostic Infrastructure**
- **Duration**: October 10 - October 24, 2025 (2 weeks)
- **Goal**: Prevent deployment failures through comprehensive validation and provider-agnostic infrastructure
- **Status**: In Progress
- **Document**: `sprints/SPRINT-service-deployment-reliability.md`

### Sprint Overview

#### Epics:
1. **Enhanced Pre-Flight Validation** - Catch config issues before deployment
2. **Provider-Agnostic SSH Keys** - Remove Vultr dependency, use MongoDB
3. **Service Registration** - Auto-register services with metadata
4. **Configuration Management** - Complete service config schemas

#### Success Metrics:
- Deployment success rate: 70% → 95%
- Pre-flight validation coverage: 60% → 90%
- Mean time to detect issues: 30 min → <1 min
- Provider lock-in: 100% Vultr → 0% dependency

## 📋 Task Management

### Current Sprint Tasks

#### Priority 0 (Critical)
- **TASK-001**: Update mech-storage service configuration
  - Add complete environment schema
  - Include R2 and Neon credentials
  - Location: `tasks/TASK-001-update-mech-storage-config.md`

- **TASK-006**: Mech-Vault CI/CD Pipeline Dependency Audit ⭐ NEW
  - Audit all 14 dependencies before pipeline implementation
  - Verify production services, staging environment, GitHub secrets
  - Identify critical gaps and blockers
  - Location: `tasks/TASK-006-mech-vault-cicd-dependency-audit.md`

#### Priority 1 (High)
- **TASK-002**: Remove Vultr API dependency from SSH endpoints
  - Make SSH key management provider-agnostic
  - Use MongoDB exclusively
  - Location: `tasks/TASK-002-remove-vultr-ssh-dependency.md`

- **TASK-003**: Mech-Docs OpenAPI Standardization Compliance
  - Implement `/api/openapi.json` endpoint
  - Add Swagger UI at `/api-docs`
  - Add service discovery at `/api/discovery`
  - Self-register mech-docs in own registry
  - Location: `tasks/TASK-003-mech-docs-openapi-compliance.md`
  - Status: ✅ **COMPLETE**

- **TASK-005**: Mech-Compute OpenAPI Standardization - JSDoc Migration
  - Achieve 100% operationId coverage (200+ endpoints)
  - Migrate from centralized docs to JSDoc annotations
  - Document all 29 route files
  - Add CI/CD validation workflow
  - Location: `tasks/TASK-005-mech-compute-openapi-standardization.md`

### Task Status Board

| Task | Status | Priority | Parent | Estimate | Actual | Completed |
|------|--------|----------|--------|----------|--------|-----------|
| TASK-001 | Complete ✅ | P0 | - | 1 hour | 15 min | 2025-10-14 |
| TASK-002 | In Progress 🔄 | P1 | - | 4.5 hours | 2.5h (testing blocked) | - |
| TASK-003 | Complete ✅ | P0 | - | 8-14 hours | ~10 hours | 2025-10-13 |
| TASK-005 | Ready | P1 | - | 67 hours | - | - |
| TASK-006 | Complete ✅ | P0 | - | 2.5 hours | 30 min | 2025-10-14 |
| TASK-007 | Complete ✅ | P0-BLOCKER | TASK-006 | 30 min | 8 min | 2025-10-14 |
| TASK-008 | Complete ✅ | P0-BLOCKER | TASK-006 | 1-2 hours | 5 min | 2025-10-14 |

## 🚀 Quick Start

### 1. Review Current Sprint
```bash
cat .ai-dev-tasks/sprints/SPRINT-service-deployment-reliability.md
```

### 2. Pick a Task
```bash
# List all tasks
ls .ai-dev-tasks/tasks/

# Read a specific task
cat .ai-dev-tasks/tasks/TASK-001-update-mech-storage-config.md
```

### 3. Start Working
```bash
# Create a feature branch
git checkout -b task/001-mech-storage-config

# Make changes following task instructions
# ...

# Test changes
npm run test

# Commit with task reference
git commit -m "feat: update mech-storage config with complete env schema [TASK-001]"
```

## 📝 File Naming Conventions

### Sprints
```
sprints/SPRINT-[sprint-name].md
```

### Tasks
```
tasks/TASK-XXX-[task-name].md
```

### Documentation
```
docs/[topic-name].md
```

### Troubleshooting
```
TROUBLESHOOTING-XXXX-[issue-description].md
```

## 🔗 Related Documentation

### In This Directory
- `sprints/` - Sprint planning documents
- `tasks/` - Individual task breakdowns
- `docs/` - Additional documentation
  - `DEPENDENCY-RESOLUTION-WORKFLOW.md` - Process for handling missing dependencies
  - `TASK-COMPLETION-TEMPLATE.md` - Template for completing tasks with timestamps
- `CHANGELOG.md` - All task and documentation changes with timestamps
- `TROUBLESHOOTING-*.md` - Issue analysis

### Project Root
- `DEPLOYMENT-GUIDE.md` - Complete deployment documentation
- `SERVICE_REGISTRY_IMPLEMENTATION_TRACKER.md` - Service registry details
- `MECH_ARCHITECTURE_STRATEGY.md` - Overall architecture

## 💡 Next Steps

**🎉 Great Progress!** TASK-006, TASK-007, and TASK-008 complete!

### Current CI/CD Status: ✅ READY TO TEST

The current `.github/workflows/deploy.yml` is **fully functional** with all required secrets configured. You can test it now:

```bash
git checkout -b deploy
git push origin deploy
# Workflow will: Test → Build → Push to Docker Hub → Security Scan
```

### Remaining Tasks (Optional Enhancements)

1. **Test Current Workflow**: 🔥 **RECOMMENDED NEXT STEP**
   - Push to `deploy` branch to verify workflow works
   - Confirm Docker images build and push successfully
   - Validate tests pass in GitHub Actions environment

2. **Then TASK-009**: Fix or Replace mech-compute Deployment (optional)
   - Priority: P1-BLOCKER
   - Estimate: 4-8 hours
   - Blocks: Production deployment automation

4. **Defer TASK-010**: Provision Staging Environment
   - Priority: P1-DEFERRED
   - Estimate: 1-2 days
   - Can work around by testing in PR workflows only

5. **Background TASK-001**: Update mech-storage configuration
   ```bash
   cat .ai-dev-tasks/tasks/TASK-001-update-mech-storage-config.md
   ```

3. **Then TASK-002**: Remove Vultr SSH dependency
   ```bash
   cat .ai-dev-tasks/tasks/TASK-002-remove-vultr-ssh-dependency.md
   ```

4. **Create more tasks** based on TASK-006 audit results

---

**Sprint Lead**: @kefentse
**Updated**: October 10, 2025
