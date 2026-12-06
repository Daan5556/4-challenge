# Manage and control of the Visioball platform

## Purpose and scope

- I focus on controlling changes, operating the backend, monitoring its behaviour
  and improving reliability using recorded results. This supports the Manage
  and control learning outcome.
- My contribution covers the proposed server platform, game storage, uploaded
  media and infrastructure. Local app-to-ball communication remains an
  integration dependency, not a service operated by my backend.
- Reliable storage and content delivery can support sound and settings selection
  in the app. The server and social features remain an extension to the original
  challenge, pending stakeholder agreement.
- This document separates previously reported work from proposed procedures.
  It does not establish a production deployment or achievement of the outcome.

## Current evidence

- HTTP API prototype records my use of Go, PostgreSQL, Alarik and Docker Compose
  for a controlled local prototype. These are prototype choices, not a confirmed
  production architecture.
- The document describes loopback-bound services, persistent named volumes,
  configuration variables and an Alarik image pinned to a tested digest. These
  measures support controlled configuration and repeatable local operation.
- It reports successful restart persistence and dependency outage checks on
  27 September 2026. Failed writes returned 503 rather than reporting success.
- It also reports 47 HTTP checks, media byte comparisons, build checks and
  configuration validation. These provide a documented basis for regression
  checks before changes are accepted.
- The referenced server and tests directories are absent from this checkout.
  I still need to locate the implementation version and original test output.
  The reported checks have not been repeated for this document.
- Monitoring, backup recovery, load behaviour, production deployment and
  stakeholder review are not yet validated. Persistent volumes alone do not
  demonstrate backup or disaster recovery.

## Change control

- Proposed approach: I record each backend or infrastructure change with its
  purpose, affected requirements, risks, validation and recovery steps.
- I keep the API contract, configuration and operational instructions aligned
  with the implementation. I record the source revision and dependency versions
  so a test result can be traced to the version tested.
- Before changing API behaviour, I review the effect on the app with its
  contributor. I document agreed changes to requests, responses and errors.
- Before a release, I plan to run build and configuration checks, relevant API
  checks and storage checks affected by the change. I record failures and fixes
  before considering the release ready.
- I plan to retain a known working version and describe how to restore it.
  Database or storage changes require a separate recovery plan; reverting code
  alone may not restore compatibility.
- Automated pipelines and review enforcement are not demonstrated by the
  available evidence and remain work to verify or implement.

## Commissioning and operation

- Proposed approach: I first restore a reproducible local environment from the
  implementation and instructions described in HTTP API prototype.
- I check configuration and storage availability before starting the API, then
  exercise game creation, retrieval and media upload/download with demo data.
- I record the environment, version, date, expected behaviour and actual result
  for each commissioning check.
- I use ordinary service stops and restarts when testing persistence. Removing
  storage volumes deletes data and is not part of an ordinary restart procedure.
- Before a shared deployment, I need agreed access rules, credentials handling,
  hosting, media visibility and operational ownership. The documented prototype
  has public demo uploads and no application authentication.
- I propose a release record containing the deployed version, configuration
  changes without secrets, check results, known limits and recovery instructions.

## Monitoring

The following monitoring is proposed; no dashboards or alerts are currently
demonstrated in the available evidence.

| Area | What I plan to observe | Purpose and response |
| --- | --- | --- |
| API | Request counts, error rates and response times per operation | Identify failures or slow operations and compare them with a baseline. |
| Dependencies | Database and object-storage availability | Distinguish application errors from unavailable storage and verify recovery. |
| Capacity | Stored bytes, available disk space and upload failures | Identify growth before storage prevents new writes. |
| Resources | CPU, memory and concurrent upload behaviour | Investigate bottlenecks and assess the prototype's resource limits. |
| Content delivery | Download failures, transfer volume and, if introduced, CDN cache behaviour | Check whether media remains available and whether caching improves delivery. |

- I plan to agree response-time, availability and capacity thresholds with the
  team after measuring a representative baseline. No service targets are agreed
  in the current documents.
- I propose logs containing timestamps, operation, status, duration and a request
  identifier. Logs should exclude credentials and complete submitted game data.
- I still need to select monitoring tools, retention, review frequency and who
  responds to alerts. I will check that monitoring detects a deliberate local
  dependency failure before treating it as operational evidence.

## Incidents and recovery

- Proposed procedure: I record the time, affected operations, symptoms and
  impact, then inspect application and dependency status.
- I preserve useful logs, identify the likely cause and restore the dependency
  or last working configuration. I record the action and its result.
- After recovery, I verify game retrieval and media downloads, then a controlled
  write. A restarted process alone does not demonstrate restored service.
- I communicate the affected functionality, current status and any required app
  action to the team, then record the cause and preventive follow-up.
- I plan a backup-and-restore experiment covering both game records and uploaded
  objects. I will restore into an isolated environment and check that saved media
  references still resolve and downloaded bytes match.
- Acceptable data loss, recovery time, backup frequency and retention need
  agreement before selecting a backup procedure. No restore result is recorded.

## Optimization

- I plan to establish a baseline using representative game requests and media
  files. I will record request volume, file sizes, duration, failures and resource
  use so comparisons can be repeated.
- I will change one relevant factor at a time and repeat the same workload.
  Improvements need measurements and a check for regressions in correctness.
- CDN integration remains part of infrastructure research. Cloudflare is a
  candidate; no provider or services have been selected.
- Advice on application deployment proposes comparing origin-only delivery with
  CDN delivery for explicitly public assets while bypassing shared API caching.
  I plan to distinguish cold and warm cache results and compare origin traffic,
  delivery time, failures and cost assumptions.
- These are planned DOT lab experiments. They do not yet demonstrate performance
  gains, reduced cost or an agreed production setup.

## Stakeholder communication

- I plan to review changes affecting integration with the app and hardware
  contributors, and operational priorities with the relevant project stakeholder.
- Before a demonstration, I will share the available version, supported workflow,
  known limitations and any planned service interruption.
- For reviews, I will record the date, participants, feedback, decision and follow-up
  owner. Teacher feedback discussion already raises reliability, operating
  conditions and redundancy as topics requiring investigation.
- Operational review and handover feedback are still missing. Planned
  communication is not evidence that a review has taken place.

## Portfolio evidence and next steps

- My existing supporting artifacts are HTTP API prototype, Game HTTP API
  specification, Advice on application deployment, Teacher feedback discussion
  and Visioball project log.
- My approach combines documented configuration control with proposed DOT lab
  checks for failure, recovery and optimization. Reviews should establish whether
  the operating procedures meet the team's needs.
- First, locate the implementation and original validation artifacts, identify
  their version and reconcile the design's outdated implementation status.
- Next, reproduce startup, persistence and outage checks and save the actual
  results with their environment and source revision.
- Then, implement a small monitoring setup and perform an isolated restore test.
  Record findings before claiming either capability works.
- Finally, review the procedures with the team and record feedback, changes and
  my reflection on what improved or still needs attention.
- For each activity, I will record my contribution, reasoning, result, supporting
  artifact, validation and relevant learning outcomes in Visioball project log.
  This document primarily supports Manage and control; measurements may also
  support Analysis and Advice, checks support Realization, and documented reviews
  support Professional Standard. Personal Leadership needs my own reflection.
