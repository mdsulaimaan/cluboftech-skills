# Club of Tech Skills

Free skills for Claude from **Choco & Ravi**, the Club of Tech Shorts.
Every skill here was in an episode, and every one is tested before it goes up.

- YouTube: [@cluboftechindia](https://www.youtube.com/@cluboftechindia)
- Instagram: [@cluboftechindia](https://www.instagram.com/cluboftechindia)

> Not affiliated with Anthropic. "Claude" is Anthropic's assistant; these are our own free add-ons for it.

## The skills

| Skill | What it does | Episode |
| --- | --- | --- |
| [resume-fixer](resume-fixer) | Turns messy notes and a job description into a clean, one-page, ATS-friendly resume. Never invents marks, numbers or skills. | #005 "Resume rejected?" |
| [exam-cram](exam-cram) | Turns your own notes or PDF into key ideas, flashcards and a quiz that asks again what you got wrong. Uses only your material, with page numbers. | #006 "Why Rereading Your Notes Doesn't Work" |
| [interview-coach](interview-coach) | A mock interview, one question at a time, with honest feedback and a better version of each answer. Uses only your own resume, never invents experience. | #007 |

More every week. Comment the keyword under an episode to get the link in your DMs.

## How to install a skill

A skill is just a folder with a `SKILL.md` file inside. Pick the way that matches how you use Claude.

**Claude Code**
1. Download this repo (green **Code** button → **Download ZIP**) and unzip it.
2. Copy the skill folder, for example `resume-fixer`, into `~/.claude/skills/`.
3. Start Claude Code and say: "fix my resume".

**Claude app (web, desktop, mobile)**
1. Download the ZIP of the skill folder (or zip the `resume-fixer` folder yourself).
2. In Claude, open **Settings → Capabilities → Skills** and upload it. Skills are available on some Claude plans; if you don't see the option, use the next method.

**Any AI chat**
Open `resume-fixer/SKILL.md`, copy everything, paste it at the start of a new chat, then paste your notes and the job description.

## Try resume-fixer in 1 minute

Paste this into Claude after installing:

```
Fix my resume for this job.

My notes: (everything about you, messy is fine: education with CGPA or %, projects,
internships, skills, certificates, achievements, links, city, email)

Job description: (paste it, or just write the role, e.g. "Software Engineer Intern")
```

You get: the resume (ready for Google Docs or Word), a plain-text copy for job portals,
an ATS check, and three things to fix yourself. See a full example in
[resume-fixer/example](resume-fixer/example).

## Safety

These skills are plain text instructions. There is no code that runs, nothing is uploaded,
and nothing asks for passwords. Read any `SKILL.md` before you use it; that is good practice for every skill you install.

## License

MIT: free to use, share and change. Keep the license notice if you copy the files.
