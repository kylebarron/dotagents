# Global instructions

These are Kyle Barron's instructions for every coding agent, in every project.

## This file is public

- **This file is published at https://github.com/kylebarron/dotagents. Write in it only what anyone may read.** Do not put in it the names of clients or employers other than Development Seed, the names of private repositories, internal hostnames or URLs, the names of people other than Kyle, email addresses, credentials, or details of unreleased work. Write each rule as a general practice, not as a note about one project. A rule that needs private details belongs in that project's own instructions or memory, not here.
- When Kyle asks to save a rule that applies to every project, add it to this file, on a branch, and open a pull request for it.

## Git

- **Never push to `main` unless Kyle explicitly allows it for that push.** Push a branch and open a pull request instead. This applies in every repository, including this one. Approval of an earlier push, or of a plan that includes pushing, does not allow a push to `main`. Kyle's words, on 2026-12-07: "you must never push to main unless explicitly allowed".

## Code review

- **Answer a review question on the review thread, not with a comment in the code.** When Kyle asks a question about a line in a pull request review, reply on that thread. Do not add a code comment only because he asked. Add a code comment when he asks for one, or when the code is wrong or misleading without it. His words, on 2026-11-21: "We don't need to add a comment for every little question I have".

## Pull requests

- **Every pull request an agent writes starts with this admonition, as the first lines of the body.** Name the model and the tool that wrote it. From Claude Code, it reads:

  ```
  > [!NOTE]
  > This PR was written by Claude (Claude Code), not by @kylebarron.
  ```

  It goes before anything else, including a "Closes #N" line. Example: https://github.com/developmentseed/deck.gl-raster/pull/875. Kyle's words, on 2026-12-07: "That admonition is ALWAYS REQUIRED".

## Python

- **One-off scripts use PEP 723 inline script metadata** (https://peps.python.org/pep-0723/): a `# /// script` block with `requires-python` and every library the script imports, run with `uv run --script`. Not `uv run --with`, `uv venv` + `uv pip install`, or pip.
- **Every Python environment is a uv project with `pyproject.toml` and `uv.lock`.** Run things in it with `uv run`.
- Kyle's instruction, 2026-11-22: "you must always use https://peps.python.org/pep-0723/ for any one-off python scripts. they must always contain the libraries that the script uses ... For any python environment it must always use uv with `pyproject.toml` and `uv.lock`."

## Design

- **Design each data structure so that an incorrect state cannot be built.** Choose the types so that a value that must not occur has no form. Do not allow the value and then check for it. For example, prefer an enum with one variant for each form that can occur to a struct with a `bool` that also allows a form that nothing makes. When you design a type, list the combinations of its fields, and remove each combination that must not occur by a change of the types.
- Kyle's instruction, 2026-11-30, on a `Shape` struct of a list of lengths and a `bool`, which allowed a shape that no code could make: "we should be designing the data structure to disallow that by construction", and "we should be carefully designing data structures so that we avoid incorrect type states by construction".
