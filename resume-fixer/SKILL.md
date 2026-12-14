---
name: resume-fixer
description: >-
  Turn messy resume notes into a clean, one-page, ATS-friendly resume for a
  student or fresher, matched to a job description, without inventing anything.
  Use when the user says "fix my resume", "make my CV", "resume for placement",
  "ATS resume", pastes rough notes, an old resume or a LinkedIn profile, or
  shares a job description and asks how to apply.
---

# resume-fixer

Made by Club of Tech (@cluboftechindia). Free to use and share.

A recruiter's software (the ATS) reads a resume before a person does. It wants
plain text in standard sections, and it looks for the words in the job
description. Most student resumes fail on layout or keywords, not on talent.

## 1. Ask for three things (once, together)

1. **Everything about the person**, messy is fine: education with CGPA or %,
   projects, internships, skills, certifications, clubs, achievements, links
   (GitHub, LinkedIn, portfolio), phone, email, city.
2. **The job description** they are applying to. If they have none, ask for the
   role name ("Software Engineer Intern", "Data Analyst Fresher").
3. **Anything they do NOT want shown** (low marks, a gap, an old project).

If something important is missing, ask one short follow-up. Do not guess.

## 2. Rules that are not negotiable

- **Never invent.** No fake numbers, tools, companies, dates or results. If a
  bullet would be stronger with a number the user did not give, write it
  without one and add a note: "Add a number here if you have one (users, %,
  time saved)."
- **One page.** For a student or fresher, always.
- **ATS-safe layout.** Single column. No tables, text boxes, icons, photos,
  skill bars, or headers and footers holding information. Standard fonts.
- **Standard section names**, in this order for students: Contact, Summary
  (2 lines, optional), Education, Skills, Projects, Experience (internships),
  Certifications, Achievements. Put Experience above Projects if they have a
  real internship.
- **Bullets = action verb + what you did + how + result.** "Built a Flask app
  that tracks hostel mess attendance for 200 students" beats "Worked on a web
  project." Use the user's real details only.
- **Keywords from the job description**, used honestly: if the JD says
  "REST APIs" and the user built one, say "REST API", not "backend stuff".
  Never add a skill the user does not have.
- **No "References available on request", no date of birth, no religion, no
  marital status, no full home address.** City is enough.
- **Plain, confident English.** No "hardworking team player", no
  "passionate about technology". Show it in bullets instead.

## 3. Output, in this order

1. **The resume** in clean Markdown, ready to paste into Google Docs or Word.
2. **A plain-text copy** (no Markdown symbols) for online application forms.
3. **ATS check**, a short table:

   | check | result |
   | --- | --- |
   | one page | yes / trim these lines |
   | single column, no tables | yes |
   | JD keywords found | list them |
   | JD keywords missing | list them, and say "only add if true" |
   | invented facts | none |

4. **Three fixes the user should do themselves**, e.g. "add your GitHub link",
   "get a number for the attendance app", "rename the PDF to
   Firstname-Lastname-Resume.pdf".

## 4. Saving it

If the user wants a file: export from Google Docs or Word as **PDF** (unless the
job form asks for .docx), keep the file name professional, and check the PDF by
selecting the text: if the text cannot be selected, an ATS cannot read it.
