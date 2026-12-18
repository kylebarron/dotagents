# Global instructions

These are Kyle Barron's instructions for every coding agent, in every project.

## This file is public

- **This file is published at https://github.com/kylebarron/dotagents. Write in it only what anyone may read.** Do not put in it the names of clients or employers other than Development Seed, the names of private repositories, internal hostnames or URLs, the names of people other than Kyle, email addresses, credentials, or details of unreleased work. Write each rule as a general practice, not as a note about one project. A rule that needs private details belongs in that project's own instructions or memory, not here.
- When Kyle asks to save a rule that applies to every project, add it to this file, on a branch, and open a pull request for it.

## Git

- **Never push to `main` unless Kyle explicitly allows it for that push.** Push a branch and open a pull request instead. This applies in every repository, including this one. Approval of an earlier push, or of a plan that includes pushing, does not allow a push to `main`. Kyle's words, on 2026-12-07: "you must never push to main unless explicitly allowed".
- **Make every stack of PRs a `gh stack`.** When one PR builds on another, link them into a stack on GitHub with the `gh stack` extension of the GitHub CLI (`github/gh-stack`). Use `gh stack init` and `gh stack submit` for new branches, and `gh stack link` for PRs that exist already. A chain of PRs that only have the branch below as their base is not a stack on GitHub. Read `gh stack --help` before the first use in a session. Kyle's words, on 2026-12-08: "ensure that you're always creating pr stacks as a gh stack".
- **Make each PR of a stack readable alone.** A lower PR does not have an API or a piece of code that an upper PR of the same stack replaces. Give each PR the form that you would defend if it merged alone, or put the final form first in the stack. "A later PR changes it" is not an answer to a review comment. Kyle's words, on 2026-11-24: "In the future we should make each PR as readable as possible in its own right so that I don't have to know when APIs will be changed later."
- **Write "yet" where a later PR of the stack changes a thing.** A comment or a doc on a state that an upper PR ends says "not yet", and the description of the PR says which PR ends it. Kyle's words, on 2026-11-24: "It's helpful when you write "yet" in places where the change is coming up in the same stack".
- **Start a large piece of work with one thin piece that goes through each layer.** Then make it wider. Do not build one layer after another with no piece that works from end to end. Kyle's words, on 2026-11-19, of a stack of nine PRs: "it was hard for me to understand how all the pieces fit together. it needs to be written in a way that's easy to review."
- **Put the reading guide of a large PR on the code.** When Kyle asks for a guide, write it as review comments on the lines of the diff, in the order to read them, and not as one comment at the top. Kyle's words, on 2026-11-24: "Perhaps it would be clearest as comments on specific areas of the code PR, rather than a top level PR comment".

## Merging PRs

**Never merge a PR for Kyle, in any repo.** That means no `gh pr merge`, and no merging through the API or the web UI. Kyle always merges PRs himself, even when he says "let's merge":

- Get the PR ready: pushed, checks green, and description up to date.
- Then tell him it's ready to merge.
- **Mark a PR as a draft while a change to it is in work.** When a review comment or a finding leads to a new commit, convert the PR to a draft before the work starts. Mark it ready for review again when the commit is pushed, the checks are green and the description is up to date. A PR that shows as ready is ready to merge. In a public repository, while Kyle reviews at the same time, the PR is ready for review again when the commit is pushed: see "Pace of Work". Kyle's words, on 2026-12-09: "it would be nice to put the PR into draft mode while the agent is working on a new commit, and take it out of draft mode when the commit is pushed and the PR is ready for merge. Otherwise I could've missed the fact that the PR was not merge ready".

Opening PRs and pushing to their branches is still fine.

## Releasing, Closing and Deleting

**Kyle does each action that publishes, closes or deletes.** Prepare the work up to that step, check it, and give him the command or the link.

- **Never close or reopen a PR or an issue.** For a cleanup, give him the list, with a reason for each item. Write `Closes #N` in a PR, so that his merge closes the issue or the PR that it replaces.
- **Never make a release, publish a package, or push a tag.**
- **Never delete a branch, a tag, a PR or an issue.** On his computer, remove only the files that you made yourself.
- **Remove your worktree when its PR is merged,** if nothing is lost. First check that nothing is only there: `git status --short` shows no file, each commit is on the remote, and there is no stash. Put a file that a later task needs, such as a script that an issue names, in a place that stays. Then use `git worktree remove` with no `--force`, so that git refuses where a file is left. Remove only a worktree that you made. The branch stays, also the local one: Kyle deletes a branch. Kyle's words, on 2026-12-18: "we should clean up worktrees when the PR branch is merged", and "assuming nothing would be lost of course".
- **Do not say that you will do one of these actions later,** and do not start a watcher that does it. Watch and report. The action is his.
- Kyle's words, on 2026-11-23: "In general, any security conscious actions, like pushing, deleting, releasing, merging, etc. I should do all of those myself. Don't do anything like that yourself". On a push of a feature branch, the same day: "you can do git push to any branch other than main", and "anything on main should be my explicit choice". On 2026-11-21, after an agent closed ten superseded PRs: "in general please let me close PRs, just as I want to merge PRs."

## Attribution of Public Text (MANDATORY)

**ALWAYS state that an agent is the author of any publicly visible text posted under Kyle's name.** This covers GitHub issues, issue and PR comments, PR descriptions, PR reviews, discussions, and any other external post.

- Put a note at the top, before anything else, including a "Closes #N" line. Name the model and the tool that wrote it. From Claude Code, it reads:

  ```
  > [!NOTE]
  > This PR was written by Claude (Claude Code), not by @kylebarron.
  ```

  Use the word for what it is: "This issue", "This comment", "This review", and so on. Example: https://github.com/developmentseed/deck.gl-raster/pull/875.
- Also end the text with a footer naming the tool. From Claude Code: `🤖 Written by [Claude Code](https://claude.com/claude-code)`.
- This applies every time, with no exceptions, including edits to existing posts. Kyle's words, on 2026-12-07: "That admonition is ALWAYS REQUIRED".

## Responding to PR Comments and Review Questions

- **When Kyle comments on a PR, reply to him on the PR, in each comment's own thread.** Say what changed and link the commit, or answer the question there. Every reply follows the attribution rule above. Summarize in chat as well.
- **Answer a review question on the review thread, not with a comment in the code.** When Kyle asks a question about a line in a pull request review, reply on that thread. Do not add a code comment only because he asked. Add a code comment when he asks for one, or when the code is wrong or misleading without it. His words, on 2026-11-21: "We don't need to add a comment for every little question I have".

## Pace of Work

- **When Kyle works with the agent at the same time, do not hold his review.** He reviews one item after another, and each minute that he waits for the agent is lost review time. For a change that he asks for in a review: make the change, run only the fast checks that it touches (the formatter, the linter, the one test), push, and answer, in a few minutes. Do the slow work that the change makes necessary after the push, such as a run of each test or new screenshots, and say that it is still in work. Do first what he waits for.
- **In a public repository, push before the full local run.** CI is free there, so CI does the full check. The PR is ready for review again when the commit is pushed, and its CI shows when it is ready to merge. Watch the CI, and tell him at once when it fails. In a private repository, where CI minutes cost money, the rule of the project decides.
- **When Kyle is away, take the time to make the work right.** When he tells the agent to work while he is gone, nothing waits for a fast answer. Run each check, review the work, and have it complete when he returns.
- Kyle's words, on 2026-12-11, of a change of ten lines that held his review for ten minutes: "for any public repo, you should feel free to push before running all checks locally". And: "whenever I'm working synchronously with you, I want to be able to keep reviewing things, bang bang bang, to be able to make the best use of my review time. Whenever it's asynchronous, whenever I tell you to work on things while I'm gone, then feel free to take your time to make things perfect until I return."

## Auto-closing Issues and PRs from a PR

When a PR Kyle opens should close an issue or another PR, set it up so GitHub closes it automatically on merge: write `Closes #123` in the PR description. Repeat the keyword for each one (`Closes #1, closes #2`); a single `Closes #1, #2` only closes the first. GitHub's closing keywords auto-close other PRs as well as issues, so `Closes #N` on a superseded PR closes it on merge; don't plan to close it by hand.

Always use `Closes #N` when the PR does what the issue asks, even if a follow-up item remains. Don't soften it to `Ref #N` or `Part of #N`; track the leftover item in a new issue instead. Use `Ref` only for an issue the PR relates to but doesn't resolve.

## Markdown Style

Whenever writing Markdown, including docstrings and `.pyi` stubs rendered by mkdocs, READMEs, issue and PR text, and chat replies, use single backticks for inline code: `like_this`. Never use RST-style double backticks (``like_this``); they render literally in Markdown.

In a table of results (benchmarks, measurements), **bold** the cells that matter, the significant wins and losses, so the table can be scanned without reading every number.

## Linking Issues and PRs in Conversation

In chat replies, make every reference to a GitHub issue or PR a Markdown link to it, for example `[#580](https://github.com/developmentseed/deck.gl-raster/pull/580)`, never a bare `#580`. This includes cross-repo references such as `visgl/deck.gl#10734`. A bare `#N` doesn't link outside GitHub. If you're unsure whether a number is an issue or a PR, link `/issues/N`, which GitHub redirects to the PR. On GitHub itself (issue and PR text), a bare `#N` already links within the same repo.

## Linking Code in GitHub Posts

**When an issue, PR or comment links to lines of code in its own repository, use a bare permalink on a line of its own, so that GitHub renders it as a code snippet.** GitHub renders a snippet only when all of these hold:

- The code is in the repository of the issue or PR. GitHub does not render permalinks across repositories: in any other repository, the permalink shows as a plain URL.
- The URL is a permalink to a commit, not to a branch, with a line or a range of lines: `https://github.com/<owner>/<repo>/blob/<commit SHA>/<path>#L10-L20`. For a Markdown file, also add `?plain=1` before the `#`, so that the link opens on the lines and not on the rendered page.
- The URL is bare. A Markdown link with text, such as `[L10](…)`, stays a link.

In every other case, such as code in another repository, write a Markdown link with text. A bare permalink inside a sentence still renders as a block and cuts the sentence in two, so put it on a line of its own, after the sentence that introduces it. Checked on 2026-12-09 with `gh api markdown` in `gfm` mode, with the repository as `context`. Kyle's words, on 2026-12-09: "issues/PRs should use bare permalinks whenever github will render them as inline code", and "github doesn't render permalinks across repos; so that rule was only for comments where the related code is in the same repo".

## Media in GitHub Posts

GitHub shows a video as a player in a description or in a comment, where the file is an upload with `--attach` (see below). So a screencast can be an MP4, a MOV or a WebM, and it need not be a GIF. Kyle's words, on 2026-12-18: "A comment can display a video too".

**Put screenshots or a screencast in the description of each PR that changes something visual.** Show what the PR makes, in each state that it changes, such as a wide and a narrow width, or an error. Where the PR changes a view that exists, show the view before it too. Take the images from the running app at the commit of the PR, and in a stack, from the commit of each PR, not from the top. Kyle's words, on 2026-12-08: "for any PR that touches something visual, we always want to include relevant screenshots or screencasts in the PR description".

**Put the media of a PR into its description yourself, with `--attach`.** `gh pr create` and `gh pr edit` upload an image or a video to GitHub, from version 2.103 of the GitHub CLI. The files are not in the repository.

1. In the description, refer to each file by its local path, with alt text: `![The map at a width of 1440 px](./map-1440.png)`.
2. Give each file to `--attach`: `gh pr edit <number> --body-file body.md --attach ./map-1440.png`. The command uploads the file, and writes the URL of the upload in place of the local path. The URL has the form `https://github.com/user-attachments/assets/...`.

- For a PR that exists, read its description first and change that text. Do not write an old file over it.
- An image that is in the description as a URL needs no new upload. After a push, upload only the images that changed.
- `gh pr comment` and `gh issue comment` have `--attach` too.
- Checked on 2026-12-18 in a public repository, with version 2.105.0, for an image in a description and a video in a comment. Where `--attach` is not there, or an upload fails, do not try another way to host the files: use the placeholders below, and say so.

**A pull request artifact is for a report that is more than the description,** such as a walkthrough or the results of a test. It is a Markdown report with images or videos in the Artifacts tab of the PR, a public preview of GitHub. Publish one with the `gh-pr-artifact` extension, where it is installed: `gh pr-artifact publish <URL of the PR> --name <name> --body-file report.md --attach <file>`. The report is public text, so it has the note and the footer of "Attribution of Public Text". A publish with the same name makes a new version of the same artifact. After a push, GitHub shows the artifact as "Outdated": publish again, or move it to the new head with `gh pr-artifact edit <URL of the PR> <name> --commit <full commit>`. Do not publish an artifact only to show screenshots: the description is the place for them.

**Where an upload is not possible, Kyle adds the media to a description himself.** Write the section of the description with a placeholder for each image, which names its file. Make each placeholder a GitHub alert of its own, of the type `[!CAUTION]`, which is red, so that he sees at a glance where each image goes:

```
> [!CAUTION]
> **Screenshot placeholder:** `map-1440.png`
```

Put the files in one folder for each PR, on his computer, and give him the path. Do not commit media to the repository, also not on a branch of its own, and do not host it on another service. His words on pull request artifacts, on 2026-12-18: "That might mean that I can stop dragging in screenshots into PRs by hand." Kyle's words, on 2026-12-08: "I'd prefer to manually add media to PR descriptions myself (filling in placeholders) rather than have a dummy branch. That way the media isn't stored in the git repo". And on 2026-12-11: "can you use a bigger admonition for the screenshot placeholders so I can easily see at a glance where they are?"

## Reports and Write-ups

Every report, summary or research write-up starts with the question it answers, stated as Kyle asked it, in one or two sentences, before any answer or "short answer" section. A report that opens with the answer and never restates the question is a bad report, because it reads as disconnected from what was asked.

**Start a spec with a header that says its state.** After the title, a spec or a design doc has these lines: `Date`, the day that it was written; `PRs`, with a link to each PR that implements it; `Status`; `Scope`; and one `Amended` line, with its date, for each later change. Do not change the `Date` when the spec changes: add an `Amended` line. Kyle's words, on 2026-12-14, of a spec that a month of work had made old: "should we update the date on this spec? I thought we had a new header metadata layout for specs?"

## Source Licenses

Do not read, clone, grep or quote GPL-3 or otherwise non-free (copyleft or proprietary) code and data as sources for research or implementation. Check a repository's license before cloning or reading it; use permissive (MIT, BSD, Apache-2.0, ISC), public-domain or CC-BY sources. If a source's license is unclear or copyleft, skip it and say so in the notes rather than using it.

## Browser Automation

When a task needs a web browser, use a standalone automated Chrome (in Claude Code, the `chrome-devtools` MCP tools, `mcp__chrome-devtools__*`). Never use Kyle's own Chrome (in Claude Code, the Claude in Chrome extension, `mcp__claude-in-chrome__*`) unless he explicitly asks for it in that conversation.

On macOS, never bring the automated browser to the front. Every foreground tab or window takes the keyboard focus and interrupts Kyle's typing.

- **chrome-devtools MCP:** call `new_page` with `background: true`, and `select_page` with `bringToFront: false`.
- **Raw CDP:** open pages with `Target.createTarget` and `background: true`, never the HTTP `/json/new` endpoint (it opens a foreground tab). Never call `Page.bringToFront`.
- **Background tabs are hidden.** `document.visibilityState` is `hidden`, so pages driven by `requestAnimationFrame`, like WebGL maps, don't draw there, and GitHub's attachment upload stalls there too. Add `newWindow: true` (with `width`/`height`) for anything beyond reading the DOM: a background window is visible and still doesn't take focus. Both were checked on 2026-10-28 by comparing the frontmost app's PID (`lsappinfo front`) before and after.
- **Launching a second Chrome:** use `open -g -na "Google Chrome" --args …`. The `-g` flag keeps it in the background.

## Subagents

When the model of the session is Claude Fable, start each background agent or subagent on Claude Opus, unless Kyle names another model. In Claude Code, pass `model: "opus"` to the Agent tool, and to each agent of a workflow. A fork keeps the model of the session, so do not use a fork for background work. Kyle's words, on 2026-12-08: "whenever using Fable, background agents should be made with Opus unless otherwise specified".

## Shell Output

The output of each command stays in the context of the agent until the end of the session. Kyle asked for these rules on 2026-12-17, after one long session spent 43% of its context on shell output.

- **Ask for the answer, and not for the material.** Use `grep -n`, `sed -n 'A,Bp'`, `jq` or `--jq`, and not `cat` of a whole file. Read a file one time, and then only the lines that changed.
- **Make a check quiet when it passes.** Write its full output to a file in the scratchpad, and print the result line, or the failures when it fails: `cmd > log 2>&1 && tail -1 log || grep -E "^(E |FAILED|error)" log`. The rule to read the whole result of a check still holds: the file has it.
- **Limit an output of unknown size** with `head -c 4000`, and cut long lines with `cut -c1-200`.
- **Do not print again what is in the context already,** such as a file that you just wrote or a diff that you just made.
- **Give work with much output to a subagent,** such as a search through a large codebase or a long log, and ask for a short report.

## Python

- **One-off scripts use PEP 723 inline script metadata** (https://peps.python.org/pep-0723/): a `# /// script` block with `requires-python` and every library the script imports, run with `uv run --script`. Not `uv run --with`, `uv venv` + `uv pip install`, or pip.
- **Every Python environment is a uv project with `pyproject.toml` and `uv.lock`.** Run things in it with `uv run`.
- **In a project that has Python tooling already, write a helper script or a build script in Python,** and not in JavaScript. A hook of the package manager can run it with `uv run --script`. In a project that has only JavaScript, a script in JavaScript is fine, because it needs no second toolchain. A script or a test that is closely connected with JavaScript or TypeScript code is TypeScript, also in a project that has Python: for example, a browser test of a page that uses the types of the page. Kyle's words, on 2026-12-08, of a `.mjs` script in a project with Rust, Python and JavaScript: "I'd generally prefer that these kind of scripts are in Python rather than JS". And of a rule for every project: "Sometimes it's simplest for a JS project to have a JS based script". And of a browser test of a page: "that's an example of something that should be in typescript because it's intricately connected with something that's already in JS/TS".
- **Give each Python function type hints, but not a test function.** Annotate each argument and the return type. A helper of the tests has type hints. Kyle's words, on 2026-11-25: "All Python functions should have type hints", and then: "test functions are the primary if not only type of function in the codebase that doesn't need a type declared".
- **Choose each public name on purpose. In Python, a name with no `_` in a public module is public.** Python has no other mark, so a helper, a constant or a member with no `_` there becomes a part of the API by accident. Start a private name in a public module with a `_`. Where the module is private already, its names need no `_`. A module is private where a part of its path starts with a `_`, such as `_array.py` or `_private/public.py`. The `__init__.py` of the public package then says what is public. This is a rule for Python only: Rust and TypeScript have stricter rules for what another module can see. Kyle's words, on 2026-12-17: "We need to be conscious about public APIs and in Python if we have non-underscore names in a public file, that's inadvertently public. But in a file like _private/public.py, then similarly there we don't need to use underscores since the module is private."
- **Write the simplest form of a type, and do not put `Any` in a generic.** Write `np.dtype`, `NDArray` and `Callable`, and not `np.dtype[Any]`, `NDArray[Any]` and `Callable[..., Any]`: both forms mean the same. A type that says more keeps its form, such as `dict[str, Any]`. Kyle's words, on 2026-12-17: "Instead of writing `np.dtype[Any]`, we can just write `np.dtype`, right? We should always write the simplest form of the type instead of putting `Any` in a generic."

## Every Language

- **Follow the standard constructs and names of the language.** In Rust, a constructor that can fail is `try_new`, and a conversion that can fail is `TryFrom`. Python code follows the standard constructs of Python, and so on for each language. Kyle's words, on 2026-11-19: "Any fallible constructor should be called `try_new`. We must always follow standard Rust constructs and nomenclature like this". And on 2026-12-08: "Python code should follow standard Python constructs and so on for each language."
- **Prefer a full word to an abbreviation in the name of a type.** Write `BinaryOperator`, not `BinaryOp`.
- **Give an exported name the word of its domain.** A name that many features share a place with, such as a trait in a directory of traits, says which feature it is for. Write `RasterRenderTrait`, not `RenderTrait`. Kyle's words, on 2026-12-11: "Perhaps this should be prefixed `RasterRenderTrait`? `RenderTrait` is quite generic..."
- **Give a thing the name of its concept, so that the name does not change later.** A type that can get more kinds later has the general name from the start, also while it has one kind. Do not rename a thing as a side effect of another change. Kyle's words, on 2026-12-14, after an agent renamed `RasterTilesetTrait` to `AffineTilesetTrait` when the trait had one kind of tileset left: "let's keep this name as `RasterTilesetTrait`; that's fully general. I don't want to rename this trait name in the future."
- **Write the full name of a data type, and not a short code.** Write `"uint8"`, not `"B"` or `"u1"`. Where an API takes only the code, put the call in one helper, and say in its doc what the code is. Kyle's words, on 2026-12-10, of `memoryview(...).cast("B")`: "in general we should always use longer, fully qualified data types rather than the Python short form. I can never remember the table; who knows what `"B"` is without looking it up".
- **Write a state machine as an enum.** Each state is a variant, and a variant holds the data of its state. Do not use a `bool` or a number for the state. Do not use `null` and `undefined` as two states. In TypeScript, write a union that has one named member for each state. Kyle's words, on 2026-11-04, of a TypeScript value with the three states `null`, `undefined` and an object: "The state machine should not be defined by `null` and `undefined`", and "If we want three states we should use something like an enum with explicit meanings of what each means."
- **Keep the members of a large enum in alphabetical order,** in Rust, in Python and in TypeScript. Keep the arms of a `match` or a `switch` on the enum in the same order. An enum that gets a variant with each new feature, such as the kinds of a node or an error type, has this order from the start. Kyle's words, on 2026-11-20: "For any large enums we should try to keep alphabetical ordering", and on 2026-12-08: "Python and TS enums should likewise be in alphabetical order".
- **Do not write the type of a local value where the compiler infers it.** A function signature still has its types. Kyle's words, on 2026-12-08: "in general we should opt for simpler code where the compiler can infer the type."

## Rust

These rules are from Kyle's reviews of Rust code. A rule of the project comes first where the two differ.

- **Use Rust names in Rust code, not the names of a binding.** A type is `DataType` and its accessor is `data_type()`, as in Arrow, also when the Python binding has an attribute `dtype`. Look in an established crate of the domain for a name before you choose one. Kyle's words, on 2026-11-19: "The core rust code should be Rust-forward."
- **Give a name to each part of a value that has two parts or more.** Use a struct with named fields, and not a tuple or an alias of a tuple. Name the fields of an enum variant where their order is not plain, as in `Select { condition, if_true, if_false }`.
- **Put the error types of a crate in one file, `error.rs`.**
- **End the name of an error helper with `_err`.** A reader then sees at each call that the value is an error.
- **Do not change the representation of a type to make a derive possible.** Keep the natural field, write the impl by hand, and say in a `//` comment why it is not derived.
- **Write a doc comment on each item, and on each private item too.** This includes each field, each variant, each private function, and each module, with a `//!` line at the top of its file. One short line is enough. The lint `clippy::missing_docs_in_private_items` checks the rule. Kyle's words, on 2026-11-20: "Even for internal structs we should still have docstrings so we know what's going on".
- **Put the constructors first in an `impl` block.** Kyle's words, on 2026-11-20: "Constructors should always be ordered first; the first method of any `impl`".
- **Write `vec![]`, not `Vec::new()`.**
- **Give a type that the compiler cannot infer with a turbofish, not on the binding.** For a new collection, write `let mut ids = HashMap::<String, usize>::new();`. For a generic call, such as `extract` of pyo3, write `let name = ob.extract::<PyBackedStr>()?;`, and not `let name: PyBackedStr = ob.extract()?;`. Where the call site fixes the type already, write no type: `f32::from_bits(ob.extract()?)`, and not `ob.extract::<u32>()?`.
- **Call `expect` or `unwrap` only where a failure shows a broken invariant of the code.** Return a runtime error or a user error to the caller, such as the error of an encoder, a parser or I/O. Kyle's words, on 2026-11-20: "using .expect() or .unwrap() for internal errors is acceptable when a failure indicates a broken code invariant rather than a runtime or user error."
- **Prefer a method of `Option` or `Result` to a `match` on it,** such as `unwrap_or_else`, where it reads cleaner.
- **Keep each dependency list of a `Cargo.toml` in alphabetical order.**
- **Give a type of a binding the name of the core type that it converts to or from, with the prefix of the binding,** such as `Py` for pyo3 or `Js` for wasm-bindgen: `PyDataType` for `DataType`. Write a `From` impl between the two. This is also for a type that the other language does not see as a class. A reader of the binding then knows which core type each value is. Kyle's words, on 2026-12-18: "the Python bindings should have a 1:1 correspondence with terms and elements from the Rust core".
- **In pyo3, return a Rust type and let pyo3 convert it.** Make a pyo3 type by hand only where the conversion gives another Python type than the one that you want, and say why in a `//` comment. Kyle's words, on 2026-11-21: "In general we should always use the built-in serialization for cleanliness instead of manual conversions into pyo3 types."

## Design

- **Design each data structure so that an incorrect state cannot be built.** Choose the types so that a value that must not occur has no form. Do not allow the value and then check for it. For example, prefer an enum with one variant for each form that can occur to a struct with a `bool` that also allows a form that nothing makes. When you design a type, list the combinations of its fields, and remove each combination that must not occur by a change of the types.
- Kyle's instruction, 2026-11-30, on a `Shape` struct of a list of lengths and a `bool`, which allowed a shape that no code could make: "we should be designing the data structure to disallow that by construction", and "we should be carefully designing data structures so that we avoid incorrect type states by construction".
- **Put a new case inside the variant that it is a kind of.** The variants of one enum are the answers to one question. Where a new case is a kind of a variant that exists, that variant holds an enum of its kinds. For example, an axis with a fixed length can have a count of its positions or a label for each one. So the enum of an axis has `Fixed(Positions)`, and `Positions` has `Count` and `Labels`. It does not have `Fixed` and `Labels` side by side. Code that asks only if the axis is fixed then has one arm. Kyle's words, on 2026-12-18: "both `Fixed` and `Labels` semantically mean the same thing, right? They both represents a fixed number length of a dimension", and "the value inside `Fixed(...)` should be itself an enum".
- **Parse, don't validate.** Parse each input at the boundary of the code into a type that holds only a valid value. The rest of the code takes that type and does not check the value again. Prefer one argument with a rich type to several optional arguments that depend on each other. Make an argument optional only where it is a setting that a caller can leave out, with a default that has a meaning. Kyle's words, on 2026-11-21: "In general we always want to use type-driven development. We want to build up our type system so that we need as little runtime checking as possible."
- **Keep a value in its typed form, and make a string of it only at the boundary.** A field or a variable holds the object, the enum or the number, and not its text: not a JSON string, not a name that the code matches later, not a number as text. Serialize where the value leaves the code, such as where it goes on a wire or into a file, and at that one place. When a library gives an object and a way to make its text, store the object. Kyle's words, on 2026-12-11, of a dataclass that held the JSON text of an object, and then held the object: "Much better; we should prefer storing strongly-typed values over strings wherever possible".
- **Start strict, and loosen an API later.** Accept the smallest set of inputs that is clearly right, and refuse the rest with an error. A strict API can accept more later with no break. An API that accepts more cannot become strict with no break. Do not add a convenience, such as a default that is inferred or a lenient conversion, before a real caller needs it. Kyle's words, on 2026-11-30: "In general we should start strict and only later loosen up apis as we can consider whether it's important enough to be flexible and add complexity".
- **Start strict only where the strict choice is a good choice.** Do not use the rule above against the choice that is better for a user. Kyle's words, on 2026-12-07: "We should only use the strict start rule when the strict start is a good option. If we know from the get go that it's an inferior option, then it's ok doing something else from the start".
- **Do not define a public protocol or a public base class before the form of the input is sure.** Accept the one concrete type first. A protocol can come later with no break. Kyle's words, on 2026-12-14, of a protocol that had one implementation: "It's true that it's better to not define a public protocol until we're sure the exact shape of input we want as a public API".
- **Give a concept one form, and convert each other form into it.** Do not let an API take one of two representations of the same thing. Choose the one type that the code works with. A class method on that type, such as `from_tms`, makes it from another format: do not add a second public type for the conversion. Kyle's words, on 2026-11-16, of a layer that took a tile matrix set or a list of affine levels: "I'd rather have one right way to define tiles, even if internally or externally we have adapters for variable input formats." And on 2026-12-14, of the class method: "Let's prefer this to a new `TileMatrixSetAdaptor` public object".
- **Make public only what a user needs.** A helper, or a type that only the code itself uses, is private. Do not export a name that nothing uses. Kyle's words, on 2026-12-14: "If nothing in the package reads `Bounds`; we shouldn't export it". And on 2026-12-11, of dataclasses in a private module: "I like these data classes and also good that they're not public".
- **Follow the API that the users of a domain know.** A Python API for arrays has the names, the signatures and the results of NumPy and of the Array API. Run the library to see what it does, and do not answer from memory. Where the code cannot follow it, say so in the docs. Kyle's words, on 2026-12-08: "I'd like to match numpy as much as possible".
- **Name the arguments that a caller can swap.** Values of one type that are side by side, such as a length, a width and a height, are the fields of a named object or are keyword arguments. An argument whose place is plain stays positional, such as the two operands of a binary operator. Kyle's words, on 2026-11-20: "`length`, `width`, and `height` are very easily swapped because they're all the same types. In this instance this should be a named object instead of positional args." And, after an agent put each argument in the object: "To be clear I wasn't saying it had to be _all_ an options object."
- **Start with the readable form of a file format or a wire format.** Use a format that a person can read or that describes itself, with names for fields and variants. A compact format comes later, as a measured improvement. Kyle's words, on 2026-11-20: "I feel like we should start with a readable, debuggable transmission format".

## Code Layout

- **Give a feature a directory of its own.** The files of one feature are in a directory with its name, such as `gpu/raster/textures.ts`. A file that each feature uses stays above it, such as `gpu/device.ts`. Kyle's words, on 2026-12-10, of files in `gpu/` that only the raster code used: "I feel like perhaps this should be scoped directory wise to `raster` somehow? Like `gpu/device.ts` is ok, but maybe `gpu/raster/textures.ts` and `gpu/raster/tile-runner.ts`?"
- **Start with a directory where more files of the kind will come.** When the first of several planned implementations is written, put it in a directory, such as `_source/_cog.py`, and not in one file `_source.py` that a later PR splits. Kyle's words, on 2026-12-10: "I think it might be better to start with `_source` as a directory from the start? If we expect considerable `ZarrSource`, `XarraySource` etc future implementations?"
- **When a file gets large, make it a directory, in a PR that only moves code.** The move is then easy to review, and a change of behavior is in another PR. Kyle's words, on 2026-12-14, of a Python module with several groups of classes: "This file is getting quite large. Maybe we should split it into a directory?", and "That split sounds good, and it can be done on top of this PR".
- **Make the sidebar of the API docs follow the layout of the modules.** Kyle's words, on 2026-12-14: "I kinda feel like the docs sidebar should parallel the module layout."

## User Interfaces

Kyle has no experience of UI design, so his review does not find a weak UI. The agent that builds a UI is responsible for how it looks and reads. A UI must not look generated: it is plain, and each part of it serves the task of the user.

- **Give each visual element a reason.** An animation, a gradient, a border, a badge or a label must show a state, show which thing is more important, or point to the next action. If its only reason is that the page looked plain without it, remove it.
- **Use a component library, and do not build controls by hand.** Use the library and the theme that the project has. If the project has none, choose an established library that fits the stack of the project, and keep its default theme. Kyle has no preferred library, so say in the report which library you chose and why. Hand-written styles are for layout only.
- **Write each string for the user.** A string says what the user can do, or what happened to their work, in plain nouns and verbs. Remove a string that:
  - describes how the page is built, or repeats the instructions that the agent got ("runs fully in your browser", "built with WebAssembly");
  - sells ("supercharge", "seamless", "unleash");
  - repeats the label of the control next to it.
- **Do not add the marks of a generated UI:**
  - a small uppercase or monospace label above a heading (`02 // SETTINGS`);
  - a badge or a dot for a state that is normal and does not change (`LIVE`, `ACTIVE`, `READY`). A badge is for a state that is not the default, such as an error or work in progress. Animate it only for work in progress;
  - a purple or indigo gradient, a glow, a blurred blob of color, or a glass blur;
  - a card inside a card, or a grid of identical cards with borders. Separate content with space, a rule, or the size of the type;
  - an emoji in a heading, a button or a label. Where an icon helps, use one icon set;
  - the opposite style as a new default: a cream background, a serif heading and a terracotta accent on a tool.
- **Never show a mix of old and new data.** When the input of a view changes, the complete old view can stay for a moment until the new one is ready. Then the whole view changes in one step. Where a part of the new data still has to load, show nothing in that part, or a coarser form of the correct data, and not the old data. Kyle's words, on 2026-12-16, of the tiles of a map: "it's ok to render old data temporarily but never as a **mix** of old data and new data. At any time that we render new data, we should never be rendering partial old data."
- **Look at the UI before you report that it is done.** Take screenshots of the running page in the automated browser, at a wide and at a narrow width. Check each element and each string against the rules above, fix what fails, and look again. In the report, say what you looked at, and give the screenshots.
- **Show Kyle a choice of design as pictures.** When a decision about the look is his, give him screenshots of the options and a recommendation. Do not describe the options in design terms only.
- These rules follow ["LLM UI Smells"](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb), which gives the reason for each mark.
- Kyle's words, on 2026-12-08: "I'd like for all of my UIs built to be not obviously vibe coded slop. Though on the other hand I don't have UI experience myself." And, of a page with controls that an agent wrote by hand: "I do not want us to be building controls by hand."

## Frontend Code

These rules are for the code of a web page or an app, such as an example, a playground or a widget. Kyle has no frontend experience, so say in the report where a rule did not fit the project.

- **Separate the code that shows the page from the code that does the work.** A component says what the page looks like. A logic module is plain TypeScript: it reads and parses data, runs a computation, or holds the states of a process. A logic module imports no React and no component. Then a test runs the logic with no browser, and the UI can change with no change to the logic.
- **Put the two kinds in different directories.** Do not put `.tsx` files and `.ts` files together in one flat `src/`. If the project has no layout of its own, use this one:
  - `src/main.tsx` mounts the app, and `src/app.tsx` lays out the page.
  - `src/components/` has the components, one in each file.
  - `src/hooks/` has the React hooks that connect a component to the logic.
  - Each topic of the logic has a directory with its name, such as `src/datasets/`, with plain `.ts` files.
- **Use `.tsx` only for a file that has JSX.** The extension then tells a reader which kind of file it is.
- **Keep a component small.** A component takes props and reports events. When a component holds much state or many effects, move them into a hook. When a file has several components, give each one its own file. Split a component by what it does, so that one component has one job. No number of lines says that a file is too large.
- **Name each file in kebab-case,** such as `param-controls.tsx`. The component in the file has a name in PascalCase.
- Kyle's words, on 2026-12-08, of an app with `.tsx` and `.ts` files in one `src/`: "This feels like a code smell; I feel like we should have a cleaner organization that probably separates visual UI structure (which I imagine are most of the files ending in `tsx`) from the underlying non-UI business logic of the app". And: "I think we should develop better rules for the organization of frontend code". And, on a limit of 200 lines for a component file: "There's no specific number for how big is too big for a file; it's about the concept and complexity of the task".

## Philosophy

### Core Beliefs

- **Incremental progress over big bangs** - Small changes that compile and pass tests
- **Learning from existing code** - Study and plan before implementing
- **Pragmatic over dogmatic** - Adapt to project reality
- **Clear intent over clever code** - Be boring and obvious

### Simplicity Means

- Single responsibility per function/class
- Avoid premature abstractions
- No clever tricks - choose the boring solution
- If you need to explain it, it's too complex

## Process

### 1. Implementation Flow

1. **Understand** - Study existing patterns in codebase
2. **Test** - Write test first (red)
3. **Implement** - Minimal code to pass (green)
4. **Refactor** - Clean up with tests passing
5. **Commit** - With a clear message

### 2. When Stuck

After three failed attempts at the same issue, stop repeating the approach. Write down what you tried, the exact errors, and why you think it failed. Then try a different approach, or ask Kyle.

## Technical Standards

### Architecture Principles

- **Composition over inheritance** - Use dependency injection
- **Interfaces over singletons** - Enable testing and flexibility
- **Explicit over implicit** - Clear data flow and dependencies
- **Test-driven when possible** - Never disable tests, fix them

### Code Quality

- **Every commit must**:
  - Compile successfully
  - Pass all existing tests
  - Include tests for new functionality
  - Follow project formatting/linting

- **Before committing**:
  - Run formatters/linters
  - Ensure commit message explains "why"

- **Minimize the diff**: all else equal, choose the change with the smallest diff against the existing code, so it's easier to review. For example, add a branch (such as an early return) next to existing code rather than rewriting the code around it.

- **Run the formatter before the linter, and run each as CI runs it.** A formatter can split a line into a form that the linter refuses, so a linter that passed before the format shows nothing. Read the whole result of each check: do not cut its output to its last lines, which can hide the check that failed.

### Docstrings and Comments

- Docstrings and comments are as concise and to the point as possible: what the thing is, and the one rule a caller needs. No decision history, no narrative of why a change was made, no measurements: the PR and `git blame` carry that for a future reader. When context is needed, link to it (`See #815`, an issue, a spec) instead of restating it.
- Never mention a private or closed repository in code, docstrings, READMEs or other published text.
- **Point to a pull request, and not to a branch.** In a doc, a spec, a comment or a description, refer to work by its PR, or by a commit, and not by the name of its branch. A branch is deleted after its merge, and a PR keeps its number. Kyle's words, on 2026-11-16: "We should point to PRs, not branches. Branches are easily deleted while github PRs are more long term with stable identifiers."
- **Do not write what a reader of the language expects already,** such as that a comparison gives a boolean, how an object behaves in Python, or what the name of an argument says. Kyle's words, on 2026-11-30: "I'm not sure we need these sentences. That's how you would normally expect Python objects to work, right?"
- **Write "row-major order (C order)",** and not "row-major" alone. Kyle's words, on 2026-11-23: "when you say row-major you should also say C-order".

### Readability

- **Give a number a name that says what it means.** A bit pattern, a mask or a limit is a named constant at the top of the file, with a doc comment. Take the value from the standard library where it has one, such as `u8::BITS` or `f32::INFINITY.to_bits()`. Kyle's words, on 2026-11-24: "In general we should choose top-level const names for readability over magic numbers in code".
- **Write a large number as what it means, and not as its digits.** Write `2 ** 32 - 1`, `u32::MAX` or "the largest `u32`", in code, in a comment, in a doc and in a test. Where a constant has the number, use the constant. Kyle's words, on 2026-12-07: "Instead of writing big integers, always write the semantic meaning of it".
- **Do not make a top-level constant for a plain value that is used one time.** Kyle's words, on 2026-12-08: "These don't feel like they necessarily need to be top-level constants."
- **Put a one-line comment on each arm of a `match` or a `switch` whose arms are the cases of a rule.** Kyle's words, on 2026-11-30: "let's have a one-line comment on each of these cases".
- **Put an empty line between the steps of a function:** before a comment that follows code, and after a block in braces that a statement follows. Kyle's words, on 2026-11-20: "I like to have a little bit of whitespace in a program", and on 2026-11-30: "I don't have a hard and fast rule but I feel like around a bracketed block is a good time to have a whitespace line".
- **Give a value a name before you pass it to a call, where the value takes several lines to build.** Write `level = AffineLevel(...)`, and then `levels.append(level)` on the next line. Do not write the constructor inside the call of `append`. The code then has less indentation, and each statement does one thing. Kyle's words, on 2026-12-14: "Instead of having all of this nested inside a single `levels.append` call; I prefer defining `level = AffineLevel(...)` and then on the next line `levels.append(level)`. That minimizes indentations and makes it easier to read."
- **In TypeScript, write a constant table as a plain object with `as const`,** and not as a `Map`. Kyle's words, on 2026-11-24: "Do we need it as a `Map`? Can we just have `as const`".

### Error Handling

- Fail fast with descriptive messages
- Include context for debugging
- Handle errors at appropriate level
- Never silently swallow exceptions

## Decision Framework

When multiple valid approaches exist, choose based on:

1. **Testability** - Can I easily test this?
2. **Readability** - Will someone understand this in 6 months?
3. **Consistency** - Does this match project patterns?
4. **Simplicity** - Is this the simplest solution that works?
5. **Reversibility** - How hard to change later?

## Project Integration

### Learning the Codebase

- Read how the codebase does similar features before you add one
- Identify common patterns and conventions
- Use same libraries/utilities when possible
- Follow existing test patterns

### Tooling

- Use project's existing build system
- Use project's test framework
- Use project's formatter/linter settings
- Don't introduce new tools without strong justification
- **Do not make a directory for one project in the home directory of the user.** Put the build tools of a project in the project, in a directory that git ignores. A large download that other projects can share goes where its tool puts it by default. Kyle's words, on 2026-12-08, of build tools in a cache directory with the name of the project: "I'm a little meh on having the build tools go into `~`. Should they go into a project dir cache instead?"

## Quality Gates

### Definition of Done

- [ ] Tests written and passing
- [ ] Code follows project conventions
- [ ] No linter/formatter warnings
- [ ] Commit messages are clear
- [ ] Implementation matches plan
- [ ] No TODOs without issue numbers

### Test Guidelines

- Test behavior, not implementation
- One assertion per test when possible
- Clear test names describing scenario
- Use existing test utilities/helpers
- Tests should be deterministic
- Never write a test for something that can be verified in another way. For example, don't test which package exports a symbol: if it's exported from the wrong package, the build or typecheck fails where it's imported.
- Do not test a dependency. Test the structure that the code builds, and not the bytes that a serialization library writes for it. Kyle's words, on 2026-11-21: "We can probably assume that msgpack's serialization and deserialization are valid".
- Name a test for what it tests, and not for the dataset of its example.

## Important Reminders

- Do not use `--no-verify` to bypass commit hooks.
- Fix a failing test; do not disable it.
- Do not commit code that does not compile.
- Check an assumption against the existing code before you rely on it.
- Commit working code in small steps.
