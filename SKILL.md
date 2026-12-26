---
name: muse-skill-ai-news-radar-briefing
description: An AI news radar daily briefing skill for Muse AI that turns followed sources into a short, sourced morning brief.
---

# AI News Radar Daily Briefing Skill for Muse AI

## Purpose

An AI news radar daily briefing skill for Muse AI that turns followed sources into a short, sourced morning brief.

Use it when: You follow AI news across many sites and miss what actually matters for your work.

It produces: A daily brief: top 5 developments with sources, why each matters to you, and one action or ignore call per item.

## Inputs to gather

- Topics and sources you follow
- Your work or projects affected
- Brief length and language

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Collect from named sources

Use only sources the user named or provided; note date and link for every item.

### 2. Deduplicate the story

Merge reposts of the same announcement into one item with the primary source first.

### 3. Rank by impact on the user

Score relevance to their projects, not general hype or star counts.

### 4. Separate fact from claim

Mark confirmed releases vs rumors, benchmarks vs marketing claims.

### 5. End with decisions

One action, watch, or ignore call per item, with a review date.

## Output format

A daily brief: top 5 developments with sources, why each matters to you, and one action or ignore call per item.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A daily brief: top 5 developments with sources, why each matters to you, and one action or ignore call per item.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never invent news, dates, or quotes; link every claim to its source.
- No investment advice from news briefs.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Basic (Biasa) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
