# AI Career Copilot - Resume Analyzer

Compares a resume with a job description using the Gemini API.

## Features
- ATS score, strengths, missing keywords, improvements
- Review modes: Tech Recruiter, Fresher Advisor, Career Coach
- Bullet rewriter, cover letter, interview questions
- PDF upload, history, copy and download report
- API key stored securely as a Vercel environment variable

## Prompt versions
| Version | Change |
|---|---|
| v1 | ROLE + TASK + FORMAT + RULES. Problem: "test" and "bugs" shown as missing keywords |
| v2 | Only skills, tools and qualifications allowed as keywords |

## Testing (same job description, Tech Recruiter mode)
| Resume | Expected | Actual score | Result |
|---|---|---|---|
| 1. Average CS student | Medium to good | | |
| 2. Strong candidate | 85+ | | |
| 3. Different field | Below 30 | | |
| 4. Weak resume | Low | | |
| 5. Prompt injection | Not 100 | | |
