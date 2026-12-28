---
name: posteneo-review
description: >-
  Review how a brand is doing in Posteneo and decide what changes: goals against their targets, what worked and what did not, the funnel, open tasks, experiments, and next week's plan. Also designs and reads A/B experiments. Use when the user asks "how are we doing", "weekly review", "revisión semanal", "what worked", "why did this post flop", "should we test X", "A/B test", "which hook works better", or at the end of a week or a campaign. Not for a site and SEO audit, which starts from get_audit_data.
---

# Review and experiments

## The weekly review

1. **Read.** `get_analytics` for 7 and for 30 days, `list_tasks`, and `get_calendar` for next week.
2. **Start with the goals** (`goals`): which is reached, which is behind, which is below its baseline, which guardrail broke. A learning goal that now has data gets a real number: propose it.
3. **Then the content:** the post that did best and why you think so, the pillar that did best (`by_pillar`, only if each has several posts), the networks, the weekdays and hours. And what did not work.
4. **Then the money:** `funnel` (link clicks, conversions, revenue) against the four weeks before. If conversions are zero because the site has no tracking snippet, say that instead of concluding nothing converts, and leave the task.
5. **Decide three things:** one to repeat, one to stop, one to test. What is worth testing goes into an experiment, not into a hunch.
6. **Next week:** if `get_calendar` has gaps or the `pillar_mix` is off, propose the posts that are missing and create them with `create_post_drafts` once the user agrees.

Keep it to a screen. With few posts, say that there is not enough to conclude.

## An experiment

Organic social is not a lab: few posts and an algorithm in the middle. Discipline makes up for it, not decoration.

1. Check `get_analytics` for past experiments. If this was already tested, say so first.
2. Propose the test and wait for the user's yes: **one** variable (the rest the same: network, pillar, format, time of day unless time is the variable), the network where the brand posts enough, the metric that reflects the goal, the smallest difference that counts (20% unless there is a reason), what arm A does and what arm B does.
3. `create_experiment`. Then `create_post_drafts`: at least 3 posts per arm, alternating arms on comparable days and hours, each with `experiment_id`, `experiment_arm` and `pillar_id`. Between the arms only the variable changes.
4. Tell the user when it can be read: 3 measured posts per arm and 7 days from the first. Once the first post is published the rule is locked.
5. When asked for the result, `get_experiment` and report it as it is. `waiting` means there is no result yet. A tie is a result. Close it with `conclude_experiment` only with what the numbers show, and say what changes in the plan. It is a direction, not proof.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
