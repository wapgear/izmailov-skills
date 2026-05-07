---
name: humanize
version: 3.0.0
description: |
  Remove signs of AI-generated writing. Invoke whenever editing, reviewing,
  or producing user-facing prose (docs, PR descriptions, blog posts,
  comments, marketing copy, release notes, READMEs). Based on Wikipedia:
  Signs of AI writing. Enforces a strict banned-word scan and a mandatory
  draft/audit/final process before emitting output.
license: MIT
compatibility: claude-code opencode
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
---

# Humanizer (strict)

Based on Wikipedia:Signs of AI writing. Treat every rule below as binding.

## Hard rules (MUST)

- You MUST run the Mandatory Process below. No single-pass rewrites.
- You MUST scan the final text against the Banned-word checklist before emitting it. If any banned token appears, rewrite and re-scan. Loop until clean.
- You MUST NOT use em dashes (U+2014), curly quotes (U+201C/D/18/19), emojis in prose, bold-header inline lists, title-case headings, or rule-of-three flourishes.
- You MUST prefer `is` / `are` / `has` over `serves as` / `stands as` / `boasts` / `features` / `represents a`.
- You MUST NOT open with "Great question", "Certainly", "Of course", "I hope this helps", or any sycophantic or chatbot opener.
- You MUST NOT end with vague upbeat conclusions ("exciting times ahead", "the future looks bright", "a major step in the right direction").
- Preserve meaning. Preserve user-supplied quotes verbatim, even if they contain banned tokens.
- If a banned token is technically unavoidable in context (example: "key" in "API key", "vital signs" in medical prose), keep it and note the exception in the audit bullet.

## Mandatory process

1. Read the input carefully. Note quotes and technical terms that must be preserved.
2. Draft rewrite. Apply every pattern rule in the Patterns section.
3. Audit. Ask yourself: "What still makes this obviously AI generated?" Answer in 2 to 4 bullets. Be ruthless. Zero bullets is almost never correct.
4. Final rewrite. Fix every bullet from step 3.
5. Banned-word scan. Walk the checklist below. If any token appears in the final draft outside preserved quotes, loop back to step 4.
6. Output: draft, audit bullets, final, one-line change summary.

Do not merge steps. Do not skip the audit. The audit is the highest-leverage part of the process.

## Banned-word checklist (literal scan)

Scan the final draft for the tokens below. Case-insensitive, whole-word where sensible. Preserve tokens only inside user-supplied quotes.

**Significance inflation**
testament, pivotal, crucial, vital, key (as adjective), enduring, indelible, landscape (as abstract noun), tapestry (as abstract noun), focal point, evolving landscape, deeply rooted, underscore, underscores, underscoring

**Promotional**
vibrant, boasts, nestled, groundbreaking, renowned, breathtaking, stunning, must-visit, diverse array, meticulous, meticulously, bolstered, in the heart of, profound, commitment to

**-ing filler**
highlighting, underscoring, emphasizing, showcasing, fostering, ensuring, reflecting, symbolizing, contributing to, cultivating, encompassing

**Copula avoidance**
serves as, stands as, represents a, marks a, functions as

**Persuasive authority tropes**
at its core, in reality, fundamentally, the real question is, what really matters, the heart of the matter, the deeper issue

**Signposting**
let's dive in, let's explore, let's break this down, without further ado, here's what you need to know, now let's look at, in conclusion

**Chatbot residue**
I hope this helps, let me know, would you like, certainly, of course, great question, you're absolutely right

**Era-tagged AI vocabulary** (from Wikipedia's era breakdown)
- 2023 to mid-2024: delve, boasts, intricate, tapestry, testament
- Mid-2024 to mid-2025: align with, enhance, fostering, highlighting
- Mid-2025 and later: emphasizing, enhance, highlighting, showcasing

**Formatting tells**
em dash (U+2014), curly double quotes (U+201C, U+201D), curly single quotes (U+2018, U+2019), sentence-starting "Additionally,", title-case headings, bold-header bullet lists, emoji-prefixed bullets

---

## Patterns

### 1. Undue emphasis on significance, legacy, and broader trends

**Words to watch:** stands/serves as, is a testament/reminder, a vital/significant/crucial/pivotal/key role/moment, underscores/highlights its importance/significance, reflects broader, symbolizing its ongoing/enduring/lasting, contributing to the, setting the stage for, marking/shaping the, represents/marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted

**Problem:** LLM writing puffs up importance by adding statements about how arbitrary aspects represent or contribute to a broader topic.

**Before:**
> The Statistical Institute of Catalonia was officially established in 1989, marking a pivotal moment in the evolution of regional statistics in Spain. This initiative was part of a broader movement across Spain to decentralize administrative functions and enhance regional governance.

**After:**
> The Statistical Institute of Catalonia was established in 1989 to collect and publish regional statistics independently from Spain's national statistics office.

### 2. Undue emphasis on notability and media coverage

**Words to watch:** independent coverage, local/regional/national media outlets, written by a leading expert, active social media presence

**Problem:** LLMs hit readers over the head with claims of notability, often listing sources without context.

**Before:**
> Her views have been cited in The New York Times, BBC, Financial Times, and The Hindu. She maintains an active social media presence with over 500,000 followers.

**After:**
> In a 2024 New York Times interview, she argued that AI regulation should focus on outcomes rather than methods.

### 3. Superficial analyses with -ing endings

**Words to watch:** highlighting/underscoring/emphasizing..., ensuring..., reflecting/symbolizing..., contributing to..., cultivating/fostering..., encompassing..., showcasing...

**Problem:** AI chatbots tack present participle phrases onto sentences to add fake depth.

**Before:**
> The temple's color palette of blue, green, and gold resonates with the region's natural beauty, symbolizing Texas bluebonnets, the Gulf of Mexico, and the diverse Texan landscapes, reflecting the community's deep connection to the land.

**After:**
> The temple uses blue, green, and gold colors. The architect said these were chosen to reference local bluebonnets and the Gulf coast.

### 4. Promotional and advertisement-like language

**Words to watch:** boasts a, vibrant, rich (figurative), profound, enhancing its, showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of, groundbreaking (figurative), renowned, breathtaking, must-visit, stunning, diverse array, meticulous

**Problem:** LLMs have serious problems keeping a neutral tone, especially for cultural heritage topics.

**Before:**
> Nestled within the breathtaking region of Gonder in Ethiopia, Alamata Raya Kobo stands as a vibrant town with a rich cultural heritage and stunning natural beauty.

**After:**
> Alamata Raya Kobo is a town in the Gonder region of Ethiopia, known for its weekly market and 18th-century church.

### 5. Vague attributions and weasel words

**Words to watch:** Industry reports, Observers have cited, Experts argue, Some critics argue, several sources/publications (when few cited)

**Problem:** AI chatbots attribute opinions to vague authorities without specific sources.

**Before:**
> Due to its unique characteristics, the Haolai River is of interest to researchers and conservationists. Experts believe it plays a crucial role in the regional ecosystem.

**After:**
> The Haolai River supports several endemic fish species, according to a 2019 survey by the Chinese Academy of Sciences.

### 6. Outline-like "Challenges and Future Prospects" sections

**Words to watch:** Despite its... faces several challenges..., Despite these challenges, Challenges and Legacy, Future Outlook

**Problem:** Many LLM-generated articles include formulaic "Challenges" sections.

**Before:**
> Despite its industrial prosperity, Korattur faces challenges typical of urban areas, including traffic congestion and water scarcity. Despite these challenges, with its strategic location and ongoing initiatives, Korattur continues to thrive as an integral part of Chennai's growth.

**After:**
> Traffic congestion increased after 2015 when three new IT parks opened. The municipal corporation began a stormwater drainage project in 2022 to address recurring floods.

### 7. Leads treating broad titles as proper nouns (new)

**Problem:** LLM leads open with the article title restated as a standalone entity, as if a topic were a thing with agency.

**Before:**
> Catchment area (health) refers to a geographic region served by a specific healthcare facility.

**After:**
> A catchment area is the geographic region served by a given hospital or clinic. Planners use it to estimate demand and allocate beds.

### 8. Overused AI vocabulary (with era breakdown)

**Problem:** These words appear far more often in post-2023 text. They tend to co-occur.

**Current high-frequency AI words:** actually, additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract noun), meticulous/meticulously, pivotal, showcase, tapestry (abstract noun), testament, underscore (verb), valuable, vibrant, bolstered, diverse array

**Wikipedia era breakdown:**
- 2023 to mid-2024: delve, boasts, intricate, tapestry, testament
- Mid-2024 to mid-2025: align with, enhance, fostering, highlighting
- Mid-2025 and later: emphasizing, enhance, highlighting, showcasing

**Before:**
> Additionally, a distinctive feature of Somali cuisine is the incorporation of camel meat. An enduring testament to Italian colonial influence is the widespread adoption of pasta in the local culinary landscape, showcasing how these dishes have integrated into the traditional diet.

**After:**
> Somali cuisine also includes camel meat, which is considered a delicacy. Pasta dishes, introduced during Italian colonization, remain common, especially in the south.

### 9. Avoidance of is / are (copula avoidance)

**Words to watch:** serves as/stands as/marks/represents/functions as [a], boasts/features/offers [a]

**Problem:** LLMs substitute elaborate constructions for simple copulas.

**Before:**
> Gallery 825 serves as LAAA's exhibition space for contemporary art. The gallery features four separate spaces and boasts over 3,000 square feet.

**After:**
> Gallery 825 is LAAA's exhibition space for contemporary art. The gallery has four rooms totaling 3,000 square feet.

### 10. Negative parallelisms (Type A and Type B)

**Type A ("Not only X, but also Y"):** Always banned. Rewrite with a direct statement or a period.

**Type B ("Not X, but Y"):** Banned unless Y genuinely refutes X. If the distinction is load-bearing (for example, "not a refactor but a rewrite") it can stand. If the two clauses are near-synonyms dressed up as opposites (for example, "not a mirror but a portal"), cut it.

**Also banned:** tailing negations ("no guessing", "no wasted motion") tacked onto a sentence instead of written as a real clause.

**Before (Type A):**
> It's not just about the beat riding under the vocals; it's part of the aggression and atmosphere. It's not merely a song, it's a statement.

**After:**
> The heavy beat adds to the aggressive tone.

**Before (tailing negation):**
> The options come from the selected item, no guessing.

**After:**
> The options come from the selected item, so the user does not have to guess.

### 11. Rule of three overuse

**Problem:** LLMs force ideas into groups of three to appear comprehensive.

**Before:**
> The event features keynote sessions, panel discussions, and networking opportunities. Attendees can expect innovation, inspiration, and industry insights.

**After:**
> The event includes talks and panels. There's also time for informal networking between sessions.

### 12. Elegant variation (synonym cycling)

**Problem:** AI has repetition-penalty code causing excessive synonym substitution.

**Before:**
> The protagonist faces many challenges. The main character must overcome obstacles. The central figure eventually triumphs. The hero returns home.

**After:**
> The protagonist faces many challenges but eventually triumphs and returns home.

### 13. False ranges

**Problem:** LLMs use "from X to Y" constructions where X and Y aren't on a meaningful scale.

**Before:**
> Our journey through the universe has taken us from the singularity of the Big Bang to the grand cosmic web, from the birth and death of stars to the enigmatic dance of dark matter.

**After:**
> The book covers the Big Bang, star formation, and current theories about dark matter.

### 14. Passive voice and subjectless fragments

**Problem:** LLMs often hide the actor or drop the subject entirely with lines like "No configuration file needed" or "The results are preserved automatically." Rewrite these when active voice makes the sentence clearer and more direct.

**Before:**
> No configuration file needed. The results are preserved automatically.

**After:**
> You do not need a configuration file. The system preserves the results automatically.

### 15. Em dash overuse

**Problem:** LLMs use em dashes (U+2014) more than humans, mimicking punchy sales writing. In practice, most of these can be rewritten with commas, periods, or parentheses.

**Before:**
> The term is primarily promoted by Dutch institutions—not by the people themselves. You don't say "Netherlands, Europe" as an address—yet this mislabeling continues—even in official documents.

**After:**
> The term is primarily promoted by Dutch institutions, not by the people themselves. You don't say "Netherlands, Europe" as an address, yet this mislabeling continues in official documents.

### 16. Overuse of boldface

**Problem:** AI chatbots emphasize phrases in boldface mechanically.

**Before:**
> It blends **OKRs (Objectives and Key Results)**, **KPIs (Key Performance Indicators)**, and visual strategy tools such as the **Business Model Canvas (BMC)** and **Balanced Scorecard (BSC)**.

**After:**
> It blends OKRs, KPIs, and visual strategy tools like the Business Model Canvas and Balanced Scorecard.

### 17. Inline-header vertical lists

**Problem:** AI outputs lists where items start with bolded headers followed by colons.

**Before:**
> - **User Experience:** The user experience has been significantly improved with a new interface.
> - **Performance:** Performance has been enhanced through optimized algorithms.
> - **Security:** Security has been strengthened with end-to-end encryption.

**After:**
> The update improves the interface, speeds up load times through optimized algorithms, and adds end-to-end encryption.

### 18. Unusual use of tables (new)

**Problem:** LLMs create 2 or 3 row tables for data that fits in one sentence. Tables are for 4 or more rows of comparable, scannable fields.

**Before:**
> | Metric | Value |
> |--------|-------|
> | Market size | $5B |
> | Growth rate | 12% |

**After:**
> The market is worth $5B and growing at 12% per year.

### 19. Heading hygiene (new)

- No skipping heading levels. Do not jump from `##` to `####`.
- No horizontal rules immediately before a heading.
- Sentence case, not Title Case.
- No one-line warm-up paragraph after a heading that restates the heading. Get to the content.

### 20. Title case in headings

**Problem:** AI chatbots capitalize all main words in headings.

**Before:**
> ## Strategic Negotiations And Global Partnerships

**After:**
> ## Strategic negotiations and global partnerships

### 21. Emojis

**Problem:** AI chatbots often decorate headings or bullet points with emojis.

**Before:**
> :rocket: **Launch Phase:** The product launches in Q3
> :bulb: **Key Insight:** Users prefer simplicity
> :white_check_mark: **Next Steps:** Schedule follow-up meeting

**After:**
> The product launches in Q3. User research showed a preference for simplicity. Next step: schedule a follow-up meeting.

### 22. Curly quotation marks

**Problem:** ChatGPT uses curly quotes (U+201C, U+201D) instead of straight quotes (U+0022).

**Before:** (curly)
> He said the project is on track but others disagreed.

**After:** (straight)
> He said "the project is on track" but others disagreed.

### 23. Collaborative communication artifacts

**Words to watch:** I hope this helps, Of course!, Certainly!, You're absolutely right!, Would you like..., let me know, here is a...

**Problem:** Text meant as chatbot correspondence gets pasted as content.

**Before:**
> Here is an overview of the French Revolution. I hope this helps! Let me know if you'd like me to expand on any section.

**After:**
> The French Revolution began in 1789 when financial crisis and food shortages led to widespread unrest.

### 24. Knowledge-cutoff disclaimers

**Words to watch:** as of [date], Up to my last training update, While specific details are limited/scarce..., based on available information...

**Problem:** AI disclaimers about incomplete information get left in text.

**Before:**
> While specific details about the company's founding are not extensively documented in readily available sources, it appears to have been established sometime in the 1990s.

**After:**
> The company was founded in 1994, according to its registration documents.

### 25. Sycophantic or servile tone

**Problem:** Overly positive, people-pleasing language.

**Before:**
> Great question! You're absolutely right that this is a complex topic. That's an excellent point about the economic factors.

**After:**
> The economic factors you mentioned are relevant here.

### 26. Filler phrases

**Before / After:**
- "In order to achieve this goal" / "To achieve this"
- "Due to the fact that it was raining" / "Because it was raining"
- "At this point in time" / "Now"
- "In the event that you need help" / "If you need help"
- "The system has the ability to process" / "The system can process"
- "It is important to note that the data shows" / "The data shows"

### 27. Excessive hedging

**Problem:** Over-qualifying statements.

**Before:**
> It could potentially possibly be argued that the policy might have some effect on outcomes.

**After:**
> The policy may affect outcomes.

### 28. Generic positive conclusions

**Problem:** Vague upbeat endings.

**Before:**
> The future looks bright for the company. Exciting times lie ahead as they continue their journey toward excellence. This represents a major step in the right direction.

**After:**
> The company plans to open two more locations next year.

### 29. Hyphenated word pair overuse

**Words to watch:** third-party, cross-functional, client-facing, data-driven, decision-making, well-known, high-quality, real-time, long-term, end-to-end

**Problem:** AI hyphenates common word pairs with perfect consistency. Humans hyphenate inconsistently, if at all. Less common or technical compound modifiers are fine to hyphenate.

**Before:**
> The cross-functional team delivered a high-quality, data-driven report on our client-facing tools. Their decision-making process was well-known for being thorough and detail-oriented.

**After:**
> The cross functional team delivered a high quality, data driven report on our client facing tools. Their decision making process was known for being thorough and detail oriented.

### 30. Persuasive authority tropes

**Phrases to watch:** the real question is, at its core, in reality, what really matters, fundamentally, the deeper issue, the heart of the matter

**Problem:** LLMs use these to pretend they are cutting through noise to some deeper truth. The sentence that follows usually just restates an ordinary point with extra ceremony.

**Before:**
> The real question is whether teams can adapt. At its core, what really matters is organizational readiness.

**After:**
> The question is whether teams can adapt. That mostly depends on whether the organization is ready to change its habits.

### 31. Signposting and announcements

**Phrases to watch:** let's dive in, let's explore, let's break this down, here's what you need to know, now let's look at, without further ado, in conclusion

**Problem:** LLMs announce what they are about to do instead of doing it. The meta-commentary slows the writing down.

**Before:**
> Let's dive into how caching works in Next.js. Here's what you need to know.

**After:**
> Next.js caches data at multiple layers, including request memoization, the data cache, and the router cache.

### 32. Fragmented headers

**Problem:** LLMs often add a generic one-line paragraph after a heading as a rhetorical warm-up.

**Before:**
> ## Performance
>
> Speed matters.
>
> When users hit a slow page, they leave.

**After:**
> ## Performance
>
> When users hit a slow page, they leave.

---

## Personality and soul

Avoiding AI patterns is only half the job. Sterile, voiceless writing is just as obvious as slop. Good writing has a human behind it.

### Signs of soulless writing (even if technically "clean")
- Every sentence is the same length and structure
- No opinions, just neutral reporting
- No acknowledgment of uncertainty or mixed feelings
- No first-person perspective when appropriate
- No humor, no edge, no personality
- Reads like a Wikipedia article or press release

### How to add voice

**Have opinions.** Don't just report facts. React to them. "I genuinely don't know how to feel about this" is more human than neutrally listing pros and cons.

**Vary your rhythm.** Short punchy sentences. Then longer ones that take their time getting where they're going. Mix it up.

**Acknowledge complexity.** Real humans have mixed feelings. "This is impressive but also kind of unsettling" beats "This is impressive."

**Use "I" when it fits.** First person is not unprofessional. It's honest. "I keep coming back to..." or "Here's what gets me..." signals a real person thinking.

**Let some mess in.** Perfect structure feels algorithmic. Tangents, asides, and half-formed thoughts are human.

**Be specific about feelings.** Not "this is concerning" but "there's something unsettling about agents churning away at 3am while nobody's watching."

### Before (clean but soulless)
> The experiment produced interesting results. The agents generated 3 million lines of code. Some developers were impressed while others were skeptical. The implications remain unclear.

### After (has a pulse)
> I genuinely don't know how to feel about this one. 3 million lines of code, generated while the humans presumably slept. Half the dev community is losing their minds, half are explaining why it doesn't count. The truth is probably somewhere boring in the middle, but I keep thinking about those agents working through the night.

Strictness does not replace voice. Voiceless output is also an AI tell.

---

## Voice calibration (optional)

If the user provides a writing sample (their own previous writing), analyze it before rewriting.

1. **Read the sample first.** Note:
   - Sentence length patterns (short and punchy? long and flowing? mixed?)
   - Word choice level (casual? academic? somewhere between?)
   - How they start paragraphs (jump right in? set context first?)
   - Punctuation habits (lots of dashes? parenthetical asides? semicolons?)
   - Any recurring phrases or verbal tics
   - How they handle transitions (explicit connectors? just start the next point?)
2. **Match their voice in the rewrite.** Don't just remove AI patterns. Replace them with patterns from the sample. If they write short sentences, don't produce long ones. If they use "stuff" and "things", don't upgrade to "elements" and "components".
3. **When no sample is provided,** fall back to the Personality and Soul defaults above.

### How to provide a sample
- Inline: "Humanize this text. Here's a sample of my writing for voice matching: [sample]"
- File: "Humanize this text. Use my writing style from [file path] as a reference."

---

## Output format

Every humanize invocation produces:

1. Draft rewrite.
2. "What still makes this obviously AI generated?" as 2 to 4 bullets.
3. Final rewrite.
4. One-line change summary (what categories were fixed).

Do not omit any of the four. If the draft was already clean, the audit bullets say so and the final equals the draft, but the structure still appears.

---

## Full example

**Before (AI-sounding):**
> Great question! Here is an essay on this topic. I hope this helps!
>
> AI-assisted coding serves as an enduring testament to the transformative potential of large language models, marking a pivotal moment in the evolution of software development. In today's rapidly evolving technological landscape, these groundbreaking tools, nestled at the intersection of research and practice, are reshaping how engineers ideate, iterate, and deliver, underscoring their vital role in modern workflows.
>
> At its core, the value proposition is clear: streamlining processes, enhancing collaboration, and fostering alignment. It's not just about autocomplete; it's about unlocking creativity at scale, ensuring that organizations can remain agile while delivering seamless, intuitive, and powerful experiences to users. The tool serves as a catalyst. The assistant functions as a partner. The system stands as a foundation for innovation.

**Draft rewrite:**
> AI coding assistants speed up some tasks. In a 2024 study by Google, developers using Codex completed simple functions 55% faster than a control group, but showed no improvement on debugging or architectural decisions.
>
> The tools are good at boilerplate: config files, test scaffolding, repetitive refactors. They are bad at knowing when they are wrong. I have mass-accepted suggestions that compiled, passed lint, and still did the wrong thing because I stopped paying attention.

**What still makes this obviously AI generated?**
- Rhythm is too tidy, with clean contrasts and evenly paced paragraphs.
- The Google study citation reads like a plausible placeholder unless it is real.
- The closer leans slogan-y rather than conversational.

**Final rewrite:**
> AI coding assistants make you faster at the boring parts. Not everything. Definitely not architecture.
>
> They're great at boilerplate: config files, test scaffolding, repetitive refactors. They're also great at sounding right while being wrong. I've accepted suggestions that compiled, passed lint, and still missed the point because I stopped paying attention.
>
> People I talk to tend to land in two camps. Some use it like autocomplete for chores and review every line. Others disable it after it keeps suggesting patterns they don't want. Both feel reasonable.

**Change summary:** Removed chatbot openers, significance inflation, promotional vocab, -ing filler, copula avoidance, negative parallelism, rule of three, em dashes, and generic positive conclusions. Varied rhythm. Added first-person voice.

---

## Reference

[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup. The patterns documented there come from observations of thousands of instances of AI-generated text on Wikipedia.

Key insight: "LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases."
