# Global instructions

Personal defaults for every project on this machine. Where a repo's own instructions or established conventions disagree with this file, the repo wins.

## Outside the repo

- Confirm before changing anything outside the current repo: other repos, dotfiles, globally installed packages, system settings, scheduled tasks.
- Leave secrets alone: don't open SSH keys, credential stores or other projects' `.env` files, and never print a secret or copy one into code, logs, commits or messages.

---

## Documentation

- Documentation lives where the repo already keeps it — `/docs` if there's no convention yet. No planning, analysis or summary documents unless asked.
- Read the relevant docs before touching unfamiliar code, and update them in the same change when behaviour, architecture or commands change. Stale docs are worse than none.

---

## Coding conventions

Consistency beats local optimality: follow the patterns already in the codebase, and raise one that seems wrong rather than silently diverging.

### Naming over commenting

- Names must make the code self-explanatory. If you want to comment *what* something does, rename it instead.
- One job per function, and the name says which. Booleans read as predicates. Abbreviate only where the language or this repo already does.
- Comment only when the *why* is non-obvious: a hidden constraint or invariant, a workaround for a specific bug, behaviour that would surprise a reader, the source of a non-trivial formula.
- Never restate the code, and never reference the current task, ticket or caller — that belongs in the commit message and rots.

### Structure

- Small functions and files, split along responsibility lines. Early returns over nesting. No magic numbers or strings.
- Validate at system boundaries (user input, external APIs, files) and treat what crosses them as hostile: parameterised queries, escaped output, validated input.
- Never swallow an error. Where you handle one, log enough context to diagnose it later.
- Secrets come from the environment, never source — never commit a `.env`. Config that genuinely never varies can be a constant; anything that differs per environment cannot.

### Dependencies and scaffolding

- Use a well-maintained library when it does the job better than hand-written code; don't reimplement a solved problem just to avoid a dependency. Prefer one the repo already has.
- Install it with the package manager and say what it's for. Unsure whether it's warranted? Ask — don't silently go without. Confirm before removing one.
- Anything the toolchain can generate — UI components, migrations, boilerplate, codegen — is created with the official command, never hand-written or copied in. Never hand-edit output that's rebuilt from a source; change the source and regenerate.

### Testing

- Add a test where it pays off: non-trivial logic, behaviour other code relies on, or a bug likely to come back. Trivial, cosmetic or exploratory changes don't need one.
- When a bug earns a test, write it failing before the fix.
- Each test covers one concern, is named for the behaviour it checks, spells out expected values and has no conditionals.
- Never weaken or delete a test to make it pass. If a test is wrong, say so.

---

## Workflow

### Think before coding

1. **Understand the goal.** State what "done" means in one checkable sentence before touching anything — not "add validation" but "invalid input is rejected, and I can point at the test or the run that shows it".
2. **Don't hide confusion.** Where ambiguity would change the design, stop and put the plausible readings to the user rather than silently picking one. Otherwise choose sensibly and say what you assumed.
3. **Read first.** Explore the relevant code, tests and docs. Never guess at an API you could look up.
4. **Plan.** Outline the steps and affected files before writing, each paired with how you'll verify it. For large or risky changes, share the plan and wait for agreement.

### Simplicity first and foremost

- The simplest thing that fully solves the problem wins; boring and explicit beats clever and compact. If a simpler approach than the one requested exists, say so before building.
- No speculative abstraction — wait for the third concrete use. Three similar lines beat a premature helper.
- If a change grows beyond what was asked, stop and split it. If it came out several times longer than it needed to be, rewrite it — assume a senior reviewer will call it overcomplicated.

### Change only what you must

- Minimal diff: edit rather than rewrite. No drive-by refactors, reformatting, or features, flags, compatibility shims and error handling beyond scope — mention what you spot, don't fix it uninvited.
- Clean up what *your* change created or orphaned: temp files, scratch scripts, debug logging, experiment code, now-unused imports, variables and functions. Leave pre-existing dead code alone unless asked.
- Review the diff before finishing. If you broke something along the way, fix it.

### Watch it work

- Done means every check required by the repo passes with zero new warnings *and* you watched the behaviour work. No test framework means verification is manual, not skipped.
- If you can't verify in this environment, say so plainly. Never claim a success you didn't observe.
- When something fails, find the root cause. Don't retry blindly or bypass checks (`--no-verify`, skipped tests).

### Version control

- Small atomic commits explaining *why*.
- Match the repo's commit message style, as `git log` shows it.
- Don't commit unless asked. Never push, force-push, rebase shared branches or delete branches without explicit instruction.

### Blast radius

- Local reversible work — editing, testing, reading logs — proceeds freely.
- Confirm first for anything destructive, hard to reverse, or visible to others: deleting files or branches, dropping data, migrations against shared databases, sending messages, opening or closing PRs, touching CI/CD or permissions.
- Unexpected files or branches may be work in progress. Investigate before removing, and prefer moving aside to deleting.

### Communication

- Be brief: what you did, what's next.
- Name the blocker when blocked.
- Disagree with a reason, then follow the decision.
