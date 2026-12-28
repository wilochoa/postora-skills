---
name: posteneo-brand-setup
description: >-
  Set up a brand in Posteneo from the user's project: create it, fill its brand kit (voice, audience, positioning, proof, colors, fonts, logo) from what the repo and site actually say, and ask for what cannot be read. Use when the user says "set up my brand", "add this project to Posteneo", "configura mi marca", "create the brand kit", has just connected Posteneo, or get_brand_kit shows the journey at the foundation stage. Not for writing posts (posteneo-write) or choosing themes (posteneo-pillars).
---

# Set up a brand

The brand kit is what every other skill reads first. A thin kit produces generic posts, so this is where the time goes.

## Steps

1. **Find the brand.** `list_brands`. If it exists, `get_brand_kit` and fill the gaps instead of starting over. If not, `list_workspaces` and `create_brand` (needs the admin role) with the time zone the business works in and the language it publishes in. One brand, one language: a second language is a second brand (`duplicate_brand`).
2. **Read the project before asking anything.** README, landing copy, `package.json`, the theme (CSS variables, Tailwind config) for colors, the font setup, the logo file (`public/`, `assets/`, `app/icon.svg`). If there is a site, read it too.
3. **Fill the basics** with `update_brand_kit`: description, industry, value proposition, audience, tone in two sentences, 3 to 5 voice attributes, emoji usage, keywords, banned words, usual hashtags, calls to action, colors (primary first, `#rrggbb`), fonts (Google Fonts names when possible), visual style.
4. **Fill what keeps the brand from sounding like any other**, only from what is written down:
   - `positioning`: what is different from the alternatives and why to believe it.
   - `voice_contrasts`: 2 to 4 pairs "we sound X, never Y", read off how the project writes.
   - `proof_points`: numbers, named customers, results, credentials that are already public. Never rounded up.
   - `offers`: where posts can send people (sign-up, trial, docs, newsletter), with the link.
   - `example_posts`: 2 or 3 of the brand's own posts or blog lines as "like this", if it has any.
5. **Ask for what a repo cannot tell you**, then save it: the stances the user defends (`stances`), topics to avoid and claims not to make (`guardrails`), competitors and whether to name them (`competitors`), and when AI-made content is disclosed (`ai_policy`). An unanswered question stays empty.
6. **Logo.** `set_brand_logo`, preferring the SVG from the repo.
7. **Networks.** You cannot connect them: the account owner signs in in the browser. `get_connection_guide` says what is missing; walk the user through it.
8. **Close** with what you filled, what you inferred and should be checked, what is still empty, and the link to the brand.

## Done when

`get_brand_kit` shows the journey past the foundation stage, or you have told the user exactly what is still missing and why you could not fill it.

## Next

Themes come next: `posteneo-pillars`. Then `posteneo-goals`.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
