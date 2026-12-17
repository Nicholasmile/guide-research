# GUIDE Research & Analytics — v2 Redesign (Web Standard)
Date: 17 Dec 2026
Owner: Malik Kolade Ishola, Lagos, Nigeria
Live site (OLD v1, still live — Malik has not pushed v1 or v2 yet): https://guideresearch.maliikolarewajuishmko.workers.dev
Repo: https://github.com/Nicholasmile/guide-research (main)
This folder: ~/workspace/guide-research/upgraded-site-v2/ — NOT pushed to GitHub, NOT live. Malik pushes himself; no GitHub credentials were used here.

## Why v2 exists
v1 kept the original design system, so visually almost nothing changed. Malik said "nothing has changed in the design". v2 is a full rebuild of index.html from scratch, using a modern professional-services pattern. The content, prices, contacts, and functionality are the same; the look, type, spacing, and page order are new.

## Template pattern used
Researched 2026 professional consulting patterns (Flat White / Westbridge / Keel Partners style):
1. Hero answering in 7 seconds: what, who for, outcome, one CTA — with the Complete Package as a visible card on the right.
2. Credentials strip directly under the hero, navy band, number-first.
3. "This is for you if…" problem strip.
4. Services as 6 scannable cards, 3 across on desktop, each with positioning, 3 deliverables, and a pricing signal.
5. Pricing as cards, not just tables — Complete Package ₦100,000 featured in navy, chapter bundles as a table inside a card, standalone services as a table inside a card.
6. Proof, number-first, with an honest testimonial placeholder (see below).
7. How you work, 4 steps.
8. Founder section.
9. Engagement Terms summary.
10. Articles preview (reusing articles.json).
11. FAQ.
12. Enquiry form + contact, final CTA.

## What changed visually vs v1
- Serif display headings: Fraunces (600/700) for H1/H2, Inter for body. v1 used Inter for everything.
- Larger type scale: H1 44–60px desktop (v1: 34–48px), H2 32–42px, lead 17.5px.
- More whitespace: sections 88px (64px mobile), wider gaps, 16px card radius, soft shadows.
- Hero is now light (off-white gradient) with a white package card, not a navy aside. The navy is used for the credentials strip, the featured pricing card, the contact card, and the footer — so the page reads as light, with navy as accent.
- Sticky nav reduced to 5 items: Services, Pricing, Founder, Articles, FAQ, plus a Request a Quote CTA.
- Hero is 60–70% viewport height and answers in 7 seconds; v1's hero was mostly a service list.
- Pricing is now three cards side by side, with the Complete Package featured. v1 was a navy panel plus two tables below.
- Founder section is a two-column layout with a 4:5 photo area, credentials chips, and LinkedIn link.
- New sections v1 did not have as sections: credentials strip, "This is for you if…", proof/numbers, and process as a 4-card row.
- Focus-visible states, reduced-motion support, skip link, mobile-first breakpoints (960px / 600px) are all in the new CSS.

## What did NOT change
- All facts, prices, and contacts are exact. Complete ₦100,000; Chapters 1–5 ₦70,000; 1–3 ₦40,000; 1–2 ₦25,000; Ch3 ₦10,000; Ch4 ₦35,000; Ch5 ₦15,000; Data Sourcing ₦10,000; Plagiarism ₦20,000; Journals ₦10,000.
- Contacts: WhatsApp 09010175707 (Primary), Phone 07065121337 (Second Line), Email theguideanalysis@gmail.com, Lagos, Nigeria. LinkedIn https://www.linkedin.com/in/malik-kolade-7905b142b
- Functionality preserved from v1: selectServiceOption() pre-filling the enquiry form (now also resets card Select buttons correctly), FAQ accordion, reveal-on-scroll, mobile drawer, form validation and submit via WhatsApp/email (no backend), articles grid loading from articles.json with RSS fallback. Form field names/ids are unchanged: consultationForm, fullName, phoneNumber, serviceSelect, deadlineDate, departmentFormat, researchTopic, emailSubmitBtn, formFeedback.
- SEO preserved: canonical, og tags, og-image.svg, JSON-LD ProfessionalService, sitemap/robots.
- Legal pages copied unchanged from v1: terms.html, privacy.html, refunds.html, and linked in the footer. Their settings are Malik's: retention 3 months, refunds 7 working days, disputes 14 days negotiation then Lagos State courts.
- articles.html, articles.json (3 articles), admin/index.html copied unchanged. Admin was NOT touched.

## What was NOT invented
- No fake testimonials, no fake client names, no invented results. The proof section uses only verified numbers: 25+ research projects, CGPA 4.35/5.00, 20+ students mentored (including 15+ above 250 in JAMB), and the model range OLS → GMM.
- Testimonials: the proof section says plainly that testimonials are collected with written permission and none are published yet, with a WhatsApp link to share feedback. Do not add quotes without written approval.
- No invented timelines, payment percentages, or CV price. Where v1 said "confirmed in writing" / "price on request", v2 says the same.
- The founder photo is a placeholder: index.html looks for founder-photo.jpg in the repo root, and falls back to an "MKI" monogram if the file is not there. No stock photo was used for Malik.

## Files in this folder
- index.html — NEW v2, from scratch (the only rebuilt file)
- articles.html, articles.json, admin/index.html — copied unchanged from v1
- terms.html, privacy.html, refunds.html — copied unchanged from v1
- og-image.svg, sitemap.xml, robots.txt — copied unchanged from v1
- README-V2.md — this file

## How to deploy — Malik pushes himself
No GitHub credentials were used here, and nothing was pushed.

1. Download guide-research-v2.zip, unzip it.
2. Copy the contents of upgraded-site-v2/ into your local guide-research repo folder, overwriting index.html. Do not copy README-V2.md into the repo unless you want it there.
3. Add your headshot as founder-photo.jpg in the repo root (square, at least 800x800). No code change needed.
4. From a terminal in that folder:
```
git status
git add index.html articles.html terms.html privacy.html refunds.html og-image.svg sitemap.xml robots.txt founder-photo.jpg
git commit -m "v2 redesign: new web-standard layout, founder, pricing cards, SEO and legal pages"
git push origin main
```
If it is not a git repo on that computer, clone first:
```
git clone https://github.com/Nicholasmile/guide-research.git
```
5. Wait for Cloudflare to redeploy, then check the live site: hero, credentials strip, pricing cards, founder section, /terms.html, /privacy.html, /refunds.html, /sitemap.xml.

## Still needs Malik
- Headshot: add founder-photo.jpg (see above).
- Testimonials: collect 2–3 with written permission before publishing any quote.
- Still to confirm (same as v1): payment split percentages, payment methods, typical timelines, first instalment refund position, CV starting price.
- Domain: staying on the free workers.dev address for now, per Malik's decision 17 Dec 2026.
