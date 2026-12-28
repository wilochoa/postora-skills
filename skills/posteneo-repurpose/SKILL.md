---
name: posteneo-repurpose
description: >-
  Get more out of what a brand already has in Posteneo: turn one idea, article or post into versions for several networks, and bring back old posts that did well as new versions. Use when the user says "repurpose this", "reutiliza esto", "turn this blog post into posts", "recycle our best posts", "what can we post again", or the calendar needs filling without new ideas. Not for writing from scratch (posteneo-write).
---

# Repurpose and recycle

Two different jobs. Repurposing takes one idea across networks now. Recycling brings a post back months later. In both, the new piece is rewritten, never pasted.

## Repurpose one idea

1. `get_brand_kit`. Put the core idea in one sentence. If you cannot, the source has several ideas: pick one.
2. Write a version for each connected network, each with its own angle, not the same text trimmed:
   - a short post with a hook for X or Bluesky, or a thread when the idea has steps (`thread_parts`);
   - a carousel of 4 to 6 images for Instagram (`render_branded_image` with the steps template, or `render_design`);
   - a post with a story or an example for Facebook.
3. `create_post_drafts`, on different days according to `get_calendar`, each with its `pillar_id`.

## Recycle what worked

1. `get_recycle_candidates`: posts more than 60 days old that the team marked as evergreen or that are among the brand's best by engagement rate. If the list is empty, say what it takes: older posts with results, or posts marked evergreen in Posteneo.
2. For each candidate worth it, read the original with `get_post` and say in one line why you think it worked (the hook, the theme, the format). Drop what has expired: promotions, dates, old numbers.
3. Propose a new version of each: another hook, the fact updated, another format (a text post as a carousel or a thread) or another network. Wait for the user's yes.
4. `create_post_drafts` with `recycled_from` set to the original's `post_id`, its `pillar_id`, and a suggested date. Do not stack two recycled posts in the same week.
5. Close with what is in review and which original each one comes from.

## Note

A candidate is a starting point. Publishing the same words twice teaches the audience to skip the brand.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
