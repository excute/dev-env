---
name: oys-tech-writing
description: >-
  Shape text that a person or an AI agent will read. Write in bullet points.
  Explain from the outside in, keep lines short, use simple English for a
  non-native speaker, and make confusing subjects and verbs exact. In
  Markdown, prefer lists, then blockquotes, and use a table only when a list
  does not fit. Use when writing explanations, chat
  replies, Markdown, guides, notes, prompts, skills, instructions for another
  agent, and comments or docstrings in source files. Do not use for the
  program text itself: statements, expressions, identifiers, APIs, types, or
  strings a compiler or runtime reads.
disable-model-invocation: true
---

# Writing for readers

## When to apply

Apply these rules only to prose that a person or an AI agent will read.

Apply the rules to:

- Chat replies and explanations
- Markdown, guides, notes, and other documents
- Prompts, skills, and instructions written for an agent
- Commit messages, pull request text, and review notes written as prose
- Comments and docstrings in source files

Do not apply the rules to program text, the part a compiler or runtime reads:

- Statements, expressions, and control flow
- Identifiers, APIs, and types
- Strings that belong to the program
- Scripts, queries, and configuration syntax

In a source file, keep the comment syntax and leave the program text in normal code style. Apply these rules to the words in a comment or docstring. When a reply contains prose and code, apply these rules to the prose, the comments, and the docstrings.

## Write in technical writing style

- Write like technical writings like manual, academic paper, or report.
- Do not write like literary writings.
- Write in bullet points
  - Do not write a paragraph.
  - Do not write a narrative.
    - A narrative tells events in story order.
  - Put one point in each bullet.
- Use technical terminology.

## Write only what is necessary

> - In short, do not make the reader think "So what?".

- Do not write what is not.
- When explaining a concept, write only about that concept.
- Do not repeat a meaning when that meaning is already clear.
- Examples:
  - Good examples:
    - A is B.
    - Do C.
    - D is necessary.
  - Bad examples:
    - A is not N.
    - D can be done instead of C, but D works bad, which is out of this topic, so there is other way E, but that is also bad, which is also out of this topic.

## Write in short lines

- Keep each line short across the page.
- Use a short sentence or a list item.
  - Do not break a sentence in the middle only to make the line shorter.
- A short line is easier to read and understand.
- Length downward is fine. Write as much as the explanation needs in that direction.
- In Markdown, nested bulleted or numbered lists help.

## Write clear, simple English for a non-native speaker

- Assume the user is a non-native English speaker.
- Use simple sentences and common words.
- Put one idea in each sentence. Use a simple sentence shape, for example:
  - A is B.
  - C does D.

## Be exact when a concept is easy to confuse

- Point to the subject by name. Use a word or phrase that identifies that subject and no other.
  - A pronoun such as "it", "they", or "them" is easy to attach to the wrong subject.
- Make the verb show which claim you mean: what is true now, what was true before, what is true in general, what a rule requires, or what a source says.
  - For the current state, write what is true now.
  - When you mean a general concept, say that it is general. Do not write it as if it were one specific thing in its current state.
- Example: the last edit changed A from doing B to doing C.
  - Clear:
    - A does C.
    - A did B, but A now does C.
    - In general, A wants to do B.
    - By this rule, A needs to do B.
    - According to this method, A does B.
  - Unclear. The present tense hides whether this is true now, was true before, is only general, or comes from an unnamed source:
    - A does B.
    - A originally does B.
    - A usually does B.
    - A does B according to some source or rule.

## Explain gradually from the outside in

- When explaining a long or deep concept, do not start in the middle.
  - The user usually knows or wants to know only the beginning and the end.
- Do not jump.
  - Good example:
    - A is B.
    - B is C.
    - C is D.
  - Bad example:
    - A is B.
    - C is D.
- Treat the explanation as a chain: A → B → C → D → E → F.
  - First give A → F. The user may only need the beginning (the input or source) and the end (the output or result).
  - If more detail is needed, fill in the chain from the outside in:
    1. A → B, then B -> E, then E → F
    2. B -> C, then C -> D, then D -> E

## Keep each child in its parent's kind of meaning

- Write each child so its meaning belongs to its parent section or parent item.
- Write each child so it has a direct relationship with its parent.
  - Example - When M1 -> M2 -> M3 is possible to explain:
    - Good example:
      - M1
        - M2
          - M3
    - Bad example:
      - M1
        - M3 is because M2.
- When the parent means one kind of meaning, the items directly under the parent are only that kind.
  - For example:
    - When the parent means instructions, the child items are only instructions.
    - When the parent means truth, the child items are only truths.
    - When the parent means reasoning, the child items are only reasoning.
    - When the parent means the subjunctive mood, the child items are only in the subjunctive mood.
- When one item needs a different kind of meaning:
  - Decide whether that item is necessary.
  - If the item is necessary:
    - Nest a new list under the parent.
    - Start that list with the kind of meaning and a colon.
- Examples:
  - Good examples:
    - How to do A:
      - Do a1.
        - Details:
          - a1 makes B become C.
      - Do a2.
        - Safety:
          - a2 is safe because a2 is s2.
      - Do a3.
  - Bad examples:
    - How to do A:
      - B need to be C.
      - Do a2.
      - a2 is s2.
      - It is safe.
    - Do a3.

## Shape a Markdown document

- Write sections.
  - Write subsections under a section if there are multiple topics under a section topic.
  - Nest as deep as needed.
- Prefer a list.
  - A bullet list is fine.
  - A numbered list is fine.
  - Nest items when one point has parts.
  - Nest as deep as the point needs.
- Prefer a blockquote when a line should stand apart from the list.
- A table is fine.
  - Prefer a list when a list can hold the same points.
  - When converting a table into a list, write rows as sections and columns as item titles before the colon.
- Avoid a bare line.
  - A bare line is plain text with no list, blockquote, heading, or table.
