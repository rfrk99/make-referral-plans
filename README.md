# make.com referral code: what the pc= link actually unlocks, which plan you need, and whether free is enough (plan and price table inside)

A make.com referral code is the word sitting after `pc=` in a registration URL. That's the whole mechanism, and Make's own affiliate documentation spells it out: the code is the string after `pc=`, and it travels with the link into the signup flow.

What that code is worth depends entirely on which code it is. Public invitations carry different rewards. One documented invitation gives a month of Core plus 10,000 credits; others hand you the standard Free tier at 1,000 credits a month. The code in the link on this page, `pc=mation`, has no published reward page anywhere I could find, so the only number you can trust is the one the registration screen shows before you finish signing up.

What follows: the current plan and price table, where the free tier actually breaks, which paid tier is worth the money, and the four reasons a referral link quietly does nothing.

> **Most people should register free and stay there for a week.** The Free plan gives 1,000 credits a month, two active scenarios and 3,000+ app integrations with no card required. If you need a third scenario running at the same time, or API access, Core is the cheapest plan that removes the cap. Whichever way you go, register through the link first, because the offer displayed at signup is the only version that binds.
>
> 👉 [Open the Make registration link and check the offer on your signup screen](https://www.make.com/en/register?pc=mation)

## The plans, what they cost, and who each one is for

Make prices on a credit slider, so a single "starting at" figure is misleading on its own. The table shows both ends of what's published: the entry price at the lowest credit volume, and the same plan at 10,000 credits a month.

| Plan | Who it's for | What you get | Price | Link |
| --- | --- | --- | --- | --- |
| **Free** | Testing one or two automations | 1,000 credits/month, 2 active scenarios, 15-minute minimum scheduling interval, webhooks, 3,000+ integrations, no credit card | $0 | [Start free](https://www.make.com/en/register?pc=mation) |
| **Core** | Anyone running three or more scenarios, or needing the API | Unlimited active scenarios, scheduling down to the minute, Make API access, higher data transfer | from $9/month; $16/month at 10,000 credits ($12/month billed annually) | [Register for Core](https://www.make.com/en/register?pc=mation) |
| **Pro** | Builders using AI steps and debugging long runs | Everything in Core, plus Make AI Agents, priority scenario execution, full-text execution log search, custom variables | from $16/month; $28/month at 10,000 credits ($21/month billed annually) | [Register for Pro](https://www.make.com/en/register?pc=mation) |
| **Teams** | Two or more people sharing automations | Everything in Pro, plus team roles and permissions, shared scenario templates, collaborative governance | from $29/month; $51/month at 10,000 credits ($38/month billed annually) | [Register for Teams](https://www.make.com/en/register?pc=mation) |
| **Enterprise** | Organisations with compliance requirements | Custom functions, enterprise app integrations, SSO, dedicated audit logs, overage protection, 24/7 support, GDPR / ISO 27001 / SOC 2 controls | Custom quote | [Register and request Enterprise pricing](https://www.make.com/en/register?pc=mation) |

Two things to know before you read those numbers as final. Make renders its prices as images on the pricing page, so any figure quoted outside the app is a reading of a screenshot rather than a text value, and the price moves with the credit slider. Set your own monthly volume on the pricing screen and compare that figure, not the entry price.

API rate limits step up with the tier as well, from 60 calls per minute on Core up to 1,000 on Enterprise. That only matters if you're calling Make's API from outside, which is a Core-and-above feature anyway.

## Why the same "referral code" gives different people different rewards

Make doesn't run one universal signup bonus. It runs an affiliate program where each affiliate's code can carry a different promotion, or none at all. Three documented examples show how far apart they sit:

- **One invitation code** carries a free month of the **Core** plan with **10,000 credits** attached, valid for one month, for new accounts registering through that link.
- **Another** advertises **1,000 credits per month**. That is simply the standard Free Forever allowance, available to anyone who signs up with no code at all.
- **A third** bundles the Free tier with "up to 15% off" annual billing on paid plans.

These are three different codes, and none of them is the code in this page's link. Anyone telling you that "a make.com referral code gets you 10,000 credits and 15% off" is merging three separate offers into one sentence that no single link delivers.

There's a second trap in that list. A reward described as "1,000 credits/month" isn't a bonus on top of the free plan. It **is** the free plan. If the offer you're shown matches what you'd get by signing up cold, the referral bought you nothing except a cookie.

Since `pc=mation` has no published terms, treat the registration screen as the source of truth. If it shows a Core month with a credit allowance, that's your deal. If it shows the plain Free plan, you've lost nothing, and you can still decide on a paid tier afterwards with the pricing in front of you.

## Why a referral link sometimes does nothing

Four things break the chain, and three of them have nothing to do with the code being invalid.

**You're already logged in.** If your browser has an active Make session, the registration URL can drop you straight into your existing organisation dashboard instead of the new-user flow. No signup screen, no offer, no way to apply anything retroactively.

**The account already exists.** These are new-user promotions. Adding `?pc=` to a login you already own is not documented to activate any reward, and affiliate systems generally can't attach an existing user to a referral after the fact.

**Region and campaign rules apply.** Reward amounts vary by region, account status and whether the required first steps were completed. A code that works for someone in one country can present differently in another.

**It isn't a coupon.** Nothing gets pasted at checkout. A referral code decides which plan and allowance your new account starts on. There's no discount field waiting for it when you enter card details.

If the promotion doesn't appear on your signup screen, don't buy a plan hoping it shows up later. Ask Make support about eligibility with the referral details first, and keep a record of what the screen displayed.

## Is the free tier actually enough?

The free plan has three limits worth understanding before you assume you'll outgrow it, and one of them catches almost everyone.

**1,000 credits a month.** Every module action in a scenario counts as one credit, so a five-module workflow that runs 200 times burns roughly 1,000 credits. That's your entire month on one automation. Branching, iterators and aggregators can push the count higher than the module number suggests, which is why guessing "how many workflows fit in 10,000 credits" is a waste of time. Build one real scenario and watch the usage counter for a few days.

**Two active scenarios.** A scenario is one workflow. Two active at once means the third has to be switched off, so the common setup of form-to-spreadsheet, new-email-to-task and a Slack alert is already one over the limit. You can build as many as you like, but only two can be live.

**15-minute minimum interval.** Scheduled scenarios can't run more often than every 15 minutes on the free plan. If your automation needs to react within a minute, that's the wall. Webhooks are included on the free tier, which helps for anything triggered by an incoming event rather than a timer, but the scheduling floor applies to everything else.

Free is genuinely enough for one or two automations that don't need to fire instantly. It stops being enough the moment you want a third workflow live, minute-level scheduling, or API access.

👉 [Register free and see what your account is actually credited](https://www.make.com/en/register?pc=mation)

## Which paid tier to buy, and when

**Core** is the plan most people land on because it removes the two limits that hurt: unlimited active scenarios and scheduling down to the minute. It also opens the Make API. If your reason for upgrading is "I have more workflows than slots", Core solves it and nothing above Core solves it better.

**Pro** adds Make AI Agents, priority scenario execution, full-text log search and custom variables. The log search is the underrated one. Once you're running a dozen scenarios that touch each other, finding which run failed and why is most of the debugging work. If you're building AI steps into workflows, Pro is where those features live. If you're not, the extra spend buys you very little over Core.

**Teams** adds shared scenario templates, roles and permissions, and governance. Those only mean something when more than one person touches the automations. A solo operator on Teams is paying for seats they don't have.

**Enterprise** is for compliance requirements: SSO, audit logs, custom functions, enterprise app integrations, overage protection. Pricing is a quote, not a list price, so there's nothing to compare until you talk to sales.

The short version: two scenarios and no urgency, stay free. More than two scenarios or you need the API, buy Core. AI agents, custom variables or serious log searching, buy Pro. Multiple people, buy Teams.

👉 [Compare Core and Pro before you enter payment details](https://www.make.com/en/register?pc=mation)

## Monthly or annual: what the discount is really worth

Annual billing is cheaper on Core, Pro, Teams and Enterprise. The size of the gap depends on the credit volume and the plan, and the numbers circulating online don't agree. Referral pages advertising this perk quote "up to 15% off" annual billing. At the 10,000-credit level, the annual rates work out closer to 25% lower: $12/month against $16/month on Core, $21 against $28 on Pro, $38 against $51 on Teams.

Neither figure is a promise for your account. Toggle monthly and annual on the pricing screen with your own credit volume set, and read the two numbers it gives you.

The practical advice is boring and correct: run monthly for the first billing cycle. Credits are consumed at a rate you can't predict from a feature list, and a plan sized wrong for a year is a worse deal than a plan sized right at full price.

## Four things that go wrong after signup

**Registering before opening the link.** Open the invitation link in a browser where you're not signed in, then create the account with an email you control. Opening it afterwards does nothing.

**Not checking the signup screen.** Confirm the plan name and credit allowance that appear during registration, then confirm the same thing inside the account dashboard. Screenshot both. If support ever needs to check your eligibility, that's your evidence.

**Treating credits as money.** A credit is platform usage capacity, not a balance you can withdraw or convert. It buys module executions inside Make and nothing else.

**Forgetting that connected services bill separately.** Make's allowance covers Make. If a workflow calls a paid AI model, that model's account, plan and usage charges are yours on top. The same goes for every app you connect: grant only the access the workflow actually needs, because a scenario with write permissions it never uses is a liability, not a convenience.

## FAQ

**Can I apply a make.com referral code to my existing account?**
Assume no. These offers are written for new registrations, and an existing login won't necessarily activate anything. If you want to test it, do it with a fresh account on an email you control rather than gambling on your current workspace.

**Is the reward paid every month?**
Depends on the code. The Core-plus-10,000-credits offer is a one-month introductory grant, not a recurring top-up. The "1,000 credits/month" figure is the standard Free plan allowance, which does renew monthly because that's how the free tier works.

**Is a referral code the same as a coupon?**
No. There's no discount code field at checkout. Referral codes determine the plan and allowance a new account starts on; billing discounts come from choosing annual billing.

**How many workflows will 10,000 credits buy?**
Nobody can answer that without your scenario. One module action equals one credit, so the count depends on how many modules each workflow has, how often it runs, and whether loops multiply the actions. Build one, run it for a week, read the usage number.

## Before you commit

Pick by constraint, not by tier name. Two live scenarios and a 15-minute rhythm is enough, so stay on Free. A third workflow or minute-level scheduling pushes you to Core. AI agents, custom variables or full-text log search push you to Pro. A second person touching the automations pushes you to Teams. Compliance requirements push you to a quote.

Two checks before any card gets entered. First, read the offer on the registration screen and confirm it matches what you expected, since that screen is the only authoritative statement about what `pc=mation` carries. Second, set your real monthly credit volume on the pricing page and compare monthly against annual at that volume, not at the entry price.

Make's background, for context: the product was formerly Integromat and now operates under the Make brand as part of Celonis, with 3,000+ app integrations and AI automation built into the scenario builder.

👉 [Use the Make referral link to start your account and confirm the offer at signup](https://www.make.com/en/register?pc=mation)
