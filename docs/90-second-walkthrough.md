# 90-second portfolio walkthrough — recruiter edition

**Format:** Real screen recording with voiceover and captions. **Status:** Script ready; no finished recording has been verified. The flagship rejection path was rehearsed in a live desktop browser on December 28, 2026. [Observed result and scope](demo-readiness.md).

## Prepare before recording

Open a clean browser window with only these public tabs, in order:

1. [Portfolio home](https://ashtoncodes316.github.io/AshtonCodes316/)
2. [Control Room](https://ashtoncodes316.github.io/AshtonCodes316/control-room/) — reset to the default customer onboarding scenario.
3. [Public governance proof](https://github.com/AshtonCodes316/AshtonCodes316/blob/main/examples/mk-governance/README.md) and [test history](https://github.com/AshtonCodes316/AshtonCodes316/actions/workflows/public-proof.yml) — choose a completed run if showing a result.
4. [One-page recruiter profile](https://ashtoncodes316.github.io/AshtonCodes316/recruiter-one-pager.html).

Disable notifications; hide bookmarks, personal accounts, and private project tabs. Capture at a readable resolution and use fictional examples only.

## Shot list and narration

| Time | Screen action | Suggested narration |
|---|---|---|
| 0–12s | Portfolio home; point to the Control Room link. | “I'm Ashton Simmons, a CIS student combining business operations experience with AI implementation and workflow automation projects.” |
| 12–30s | Control Room: choose **Customer onboarding: provision access**. Click Start simulation, then Continue simulation three times. Show the disabled Continue button and AWAITING HUMAN DECISION. | “This is a browser-only simulation. A worker proposes an action, but the human approval gate blocks the workflow.” |
| 30–50s | Click Reject simulated action. Click Continue simulation twice, then show STOPPED — SIMULATED REJECTION and the HUMAN_DECISION, EVIDENCE, RESULT records. | “I test the rejection path, not just the happy path. The workflow closes without an external action, and the audit trail records why.” |
| 50–72s | Switch to the public Python governance README and CI history. Highlight the documented commands, test coverage and limits. | “This separate Python example makes the approval and failure-handling rules inspectable and reproducible. It is educational code, not the private runtime or live AI.” |
| 72–90s | Show the one-page profile and LinkedIn link. | “My focus is helping teams implement and support reliable, explainable automation. The public source and case studies are available if you'd like to explore further.” |

## Preflight and acceptance

- [ ] Rehearse the default scenario and confirm Continue is disabled before the decision.
- [ ] Observe the rejection status and seven events. If the behavior differs, stop and investigate instead of editing around it.
- [ ] Optionally download the simulation JSON and inspect it locally; do not claim the export was verified unless the actual file is checked.
- [ ] If showing a Python test run, use the exact public directory, command and observed result; otherwise label the linked CI as dated evidence.
- [ ] Record the actual screens with no generated substitutes or visible private source, credentials, notifications or personal records.
- [ ] Review the complete video for readable text, captions, correct links, accurate narration and approximately 90-second duration.
- [ ] Before publishing, confirm the actual video file plays and the public link opens without requiring a login. Add the verified link to the recruiter guide only after that check.

A reviewer should see a business problem, a human approval boundary, a negative outcome, inspectable evidence, and a clear statement of scope. A script or animated mockup is not a video of actual behavior.

[Back to recruiter quick start](recruiter.md) · [Demo readiness](demo-readiness.md)
