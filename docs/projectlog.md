# Visioball project log

## 12 September 2026 — Analysis plan

- Contribution: I defined research questions for the server platform,
  information flows, quality requirements and CDN integration.
- Approach and reasoning: I planned DOT field interviews for user needs, library
  research for existing approaches, workshop mapping for integration, lab
  experiments for delivery performance and showroom reviews for feedback.
  Combining these methods should connect technical choices to actual needs.
- Result: Analysis contains a research plan and comparison criteria. It does not
  yet contain completed stakeholder research or CDN measurements.
- Evidence: Analysis, dated 12 September and committed on 19 September; Smart
  Audio Control for the Visiobal; The DOT Framework.
- Outcomes: Analysis and Professional Standard.
- Next step: confirm users and the first social workflow, then gather findings
  and measurable acceptance criteria.

## 19 September 2026 — Deployment advice

- Contribution: I proposed a managed CDN and protected origin for the public
  platform, with caching for explicitly public assets and an API cache bypass.
- Approach and reasoning: I compared direct-origin delivery with CDN delivery
  using documented capabilities and performance, security, cost and maintenance
  trade-offs. This supports a reasoned infrastructure proposal.
- Result: Advice on application deployment identifies Cloudflare as a candidate.
  Provider selection, stakeholder acceptance and measured benefits remain open.
- Evidence: Advice on application deployment; Analysis.
- Outcomes: Advice, Analysis and Design.
- Next step: establish traffic and budget assumptions, compare suitable options
  and measure origin-only delivery against CDN delivery.

## 20 September 2026 — Game API design

- Contribution: I defined game creation and retrieval, separate audio and image
  uploads, and the fields connecting uploaded content to game definitions.
- Approach and reasoning: I separated functional requirements from the HTTP
  contract so app integration and backend validation can use explicit behaviour.
- Result: the design describes four operations, validation, errors and planned
  acceptance checks. Stakeholder review remains outstanding.
- Evidence: Game API functional design; Game HTTP API specification. The
  functional design is dated 20 September; the specification is dated 19
  September. API design commits are recorded on 20 September.
- Outcomes: Design and Analysis.
- Next step: review the upload-to-game workflow with the app team and confirm
  ownership of game-definition validation and hardware constraints.

## 27 September 2026 — Reported prototype validation

- Contribution: I documented a Go HTTP API prototype using PostgreSQL for games
  and Alarik for object storage, with persistent local Compose services.
- Approach and reasoning: HTTP API prototype describes DOT library research and
  lab checks using real storage services to verify contract behaviour,
  persistence and dependency failures.
- Reported result: that document records 47 HTTP checks, media byte comparisons,
  build and configuration checks, restart persistence and outage checks as
  passing on 27 September. The document was committed on 4 October.
- Evidence: HTTP API prototype, which references server/src, tests/api.sh,
  tests/persistence.sh and tests/unavailable.sh.
- Validation limit: the referenced server and tests directories are absent from
  this checkout. These are documented historical results, not independently
  verified results or a currently runnable prototype here.
- Outcomes: Realization and Manage and control; supporting material for Analysis
  and Professional Standard.
- Next step: locate the implementation and original test evidence, record their
  version and location, and reconcile older design statements that say the API
  has not been implemented. Production monitoring and recovery remain open.

## 29 September 2026 — Teacher feedback

- Contribution: I discussed my Visioball research with Martin Ederveen.
- Approach and reasoning: I sought feedback on feasibility and operating
  conditions to identify gaps in the research and infrastructure assumptions.
- Result: Teacher feedback discussion records questions about BLE file transfer,
  reliability, end users, redundancy, blockchain, peer-to-peer and moderation.
  These are investigation topics, not selected technologies.
- Evidence: Teacher feedback discussion, dated 29 September and committed on 4
  October.
- Outcomes: Analysis and Professional Standard; possible Personal Leadership
  evidence once I record my response and reflection.
- Next step: clarify users and operating conditions, investigate communication
  and moderation needs, and record how the feedback changes my work.

## Portfolio coverage and gaps

- Analysis: research questions and methods are documented; stakeholder findings,
  completed comparisons and triangulated conclusions still need evidence.
- Advice: deployment advice exists as a proposal; measured support and
  stakeholder response are missing.
- Design: functional and HTTP designs exist; review feedback and resulting
  revisions need recording.
- Realization: implementation and test results are reported; the referenced code
  and original validation artifacts need locating.
- Manage and control: local persistence and outage checks are reported;
  monitoring, backup recovery and operational communication remain gaps.
- Professional Standard: methodological planning and teacher feedback provide
  supporting material; stakeholder involvement and relevant ethical,
  intercultural and sustainability considerations need further evidence.
- Personal Leadership: personal goals, actions, reflections and demonstrated
  progress are not yet recorded. Feedback alone does not establish achievement.
- Confirm whether internship or graduation expectations apply to Professional
  Standard and Personal Leadership, and any portfolio submission requirements.
- These records track evidence and gaps; they do not claim outcome achievement.
