# Posteneo for Claude Code

Skills that let your own Claude run a brand's social media through [Posteneo](https://posteneo.com): set up the brand, choose what it talks about and what it is aiming for, plan and write posts, answer comments, read results and test ideas.

Posteneo is the part that keeps the state: the brand kit, the review inbox, the calendar, the publishing queue and the numbers. These skills are the know-how on top: what to do next and how to do it well, using Posteneo's tools instead of guessing.

## What you need

- [Claude Code](https://claude.com/claude-code).
- A Posteneo workspace. The plugin connects Posteneo's MCP server; the first time, run `/mcp`, pick `posteneo` and sign in.

## Install

```text
/plugin marketplace add wilochoa/postora-skills
/plugin install posteneo@posteneo
```

## The skills

They follow the route a brand walks: foundation, plan, create, publish, engage, measure. Each one triggers on its own when you ask for that job; you can also call it by name (`/posteneo:posteneo-plan`).

| Skill                 | What it does                                                                                                    |
| --------------------- | --------------------------------------------------------------------------------------------------------------- |
| `posteneo-brand-setup` | Creates the brand and fills its kit from your project: voice, audience, positioning, proof, colors, fonts, logo |
| `posteneo-pillars`     | Defines the 3 to 5 themes the brand keeps posting about and files every post under one                          |
| `posteneo-goals`       | Turns what the business needs into a few goals with a target, a measured baseline and a guardrail               |
| `posteneo-plan`        | Plans the calendar across the pillars and leaves the posts as drafts                                            |
| `posteneo-write`       | Writes a post: the hook, a version per network, a thread where the idea needs room, the image                   |
| `posteneo-launch`      | Prepares a launch in three stretches, with its campaign, tracked links, email and tasks                         |
| `posteneo-repurpose`   | Takes one idea across networks and brings back old posts that did well as new versions                          |
| `posteneo-engage`      | Reads the comments, sorts what needs an answer and drafts replies in the brand's voice                          |
| `posteneo-review`      | The weekly review against the goals, and honest A/B experiments                                                 |
| `posteneo-crisis`      | Pauses everything that is queued and helps prepare a careful response                                           |

Ask for the job in your own words:

```text
Set up this project as a brand in Posteneo.
What should this brand post about?
Plan the next two weeks.
How did last week go?
Stop everything for this brand.
```

## How they work

- They read the brand kit before writing a word, and write in the brand's language.
- Nothing invented: no made-up numbers, customers or testimonials. What is missing is asked for or left empty.
- Everything they create is a draft. A person approves and schedules in Posteneo, unless the workspace's admins turned on agent publishing.
- With little data they say so, instead of reading a trend into two posts.

Which networks Posteneo publishes to, what the agent can and cannot do, and every tool it has are described at [posteneo.com/docs](https://posteneo.com/docs).

## Updating

A new version of the plugin arrives when its version number changes. `/plugin marketplace update posteneo` fetches it.
