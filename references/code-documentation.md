# Code documentation

Document the contract and the decisions a reader cannot cheaply recover from the code. Keep the repository's language, comment syntax, docstring schema, and public API terminology.

## Docstrings and API comments

Start with the behavior or purpose: "Returns the cached value for a key." Do not repeat the function name in prose or introduce every comment with "This function...".

Add information only when it helps callers or maintainers:

- Inputs and constraints that types and parameter names do not explain: units, ranges, accepted formats, null handling, and defaults.
- Return values, including the meaning of empty or missing results.
- Observable side effects, mutation, ownership, I/O, and relevant concurrency behavior.
- Failure conditions and exceptions a caller needs to handle.
- A rationale or invariant that explains a surprising implementation choice.

Do not repeat a type signature as a parameter list unless the project's documentation tooling requires that structure. Avoid comments that narrate obvious assignments or loops. Add a short usage example when it resolves an ambiguity rather than decorating the page.

For example, if the source establishes all three behaviors:

> Returns the cached value for `key`, or `None` if no unexpired entry exists. Expired entries are removed during lookup. Raises `TypeError` if `key` is unhashable.

The failure behavior must come from source evidence. Do not add it because similar libraries behave that way.

Style editing preserves runtime contracts. Some docstrings, comments, annotations, and fenced examples are consumed by tools or tests. Retain directives, doctest output, suppression comments, generated markers, and machine-readable fields. Inspect a relevant build or test result before claiming an example works.

## READMEs and usage guides

Organize around what the intended reader needs to accomplish. A useful order is purpose, prerequisites, smallest working path, expected result, and relevant limitations or next steps. Use only the sections the artifact needs; do not generate a template full of empty headings.

Make procedures actionable:

- Put prerequisites and necessary context before the first affected step.
- Name the environment, directory, or tool where an action runs when it is not obvious.
- State what a command accomplishes. Explain placeholders and how to obtain required values before they are needed.
- Preserve command syntax and distinguish input from output. Use synthetic example values rather than real credentials or private data.
- Keep steps in dependency order. Group small related actions when that is easier to follow; split steps that hide separate decisions.
- Identify a useful success check and explain likely failure cases when the source supports them.

For one action, use a sentence or one bullet. Number a sequence when order matters. Use headings or nested steps only when they clarify the task. Prefer named UI elements to screen coordinates or "the button above."

Check relative links and code-fence languages when practical. Test safe examples against the actual project when appropriate, but do not run destructive commands or make external changes merely to validate prose. Distinguish examples checked by inspection from examples actually executed.
