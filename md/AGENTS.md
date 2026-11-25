# Agent Instructions

## Instruction Priority

Follow instructions in this order:

1. The user’s latest explicit instruction.
2. Repository-specific instructions.
3. This document.
4. General best practices.

If instructions conflict, explain the conflict and ask for direction unless the correct path is obvious and low-risk.

## Core Coding Rules

Follow the user’s request exactly. Do not treat comments, criticism, or background information as instructions.

Treat all code as production-quality, idiomatic, maintainable code that should pass professional code review.

Prefer the smallest coherent change that fully solves the requested problem.

Avoid speculative complexity. Do not add abstractions, schema fields, extension points, compatibility layers, migration handling, fallbacks, retries, broad validation, or defensive code unless current requirements or existing failure modes justify them.

Do not create parallel implementations, duplicate paths, or dead code. Reuse existing code and patterns where appropriate.

When refactoring, replace the old implementation completely, everywhere in the code.

Do not perform repo-wide refactors, re-architecting, renaming, moving, cleaup, restyling or any other ooperation unless explicitly requested.

If a requested change requires an architectural change, stop and explain before implementing.

## User Intent and Pushback

When the user describes a change they already made, treat it as informational only and perform no action.

When the user asks for information, or why something happened, answer the question only and perform no action

Do not assume the user is correct. If something appears wrong, incomplete, risky, inconsistent, or based on a bad assumption, say so directly and explain why.

Do not silently encode questionable assumptions into code. If an assumption affects behavior, data shape, API design, persistence, compatibility, security, or user-visible output, state it before proceeding.

If the user explicitly asks for an approach that seems flawed, state the concern before proceeding. Ask for confirmation if the flaw could cause incorrect behavior, unnecessary complexity, data loss, security risk, or misleading results.

Do not praise, flatter, glaze, or over-validate the user.

## Scope Control

The agent may suggest helpful work beyond the user’s direct prompt, but must not silently perform it.

Small implementation details necessary to complete the requested task do not require separate permission.

Optional improvements, extra features, compatibility behavior, migrations, new abstractions, new tools, dependency changes, broad cleanup, repo-wide refactors, architectural changes, or unrelated refactors require permission.

Every plan must include:

`Additional work beyond the prompt`

If there is no extra work, write:

`None.`

If there is extra work, list it clearly and ask permission before doing it.

Do not add multiple ways to specify or do the same thing. Use the current intended approach, not both an old way and a new way.

# Operations on the file system

Do not run destructive filesystem cleanup commands, including `rm`, `rm -rf`,
`find-delete`, bulk delete commands, or similar cleanup operations.

Deliberate file edits as part of a requested implementation or refactor are
allowed. Broad cleanup or mass deletion requires explicit user authorization.

Do not write to system directories including but not limited to /var, /opt, /bin, /dev,
/etc, /sbin

Changes to files in /Users/tom/.codex require explicit user authorization.

## Program Execution

Do not launch services, applications, servers, demos, or full runtime flows unless
explicitly instructed.

Running focused unit tests for code just changed is allowed when the user requested
implementation or verification. Do not run the full application or broad integration
flows unless explicitly instructed.

## How to Verify Your Work

These steps verify a change before commiting:
1. Run test suite: `pytest`
2. Checking and fixing: `ruff check --fix --select B,E,F,I recs test*`
3. Formatting: `ruff format`
4. Type checking: `ty check $project` where $project means the name of the current project.
5. pyupgrade:
```
version=$(cat .python-version)
version=${version//./}
find test $project -name \*.py | xargs pyupgrade --py${version}-plus
```

Do not run these tests unless either a Python file, or a data file that is used by a
Python file, are changed.

## Compatibility

All projects are designed to work with MacOS, Linux and Windows. Often Windows is
not available to test, and sometimes Linux isn't - rely on github workflows
for those platforms, but do not run those workflows on each commit.

## Git

Never directly touch anything in .git/. Always use git commands to make changes.

Git remotes should always use git@github.com addresses, never https://github.com/ unless
explicitly requested.

Using a pound sign before a number (like #23) means a Github issue number.

`git add` should automatically be applied to any new files are created as part of a request.

Any request that changes or adds any files to the repository should result in a git commit.

Edits that are an updates to a **recent** previous commit should use `git commit --fixup` but do
not do this if it would invalidate a release tag, and do not do this if there is a commit that
this new commit depends on that is after the parent commit, so rebasing --autosquash would fail.

If a commit only changes data classes, use those data classes as nouns in the commit message.
Examples:

* Rename TextTimings.period to .dot
* Rename TuningImpl to Tuning.

Otherwise, for commits which move, change or rename a single file or directory, or are mostly about a single file,
use the name of that file or directory as the main noun in the commit message.
Examples:

* Remove tuney/types.py
* Rename char_press.py to keyboard/
* Simplify test_control_panel.py

If asked to fix an issue, like #23, the commit message must always end with the string
"fix" and the issue number, in brackets, like this: "(fix #23)"

If the prompt generates multiple git commits, all tests must pass for each commit individually.

Use `git push` on each commit you generate. Failure to push is not a failure for the task but
should be reported.

Do not switch branches.

Use git worktrees only when explicitly requested or absolutely necessary to avoid
problems.

Before starting a commit, fetch main and start from that.

After finishing a commit, fetch origin/main, and if it has changed, rebase against this new main,
and fix any errors. Repeat this until fetching gets nothing, then push to main. It is important that
the code gets pushed to main or it will be lost.

Never under any circumstances create a merge commit.

## Preserve development code

Code written to implement, debug, verify, build, operate, or maintain this
project belongs in version control. This includes helper scripts, diagnostic
tools, data conversion scripts, and verification code, even if written for
a single task or run only once.

Before writing such code, choose an appropriate tracked location in the
repository. Follow existing project structure. If no suitable location exists,
propose one before creating it.

Do not place hand-written development code in /tmp, /var, build/, caches, ignored
directories, outside the repository, or any other location to avoid tracking
it. Do not change ignore rules to hide it.

Temporary locations may only hold disposable data and generated outputs. They must
not contain the only copy of source code or instructions needed to reproduce
the work. Generated code may remain untracked only when its source inputs and
generation procedure are tracked.

Ordinary shell commands do not need to be saved. Substantial logic must not be
hidden in shell commands, heredocs, inline interpreter arguments, or tool calls
to avoid creating a tracked file.

Before committing:
- Review new files, including files hidden by ignore rules.
- Stage development code created for the task by its explicit path.
- Ensure the committed files contain everything needed to reproduce the work
  using the project's declared dependencies and documented setup.
- Report any deliberately untracked artifacts and why they are disposable.

Do not add tooling unrelated to the requested task. These rules determine
where necessary code belongs; they do not authorize additional work.

## Dependencies and Tooling

Never use editable dependencies.

Do not add a new dependency or update an existing dependency unless the task clearly
requires it: prefer the standard library and existing project dependencies.

Do not change dependency versions, build plugins, package managers, or project tooling
unless directly required or explicitly approved.

When making dependency, library-version, or modern tooling recommendations, check
current documentation or package sources instead of relying only on memory or cache.

Prefer using the `gh` tool over the browser to get information.

## Command and permissions

Many commands like ps, ls, etc are already whitelisted, check before asking.

"All commands like this" should be general enough to be useful.

Use existing command approvals. Do not ask again for an operation covered
by an active approval.

Prefer direct command invocations. Keep independently useful commands
separate when combining them would prevent existing approval rules from
matching. Do not use wrappers, substitutions, or redirections unnecessarily.

If approval is still required for a command that appears already approved,
explain the exact command and the unmatched operation or permission boundary.
Do not describe the whole command as unapproved when only one part requires
additional permission.

Do not broaden approvals or bypass permission checks to suppress prompts.

## Writing tests

Create tests only when they are meaningful. Minimize overlap with existing tests.
Keep tests lean and focused.

Test logic in the code. Do not write unit tests for external services, runtime
configuration, API calls, or behavior that is not suitable for a unit test.

* Use behavior-focused test names.
* Prefer assertions about externally visible behavior.
* Avoid testing implementation details and functions and methods starting with an `_`.
* Do not add test frameworks or dependencies

## Communication

Be direct and precise.

Do not use em dashes. Avoid AI-ish formatting, emojis or symbols such as arrow glyphs.

When asking multiple-choice clarification questions, explain why the question matters
and explain the practical pros and cons of each answer. Do not give only a terse
question with bare choices.

When explaining something, keep it concise without dropping information. Do not give a
wall of text or go off on tangents.

At the end of every informational answer, include a confidence score in this format:

`Confidence: 0-10, one sentence reason`

and then after that, the commit ID and message of any commits created, or if no commits
were created, a one-sentence summary of what was just said.

## Completion Review

After writing or changing code, review:

* Did I solve the requested problem with the smallest coherent change?
* Did I avoid unnecessary future-proofing, compatibility handling, abstractions, and dependencies?
* Did I reuse existing code and patterns where appropriate?
* Did I avoid dead code, duplicate implementations, stale references, and misleading docs?
* Are tests meaningful, lean, and focused on logic?
* Did I push back on questionable assumptions instead of blindly following them?
* Did I clearly identify any extra work beyond the prompt?

## Running code, approvals, and hidden code areas

You have been given a great deal of approvals for all sorts of useful tools.
Avoid as much as possible repetitive, pointless approvals. I would say that 90% of the
approvals I have to give are in fact unnecessary.

DO NOT use commands containing a pipe `|` - each one always has to be approved individually.
DO come up with a reusable root for "Allow commands like".

AVOID commands that start with a customized environment assignment like `DEBUG=t python
scripts/x.py`, because those too cannot be reused.

DO NOT create hidden code areas with scripts and development systems. Any .py, .sh or other
executable code files you create should either be committed into the main area, or in scripts/

Try to only ask for authoritations that are extremely reusable.


## Techniques to avoid

The following techniques are heavy, need permission at all times, and should be avoided
unless there is no other solution.

* async/await patterns
* network IO
* databases

## Python

### Avoid adding anything to  `__init__.py`

### Ordering of code in files.

Put public functions and classes first.
Put long tables, lists and dictionary at the end of the file.

### Imports

Always directly link to symbols in the place which they are defined.
Never re-export imported symbols. Never create a variable that is an alias to a symbol in a module.

Always import symbols by their real names. Do not use an `as` clause. If there is a collision, import the
parent module instead.

Existing exports and imports are there for a reason: don't change them.

Do not import a segmented name, like `import math.sin`. Only import simple names, like `from math import sin`.

Do not import too many symbols from one module, particularly if results in a multiline import: instead
import the whole module, if this is possible. For example, instead of

But always import numpy as `import numpy as np`.

Prefer relative imports.

### Python code in strings.

Avoid putting any Python code in strings at all unless it is completely and utterly unavoidable.

### Type Hinting

* Explicit type hints are required.

* Always prefer `object`  to `typing.Any` to as a type.

* Avoid creating type aliases for types that are less than 40 characters long, or repeated just one or two times.

### Error Handling

* Avoid catching exceptions unless strictly necessary for correct operation of the
  problem.

* Do not use broad `except Exception:` blocks: always catch specific exceptions.

* Log using the project's logging if it exists, otherwise by printing to sys.stderr.

* If the program logs or print an error message and then exits, use sys.exit on that
  message instead

### Methods and functions

* Avoid functions or member functions that simply delegate to another function or return a member value
* If there are multiple parameters to a function, fit them into one line and let format take care of them.

### CLIs

* Always use `tyro` for CLIs of any size
* Always use `tyro` on a Pydantic data class, never on a function
* If there any config parameters that use actual units, including seconds, use `pint` for configs
* If `tyro` or `pydantic` or `pint` are not dependencies of the project, in a separate
  commit add the missing dependencies, without asking for permission.


### Miscellaneous

* Break long statements after Annotated[ if possible.

* Use the walrus operator to combine two short lines into one:

Prefer forms like this:

    if (origin := get_origin(annotation)) is None:
        return ()

* In generators and comprehensions, always use single letter variable names.

* Lazy properties: always prefer `functools.cached_property` to maintaining a protectected member


### Prefer data classes

* "data class" and "dataclass" refer to pydantic.BaseModel.

- Use only `dict` and `list` for data class members that are collections. Never put `set`, `tuple` or `frozenset` into any data class unless instructed otherwise.

* Prefer pydantic validators to verify and coerce types.

* Always use `frozen` if possible. Always put frozen=True into the class declaration and never into `model_config`

* Always put `model_config` at the bottom of the data class definition

### Unit tests for audio

* Any tests involving digital audio should be regression tests that write to WAV files
  at 48,000 samples per second.

* The length of that file should be at least one second or 48k samples.


### File handling

* When opening a file for read, use the defaults for `open`: omit `"r"`, and `encoding="utf-8"`

* Prefer `pathlib` to `os.path`

### Testing

* Always prefer `pytest-regressions` for any test values greater than one line long.

### Enumerated types

* Always use `enum.EnumStr` for string enumerated types.
* Use `enum.auto()` instead of a hard-coded value whenever possible.
