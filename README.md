# Postora for Claude Code

Skills that let your own Claude run a brand's social media through [Postora](https://postora.io): set up the brand, choose what it talks about and what it is aiming for, plan and write posts, answer comments, read results and test ideas.

Postora is the part that keeps the state: the brand kit, the review inbox, the calendar, the publishing queue and the numbers. These skills are the know-how on top: what to do next and how to do it well, using Postora's tools instead of guessing.

## What you need

- [Claude Code](https://claude.com/claude-code).
- A Postora workspace. The plugin connects Postora's MCP server; the first time, run `/mcp`, pick `postora` and sign in.

## Install

```text
/plugin marketplace add wilochoa/postora-skills
/plugin install postora@postora
```

## The skills

They follow the route a brand walks: foundation, plan, create, publish, engage, measure. Each one triggers on its own when you ask for that job; you can also call it by name (`/postora:postora-plan`).

| Skill                 | What it does                                                                                                    |
| --------------------- | --------------------------------------------------------------------------------------------------------------- |
| `postora-brand-setup` | Creates the brand and fills its kit from your project: voice, audience, positioning, proof, colors, fonts, logo |
| `postora-pillars`     | Defines the 3 to 5 themes the brand keeps posting about and files every post under one                          |
| `postora-goals`       | Turns what the business needs into a few goals with a target, a measured baseline and a guardrail               |
| `postora-plan`        | Plans the calendar across the pillars and leaves the posts as drafts                                            |
| `postora-write`       | Writes a post: the hook, a version per network, a thread where the idea needs room, the image                   |
| `postora-launch`      | Prepares a launch in three stretches, with its campaign, tracked links, email and tasks                         |
| `postora-repurpose`   | Takes one idea across networks and brings back old posts that did well as new versions                          |
| `postora-engage`      | Reads the comments, sorts what needs an answer and drafts replies in the brand's voice                          |
| `postora-review`      | The weekly review against the goals, and honest A/B experiments                                                 |
| `postora-crisis`      | Pauses everything that is queued and helps prepare a careful response                                           |

Ask for the job in your own words:

```text
Set up this project as a brand in Postora.
What should this brand post about?
Plan the next two weeks.
How did last week go?
Stop everything for this brand.
```

## How they work

- They read the brand kit before writing a word, and write in the brand's language.
- Nothing invented: no made-up numbers, customers or testimonials. What is missing is asked for or left empty.
- Everything they create is a draft. A person approves and schedules in Postora, unless the workspace's admins turned on agent publishing.
- With little data they say so, instead of reading a trend into two posts.

Which networks Postora publishes to, what the agent can and cannot do, and every tool it has are described at [postora.io/docs](https://postora.io/docs).

## Updating

A new version of the plugin arrives when its version number changes. `/plugin marketplace update postora` fetches it.
