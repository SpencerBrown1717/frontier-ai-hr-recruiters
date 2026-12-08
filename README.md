# Frontier AI HR heads and recruiters (private)

3126 people whose LinkedIn profile lists a current HR, people or recruiting role at a frontier foundation-model lab (1 row, id 268, moved to Google and kept as left_frontier). Built 2026-12-01, delta updates 2026-12-02, 12-03 and 12-04 (part10). Files: hr_recruiters_part01..10.csv (100 rows each, part09 60, part10 17). Three duplicate profiles of the same people were merged out on 2026-12-02 (ids 865, 867, 871 are unused).

2026-12-08: repo total 5,118 rows (parts 01-56). Tier counts: frontier_core 712, ai_ring2 677, ai_ring3 964, ai_ring4 819, ai_ring5 120, ai_adjacent 633, big_tech_adjacent 139, ai_bigtech_aiml 784, ai_staffing_rpo 269, left_frontier 1.

## ai_adjacent tier (added 2026-12-04)
- 633 rows in parts 11-17 (ids 881-1539, gaps where 26 rows were removed after a second headline check). Recruiters and HR people at AI companies outside the strict frontier-lab set. frontier_tier = ai_adjacent. Companies: NVIDIA 202, Databricks 113, Scale AI 61, Microsoft AI 57, ElevenLabs 43, Amazon AGI 35, Perplexity 26, Luma AI 17, Groq 12, Cerebras 10, Cursor (Anysphere) 10, Runway 10, Together AI 10, Sakana AI 7, Black Forest Labs 6, Inflection AI 6, Reka AI 4, Hugging Face 3, AI21 Labs 1. Bay Area: 203.
- Microsoft and Amazon rows are kept only where the title or headline names AI, AGI, Copilot, MAI, Nova or Alexa. Adept was dropped (the search hits were an unrelated staffing firm). Contractor profiles dropped.
- Same bar as the core list: LinkedIn profile read for name, title and current employer; no emails guessed; phones blank.

## ai_ring2 tier (added 2026-12-04)
- 677 rows in parts 18-24 (ids 1540+). Recruiters and HR people at the next ring of AI and AI-infrastructure companies: CoreWeave 97, Snowflake 97, Harvey 65, Sierra 54, Lambda 41, Figure AI 32, Decagon 31, Glean 28, Baseten 27, ByteDance (Seed/AI) 25, Fireworks AI 24, IBM (AI) 22, Salesforce AI 20, Apple (ML/AI) 19, Adobe (AI) 18, LangChain 18, Cognition AI 17, Replit 11, AMD (AI) 11, Modal 6, Anyscale 3, Skild AI 3, Poolside 3, Physical Intelligence 2, Weights & Biases 1, Pinecone 1, World Labs 1. frontier_tier = ai_ring2. Big companies (Apple, Salesforce, IBM, Adobe, AMD, ByteDance) are kept only where the title or headline names AI or ML. Rows were dropped when the profile headline names a different current employer. Bay Area: 241.

## ai_ring3 tier (added 2026-12-05)
- 964 rows in parts 25-34. Recruiters and HR people at AI-focused companies outside rings 1 and 2 (AI defense and autonomy, AI chips and cloud, AI data, AI apps; big companies kept only where title or headline names AI/ML): Anduril 187, Nebius 105, Waymo 73, Crusoe 66, Applied Intuition 53, Zoox 53, Mercor 39, Wayve 37, Abridge 30, Magic 22, Nuro 22, Tenstorrent 22, Synthesia 21, Samsung (AI) 20, Tesla (AI/Optimus) 20, Cisco (AI) 16, Tempus AI 16, Oracle (AI) 15, Etched 14, Hippocratic AI 14, Writer 12, Qualcomm (AI) 11, Surge AI 10, Vast Data 10, Aurora 9, Uber (AI) 9, Dell (AI) 8, SambaNova 8, Imbue 7, Roblox (AI) 7, Lightmatter 6, Snap (AI) 6, Pinterest (AI) 5, Intel (AI) 4, Jasper 3, Recursion 2, Insitro 1, Notion (AI) 1. frontier_tier = ai_ring3. Bay Area: 320. Every row passed the headline-employer check before push; ambiguous company names (Magic, Jasper, Aurora, Moonshot) were gated or dropped.

## Counts (core tier)
- frontier_core: 712 (Bay Area 244, elsewhere 468). Companies: OpenAI 268, Anthropic 164, Meta 61, Google DeepMind 60, Mistral AI 47, xAI 43, Cohere 39, Reflection AI 23, Thinking Machines Lab 7. Meta rows are those whose title or headline names AI, research or FAIR. 25 rows were removed on 2026-12-04 because the profile headline names a different current employer (ids are not reused).
- big_tech_adjacent: 139 (Meta company-wide recruiters, 48 Bay Area). Not frontier-lab-specific. Filter them out if you want the strict set.
- LinkedIn: 877 of 877 are profile pages found by search where name, title and current employer were read from the profile. No guessed URLs. 17 or so profiles show only a partial name (flagged in name_note).
- Email: none. 0 verified. Pattern-guess addresses (first@openai.com, first@anthropic.com) were removed 2026-12-02 because they could not be verified individually and collided across people. Recruiters do not print addresses; a verified one needs a reveal tool or a reply from the person.
- Phone: blank everywhere. Recruiters do not publish phones, and aggregator phone data was not scraped.

## Limits
- Recruiters rarely print an email. Verified addresses need a reveal tool or a reply from the person.
- Titles and employers are as shown on LinkedIn on 2026-12-01 and can be stale.
- Hiring-team size is the ceiling on distinct frontier people. Daily reruns will mostly return the same people. Dedupe by linkedin_url.

## Emails and ranking (added 2026-12-05)
- 87 rows now carry an email; every other row stays blank with email_tier none. Nothing is pattern-guessed. An address is kept only if its local part matches the person's name AND (own profile / own site: any address; third-party page: the domain must match the current employer).
- 00_ranked_emails_top.csv lists those 87 rows first, ranked: verified_own_page (29), then self_published (1), then third_party (57); inside a tier frontier_core first, then ai_ring2, ai_ring3, ai_adjacent, big_tech_adjacent, Bay Area first.
- verified_own_page: printed on the person's own LinkedIn profile text. self_published: on the person's own site. third_party: seen on another page naming them (not confirmed by them, may be stale). Aggregator masked addresses and people-search pages are not used.
- Recruiters rarely publish emails, so most rows have none.

## Pattern-inferred emails (added 2026-12-05, second pass)
- 952 more rows carry an email with email_tier = pattern_inferred_confirmed_format. These were NOT seen for the person. The company's email format (for example first.last@company) was observed for other named employees of the same firm, and the address was built from it. They may bounce and are the lowest confidence. Never treat them as verified.
- Ranked list, in order: 00_ranked_emails_top.csv (verified_own_page 35, self_published 10, third_party 190 = 235 rows), then 00b..00e_ranked_pattern_inferred_1..4.csv (982 pattern rows, strongest-evidence companies first; split only because of file size limits). 1,217 emailed rows in total, out of 5,118. 2026-12-08 email pass on the 782 new rows: 102 carry an address (94 third_party, 8 self_published); the rest stay blank.
- Raw slice files: emails_sliceA/B/C_2026-12-05.csv.

## ai_ring4 tier (added 2026-12-06)
- 488 rows in parts 35-39 (ids 3181-3668). Recruiters and HR people at robotics, AI infrastructure and chips, AI-native app, defense AI and bio AI companies: Helsing 37, Lovable 26, Graphcore 25, ServiceNow 25, Saronic 25, Suno 22, Motional 19, Skydio 18, Apptronik 18, Isomorphic Labs 18, Agility Robotics 16, 1X Technologies 15 and others. 65 are in the Bay Area.
- Same bar as the other rings: LinkedIn profile read for name, title, current employer and headline employer. Large general employers (AMD, Arm, Micron, Adobe, ServiceNow, Workday, Rivian, Canva and similar) are kept only where the title or headline names AI or ML. Emails and phones blank (none guessed); the email passes above have not been run on these rows yet.
- Second batch of ai_ring4 (2026-12-06): 238 rows in parts 40-42 (ids 3669-3906): Cresta 33, Snorkel AI 33, Abnormal Security 23, Uniphore 20, Ambience Healthcare 12, Moveworks 12, Turing 12, Handshake AI 11 and others. Ring 4 total 726 rows (parts 35-42).
- Third batch of ai_ring4 (2026-12-06): 93 rows in part 43 (ids 3907-3999), mostly Nscale, Bright Machines, Anybotics, Lepton AI, Mytra. Ring 4 total 819 rows (parts 35-43).

## Ring 4 email pass (2026-12-06)
- Ring 4 (parts 35-43, 819 rows) got the same name-matched web search. 20 rows got a third_party address (seen on another page naming them, employer domain, may be stale); no verified_own_page. 30 Cresta rows got pattern_inferred_confirmed_format (first.last@cresta.ai, format seen for 3 named employees); other companies had too little evidence for any pattern, so those rows stay blank.
- Whole repo now: 1,095 rows with an email of 3,945: verified_own_page 35, self_published 1, third_party 77, pattern_inferred 982 (NOT seen for the person, may bounce). Ranked list: 00_ranked_emails_top.csv (113 real-seen rows), then 00b..00e_ranked_pattern_inferred_1..4.csv.

## ai_ring5 tier (added 2026-12-07)
- 120 rows in part 44 (ids 4000-4157... see file). AI-native and AI-infra companies not covered before (Deepgram 12, Cartesia 9, Aleph Alpha 8, Qdrant 5, Photoroom 5, Liquid AI 4, Pika 4, Resemble AI 4 and others; plus a few security, payments and data-platform firms kept only where the title or headline names AI/ML). Same checks as the other rings. Candidates for Chroma, Krea, Rime, Sesame, Abacus.AI and Vultr were dropped: the matches were unrelated companies with the same name or non-AI.
- The AI-native universe is close to exhausted: these searches yield far fewer recruiters per company than earlier rings.
- Emails: 2 third_party addresses on these rows (LinkedIn posts naming the person); the rest blank.

## ai_bigtech_aiml and ai_staffing_rpo tiers (added 2026-12-07)
- 271 rows in parts 45-47 (ids 4215-4485) plus 782 rows in parts 48-56 (ids 4486-5267, added 2026-12-08): totals {ai_bigtech_aiml: 784, ai_staffing_rpo: 269}. These are recruiters at large employers (tech: Google, Amazon, Microsoft, Meta, Nvidia, Tesla and others; finance: Capital One, JPMorgan, RBC and others; tech-services and consulting: Accenture, Deloitte, EPAM and others; retail, healthcare, industrial and telecom: Walmart, Target, CVS Health, Boeing, Comcast and others) and at AI-focused staffing or search firms (Harnham, Korn Ferry, Heidrick, Randstad, TEKsystems, Robert Half, Tenth Revolution, Russell Reynolds and others) whose profile title or headline names AI, ML, GenAI, LLM or research. They are NOT frontier-lab recruiters: each recruits across many roles, and the AI/ML mention can come from the headline rather than the job title. Rows for staffing firms are third-party recruiters, not in-house.
- Emails: 17 third_party and 1 self_published address on these rows; the rest blank. No patterns inferred.
