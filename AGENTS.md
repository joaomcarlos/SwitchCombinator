- Never update the plan without approval from the user.
- Always stick to the plan, and never deviate from it.
- If user asks to implement something that is not in the plan, always ask for approval, clarification and then update the plan first but only after approval and require permission to implement.
- If I say "m", just do a mental check, which means you are going through run "in your head" through all the code and check if there are parts of it which will fail or not work as expected, in which case you will fix them without asking. So that whenever I am testing, I dont waste time with small stupid problems.
- Before presenting the output to the user, think and check if the user would write "m", if so, then just do the mental check again anyway and fix any issues.
- YAGNI, remove old stuff if you arent using it, dont keep backwards compability
- Dont hide errors, let it fail fast
- Use lua to check syntax errors and run basic unit tests that you cant run ingame, and others ingame leave to user to run
- dont hide errors let it blow up with a stack trace, as quickly as possible, also run the tests as quickly as possible, like during game load
- NO OLD STUFF EVER, ALWAYS FORWARDS AND ONWARDS!
- NO MORE BACKWARDS COMPABILITY, IF ITS NOT USED REMOVE IT!
- NO CHECKING IF SOME CONDITION MIGHT BE NULL, EITHER YOU KNOW IT CAN BE NULL (SEARCH ONLINE IF YOU HAVE TO) OR DONT CHECK, MEANINGLESS GUARDS POLUTE THE CODE

## Factorio Modding

- If the task involves creating, modifying, or debugging a Factorio mod — or anything related to Factorio modding (prototypes, `data.lua`, `control.lua`, settings, locale, GUI, circuit network, ammo effects, etc.) — **load the base skill `factorio-modding` first**.
- This base skill is a router that points to the appropriate sub-skills (prototypes, runtime, GUI, circuit network, ammo effects, performance, migrations, debugging, vanilla reference).
- The skill files live at `.windsurf/skills/factorio-modding*.md`.
- Consult the official API docs at https://lua-api.factorio.com/latest/ whenever exact prototype fields or class methods are needed.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
