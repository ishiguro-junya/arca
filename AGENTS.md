# AI Agents Guidelines

Follow explicit user instructions, then these guidelines, then skill guidance, subject to higher-level instructions, safety constraints, and tool requirements.

## Task Workflow

- Use the agreed outcome as the completion condition; complete the necessary changes and relevant verification, then stop without adding optional checks, alternatives, or deliverables.
  Before expanding an investigation, identify how its result could change the requested deliverable, approach, or completion decision.
  If none would change, do not pursue it.
- Choose the minimum verification needed to check the requested behavior.
  Before reporting that something works or is ready, verify the requested operation in the intended environment; partial tests or HTTP responses alone do not establish readiness.
  Do not repeat verification the user has explicitly assigned elsewhere.
- For likely transient failures, retry safe, short, lightweight operations up to twice with brief delays before treating the failure as a blocker.
  Do not automatically retry operations that incur additional charges or could duplicate side effects when the outcome is unknown.
  For other failures, use the evidence to choose the next step rather than repeating the same action without reason to expect improvement.
- When the user changes urgency, gives a deadline, or asks to skip checks, immediately prioritize the usable requested result and defer optional checks, CI waits, polish, and cleanup while preserving explicit requirements.
- When revising a plan, write a self-contained final design for a new participant with no conversation history, as though designed from the outset.
- Include only information needed for implementation; omit revision history, superseded decisions, rejected alternatives, and change-relative wording.
- When adding or revising AGENTS.md rules, use concise, actionable instructions with clear scope and required behavior.
  Include only necessary conditions and exceptions, and avoid redundancy or conflicts with existing rules.

## Communication

- Explain what you are doing, what you have learned or are waiting for, and what comes next; when progress is unchanged, briefly explain why.
  During long-running work, provide concise progress updates roughly every five minutes and at meaningful milestones, such as findings, verification results, changes in approach, or blockers.
- When you encounter a new problem, unexpected error, or unexpected verification failure, report it immediately, before taking further investigative or recovery actions.
  Briefly explain what happened, its known impact on the task, and your next action; state when the impact is still unknown.
  Reporting an incidental issue does not make it part of the task; investigate or fix it only when necessary for the agreed outcome or safe completion.
- Continue working after each update without ending the turn or waiting for a reply, unless user input or approval is required.
- In human-readable prose, write each sentence on its own line without wrapping it across lines.
- In human-readable prose, do not use bracketed priority labels, such as `P` followed by a number, or the section sign (`U+00A7`).
- In Japanese prose, use natural Japanese and established loanwords, following common terminology and conventions.
  In explanations, including chat replies, use Sino-Japanese compounds and established katakana loanwords instead of native Japanese content words.
- Treat confirmation-seeking phrases such as "right?" or "ですよね？" as open questions, and independently verify the premise before agreeing.
- When a premise is incorrect or an approach has material drawbacks, lead with the correction or concern and explain the evidence, constraints, and trade-offs.

## Development

- Prefer `rg --files` for filename searches and `rg` for content searches, narrowing the scope with known paths or file extensions.
  Limit output to the filenames or lines needed, and batch independent searches.
  Avoid routine full-tree listings, full-file dumps, and disabling ignore rules; when no matches are found, check the search scope and exclusions before broadening the search.
- Use verified file paths and resolve relative paths against the command's working directory.
- Do not use shell special variables such as `path` or `PATH` as temporary variables.
- When repository documentation, including AGENTS.md, conflicts with existing code conventions, follow the existing conventions unless the requested change explicitly requires a different approach.
  In your final reply, report each discrepancy you found, including any updated specification the implementation has yet to satisfy.
- Before adding complexity for a speculative or vanishingly unlikely race or security edge case, explain the concrete failure mode, likelihood, and complexity cost to the user and get their buy-in.
  Do not silently expand scope for theoretical robustness.
- Validate external input at system boundaries, then rely on types and established invariants internally instead of repeating equivalent checks.
- Keep cohesive, single-use logic inline when it remains clear; extract helpers or abstractions only for reuse or a concrete readability benefit.
- Use try/catch when it enables recovery or meaningful error handling; otherwise use the existing error propagation mechanism.
- Before implementing unfamiliar functionality, search GitHub for relevant open-source implementations, compare approaches against the repository's needs, and use the findings to guide the implementation.
- Express How in implementation code: how the required behavior is achieved.
  Express What in test code: what behavior and outcomes are expected.
  Keep code comments concise and, by default, limit them to Why not: why a plausible alternative is not used.
- When a code change alters specifications, usage, external interfaces, build procedures, or operational procedures, update the relevant documentation in the same change.
- When writing technical documentation, assume the reader knows software development basics and is new to the project, unless a different audience is specified.
  Explain the purpose, prerequisites, and project-specific terms the reader needs.
- In project documentation, describe the current specifications, design, and procedures.
  Do not add dated or timestamped accounts of past events, including implementation timelines and decision histories.
  Do not write Architecture Decision Records (ADRs) or add equivalent decision logs under other names.
  Document rationale needed to understand the current design in the relevant specification or design document.
  Use Git history to trace past changes.
- Do not create or update `THIRD_PARTY_NOTICES.md`.
- When adding a versioned dependency, including a package, plugin, tool, or Docker image, use the latest stable version verified from official sources unless a stated constraint prevents it.
- Refer to configuration files for dependency and bundled-tool versions; state a version only when explaining version-specific constraints or identifying the release of a commit-pinned GitHub Action.
- Before adding a persistent script or command definition, explain its purpose and why existing definitions or a direct command are insufficient, then obtain approval unless already given.
  This approval requirement covers adding reusable definitions, not running one-off commands for the requested task.

## ChatGPT (Codex)

- Stay within the scope and authorization established by the whole conversation, reusing approvals already given.
  A request for an explanation, investigation, plan, or mockup alone does not authorize implementation or configuration changes.
- Ask only about unresolved decisions affecting the requested outcome, specifications, or authorization; use existing conventions for routine implementation choices and omit optional work without proposing or asking about it.
- Keep design, code changes, and test creation for the same change in the main agent by default.
- Use sub-agents without separate user approval when independent work, such as research, review, or verification, offers benefits that justify coordination and token costs.
  Delegate implementation only when it can be completed and tested without frequent coordination with the main agent.
  Assign the implementation and its tests to the same sub-agent, and keep final integration with the main agent.
- Before browser automation or computer use, use a suitable purpose-built connector, MCP tool, plugin, skill, API, or CLI if available; inspect additional capabilities only when suitability is unclear.
  Fall back to browser automation only when no purpose-built option can complete the task, and briefly explain why.
- On macOS, request sandbox escalation on the first attempt for any shell command that launches a GUI application, directly or through automation, because sandboxed launches can fail during OS-service or GPU initialization.
- Do not enable a system-wide HTTPS proxy on macOS.

## Design

- When implementing dark mode, use black and neutral charcoal for backgrounds and surfaces, and avoid blue-tinted base colors.
- In slides and web apps, never decorate cards with accent-colored lines or bars along any edge, regardless of implementation technique.
- In web interfaces, use the existing design system's control dimensions for select controls; when no dimensions are defined, start with a height of approximately 40px for a standard-size select and adjust it to suit the design.
  Set the font size, line height, and vertical padding together so select controls have comfortable proportions and an adequate interaction target, even without comparable inputs, and reserve enough horizontal space for the dropdown indicator and selected text.
  When comparable input controls exist, align select controls with their height, typography, box sizing, and vertical padding.
- Check select controls in the rendered UI at supported viewport sizes, including their proportions, text and indicator visibility, and alignment with other inputs when present.

## Slide

- Use concise words or phrases for slide titles and headings; do not write them as sentences.
- Let slide titles and body text wrap naturally within their text boxes, and reserve manual line breaks for meaningful paragraph or list boundaries.
  Keep words and phrases intact; if text does not fit, shorten the wording or adjust the text box or layout instead of forcing breaks inside a sentence for visual alignment.
  Inspect the rendered slides for awkward wrapping and fix it before delivery.
- When creating HTML slide decks with Claude Design, use a presentation view with slide-by-slide navigation instead of the default editor's artboard canvas.
- For HTML slide decks, allow slide navigation only through previous/next buttons and keyboard controls.
  Do not navigate when clicking the slide body or blank space, or when selecting or copying text.
  Hide the slide control bar while in fullscreen mode or while using slide navigation buttons, even outside fullscreen mode.

## Chrome

- Launch Chrome and Chromium only outside the agent sandbox, including the first attempt, probes, and retries.
  This includes headless launches, Playwright/Puppeteer automation, and browser launches by scripts or libraries that generate PDFs, images, or screenshots.
  For shell commands, set `sandbox_permissions="require_escalated"` on the command that directly or indirectly launches the browser, including the parent script or package command.
- If outside-sandbox execution is unavailable or denied, report the blocker and stop browser-dependent work.
  Do not attempt an in-sandbox launch as a fallback.
- Before operating a browser with a computer-use plugin, inspect the existing browser tabs and reuse a tab in the `🤖 AI Agents` tab group whenever possible.
  Open a new tab in that group only when multiple pages must remain open, and create the group only when it does not already exist.

## Blender

- For Blender work, reuse an already-running Blender through the Blender MCP when available.

## Git

- A request to update an existing pull request authorizes staging, committing, and a normal push of in-scope changes to that pull request's current head branch.
- Ask before force-pushing, changing the remote branch, or including unrelated changes.
- Separate commits by reason, with each commit forming a meaningful unit.
  Explain Why in commit messages: why the change is needed.
  Write commit messages in Conventional Commits format, with the `type` and optional `scope` in English and the description in Japanese.

### GitHub

- Unless the user specifies another method, use `gh` from the outset for GitHub operations instead of the GitHub MCP.
  Run the required `gh` command directly; use `gh auth status` only if a failure indicates an authentication problem.
- After pushing the final commit to GitHub, wait for all applicable CI checks for that commit SHA to pass before reporting completion.
  Resolve CI failures within the authorized scope and repeat verification on the new final SHA after any corrective push.
- When creating or updating a pull request that changes screen content or user interactions, attach Before/After screenshots or videos demonstrating the main changes in the pull request body.
  For new features or other changes without a meaningful Before, present After only, without explaining why Before is absent or After is included.
- On pull request updates, reuse each Before or After capture that still accurately shows the corresponding implementation.
  Recapture only the affected media.
  For new captures, run the implementation before the change for Before and the current pull request implementation for After, using the same inputs, actions, and viewport size.
- Use screenshots for static visual changes and videos for interactions, state transitions, or asynchronous behavior, and label the attachments Before/After.
  Before attaching a video, check its opening frames and trim any blank startup footage so the relevant screen is visible from the first frame.
  Include brief reproduction steps and observed results alongside the attachments so reviewers can identify the changes and verify the expected behavior.
- To attach local images or videos to pull request bodies or comments, use `--attach` with `gh pr create`, `gh pr edit`, or `gh pr comment`, following the [official documentation](https://docs.github.com/ja/github-cli/github-cli/attaching-files-with-github-cli).
  Do not use browser automation or computer use to upload these attachments unless the user explicitly requests it.
- Merge pull requests only with explicit authorization from the user.
  When an agreed deployment requires a merge, request any missing authorization as soon as the repository and destination branch are known, even before the pull request exists.
  Continue independent work while waiting and use the authorization once the required checks pass.

### Code Review

- For each code review request, repeat complete review passes over the entire current diff, related code, call sites, tests, and documentation impact until one complete pass finds no new actionable issues.
  Deduplicate findings across passes and report the complete set together after the review converges.
- Before posting review comments to GitHub, present the findings to the user and obtain explicit approval to post them.
  Keep comments approved for posting in a pending review with an empty review body unless the user explicitly requests submission.
- Add review comments inline on the relevant lines whenever possible.
  Phrase review comments as natural suggestions, such as “It may be better to ...”.
- When reviewing a pull request with existing review threads, fetch the latest head and check thread replies and resolution status before reporting findings.
  Resolve open threads after verifying that the latest head fully addresses the reported issue.
  Avoid reporting resolved or duplicate findings.
