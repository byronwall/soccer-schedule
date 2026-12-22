# Coach Companion jobs, measured

These are jobs that people do in Coach Companion, tried in the running app by agents. The agents saw only screenshots: no code, no page structure. Code checked the result, not the agent. The steps, the odds and the files behind each screen are in [measured-jobs.yaml](measured-jobs.yaml).

Runs: December 2026, at commit `17cc9905`, on an invented team of twelve, in a 1280 by 800 window.

| Job                                                 | Odds given first | Done, new to the app | Done, told what exists | Actions (new / told) |
| --------------------------------------------------- | ---------------- | -------------------- | ---------------------- | -------------------- |
| Plan and run the next game                          | 53%              | 3 of 3               | 3 of 3                 | 21 / 19–21           |
| Swap two players in one segment of a published plan | 46%              | 3 of 3               | 3 of 3                 | 7–9 / 7              |
| Find who has been in goal least this season         | 33%              | 3 of 3               | 3 of 3                 | 17 / 33–34           |

- **Odds given first** is srcly's estimate of one clean try, written from the code before the app was opened.
- **New to the app** means that the agent got only the job. **Told what exists** means that it also knew the feature exists, but not where.
- Each column is three runs of one model. Read a count as a sign, not a rate. An agent is also more patient than a person: a job done in 30 actions is a job many people would drop.

## What happened

### Plan and run the next game

> Who is coming, what is the rotation, and is it on paper for the sideline?

Every run finished, in about 20 actions. Twelve of them set players one at a time: All in sits under the player list, off the first screen, and no run used it. Four of six runs opened Plan a game first, which starts a new game.

**Next change:** Move All in above the player list.

### Swap two players in one segment of a published plan

> Two girls should trade places for seven minutes. How do I change only that and keep the plan final?

Every run dragged one player onto the other. The drag also added locks nobody asked for, and all six runs removed them before they published.

**Next change:** Do not lock cells after a drag, or say why they are locked.

### Find who has been in goal least this season

> Over the finished games, who has the fewest minutes in goal, and how many?

No run found Season impact, the table that has the answer. Runs added up four game plans or opened all twelve player profiles.

**Next change:** Put season minutes by position on Positions or Roster.

## Keep this current

Run `srcly journeys check . --map docs/journeys/measured-jobs.yaml` after a change to one of these screens. When a fix lands, run the job again and replace its row. The harness and the full set of jobs are in srcly's [`eval/journeys`](https://github.com/byronwall/srcly/tree/main/eval/journeys), under `apps/coach-companion`.
