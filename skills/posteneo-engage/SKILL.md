---
name: posteneo-engage
description: >-
  Handle the comments on a brand's published posts in Posteneo: read what people said, sort what needs an answer, draft replies in the brand's voice, and post them when the workspace allows it. Use when the user says "check the comments", "reply to comments", "responde los comentarios", "what are people saying", "help me keep up with replies", after a post goes out, or when get_brand_kit shows the journey at the engage stage. Not for a crisis (posteneo-crisis).
---

# Comments

Replying is the part of social that builds a relationship, and it is the part that gets skipped. Keep it small and regular: a short pass after each post goes out and one a day.

## Steps

1. **Read.** `get_brand_kit` for the voice, the guardrails and the banned words. Then `list_comments` for what is waiting.
2. **Sort** what you find, most urgent first:
   - a complaint or a problem with an order or the product;
   - a question (someone considering buying, or stuck);
   - a real remark worth a real answer;
   - thanks and emoji: a short answer or none;
   - spam and abuse: no answer; tell the user so they can hide or report it in the network.
3. **Draft a reply for each one that deserves it**, in the brand's voice and shorter than you think. Answer what was asked. Use the person's words, not a template. Never invent a policy, a price, a date or a promise: if the kit does not say it, ask the user.
4. **Show the user the replies** next to the comments. Sending a reply is public and cannot be taken back.
5. **Send** with `reply_to_comment` only where the workspace lets agents publish; if the tool says it is off, give the user the text to post themselves. Mark the ones that need no answer with `mark_comments_done`.
6. **Report what you learned:** questions that keep coming are post ideas (and belong in the brand kit); a complaint that repeats is a problem to fix, not to answer better.

## Take it out of the comments

A complaint with personal details, an angry thread, anything legal: one short public reply that says the brand is on it and where to continue (the brand's support address or direct messages), then stop replying in public. If it is spreading, that is `posteneo-crisis`.

## House rules

- Read `get_brand_kit` before writing a word for a brand, and write in the brand's language (`brand.language`), whatever language the user speaks to you in.
- Nothing invented: cite only the proof points the kit lists. No made-up numbers, customers, testimonials or results. If something is missing, ask or leave it empty and say so.
- Everything you create is a draft for a person to review. Share the review links you get back. Approving and scheduling only work where the workspace allows it, and never without showing the user what will go out, where and when.
- Tool warnings are for you: fix what you can before saying the work is ready.
- With little data, say so. Two posts are not a trend.
