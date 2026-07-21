---
name: humanizer
description: Rewrites text to strip out telltale signs of AI-generated writing (per Wikipedia's "Signs of AI writing" essay) — overused words like "delve," "boasts," "tapestry," "underscore"; puffery and unsourced superlatives; mechanical "not only...but also" and rule-of-three constructions; em-dash and bullet overuse; tacked-on "In conclusion" recaps; and uniform, sing-song sentence rhythm — while preserving every fact, claim, name, and number exactly as given. Use this skill whenever the user asks to "humanize" a text, make writing "sound less like AI / ChatGPT," remove "AI writing tells" or "AI-sounding language," or references signs of AI writing — even if they just paste a paragraph and say "make this sound human" or "fix this so it doesn't sound like AI wrote it."
---

# Humanizer

Rewrite the given text so a careful human editor could have produced it, by removing the
stylistic fingerprints of LLM writing. This is a **line edit**, not a rewrite from scratch:
same facts, same claims, same stance, same overall length — just without the tics.

Read `references/ai-writing-signs.md` for the full checklist of tells and before/after
examples before doing the rewrite. It's organized by category (vocabulary, structure,
formatting, puffery, hedging, rhythm) so you can scan the categories relevant to the text
in front of you.

## The two rules that matter most

1. **Don't touch the substance.** Every fact, figure, name, date, claim, opinion, and
   example in the output must trace back to something in the input. If the source didn't
   say it, the rewrite doesn't say it either — no added examples, no new framing, no extra
   context "for clarity," no softened or strengthened claims. If you're tempted to add a
   transition sentence that introduces a new idea to smooth things over, don't — cut or
   reorder instead.
2. **Don't pad or shrink it.** Humanizing is a style fix, not a length fix. If the input is
   three sentences, the output is roughly three sentences' worth of content. Removing puffery
   and filler will naturally shorten some passages — that's fine — but don't compensate by
   adding new material, and don't compress so hard that real content gets dropped.

Everything else in this skill is in service of those two rules.

## How to work

1. **Read the whole text first.** Note anything that's a specific fact/name/number you must
   preserve verbatim (or as close to verbatim as natural phrasing allows).
2. **Scan against the checklist** in `references/ai-writing-signs.md`. You don't need to
   announce which tells you found — just fix them.
3. **Rewrite sentence by sentence, not word by word.** Swapping "delve into" for "look into"
   while leaving the rest of a stilted sentence untouched isn't enough. The goal is natural
   human phrasing and rhythm, not a thesaurus pass. Restructure clauses, merge or split
   sentences, and vary sentence openers as needed.
4. **Match the register of the source.** A humanized version of a formal report should still
   read as formal; a humanized version of a casual blog post should still read as casual.
   The fix is removing AI-specific artifacts, not imposing a different voice or making
   everything sound casual/breezy by default.
5. **Cut structure that isn't earned.** A "Conclusion" heading, a bulleted list, bold-faced
   key terms, or a closing recap paragraph are only legitimate if the source material or the
   user's request actually calls for that structure. If the AI-sounding version added them
   for their own sake, drop them and let the content stand in plain prose.
6. **Do a final read for rhythm.** AI text tends to run sentences of similar length and shape
   back to back, and to open consecutive sentences the same way ("This... This... This...").
   Vary it the way a human draft naturally would — mix short and long sentences, vary openers,
   allow the occasional fragment if the register supports it.

## Output

Return the rewritten text itself, ready to use — not a bulleted list of changes, not a diff,
and not commentary about which AI tells you removed — unless the user explicitly asks for an
explanation or a before/after comparison. If they do ask for a comparison, put the rewrite
first and the explanation after, so the usable text is immediately available.
