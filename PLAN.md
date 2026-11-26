# Plan

What is left to do in RebelCohorts, in the order it is worth doing.

## Before a first release

- Try it on a website with real traffic and note how long archiving takes. A week and a month
  are counted from the visits of the whole period and not from the reports of its days, and the
  page asks for twelve periods at once.
- Open the page in a browser on that website: the numbers, the chart, and the table at a
  narrow width.
- Decide on the menu icon and on the name of the page, "Retention".

## Next features

Pick by what the first users run into.

### Cohorts by channel

Answer "do visitors from campaigns come back?": split the cohorts by the channel of the first
visit, so a row is the new visitors of a period who came by one channel.

- A later visit does not know how the visitor came the first time. The archiver has to join
  every visit of the period to the first visit of its visitor, by `idsite` and `idvisitor`. This
  is a heavier query than the plugin has now: time it on a website with much traffic before
  building the page.
- The first visit is outside the period being archived, and can be gone when old visits are
  deleted. Decide what a visitor without one counts as.
- Archive a row for each channel and number of periods since the first visit, next to the rows
  there are now.
- On the page, a picker for the channel next to what to measure. "All channels" is what the
  page shows now.
- The API gets a parameter for the channel.

A segment does not do this: it picks the visits that are counted, so a segment on campaigns
counts the returning visits that came by a campaign, not the visitors who first came by one.

### Settings for the limits

These are fixed in the code. Make them settings when someone asks for another value.

| Limit | Value | Where |
|---|---|---|
| Periods a cohort is followed, the first included | 12 | `Cohorts::PERIODS` |
| Periods the tiles tell about | 1, 4 and 8; 0, 1 and 4 for conversions | `TILES` in `cohortsPage.js` |

With day as the period, twelve periods are eleven days after the first. Thirty would say more.
