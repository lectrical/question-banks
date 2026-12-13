# Question banks — instructions for AI assistants

This repo holds the question banks for **Lectrical Learn**, a multiple-choice
learning app. The Windows app edits these files, and phones download them from
GitHub. Claude, Gemini and other assistants may read, write and fix them. Follow
these rules exactly: a broken file stops the owner from publishing.

## Layout

```
banks/<bank-id>/
  bank.yaml          the bank's details and section tree
  tests.yaml         mock test templates (optional)
  sections/*.yaml    one questions file per section
  images/            pictures used by questions (PNG, JPG or WebP, max 1 MB)
schema/              JSON Schemas for the three file types
```

## bank.yaml

```yaml
id: bs7671                 # lowercase-kebab; never change it
title: BS 7671 Wiring Regulations
description: 18th Edition — questions by Part.
colour: "#F5A623"
icon: menu_book            # a Material icon name
authors: [lectrical]
licence: CC-BY-4.0
sections:                  # the order here is the display order
  - id: part-4             # lowercase-kebab, unique in the bank
    title: Part 4 — Protection for safety
    file: sections/part-4-protection.yaml
    children:
      - id: part-4-ads
        title: Automatic disconnection
        file: sections/part-4-ads.yaml
```

A section that only groups other sections can leave out `file`.

### Topics, skills and weights

```yaml
topics:                    # what questions are about
  - id: rcd-protection
    title: RCD protection
    weight: 5              # optional, 1 to 5; leave out for 3
    children:              # optional, one level only
      - id: rcd-types
        title: Types of RCD   # takes its parent's weight unless it has its own
skills:                    # what a question asks the learner to do; no weight
  - id: table-lookup
    title: Finding a value in a table
```

- A question names topic and skill ids in `tags`. When a bank has topics or
  skills, every tag must be one of them.
- A question with a heavier topic comes up more often in practice and mock
  tests. With several topics, the heaviest counts.

### Section shares

```yaml
sections:
  - id: lo4-protection-for-safety
    title: LO4 Protection for safety
    file: sections/lo4-protection-for-safety.yaml
    share: 25              # optional: % of questions drawn from this section
```

Only top-level sections have a share. If any has one, they must add up to 100.
Practice and mock tests then draw that share of their questions from each
section, and the topic weights pick within it.

### Where to look in the book

```yaml
book:                      # optional: the book's outline, short titles in our own words
  - id: "4"                # place ids are quoted: a Part, a chapter ("41"), a section ("411")
    title: Keeping people and property safe
    children:
      - id: "41"
        title: Electric shock protection
        confused_with: ["43"]   # optional: places in the outline that get mixed up with this one
        children:
          - id: "411"
            title: Automatic disconnection (ADS)
guide:                     # optional: rules for telling places apart ("How the book is laid out")
  - title: Chapter 41 or 43?
    text: The rule, in your own words.
    places: ["41", "43"]
```

A question's place comes from its `reference`. Part 7's sections ("701") stand as its
chapters. Titles are our own short words, checked against the book: never copy its headings.

## Section files

```yaml
section: part-4-ads        # must match the id in bank.yaml
questions:
  - id: q-7f3a2c9e         # q- plus 8 lowercase hex; see "IDs" below
    question: What is the maximum disconnection time for a 230 V final circuit not exceeding 32 A in a TN system?
    image: images/table-41-1.png   # optional, relative to the bank folder
    answers:
      - 0.2 s              # a plain string is a WRONG answer
      - text: 0.4 s        # the one correct answer
        correct: true
      - 1 s
      - 5 s
    keep_order: true       # optional; only for "all of the above" style answers
    hint: Look at Table 41.1.          # optional; shown in practice mode only
    explanation: |                     # optional but strongly encouraged; Markdown
      Table 41.1 sets **0.4 s** for TN systems at 230 V.
    reference: Reg 411.3.2.2, Table 41.1   # optional
    find:                  # optional: how to find the answer, shown after answering
      keys: [final circuit, 32 A]   # words in the question that say where to look
      why: Why the answer is in that place, in your own words.
      not_here: "43"       # optional: the tempting wrong place, quoted
      not_here_why: Why the answer isn't there.
      index: The index entry that leads there   # optional
      place: "411"         # optional: only when the reference doesn't give the place
    difficulty: 2          # optional: 1 easy, 2 medium, 3 hard
    tags: [automatic-disconnection]   # optional: topic and skill ids
    labels: [claude-draft]  # optional: the author's own notes, never shown to learners
    further:               # optional further learning links, https only
      - type: video        # video or website
        title: Disconnection times explained
        url: https://example.com/disconnection
```

### Labels

Labels are free text for the author. Two have a set meaning:

- `claude-draft`: written by Claude and not yet checked by the owner. The app's
  Author area lists these under "Unchecked drafts"; "Mark checked" removes it.
- `source: A2:2022+A3:2024`: which edition of BS 7671 the question was
  written from, so it can be found again when the next amendment comes.

## tests.yaml

```yaml
tests:
  - id: part-4-mock
    title: Part 4 mock paper
    time_limit_minutes: 45     # 1–600
    pass_mark_percent: 60      # 1–100
    order: exam                # optional: random (the default), or exam: the book's order
    mix_from: part-4-ads       # with exam: the section from which questions are mixed
    sections:                  # questions are drawn from each section and its children
      - section: part-4-ads
        count: 10
```

## Rules (the validator enforces all of them)

- 2 to 6 answers per question, and **exactly one** marked `correct: true`.
- No empty question text or answers.
- Every question `id` is unique across the whole bank.
- Every image exists, is PNG, JPG or WebP, and is no bigger than 1 MB.
- Every section file's `section:` matches its id in `bank.yaml`.
- Every section named in `tests.yaml` exists.
- Every tag is one of the bank's topics or skills, when it has any.
- Weights are 1 to 5; section shares are 1 to 100 and add up to 100.
- Every `book` id is a place in the book and appears once; every `confused_with` is in
  the outline; every guide `places` entry is a place in the book.
- In `find`, every key word is in the question (no commas), and `not_here` and `place`
  are places in the book.
- A test with `order: exam` names one of its own sections in `mix_from`.

## IDs

- **Never change or reuse an existing `id`.** A learner's progress is stored
  against it. Fixing typos in a question keeps its id.
- When you add new questions, leave out `id` and run the validator with
  `--fix-ids`. It adds a fresh id to each new question.
- When you delete a question and write a replacement, the replacement is a new
  question: give it no id and let `--fix-ids` add one.

## Check your work

Install the validator once:

```
dart pub global activate --source git https://github.com/lectrical/learn --git-path packages/bank_format
```

Then, from the root of this repo:

```
dart pub global run bank_format:validate . --fix-ids
```

It prints `file:line — message` for each problem and a summary line. **Always
run it before committing, and fix every problem it reports.** A GitHub Action
runs the same check on every push.

## Writing good questions

- One clearly correct answer. The wrong answers should be believable mistakes a
  learner might make, not jokes or obvious throwaways.
- Keep answers similar in length and style, so the right one doesn't stand out.
- The **explanation teaches**: say why the right answer is right, and where it
  helps, why a tempting wrong answer is wrong.
- The **hint nudges** towards where to look or how to think. It never gives the
  answer away.
- Use UK spelling and SI units with a space before the unit (`0.4 s`, `1.0 MΩ`).
- Cite the regulation or table in `reference`, as `BS 7671 Reg 411.3.2.2`,
  `BS 7671 Table 41.1` or `BS 7671 Part 2 (Definitions): Earthing`. The app
  reads these to show which regulations have questions, so keep to this form.

## Checking facts against BS 7671

Before writing or changing a BS 7671 question, check the facts against the owner's checked
text of the book, not memory. It is not in this repo: on the owner's PC it is in the
`reference-materials/` folder of the app's repo (`C:\git\lectrical\learn`), and that repo's
`AGENTS.md`, "Looking things up in BS 7671", says where to look. If you can't reach it, tell
the owner the question is unchecked. A drafting brief that limits what you may read comes
first.

## Copyright

- Cite BS 7671 regulation numbers and table numbers, but **never copy text from
  BS 7671**. It is copyrighted by the IET and BSI. Write explanations in your own
  words.
- HSE guidance such as GS38 can generally be reused with credit under the Open
  Government Licence. Still prefer your own words.
- Only add images you made or are allowed to use.
