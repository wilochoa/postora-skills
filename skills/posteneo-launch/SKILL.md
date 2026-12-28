---
name: posteneo-launch
description: >-
  Plan and prepare the launch of a product, feature or offer for a brand in Posteneo: a campaign in three stretches (before, the day, after) with its posts, images, tracked links, an email and the tasks that are not posts. Use when the user says "I'm launching X", "launch plan", "plan de lanzamiento", "announce the new version", "turn this changelog into posts", or gives a launch date. Not for the regular calendar (posteneo-plan).
---

# Launch

A launch is an arc over two to four weeks, not one announcement. What happens before and after decides whether the day works.

## Steps

1. **Read.** `get_brand_kit` (offers, proof, pillars, connected networks), `get_analytics` (what worked, the funnel, the goals) and `get_calendar` around the date. Ask what counts as success: sign-ups, sales, a waiting list.
2. **Propose the plan in three stretches and wait for the user's yes:**
   - **Before (1 to 2 weeks):** the problem it solves, behind the scenes, a waiting list. Build the expectation without showing everything.
   - **The day:** the main announcement on each connected network, with one call to action and the link to the destination.
   - **After (1 to 2 weeks):** proof from the first users (only real ones), frequent questions, use cases, a reminder.
3. **Agree the look.** Propose an art direction that starts from the brand's `visual_style` (`get_image_brief`) and save it with the campaign.
4. **Create the campaign** with `create_campaign`: name, objective, key messages, dates, `art_direction`, a goal (`goal_metric` and `goal_target`) and its posts, each with one variant per connected network, its `pillar_id` and a suggested date. Link tracking is on by default, so web links are tagged and counted.
5. **Images.** `render_design` for compositions of your own and `render_branded_image` for the templates, varying the layout. Then `get_campaign_images` to look at the set together and redo what repeats or clashes.
6. **Links outside the posts.** `create_short_link` for the bio, the newsletter and communities, and tell the user where each one goes.
7. **Email.** If the brand has subscribers (`list_emails`), `create_email_draft` for the day. Leave it in review: a person sends it on the day, or you do with `send_email` on the day itself, only if `audience.agent_sending` is true and the user says yes to the final email and the number of recipients.
8. **What is not a post** becomes a task with `create_tasks`: update the landing, install the tracking snippet if it is missing, prepare answers to questions, tell the people who could share it.
9. **Close** with the campaign link, what a person must approve and schedule, and what you will check a week after with `get_campaign` and `get_analytics`.

## From a changelog

When the source is a changelog or a commit range: drop what users do not notice (refactors, dependencies), turn each change that remains into what a person can now do that they could not before, and group the small ones into one post.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
