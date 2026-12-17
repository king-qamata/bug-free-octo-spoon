# Baseline application change automation

**Related work:** IVDI-5323  
**Status:** Proposed implementation guide based on the related HLD screenshots  
**Initial scope:** Windows monthly patching changes; Linux requires separate
deployment and ticket flows

## Purpose

Define an end-to-end process for application teams to request updates to
baseline agents deployed through Tanium Deploy, and for IVDI to coordinate
those updates with the monthly patch schedule and ServiceNow change paperwork.

The ServiceNow change must explicitly identify the baseline application
updates before submission. The HLD states that a Confluence link is no longer
sufficient and that submitted change text cannot be modified.

This is a design and implementation guide, not a verified code patch. The
automation repository and downstream AAP job are not present in this workspace.
Confirm file paths, task ordering, existing change-task APIs, and local
conventions in the source repository before implementing the examples.

## What the related screenshots establish

- An application team initiates a baseline update request through a ServiceNow
  request (the wire diagram labels it an RITM).
- The application team owns the software/package, testing, and rollback.
  IVDI owns deployment targeting, schedule coordination, and change paperwork.
- The intake must capture the application name, operating system, installer
  details, contact, package readiness, and rollback capability.
- Windows and Linux require separate deployments and tickets.
- The application team creates or updates the Tanium software package and
  validates the update through assigned CTASKs.
- IVDI creates a deployment targeting the appropriate patching groups and
  aligns it to the monthly maintenance schedule.
- A deployment remains in place for future monthly cycles until removed. A
  package version update may therefore affect a standing deployment.
- The wire diagram and notes expect separate implementation and validation
  CTASKs for each baseline app.

The images also contain unresolved or conflicting design notes. These are
called out below as decision gates; do not encode them as settled behavior.

Source images: [HLD overview and workflow](../tickets/related/image.png),
[intake fields and steps](../tickets/related/image%20%281%29.png),
[baseline-app wire diagram](../tickets/related/image%20%282%29.png), and
[change-record integration and open decisions](../tickets/related/image%20%283%29.png).

## Proposed end-to-end workflow

```mermaid
flowchart TD
    A[App team submits ServiceNow RITM] --> B[Prerequisite gate: package created and tested]
    B --> C{OS and package details complete?}
    C -- No --> X[Return request for missing information]
    C -- Yes --> D[IVDI validates target groups and schedule]
    D --> E[Populate monthly change text before submission]
    E --> F[Create per-app implementation and validation CTASKs]
    F --> G[Create or schedule Tanium deployment]
    G --> H[Run during approved patch window]
    H --> I[App team validates each app via its CTASK]
    I --> J{Validation successful?}
    J -- Yes --> K[Complete tasks; retain standing deployment]
    J -- No --> L[App team rolls back affected app]
    L --> M[IVDI cancels or disables affected deployment schedule]
```

**Sequencing gate:** The HLD's numbered workflow updates the change before
creating the deployment, while its wire diagram validates/creates the
deployment before showing monthly changes created. The safe invariant is:
**the deployment must not execute until the approved change contains the
baseline update and the required CTASKs.** The change-management and Tanium
owners must agree whether to create the deployment object before or after
change submission, and when its schedule is enabled.

## Roles and responsibilities

| Owner | Responsibilities |
|---|---|
| Application team | Provide accurate package/version details; create or update and test the package; provide installer and rollback information; own app validation and rollback. |
| IVDI / automation team | Validate request completeness; select patching groups and schedule; update monthly change text; create and coordinate deployment and change tasks. |
| Change owner / approver | Confirm required change content, approval timing, task sequencing, and production change controls. |
| AAP / automation owner | Confirm how RITM fields reach the playbook and how job outcomes are recorded. |
| Confluence owner | Resolve the HLD's conflicting Confluence/attachment notes before any integration work. |

IVDI facilitates deployment and change coordination; it does not become the
software owner. Package testing and application rollback remain with the
application team.

## Intake and prerequisite requirements

The related HLD calls for two forms, one of which is a prerequisite form. The
exact form design and the connection between the forms are not fully specified.
Treat the following as required intake data and confirm which form collects
each field:

| Field | Requirement |
|---|---|
| Application name | Required; use the application team's supported product name. |
| Operating system | Required; Windows and Linux are separate deployments and tickets. |
| Target version | Required; identify the intended package version. |
| Installer/update method | Required; record whether an offline installer/script is available and its type (for example PowerShell, executable, or MSI). |
| Application team contact | Required; named contact and email for implementation/validation CTASK assignment. |
| Tanium package readiness | State whether the package already exists or must be created/updated. |
| Package test evidence | Required prerequisite before IVDI schedules deployment. |
| Rollback method | Required; application team confirms rollback to the prior version is available and tested. |
| Target groups and schedule | IVDI confirms the appropriate patching groups and maintenance window. |
| Request/change references | Preserve the RITM, resulting change number, and per-app task references for traceability. |

**Prerequisite gate:** Do not schedule production deployment until the package
is created/updated and tested, the target version is known, and the application
team has provided a rollback procedure.

## Data contract for automation

The HLD indicates that the ServiceNow RITM is the intended request channel.
It does **not** show how the RITM data is transferred into AAP. Confirm the
integration or operator handoff before implementation; do not assume direct
Tanium lookup or a particular AAP survey/extra-vars source.

Use the established `baseline_apps` contract for the change text:

```yaml
baseline_apps:
  - name: "Example Agent"
    version: "2.4.1"
```

- `baseline_apps` is a list of app mappings.
- Every entry requires non-empty string `name` and `version`.
- An absent value defaults to `[]`; an empty list means no baseline updates are
  included in this run. The request owner must distinguish that from an
  incomplete required request.
- Keep any additional intake attributes (OS, RITM, contact, package status,
  rollback reference) in the agreed request/task model. Add them to the
  automation schema only when their consumer and ownership are confirmed.
- Never store secrets in app data or commit live request data to Git.

### Multiple applications and operating systems

Allow multiple app entries in a Windows monthly change only if the HLD owners
confirm that batching is operationally supported. Regardless of batching,
create distinct implementation and validation CTASKs for each app, assigned to
the responsible application team. This preserves independent ownership and
validation evidence.

Create separate deployment and ticket/change paths for Windows and Linux.
Do not pass Windows app data into `main_linux` until Linux parity and its
separate workflow are approved.

## Implementation guide

### Step 1 — Confirm architecture and decisions

Before editing code, answer and record:

1. How does an approved ServiceNow RITM become the `baseline_apps` input to the
   monthly automation?
2. Is the prerequisite a separate form or a required section/status on the
   RITM? Which state indicates “package created and tested”?
3. Can multiple apps be included in one monthly change, and are their Tanium
   deployments independent?
4. Is the Tanium deployment created before change submission but held inactive,
   or created only after the change exists? What prevents execution before
   change approval?
5. In what order are implementation and validation CTASKs assigned and
   completed? The HLD note says validation tasks may need to occur early enough
   to allow rollback before other application teams validate after patching;
   the operational meaning and exact order need owner confirmation.
6. Is there a 30-minute delay between baseline deployment and patching? The
   screenshot presents this as a question, not an approved requirement.
7. Does Confluence have any role after the change-text decision? The diagram
   shows a Confluence page attached, while the change-integration notes say a
   Confluence link is unacceptable and strike out the PDF-export option.
8. Which baseline agents are approved for the initial rollout? The notes list
   VMware Tools, Dynatrace, Splunk, Nessus, and Defender as roadmap candidates,
   not as confirmed rollout scope.

**Gate:** Obtain decisions from the ServiceNow, AAP, Tanium, change-management,
and application-team owners before implementing the corresponding behavior.

### Step 2 — Inspect the automation repository

Locate and trace:

| Repository item | Inspection task |
|---|---|
| `ivdi_monthly_patching_change_automation.yml` | Find platform selection, environment loop, Windows role include, Linux `main_linux` include, and ordering of all create tasks. |
| `change_automation` role | Identify where change creation, implementation/validation CTASKs, and deployment tasks are invoked. |
| `roles/create_change/templates/description.j2` | Verify this is the selected Windows description template. |
| `roles/create_change/templates/imp_plan.j2` | Verify this is the selected Windows implementation-plan template. |
| `change_data` construction | Determine which fields feed the ServiceNow request and when templates render. |
| CTASK creation tasks | Learn the supported task schema, parent change linkage, assignment, ordering, and per-app loop pattern. |
| Tanium deployment automation | Determine create/update, schedule enable/disable, target group, persistence, and cancellation behavior. |
| `confluence_chg_data` and downstream AAP job | Inspect only if Confluence remains an approved requirement; verify both payload producer and consumer. |

Do not modify code based only on screenshots or inferred line numbers.
Follow local naming, tests, module versions, and existing error handling.

### Step 3 — Validate request data before side effects

Normalize the optional input and fail before any ServiceNow or Tanium
side-effecting task if its shape is invalid. Add validation to the parent
playbook before its Windows environment loop, adapting the platform condition
to actual repository values.

{% raw %}
```yaml
- name: Normalize baseline app input
  ansible.builtin.set_fact:
    requested_baseline_apps: "{{ baseline_apps | default([]) }}"

- name: Validate baseline app collection for Windows
  ansible.builtin.assert:
    that:
      - requested_baseline_apps is sequence
      - requested_baseline_apps is not string
      - requested_baseline_apps is not mapping
    fail_msg: "baseline_apps must be a list of application mappings."
  when: platform_type | lower == 'windows'

- name: Validate each baseline app record for Windows
  ansible.builtin.assert:
    that:
      - item is mapping
      - item.get('name', '') is string
      - item.get('name', '') | trim | length > 0
      - item.get('version', '') is string
      - item.get('version', '') | trim | length > 0
    fail_msg: >-
      Each baseline_apps entry must include non-empty string name and version.
  loop: "{{ requested_baseline_apps }}"
  loop_control:
    label: >-
      {{ item.get('name', 'invalid entry')
         if item is mapping else 'invalid entry' }}
  when: platform_type | lower == 'windows'
```
{% endraw %}

Also enforce the request-level prerequisites before deployment: confirmed OS,
contact, package readiness/testing, target group/schedule, and rollback
readiness. Implement those checks against the actual intake schema; the example
above validates only the `baseline_apps` name/version contract.

### Step 4 — Build the display fact before including the role

Build a single formatted string before the Windows include-role call. The
templates should consume `baseline_apps_description`; do not maintain a second,
independent formatting loop inside each template.

{% raw %}
```yaml
- name: Build baseline application details
  ansible.builtin.set_fact:
    baseline_apps_description: |
      Baseline application updates:
      {% for app in requested_baseline_apps %}
      - {{ app.name | trim }}: {{ app.version | trim }}
      {% endfor %}
  when:
    - platform_type | lower == 'windows'
    - requested_baseline_apps | length > 0
```
{% endraw %}

When there are no apps, this fact is undefined. Template references must use
`default('')` or an explicit defined check.

### Step 5 — Pass data into the Windows role

Add these variables to the existing Windows `include_role` call while
preserving its loop and other variables:

{% raw %}
```yaml
- name: Include change automation for Windows
  ansible.builtin.include_role:
    name: change_automation
  vars:
    current_env: "{{ env }}"
    baseline_apps: "{{ requested_baseline_apps }}"
    baseline_apps_description: "{{ baseline_apps_description | default('') }}"
```
{% endraw %}

Do not wire the Linux role until separately approved.

### Step 6 — Render app names and versions in the ServiceNow change

In the Windows-selected description template, render the baseline summary
before the ServiceNow create request:

{% raw %}
```jinja
{% if baseline_apps_description is defined and baseline_apps_description %}

{{ baseline_apps_description | trim }}
{% endif %}
```
{% endraw %}

Add the same section to the Windows implementation-plan template only after
the change owner approves its placement. Keep it as an additional activity,
not a replacement for patching steps. Do not invent installer commands or
deployment timing in the template.

### Step 7 — Create separate CTASKs per app

The HLD explicitly calls for implementation and validation CTASKs per baseline
app. Extend the existing ServiceNow task-creation pattern rather than
representing all app work only as free text.

At a minimum, each app needs:

1. An implementation CTASK linked to the monthly change and assigned to the
   application team's responsible contact/group.
2. A validation CTASK linked to the same change and assigned to the application
   team, with an agreed validation outcome and due point in the schedule.
3. The app name/version and request reference in the task context so multiple
   app tasks are distinguishable.

Illustrative task loop only; use the repository's actual module and field
schema:

{% raw %}
```yaml
- name: Create implementation and validation tasks per baseline app
  ansible.builtin.include_tasks: create_baseline_app_tasks.yml
  loop: "{{ requested_baseline_apps }}"
  loop_control:
    loop_var: baseline_app
    label: "{{ baseline_app.name }} {{ baseline_app.version }}"
```
{% endraw %}

The included task should create the two task types separately and preserve
their identifiers/results. Confirm task ordering and whether validation runs
during the maintenance window or after patching. Do not collapse all apps into
one CTASK if independent implementation/rollback tracking is required.

### Step 8 — Coordinate the Tanium deployment

Use existing deployment automation and approvals. Verify target groups are
the intended patching groups, schedule matches the monthly maintenance window,
and the deployment cannot run before the change is approved and its app-update
text/tasks are present.

The HLD says standing deployments remain until removed; therefore define who
owns removal, how package version updates affect the standing deployment, and
how an application team's request is reconciled when an agent is retired.
Do not assume that changing a package is isolated to one change cycle.

### Step 9 — Resolve Confluence and attachment behavior

The latest related screenshots conflict:

- The wire diagram includes a “Monthly CHGs Created with Confluence Page
  Attached” step.
- The change-integration notes state a Confluence link is no longer acceptable,
  require agent updates in the Windows monthly change itself, and strike
  through the PDF-export-and-attach option.

Treat the ServiceNow change text as the confirmed minimum requirement. Ask the
HLD/change owner whether the Confluence page is still updated internally or
attached. Do not implement PDF export or make Confluence a substitute for
change text without a new decision.

If a Confluence payload is confirmed in the actual parent playbook, update
`confluence_chg_data` and its downstream AAP consumer together. Preserve
existing keys, maintain compatibility with older optional payloads, and test
the consumer. A payload-only change does not cause a page to render new data.

### Step 10 — Define failure and rollback behavior

- If intake or preflight validation fails, stop before creating a change,
  CTASKs, or deployment.
- If an app fails validation, the application team performs its tested rollback
  to the prior version.
- IVDI cancels or disables the affected deployment schedule as specified by
  the agreed Tanium procedure. Do not cancel a shared deployment containing
  other apps without assessing impact.
- Record the failure, rollback outcome, affected app, and deployment status
  against the existing change/tasks.
- If the change is created but a downstream AAP/Confluence step fails, retain
  the change number and reconcile/retry only the failed downstream action.
  Do not blindly rerun a non-idempotent create workflow.

## Testing and rollout

### Automated test cases

| Case | Expected result |
|---|---|
| `baseline_apps` missing or empty | Change creation follows the approved empty-list behavior; baseline section is omitted. |
| One valid app | Correct name/version appears in the Windows change and separate implementation/validation CTASKs are created. |
| Multiple valid apps | Each app is represented once in change text and has its own implementation and validation CTASKs. |
| Missing/blank app name or version | Preflight fails before ServiceNow or Tanium side effects. |
| Missing package readiness or rollback prerequisite | Request is blocked from scheduling/implementation according to agreed intake policy. |
| Windows and Linux requests | Separate deployment/ticket workflows; Linux remains unchanged in this implementation. |
| Failed app validation | Rollback responsibility and affected deployment cancellation are recorded; unrelated apps are not silently canceled. |
| Optional Confluence flow | Only if approved: new field renders and older payloads remain accepted. |

### Release stages

1. Run YAML syntax checks and the repository's `ansible-lint` configuration.
2. Run template tests for empty, one-app, and multiple-app cases.
3. Test invalid data and assert that no ServiceNow/Tanium create action starts.
4. Run an authorized non-production workflow with an approved test request.
5. Inspect the ServiceNow change text, per-app CTASK ownership, deployment
   targets/schedule, and AAP job result.
6. Validate the failure/rollback path in a safe test environment or tabletop
   exercise; never trigger a production rollback as a test.
7. Obtain application, change-management, IVDI, and automation-owner approval.
8. Promote through the existing environment order and monitor each stage.

Example checks (adapt paths and inventory to the actual repository):

```bash
ansible-playbook --syntax-check \
  ivdi_monthly_patching_change_automation.yml \
  -i inventories/test/hosts

ansible-lint \
  ivdi_monthly_patching_change_automation.yml \
  roles/change_automation \
  roles/create_change
```

Syntax checks do not render Jinja templates or prove ServiceNow/Tanium
behavior. Use the existing test runner and a controlled non-production run.

### Operational evidence and stop conditions

Record the RITM, AAP job ID, environment, change number, per-app CTASK numbers,
Tanium deployment/schedule identifier, validation result, and rollback or
failure outcome. Do not expose credentials in task output.

Stop rollout if the change text is missing, task ownership is wrong, package
readiness/rollback evidence is absent, target groups or schedule are incorrect,
or a duplicate/partial change may have been created. For a timeout after a
create request, check ServiceNow/Tanium state before retrying.

Rollback code by reverting variable wiring, fact construction, template, and
CTASK logic together. A code rollback cannot change already-submitted records;
coordinate amendments or cancellation with the change owner.

## Acceptance criteria

- [ ] ServiceNow request/prerequisite form ownership and AAP handoff are
  documented.
- [ ] Package has been created/updated and tested before production scheduling.
- [ ] Application name and target version appear in the Windows monthly change
  before submission.
- [ ] Separate implementation and validation CTASKs exist for each app and are
  assigned to the correct application team.
- [ ] Multiple-app batching, task order, and any 30-minute delay are resolved.
- [ ] Failed validation has an application-team rollback and IVDI deployment
  cancellation procedure.
- [ ] Standing deployment ownership and removal process are documented.
- [ ] Windows tests pass; Linux behavior remains unchanged unless separately
  approved.
- [ ] Confluence/PDF behavior is resolved and tested only if it remains in
  scope.
- [ ] Non-production change and task evidence is reviewed before production.

## GitHub Pages publishing

Place this page in the designated MkDocs repository under `docs/` and add it
to the existing `mkdocs.yaml` navigation:

```yaml
nav:
  - Home: index.md
  - Operations:
      - Baseline app change automation: baseline-apps-change-automation.md
```

Use the documentation repository's existing build, review, and GitHub Pages
deployment workflow. The current workspace has no MkDocs configuration or
Pages workflow, so it is not the publishing source of truth.
