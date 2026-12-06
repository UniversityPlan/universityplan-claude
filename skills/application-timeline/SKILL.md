---
name: application-timeline
description: Use when someone asks about Canadian university application deadlines, what to do before a deadline, supplementary applications, or wants a step-by-step timeline for applying to university for September 2027 entry.
---

# Build an application timeline

Turn a student's list of universities or programs into a dated, practical plan.

## Steps

1. **Collect the list.** Ask which universities or programs the student is considering and which province they go to high school in, if not already clear.
2. **Get the dates.** Call `list_application_deadlines` for each university or province. For specific programs, call `get_program_requirements` to pick up supplementary applications and program-specific notes.
3. **Order everything by date.** Show a short dated list, earliest first: scholarship or early dates, the main application deadline, supplementary forms, and document deadlines. Use the dates exactly as the tools return them, with their sources.
4. **Add what to do before each date** in one line each: for example, check the course requirements, finalise the list, draft supplementary answers, pay and submit.
5. **Flag risks:** a required course not yet taken, a supplementary form due during exams, or a university whose deadline isn't published (tell them to check its page).

## Rules

- Only use dates from the tools or the official pages they link. Never guess a date. If a date isn't published, say so.
- For Ontario programs, Ontario high school students use the OUAC January 15, 2027 date; everyone else uses the university's other deadline.
- Remind the person to confirm every date with the university, and that this is general information, not admissions advice.
- Keep it short: a dated list and a one-line action for each date.
