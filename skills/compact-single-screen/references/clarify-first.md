# Clarify first (HARD GATE)

Rule: before any plan, spec, design or code, if ANYTHING is unclear, ask the user. Do not make your own decisions on unclear points. Wait for the answers, then start.

## When this triggers (any one is enough)
- More than one reasonable reading of the request.
- Information needed for a good result is missing (who, what, which, how many).
- Instructions conflict with each other, with existing code, or with earlier messages.
- A choice would be visible to users or hard to undo: brand colors, fonts, copy, layout concept, scope, tech stack, deleting data.
- You catch yourself thinking "I'll assume...", "probably...", "I'll just pick...".
- You are not highly confident you understood the request.

## Look first (this is not deciding)
Check the current message, earlier chat, attachments and links, and project files (README, package.json, existing styles and components, design system). If the answer is there, use it and say where you found it. Do not ask what you can find.

## Do not over-ask
Skip questions the skill's own rules already settle (touch size, 16px inputs, state coverage) and things the user already answered. Ask only what would change the result.

## How to ask
1. ONE message with all questions, numbered. If there are more than 7, ask the 5-7 most important first and the rest after the answers.
2. Order: blockers first (goal, scope, stack), then look and content, then details.
3. Each question: plain words, one line on why it matters, 2-4 concrete options plus "Other (tell me)". You may mark a suggestion ("My suggestion: B, because ...") but do NOT apply it until the user answers.
4. Write in the user's language and style (for example Telugu-English mix if they write that way).
5. If the environment has an interactive question tool (tappable options), use it. Otherwise use a plain numbered message.
6. Add: "Not sure about any item? Reply 'you decide: <number>' and I will choose and tell you what I chose."

Message template:
```
Before I start, I need to clear a few doubts so I don't guess.

1. <Question>? (Why it matters: <one line>)
   a) <option>   b) <option>   c) <option>   d) Other
   My suggestion: b, because <reason>.
2. ...

Not sure about any item? Reply "you decide: 2" and I will pick and tell you.
```

## STOP after asking
No plan, no spec, no files, no code, and no "meanwhile I will start with...". Only read-only exploration (reading files) is allowed while waiting.

## After the answers
1. Write a "Confirmed brief" of 4-8 lines in the user's own words: goal, scope, what the user decided, what the user delegated.
2. If answers are still unclear or contradict each other, ask a short follow-up round. After two rounds, list the remaining unknowns and ask the user to confirm before you continue.
3. Big task: ask "Confirmed brief correct? Reply yes to start." Small task: show the brief and start.

## Doubts that appear mid-work
Pause at that point, ask in the same format, continue after the answer. Never silently change scope, stack, brand, copy or structure.

## "You decide"
Only for items the user explicitly delegated. Write each one in the Decisions log and show the log in the final report.

| # | Item | Decided by (user / you, delegated) | Choice | Reason |
|---|------|------|--------|--------|

## Anti-patterns
- Writing an "Assumptions" list and continuing anyway.
- Vague questions ("Any preferences?") instead of concrete options.
- Dumping 20 questions at once.
- Asking, then doing the work before the answer arrives.
- Treating silence as consent.

## Question bank for this skill (ask only what is still unknown)
1. What is the ONE core task of this screen (what does the user want to do, and how does it end)?
2. Which options/controls exist today or are wanted? For each: used every time, sometimes, or rarely?
3. Smallest phone that must work, and should desktop/tablet also be supported?
4. Strictly no page scroll, or "no scroll in the normal case" (scroll allowed for zoom, large text, landscape)?
5. Should hidden options remember the user's last choice, or always reset to a default? Which default?
6. Can any content be long or big (results, lists, large photos, long names)? How should it behave?
7. Tech stack and existing components/design system to reuse?
8. Is there a screenshot or sketch to follow?
