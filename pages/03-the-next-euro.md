# Where the next euro goes

Every budget review ends with the same question: where should more money go,
and where should less. The usual answer is to move it towards the campaigns
with the best return.

I ask a different question: would an extra euro pay back, and where would it
return the most? Within a channel whose campaigns saturate in the same way,
the average return and the next euro rank them alike. Between channels, and
against the payback limit, they often do not. In the usual jargon, budget
follows marginal ROAS, and average ROAS only describes the past. When an
extra euro would not pay back anywhere, I spend less.

## Why the average misleads

A campaign's return is an average over everything it has spent, and that
average already includes the easiest clicks: people who were looking for us
anyway, the audience that knew us best. Extra spend buys what is left, which
is always worth less.

So two campaigns showing the same return can be in very different places.
One still has room. The other has bought nearly everything available, and
more money there returns a fraction of what the report shows. No report
shows that marginal return directly. It has to be estimated from how each
campaign has responded to changes in its own spend.

## The limit is set with finance

"Does it pay back" needs a limit. Mine is CAC payback: the months a
customer's gross margin takes to return what it cost to win them. That cost
is the full one: media, plus the sales and marketing time and tools behind
each new customer. In B2B the salespeople often cost more than the ads, and
a payback on media alone looks shorter than it is. A payback longer than a
year also counts on the customer renewing, so it rests on retention as much
as on acquisition. I agree the limit with finance or leadership in the first
month, from the cash the company has and what it is trying to do. After a
funding round it can stretch. On the way to profitability it shortens. It
changes when the company's situation changes, and never because a campaign
needs it to.

That gives two costs, for two uses. The payback the company reports, and the
limit, are on the full cost. A decision about one more euro counts only what
that euro adds: media, plus what grows with each new customer, such as
commissions and onboarding. A sales team with spare hours costs the same
with one more lead. When the team is at capacity, the next euro also has to
pay for the next hire ([page 7](07-where-paid-stops.md)).

Every euro then faces the same test: does it pay back inside that limit?
Beating another campaign is not enough. A whole budget can fail the test at
once, and when it does, moving money around will not fix it.

None of this is a rule for shrinking. When a company has raised money to
grow, the limit stretches on purpose, and the budget goes into the markets
and channels with the most room left. The difference is that the stretch is
decided with finance, with its cost in months written down, instead of
turning up later in the numbers as a surprise.

## Brand and retargeting prove what they add

The best returns in most accounts belong to brand search and retargeting.
They are also the campaigns most likely to collect demand that would have
arrived anyway, so part of their return is borrowed from other channels.

Before they get more budget, they have to prove their lift. In order of how
much I trust the answer:

- **Switch it off somewhere and compare.** Brand search off in one market or
  region for several weeks, the rest unchanged. I pick a market that looks
  like the others, competitors included, and watch the auction during the
  test: a paused brand campaign hands clicks to whoever bids next, and that
  loss is part of what the test measures.
- **The platform's own lift study.** Google and Meta both run tests with a
  control group that never sees the ads. Reliable, but they need volume.
- **A holdout audience in retargeting.** Part of the audience is kept out of
  the ads, and both groups are compared on what they buy.

Until one of these has run, brand and retargeting keep their current budget
and get nothing extra.

The split between whole channels is a bigger question than any single test
can answer. A marketing mix model (MMM) estimates what each channel
contributes from the history of spend and sales. The usual advice is to wait
for two or three years of weekly data, but Bayesian models such as Google's
Meridian can take earlier test results as a starting point and use regional
data, so a first version is useful with less history. It still needs spend
that moves across channels and enough sales to learn from; below that, the
holdouts carry the decision on their own. The holdouts above are what keep
that model honest.

## Moving the money

I keep two rhythms apart.

Every week I check that each campaign spends what was planned and that
nothing has broken, such as a budget running out at noon. Nothing is judged
at that point.

I judge results only after a full sales cycle. In B2B a lead becomes
pipeline weeks after the click, so a budget change is read once the leads it
bought have had time to get there, against what it was expected to do, and
undone if it did not deliver. In a small account one step may never show in
the counts. Then it is judged on whether the money went where the plan said,
and the question it raised goes to a test.

Safe step sizes differ by platform and change over time; the guidance below
was checked against each platform's help pages in December 2026. Since
October 2026 Google no longer shows a learning period after a budget or
target change. A large jump in a target still moves delivery for days, and
bigger steps push spend into weaker auctions and blur what caused the
result, so the steps stay moderate there too. Meta says a large budget
change can restart learning and publishes no safe percentage, so there I
move in small steps, one change at a time.

## What goes wrong at most budget reviews

**Budget follows the best return.** It flows to brand search and
retargeting, the plan promises growth, and the growth never shows up,
because the extra money bought demand the business already had.

**Then it happens every month.** The same campaigns get the money at every
review and saturate. The rest never get enough spend to gather data or
improve, so they stay behind and seem to confirm the decision. Before I cut
a weak campaign, I look at why it is weak: structure, targeting, the ad, the
landing page. Most are fixed by changing one of those, not by cutting their
budget.

## See it running

[growth-budget-planner](https://github.com/franromo-growth/growth-budget-planner)
estimates the marginal return of every campaign and tests it against the
payback limit, on the same synthetic company. Its curves give every campaign
of a channel the same shape, so inside a channel it ranks them as their
average return does; the difference shows between channels and in the total.
There, brand search shows €4.54 per euro, yet with brand switched off for
eight weeks 88% of its clicks arrived anyway (somewhere between 60% and all
of them). That is measured in clicks; eight weeks in one market are too few
to measure it in leads. Following the best average return promises +3.81%
and delivers +0.12%. An extra euro across the budget, brand search and
retargeting aside, takes 21 months to pay back against a limit of 18,
counting media alone and contracts that renew. With sales and marketing
costing as much again, it would take 41. It also shows where growth would
come from. Two Spanish campaigns, one in search and one on Meta, deserve
more budget and cannot absorb it: the first loses its impressions to ad
rank, the second has reached most of its audience, so the lever there is the
bid, the ad and the audience. And it proposes raising generic search in
Germany and France by 30% as a test: it is the only channel whose next euro
pays back on the central estimate, and its range is too wide to settle
without one.
