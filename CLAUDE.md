# Project: energyshapes.com, "Home Energy Upgrade"

## About this site
- Website: https://www.energyshapes.com/ (always use the https www version)
- Business/topic: Educational guides, comparisons and calculators about heat pumps,
  HVAC systems, insulation, water heaters and home energy upgrades
- Target audience: Homeowners researching upgrades and comparing quotes in the
  US, Canada, UK and Australia
- Language: English
- Built with: Plain static HTML files (no CMS), hosted on Vercel (vercel.json)

## Site structure
- Articles live in: /guides/
- Post format: one .html file per article, named with the URL slug
  (e.g. guides/heat-pump-installation-cost.html)
- Template used for posts: copy the structure of an existing guide, such as
  guides/heat-pump-installation-cost.html (head, header, footer, CSS, scripts)
- Images: there is no images folder at the moment. Do not add images unless I ask.
  Only suggest image ideas with alt text.
- Other files: index.html, about.html, contact.html, privacy.html, cookie-policy.html,
  disclaimer.html, sitemap.xml, robots.txt, llms.txt, Ads.txt, vercel.json

## Existing guides (use for internal links)
- /guides/heat-pump-installation-cost
- /guides/central-air-conditioner-replacement
- /guides/attic-insulation-types-cost
- /guides/heat-pump-vs-gas-furnace
- /guides/heat-pump-water-heater
- /guides/home-energy-assessment
- /guides/fiberglass-vs-cellulose-insulation
- /guides/ducted-vs-ductless-hvac
- /guides/heat-pump-vs-conventional-water-heater
Internal links must use the full form, e.g.
https://www.energyshapes.com/guides/heat-pump-vs-gas-furnace

## Before doing anything
Read the whole site first: index.html, several existing guides, and the shared CSS
and scripts inside them. Note the tone of voice, heading style, article length,
layout, CSS classes, calculators, FAQ format, disclaimer wording and how internal
links are used.

## Design rules (strict)
- Reuse the existing template, components and CSS classes exactly.
- Never add new fonts, colors, styles or libraries.
- A new article must look identical in structure to my existing guides, including
  header, footer, canonical tag, meta tags, Open Graph tags and structured data
  if the existing guides have them.
- The canonical URL must be https://www.energyshapes.com/guides/[slug]
- Do not edit any existing page unless I ask.

## When I give a keyword, follow these steps in order
1. Search the keyword on the web and open the top 8-10 ranking competitor pages.
2. For each page, record: title, headings (H2/H3), topics covered, approximate
   word count, important terms used, and FAQs.
3. Build a gap table: what most competitors cover, what they miss, and what
   our article can add that is better. Consider region differences
   (US, Canada, UK, Australia) as a possible gap.
4. Show me the gap table and a proposed outline. STOP and wait for my approval.
5. After approval, write the full article.
6. Save it in /guides/ using my existing template, then open a pull request
   (do not push directly to the main branch).
7. In the pull request description, list which existing files should also be
   updated for the new guide (sitemap.xml, the homepage guide cards in index.html,
   llms.txt). Do NOT edit them unless I approve.

## Writing rules
- Write like a professional with real experience in home energy, heating, cooling
  and insulation.
- Use correct industry terms (e.g. SEER2, HSPF2, COP, R-value, Manual J load
  calculation, air sealing) and explain them briefly in plain language.
- Match the site's tone: calm, practical, plain language, "practical over hype".
  Explain the factors behind a cost, not just a headline price.
- Match the site's existing spelling and wording (for example "labour").
- Make assumptions visible. Say what a figure includes and leaves out.
- Costs and savings are estimates. Always say they depend on location, home,
  equipment and installation quality.
- Encourage independent assessments and qualified local contractors. Include the
  same kind of educational-not-professional-advice note the other guides use.
- Clear headings, short paragraphs, practical advice, a short list of questions
  to ask installers, and one FAQ section at the end.
- Use the target keyword naturally in the title, first paragraph, one or two
  headings and the meta description. No keyword stuffing.
- Write an SEO title (under 60 characters) and meta description (under 160).
- Add 2-4 internal links to relevant existing guides.
- Suggest image ideas with alt text (suggestions only).

## Never do
- Never copy sentences from competitor sites. Use them only for research.
- Never invent statistics, studies, quotes, prices, incentive amounts, client stories
  or personal experience. If a fact is needed and I'm unsure, mark it as [VERIFY]
  or ask me. Incentives and rebates change often, so verify them from official
  government or utility sources.
- Never claim results or credentials I haven't given you.
- Never change site settings, config files or deployment files
  (vercel.json, robots.txt, Ads.txt, .well-known).
- Never add affiliate links, ads or product endorsements.

## My real experience (use this in articles)
