---
name: posteneo-goals
description: >-
  Turn what the business needs into a few measurable goals for a brand in Posteneo, each with a target, the baseline Posteneo measures itself, and a guardrail. Use when the user says "set goals", "KPIs for social", "metas", "what should we aim for", "how do I know if this is working", turns up with a wish like "grow our following", or get_analytics shows no goals. Not for reading results week to week (posteneo-review).
---

# Goals

"Grow on social" and "go viral" are wishes. A goal is a number over a window that the brand can move and that serves something the business needs.

## Steps

1. **Read.** `get_brand_kit` (offers, pillars) and `get_analytics` over 30 and 90 days. If the business need is not clear, ask: be known, traffic, sign-ups or sales?
2. **Go from the need to the metric that reflects it:**
   - being known: `reach` or `views`;
   - trust: `engagement_rate`;
   - traffic: `clicks` (Posteneo's short links);
   - sign-ups or sales: `conversions` (needs the tracking snippet from `get_brand_kit` on the site; if it is missing, say so and leave a task with `create_tasks`).
     `followers` and `posts` support a goal; they are not the result.
3. **Propose 2 to 4 goals**, never more than 5. For each: metric, network (or all), window (7 or 30 days), where it stands today, the target, and why it is reachable from there. Raise the brand's own number; do not borrow another brand's.
4. **Give each growth goal a guardrail**: a second metric that must not drop (more followers, engagement rate not under today's). It keeps the goal from being met by cheating.
5. **No data yet?** Say it. Propose learning goals (publish steadily for four weeks) and set the numbers afterwards.
6. **Wait for the user's yes**, then save each with `set_brand_goal`. Posteneo measures the baseline; you cannot send it and should not compute it yourself. `clicks` and `conversions` are for the whole brand, not one network.
7. **Close** with what you will do differently to move each goal and when it gets reviewed.

## Reading them

`get_analytics` starts with `goals`: current value, progress, baseline, whether the guardrail holds. A goal marked as a learning goal had no data when it was set: once there is data, propose a realistic number.

## Next

`posteneo-plan` to plan toward the goals; `posteneo-review` to check them weekly.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
