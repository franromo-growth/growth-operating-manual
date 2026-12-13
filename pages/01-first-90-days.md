# My first 90 days

How I start as the first Head of Growth at a company that already runs paid
acquisition: Google, Meta and LinkedIn live, a team or an agency running
them, and a number leadership believes.

Why 90 days and not 30. In B2B a lead becomes a sale weeks after the click,
so a change I make in the first month cannot be judged until the third.
Thirty days is enough to understand the business. Proving anything takes
longer.

## The principle

> In the first 30 days I fix what leaks and can be undone, and I leave
> alone anything that resets the algorithms or the team's way of working,
> even where I would do it differently. I cannot defend a change before I
> can measure it.

## Week 1: find the number leadership trusts

- **Where leadership's numbers come from.** Before I open an ad account I
  find the report leadership trusts and how it is built. Then I set it
  against the CRM, the data warehouse if there is one, and the platforms
  until there is one source of truth: the same lead, the same sale and the
  same euro, counted once.
- **What sales sees.** Sales knows which leads are worth calling and which
  never answer. Talking to them surfaces problems no dashboard shows.
- **The funnel, in person.** I fill in the forms, book the demo and follow
  my own lead to the sales team. A slow reply or a broken calendar link
  shows up there before it shows in any report.
- **What a customer is worth.** Lifetime value, what it costs to win a
  customer (CAC), and how many months of margin it takes to earn that back
  (CAC payback). Without those three, sizing any priority is guesswork.

## Days 1 to 30: understand, and fix only what leaks

The people who run the work every day usually do it that way for a reason: a
gap in the wider strategy, a constraint nobody wrote down, or history. Some
of their workarounds close gaps and others cause them. This month is for
telling which is which. Changing how the team works can wait.

**What I fix now.** Changes that are cheap, reversible and backed by clear
evidence. Broken tracking, forms that fail, leads that reach nobody. Every
week they stay open costs money and data. Spend that is plainly wasted goes
too: a campaign sending traffic to a broken page, a placement that has not
produced a lead in months. Switching those off resets nothing worth keeping.

Slow follow-up from sales also costs money, but it is not a quick fix. It
starts as a conversation with the head of sales in week one, and the fix is
agreed with them.

**What waits.** Anything that starts a new learning phase in the bidding
systems: the conversion a campaign bids on, a new account structure, or on
Meta a budget change large enough to restart learning. This month the
business keeps running as it was.

**Fixing the data without touching the bidding.** I build better measurement
alongside the old one. The new conversion runs as secondary, observed and
not bid on, until it is validated. Only then does it become the goal the
algorithms optimise for.

## Day 30: what I deliver, and what I don't promise

- A report built on the validated source of truth: one view of acquisition,
  and the levers to improve it, ranked by expected impact.
- An agreed direction, set with leadership, for a goal marketing and sales
  share, measured in qualified pipeline or revenue. Getting sales to sign up
  to the definitions and the number usually takes the rest of the quarter,
  and I plan for that.
- A dashboard everyone can see, built on that goal, where each team finds
  its own numbers and its own impact.

What I don't promise: a target for acquisition cost or volume before the
source of truth is validated, because until then nobody knows what the
current number really is.

## Days 31 to 90: work across teams

By now the first changes have had time to show results, so the plan can go
further: joint work with sales, links with SEO and lifecycle, experiments
with a clear question.

This is also when the structure changes, if it has to. The usual first one
is pooling campaigns that each see too few conversions for their bidding to
learn well, so one strategy learns from all of them. It waits until now
because the source of truth decides which conversions are worth pooling.

I also automate the repetitive work, such as reporting and the weekly
account review, with a person approving every change that moves money. The
time it frees goes to the projects that need several teams working on one
priority at once.

The question that decides this stage is whether the next euro pays back. It
is worth answering before anyone promises growth.

## The classic first-quarter mistake

Rebuilding the accounts in week two to show activity. New campaign
structure, new bidding strategy, sometimes a new agency. Every algorithm
starts learning again, several effects mix at once, and when results dip in
month two nobody can say why. By then the team that knew the business has
been overruled when it should have been brought along, and what worked at
the new Head's last company turns out to have been a hypothesis.

## See it running

[crm-to-bidding](https://github.com/franromo-growth/crm-to-bidding) checks
the CRM against the platforms. In its synthetic data, where the faults are
planted deliberately and documented, it catches a form that silently loses
30% of the Italian click identifiers. Italy sends about 15 leads a week, so
it takes two weeks of data to tell that loss from noise.
[growth-budget-planner](https://github.com/franromo-growth/growth-budget-planner)
answers whether the next euro pays back, and in the same data it does not.
