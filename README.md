# Dušan Pracko

QA Analyst focused on test automation and AI-agent testing, based in Košice, Slovakia.
ISTQB Foundation certified (October 2024).

I design risk-based tests, direct AI agents to execute them, and independently
verify the evidence. A green test is not evidence if it cannot fail.

## Verified work

| Project | What it proves | Evidence |
|---|---|---|
| [conduit-hybrid-automation](https://github.com/Wddptesting/conduit-hybrid-automation) | Hybrid UI/API testing, Docker backend, security tests (NoSQL injection, authorization bypass) | 43 Playwright tests in 11 files: 11 verified in GitHub Actions (6 smoke + 5 API security), 32 not verified; Postman security collection (22 requests, 33 assertions) runs in CI via Newman; limitations documented in README |
| [saucedemo-ai-automation](https://github.com/Wddptesting/saucedemo-ai-automation) | E2E automation, Page Object Model, visual regression | GitHub Actions CI green, 23 passed, 3 skipped |
| [mit-agent-control-plane](https://github.com/Wddptesting/mit-agent-control-plane) | Simulator of AI-agent governance in Google Apps Script (permissions, impact limits, simulated attacks) | Internal self-calculated score only, not a compliance assessment; known limitations: agents are scripted functions, not real AI, and 2 of 10 simulated attacks went undetected in the 30 December 2026 run |

## Skills

Playwright · TypeScript · API testing · Postman · SQL · Jira ·
GitHub Actions CI · Docker · security testing · AI-agent evaluation

## Background

Retail operations management (grocery store), now introducing AI agents into
real shop processes and testing them against operational risk.
