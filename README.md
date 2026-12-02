# Frontier AI HR heads and recruiters (private)

871 people whose LinkedIn profile lists a current HR, people or recruiting role at a frontier foundation-model lab (1 row, id 268, moved to Google and kept as left_frontier). Built 2026-12-01, delta update 2026-12-02 (part10). Files: hr_recruiters_part01..10.csv (100 rows each, part09 60, part10 11).

## Counts
- frontier_core: 731 (Bay Area 246, elsewhere 485). Companies: OpenAI 279, Anthropic 165, Google DeepMind 61, Mistral AI 50, Cohere 42, xAI/SpaceX AI 42, Reflection AI 24, Thinking Machines Lab 7, plus 61 Meta rows whose title or headline names AI, research or FAIR.
- big_tech_adjacent: 139 (Meta company-wide recruiters, 48 Bay Area). Not frontier-lab-specific. Filter them out if you want the strict set.
- LinkedIn: 871 of 871 are profile pages found by search where name, title and current employer were read from the profile. No guessed URLs. 17 or so profiles show only a partial name (flagged in name_note).
- Email: 0 printed-and-verified. 279 inferred_low (OpenAI first@openai.com, matches about 23% of sampled contacts), 164 inferred_medium (Anthropic first@anthropic.com, about 60%), 428 blank (no reliable public pattern, not guessed). Treat inferred as a guess to test, not a confirmed address.
- Phone: blank everywhere. Recruiters do not publish phones, and aggregator phone data was not scraped.

## Limits
- Recruiters rarely print an email. Verified addresses need a reveal tool or a reply from the person.
- Titles and employers are as shown on LinkedIn on 2026-12-01 and can be stale.
- Hiring-team size is the ceiling on distinct frontier people. Daily reruns will mostly return the same people. Dedupe by linkedin_url.
