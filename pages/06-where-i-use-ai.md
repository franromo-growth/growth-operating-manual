# Where I use AI

Most pages before this one have an agent in them. This page sets out the
rules behind them: where AI works, where it does not, and how a person stays
in charge without becoming the bottleneck.

## The principle

> AI reads, watches and drafts far faster than a team can, and it hands
> the arithmetic to scripts that are tested. What it cannot do is decide
> what matters for this business, notice when an answer is plausible but
> wrong, or own the consequence. That stays with people, and the rest of
> this page is how I keep it there.

## Where it works

- **Reading at scale.** Search terms in five languages, notes from sales
  calls to understand why leads stall, the concepts behind a hundred ads. A
  table cannot do this kind of reading, and a person cannot do it fast
  enough.
- **Watching.** Anomalies against each market's own history, and the CRM
  checked against every platform each day.
- **Drafting.** The weekly note, the readout of a test, a creative brief, ad
  variants inside written brand rules.
- **Building.** Scripts, SQL, dashboards and integrations that used to sit
  in a developer's queue. The team can now build most of the tools it needs,
  and a developer reviews what goes into production.

## Where judgement stays

- **The arithmetic.** A model is never the one adding up. A script with
  tests does the counting, and the model reads its output.
- **What matters.** Budget, targets, which conversion the platforms bid on,
  what to test next. These depend on things no dataset holds: the cash, the
  sales team, the next round, what leadership is trying to do.
- **What is said to customers.** A claim goes into an ad only once someone
  has checked it is true, whoever drafted it.
- **Personal data.** Customer data goes only to approved tools, and only the
  fields the task needs.

## A person in the loop, where it is needed

Not every action needs a person. A person approving everything becomes the
bottleneck, and approvals done in bulk stop being reviews. So the level of
control depends on three questions: can it be undone, what does a mistake
cost, and has this agent already proved itself on this exact task.

- **Acts alone.** Reading, alerts, drafts nobody sees until a person sends
  them. There is nothing to undo, and a mistake costs a few minutes of
  someone's attention.
- **Acts alone, inside limits.** Small, reversible changes with a ceiling
  written in advance, logged, and reported the same day. Only for tasks
  where the agent has a scored record.
- **Proposes, a person approves.** Anything that moves money, changes what a
  campaign bids on, or reaches a customer. The proposal carries its reason,
  so whoever approves it can judge it.
- **Never.** Strategy, targets and anything that cannot be undone.

An agent moves up a level when its scores justify it. A few good weeks are
not enough.

## How I know it is right

Every agent is tested before it joins the week. The test data has the
answers planted in it, and an agent that opens the answer files fails the
test. When a review shows a planted answer was wrong, it is fixed and the
tests run again, and the change is written down. Part of the grading is done
by a model, which is not perfectly consistent, so one pass or one failure
means little. What counts is the pattern over repeated runs. The tests run
again whenever the model underneath changes.

These systems fail in predictable ways, and the tests are built around them.
Left alone with a spreadsheet a model miscounts. Asked about a week, it
finds a story even when nothing happened. Asked a leading question, it
agrees with whoever is asking. Until an agent has been tested against those
failures, it does nothing on its own.

## Access

Read-only by default. Write access goes through a reviewed and logged
change. Keys live in a secrets manager, never in a prompt or a file. Each
agent gets the smallest set of data and permissions its task needs.

## The platforms' own AI

Performance Max on Google and Advantage+ on Meta already decide most of what
used to be manual: bids, placements, which ad to show. Fighting them for
control rarely pays. What I control is what they are fed: the conversions
and the values they learn from ([page 2](02-conversions-and-value.md)), the
exclusions, the brand rules, the creative portfolio. What they report about
themselves is checked in the CRM.

## The team

Everyone on the team uses AI, and the standards are shared as skills, so the
whole team works to the same method instead of each person's own prompts.
The time it frees goes to tests and to work with other teams ([page
4](04-the-week.md)). Using it to run more accounts with fewer people
watching is the wrong trade.

## Where AI goes wrong in a team

**A well-written answer is taken for a good decision.** Models write with
the same confidence whether they are right or wrong.

**AI writes the strategy.** It will produce one, and it will read like every
other company's, because that is what it learned from.

**Everything needs approval, or nothing does.** A person approving every
action soon stops reading. With nobody approving anything, one bad reading
goes straight to the account. So the control is set task by task, with the
three questions above.

## See it running

[paid-media-skills](https://github.com/franromo-growth/paid-media-skills)
holds three read-only agents built on these rules: a script does the
arithmetic, the model does the reading, and nothing can change the account.
Ten requests, each run three times against answers planted in synthetic
data: 28 of the 30 runs passed every check, and the two that failed are
published with the rest, as are new cases judged by another model and what
was changed because of them.
