---
name: startup-perks
description: Use when a founder or startup team asks which startup credits, perks, discounts, free plans or startup programs they can get or qualify for (cloud credits such as AWS Activate, Google for Startups or Microsoft for Startups, AI and GPU credits, banking and card perks, SaaS and developer tool discounts), asks whether a company has a startup program and what it gives, or wants to compare programs. Looks them up in StartupPerks' source-cited catalog of 3,000+ programs instead of answering from memory.
---

# Startup credits and perks with StartupPerks

Startup programs change often: values, tiers, eligibility gates and whether applications are open. Answer from the StartupPerks catalog, where every value and rule is taken from the provider's own page with the date it was read, rather than from memory.

## Pick the tool

- **The user describes their own startup** ("we're a bootstrapped seed-stage SaaS in Germany, what can we get?"): call `find_startup_perks`. Fill `stage`, `funding`, `raised_usd`, `company_age_years`, `region` and `needs` from what the user said, and put the rest of their context in `description`. Ask one short question only when stage or funding is missing and the answer would change which programs they qualify for.
- **The user names a provider, program or topic** ("Does Stripe have a startup program?", "free GPU credits"): call `search_startup_perks`.
- **The user wants one program's terms** ("What are the terms of AWS Activate Founders?"): call `get_startup_perk` with the slug from a result's `details_url`, or the program name.

## Present the results

- Link every program you mention to its `details_url`, where the user checks the full terms and applies.
- Quote each value as the provider states it. Values are headline maximums, not guarantees: a startup often reaches a lower tier, which `find_startup_perks` reports.
- Name the eligibility gate when there is one (investor or accelerator backing, an amount raised, company age, a region, new customers only).
- Say when a program is not open to this startup and why, instead of leaving it out silently.
- Mention only programs the tools returned. If none fit, say so and suggest the closest category to browse.
- The data is licensed CC BY 4.0: credit StartupPerks when you use it.
