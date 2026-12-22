# Log templates

## Review page: `log/<YYYY-MM-DD>.md`

Show this in chat first, then save the same text. Drop empty sections.

```markdown
# Practice review: <YYYY-MM-DD>

<Company> · <Role> · <N> days to go

**Fix this first:** <one sentence: the habit and what to do instead>

## Mocks reviewed

<N> since <date>: <n> full, <n> partial, <n> drills. Left out: <n> false starts,
<n> unscored.

| Date | Round type | Interviewer | Level | Score | Status |
| --- | --- | --- | --- | --- | --- |
| 2026-01-09 | case | [Payments profit case](https://app.toughtongueai.com/analysis/SESSION_ID) | 1 | 6.2 | Full |
| 2026-01-10 | case | [Airline entry case](https://app.toughtongueai.com/analysis/SESSION_ID) | 1 | - | Partial, stopped at the first exhibit |

Scores compare only within one interviewer.

## Habits

### 1. <Behavior> · <x> of <y> mocks · <new / same / improving>

- Round types: <where it shows>
- Evidence: "<under 20 words from the transcript>" ([<date>](link))
- Do instead: <one concrete behavior>
- Practice: <drill or mock, and the day>

## Early signals

- <Behavior>: <x> of <y>

## Strengths to keep

- <Behavior>: <x> of <y>, "<quote>" ([<date>](link))

## Since last review

- Fixed: / Improving: / Still there:

## Next

| Day | Do | Why |
| --- | --- | --- |
```

Over 6 mocks, show one row per round type in chat and keep the full table for the
saved page. Leave out "Level" and "days to go" when unknown. No score for a
partial mock: parts never reached pull it down.

Keep only the candidate's own words in quotes, and no names of other people.

## Starter `plan.md`

Use only when interview-loop-research has not made one. The headings match, so
that skill can fill in the rest later.

```markdown
# Practice plan: <Company> · <Role>

Plan started: <YYYY-MM-DD>
Interview date: <YYYY-MM-DD>
Time available: <hours per week>

## Focus now

1. <habit → practice>

## Schedule

| Day | Date | Do | Round type | Time | Done |
| --- | --- | --- | --- | --- | --- |

## Interviewers

| Round type | Name | Scenario ID | Level | Status |
| --- | --- | --- | --- | --- |

## Changes

- <YYYY-MM-DD>: plan created from <N> mocks
```
