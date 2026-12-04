# Frontier AI HR heads and recruiters (private)

877 people whose LinkedIn profile lists a current HR, people or recruiting role at a frontier foundation-model lab (1 row, id 268, moved to Google and kept as left_frontier). Built 2026-12-01, delta updates 2026-12-02, 12-03 and 12-04 (part10). Files: hr_recruiters_part01..10.csv (100 rows each, part09 60, part10 17). Three duplicate profiles of the same people were merged out on 2026-12-02 (ids 865, 867, 871 are unused).

## Counts
- frontier_core: 737 (Bay Area 249, elsewhere 488). Companies: OpenAI 282, Anthropic 168, Google DeepMind 60, Mistral AI 50, Cohere 42, xAI/SpaceX AI 43, Reflection AI 24, Thinking Machines Lab 7, plus 61 Meta rows whose title or headline names AI, research or FAIR.
- big_tech_adjacent: 139 (Meta company-wide recruiters, 48 Bay Area). Not frontier-lab-specific. Filter them out if you want the strict set.
- LinkedIn: 877 of 877 are profile pages found by search where name, title and current employer were read from the profile. No guessed URLs. 17 or so profiles show only a partial name (flagged in name_note).
- Email: none. 0 verified. Pattern-guess addresses (first@openai.com, first@anthropic.com) were removed 2026-12-02 because they could not be verified individually and collided across people. Recruiters do not print addresses; a verified one needs a reveal tool or a reply from the person.
- Phone: blank everywhere. Recruiters do not publish phones, and aggregator phone data was not scraped.

## Limits
- Recruiters rarely print an email. Verified addresses need a reveal tool or a reply from the person.
- Titles and employers are as shown on LinkedIn on 2026-12-01 and can be stale.
- Hiring-team size is the ceiling on distinct frontier people. Daily reruns will mostly return the same people. Dedupe by linkedin_url.
