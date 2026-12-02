# Frontier AI HR heads and recruiters (private)

860 people whose LinkedIn profile lists a current HR, people or recruiting role at a frontier foundation-model lab. Built 2026-12-01. Files: hr_recruiters_part01..09.csv (100 rows each, last 60). Sorted: frontier_core Bay Area first, then frontier_core elsewhere, then big_tech_adjacent.

## Counts
- frontier_core: 721 (Bay Area 240, elsewhere 481). Companies: OpenAI 275, Anthropic 165, Google DeepMind 60, Mistral AI 48, Cohere 41, xAI/SpaceX AI 40, Reflection AI 24, Thinking Machines Lab 7, plus 61 Meta rows whose title or headline names AI, research or FAIR.
- big_tech_adjacent: 139 (Meta company-wide recruiters, 48 Bay Area). Not frontier-lab-specific. Filter them out if you want the strict set.
- LinkedIn: 860 of 860 are profile pages found by search where name, title and current employer were read from the profile. No guessed URLs. 17 or so profiles show only a partial name (flagged in name_note).
- Email: 0 printed-and-verified. 275 inferred_low (OpenAI first@openai.com, matches about 23% of sampled contacts), 164 inferred_medium (Anthropic first@anthropic.com, about 60%), 421 blank (no reliable public pattern, not guessed). Treat inferred as a guess to test, not a confirmed address.
- Phone: blank everywhere. Recruiters do not publish phones, and aggregator phone data was not scraped.

## Limits
- Recruiters rarely print an email. Verified addresses need a reveal tool or a reply from the person.
- Titles and employers are as shown on LinkedIn on 2026-12-01 and can be stale.
- Hiring-team size is the ceiling on distinct frontier people. Daily reruns will mostly return the same people. Dedupe by linkedin_url.
