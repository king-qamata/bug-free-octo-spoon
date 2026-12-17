# Enterprise remediation platform architecture

## Purpose

This document describes a reference architecture and incremental implementation approach for an enterprise infrastructure vulnerability-remediation platform. It is intended for senior infrastructure and platform engineers designing safe, auditable, scalable, recoverable, observable, and change-controlled operations.

The reference model includes vulnerability-management data, CMDB and service ownership, ServiceNow or an equivalent change system, Ansible execution, CI/CD, secrets management, monitoring, and Linux and Windows hosts. Adapt the components to the organization’s approved tools and operating model.

> Detection determines what is vulnerable. Orchestration determines what should happen. Execution performs the change. Validation determines whether the change succeeded. Evidence proves what happened.

## 1. System responsibilities

Separate decision-making from state changes.

### Orchestration layer

The orchestration layer determines:

- Which findings and assets are in scope.
- Whether a host is eligible for a change.
- Which change record and approvals authorize execution.
- When a maintenance window permits the work.
- Which rollout ring and batch a host belongs to.
- Whether health and failure thresholds permit rollout to continue.
- What result state and evidence should be recorded.

### Execution layer

Ansible or another approved configuration-management tool performs the approved changes and reports host-level results. Prefer idempotent, platform-specific modules over unbounded shell commands.

```text
Vulnerability data + CMDB + policy + change approval
                         |
                         v
                 Orchestration layer
                         |
             Approved eligible host batch
                         |
                         v
                   Execution tool
                  /              \
               Linux            Windows
               SSH               WinRM
```

The orchestrator answers, “Should this host be changed now, and under what controls?” The execution tool answers, “How should the host reach the approved state?”

## 2. Vulnerability intelligence and prioritization

Typical input data includes:

- Vulnerability or VIT identifier and CVE.
- Host identity, operating system, and installed package/version.
- Required fixed vendor package or configuration.
- Severity, CVSS, exploitability, and threat intelligence.
- Exposure, business service, environment, and asset criticality.
- First-seen date, assignment group, owner, and remediation SLA.

Correlate scanner findings with authoritative inventory, package state, ownership, business service, and change data. Do not patch every scanner record without validating applicability and scope.

Prioritization should consider the combined risk, not severity alone:

```text
Priority inputs:
  severity
  exploitability and active exploitation
  network exposure
  business and service criticality
  threat intelligence
  compensating controls
  remediation SLA
```

An internet-facing production service with a known-exploited vulnerability may require faster action than a similarly scored isolated development host. Use the organization’s approved risk model; do not treat the list above as an arithmetic formula unless a validated scoring model defines one.

## 3. Patch rings and progressive rollout

Promote hosts through rings only after the current ring passes its agreed validation gates.

```text
Lab / test
    ↓
Development
    ↓
Non-production
    ↓
Production canary
    ↓
Production batches
    ↓
Remaining production
```

Batch size should reflect service redundancy, cluster quorum, application capacity, workload dependencies, and recovery time. For a critical workload, a canary can be only a few representative hosts. Do not use a fixed host count for every service.

```text
Canary batch
    ↓
Validate host, service, and application
    ├── Pass: consider promotion to next ring
    └── Fail: stop rollout, preserve evidence, investigate
```

Define circuit-breaker policy before production execution. It may include a zero-tolerance canary failure rule and agreed maximum host count or failure percentage for later rings. Validate how the execution tool calculates thresholds, especially for unreachable hosts and hosts deliberately skipped.

## 4. Eligibility and pre-flight checks

A host should be eligible only when required controls pass:

```text
finding_confirmed
AND target_in_approved_scope
AND change_approved
AND maintenance_window_active
AND host_reachable
AND recovery_path_verified
AND required_owner_approval_present
AND cluster_capacity_sufficient
AND disk_space_sufficient
AND package_manager_and_repositories_healthy
AND no blocking incident, freeze, or conflicting change
```

Additional checks may include DNS, time synchronization, filesystem health, pending reboot state, package-manager locks, load-balancer state, monitoring health, and cluster quorum. A host that fails eligibility should usually be reported as `BLOCKED` or `SKIPPED` with a reason, not forced through remediation.

Pre-flight checks should be specific and measurable. For example, checking that mount facts exist is not a disk-capacity check; inspect the relevant filesystem and compare available capacity to an approved threshold.

## 5. Baselines and validation

Capture before-and-after evidence sufficient to identify the change and diagnose failure.

Examples of Linux baseline commands include:

```sh
uname -r
cat /etc/os-release
rpm -qa
yum history
df -h
systemctl --failed
systemctl list-units --type=service
```

Windows equivalents may include `Get-ComputerInfo`, `Get-HotFix`, `Get-Service`, and `Get-Volume`. Execute only commands approved for the environment and retain only necessary output, protecting sensitive host and configuration data.

Validation should cover multiple layers:

1. **Infrastructure:** host reachability, boot state, mounts, CPU/memory, and network.
2. **Operating system:** package/advisory state, required reboot, kernel state, and failed services.
3. **Application service:** relevant service state and health endpoint.
4. **Dependencies:** database, DNS, authentication, messaging, storage, and external APIs as applicable.
5. **Business function:** synthetic transaction or other service-owner-approved test where appropriate.
6. **Security outcome:** independent rescan confirms the vulnerable condition is gone or a governed exception explains it.

```text
Patch installed does not equal remediation successful.

Success requires:
  expected fixed state
  + vulnerability closure or approved exception
  + infrastructure and application health
  + traceable evidence
```

A successful playbook exit or HTTP 200 from one health endpoint is only one signal. Choose validation from the service’s failure modes and approved service-level objectives.

## 6. Failure handling and attribution

Assume partial failures at scale: connectivity, repository, dependency, reboot, service, application, or API failures can occur. Define failure policy and response before execution.

When a threshold is exceeded:

1. Stop promotion and prevent additional batches from starting.
2. Preserve execution logs and host-level results.
3. Identify affected and unaffected hosts.
4. Update the change record and open or update an incident if policy requires it.
5. Determine whether recovery is required.
6. Resume only after authorized review and a clear decision.

Use explicit result states:

```text
SUCCESS
FAILED
SKIPPED
BLOCKED
DEFERRED
ROLLED_BACK
PARTIAL_SUCCESS
```

Keep “not attempted” distinct from “attempted and failed.” A host outside an active maintenance window is not a patch failure. An unreachable host requires separate connectivity triage before assigning root cause.

## 7. ServiceNow and change management

Treat the change-management system as a production control plane, not merely a post-run comment store. Before execution, validate:

- The change exists, is approved, and has not been cancelled.
- Current time is inside the approved window.
- Target configuration items are associated with the change.
- Required technical and business approvals are present.
- There is no conflicting freeze or change.

If a required check fails, block production execution and report the reason explicitly.

After execution, record as required by policy:

- Start/end time and automation execution ID.
- Hosts attempted, successful, failed, skipped, and blocked.
- Validation and rescan results.
- Reboot and recovery/rollback status.
- Evidence location and relevant source revision.

Incident creation or update should follow organizational policy and avoid creating duplicate incidents on retries.

## 8. Observability and audit trail

Emit structured events in addition to human-readable logs. Use a correlation identifier to link the vulnerability, decision, change, pipeline, execution, host, validation, and final scanner result.

Example event shape:

```json
{
  "execution_id": "opaque-execution-id",
  "change_id": "approved-change-reference",
  "asset_id": "approved-inventory-reference",
  "ring": "production-canary",
  "action": "package_update",
  "result": "success"
}
```

Use controlled identifiers; avoid putting credentials, secrets, or unnecessary personal or infrastructure data in logs.

Useful measures include:

- Findings and hosts targeted, eligible, skipped, blocked, patched, or failed.
- Remediation duration and SLA compliance.
- Failure rate by cause and rollout ring.
- Reboot duration and application-health failures.
- Recovery actions and vulnerabilities remaining or reopened.

The audit trail should support a trace such as:

```text
Finding → risk decision → change → source revision → pipeline
        → execution → host/package change → validation
        → independent scan → final finding state
```

## 9. Idempotent execution and package scope

Prefer Ansible modules that express desired state, such as `ansible.builtin.dnf`, over unbounded shell commands where practical. However, `state: latest` can update a package to the latest version available in configured repositories; it is not automatically equivalent to “install only the vendor fix for this advisory.” Scope package names, versions, repositories, and advisory handling according to the approved remediation and test those semantics for the target distribution.

For retry safety, an initial execution may change state; a repeated execution against the already-remediated host should make no unnecessary change. Idempotency helps with retries, but does not replace independent security and application validation.

## 10. Reboots and recovery

Treat reboot as an explicit, controlled operation:

```text
Patch
  ↓
Reboot required?
  ├── No: validate
  └── Yes:
       drain traffic or workload
       verify remaining capacity and quorum
       reboot
       wait for host and management connection
       validate OS, service, and application
       restore traffic
       observe before proceeding
```

In clusters, patch and reboot nodes sequentially while maintaining capacity and quorum.

Define a workload-specific recovery path before the change. Options include package downgrade, image or VM restoration, configuration restoration, application rollback, traffic failover, or node replacement. Do not assume a package-manager transaction undo is safe for every kernel, dependency, database, schema, or application change.

## 11. Secrets and execution identity

Do not embed credentials in source control, playbooks, pipeline YAML, shell scripts, notebook cells, or logs. Use approved secret-management and identity systems, such as a cloud vault, HashiCorp Vault, Ansible Vault, or protected CI/CD secret store.

The automation runtime should receive only the permissions needed for the approved task. Prefer short-lived workload identity where supported, separate environments and credentials, and audit secret access.

## 12. Git, review, and CI/CD

Treat remediation code as production software. A controlled workflow should attribute changes to an author, source revision, pull request, reviewer, pipeline, and release.

```text
Feature branch
    ↓
Syntax and lint validation
    ↓
Static/security checks and tests
    ↓
Peer review and approval
    ↓
Merge and versioned release
    ↓
Controlled execution
```

A representative pipeline:

1. Validate playbooks, roles, and inventories.
2. Retrieve and reconcile vulnerability scope.
3. Check change approval and maintenance window.
4. Run pre-flight checks and classify host eligibility.
5. Remediate non-production.
6. Validate and obtain required promotion approval.
7. Remediate a production canary.
8. Validate and evaluate circuit-breaker signals.
9. Roll through approved production batches.
10. Run post-validation and independent rescan.
11. Store evidence and update change records.

Use manual gates when enterprise policy requires them. Pipeline retries must be safe and must not bypass change validation.

## 13. SLA lifecycle and reporting

Track timestamps for detection, assignment, scheduling, attempt, remediation, validation, and closure. This helps identify where an SLA delay occurred:

- Approval or maintenance-window delay.
- Host unavailable or connectivity failure.
- Repository or dependency issue.
- Application-owner deferral.
- Failed patch, health check, or recovery.
- Scanner validation delay.

Report by result state and cause so overdue findings are not automatically attributed to the execution team when remediation was blocked or never attempted.

## 14. Reference architecture

```text
Vulnerability scanner
        ↓
Vulnerability intelligence and asset reconciliation ← CMDB / ownership
        ↓
Risk and eligibility policy
        ↓
Remediation orchestrator ← ServiceNow / change approvals
        ├── Secrets and workload identity
        ├── Monitoring and event correlation
        └── CI/CD pipeline and reviewed remediation code
                         ↓
                 Ansible controller
                    /          \
                  SSH          WinRM
                   ↓             ↓
                 Linux        Windows
                    \          /
                 Host/service/application validation
                         ↓
                 Evidence and independent rescan
                         ↓
                 Reporting and change closure
```

The architecture is a reference, not a requirement to use every product listed. Define system ownership, API contracts, authorization boundaries, failure semantics, retention, and audit needs before selecting implementation details.

## 15. Incremental implementation roadmap

### Phase 1 — Execution foundation

Build and test Linux and Windows remediation roles with prechecks, package or update handling, reboot coordination, post-checks, and structured per-host results. Confirm the authoritative configuration-management owner to avoid conflicting controllers.

### Phase 2 — Orchestration

Add inventory selection, vulnerability-to-host reconciliation, patch rings, eligibility policy, batch controls, failure thresholds, and explicit result states.

### Phase 3 — Enterprise integration

Integrate vulnerability-management data, CMDB and ownership, ServiceNow/change controls, secrets management, and monitoring.

### Phase 4 — CI/CD

Add Git-based review, automated lint and tests, environment promotion, approval gates, execution identity, and evidence retention.

### Phase 5 — Closed-loop remediation

Correlate finding → authorization → execution → validation → independent rescan. Close a finding only when the scanner confirms remediation or an approved, time-bound exception accounts for the residual risk.

## Operating principle

The goal is not merely to automate `yum update` or `dnf upgrade`. It is to build a controlled lifecycle:

```text
Detect → assess → prioritize → authorize → pre-check → canary
       → remediate → reboot if required → validate → observe
       → recover if required → capture evidence → update records
       → independently verify vulnerability closure
```

Every remediation should be able to answer:

1. Why was this host changed?
2. Who or what authorized the change?
3. Exactly what changed?
4. How do we know the service remained healthy?
5. What evidence proves remediation succeeded?
