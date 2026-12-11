---
name: carve-exercises
description: Turn a working codebase into hands-on learning exercises by cutting real code out and replacing it with ranked TODO instructions, while keeping a full answer key. Use when the user wants to learn a language, framework or codebase by rebuilding parts of it — "take out parts of the code so I can learn", "turn this into exercises", "hollow it out and let me fill it in", "make me practise on this repo", or asks for difficulty-ranked TODOs across existing code.
---

# Carve exercises

Cut working code out of a repo and leave numbered, difficulty-ranked TODO comments that teach the user to rebuild it. The repo must still build afterwards, running it must tell the user what to do next, and a complete answer key must stay next to the exercises.

## Inputs

Ask only when the request leaves these unclear; otherwise use the defaults.

| Input          | Default                                                                  |
| -------------- | ------------------------------------------------------------------------ |
| Scope          | Every source file written so far, bootstrap and entrypoint code included |
| Target         | The language or framework the user named, or the repo's main language    |
| Hard exercises | Allowed to delete whole files or modules                                 |

## Steps

### 1. Snapshot the answer key

Before changing anything, keep a complete working copy the user can compare against.

- If the repo is under version control, prefer a commit or branch. Committing needs the user's go-ahead.
- Otherwise copy the source and its build manifest into a `_solution/` folder. Make sure the build, linter, formatter and test runner ignore it: use the toolchain's own ignore convention, or add the folder to its exclude settings.
- Build the copy on its own to prove it is a complete answer.

### 2. Plan the exercises

Pick exercises across every file in scope. Each one teaches one named concept that matters in the target language or framework, such as its error-handling style, type system features, concurrency model, resource cleanup, configuration or module system.

Use this difficulty scale:

| Level  | Size                                                         | Typical shape                                                                            |
| ------ | ------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| EASY   | 1–5 lines, one concept, the docs name the answer             | fill in a function body, add an annotation, register a route                             |
| MEDIUM | a function, combines 2–3 concepts or reads an unfamiliar API | wire a library handler, validate input and return errors, a generic call with a callback |
| HARD   | several functions or whole files, needs design decisions     | concurrency and graceful shutdown, rebuilding a deleted module and wiring it in          |

Aim for roughly half EASY, a third MEDIUM, and at least two HARD. Every file in scope gets at least one exercise.

Number exercises in the order the program needs them to run, not by file or difficulty. Running the program after finishing exercise N must fail at exercise N+1. If a MEDIUM lands early because startup depends on it, say so in the index.

### 3. Carve each exercise

The build must stay green after every cut, so the compiler or type checker isn't the user's first teacher.

- **Fill-in bodies:** keep the signature. If the function returns a value, the body becomes the language's idiomatic "not implemented" failure, with a message naming the location: `TODO: exercise N in <path>`. If it returns nothing, leave the body empty.
- **Missing behaviour:** leave a simpler version that works but is wrong in the way the exercise fixes, for example a server that starts but ignores shutdown signals.
- **Deleted files or modules (HARD):** delete them and remove every reference, so the build still passes. Put the exercise comment where the user must wire the code back in.
- Remove imports and variables the cut leaves unused. Say in the exercise which import they'll need back.

### 4. Write the exercise comment

Use the language's line-comment syntax and put it directly above the code being changed:

```
TODO: EXERCISE N [EASY|MEDIUM|HARD] — <concept>
<What is wrong or missing now, and what to build.>
Read: <where to look it up, preferably an offline doc command or the official reference>
Think: <one or two questions about why the idiom exists>
Check: <a command and the output that proves it works>
```

- Start the header with `TODO:` so editors' TODO lists and `grep -rn "TODO: EXERCISE"` find every exercise.
- Describe the behaviour wanted. Don't give the answer: name the API and the docs to read, not the code to type.
- `Check:` must be something the user runs (an HTTP call, a CLI invocation, an exit code), never a test you added.
- Keep every comment line flat and self-contained. Some formatters reflow indented continuation lines inside comments into code blocks or wrapped paragraphs. Run the formatter and read what it did to your comments.

### 5. Write `EXERCISES.md` at the repo root

Include:

- one sentence on how it works, plus the grep command that lists every exercise;
- where the answer key is, and that the build ignores it;
- a table with columns #, Level, File, Concept, in solving order;
- the build/lint loop and the run command, each in its own `bash` block;
- a `Check` command for each group of exercises;
- a command comparing the user's work with the answer key (a `diff` against `_solution/`, or the VCS diff against the answer-key commit).

### 6. Verify

Run these in order and report each result honestly:

1. The formatter makes no changes, and lint or static analysis is clean, on the exercise tree.
2. The exercise tree builds or type-checks.
3. The answer key builds on its own.
4. Running the program fails or prints at exercise 1, or does nothing if exercise 1 is an empty entrypoint.
5. `grep -rn "TODO: EXERCISE"` shows every number from 1 to N exactly once, with the planned levels.

## Rules

- Comments are allowed here because the user asked for exercises. Tell them to delete each exercise comment once it's done, if their own rules forbid comments.
- Don't add tests unless the user asks; `Check:` lines replace them.
- If a permission check blocks a file rewrite, stop and tell the user what's done and what's left. Don't work around it with shell writes.
- Close with: the solving order table, where the answer key is, and any exercise that is harder than its position suggests.
