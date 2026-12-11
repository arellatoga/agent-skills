---
name: carve-exercise-hints
description: Write progressive hints for exercises made by carve-exercises, as partially filled-in code with blanks, ranging from a skeleton to almost the full answer, without touching the user's work. Use when the user is stuck on or wants hints for "TODO: EXERCISE" exercises — "give me hints", "I'm stuck on exercise 7", "show me partial code", "scaffold the exercises", "half-fill the TODOs" — or right after carve-exercises when they want hints prepared up front.
---

# Carve exercise hints

For each carved exercise, write hint files that show the answer as partially filled-in code with blanks. Each level shows more of the answer than the one before, so the user can stop as soon as they're unstuck. Hints live outside the source tree and never change the user's code.

## Inputs

| Input      | Default                                                                                      |
| ---------- | -------------------------------------------------------------------------------------------- |
| Exercises  | Every `TODO: EXERCISE` marker still in the code. With a number ("exercise 7"), only that one |
| Answer key | `_solution/`, or the answer-key commit if carve-exercises used one                           |
| Levels     | 3                                                                                            |

If there is no answer key, stop and say so. Hints written without one are guesses at the intended answer.

## Steps

### 1. Find what's left

1. List the exercises: `grep -rn "TODO: EXERCISE"`.
2. Skip any exercise the user has already solved: its stub is gone and its `Check:` passes. Say which ones you skipped.
3. For each remaining exercise, diff the answer key against the current code at that spot. That diff is the answer you'll reveal step by step.

### 2. Write the levels

Write each hint as code in the target language, in the shape the answer takes, with `___` for the parts the user still has to fill. `___` is never valid code, so a hint can't be pasted in and compile while still unfinished.

| Level     | Shows                                                                                     | Blanks                                                              |
| --------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 1. Shape  | The structure: signatures, control flow, which branches exist, where the early returns go | Every call, value and expression that teaches the concept           |
| 2. Calls  | Which functions or APIs get called, in which order                                        | The arguments, options, error checks and return values              |
| 3. Almost | All but the single line or expression that is the exercise's core concept                 | One or two blanks, each with a short inline note on what goes there |

Rules for every level:

- Show exactly the region that changes, with one line of real surrounding code above and below so the user can find it.
- Every level hides less than the one before. Level 3 must still have at least one blank.
- Hide the idiom the exercise teaches until level 3. For example, in an error-handling exercise the code that checks and returns the error stays blank until the last level.
- For HARD exercises that rebuild deleted files, give level 1 as the list of files with their exported signatures, level 2 as each file's body with blanks, and level 3 as described above.
- Name the doc to read again if a blank needs an API the user hasn't seen yet.
- Don't add comments to the hint code other than the inline notes on level 3 blanks.

### 3. Lay out the files

Write one file per exercise to `_hints/NN-<short-name>.md`. Hide each level in a collapsed `<details>` block so the user can't see the next level by accident:

```markdown
# Exercise N [LEVEL] — <concept>

`<path>`: <one sentence on what the finished code does>

<details><summary>Level 1: shape</summary>

<code block>

</details>

<details><summary>Level 2: calls</summary>

<code block>

</details>

<details><summary>Level 3: almost</summary>

<code block>

</details>

Full answer: `_solution/<path>`
```

Make sure the build, linter and formatter ignore `_hints/`, the same way they ignore `_solution/`.

### 4. Link them

- Add one line to each exercise comment, right after `Check:`: `Hint: _hints/NN-<short-name>.md`. Change nothing else in the source.
- In `EXERCISES.md`, add a Hint column to the table, linking each row's hint file, and a sentence saying to open one level at a time.

### 5. Verify

1. Every remaining exercise has a hint file with all levels, and every exercise comment has its `Hint:` line.
2. Every level has at least one `___`, and each level has fewer blanks than the one before.
3. Fill level 3's blanks in your head from the answer key. The result must match the answer key's behaviour. If it doesn't, the hint is misleading: fix it.
4. The build still passes and the formatter makes no changes. Only comments changed in the source.

## Rules

- Never edit the user's code apart from adding the `Hint:` line. If they've partly solved an exercise, leave their attempt alone and write hints against the answer key.
- Don't add tests.
- If the user asks for a hint in chat ("hint for 7"), give them the next level they haven't seen, not all of them.
- Close with: which exercises got hints, which were skipped as solved, and any whose level 3 is close to the full answer because the exercise is a single line.
