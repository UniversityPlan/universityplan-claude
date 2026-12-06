# UniversityPlan.ca for Claude

Look up Canadian university admission requirements, check a student's Grade 12 courses against a program, and plan application deadlines, right in a conversation with Claude. Answers come from UniversityPlan.ca's checked database of about 3,500 programs at 100 Canadian universities for September 2027 entry, with the source and the date each program was last checked.

Built for parents, guardians, guidance counsellors and older students.

## What's included

- **Connector:** the UniversityPlan.ca MCP server at `https://mcp.universityplan.ca/mcp`, with four read-only tools: search programs, get program requirements, check courses against a program, and list application deadlines. No account or sign-in is needed.
- **Skill: check-university-plan.** Finds programs, shows their requirements, checks a list of Grade 12 courses and explains what's missing, without predicting admission.
- **Skill: application-timeline.** Turns a list of universities into a dated plan of deadlines and supplementary applications.

## Use it

Ask questions like:

- "Which Ontario commerce programs accept Data Management instead of Calculus?"
- "My daughter is taking ENG4U, MDM4U, BBB4M and CHY4U. Can she apply to Laurier BBA?"
- "We live in BC. What does UBC Sauder require from BC students, and when is the deadline?"
- "Make me a timeline for applying to Waterloo, McMaster and Queen's."

Requirements change every year. Always confirm with the university before applying. This is general information, not admissions advice.

## Data and privacy

The plugin sends only what each question needs to the UniversityPlan.ca server at mcp.universityplan.ca: search words, a program, a province and, for the course check, a list of course names or codes. It never needs marks, names or email addresses. UniversityPlan.ca does not store or log what the connector receives and does not receive your conversation. The plugin itself stores nothing. Privacy policy: https://universityplan.ca/privacy/#connector

## Support

Documentation: https://universityplan.ca/connect/
Email: hello@universityplan.ca
Corrections to program data: corrections@universityplan.ca

## License

MIT. See LICENSE.
