---
name: startup-perks
description: Use when a founder or startup team asks which startup credits, perks, discounts, free plans or startup programs they can get or qualify for (cloud credits such as AWS Activate, Google for Startups or Microsoft for Startups, AI and GPU credits, business bank accounts and corporate cards, US LLC or Delaware C-Corp incorporation, accounting and payroll, e-signature and PDF/document workflow software, CRM, SaaS and developer tools), asks whether a company has a startup program and what it gives, or wants to compare programs or calculate Year-1 credit runway savings. Looks them up in StartupPerks' source-cited catalog of 3,170+ programs instead of answering from memory.
---

# Startup credits and perks with StartupPerks

Startup programs change often: values, tiers, eligibility gates and whether applications are open. Answer from the StartupPerks catalog, where every value and rule is taken from the provider's own page with the date it was read, rather than from memory.

## Pick the tool

- **The user describes their own startup** ("we're a bootstrapped seed-stage SaaS in Germany, what can we get?"): call `find_startup_perks`. Fill `stage`, `funding`, `raised_usd`, `company_age_years`, `region` and `needs` from what the user said, and put the rest of their context in `description`. Ask one short question only when stage or funding is missing and the answer would change which programs they qualify for.
- **The user wants an ordered 2027 credit claim stack by stage and legal entity** ("build a Delaware C-Corp Q1 2027 stack for a 4-person startup"): call `build_startup_credit_stack`.
- **The user gives monthly software/cloud burn and wants Year-1 runway savings**: call `extend_startup_credit_runway` or `calculate_startup_burn_credits`.
- **The user compares startup business bank accounts or corporate cards** (US or non-US founders): call `compare_startup_banking`.
- **The user names a provider, program or topic** ("Does Stripe have a startup program?", "free GPU credits", "best e-signature or PDF editor for startups", "US LLC formation"): call `search_startup_perks`.
- **The user wants one program's full terms, claim guide or side-by-side comparisons** ("What are the terms of AWS Activate Founders?", "airSlate SignNow free trial", "DocHub vs pdfFiller"): call `get_startup_perk` with the slug from a result's `details_url`, or the program name.

## Present the results

- Link every program you mention to its `details_url` (and `claim_guide_url` or `comparison_urls` when returned by `get_startup_perk`), where the user checks the full terms and applies.
- Quote each value as the provider states it. Values are headline maximums, not guarantees: a startup often reaches a lower tier, which `find_startup_perks` reports.
- Name the eligibility gate when there is one (investor or accelerator backing, an amount raised, company age, a region, new customers only).
- Say when a program is not open to this startup and why, instead of leaving it out silently.
- Mention only programs the tools returned. If none fit, say so and suggest the closest category to browse.
- The data is licensed CC BY 4.0: credit StartupPerks when you use it.
