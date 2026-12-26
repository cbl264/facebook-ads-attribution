# attribution software for facebook ads: How to choose a tool that reconciles Meta with real revenue—and where Cometly fits

If you need attribution software for Facebook ads, start with a harder question than “Which dashboard has the most attribution models?” You need to know which purchases your ads actually caused, whether Meta is receiving the same evidence you see in your reports, and what happens when the conversion closes by phone or in a CRM weeks after the click.

Cometly is built around that revenue-first approach. It connects pixel and server-side data with orders, payments and CRM outcomes, then sends conversion events back to advertising platforms through server-side connections. It is a strong candidate for advertisers whose sales do not fit neatly into a same-session Shopify order. It is less obviously the right answer if you only want a free first-click report, a lightweight store dashboard, or a platform with publicly listed self-serve prices.

**Disclosure:** the Cometly links in this article are affiliate links. If you buy through them, I may earn a commission at no extra cost to you. That only works well for both of us if you choose the right package and keep it, so the limitations and buying questions below matter as much as the recommendation.

## Cometly plans at a glance

Cometly’s current official pricing page shows three plans: **Pro, Core and Enterprise**. It does not publish dollar prices or a standard monthly or annual billing cycle for them. Pricing is tailored to the traffic you track and, for higher packages, the agents you run. Get the complete quote and contract terms in writing before treating an entry estimate as your ongoing cost.

| Plan | Price and billing | Key differences | Purchase link |
| --- | --- | --- | --- |
| **Pro** | Custom quote; priced by the traffic you track. Confirm contract and renewal terms. | The Cometly data platform without the marketing-agent layer: tracking, leads, calls and sales tied to their sources, plus dashboards and reports. The team helps with setup. | [ Get a Cometly Pro quote](https://www.cometly.com/?fpr=li-d48998) |
| **Core** | Custom quote; depends on tracked traffic and the agents you run. Confirm contract and renewal terms. | Everything in Pro, plus the marketing-agent platform, including Henry, advertising agents, AI search/SEO/content agents, outbound and sales follow-up agents, and funnel and reporting agents. | [ Get a Cometly Core quote](https://www.cometly.com/?fpr=li-d48998) |
| **Enterprise** | Custom quote. Confirm usage allowances, implementation scope and renewal terms. | Everything in Core, plus agents for departments across the company, custom internal apps, a dedicated solutions engineer and success manager, custom agent and integration builds, SSO and two-factor authentication, Snowflake and BigQuery support, and higher traffic and AI usage. | [ Discuss Cometly Enterprise](https://www.cometly.com/?fpr=li-d48998) |

For most people evaluating attribution software rather than an AI-agent program, **Pro is the package to price first**. Buying Core to obtain attribution features you only need in Pro would be an expensive way to shop. Move up only when the additional workflows, data volume or support are genuinely part of your plan.

[👉 Check Cometly and request pricing for your traffic volume](https://www.cometly.com/?fpr=li-d48998)

## Why Facebook Ads attribution still disagrees with your bank account

Meta’s own reporting is useful, but it answers Meta’s question: which conversions qualify for credit under Meta’s tracking and attribution rules? Your business question may be different. You want to know which ads produced net revenue after refunds, which campaigns acquired customers who bought again, and which leads became closed deals.

Several things pull those answers apart:

- **Privacy and browser restrictions hide parts of the journey.** Ad blockers and browser or operating-system privacy changes can prevent browser-based events from being observed. A server-side event can carry a conversion that the browser never delivered, although it still needs enough customer information for the receiving platform to match it.
- **In-app browsing breaks continuity.** A person can click a Facebook ad inside an app, visit later in another browser, and buy on a laptop. The click, the session and the payment do not automatically arrive as one neat record.
- **View credit and click credit are different evidence.** A campaign can look strong under a view-inclusive model and weak when only clicks count. Neither view is automatically dishonest, but mixing their totals makes comparison meaningless.
- **Meta can receive credit for demand another channel created.** Retargeting often harvests people already close to purchase. A blended ROAS number can hide that pattern by combining prospecting and retargeting.
- **The platform optimizes for the events it receives.** If only easy online purchases come back, the delivery system learns from easy online purchases. Repeat customers, low-margin orders and leads that never close can distort that signal.

Attribution software helps by building a separate record from first-party tracking, server-side events and your store or CRM revenue. It does not reveal a perfectly causal truth. A last-click report, a multi-touch report and a platform-optimized report are three different summaries of an incomplete customer journey. The useful tool is the one that makes its assumptions visible and lets you reconcile them with money received.

## Reporting and signal feedback are two separate jobs

This distinction prevents a surprising number of buying mistakes.

**Attribution reporting** decides which campaign, ad set or ad gets credit in your dashboard. It can compare first touch, last touch, linear, position-based, U-shaped or data-driven models, depending on the product. These models affect budget analysis; they do not automatically change how Meta delivers ads.

**Signal feedback** sends selected conversion events back to Meta, commonly through the Conversions API (CAPI). Meta can use those events for reporting, matching and delivery optimization. A tool can produce a beautiful attribution report while sending only basic purchase events—or no events at all—to Meta.

Cometly’s offering includes server-side conversion feedback. Its review material describes CAPI support for seven advertising platforms: Meta, Google, LinkedIn, TikTok, Microsoft, Reddit and Snapchat. Its documentation also describes sending events to Google as offline conversions, with rules for sending all mapped events or only attributed events. For Meta, verify your exact event mapping during onboarding rather than assuming every CRM stage or attributed conversion is eligible.

Meta also offers a feature called **custom attribution**, which is different from ordinary CAPI passback. With custom attribution, you supply granular attribution credit for each Meta ad touchpoint, based on your external analytics logic, and Meta’s ad delivery can optimize toward that credit. It can be shared through Conversions API or a supported analytics partner.

There are important catches:

- You enable it **on a new campaign only**; it cannot be added to an existing campaign.
- Meta says it typically needs **1–2 weeks of high-quality signals** before the feature is ready for campaign optimization.
- It is aimed at advertisers using highest-value or highest-volume bid strategies and able to provide order-level, click-through attribution credit and value.
- It is a poor fit when the main objective is brand awareness or upper-funnel activity.
- Ads Manager results may still differ from your external analytics tool. Meta advises continuing to use the external tool for comparison and evaluation.

Do not assume that buying Cometly—or any attribution product—automatically enables Meta custom attribution. Ask which integration workflow it supports, what credit data it can send, and whether your account and campaign type qualify.

## Where Cometly is strongest

### 1. Connecting Meta spend to revenue that arrives somewhere else

Cometly combines its pixel with server-side events and business-system data. Its positioning is especially relevant when a Meta click produces a lead, booked call or pipeline opportunity before a payment appears in Stripe, or when a deal stage changes inside a CRM.

That matters for agencies, SaaS companies, coaches, high-ticket service businesses and considered-purchase ecommerce. The Facebook campaign may be judged on cost per lead in Ads Manager even though one source of leads closes at half the rate of another. Revenue-connected attribution lets you compare campaigns on closed deals, MRR or another downstream outcome, provided your CRM stages and values are reliable.

Cometly’s API and webhook options extend this coverage. The API is intended for custom implementations where you control when events are sent, such as a back-office system or your own application. Webhooks cover many cases without that custom build. Once an event reaches Cometly, it can be attributed to a campaign, ad set and ad like other tracked events.

### 2. Multi-touch analysis that follows longer journeys

Cometly’s described model set includes first-touch, last-touch, linear, U-shaped and data-driven attribution. For a long B2B sale, the more interesting capability is not the label “multi-touch.” It is whether pre- and post-form activity remains attached to the deal.

If a prospect clicks three ads, attends a webinar, talks to sales and only later becomes an opportunity, a report that sees only the form fill cannot explain the journey. Cometly’s third-party review describes touch history being written onto deals in HubSpot or Salesforce. During a demo, verify this with your own objects and stages: the field names, touch history and revenue values should survive contact with your CRM, not just look convincing in a sample dashboard.

### 3. Setup help that can save a bad implementation

Attribution tools are unusually sensitive to setup. A missing identifier, inconsistent URL parameters, duplicate purchase events or a CRM stage mapped incorrectly can contaminate everything downstream.

Cometly includes done-for-you or guided setup depending on package. Its current pricing page describes Pro as the data platform set up with you by its team. Core and Enterprise add broader implementation and agent services, with Enterprise also providing dedicated technical and success roles.

Independent feedback has often praised onboarding. On G2, a third-party review snapshot dated September 23, 2026 recorded **4.8 out of 5 from 36 reviews**, with **34 five-star reviews**. Praise clustered around attribution detail, custom-event tracking and responsive support. The same snapshot found a much less consistent picture elsewhere: **Trustpilot at 3.6 from 92 reviews**, with a warning that only four reviews had appeared in the previous year and the sample might not be representative. There was no clear Capterra listing in that review.

That is a respectable but not overwhelming evidence base. It supports taking Cometly seriously and testing it on your own funnel. It does not justify assuming every installation will be effortless.

## The limitations you should price in

**The bill is not publicly predictable.** Cometly’s current pricing is quote-based and traffic-sensitive. Do not compare a quoted Pro price directly with a competitor’s advertised entry price without checking tracked volume, pageview or event allowances, required add-ons, implementation, support and renewal terms. More traffic is not always more revenue, and a sudden growth month can matter.

**Custom quotes create negotiation work.** Ask whether the quote is fixed for the contract term, what happens when traffic exceeds the allowance, and whether removing optional agents lowers the price. You should also request the minimum commitment and cancellation notice in writing. Those terms were not published on the pricing material reviewed here.

**Better attribution does not automatically prove incrementality.** If Cometly says an ad touched a sale, that is attribution evidence, not proof the sale would not have happened without the ad. Use geographic holdouts, audience holdouts, conversion-lift tests or another incrementality method when the budget decision justifies it. Attribution can tell you where to look; experiments help establish causation.

**Bad CRM data stays bad.** Closed-won values, refund adjustments and lead stages must mean the same thing across sales representatives. If reps mark deals late or inflate values, software cannot repair that by adding more models.

**Platform totals will not become identical.** Even a clean Cometly implementation can disagree with Ads Manager. Different attribution windows, click-versus-view eligibility, time zones, currencies, refunds and reporting dates all produce differences. Your goal is an explainable gap, not forced equality.

Before signing, ask Cometly to trace three real orders or closed deals from your business: one new customer, one repeat customer and one sale with multiple touchpoints. Then trace one non-converting lead. If the team can show the source, touch history, revenue value, event sent back and platform delivery status, you are evaluating the system rather than a slideshow.

## How Cometly compares with other types of attribution software

The best alternative depends on the evidence your business produces. These are practical fit comparisons, not claims that one tool is universally more accurate.

| Your situation | Type of tool to shortlist | Where Cometly fits | Who may suit you better |
| --- | --- | --- | --- |
| Shopify store, mostly standard online orders | Store-revenue attribution with a simple baseline | Worth testing if you also need CAPI feedback or non-store outcomes | Triple Whale is a natural first comparison; its free baseline covers first- and last-click views alongside store data, while multi-touch requires a paid plan |
| Large ecommerce program needing view-inclusive measurement and detailed signal feedback | Paid-media measurement platform | Relevant, but compare view methodology, onboarding and Meta feedback scope | Northbeam is built around paid-media measurement, verified views and Meta signal feedback |
| Webinar, course, booking or phone-led direct-response funnel | Funnel and call tracking specialist | Strong candidate if CRM and payment events are central | HYROS deserves a close look when its specific funnel, checkout, booking and call integrations match your exact path |
| Ecommerce with subscriptions, cohorts and repeat purchases | Cohort and customer-value attribution | Useful when first-order ROAS is not enough | Wicked Reports emphasizes cohorts, lifetime value and separating new-customer from repeat-customer signal |
| B2B SaaS with leads, opportunities and long sales cycles | Revenue and CRM attribution | One of Cometly’s clearest use cases | Usermaven is worth comparing if you also want product analytics and behavior around the customer journey; Dreamdata and HockeyStack fit account-centered B2B programs |
| Sales closing mainly by phone | Call tracking tied to CRM revenue | Viable only if your call and CRM path is well supported | Ruler Analytics specializes in forms, calls, live chat and offline revenue |
| B2B account-based campaigns measuring company-level engagement | Account-level journey reporting | Check whether Cometly’s deal-level workflow matches your account model | Fibbler focuses on company context from LinkedIn and Meta clicks and CRM pipeline; Dreamdata also centers accounts |

Triple Whale is a particularly sensible starting point for a small Shopify brand because its free baseline lets you compare platform reporting with orders before committing to a paid contract. That advantage narrows if your important conversions happen in Stripe, on calls or inside a long CRM process.

Northbeam and Triple Whale may feel more store-centric in their core workflows; Cometly’s appeal increases when revenue is distributed across payments, calls and CRM stages. HYROS can be the sharper candidate for a very specific direct-response funnel. Ruler Analytics is the more obvious specialist when the decisive evidence is a recorded phone lead and its later closed deal.

Do not make the decision from dashboard screenshots. Run each serious finalist against the same period and require all of them to reconcile with the same revenue definition.

## A seven-day evaluation that exposes weak tools quickly

Use a live test before you scale spend or migrate budgets.

1. **Freeze the definitions.** Write down which conversion counts as a purchase, whether refunds are subtracted, which currency and time zone apply, and whether view-through conversions are included. Record Meta’s window separately from your software’s model window.
2. **Separate prospecting from retargeting.** Blended totals can make retargeting look like the engine of growth. Compare the two on new-customer orders and contribution margin, not just ROAS.
3. **Trace test journeys end to end.** Click a tagged ad, browse on one device and return on another if relevant, then complete a lead or purchase. Confirm campaign IDs survive landing pages, cross-domain steps and checkout.
4. **Reconcile against actual orders.** Match a sample of attributed orders to store or Stripe records. Check duplicates, refunds and orders that should not exist. A credible setup explains most revenue without claiming more than the business earned.
5. **Inspect feedback separately.** A conversion visible in a Cometly report does not prove Meta accepted or matched it. Check event delivery, deduplication, match quality and which value and currency were sent.
6. **Check the CRM join.** For lead generation, take a known closed deal and follow it backward. Then take an ad-sourced lead with no deal and confirm it has not been assigned revenue.
7. **Price the real configuration.** Give each vendor the same monthly tracked traffic, number of ad accounts, integrations and support requirements. Include implementation and required add-ons in the comparison.

A healthy attribution system will still have unexplained revenue at the edges. Direct visits, offline conversations and returning customers do not disappear because software assigns every order to an ad. Treat a tool that accounts for suspiciously close to 100% of revenue with skepticism.

## Questions to get answered in writing before you buy

Send these to Cometly with your quote request:

- What exact unit determines my price: tracked users, sessions, pageviews, events, domains or something else?
- What happens when I exceed the allowance? Is there an overage, a forced upgrade or only a renewal adjustment?
- Which attribution models and historical lookback windows are included in Pro?
- Which Meta events can be sent through CAPI, and can I choose between all events and only attributed events?
- How are view-through conversions, cross-device journeys and deduplication handled?
- How do Stripe payments, refunds, subscriptions and repeat orders map to customer records?
- Which CRM stages can be sent back to Meta, and are there restrictions on doing so?
- What setup is included in the quoted fee? Who installs pixel and server-side tracking, and who validates deduplication?
- Is Meta custom attribution supported by the integration, or is the feedback standard CAPI passback?
- What are the contract length, renewal increase, cancellation notice and refund terms?
- If I choose Core, which specific agents will use my attribution data, and can Pro later be upgraded without reimplementation?

If an answer depends on your setup, ask for it in the order form or implementation plan. That is more useful than a verbal assurance during a sales call.

## Should you buy Cometly?

Choose Cometly if your Facebook Ads decision depends on revenue that takes work to connect: CRM opportunities, closed-won deals, Stripe payments, calls, subscriptions or multiple pre-purchase touchpoints. Its combination of server-side tracking, multi-touch reporting, conversion feedback and implementation help addresses the parts of the problem that a basic pixel dashboard leaves behind. Pro should be your default starting point for pricing unless you already know you want the agent platform.

Look elsewhere or run a smaller baseline first if your business is a straightforward online store with a tight budget and you mainly want to compare Meta’s claimed conversions against orders. A free store-attribution baseline may answer that question before you need a custom-quoted platform.

For B2B, lead generation and mixed payment funnels, Cometly belongs on the shortlist. Make the decision on three traces—a new customer, a repeat buyer and a long-cycle closed deal—plus a written quote with overage and renewal terms. If those traces reconcile cleanly, the remaining question is not whether another dashboard has more charts. It is whether the revenue signal is good enough to change how you spend.

[👉 Start with Cometly and request a quote for Pro](https://www.cometly.com/?fpr=li-d48998)

If you already know you need cross-department agents, custom integrations or warehouse-level deployment, use the same route to scope Core or Enterprise rather than assuming the lowest package includes them:

[👉 Scope the right Cometly package for your business](https://www.cometly.com/?fpr=li-d48998)
