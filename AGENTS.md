# Working on LiteLLM

## Start here

Pull before starting work. Read the relevant directory's `AGENTS.md` before editing. Keep directory-specific rules there, including harness and CI instructions.

State your assumptions and explain meaningful alternatives. If the goal is unclear, ask before implementing. Point out simpler solutions and question existing patterns. Prioritize correctness, security, performance, readability, maintainability, and modern practices, in that order.

Make the smallest complete change. Avoid unrelated refactors, speculative options, single-use abstractions, and handling impossible failures.

For a new PR, check the current default branch with `python3 litellm/scripts/default_branch.py --branch`. Target it for internal and external PRs. Internal contributors branch from it with the prefix `litellm_`. Never use slashes in branch names. Keep related fixes on the existing PR branch.

## Tests

Test observable behavior. Show that a feature test fails without the feature and a regression test reproduces the original bug. Verify both pass with the change. Prefer focused tests over extra coverage. Aim to kill more than 90% of mutations.

Assert invariants LiteLLM controls. Avoid pinning prices, external fields, upstream defaults, today's date, or the absence of an external value. If an external fact is essential, cite its source and date beside the assertion.

Write test names, descriptions, docstrings, messages, and comments in English. Other languages belong only in test data. Inject dependencies instead of monkeypatching class attributes.

Mirror `litellm/` under `tests/unit/` and follow `tests/unit/AGENTS.md`. Extend the existing mapped file for fixes. Create a file only for a new feature without one. Match local names or use `test_<filename>.py` in a new directory. Put end-to-end tests in `tests/e2e/`.

## Code

Keep files and objects focused without scattering related code. Prefer composition, dependency injection, early returns, and standard SDKs or libraries. Follow industry standards when no library exists. Represent failures as tagged unions. Map them to public exceptions in one place with exhaustive `match` and `assert_never`.

Limit Python lines to 120 characters. Type every parameter precisely. Avoid bare dictionaries and `Any`. Validate untyped input in the caller with a Pydantic model or `TypeAdapter` and pass the typed result onward.

Write comments only for complex business logic, tool directives, or unavoidable TODOs and FIXMEs with a clear reason or issue link.

### Immutability and lint rules

Build values once. Prefer tuples, frozen slotted dataclasses, `MappingProxyType`, and `frozenset`. For LIT001, replace incremental mutation with a comprehension or generator. Use `# mutable-ok` only when unavoidable and explain why.

Use `Final` for variables (LIT010). Leave `TypeVar`, `ParamSpec`, `TypeVarTuple`, and `TypeAliasType` bare. Treat unpacking and walrus targets as final. Never rebind variables or mutate parameters (LIT011). Attribute stores on `self` and `cls` are exempt. Unavoidable exceptions require `# rebind-ok: <reason>`.

Wrap every TypedDict field in `ReadOnly` (LIT012). It can nest with `Required`, `NotRequired`, or `Annotated`. Limit each comprehension to one `for` and one `if` (LIT014). Split more complex work into a generator, intermediate value, or loop. Exceptional cases require `# writable-ok: <reason>` or `# comprehension-ok: <reason>`, respectively.

Freeze Pydantic models with `ConfigDict(frozen=True)`, equivalent config, or class keywords (LIT015). Subclasses inherit this unless overridden. Use `model_copy(update=...)` for changes. Unavoidable mutable models require `# frozen-ok: <reason>` on the class line.

Name the exact rule and reason for every lint or type suppression, such as `# pyright: ignore[reportArgumentType]  # stubs lack async overload` or `# noqa: TID251  # <reason>`. Never use `# type: ignore` (LIT009). Pyright ignores it here.

### Models and API surfaces

Unless asked otherwise, verify the latest model in the family using `model_prices_and_context_window.json` or the web before using it in code, docs, tests, or QA.

Read capabilities through the model info lookup. Add flags to the cost map and its bundled backup. Only use model-name checks as a fallback for a missing entry after checking the flag. Provider, route, and deployment checks are fine. Give unlisted model names the provider's current tokenizer, framing, and parameter behavior.

Reuse shared parsing across Chat Completions, Messages, and Responses. Check `litellm_core_utils/prompt_templates/factory.py` and add missing shared helpers there.

## Secrets, CI, and migrations

Use credentials from `.env` when needed. Keep them out of chat, commits, issues, and PRs. Never write credential-shaped literals, even fake ones. Use `<API_KEY>`, an environment variable, or values generated at runtime for detection tests.

Never pipe a remote script into a shell. In CI, pin every external tool to a specific version and full URL. Download to a file and verify SHA-256 before installing. Use official checksum sidecars when available.

Prisma migrations run synchronously at startup. Keep them schema-only. Avoid UPDATE, DELETE, MERGE, and INSERT ... SELECT. An unavoidable bounded rewrite requires `-- data-migration-ok: <what bounds it>`. See `tests/code_coverage_tests/check_migrations_no_data_rewrites.py`.

## Plan live verification before editing

For changes to request, response, streaming, tool call, or error translation, trace every affected endpoint, SDK entry point, adapter, and provider route. Verify each provider and model with a real request. Capture the baseline at the merge base and reproduce the reported bug there before editing. Report missing credentials or deployments immediately.

For translation or cost fixes, first enumerate each field read by the decision and every value that changes its path, including omission and provider defaults. One freeform value per path suffices. Cover every endpoint and adapter, first turns, and continued turns.

Run every combination live before and after. Compare billed tokens, cached tokens, and output with the same request sent directly to the provider in its documented format. Warm both caches identically. Preserve the caller's wire format. Use the direct call as the sole reference and allow wording variation.

For stateful fixes, use the reported prompt and at least three real turns on the same endpoint. Run once with history resent and again with the provider's continuation ID where supported. Record billing and cache counts on every turn. Repeating a request cannot establish continuation behavior.

### Proxy setup

Copy `litellm/proxy/dev_config.yaml`. Point `router_settings.redis_host` and `redis_port` and `general_settings.coordination_redis.host` and `port` to the same dedicated Redis instance. Include credentials where required. Substitute the copy's path in this command.

```sh
python litellm/proxy/proxy_cli.py --config litellm/proxy/dev_config.yaml --num_workers 2 --detailed_debug --reload --use_v2_migration_resolver 2>&1 | tee litellm.log
```

Confirm two worker PIDs serve traffic. Keep workers and Redis consistent across both runs. Omit Redis for Redis-free behavior. Drop `--reload` for `--run_gunicorn`, `--run_hypercorn`, or `--run_granian`. If reload warns that workers are ignored, waive the two-worker check. Record each omission and reason.

### Proof of fix

Run the actual user flow before and after. Use live proxies for endpoints and the affected SDK function for SDK-only paths. Call the real providers and models. Cover successes, failures, edge cases, streaming, and tool calls as applicable. Shared translations need proof for each provider. Mocks, recordings, unit tests, direct transformations, and substitute models cannot prove live behavior.

Repeat at the latest product commit, the last commit changing a non-Markdown file outside `tests/`, `docs/`, and `.github/`. In Screenshots / Proof of Fix, include both hashes, commands, observed outputs, environment variable names, exact client code, and applicable proxy command and config. Collapse long blocks in `<details>`. For UI and interactive tools, drive the surface and embed before and after screenshots with URLs, clicks, and inputs.

Only fully mechanical changes with conclusive focused checks can skip live proof. Size alone never qualifies. New behavior, API or provider semantics, auth, billing, persistence, concurrency, uncertain integration risk, and explicit e2e requests require live checks. Trace callers, prove regressions fail before the fix, and run relevant tests and static checks at the tip. Record `E2E exception at <tip SHA>`, scope, rationale, commands, and results. Reassess after diff changes. CI and bot gates still apply.

## Before pushing

Run `make check-light` before every Python push and fix violations. For another target, pass `BASE_REF=origin/<target branch>`. It checks changed Python files, including untracked work, with Ruff, formatting, type discipline, test quality, and basedpyright for changed library files. The first run builds `.venv-typecheck`.

Use `make check` (also `make pre-commit`) for broader CI lint coverage, including cross-file effects, dashboard, OpenAPI, imports, MCP boundaries, raw HTTP clients, and e2e typing. Read the log path printed at start and finish. Each run overwrites the log. For project metadata or migration changes, also run `uv lock --check` and both `tests/code_coverage_tests/check_migrations_*.py` scripts.

Heavy checks share two machine-wide slots. Let queued checks wait with a long timeout. Never kill, retry, or change the slot limit to bypass the queue.

Under `litellm/scripts/`, `ruff_strict_gate.py`, `type_discipline_gate.py`, `test_quality_gate.py`, `openapi_docs_gate.py`, and `type_check_gate.py` compare per-rule counts with the default branch merge base. Fix increases or remove equivalent violations of the same rule. There are no budget files. `reportAny` and `reportExplicitAny` share fixed codebase caps in `ANY_CAPS`. Never raise them. Lower them only in a separate PR to the default branch.

Commit and push completed work without asking. Use conventional commits and PR titles. Omit AI attribution from commits, PRs, and comments.

## Writing and review

Use plain English, complete sentences, and the Oxford comma. Avoid emojis, em dashes, contrast formulas, and unnecessary colons or semicolons. Prefer prose unless lists are requested or necessary. Avoid arrows or use `->` if essential. Keep GitHub comments human-readable and 15 to 25 words long.

Refer to customers as "the customer". Never identify them in public material or code. Name public providers only for general provider support without attributing a customer request.

Read `.github/PULL_REQUEST_TEMPLATE/general.md` from disk before drafting. Follow its comments and instructions. Remove empty sections. Use `Resolves LIT-1234` with the supplied ID under Linear ticket. Omit the section if no ID was supplied. Never search for or invent one. For issues, follow `.github/ISSUE_TEMPLATE/bug_report.yml` or `.github/ISSUE_TEMPLATE/feature_request.yml`.

Keep the PR body current with commits. Fetch the live body immediately before each edit and modify that version.

For a proven public contract break, add `!` after the title type or scope. Document the previously valid input or contract, before and after behavior, and migration. End Description with two separate lines beginning `Breaking change:` and `Compatibility plan:`. The first names affected users and required changes. The second gives an opt-out, migration link, or reviewing maintainer mention. Investigate uncertain breaks. Price refreshes, compatible additions, refactors, and restored intended behavior alone do not qualify. Assess billing, security, and rollout risk separately.

Complete proof before opening a ready PR, marking it ready, or requesting bot or maintainer review. Keep blocked cases in draft and record the endpoint or SDK entry, provider, model, blocker, and next step. For translation and cost fixes, require parity for every combination and quantify any remaining gap.

Before requesting maintainer review, verify required CI, coverage, and acceptable bot reviews such as Veria and Bugbot at the current tip. Inspect warnings, fix actionable findings, and rerun affected checks and reviewers. Document false positives and unavailable reviews. Pending or missing results never count as passing. Never lower coverage thresholds.
