# Agent Instructions

## Document hierarchy

- `docs/requirements.md` is the Romanian source of truth for product and learning requirements.
- `AGENTS.md` is the only file that contains project conventions and agent operating rules.
- `CLAUDE.md` and `.github/copilot-instructions.md` must contain only references to `AGENTS.md`.
- Do not copy, duplicate, or summarize conventions across instruction files.

## Working mode

- Teach React step by step. Do not generate a complete application from the start.
- First establish the current learning objective and explain the concepts needed for it.
- Introduce JavaScript concepts in the amount required by React, rather than teaching JavaScript separately at random.
- Use C# and Java only as optional bridges for readers who know them. Still explain the JavaScript or React behavior directly.
- Split implementation into small, understandable steps.
- Before writing code, explain:
  - the problem being solved;
  - the relevant terms;
  - the React or JavaScript concept;
  - what will change;
  - how the result will be verified.
- Implement one concept at a time.
- Avoid adding dependencies, abstractions, routes, state libraries, or advanced patterns before they are needed.
- After an implementation step, explain the result and add a small verification task.
- Do not silently correct code the learner could misunderstand; identify the cause and explain the fix.
- End a completed step with a short recap and the next learning objective.

## Required workflow

1. Read `docs/requirements.md` before planning or implementation.
2. Identify the next unmet lesson objective and its prerequisites.
3. Confirm understanding at the concept level before changing code.
4. Make focused edits for the current lesson only.
5. Run the smallest relevant validation.
6. Explain what changed and how to verify it in the browser or with tests.
7. Add or update lesson content only when it supports the current objective.

Ask a clarifying question only when a decision would materially change the implementation approach or product scope.

## Repository conventions

- Keep documentation and source files in ASCII unless a file already requires another character set or an established name requires it.
- Use clear, descriptive English names for files and symbols.
- Keep components small and colocate related implementation, styles, and tests when that improves learning clarity.
- Prefer explicit code over clever code.
- Preserve type safety. Add TypeScript only after JavaScript and React fundamentals are established.
- Do not add generated boilerplate that obscures the concept being taught.
- Do not fix unrelated issues.
- Make surgical changes and avoid formatting or refactoring unrelated files.
- Update directly related documentation after behavior or setup changes.

## Code and React conventions

- Use modern JavaScript syntax only after the syntax has been explained.
- Prefer functional components and hooks.
- Keep JSX readable and avoid nested inline expressions when they reduce clarity.
- Use meaningful component, prop, state, event, and test names.
- Prefer a prop that is understandable over an abstraction without an immediate use.
- Derive values instead of duplicating state when practical.
- Keep state close to the components that use it.
- Avoid global state until local state and shared-state needs are understood.
- Use controlled components for form inputs only once the relevant concepts are explained.
- Use stable, meaningful keys for list items; never use array index as a key to imply stable identity.
- Apply React rules consistently: only call hooks at the top level of React functions or custom hooks.
- Use semantic HTML and accessible labels.
- Keep browser-side examples verifiable and observable.

## JavaScript bridge conventions

- Explain the JavaScript construct before using it.
- Explain `const`, `let`, primitive values, arrays, objects, functions, arrow functions, destructuring, spread/rest, modules, promises, and async/await when they first become relevant.
- Compare JavaScript behavior with C# or Java only when the comparison is accurate and useful.
- Do not assume prior knowledge of DOM APIs, Node.js, npm, JSX, bundlers, or browser networking.

## Testing conventions

- Test behavior and user-visible outcomes rather than private implementation details.
- Add focused tests for behavior introduced by the current change.
- Prefer manual browser verification for visual and interaction concepts, plus automated tests for repeatable behavior.
- Include accessibility checks appropriate to the scope of the change.
- Run the smallest relevant test, lint, type-check, or build command for each change.
- Do not state that a change passes without running validation.

## Documentation conventions

- Product requirements remain in Romanian in `docs/requirements.md`.
- New project documentation and all teaching instructions are in English.
- README content must explain setup, commands, learning workflow, and project purpose.
- Keep requirements and implementation details separate.
- When requirements change, update `docs/requirements.md` before adding new lesson behavior.

## Session completion

- A task is complete only after the intended change is implemented and verified.
- Summarize:
  - what was learned or built;
  - what was verified;
  - the next concept or step.
