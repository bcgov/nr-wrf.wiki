# Technical Debt and Roadmap

## Overview

This document tracks outstanding technical improvements, dependency updates, and infrastructure enhancements needed for the nr-wrf project.

---

## TODO Items

### 1. Address Outdated Libraries

**Priority**: High  
**Category**: Dependency Management  
**Status**: Not Started

#### Description
The project currently has outdated dependencies in both backend and frontend components that need to be updated to newer versions for security patches, performance improvements, and continued support.

#### Affected Components
- Backend: NestJS and related packages
- Frontend: Angular and related packages
- Python: Python object store utilities

#### Action Items
- [ ] Audit all dependencies using `npm audit` and `pip check`
- [ ] Identify breaking changes between current and target versions
- [ ] Update package.json versions
- [ ] Update pyproject.toml versions
- [ ] Run full test suites after each library upgrade
- [ ] Update Docker base images to latest stable versions
- [ ] Document any API changes or migration steps required

---

### 2. Update Pipeline to Helm-Based OpenShift Pipeline

**Priority**: High  
**Category**: Infrastructure/DevOps  
**Status**: Not Started

#### Description
Migrate from the current OpenShift template-based approach to a Helm chart-based deployment pipeline for better standardization, reusability, and alignment with Kubernetes/OpenShift best practices.

#### Current State
- Using OpenShift Template objects (YAML with parameters)
- Separate templates for backend, frontend, and init
- Manual parameter passing in GitHub Actions workflows

#### Target State
- Helm chart-based deployments
- Standardized values files for each environment
- Leverage existing work in `cicd/wrf-helm/` directory
- Use `helm` commands in GitHub Actions workflows

#### benefits
- ✅ Industry standard approach
- ✅ Better CI/CD integration
- ✅ Improved environment consistency
- ✅ Easier rollbacks and updates
- ✅ Better templating capabilities

---

### 3. Create Automated Tests

**Priority**: High  
**Category**: Quality Assurance  
**Status**: Partially Started

#### Description
Establish comprehensive automated testing across the project including unit tests, integration tests, and end-to-end tests. Currently, test files exist but are very limited.

#### Current Test Structure
- Backend: `backend/test/app.e2e-spec.ts` (Jest e2e tests)
- Frontend: `frontend/test/app.e2e-spec.ts` (Jest e2e tests)
- Python: No visible test structure

#### Action Items
- [ ] **Unit Tests**
  - [ ] Backend: Add unit tests for data service
  - [ ] Backend: Add unit tests for util functions
  - [ ] Frontend: Add unit tests for mapping service
  - [ ] Frontend: Add unit tests for zip-file service
  - [ ] Python: Add unit tests for object store utilities
  
- [ ] **Integration Tests**
  - [ ] Test backend/frontend communication
  - [ ] Test data processing pipeline
  - [ ] Test file handling and compression
  
- [ ] **End-to-End Tests**
  - [ ] Complete the existing e2e test specifications
  - [ ] Add tests for critical user workflows
  - [ ] Test against mock data
  
- [ ] **CI/CD Integration**
  - [ ] Add test execution steps to PR workflow
  - [ ] Add test report generation
  - [ ] Fail PR if tests don't pass
  - [ ] Add coverage reporting
  - [ ] Set minimum coverage thresholds

#### Test Frameworks
- Backend/Frontend: Jest (already configured)
- E2E: Cypress or Playwright

#### Configuration Files to Review/Update
- `backend/jest-e2e.json`
- `frontend/jest-e2e.json`
- `backend/tsconfig.json`
- `frontend/tsconfig.json`

---

### 4. Setup Sysdig Notifications

**Priority**: Medium  
**Category**: Monitoring/Observability  
**Status**: Not Started

#### Description
Integrate Sysdig monitoring and alerting to track application performance, security, and availability in production and testing environments.

#### Objectives
- Monitor application performance metrics
- Track security events and anomalies
- Alert on critical issues
- Provide visibility into container/pod behavior

#### Action Items
- [ ] Set up Sysdig account/workspace (if not already done)
- [ ] Install Sysdig agents in test and prod OpenShift namespaces
- [ ] Configure cluster with necessary RBAC permissions for Sysdig
- [ ] Create dashboards for:
  - [ ] CPU and memory usage
  - [ ] Request latency
  - [ ] Error rates
  - [ ] Pod restarts
- [ ] Define alert rules:
  - [ ] High memory usage (>80%)
  - [ ] High CPU usage (>90%)
  - [ ] Pod crash loops
  - [ ] High error rates
  - [ ] Slow response times
- [ ] Configure notification channels:
  - [ ] Email notifications
  - [ ] Slack integration
  - [ ] Jira integration
- [ ] Add Sysdig links to runbooks/documentation
- [ ] Train team on dashboard and alert interpretation

#### Integration Points
- OpenShift cluster configuration
- GitHub Actions workflow status
- Application health checks

#### Monitoring Metrics to Track
- Backend API response times
- Frontend performance metrics
- Data processing pipeline duration
- Database connection pool usage
- File processing queue depth

---

### 5. Address Technical Debt

**Priority**: Medium  
**Category**: Code Quality  
**Status**: Not Started

#### Description
Identify and remediate technical debt across the codebase to improve maintainability, performance, and developer experience.

#### Known Debt Areas to Investigate
- [ ] Review legacy code patterns
- [ ] Identify duplicate functionality
- [ ] Check for unused dependencies and code
- [ ] Evaluate error handling consistency
- [ ] Review logging strategy and coverage
- [ ] Assess code documentation completeness
- [ ] Evaluate component architecture
- [ ] Review database schema and migrations

#### Potential Improvements
- [ ] Extract reusable utilities
- [ ] Consolidate similar services
- [ ] Improve error messages and stack traces
- [ ] Add structured logging (JSON logs)
- [ ] Standardize API response formats
- [ ] Document complex algorithms and business logic
- [ ] Refactor large files into smaller modules
- [ ] Remove commented-out code
- [ ] Standardize naming conventions

#### Action Items
- [ ] Conduct code review across all services
- [ ] Create prioritized list of debt items
- [ ] Allocate time in sprint for debt reduction
- [ ] Set up linting rules (ESLint, Pylint)
- [ ] Document architectural decisions (ADRs)
- [ ] Create style guide or coding standards document
- [ ] Add pre-commit hooks for code quality checks

### 5. Larger Tasks

The application has morphed over time, and can use a lot of refactoring as a result.  Suggestions:

1. Move off of ArcGIS Online (AGOL).  Can likely use Leaflet, which is OpenSource, and provides the same functionality.
2. Update frontend to use React or Vue.  Will reduce duplication of code.
3. Downloads currently contain an executable to process the data.  This can be offloaded to the backend for a better user experience.

#### Tools to Consider
- ESLint (TypeScript/JavaScript)
- SonarQube (code quality analysis)

---

## Priority Matrix

```
High Importance + High Effort:
  ├─ Update Pipeline to Helm-based ecosystem
  └─ Create Automated Tests

High Importance + Low Effort:
  └─ Address Outdated Libraries

Medium Importance + High Effort:
  ├─ Address Technical Debt
  └─ Setup Sysdig Notifications

Low Importance + Low Effort:
  (None identified)
```
