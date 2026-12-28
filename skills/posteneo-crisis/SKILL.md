---
name: posteneo-crisis
description: >-
  Stop and handle a problem with a brand's social presence in Posteneo: pause everything that is queued, review what is about to go out, and prepare a careful response. Use when the user says "stop everything", "pause the posts", "pausa todo", "we posted something wrong", "people are angry", "there's a crisis", when bad news makes the scheduled posts look tone-deaf, or when a mistake is found in queued content. Acts first (pause), then helps think.
---

# Crisis

When something goes wrong the first job is to stop making it worse. Scheduled posts keep going out on their own; a cheerful promotion in the middle of a problem is how a small issue becomes a big one.

## First: stop

1. `list_brands` to find the brand, then `pause_publishing`. Nothing of that brand leaves the queue while it is paused, scheduled posts and retries included. It needs the admin role; if the tool says the user is not an admin, tell them who can do it and where.
2. Tell the user it is paused and that **only an admin can resume it, in Posteneo** (brand settings). You cannot. When it resumes, posts whose time passed go back to approved to be given a new time.

## Then: see what is there

3. `get_calendar` for the next two weeks and `list_posts` with status scheduled: what was about to go out? Flag anything that would read badly now (promotions, jokes, anything touching the subject). The user decides; `unschedule_posts` takes a post out of the queue.
4. `list_comments` to read what people are actually saying, in their words. Separate the real problem from the noise.

## Then: respond with care

5. Ask the user for the facts before writing a word: what happened, what is confirmed, what is being done, who decides. Do not fill gaps with assumptions.
6. If a public response is right, draft one: what happened in plain words, what the brand is doing, when there will be more. No excuses, no blame, no promise the brand cannot keep, nothing the user has not confirmed. `create_post_drafts` leaves it in review; a person approves it.
7. Replies to individual people follow the same line, short, and move to a private channel when personal details are involved (see `posteneo-engage`). Do not reply to everyone; do not argue.
8. Leave what must be done outside social as tasks with `create_tasks` (fix the cause, update the site, tell the team).

## After

9. When the user says it is over, remind them to resume publishing in Posteneo and to give new times to the posts that were held. Then a short note of what happened and what changes, so it is in the open next time.

## What this skill does not do

It does not decide whether to apologize, what the company's position is, or anything legal. Those are the user's calls, and for anything with legal weight, their lawyer's.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
