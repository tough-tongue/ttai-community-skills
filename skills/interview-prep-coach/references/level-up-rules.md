# Drills, Level 2, and readiness

## Contents

- Which one to prescribe
- Drills
- The Level 2 test
- Making an interviewer harder
- Building it
- Readiness by round type

## Which one to prescribe

| What you see | Prescribe |
| --- | --- |
| One habit, same moment every time | Drill, then the same mock next day |
| Several habits in one round type | Repeat the mock; fix only the first habit |
| Good on repeats, weak on new questions | New question, Level 1 |
| Passes the Level 2 test | Level 2 |
| Strong with AI, never tried with a person | A mock with a person |

## Drills

- One skill, 10 minutes, three short rounds of the same task with a new prompt
  each time. Example: three exhibits, one "so what" each.
- The interviewer states the target, listens, says what was missing in one
  sentence, and asks for it again.
- Rubric: two or three topics, all on that skill.
- No full case, no small talk.

## The Level 2 test

All four, for one round type:

1. The last two full mocks used different questions
2. Both scored 7 or more out of 10
3. No topic in either was below 5
4. The top habit for that round type is absent from both

7 is a working line, not a hiring bar. Rubrics differ in strictness: if this
interviewer's scores run high or low against the transcript, say so and judge by
points 3 and 4.

## Making an interviewer harder

Change two or three of these, aimed at the candidate's own habits. Changing
everything at once shows nothing.

| Change | Aimed at |
| --- | --- |
| Interrupts once with a new constraint | No signposts, rigid structure |
| Pushes back on a correct answer | Folds under pushback |
| Gives less data; reveals it only when asked | Starts before clarifying |
| Cuts the time by a fifth | Runs out of time |
| Asks "why?" twice on the main claim | Unsupported claim, dropped follow-up |
| Adds an exhibit with a misleading detail | Reads exhibits aloud |
| Stops giving hints | Leaning on the interviewer |

Keep the role, company, and rubric topics the same, so scores can be compared.
Harder means less help and more probing. It never means rude, and never means
trick questions.

## Building it

Call `ttai:get_schema` with `scenario` first: it is the source of truth for
fields.

**The user's own interviewer**

1. `ttai:get_resource` with type `scenarios` to read the current one.
2. Show the lines you will change in `ai_instructions`. Wait for a yes.
3. `ttai:update_scenario` with `id`, only the changed fields, and
   `save_as_version: "Level 2"`. The label names the new version. Level 1 stays
   in the archive under its own earlier name.
4. Re-fetch and confirm the change landed.

**Anyone else's interviewer**

Course and public interviewers cannot be edited. Do not copy their
instructions. Write a new one at Level 2 for the same round type with a new
question, using the matching builder skill: pm-scenario-builder,
case-interview-builder, system-design-interview-builder, or
toughtongue:ttai-agent for the rest.

**A drill**

`ttai:create_scenario` with `name` ("Drill: <skill>"), `ai_instructions`,
`user_friendly_description`, `rubrik`, and
`session_analysis.is_auto_analysis: true`. A rubric with analysis off never
runs, and an unscored drill cannot be reviewed. Set `is_public: false` unless
the user wants to share it.

For all of them, set `user_metadata` to `prep` (the folder name), `round_type`,
and `level`.

## Readiness by round type

| State | Rule |
| --- | --- |
| Not tested | No full mock |
| At risk | A habit is present in the last two full mocks, or the last full mock scored under 5 |
| On track | Neither of the above, Level 2 test not passed |
| Ready | Level 2 test passed, and one Level 2 mock or one mock with a person done |

Report the state per round type, never one overall number. Say plainly that
this measures practice, not the odds of an offer.
