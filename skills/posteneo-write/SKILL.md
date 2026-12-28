---
name: posteneo-write
description: >-
  Write a post for a brand in Posteneo: the hook, one version per connected network written for that network, hashtags, image, and a thread where the idea needs room. Use for any request to write, draft, rewrite or improve a social post, caption, tweet, thread or carousel for a brand in Posteneo: "write a post about X", "escribe un post", "draft a thread", "make this punchier", "adapt this for Instagram". Leaves drafts in review. Not for planning many posts (posteneo-plan) or a whole launch (posteneo-launch).
---

# Write a post

## Before writing

`get_brand_kit`. What matters most in it, in this order: the voice contrasts ("we sound X, never Y"), the example posts (like this / not like this), the guardrails and banned words, the positioning, the proof points you are allowed to cite, the offers you can point to, and the pillars.

## The first line

The first line decides whether the rest is read. Write three that work in different ways (a specific number from the proof points, a question the audience is already asking, a plain statement of the stance), pick the one that is both true and specific, and say why. Never promise in the hook what the post does not deliver.

## One version per network

Write each one for its network. The same text pasted everywhere is flagged, and reads as a copy.

- **Instagram:** needs an image or video. Only the first 125 characters show before "more": the hook fits there. Links in captions are not clickable, so point to the profile. Few, relevant hashtags.
- **Facebook:** links are clickable and get a preview. Short and plain.
- **X:** 280 characters, links count as 23. When the idea needs room, use `thread_parts` (each within the limit) rather than squeezing. `first_comment` is published as the closing reply: put the link there when the first post reads better without it.
- **Bluesky:** 300 characters with the link in full. Conversational. Threads and the closing reply work as on X.
- **LinkedIn:** up to 3,000 characters, but only the first lines show before "see more": open with the point, then short paragraphs. No threads. A link in the text gets no preview card, so add an image or put the link in `first_comment`. Posteneo gets no views or reactions back from LinkedIn profiles: judge those posts by link clicks.

`get_platform_guidelines` has the current limits. Check it instead of trusting your memory.

## Image

Follow the brand's `visual_style` and the campaign's art direction. `render_design` for a composition of your own, `render_branded_image` for the ready-made templates, `list_media` for the brand's photos. Look at every image you get back, keep the text on it short and different from the caption, and give it `alt_text`.

## Create

Show the user two options when they asked for one post. When they choose, `create_post_drafts` with the variants, `pillar_id`, the media, and `suggested_at` if a date was agreed. To change a draft later, `update_post_draft`.

## Read the warnings

The answer comes with warnings: a banned word, a first line Instagram would cut, a link where it is not clickable, the same text on two networks, images without alt text, no pillar. Fix them with `update_post_draft` before telling the user the post is ready.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
