# Example run: resume-fixer on example/input-messy-notes.txt

## 1. Resume (Markdown)

# Ravi Kumar
Pune | ravi.k.test@example.com | +91 98xxxxxxx

## Education
**B.Tech, Computer Science and Engineering** | [College name], Pune | Expected 2027
CGPA: 7.8

**Class 12** | 86%

## Skills
**Languages:** Python, C++, JavaScript, SQL
**Web:** HTML, CSS, React (basic), Flask
**Tools:** Git

## Experience
**Web Development Intern** | ExampleStartup, Pune | 2 months
- Built React pages for the company's internal dashboard.

## Projects
**Hostel Mess Attendance App** | Python, Flask
- Built a Flask web app where students mark mess attendance by scanning a QR code.
- Used by about 200 students in my hostel.

**Weather Bot for Telegram** | Python
- Built a Telegram bot in Python that replies with the weather.

## Achievements
- 2nd place, college hackathon, 2025

## Certifications
- NPTEL: Python

## 2. Plain-text copy
(same content without Markdown symbols)

## 3. ATS check

| check | result |
| --- | --- |
| one page | yes |
| single column, no tables | yes |
| JD keywords found | Python, SQL, Git, React |
| JD keywords missing | REST APIs: only add if your Flask app or bot really exposes or calls an API. Communication: show it through a bullet (e.g. presenting at the hackathon) only if true |
| invented facts | none |

## 4. Three fixes for you
1. Add your college name, internship dates (month and year) and your GitHub link.
2. If the Telegram bot calls a weather API, say so: "calls the OpenWeather REST API". That adds a JD keyword honestly.
3. Hobbies (cricket, gaming) were left out: they don't help an ATS. Add them back only if the form asks.

## Rule check
- No invented numbers: "about 200" came from the notes (~200 ppl). Internship duration kept as "2 months" (no dates were given).
- "React (basic)" reflects "react bit" honestly.
- Personal details limited to city, email and phone.
