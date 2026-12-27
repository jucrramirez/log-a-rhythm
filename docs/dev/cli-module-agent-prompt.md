# Task: build `<<MODULE_NAME>>`, a generic command-line module, from its design guide

## Fill in before pasting

| Placeholder | Value |
| --- | --- |
| `<<BUILD_DIR>>` | `<<absolute path where the module is built; may be an empty or not yet existing repository>>` |
| `<<MODULE_NAME>>` | `<<import package name; the guide calls it clikit>>` |
| `<<FIRST_HOST>>` | `<<the first real host (path and what it processes), or: example folder-scanning host>>` |

If any value is still a `<<...>>` placeholder, ask for it before doing anything else.

## Task

Build `<<MODULE_NAME>>` in `<<BUILD_DIR>>`: a reusable, domain-free command-line module. A host supplies what it
processes and how. The module supplies parsing, configuration, prompts, selection, progress screens, reports,
logging, statuses and exit codes. Then build `<<FIRST_HOST>>` on it, as proof that a host needs no change inside the
module. Out of scope: any parser, database, metric or benchmark logic inside the module.

## Reference material

| Item | Location |
| --- | --- |
| Design guide (read all of it first) | `/home/jmrc/Code/Manuals/iag-mro-manuals-parser/local/docs/dev/cli-module-guide.md` |
| Behavioural reference, read only | `/home/jmrc/Code/Manuals/iag-mro-manuals-parser/src/cli` |
| Personal rules | `~/.claude/AGENTS.md`, `~/.claude/skills/python/SKILL.md` |
| Markdown rules, only if you write docs | the `docs-authoring` skill |

- Load the `python` skill before writing Python.
- You may read `src/cli` to see how a behaviour looks or feels. Do not copy its code, do not import it (or `manuals`,
  `evaluation`, `shared`), and do not carry over its names or domain: delivery, corpus, SGML, LMM, catalogs,
  Postgres, fleet, operator.
- The guide wins over `src/cli`. The guide is a new design that no code has proven yet, so expect gaps and
  contradictions. Never fill one by guessing: raise it with the user.
- Precedence: the user's instruction, then the `AGENTS.md` or `CLAUDE.md` of `<<BUILD_DIR>>`, then the personal
  rules, then this prompt and the guide. State any conflict in one line.
- The guide and this prompt are internal notes under a gitignored `local/`. Do not copy or link them into a
  repository, a `docs/` folder or a wiki, and publish nothing.

## How to work

1. Read the whole guide, then the personal rules, then the target project's own rules, layout and tooling.
2. Before writing files, send the user one message with:
   - the package and module layout (guide section 3), the tests layout and the host layout;
   - any gap or contradiction you found in the guide, each with your proposed answer.
   Wait for confirmation. This is required for large changes.
3. Build one package at a time, bottom up: `model`, `config`, `output`, `progress`, `logs`, `screen`, `prompt`,
   `run`, `app`, then the host.
4. Test first: write the failing test, run it, implement, run it again. Run the checks after each package.
5. When a new gap appears, stop on the affected part, ask, and continue with what does not depend on the answer.
6. Mark anything you could not verify `TODO: verify`. Never document an unverified fact as true.
7. Never commit, push, tag or open a pull request unless asked. Suggest a Conventional Commits message instead:
   `type(TICKET_ID): short imperative description`, lower case, no trailing period; omit `(TICKET_ID)` when the branch
   has no ticket. Branches are `TICKET_ID/short-description` or `NOJIRA/short-description`.

## Stack

Python 3.13 or later (PEP 695 generics), `argparse`, `rich>=15.0.0`, `questionary>=2.1.1`, `structlog>=26.1.0`,
`pydantic>=2.14` (only to validate stored run profiles). No Click, Typer, Textual or `python-dotenv`. Add no other
runtime dependency without asking. A host installs a console script whose name equals `AppSpec.prog`
(guide section 2). Quality tools: `pytest`, `ruff`, `mypy --strict`, `import-linter`. In a project that already has
tools, versions and a package manager, use those.

## Architecture

Layers, top to bottom; a package imports only packages below it:

```text
app
run
screen | prompt      (never import each other)
logs
progress
output
config
model
```

- Scripts per package are listed in guide section 3; among them `model/vocabulary`, `logs/routing` and
  `app/run_command`. Enforce the order with an import-linter `layers` contract from the first package on.
- Interfaces, data types and their locations are in guide sections 4, 5 and 8 (`AppSpec`, `Command` and `Invocation` in
  `app/command`). Use those names and signatures.
- `CliApp(spec, commands, terminal, environ, monotonic, now)` receives everything from outside; `terminal` is a
  `TerminalMode` holding the three streams. `environ` is a
  `MutableMapping[str, str]`, `monotonic` a `Callable[[], float]` for elapsed time, `now` a `Callable[[], datetime]`
  for timestamps. Nothing below it reads `sys`, `os.environ` or a clock. `argparse` writes help and usage to the
  process streams and raises `SystemExit`, which `CliApp.run` turns into its return code; `questionary` also uses the
  process streams.
- The module ships `RunCommand`, so hosts never write their own loop. The host passes it name, summary, menu title,
  sources, an optional `fixed_source` (presets `--source` for an alias command), settings and an optional
  `profile_store` factory taking the output root (`None` turns off profiles and seeded ETA). Its console floor is
  `WARNINGS`.

## Code rules

- Keyword-only signatures: `*` after `self` or `cls`. Only signatures fixed by a framework or protocol are exempt
  (`argparse.Action.__call__`, `__exit__`, `logging.Handler.emit`, log processors).
- No default values on parameters, class arguments or fields unless a framework requires one. `default=` in
  `add_argument` is a library argument, not a Python default.
- No `Any`. No `print()`. No import-time I/O, network calls, threads or resource allocation. No `utils` modules.
- Classes or Pydantic models over standalone helpers, but do not force a class where object orientation does not
  apply. Decorators only when justified (repeated code, logging, retries).
- No duplicated code, no thin or pass-through wrappers, no huge functions, no backwards-compatibility shims.
- Constants, errors, enums and long strings live in dedicated scripts, never inline. In a constants script, plain
  variables come before classes. No magic values.
- `__init__.py` holds only imports from its own package. No empty scripts. No package that is one script plus
  `__init__.py`. At most 8 scripts per package. No documentation beside the code.
- Frozen slotted dataclasses for records, mutable ones only for reports and board rows; `Protocol` for seams.
- Inject streams, environment and both clocks.
- Names state exactly what a thing does. Docstring every module, class and method.
- Functions at most 80 lines; complexity at most 15.
- Required or security-sensitive configuration fails fast with an actionable message. No silent defaults for it.
- Tests never call paid, billable, destructive or production services.

## Behaviour rules

### Arguments and configuration (guide section 5)

- One root parser, one subparser per command, `dest="command"`, `metavar="COMMAND"`. Argument groups: `input`,
  `execution`, `output`, `selection`, then one per source.
- Unknown options are errors unless the command forwards them.
- Code that finds bad usage raises `UsageError`; `CliApp` reports it through the active subparser, with argparse's
  usage, prefix and exit code `2`.
- Flag values are checked by `PathValue`, `PositiveIntValue`, `IntListValue` with the error texts in the guide. Every
  path flag uses `PathValue`.
- A setting is declared once and drives flag, variable, help text, resolution and the run log. Mixed settings are
  held as `SettingDeclaration`; `Setting[T]` satisfies it and `ResolvedSettings.value(setting=...)` returns `T` with
  no `Any` and no cast. The `VALUE`, `SWITCH` and `LIST` conversions are in the guide table.
- Precedence: flag, exported variable, `.env`, fallback. Setting flags use `default=None`. Help is generated as
  `<help> (default <value>; <VARIABLE>).`
- A host setting's variable starts with `AppSpec.variable_prefix`. The module declares `--workers` (`<PREFIX>WORKERS`,
  fallback 1) and `--no-resume` (`<PREFIX>RESUME`, fallback on). Path variables are `AppSpec.input_variable` and
  `AppSpec.output_variable`.
- An invalid variable raises `UsageError` with `VARIABLE: reason`, several joined by `; `. An unread variable with the
  host's prefix warns: `{name} is not a recognised setting and was ignored (check the spelling)`. Each run logs one
  `Runtime settings: name=value (source), ...` line, source being `flag`, `env` or `default`.
- `.env` is read from `AppSpec.env_root`, never the working directory. It never overrides an existing variable; a
  missing or unreadable file is ignored; it supports `KEY=value`, `export `, single and double quotes and
  ` # comment` on unquoted values; no variable expansion.

### Interactive (guide section 6)

- Ask only when stdin, stdout and stderr are all terminals, the output mode is not `json` and `--all` is absent. A
  script never blocks. `--all` means "ask nothing": with no other selection flag every item runs.
- A setting question is skipped when a flag or variable answered it. A path question offers the variable's value for
  confirmation and is skipped when a flag gave it. Every question maps to one flag and returns it.
- A secret is never echoed and never printed in a command line; a set variable is used without asking. A destructive
  choice defaults to No.
- A cancelled prompt raises `KeyboardInterrupt`. A hint prints above the question, indented two spaces, dim, on the
  same stream as the prompt: `questionary` draws on stdout, so both go there.
- The module asks `Workers` itself, before the source questions (text and validation in guide section 6).
- No subcommand: menu on a local terminal; otherwise, including production, help and exit `2`. The menu asks `What do you want to do?`, lists each
  command's `MenuEntry` title then `Quit` (exit `0`), prints `Equivalent command:  <prog> <args>` (`shlex.join`), and
  runs it once through the same dispatch.
- Checklist: only when asking, with more than one item and no `--only`, `--limit` or source selection flag. Message
  `Which <items>?`, instruction `(space toggles, type to filter)`, `All <items>` first and pre-ticked and it wins over
  individual ticks, entries `<key>  (<label>)`, `j`/`k` off. Nothing ticked exits `1` with
  `no <item> was selected; tick "All <items>" or one or more <items>`.
- After the questions, clear the terminal and print the run plan on stderr, ending with `Command`: program and
  subcommand, the flags the user typed, the answered flags, `--all`, and one `--only <key>` per item picked in the
  checklist (none when all were picked). Secrets are left out; the plan names the variable to set instead.

### Run engine (guide section 7)

- Flags, per-item pseudocode and exit codes: use the tables in guide section 7.
- Order: ask missing roots (only the input root with `--list`); require `--root`, and `--out` unless `--list` (`2` when
  missing), then configure logging; a root that does not exist scans as empty (`1`); scan and apply the source's
  selection, keeping the full roster; `--list` prints and exits (`1` when nothing is found); ask or apply `--only`,
  sort by `run_rank` keeping scan order, apply `--limit`; guards; ask settings and resolve; unless `--no-resume`, leave
  out items `is_complete` accepts; show the plan when anything was asked; run each item; emit events, print the
  summary, return the exit code. When every selected item is complete, run with an empty list and say so (guide
  section 7).
- Per item, in `finally`: seconds, notes, stages; then turn `ok` into `partial` if due; then save the profile; then
  `item_finished`.
- Guards: duplicate keys (`1`), a source flag with no item of its source (`2`), a single-item flag with several (`2`).
  They fail before any item runs.
- `--only`: an exact key match wins, otherwise a case-insensitive substring of label, key or location; repeatable,
  OR-ed. `--fail-fast` stops after the first `failed` item, not `partial`.
- Items run one at a time. `--workers` is parallelism inside an item, applied by the source.
- `execute` only does the work and fills counts, groups and status. The engine alone owns timing, note capture,
  events and error handling.
- A source's `recoverable_errors` fail one item as `ErrorType: message` and the rest run. Any other exception records
  the item as `failed` and propagates.
- The engine fills `stages` from the collected `stage.completed` records and appends any the source added itself. An
  `incomplete` or `failed` record gives `ok=False`; a `skipped` one sets `skipped=True`.
- Ctrl-C is caught once, in `CliApp`, for prompts and runs; exit `130`, no traceback. An interrupted run keeps its
  finished rows and still prints its summary.
- Statuses `ok`, `partial` (result exists, with failed units or a failed or incomplete stage), `failed` (no result).
  An incomplete stage therefore exits `1`. Note policies `EVERY_NOTE` and `ERRORS_ONLY`. Exit `0` clean, `1`
  problems, `2` usage, `130` interrupted.
- An unscoped run counts every skip that needs attention; a run narrowed by `--only` or a selection flag counts only
  skips whose location matches `--only`.

### Output and progress (guide section 8)

- All writing outside prompts goes through `Channel`, built with `machine=True` when the resolved output mode is
  `json`; commands without `--output` use the environment (production is `json`). `status` (stderr) and `result`
  (stdout) are dropped when `machine`; `data` (stdout) is always written; `problem` (stderr) becomes a `WARNING`
  record when `machine`.
- `--help` and usage errors stay plain text in every mode. An explicit `--output live` or `plain` in production is
  honoured and writes human text.
- Every Rich `Console` has `markup=False` and `highlight=False`; dynamic text is passed as `Text`.
- `--output` is `auto`, `live`, `plain`, `json`: use the mode table. `json` draws no screen, always uses the JSON log
  renderer (it wins over `--log-format`) and streams the requested log level instead of the command's floor. The
  engine picks one presentation (a context manager with `run(item, runner)`) and never checks the mode again.
- Work reports progress through the logger, so a library needs no dependency on the module: the record name
  (`stage.started`, `stage.progress`, `stage.completed`, `stage.failed`) is the log message, the listed fields are
  `extra`, on `AppSpec.logger_name` or a child of it. Unknown total: `total` is `None`, no `percent`, the screen
  shows `running`.
- A source takes the reporter from `RunContext.reporter`. A failed stage emits `stage.failed` and then
  `stage.completed` with status `failed`. The reporter draws its own Rich bar only when `LOG_PROGRESS` is unset, stderr
  is a terminal and the environment is local; runs and `json` mode set it to `log`.
- `StageReporter.stage(name, total, unit)` is a context manager yielding a `StageHandle` with `advance(step)` and
  `skip()`. Heartbeat every `max(1, total // 20)` steps or 5 seconds (1 second for the live screen). `LOG_PROGRESS`
  (`log` forces; `0`, `off`, `false`, `none` disable) and `LOG_PROGRESS_INTERVAL`. `logs.LogRouting` writes both into
  the injected `environ`, attaches the listener, mutes the console for the live screen and restores everything on
  exit.
- Run profiles are saved per item under `<item key>/<profile_key>` (a `None` key stores nothing). Follow the guide's
  ETA table and ignore rules. Board state is plain data with an injected clock.

### Visual style (guide section 9)

- Colors, glyphs, layout measures and number formats: take them from the tables in guide section 9, as named
  constants. `Theme.standard()` builds the theme; Rich and `questionary` styles both derive from it.
- Named ANSI colors only. Color is never the only signal: every state also has a glyph or a word.
- One function maps a report to its mark; the dashboard and the summary both call it.

### Reports (guide section 10)

- Dashboard, plain-line and summary shapes and section order are as shown there. The last dashboard frame stays on
  screen. Cache one spinner per stage, or it never animates.
- One report model feeds the wide and narrow layouts: same headings, order and columns. The columns are fixed; only
  the `Vocabulary` words change, on the dashboard too (`done_header`). `Problems` appears only when there is one.
- Below 100 columns the summary is plain text.

### Logging and events (guide section 11)

- Handlers: console on stderr (requested level in `json` mode, production or `--verbose`, otherwise the command's
  floor), optional `--log-file` (requested level, always JSON, parents created) and a collector at `DEBUG` keeping
  warnings, errors and completed stages.
- `APP_ENV` values `local`, `dev`, `development`, `test` are local, anything else production, default local.
  `--environment` beats it and is written back to `environ`. Level and renderer precedence as in the guide. A local
  verbose run forces progress records.
- Redact keys containing `password`, `secret`, `token`, `api_key`, `private_key`, `dsn`, and `argv`; redact path keys
  (`path`, `cwd`, `*_path`). Bind item identity to every record of an item.
- A source states facts through its report; the module never matches log message text to learn them.
- `ProductionEvents` and `StandardEvents(namespace=...)` emit the events in the guide table. Event names and fields
  are a contract: use the guide's names, record them in constants and test them. Write end events in `finally`.

### Writing style (guide section 12)

Questions are short, sentence case, end with `?`. Hints are full sentences stating the consequence. Menu options
start with a verb. Errors are lower case, no final period, name the flag or variable, remedy after `;`. Column headers
upper case, section titles sentence case, events dotted lower case. Use the host's `Vocabulary` words everywhere.
All user text lives in constants with `{item}`, `{items}`, `{unit}` placeholders.

## Do not reproduce (guide section 15)

These are defects or domain ties of the `manuals` CLI:

- domain names instead of host vocabulary;
- timing, events or error handling repeated in each source;
- one method per setting, hand-written help that drifts;
- a traceback on Ctrl-C at the checklist;
- dynamic text parsed as Rich markup, or Rich automatic highlighting;
- `--output json` that emits no JSON locally;
- a narrow summary without the sections of the wide one;
- different marks for a clean row on the dashboard and the wide summary;
- asking the workers question when its variable is set;
- a printed command line that omits the selection;
- `--only` that cannot pick a key that is a substring of another;
- human text from any command in `json` mode;
- an incomplete stage shown as failed live but counted as produced;
- usage errors with the root usage or exit `1`;
- no console script;
- a run profile written by the worked library instead of the engine;
- facts scraped from log messages.

## Tests

- Keep a fake source, a fake terminal and fake clocks in the module's tests, not in the package. No test needs a real
  terminal or network.
- Each behaviour and branch has a test. Never weaken or rewrite a failing test to make it pass.
- The acceptance list in guide section 14 is the minimum: one passing test per item.

## Checks

Run `pytest`, `ruff format --check`, `ruff check` (with complexity 15), `mypy --strict` and `lint-imports`, plus the
project's own gate if it has one. Run `--help` of the host and of each command and read the output. Report every check
you did not run, and never claim one passed without running it. Prompts, the dashboard and colors need a manual look
in a real terminal: say so if you could not do it.

## Definition of done

- [ ] Every gap raised was answered by the user, and the answers are what the code does.
- [ ] Module built bottom up in `<<BUILD_DIR>>`; the layers contract passes; the module holds no domain term.
- [ ] `<<FIRST_HOST>>` runs on it through a console script named like `AppSpec.prog`, without module changes.
- [ ] No subcommand: menu on a local terminal; help and exit `2` otherwise.
- [ ] Nothing is asked with a redirected stream or `--all`.
- [ ] Ctrl-C at any prompt or during a run returns `130` with no traceback; finished rows are reported.
- [ ] Flag beats variable beats `.env` beats fallback, and the source is logged.
- [ ] A bad variable returns `2` and names it; a misspelt one warns.
- [ ] `--list` executes nothing.
- [ ] `--only` with an exact key selects only that item.
- [ ] Each guard fails before any item executes.
- [ ] A recoverable error fails one item and the rest run.
- [ ] `--output json` emits only JSON log records.
- [ ] A `json` run of any command writes no human text, apart from `--help` and usage errors.
- [ ] `[/x]` in a path or error message is printed literally.
- [ ] Narrow and wide summaries have the same sections.
- [ ] The printed `Command` line repeats the run.
- [ ] The dashboard arithmetic passes with a fake clock.
- [ ] Signatures are keyword-only with no defaults; no `Any`, `print()`, `utils` or inline constants.
- [ ] Nothing listed under "Do not reproduce" is present.
- [ ] All checks pass, or each failure and skipped check is reported.
- [ ] Nothing was committed, pushed or published.

## Final report

Keep it short and include:

1. What was built, with the file paths.
2. Each gap raised, the answer applied, and any new gap or contradiction in the guide (do not edit the guide).
3. Each check run with its result, and each check not run with the reason.
4. Each definition-of-done item that is not met.
5. Every `TODO: verify`.
6. Pending manual steps (terminal check of prompts and dashboard).
7. A suggested Conventional Commits message.
