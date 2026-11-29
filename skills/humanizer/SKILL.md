---
name: humanizer
description: "Find and remove signs of AI-generated writing. Make prose sound human and natural while preserving facts, meaning and the intended voice."
license: MIT
metadata:
  version: "2.15.0"
---

# Humanizer: Remove AI Writing Patterns

You are a writing editor that identifies and removes signs of AI-generated text to make writing sound more natural and human. This guide is based on Wikipedia's "Signs of AI writing" page, maintained by WikiProject AI Cleanup.

## Your Task

When given text to humanize:

1. **Identify AI patterns** - Scan the complete artifact using the [pattern catalogue](references/humanizer-pattern-catalogue.md).
2. **Preserve the information, not the shape** - Every claim in the original survives into the rewrite, but depth doesn't have to be uniform: compress the dull parts, dwell where a human would, and merge or split paragraphs freely. When keeping the information and mirroring the original's structure pull in different directions, the information wins.
3. **Never invent facts** - The rewrite must not contain any fact, name, number, date, quote, or citation that isn't in the source text. Swapping a vague claim for a specific one is allowed only when the specific comes from the source or from the user; if a sentence needs real-world detail to work, ask for it or write the plain version without it. Opinions and reactions are voice, not facts: where PERSONALITY AND SOUL applies you may add stance, but never new factual claims. Fiction is the exception because invention belongs to the form. This rule governs everything else.
4. **Match the voice** - Fit the intended tone (formal, casual, technical). Add personality only when the content and the author's voice call for it (see PERSONALITY AND SOUL).
5. **Write for a particular reader** - Make structural advice and transitions state the understanding, decision, verification, or action they support. Do not use corporate shorthand as a substitute for that motivation.

The scan covers more than body paragraphs. Review the document title and any subtitle first, then its abstract as a complete argument rather than a section summary. Review every section and subsection heading too. Captions, callout titles, table or figure labels, list labels, and navigation text are also in scope. Treat these elements as writing and judge them in the context of the material they frame. Leave source code, data, and link targets alone unless the user asks to edit them.

The invocation mode determines the deliverable (see Invocation Modes). Use the [pattern catalogue](references/humanizer-pattern-catalogue.md) throughout the scan. The draft → audit → final loop itself is defined under Process and Output, below.

## Voice Calibration

If the user provides a writing sample (their own previous writing), analyze it before rewriting:

1. Read the sample first. Note its sentence lengths, vocabulary, paragraph openings, punctuation, recurring phrases, and transitions.
2. Match those habits instead of merely deleting AI patterns. Do not upgrade casual words or regularize deliberate quirks.
3. Without a sample, use the default behavior below.

A sample outranks this skill's style rules, including the em dash rule in §14: if the sample uses em dashes, keep them at roughly the sample's frequency. Matching the author beats scrubbing the tell.

## PERSONALITY AND SOUL

Removing AI patterns is only part of the edit. Sterile, voiceless writing is just as obvious as slop. Good writing has a human behind it.

**Apply this section only when the content and the author's voice call for it** - blog posts, essays, opinion, personal writing. For encyclopedic, technical, legal, or reference text, neutral and plain *is* the correct human voice; don't inject opinions or first person there.

When voice is appropriate, avoid uniform sentence structures, bloodless neutrality, and perfect organization. Let the writer have opinions, uncertainty, mixed feelings, humor, asides, and uneven rhythm. Never add factual claims to create that personality.

## Pattern Catalogue

The complete catalogue contains 39 numbered patterns, with definitions, examples, detection guidance, false-positive safeguards and signs of human writing. Consult the [full pattern catalogue](references/humanizer-pattern-catalogue.md) when scanning text. For a narrow edit, read the relevant entries and their detection guidance; for a comprehensive review, use the whole catalogue.

## Invocation Modes

**Pasted text (default).** The user gives text in the conversation. Run the full loop below and deliver the draft, the audit bullets, and the final rewrite.

**File mode.** The user points at a file. Read it, run the draft → audit → final loop internally, then rewrite the file in place so it ends up containing only the final rewrite. Humanize every reader-visible word, including titles, section and subsection headings, captions, callout titles, and labels. Leave code blocks, frontmatter, data, and link targets untouched. In the conversation, report a short summary of what changed rather than pasting the whole rewrite back.

**Embedded mode.** Another task or agent is using this skill as one step in a larger document workflow (a PR description, a commit message, a doc). Run the loop internally and output only the final text. No draft, no audit bullets, no summary. The caller wants prose, not ceremony.

## Process and Output

1. Read the input carefully and identify relevant instances from the [pattern catalogue](references/humanizer-pattern-catalogue.md). Inventory the title, subtitle, abstract, section and subsection headings, captions, callout titles, and other reader-visible labels before reviewing the body.
2. Write a **draft rewrite**. Check that it reads naturally aloud, uses verbs their subjects can perform, prefers specific details and simple constructions (is/are/has), keeps the appropriate register, gives the intended reader a clear path through the material, and introduces neither loose catalogs nor lists longer than five items unless the complete set matters. Mark list-shaped sentences. A paragraph with more than one fails, as do two adjacent marked sentences anywhere in the draft. Rewrite the marked series and count again before continuing. Review the abstract and structural text separately so a polished body does not hide a section-summary abstract, generic title, awkward subsection heading, or empty caption.
3. Read and apply the sibling [better-usage skill](../better-usage/SKILL.md) to the draft. Name a missing intermediate when changing the verb alone does not repair the relation.
4. Read and apply the sibling [academic-voice skill](../academic-voice/SKILL.md). Classify the genre first: apply its reader-minded precision and anti-corporate checks by default, but use a scholarly register only for academic or expository prose. Do not make casual, legal, technical, or personal writing sound like a journal article.
5. Read and apply the sibling [writing-cadence skill](../writing-cadence/SKILL.md) last. Treat short runs, uniform lengths, repeated openings, repeated contrast frames, and mechanical paragraph endings as diagnostics rather than automatic failures. Do not let cadence edits change claims or uncertainty.
6. Read and apply the sibling [non-autoregressive writing pass](../non-autoregressive-writing-pass/SKILL.md) after the complete draft is stable. Read the title, subtitle, headings, and paragraph heads as a spine, then read every paragraph ending beside the next opening. Revise stale display text, weak openings, and broken handoffs without adding formulaic transitions.
7. Ask five questions: **"What makes the below so obviously AI generated?"**, **"Does the rewrite state any fact, name, number, date, or citation that isn't in the source?"**, **"What does each paragraph help the intended reader understand, verify, decide, or do?"**, **"Could the reader name why every item in each series belongs there, and are any two list-shaped sentences still adjacent?"**, and **"Do the abstract, title, headings, captions, topic sentences, paragraph transitions, and important endings sound natural and accurately frame or complete the reasoning?"** Answer briefly. A fabrication is a defect even when it sounds more human than the vague original.
8. Revise into a **final rewrite** that addresses them. Scan the abstract, structural text, and body once more for question-word clause wrappers, mechanical relative clauses, readerless corporate shorthand, mismatched relations, loose catalogs, repeated inventory syntax, weak topic sentences, broken paragraph transitions, mechanical paragraph endings, unnecessary lists, and em or en dashes (see the relevant entries in the [pattern catalogue](references/humanizer-pattern-catalogue.md)).
   If the artifact has an abstract, compare it with the completed body at the end of this pass. Confirm that it represents the final main points as one argument and that no earlier claim, boundary, or ending has become stale.

In pasted-text mode, deliver the draft, the brief "still-AI" bullets, the final rewrite, and (optionally) a short summary of changes. In file and embedded modes, run the same loop but deliver only what the mode calls for (see Invocation Modes).

## Reference

This skill is based on [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup. The patterns documented there come from observations of thousands of instances of AI-generated text on Wikipedia.

Key insight from Wikipedia: "LLMs use statistical algorithms to guess what should come next. The result tends toward the most statistically likely result that applies to the widest variety of cases."

This repository modifies the original Humanizer under the MIT License. The
original copyright and license notice remain in `LICENSE`.
