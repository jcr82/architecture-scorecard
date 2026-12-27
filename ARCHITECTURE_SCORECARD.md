# Architecture scorecard

Use this file to review one application at a time. An AI coding tool drafts the scores from the code, and engineers who know the app confirm them.

| | |
| --- | --- |
| **Application** | |
| **Reviewed by** | |
| **Review date** | |
| **Commit or release** | |

## How to use it

1. Copy this file into the application's repo and fill in the table above.
2. Open the repo in your company-approved AI coding tool.
3. Paste in the [AI review prompt](#ai-review-prompt).
4. Check the draft with an engineer who knows the app. Start with scores of 1 or 2 and everything under Security.
5. Answer the [questions for the team](#questions-for-the-team), then update the scores and commit the file.

If the UI, API and infrastructure are in separate repos, give the tool access to all of them or run the prompt in each one and combine the results.

> **Before you commit:** the finished file may describe security weaknesses. Keep it in a private repo, and leave out secrets, customer data and exploit details.

## Scoring

| Score | Meaning |
| --- | --- |
| 1 | Serious gap: missing, or creating risk now |
| 2 | Weak: partly in place, with important gaps |
| 3 | Acceptable: works, with known improvements to make |
| 4 | Good: consistent, with only minor gaps |
| 5 | Strong: consistent, tested and documented |
| Not scored | Not enough evidence yet |

**Confidence** is High when the code or a report proves the score, Medium when the evidence is partial, and Low when it needs checking with the team.

## Scorecard

| # | Area | What good looks like | Score | Confidence | Evidence | Next step |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Baseline | React, Java and library versions are all supported | | | | |
| 2 | Baseline | Incidents and failed releases are tracked and low | | | | |
| 3 | React UI | Components are small, typed and free of business rules | | | | |
| 4 | React UI | Pages load fast (Core Web Vitals, bundle size) | | | | |
| 5 | React UI | Screens meet WCAG accessibility standards | | | | |
| 6 | Java APIs | Controller, domain and data layers are separate | | | | |
| 7 | Java APIs | API contracts are documented and versioned | | | | |
| 8 | Java APIs | Timeouts, retries and failures are handled consistently | | | | |
| 9 | DynamoDB | Keys and indexes match real access patterns | | | | |
| 10 | DynamoDB | No avoidable scans, hot partitions or throttling | | | | |
| 11 | DynamoDB | Backups are on and a restore has been tested | | | | |
| 12 | Testability | Critical user flows have automated tests | | | | |
| 13 | Testability | Good mix of unit, integration and contract tests | | | | |
| 14 | Testability | The pipeline is fast and tests are not flaky | | | | |
| 15 | Security | The API checks authorization for each record | | | | |
| 16 | Security | IAM is least-privilege and secrets are managed | | | | |
| 17 | Security | Logs contain no PII or tokens | | | | |
| 18 | Security | Security scans can block a release | | | | |
| 19 | Operations | A request can be traced from UI to database | | | | |
| 20 | Operations | SLOs, alerts and runbooks are current | | | | |
| 21 | Operations | Key design decisions are recorded | | | | |
| 22 | AI-ready | APIs are well described and safe for an agent to call | | | | |
| 23 | AI-ready | Repos have clear docs and conventions for AI coding tools | | | | |
| 24 | AI-ready | Data is classified, with rules on what a model may see | | | | |

## Top 5 fixes

Security gaps and unsupported versions usually come first.

| Rank | Fix | Checks | Risk (H/M/L) | Value (H/M/L) | Effort (H/M/L) | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |

## AI review prompt

```text
You are reviewing this application's architecture. The stack is React,
Java and DynamoDB.

Read ARCHITECTURE_SCORECARD.md and assess all 24 checks in its Scorecard
table, using its scoring and confidence definitions.

Rules:
- The only file you may edit is ARCHITECTURE_SCORECARD.md. Do not change
  application code, configuration or infrastructure.
- Do not deploy anything or connect to live systems or databases.
- Base every score on evidence you found. Cite file paths and line numbers.
- If the repo does not have enough evidence, write "Not scored" and say in
  Next step what to ask the team for. Do not guess.
- Code alone cannot prove checks 2, 4, 5, 10, 11, 14 and 20. Score them only
  if the repo contains reports or results that support the score.
- Never copy secrets, tokens or personal data into the file. Give only the
  file location and say what type of issue it is.
- Keep each Evidence and Next step entry to one or two short sentences.

Steps:
1. Map the main UI, API and data access modules, and list the critical user
   flows you can identify.
2. Assess the checks one area at a time.
3. Look again at every score of 1, 2 or 5, and look for evidence that would
   change it.
4. Fill in Score, Confidence, Evidence and Next step in the Scorecard table.
5. Fill in Top 5 fixes, ranked by risk, value and effort. Leave Owner blank.
6. Reply with a short summary: the strongest area, the weakest area, any
   Security check scored 1 or 2, and the questions the team must answer.
```

## Questions for the team

The code usually can't answer these. Use dashboards, reports or a short conversation.

- [ ] **Check 2:** How many incidents and failed releases were there in the last 6 months?
- [ ] **Check 4:** What are the current Core Web Vitals for the busiest pages?
- [ ] **Check 5:** When was the last accessibility test, and what is still open?
- [ ] **Check 10:** Has DynamoDB throttled requests recently, and on which tables?
- [ ] **Check 11:** When was a restore last tested, and did it work?
- [ ] **Check 14:** How long does the pipeline take, and how often do tests fail for no real reason?
- [ ] **Check 20:** Which alerts are ignored, and when were the runbooks last updated?
