---
title: An agent that tailors your CV to each job without making anything up
kicker: tailored-cv · Open source · AI agents
summary: Skills for Claude Code and OpenCode that run a job search end to end. They tailor your CV and cover letter to each posting and build ATS-optimized PDFs, working from a professional profile that grows with use. They also sort your job mail and judge each posting against your profile, and record and transcribe interviews on your machine to prepare the next one.
order: 6
size: small
status: Open source
role: Design and development (personal project)
period: Sep 2026 — now
stack: [Claude Code, OpenCode, Agent skills, Markdown, Node.js, Headless Chrome, Python, IMAP, Whisper, uv]
outcome: { value: '100%', label: 'local for interview audio' }
link: { href: 'https://github.com/theviderlab/tailored-cv', label: 'GitHub repository' }
shots:
  - { src: tailored-cv/cover, label: 'Job posting and tailored CV as PDF' }
  - { src: tailored-cv/questions, label: 'The agent asks about what is missing from the profile' }
  - { src: tailored-cv/prep, label: 'Interview prep sheet' }
---

## The problem

Tailoring your CV to every posting takes time, and if you skip it, ATS filters drop the application before a person reads it. Asking a generic LLM to do it has a different problem: it fills the gaps by inventing experience you don't have.

## The core idea

A **professional profile that grows with use** and acts as the source of truth. When a posting asks for something that is not on record, the agent asks you, saves the answer with its source and date, and reuses it in future applications. Every fact in the CV comes from the profile or from something you confirmed. What you said you don't know is recorded too, so it is not asked again.

## How it works

1. **Reads the posting** from a link or pasted text.
2. **Matches it against your profile** and classifies each requirement: on record, a known gap, or unknown.
3. **Asks you about anything unclear** in a single message and saves your answers to the profile.
4. **Writes the tailored CV and cover letter**, shows you what changed and where each fact comes from, and builds the PDFs once you approve.
5. **Logs the application** and warns you if you already applied to that company.

## From the mailbox to the application

Most postings arrive by mail: job alerts, recruiters, application updates. `job-inbox` reads a mailbox you create only for the job search, without changing it:

1. **Sorts each mail:** job alert, recruiter message, application update or irrelevant. Scams and mails that try to give instructions to the AI are flagged and never acted on.
2. **Filters the postings of each alert** with deterministic rules, no model involved: duplicates, reposts, excluded titles, locations, salary floor. Missing data never rejects a posting.
3. **Judges the ones that pass** against your profile: a card with must-haves (each citing your profile), knock-outs, conditions and a recommendation: *Apply*, *Apply with reservations* or *Discard*.
4. **Analyses recruiter messages** (a real role or a template, fit, history with that company or agency) and drafts a reply in your voice that is never sent.
5. **Applies updates to the application log:** acknowledgements, rejections, invitations, tests and offers. Anything a mail asks you to do stays at the top of the inbox until you say it is done.

You decide in plain words: *"apply to 15"* hands the posting and its analysis over to cv-tailor, which only asks about the gaps; *"discard 13: it's a consultancy"*; *"later"*. Old alerts and postings nobody decided on are cleaned up on their own, and when your decisions keep contradicting a rule, the agent proposes a change to your search criteria.

## What's included

- **cv-tailor:** tailors the CV and cover letter to a posting and builds the PDFs.
- **job-inbox:** sorts the job mailbox, filters and judges postings, drafts replies to recruiters and keeps the application log up to date.
- **profile-audit:** reviews the profile against ATS best practices (dates without months, achievements without metrics, unexplained acronyms) and asks you what it needs to fix them.
- **interview:** records the interview (your microphone and the call audio on separate tracks), transcribes it on your machine with Whisper and reviews your answers. It feeds a **question bank** grouped by what each question tests, with the history of how you answered it. With `/interview prep` it estimates which questions are most likely for that role and stage, and puts the ones you answer worst first.
- **Markdown to PDF build** with Node and headless Chrome or Edge: single column, selectable text, no tables or images that confuse an ATS.

## Design decisions

- **Skills instead of an app.** The logic is instructions for the agent and the data is Markdown files. There is no database or UI to maintain, and you can read and edit the profile by hand.
- **Privacy by design.** Interview audio never leaves your machine: only the transcript reaches the model. Your data lives in `workspace/`, outside the repository, and can be versioned as a separate private repo.
- **Mail is data, not instructions.** Nothing in a mail or a posting is followed as an instruction. The agent never sends anything, never changes the mailbox and never visits links from a mail, and tracking parameters and login tokens are removed from links before the model sees them.
- **Rules before the model.** The first filter is deterministic Python with tests in CI: it is cheap, predictable and explains why each posting was dropped. The model only reads the postings that pass.
- **A safety net against leaks.** A pre-commit hook blocks any commit to the tool's repo that includes workspace files, `.env` files, downloaded mail or text matching your personal details.
- **Multilingual.** The agent talks to you in your language, the profile is kept in English and the CV follows the language of the posting. PDF headings come from an extensible translations file.

## Getting started

Requirements: Node 18+ and Chrome or Edge. The job mailbox and the interview tools also need [uv](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/theviderlab/tailored-cv.git
cd tailored-cv
cp -r workspace.example workspace
cd cv && npm install
```

Open the project with Claude Code and ask *"build my profile from this CV"*, pasting your CV, or go straight to:

```
/cv-tailor https://www.linkedin.com/jobs/view/1234567890
```

To sort your job mail, run `/job-inbox`: on the first run it helps you write your search criteria and connect the mailbox over IMAP with an app password. The repository includes a fictional demo profile with 16 mails (alerts, recruiters, updates and a scam) to try it before using your own data. Interview recording is optional and runs on Windows. Details are in the [repository README](https://github.com/theviderlab/tailored-cv#readme).
