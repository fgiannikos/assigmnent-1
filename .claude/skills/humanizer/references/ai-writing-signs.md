# Signs of AI writing — checklist and fixes

Based on Wikipedia's "Wikipedia:Signs of AI writing" essay and well-documented patterns in
LLM-generated prose. Use this as a scanning checklist, not a mechanical find-and-replace —
the goal is natural human phrasing, and fixing a word while keeping an awkward sentence
around it doesn't count.

Note on `en.wikipedia.org`: this session's network policy blocks direct access to that host,
so this reference was compiled from general knowledge of the essay's well-established
content rather than a live fetch. The categories and tells below are the ones consistently
cited as "AI writing tells" across that essay and similar guidance — treat this as a solid
working list, and feel free to fold in anything else you notice that matches the same
pattern (stock phrasing, empty emphasis, unearned structure).

## 1. Overused vocabulary

Replace with plainer, more specific wording — or just cut the word if it's adding nothing.

| AI-flavored | More natural |
|---|---|
| boasts / boasts a population of | has |
| delve into / delves into | look into, examine, cover |
| underscore(s) | show(s), highlight(s) only if actually emphatic, or just state the fact |
| showcase / showcasing | show, display, present |
| (rich/vibrant) tapestry | drop the metaphor; say what it actually is |
| stands as a testament to / a testament to | shows, reflects, demonstrates |
| in the realm of / in the world of | in, among |
| (digital/ever-evolving) landscape | drop the metaphor; name the actual field/industry |
| navigate the complexities of | deal with, work through, handle |
| plays a significant/crucial/vital/pivotal role in | matters to, is central to, or just state what it does |
| moreover / furthermore / additionally | and, also, or cut and start a new sentence |
| in conclusion / in summary / overall | cut it — end on the actual last point |
| it is important to note that / it's worth noting that | cut the throat-clearing; just state the fact |
| notably / arguably (when not actually contestable) | cut, or state the claim plainly |
| myriad / a plethora of | many, lots of, a range of (or just a number if known) |
| cutting-edge / groundbreaking | describe what's actually new about it |
| revolutionize / revolutionary | changes, transforms — reserve "revolutionary" for cases the source actually supports |
| game-changer / game-changing | cut, or describe the actual change |
| seamless / seamlessly | smooth(ly), or cut |
| robust | strong, reliable, thorough — pick the one that's actually true |
| leverage / leveraging | use, apply |
| unleash / unlock the potential of / harness the power of | use, enable, apply |
| empower | let, allow, give (someone) the ability to |
| elevate | improve, raise |
| foster / fostering | encourage, build, support |
| bolster | strengthen, support |
| streamline | simplify, speed up |
| align with | match, fit, agree with |
| resonate / resonates with | appeals to, matters to, connects with |
| in today's fast-paced world / in an increasingly digital world | cut — it's rarely load-bearing |
| captivate / captivating | interest, hold attention — only if the source backs it up |
| enduring legacy / leaves a lasting legacy/impact | describe the actual, specific effect |
| solidify / solidifying | confirm, establish |
| sparked a debate/controversy / garnered attention | describe who reacted and how, if known; otherwise cut |
| serves as a reminder/testament | shows |
| at the forefront of / a trailblazer / pioneering / paving the way | describe the specific first/achievement |
| renowned / esteemed / prestigious | only keep if the source actually establishes this; otherwise cut the adjective |
| rich history / steeped in / nestled | describe the specific historical fact instead of the mood-word |
| picturesque / must-visit / hidden gem / breathtaking / stunning / awe-inspiring | travel-brochure filler — cut unless directly quoting a source |
| journey (as a metaphor for any process) | describe the actual process/timeline |
| let's dive into / let's explore / it's important to remember | cut — get straight to the content |
| certainly! / I hope this helps | leftover chat artifacts — always cut |

## 2. Structural and rhetorical patterns

These are sentence- and paragraph-level habits, not single words — fixing them means
restructuring, not swapping synonyms.

- **"Not only X, but also Y"** — flatten to a plain compound or two sentences: "It does X
  and Y" or "It does X. It also does Y."
- **"Whether X or Y"** false-choice framing — state the actual point directly instead of
  the rhetorical pair.
- **"From X to Y"** listy summaries used as a substitute for specifics — either give the
  real list or make one concrete point.
- **Mechanical rule-of-three** ("fast, reliable, and affordable") — fine occasionally, but
  if every paragraph has one, break the pattern; use two, or one with detail, instead.
- **"This isn't just X, it's Y"** antithesis — just state Y, or state the actual relationship
  between X and Y if both matter.
- **"While X, Y" contrast openers** used in every other sentence — vary with plain statements
  and only use "while/though" where there's a real contrast being drawn.
- **Participial sentence openers** ("Serving as...", "Standing as...", "Reflecting...") —
  rewrite as a normal subject-verb sentence.
- **Formulaic paragraphs** (topic sentence, three supporting clauses, summary sentence,
  repeated every paragraph) — vary paragraph shape; let some be two sentences, some longer.
- **Restated "In conclusion" / "In summary" closer** that just repeats the opening — cut it
  unless the source material genuinely needs a synthesis the reader hasn't seen yet.

## 3. Formatting tics

Only keep structure the source material or the request actually earns.

- Bullet points or numbered lists standing in for prose that would read better as sentences
  — convert to prose unless the content is genuinely a list (steps, discrete items).
- Bold text sprinkled on phrases for emphasis with no real hierarchy — remove the bolding;
  let word choice and sentence structure carry the emphasis.
- Heavy reliance on em dashes as a substitute for commas, periods, or parentheses — vary
  punctuation; use a period or comma where an em dash was doing that job out of habit.
- Title-Case or overly formal section headers on short pieces that don't need sections.
- A "Conclusion" section tacked onto something too short to need one.

## 4. Puffery, editorializing, unsupported superlatives

- "One of the most important/significant..." — only keep if the source substantiates the
  ranking; otherwise state the specific fact instead of the ranking claim.
- "Award-winning," "world-renowned," "industry-leading" — cut unless the source itself
  states this.
- Vague attribution ("some critics say," "experts believe," "industry observers note") with
  no named source — cut the claim or attribute it to whoever the source actually names.
- Promotional/marketing tone in what should be neutral description — flatten the adjectives,
  keep the facts.

## 5. Hedging and weasel phrasing

- Stacked qualifiers ("may potentially," "could arguably help to") — pick one hedge or none;
  state the claim at the confidence level the source actually supports.
- "Can help to" as filler before a verb that doesn't need it — just use the verb.

## 6. Leftover chatbot artifacts

Always remove if present — these should never survive into any output:
- "As an AI language model..."
- "I don't have access to real-time data..."
- "As of my last training update..."
- Any meta-commentary about being an AI, its limitations, or its knowledge cutoff.

## 7. Rhythm

- Vary sentence length. A run of same-length, same-shape sentences is a strong AI tell even
  when every individual sentence is fine.
- Vary sentence openers — don't start three sentences in a row with the subject + "is/was" or
  with the same transition word.
- Allow natural asymmetry: a short punchy sentence after a longer one, an occasional
  fragment where the register supports it, a sentence that trails into a dependent clause
  instead of the tidy subject-verb-object shape AI defaults to.

## Worked examples

**Input:** "The city boasts a population of over two million and serves as a testament to
rapid urban growth."
**Output:** "The city has a population of over two million, a sign of how fast it's grown."

**Input:** "It's not just a park — it's a vibrant community hub that showcases the
neighborhood's rich cultural tapestry."
**Output:** "It's a community hub reflecting the neighborhood's mix of cultures." *(only if
the source actually specifies what that mix is — otherwise: "It's a community hub used by
the whole neighborhood.")*

**Input:** "In conclusion, the new policy will play a pivotal role in fostering innovation
and driving growth."
**Output:** "The new policy is meant to encourage innovation and growth." *(cut the
"in conclusion" framing entirely if it's not adding a synthesis the reader hasn't seen)*

**Input:** "The software leverages cutting-edge AI to seamlessly streamline your workflow,
unlocking new levels of productivity."
**Output:** "The software uses AI to simplify your workflow." *(cut the unsupported
"new levels of productivity" claim unless the source specifies what improved)*

**Input:** "Whether you're a beginner or an expert, this guide will help you navigate the
complexities of the subject."
**Output:** "This guide covers the subject for both beginners and experts." *(only if the
source actually supports both claims — otherwise state which audience it's actually for)*
