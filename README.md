# Frontier AI HR heads and recruiters (private)

1536 people whose LinkedIn profile lists a current HR, people or recruiting role at a frontier foundation-model lab (1 row, id 268, moved to Google and kept as left_frontier). Built 2026-12-01, delta updates 2026-12-02, 12-03 and 12-04 (part10). Files: hr_recruiters_part01..10.csv (100 rows each, part09 60, part10 17). Three duplicate profiles of the same people were merged out on 2026-12-02 (ids 865, 867, 871 are unused).

## ai_adjacent tier (added 2026-12-04)
- 659 rows in parts 11-17 (100 each, part17 has 59). These are recruiters and HR people at AI companies outside the strict frontier-lab set, added on request. frontier_tier = ai_adjacent. Not frontier_core. Companies: NVIDIA 208, Databricks 116, Scale AI 61, Microsoft AI 58, ElevenLabs 43, Amazon AGI 36, Perplexity 28, Cursor (Anysphere) 18, Luma AI 18, Groq 12, Runway 12, Cerebras 10, Together AI 10, Inflection AI 7, Sakana AI 7, Black Forest Labs 6, Reka AI 4, Hugging Face 3, AI21 Labs 1, Stability AI 1. Bay Area: 212.
- Microsoft and Amazon rows are kept only where the title or headline names AI, AGI, Copilot, MAI, Nova or Alexa. Adept was dropped (the search hits were an unrelated staffing firm). Contractor profiles dropped.
- Same bar as the core list: LinkedIn profile read for name, title and current employer; no emails guessed; phones blank.

## Counts (core tier)
- frontier_core: 737 (Bay Area 249, elsewhere 488). Companies: OpenAI 282, Anthropic 168, Google DeepMind 60, Mistral AI 50, Cohere 42, xAI/SpaceX AI 43, Reflection AI 24, Thinking Machines Lab 7, plus 61 Meta rows whose title or headline names AI, research or FAIR.
- big_tech_adjacent: 139 (Meta company-wide recruiters, 48 Bay Area). Not frontier-lab-specific. Filter them out if you want the strict set.
- LinkedIn: 877 of 877 are profile pages found by search where name, title and current employer were read from the profile. No guessed URLs. 17 or so profiles show only a partial name (flagged in name_note).
- Email: none. 0 verified. Pattern-guess addresses (first@openai.com, first@anthropic.com) were removed 2026-12-02 because they could not be verified individually and collided across people. Recruiters do not print addresses; a verified one needs a reveal tool or a reply from the person.
- Phone: blank everywhere. Recruiters do not publish phones, and aggregator phone data was not scraped.

## Limits
- Recruiters rarely print an email. Verified addresses need a reveal tool or a reply from the person.
- Titles and employers are as shown on LinkedIn on 2026-12-01 and can be stale.
- Hiring-team size is the ceiling on distinct frontier people. Daily reruns will mostly return the same people. Dedupe by linkedin_url.
