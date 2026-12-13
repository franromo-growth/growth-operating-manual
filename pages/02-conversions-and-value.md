# Which conversions count, and what they are worth

Every bidding system optimises for the conversion I give it and, where it
can bid on value, for the value I put on it. If either is wrong, the
platform does exactly what I asked and brings more of the cheapest leads.

My rule is to bid on the deepest stage that still gives the platform enough
volume, with room to spare, and to give every lead a value the day it
arrives, even though that value is an estimate. A rough value that ranks
leads in the right order, sent today, teaches the algorithm more than an
exact one two months late.

## First, the stages in writing

Before any conversion goes to a platform, marketing and sales agree in
writing what each stage means: what makes a lead qualified, what counts as a
demo held, when an opportunity opens. Each definition says who marks it in
the CRM and when. Otherwise "qualified" quietly changes meaning every time
the sales team changes, and the bidding learns from it.

## How deep to bid

The deeper the stage, the closer it is to revenue and the fewer events the
platform has to learn from. Google asks for about 15 conversions in 30 days
on a conversion action before Target ROAS can be set, and maximising
conversion value has no minimum at all. That floor is where a strategy may
start, not where it is stable. A strategy learns from the conversions of the
campaigns that share it, so I want about 1.5 times that per strategy: one
month 30% below normal should still clear the floor.

Meta sets its bar per ad set: about 50 results in the week after the last
significant edit, or the ad set stays in learning. Few B2B accounts reach
that on any stage, the lead included. There the answer is fewer ad sets,
each with more to learn from, and Meta judged on the CRM's cost per
qualified lead rather than on its delivery status.

How deep depends on the campaign:

- **Campaigns with volume** can bid on qualified leads or opportunities.
  Brand search and retargeting often have it, but they mostly collect demand
  that would arrive anyway ([page 3](03-the-next-euro.md)), so a deeper
  signal there makes them better at harvesting existing demand rather than
  adding customers.
- **Prospecting and new campaigns** bid on the lead, with a value, until
  they have the volume to go deeper.

A new stage starts as a secondary conversion, visible in reports but with no
weight in the bidding, and stays there until its count has matched the CRM
for a few weeks.

Upload windows also limit the choice. Google accepts a conversion up to 90
days after the click, or 63 when the person can only be matched by email. A
stage that usually happens later than that cannot be the bidding goal,
however valuable it is.

## A value on the day the lead arrives

Waiting for the sale to know what a lead is worth means waiting weeks, long
after the platform has stopped learning from that click. So every lead gets
a value when it arrives, from what the form and the funnel already say:
business or free email, company size, job title, what the person did before
converting. The closer to the ideal customer, the higher the value.

Closed deals recalibrate it, monthly or quarterly depending on volume.
Getting the order right matters most: if the platform knows that a lead from
a 200-person company is worth more than one with a free address and no
company, it learns the right thing even when both figures are a little off.

A small market starts from the average of the others, and its own sales earn
weight as they add up. A handful of unusual deals cannot move it far.

The value belongs to the lead, whatever channel brought it. The channel a
CRM records is the last click, so a value per channel would pay brand search
for demand that other channels created. What I do check, channel by channel,
is whether leads close as their values predicted. When one channel's leads
close clearly worse, the correction goes into that channel's target and
budget, and the value of the lead stays as it is.

## Consent, and what the platforms cannot see

In Europe a share of visitors refuse tracking, and the share differs by
country. Consent mode lets Google estimate the conversions it cannot
observe. Enhanced conversions, which match on hashed email, and server-side
tagging (measurement from the company's own server rather than the browser)
recover part of the rest. Those two only recover conversions from people who
consented but whose conversions the browser lost. The people who refused
stay in consent mode's estimate, counted and never identified. All three are
part of the setup from the start.

The estimated conversions are useful for bidding. For counting they are a
model, and I keep them apart from what the CRM records. When a market's
consent rate changes, after a new banner or a new law, its platform numbers
move without anything having happened to the business.

## One shared count

Each platform counts conversions its own way, with its own attribution
window and its own idea of who saw what. Their figures are good for
comparing campaigns inside that platform. Comparing platforms and markets
for budget starts from one shared count of leads, stages and revenue. It
lives in the CRM, or in the data warehouse (BigQuery, Redshift) where the
CRM is joined with product and billing data, which is the better place when
there is one. On these pages, "the CRM" means whichever of the two holds
that count.

Adding the platforms together gives more sales than the business has,
because each one claims the same customer. First-party data fails as well: a
form change drops the click identifiers (gclid, fbclid and the rest, the
code that ties a sale to its ad click), a consent banner hides people. So an
agent checks the CRM against every platform each day, and a gap that moves
is treated as a fault until someone shows it is not. A stage that stops
arriving shows within a day. A partial loss in a small market takes a few
weeks of data to stand out from normal variation, so that alert runs on
weekly data.

The CRM has its own bias. It records the last click, so channels that start
the conversation, LinkedIn above all, look worse in it than they are, and
brand search looks better. The CRM is right for counting what happened.
Deciding what each channel caused needs the tests on [page
3](03-the-next-euro.md).

## Two ways to get it wrong

**Every lead gets the same value.** To the platform they are all worth the
same, so it looks for the cheapest. Cost per lead improves, and a month
later the pipeline is worse and nobody connects the two.

**The platforms' totals are added up.** Two platforms claim the same sale, a
third counts people who only saw an ad, and the sum justifies more budget
than the business earns back.

## See it running

[crm-to-bidding](https://github.com/franromo-growth/crm-to-bidding) applies
these rules to synthetic data with known faults built in: values per stage,
market and lead profile, small markets blended towards the rest, and a check
of every platform against the CRM. There, a German lead from a company of 50
to 199 employees is worth €158 with a business email and €62 with a free
one, and Meta reports 1.30 leads for every lead in the CRM. Meta's leads
also closed at about half of what their profile predicted, so Meta's
cost-per-lead target, measured on the leads in the CRM, starts at about half
of what the values alone imply. And no Meta ad set there can leave learning:
the whole account brings 22 leads a week, against the 50 one ad set needs.
