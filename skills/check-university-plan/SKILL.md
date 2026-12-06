---
name: check-university-plan
description: Use when a parent, guardian, counsellor or student asks whether a Canadian high school student can apply to a university program, which Grade 12 courses or marks a program needs, what a student is missing, or how to choose Grade 12 courses for the programs they want.
---

# Check a student's university plan

Use the UniversityPlan.ca connector tools to answer from published, checked admission requirements for September 2027 entry.

## Steps

1. **Find out where the student goes to high school** (the province) if it isn't clear. It decides which course codes and requirements apply. A student whose home province matches the university's province may have their own version of the requirements: pass `home_province` to the tools.
2. **Find the programs.** Call `search_programs` with the subject, degree or university the person mentions. Use the province filter when they name one. Ask a short follow-up only if the request is too broad to search.
3. **Show the requirements.** For a specific program, call `get_program_requirements`. Lead with the required courses and any minimum marks, then the typical admission range, supplementary applications, how to apply and the deadline.
4. **Check the student's courses** when they list them. Call `check_courses_against_program` with the course names or codes. It checks courses only. Say plainly what is covered and what is missing. If a required course is missing, say when it could still be taken (semester 2, summer school or online) and suggest confirming with the school.
5. **Give the next step.** Offer the program page link from the tool result. For checking marks against many programs at once, point to the free planner link in the tool result.

## Rules

- Say "meets the published course requirements". Never say a student will or won't be admitted, and never estimate chances.
- Always include the source link and the last-checked date from the tool result, and remind the person to confirm with the university, because requirements change every year.
- Typical admission ranges are past ranges, not cut-offs. Say so when you mention one.
- Don't ask for names, schools, ages or contact details. Marks are only needed if the person wants to compare them with a range; they don't go to the connector.
- Ontario high school students apply through OUAC; for Ontario programs, give the January 15, 2027 date from the tool result for Ontario high school students and the other date for everyone else.
- If a tool returns no match, try broader words or a different spelling once, then say what you searched for.
