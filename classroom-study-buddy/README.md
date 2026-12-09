# Classroom Study Buddy

A Claude Skill that helps students understand their workload. It reads a student's own Google Classroom notification emails (through the Gmail connector in Claude) and answers: **What do I have? What is due? When are my exams? What should I study first?**

> Not affiliated with or endorsed by Google or Anthropic. "Google Classroom" and "Gmail" are trademarks of Google LLC. "Claude" is a trademark of Anthropic.

## What it does

- Finds the student's Classroom notification emails and reads only those, never the rest of the inbox.
- Pulls out courses, assignments, announcements, exam and quiz dates, and the topics being taught.
- Sorts everything into: coming up, already passed, and no date found.
- Lists what to study per course and builds a day-by-day plan on request.
- Helps students learn: explains topics, makes practice questions, and gives feedback on their own drafts.

## What it will not do

- It never guesses a due date. If an email has none, it tells the student to check Classroom.
- It never says work is done, missing or late, because emails do not show submissions or grades.
- It is read-only: it never sends, replies to, drafts, labels, archives or deletes email.
- It coaches rather than writing graded work for students to hand in, and it does not answer live quizzes or exams.

## Requirements

- A Claude account where skills are available.
- The Gmail connector turned on in Claude (Settings, then Connectors).
- Classroom email notifications enabled in the student's Google Classroom settings.

## Install

1. Download `release/classroom-study-buddy.skill` from this repository.
2. In Claude, open the place where you manage skills and upload the file. Some accounts show a save button on the file card instead.
3. Your organization or school may restrict custom skills. If upload is unavailable, ask your administrator.

Then ask Claude things like:

- "What do I have this week?"
- "What should I study for my exams?"
- "Make me a plan for the next five days."

## Repository layout

```
skill/classroom-study-buddy/SKILL.md   The skill source (instructions only)
release/classroom-study-buddy.skill    Ready-to-upload package
LICENSE                                MIT
```

## Privacy

The skill contains only instructions. It has no code, no API keys and no personal data. Each student connects their own Gmail, and the skill only works on that student's own mailbox. Do not commit screenshots of your inbox or Classroom to this repository.

## Limits

The skill sees only what Classroom emails to the student. It cannot open the Classroom website. For exact due dates and submission status, the student must check Classroom directly or tell Claude.

## License

MIT. See `LICENSE`.
