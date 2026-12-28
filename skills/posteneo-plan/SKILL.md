---
name: posteneo-plan
description: >-
  Plan a brand's content calendar in Posteneo for the coming weeks or month: what goes out, on which network and day, spread across the content pillars, and leave the posts as drafts for review. Use when the user says "plan next month", "content calendar", "plan mensual", "what do we post this week", "fill the calendar", or the calendar has gaps. Needs pillars first (posteneo-pillars). Not for a single post (posteneo-write) or a launch (posteneo-launch).
---

# Plan the calendar

A plan is a mix, not a list: the right themes in the right proportion, on days that are free, for networks that are connected.

## Steps

1. **Read.** `get_brand_kit` (voice, pillars with their planned shares, connected networks, journey), `get_analytics` (goals; which pillars, networks, weekdays and hours did best), `get_calendar` for the period (what is already there, `empty_days`, `pillar_mix`) and `list_campaigns` (do not collide with one).
2. **No pillars?** Stop and define them with the user (`posteneo-pillars`). A month planned without themes is a month of one-offs.
3. **Decide the volume** with the user: a cadence they can keep. A steady three a week beats a burst that stops.
4. **Lay out the mix.** Give each pillar its share of the slots. Promotion stays in the minority. Check `get_recycle_candidates` for one or two old posts worth a new version.
5. **Propose a table and wait for the user's yes:** date, network, pillar, the idea in a line, and the format. Put the strongest ideas on the weekdays and hours that worked best, if there is enough history to say so.
6. **Write and create** with `create_post_drafts`, in batches if there are many: one variant per connected network, each written for that network (see `posteneo-write`), with `pillar_id`, `suggested_at` in the brand's time zone, and media where the network needs it (`list_media`, `render_design`, `render_branded_image`).
7. **Check the result:** `get_calendar` again. The mix should be near the planned shares and no day should be crowded.
8. **Close** with the review links and what a person still has to do (approve, schedule, add photos).

## Notes

- If `get_brand_kit` or `get_calendar` say publishing is paused, tell the user before scheduling anything.
- Instagram needs an image or video for every post.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
