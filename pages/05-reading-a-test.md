# How I read a test

Most growth teams run tests, and far fewer change a decision because of one.
The statistics are rarely the problem. More often nobody wrote the test down
before it started, so whatever came out could be read as a win.

## Written before it starts

Every test gets a short card before launch. If the second line stays empty,
because no decision depends on the result, it does not run.

1. **The question.**
2. **The decision it will change,** and what we do in each case.
3. **The metric,** in the shared count (the CRM or the warehouse), at the
   earliest stage that predicts pipeline.
4. **The smallest effect it can detect** with the volume it will get.
5. **How long it runs,** in whole weeks: the time the metric takes to
   mature, plus the weeks the smallest effect needs.
6. **The result that makes me act,** and the one that makes me stop.

## What deserves a slot

The tests worth the time are on large levers:

- whether brand search and retargeting add anything, or collect demand that
  would arrive anyway;
- the conversion a platform bids on, and the value it carries;
- the offer and the page a click lands on;
- creative concepts, judged on the leads they bring.

The list is ranked by expected impact and by whether the result could be
read at all. A big question that cannot be measured yet waits until there is
a way to measure it.

## Can it be read?

That is settled before launch. B2B has few sales, so the metric is usually a
qualified lead or an opportunity, whichever predicts pipeline.

The smallest detectable effect is calculated from the expected volume. If it
is larger than any change I could realistically expect, the test cannot
answer the question. It then gets bigger, with more regions, more weeks or a
bolder change, or it does not run. A test that could never have found
anything still spends budget and time, and wears down the team's trust in
testing.

## Which tool

Google and Meta both have built-in experiments that split traffic or
audiences. For questions they cannot split cleanly, such as brand search or
a whole channel, I switch it off in some regions and compare them with the
rest.

Whatever the tool, the result is read in the shared count, not in the
platform. A platform reporting on its own test uses its own attribution,
which is part of what is being tested. When the shared count has too few
events for the effect, as in a brand holdout in one market, the card names
the closest measure with volume and what it cannot show.

## Reading the result

The result is compared with the threshold on the card and read as a range. A
12% lift with a range from −5% to +29% might be anything from a loss to a
big win.

Before believing it, I check that nothing else interfered: another change in
the same weeks, seasonality, a tracking fault, a few large deals carrying
the whole difference. Segments are only read if the card listed them. Cut a
result enough ways and some segment will always look like a winner.

## Three endings

**It wins.** It rolls out in steps, and the first step is watched as if it
were still a test, because a result measured on part of the traffic does not
always hold on all of it.

**It loses.** It is undone and written down.

**It is inconclusive.** That is a result too: any difference is smaller than
this business can detect. The choice then goes to cost and simplicity, and
the test is not extended week after week in the hope that it turns.

## The record

Every card ends up in one place everyone can read, with the result and the
decision added. A year on, that record stops the team testing the same idea
twice and shows leadership what testing has paid for.

An agent prepares each readout: the numbers, the range, the checks for
anything that interfered. A person reads it and makes the call.

## How tests get wasted

**The test stops in its first good week.** Early results swing the most. The
duration on the card is kept.

**The winner is picked on a platform metric.** A variant with a better click
rate or a cheaper lead can still bring worse pipeline. The metric on the
card decides.

**Many small tests that nobody can interpret.** I would rather run one test
large enough to read, on a question that matters, than ten too small to find
anything.

## See it running

[growth-budget-planner](https://github.com/franromo-growth/growth-budget-planner)
proposes three tests rather than a bigger budget move, because on its
synthetic data one budget step cannot be read in leads: a second brand
holdout, a first retargeting holdout and one larger move in generic search.
[paid-media-skills](https://github.com/franromo-growth/paid-media-skills)
compares each Meta ad with the rest of its campaign on cost per qualified
lead, and on qualified share with how often luck alone would give a gap that
large, and only calls an ad weak when both point the same way.
