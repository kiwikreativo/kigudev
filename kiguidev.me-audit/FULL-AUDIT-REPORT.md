# kiguidev.me SEO audit: getting US leads

**Date:** 2026-12-12. **Scope:** all 15 live pages, this repo, Search Console, lab performance tests and web searches. Follows the 2026-11-25 audit in the repo root.

> **Updated 2026-12-14 after owner review.** Items marked **Fixed** are done in the repo and go live with the next deploy. Scores and measurements are from December 12, before these fixes.

## Summary

**The site works. Almost nobody is being shown it.** All 15 pages are indexed, load fast and have no blocking technical problem. But between September 9 and December 9, Search Console recorded:

| | Total | From the US |
|---|---:|---:|
| Times shown in Google | 24 | 5 |
| Clicks | 0 | 0 |

The first data is from November 11, so the site has about one month of search history. Low numbers are normal at this age, but two things will keep them low:

1. **No page targeted what a US client would search for.** On December 12, every service title said "in Costa Rica" and no service page mentioned US clients. The titles are now fixed (see item 1); pages for narrower searches are still to come.
2. **Google has little outside evidence about you.** The domain is not in Common Crawl's link data, and a web search for "kiguidev" did not return the site. The only links I confirmed are the footers of three client sites.

More technical SEO will not fix either one. SEO is also unlikely to bring leads in the next few weeks. Use direct outreach for the first US clients, and build pages and links alongside it.

**Health score: 72/100.** This rates the site itself, not its visibility. It isn't comparable with November's 75, because this audit scores content and page targeting against US clients.

| Category | Weight | Score | Why |
|---|---:|---:|---|
| Technical | 22% | 94 | All pages indexed, redirects and canonicals correct |
| Content | 23% | 55 | Short case studies, testimonials not shown |
| On-page | 20% | 58 | Titles aimed at Costa Rica, generic headings |
| Structured data | 10% | 85 | Valid, one date warning |
| Performance | 10% | 95 | Lighthouse 99, LCP 1.0 s (lab) |
| AI search readiness | 10% | 60 | Crawlable, but little outside evidence to cite |
| Images | 5% | 60 | Optimized; project pages use contextual photos |

Scores are my judgment, based on the evidence below.

## What holds back US leads

### High

**1. Service titles targeted the wrong country. Fixed.** This was the title shown in Google and the browser tab, not text on the page. The code joined two pieces, so searching the repo for the full title found nothing: ``title={`${service.title} Services in Costa Rica`}`` in [src/pages/services/[slug].astro](../src/pages/services/%5Bslug%5D.astro). Each service now has its own `seoTitle` in [services.ts](../src/data/services.ts), written for US small businesses.

**2. General "hire a web designer" searches are held by marketplaces.** The searches I ran returned mostly Clutch, Upwork, Fiverr, Twine, Contra and GoodFirms. A new one-person site will not outrank them soon.
*Status:* Contra and Upwork profiles exist; the other platforms are next.
*Next:* write pages for narrower searches. Logistics and customs companies are the best first test. Meguis is real proof, you work in two languages, and my search for customs broker web design returned few specialists. It is one search and one client, so treat it as a test.

**3. Case studies are short and show no results.** They run 238–308 words including menus and footer.
*Decision:* project images stay as they are. Each page has a "View live project" button that shows the real work.
*Optional:* add text only, such as a result you can back up.

**4. Testimonials aren't on the site. Waiting for approval.** Quotes from Meguis, DeCorazonJoss and Kalta are in [SectionTestimonialsHome.astro](../src/components/Portfolio/SectionTestimonialsHome.astro), which no page uses. They stay off until each client approves the wording.

**5. Very few other sites link to you.** Meguis, Kalta and DeCorazonJoss do.
*Decision:* no credit links on Stack Chef and Eghee, since neither site is set up for search.
*Next:* directory profiles and client reviews. Don't buy links.

### Medium

**6. US buyers' first questions went unanswered. Fixed.** The [FAQ](../src/data/faq.ts) now covers working with US clients and hours, payment in US dollars, how quotes work, and typical timelines.

**7. The "Menu" button was unreadable on phones in light mode. Fixed.** It worked when tapped, but its label was dark text on a dark background. See [the earlier screenshot](screenshots/home-mobile.png).

**8. Contact was hard to find on phones. Partly fixed.** The mobile menu now has "Let's talk", which goes to the form. Still open: the contact section says "None of the available times work for you…", but its booking button is commented out.

**9. You can't tell where leads come from.** There is no analytics. The form sends events that nothing records.
*Fix:* add a privacy-friendly analytics tool, connect the existing events, and update the privacy policy to match.

**10. Homepage headline. Keeping it.** "Useful digital experiences" stays, with the lines above and below it explaining the work.

### Low

- **"Mobile Enhancement". Fixed.** The name stays. "Mobile-friendly website fixes" is now in its Google title, Google description and short description.
- **Joined headings. Fixed.**
- **Form typo "Mobile Enhacement". Fixed.** The server still accepts the old spelling from pages opened before the deploy.
- **Date warning on About. Fixed.** Google will confirm after its next crawl.
- **Contrast:** Lighthouse also flags text in the teal contact section.

## What already works, so leave it alone

- All 15 pages are indexed, and Google agrees with every canonical.
- Old URLs redirect correctly. `www` redirects to the main domain, and missing pages return 404.
- Lighthouse on the homepage (mobile): performance 99, SEO 100, agentic browsing 100, accessibility 97.
- AI crawlers (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot) can reach the site, and `llms.txt` is in place.

## Not measured

- **Search volume and difficulty:** OpenSEO had 5 credits left, so I spent none. The topics suggested here are unverified.
- **Exact Google positions:** my searches used a general web search tool, not live US Google rankings.
- **Full backlink profile:** no Moz, Bing or paid backlink data.
- **Real-visitor speed and behavior:** no GA4, and I had no Chrome field data.
- **Google Business Profile:** not checked.
