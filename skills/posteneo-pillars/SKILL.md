---
name: posteneo-pillars
description: >-
  Define a brand's content pillars in Posteneo: the 3 to 5 themes it keeps posting about, saved as data so every post is filed under one and results can be compared by theme. Use when the user asks "what should I post about", "content pillars", "pilares de contenido", "content themes", when their feed feels random, before planning a month, or when get_brand_kit says the brand has no pillars. Also files existing posts under pillars. Not for writing the posts (posteneo-write) or planning dates (posteneo-plan).
---

# Content pillars

A pillar is a subject the brand owns: "payroll without a specialist", "the craft of coffee, demystified". "Educational", "behind the scenes" and "promotional" are not pillars. They are intents and formats, and they fit any brand, which is the problem.

## Steps

1. **Read.** `get_brand_kit` (positioning, stances, audience, proof, offers, and any pillars already there) and `get_analytics` over 90 days (what worked; `by_pillar` if pillars exist).
2. **Gather 8 to 12 candidates**, written as subjects:
   - from positioning and stances: the theme the brand wants to be known for (the signature);
   - from the audience's problems: what hurts them, not what the product has;
   - from proof and experience: what the brand can teach with authority;
   - from the people behind it: what creates closeness;
   - from the offers: at most one, and in the minority.
3. **Test each one.** Drop any that fails the first or the last:
   - Ownable: why is this brand in particular credible or different here?
   - Relevant: does the audience actually care?
   - Strategic: does it push a real goal (discover, trust, convert)?
   - Sustainable: can you name ten post ideas right now?
4. **Propose 3 to 5** (6 is the limit). For each: name, what it covers, why it is this brand's, the funnel stage it serves, three concrete post ideas and the share of posts you would give it (shares add up to 100 or less). Mark the signature. If the brand has no theme of its own, say so instead of inventing one.
5. **Wait for the user's yes**, then save the whole set, in order, with `set_content_pillars`. To change an existing pillar send its `pillar_id` as `id`. A pillar left out is archived; its posts keep their history.
6. **File what already exists.** `list_posts`, then `assign_pillar` for the posts that belong to a pillar, published ones included. Leave untagged what fits none.

## Reading the results later

`get_analytics` returns `by_pillar` and `get_calendar` returns `pillar_mix` (the real split next to the planned one). Compare pillars only when each has several posts.

## Next

`posteneo-goals` if the brand has none, then `posteneo-plan`.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
