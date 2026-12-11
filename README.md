# Search Atlas review: what $99–$999/mo buys, why OTTO's fixes mostly live in JavaScript, and how fast credits burn (a public test with 18 planted errors)

Search Atlas sells four plans at $99, $199, $399 and from $999 a month, offers a 7-day trial on each, and publishes no free tier or annual discount. What decides whether it's worth the money is the automation. OTTO edits your pages on your behalf, and the only public hands-on test I could find went badly: 18 errors planted on a test site, 12 found, and none of the 9 approved fixes present in the plain HTML that GPTBot and ClaudeBot actually read.

That doesn't make it useless. It makes it a tool you supervise line by line, with a monthly bill that can move once you cross your credit allowance. Below: what each plan unlocks, what the ten toolkits contain, the OTTO test in detail, how the credit meter runs, what cancellation and refunds actually look like, and who should skip it.

> **Quick pick**
> - **One site, one person, no ads:** Starter at $99/mo. It includes 1 project, 1 seat, OTTO on a single site and 2,000 tracked keywords.
> - **One brand that publishes content or buys ads:** Growth at $199/mo. It has 120,000 credits, a second AI visibility project, Meta and Google Ad Studio, and free 1:1 onboarding.
> - **Agency with a handful of client sites:** Pro at $399/mo. It has 4 AI visibility projects, 20,000 LLM queries and white-label dashboards.
> - **Ten-plus sites:** Agency from $999/mo.
>
> 👉 [Start the 7-day free trial](https://dashboard.searchatlas.com/register?fpr=li-33b640)

## All four plans, and where the ceilings sit

Prices below are the published monthly rates in USD, taken from the pricing page on 25 November 2026. Billing is flat monthly. No annual discount is listed, and there is no free plan, so the trial is the only way in without a card charge.

| Plan | Price | Credits and key limits | Best for | Get it |
| --- | --- | --- | --- | --- |
| Starter | $99/mo | 50,000 Universal Credits; 1 project; 1 seat; OTTO on 1 site; 2,000 tracked keywords; 50,000 audit pages; 1 AI Visibility project with 500 credits; 3 Google Business Profiles | A single site run by one person | [Start on Starter](https://searchatlas.com/pricing/?fpr=li-33b640) |
| Growth | $199/mo | 120,000 credits; 2 AI Visibility projects; 3,500 LLM queries; Google and Meta Ad Studio; free 1:1 onboarding | One brand adding AI-search tracking and paid ads | [Start on Growth](https://searchatlas.com/pricing/?fpr=li-33b640) |
| Pro | $399/mo | 400,000 credits; 4 AI Visibility projects; 20,000 LLM queries; white-label dashboards; more LLM platforms including Perplexity and Claude | An agency delivering under its own brand | [See Pro before you buy](https://searchatlas.com/pricing/?fpr=li-33b640) |
| Agency | from $999/mo | 1,000,000+ credits; 50,000 LLM queries; 100 Google Business Profiles; 100 Hyperdrive credits; priority support | A portfolio of client sites | [Check Agency pricing](https://searchatlas.com/pricing/?fpr=li-33b640) |

Starter's ceiling is the one that surprises people. One project means one site. One seat means one login, so a two-person team is already on Growth. An agency with three clients can't run them on Starter at all, and that's before the 2,000-keyword cap starts to bite.

The step from Starter to Growth doubles the credit pool and adds Meta and Google Ad Studio, which matters only if you'll actually use the ads side. Pro is where white-label dashboards and the wider set of AI platforms appear, which is why most agencies end up there rather than on Growth.

## What the ten toolkits actually do

Search Atlas bundles ten modules into one login: AI SEO (home of OTTO), Site Metrics (Search Console and GA4 connections, rankings, competitors, backlinks, a basic LLM visibility score), Local SEO (Google Business Profile posts and heatmaps), Content, Keywords, Report Builder, Authority Building, Smart Ads, Social, and Website Studio. Atlas Brain is a chat assistant that runs tasks across them.

Two of those modules carry more weight than the rest. Report Builder pulls Search Console, GA4, Google Ads, OTTO and Business Profile data into automated client reports, which is the part agencies tend to value. Keywords contains a Keyword Magic tool, Keyword Gap, Keyword Overview and a Rank Tracker that mirror Semrush's tools closely enough that a reviewer who tested all ten toolkits in March 2026 described the learning curve as close to zero. The same reviewer rated the AI content output average.

For technical teams, the docs publish a REST API, an MCP server reference and an OpenAPI 3.1 spec. One reviewer connected the MCP server to Claude Code. Native integrations beyond that are thin, and CMS publishing is built in rather than broad.

## OTTO's test result: 18 errors planted, 12 found, 0 fixes in the HTML

The most useful evidence on OTTO comes from a review published 5 November 2026. The setup: an 8-page static HTML site for a fictional bike repair shop, hidden from Google with noindex, with 18 deliberate errors and a clean home page as a control. The list included a 113-character title, an empty title, a duplicate title, four missing or useless meta descriptions, a page with no H1 and a page with two, three images without alt text, two broken links, a missing canonical tag, missing Open Graph tags, a thin page, and missing FAQ and blog schema.

**The first crawl returned 102 findings across 8 pages and caught 12 of the 18 errors, plus one in part.** It found every title and meta description problem except the duplicate, all three alt-text gaps, the missing H1, the missing Open Graph tags and both missing schema blocks. It missed both broken links (the report said "Issues with Links: No issues found"), the missing canonical, the duplicate title and the thin page. On the page with two H1s it only complained that the first one was too short.

Its title rewriting is genuinely good. The 113-character title came back as "Bike Repair, Tune-Ups & E-Bike Service | Pinecrest Bike Workshop".

The noise matters too. OTTO recommended meta keywords on all eight pages, including the clean control, a tag Google has ignored for years. On the reviewer's own site it flagged "Robots.txt blocking LLM crawlers" while the robots.txt explicitly allowed GPTBot, ClaudeBot and PerplexityBot, and all three fetched the page normally.

**The fixes are the bigger problem.** Nine fixes were approved. None of them reached the plain HTML. In a browser, after JavaScript ran, six of the nine were present, and one of those was hidden. OTTO's script rewrites the page after load, so a new title, new meta description or new FAQ schema exists only once JavaScript executes. Googlebot renders JavaScript, so Google can often see such changes. The test site was noindexed, so that couldn't be confirmed.

Three individual failures are worth knowing by name:

- **A hidden H1.** The new H1 on the flat-tyre page was written into a block with `style="display:none"`. Visitors never see it. Hidden text is exactly what Google's spam policies warn about.
- **Alt text that was never written.** The three alt-text fixes added image schema with a caption and no alt attribute, while the dashboard displayed "Deployed".
- **A second title tag.** On the pricing page OTTO added a new title tag and left the empty original in place.

One caveat keeps this from being the final word: the test used the script install, a single line in the page head. Search Atlas also offers a Cloudflare Worker that changes HTML before it leaves the server, plus connectors for WordPress, Shopify, Webflow, Wix, Squarespace and GoHighLevel. The reviewer did not test those, and they may reach crawlers differently. If your site runs on one of those platforms, the results could be better than what's described here, and that's worth verifying on a spare domain rather than a client's homepage.

👉 [Try OTTO on a spare site with the 7-day trial](https://dashboard.searchatlas.com/register?fpr=li-33b640)

## Rank tracking: 6 of 20 keywords had a ranking, Search Console had 12

The same review checked rank data against reality: 20 keywords, desktop and mobile, two checks six days apart, compared with the site's Search Console averages, live Google results and Semrush.

**On the second check, Search Atlas showed a desktop ranking for 6 of the 20 keywords and a mobile ranking for 6. Search Console showed 12 and 13.** Among the keywords both sources had, two of six desktop positions landed within about two places, and two of six on mobile.

Two cases show the size of the gap:

- A software keyword was reported at desktop position 1 on both checks. Search Console averaged position 12, and live Google on the second check put it around 15, on page two.
- An API keyword jumped from 12 to 4 between checks while Search Console held at 13 and live Google showed about 13.

The first check also listed URLs that don't exist on the site, including `/Blog/SEO`, `/Comparisons` and `/Pricing`. After a refresh most rows corrected, but two desktop rows still pointed at invented paths. In the same test, Semrush placed 18 of the 20 keywords in the top 10 on 3 November.

Two billing details sit under this. Rank checks refresh weekly by default, so nothing updates between scheduled runs. A manual refresh of 50 keyword-device rows cost 500 credits, and 10 of those keywords had been added by the system rather than by the user.

## Where the credits go

Every action draws from one shared pool: audits, content generation, keyword tracking, AI visibility queries, publishing, OTTO runs. A single rank refresh costs 5 Universal Credits, and the pricing page notes that checks count refreshes, not unique keywords.

The official examples show what a plan covers in practice. Starter's 50,000 credits are quoted as enough for 50 premium AI articles, 100 AI content edits and 1,500 rank checks. Growth's 120,000 covers 100 articles, 400 edits and 4,000 checks. Pro's 400,000 covers 350 articles, 1,000 edits and 16,000 checks.

Overage is priced at $1 per 1,000 Universal Credits, and Hyperdrive credits cost $1 each. At that rate a 500-credit refresh works out to about $0.50, and burning the full Starter allowance would cost roughly $50 on top of the subscription. The plan price is a floor, not a ceiling.

Three setup behaviours catch people:

1. **Tracking is pre-ticked.** Adding a site reads your homepage, proposes keywords from your own copy, and pre-selects weekly rank tracking plus weekly AI-answer tracking on ChatGPT, Gemini and Google AI Mode, both labelled "Recommended". Leave them ticked and they spend credits.
2. **Subdomains get tracked wrong.** A test site on a vercel.app subdomain had its tracking projects created for the entire vercel.app domain rather than the site itself. Anyone on a free Wix, Shopify or hosting subdomain should check what the setup actually created.
3. **Frozen sites hold their slot.** Deep Freeze stops tracking a site but keeps its quota slot blocked for 14 days, so a replacement can't take the slot immediately.

👉 [Compare credit allowances across all four plans](https://searchatlas.com/pricing/?fpr=li-33b640)

## Stability, support, and what leaving costs

Trustpilot carries 253 reviews and the overall tone is positive: broad toolset, well-organised dashboard, daily optimisation work simplified once you learn the interface. The recurring complaints in the same pool are slow chat-only support, occasional bugs, billing errors and integration friction.

Some of the negatives are specific enough to plan around. One long review describes following the company's server-side rendering recommendation and having several client sites hang and fail to load, being told to "just use the other method", then discovering after cancellation that automated SEO reports were still going to their active clients, and as of 14 September 2026 still contacting Search Atlas to stop future billing because the payment method couldn't be removed from inside the account. That's one customer's account rather than a base rate, but billing and cancellation problems appear in the review summary as a theme, not a one-off.

Reddit sentiment splits the same way. A white-label user describes frequent crashes, slow support and reports that contradict each other. Another calls the platform garbage. A Search Atlas representative replies in the same threads, and long-term users describe the opposite experience: a year in, "robust", with on-page work, backlinks and cloud mini sites all easy; several years in, results improving and a genuinely data-driven approach. A March 2026 review of all ten toolkits also noted crashes and slow-loading reports as a known complaint, and found Content Planner not working and Content Genius stuck after about 30 minutes on one blog post. Those last two are March 2026 observations and may not describe the current build.

Third-party scores: G2 shows 4.6/5 from 159 reviews, and Capterra's value-for-money score is 4.8 from 73.

**Cancellation and refunds**, per Search Atlas's own help centre: you can cancel at any time, which stops the next renewal and leaves access running to the end of the paid period. An automatic refund applies only to your first paid invoice, within 48 hours on monthly or quarterly billing or 72 hours on annual billing, and only if you've used less than 10% of any tool's quota. Monthly and quarterly refunds are for the full amount; annual refunds are 50%. Renewal charges, promotional plans and anything outside those limits go to manual review instead of an automatic refund.

Deep Freeze, which preserves OTTO's changes on a site after you cancel, used to cost $99 and is now free according to a Search Atlas representative replying on Reddit. Worth confirming with support, since it changes what you keep after leaving.

👉 [Start on the plan that matches your site count](https://dashboard.searchatlas.com/register?fpr=li-33b640)

## Who should buy it, and who shouldn't

Search Atlas fits you if you're paying for three or four separate subscriptions and want one bill covering audits, content, local, ads and AI-search visibility, and if you're willing to review every automated change before it ships. The API and MCP support make it more attractive for teams that want to pipe data into their own dashboards.

Skip it, or think hard, if:

- **You only need keyword and backlink research.** A single-purpose tool costs less and does less damage to your attention.
- **You need predictable monthly billing.** Credits make the real cost a range, not a number.
- **You run client sites you don't control technically.** OTTO's changes arriving via JavaScript rather than in the HTML is a genuine risk on sites you can't test first.
- **You need audit-grade rank accuracy.** Six of twenty keywords against Search Console's twelve is not a reporting base without cross-checking.
- **Clean exit matters.** Multiple reviewers describe trouble cancelling and extracting data.

## Before you enter a card

1. Count sites, projects and seats. Starter is one of each, and a second site means Growth or higher.
2. Decide how often you need rank refreshes. Weekly is the default, and every refresh costs 5 credits.
3. Untick the pre-selected weekly rank and AI-answer tracking during setup unless you want the spend.
4. Confirm which domain the tracking project actually points at, especially on a subdomain.
5. Test OTTO on staging or a low-value property for a week before it touches revenue pages.
6. Note the refund window: first invoice only, 48 hours on monthly billing, 72 on annual, under 10% quota used.
7. Cancel before the renewal date rather than after, since cancellation doesn't reverse a processed charge.

If you're consolidating tools and will supervise the automation, Growth at $199 is the sensible starting point for a single brand, and Pro at $399 is the realistic entry for an agency. 👉 [Check current plan limits and start the trial](https://searchatlas.com/pricing/?fpr=li-33b640)
