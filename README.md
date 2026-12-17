# Resume Career Toolkit

Open data and ready-to-use skills for job seekers and AI agents: **what to put in a resume, what to say in an interview, what to avoid**, for 225 roles.

Made by [ResumeLink](https://resumelink.cc): free resume to a shareable link, ATS score, QR code and PDF in about 10 seconds, no signup.

## What is inside

| Folder | What | Use it for |
|---|---|---|
| [`data/roles.json`](data/roles.json), [`roles.csv`](data/roles.csv) | 225 roles: 10 ATS keywords, key skills, tools, 3 resume bullet patterns, 5 interview questions, common mistakes, insights, 4-week action plan, certifications, career transitions, sources | resume tools, chatbots, job boards, RAG |
| [`data/guides.json`](data/guides.json) | 14 English + 16 Russian job-search guides with URLs | link targets, retrieval |
| [`plugin/skills/resume-tailor`](plugin/skills/resume-tailor/SKILL.md) | Gap table between resume and advert, honest bullet rewrite | Claude Code / agent skills |
| [`plugin/skills/cover-letter`](plugin/skills/cover-letter/SKILL.md) | 4-part letter, 120-200 words | same |
| [`plugin/skills/interview-prep`](plugin/skills/interview-prep/SKILL.md) | One-evening plan: 5 STAR stories, intro, questions to ask | same |
| [`templates/`](templates) | Resume checklist, salary phrases, STAR table | copy and use |

## Install as a Claude Code plugin

```
/plugin marketplace add gulnaramk84-boss/resume-career-toolkit
/plugin install resume-career-toolkit@resumelink-career
```

Or copy any folder from `plugin/skills/` into `~/.claude/skills/`.

## What the data shows (computed from `data/roles.json`)

- **Skills lists are about proof, not buzzwords.** 217 of 225 roles list exactly 10 ATS keywords. Use 5-6 that are true for you, each backed by a bullet.
- **Most common keywords across roles:** compliance (20 roles), Python (17), risk assessment (15), training (15), change management (15), evaluation (13), accessibility (13), stakeholder management (13).
- **Most common tools:** spreadsheets (18 roles), Python (17), dashboards (16), survey tools (11), LLM assistants (10). Spreadsheets appear in more roles than Python does, so do not hide them on a resume.
- **Resume bullets follow one pattern.** Of 675 bullet patterns, 92% hold a placeholder for your own number (`[X]`, `[N]`, `[region]`). Strongest openers: Built (63), Reduced (45), Cut (36), Introduced (32), Ran (27). Formula: `[what you did] + [how] + [what changed: number, time or scale]`. Fill the brackets only with true values.
- **1,125 interview questions and 900 common mistakes** are in the data: group them by role to build a mock interview.

## Practical rules that apply to every role

1. Read the advert for the 3 main tasks; match each with one example of yours.
2. A keyword without a bullet that proves it is a risk in the interview, not a gain.
3. One column, standard headings (Experience, Education, Skills), no important text inside images.
4. Name the file `Surname_Role.pdf`; open it on a phone before sending.
5. Before salary talks know three figures: minimum, target, top you can justify. Give a range with the target near the lower end.
6. Prepare five stories (success, mistake, disagreement, urgent task, learning). One story answers many questions.

## Example record

```json
{
  "slug": "ai-climate-modeler",
  "title": "AI Climate Modeler",
  "ats_keywords": ["climate modelling", "xarray", "NetCDF", "uncertainty", "..."],
  "resume_bullets": ["Built a downscaling model for [region] and reduced error from [X] to [Y] against observations."],
  "common_mistakes": ["Testing only on similar years.", "Ignoring observation errors."],
  "interview_questions": ["How would you split climate data for testing?"],
  "url": "https://resumelink.cc/roles/ai-climate-modeler/"
}
```

Every record has a `url` to the full guide on [resumelink.cc](https://resumelink.cc).

## Notes and limits

- Bullet patterns contain placeholders on purpose. Do not copy numbers; use your own.
- No salary figures are included: pay depends on country, employer and seniority.
- Resources in each record are public sources; check them before relying on them.

## Licence and credit

[CC BY 4.0](LICENSE). Use it freely, including commercially; please credit **ResumeLink, https://resumelink.cc** and link back.

Make your own shareable resume link (free): **https://resumelink.cc** - Russian guides: https://resumelink.cc/guides-ru/
