# Following up on technical feedback

## Context

On 29 September 2026, I discussed my Visioball research with Martin Ederveen.
The discussion covered communication reliability, BLE file transfer, the intended
users, redundancy, alternative technologies and content moderation. Teacher
feedback discussion records these topics and my planned next steps.

My role focuses on infrastructure and backend development. These questions affect
which responsibilities belong to the server, which belong to the app and ball,
and whether the proposed platform meets an actual need. This document turns the
recorded feedback into a follow-up plan. It does not report completed research
or stakeholder approval.

## Recorded contribution

- I discussed my research with a teacher and recorded the technical questions
  raised, rather than treating the initial platform direction as settled.
- I documented the need to clarify users and operating conditions before
  investigating communication, infrastructure and moderation requirements.
- The discussion provides evidence of seeking feedback. It does not establish
  that the client agrees with the proposed social features or architecture.
- My supporting artifact is Teacher feedback discussion. Analysis and Advice
  on application deployment provide the wider research and infrastructure context.

## Follow-up approach

I propose the following activities to turn the feedback into decisions supported
by evidence. Each method addresses a different uncertainty; none of these
follow-up activities is recorded as completed here.

| Feedback topic | Planned activity and reasoning | Intended artifact |
| --- | --- | --- |
| Intended users and operating conditions | Use DOT field interviews with the client and representative users to establish who operates the app, where the ball is used and what connectivity is available. | Confirmed use scenarios and requirements. |
| BLE transfer of large files | Review the actual hardware interface with the app and hardware contributors, then use a DOT lab experiment with representative files if file transfer is required. Measure completion time and failures. | Interface constraints and a reproducible transfer report. |
| Reliability and redundancy | Map failure scenarios with the team using a DOT workshop. Identify which activities must continue when the internet, backend or ball connection fails. | Responsibility diagram and prioritized recovery requirements. |
| Blockchain and peer-to-peer | Use DOT library research to assess whether either approach solves an identified requirement. Compare complexity, maintenance and resource use with a simpler server approach. | An options comparison with reasons to retain or reject each option. |
| Misuse and moderation | Discuss plausible misuse of shared audio and images with stakeholders and review the proposed upload workflow. Establish who can publish, report and remove content. | Proposed content rules, responsibilities and unresolved decisions. |

- I will record sources, participants, constraints and contradictory findings.
  A technology suggestion is an option to investigate, not an instruction to
  adopt it.
- I will connect each recommendation to a requirement and its supporting
  findings, then ask the relevant stakeholder to review the conclusion.
- I will record whether feedback led to a change, further investigation or no
  change, with the reason and the affected artifact.

## Responsible decisions

- Ethical considerations: I plan to clarify consent and visibility for uploaded
  content, possible misuse of audio, and responsibility for moderation. The
  public demo upload setup described in HTTP API prototype does not establish
  suitable rules for a shared service.
- Stakeholder representation: I need to distinguish feedback from a teacher,
  technical contributors and actual users. Each contributes a different
  perspective; a technical review alone cannot confirm user needs.
- Intercultural considerations: I plan to ask whether language or cultural
  differences affect shared instructions, sound interpretation and moderation.
  I have not yet collected evidence about these differences in the user group.
- Sustainability: I plan to compare storage growth, repeated transfers and
  maintenance effort when evaluating delivery approaches. CDN use or a
  decentralized design should not be described as more sustainable without
  supporting evidence.

## Review and communication

- I plan to bring a short findings summary to the app and hardware contributors
  and the relevant challenge stakeholder. It will separate confirmed needs,
  measured results, proposals and remaining questions.
- For each decision, I will record the reviewer and role, date, evidence,
  alternatives, reasoning, feedback and next action.
- I will update the affected analysis, design or advice document after a review
  and record the change in Visioball project log.
- A follow-up review should check whether the revised recommendation resolves
  the original concern. No such review result is currently recorded.

## Evidence and remaining work

- This activity supports Professional Standard through feedback, methodological
  research planning, responsible decision-making and stakeholder communication.
  It also provides input for Analysis and Advice.
- Current result: the teacher discussion is documented and the follow-up
  activities are specified. Research findings, stakeholder responses and
  validated decisions remain missing.
- My next step is to confirm users and operating conditions with the relevant
  stakeholders, then prioritize the investigations with the team.
- I still need to record my own reflection after carrying out the follow-up:
  what changed in my reasoning, how I handled conflicting input and what I
  would improve in the next review.
- The applicable internship or graduation assessment level remains to be
  confirmed. This document provides supporting evidence, not a claim that the
  full Professional Standard outcome has been achieved.
