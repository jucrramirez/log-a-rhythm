# Generic CLI module guide

How to build a reusable, domain-free command-line module with the behaviour and styling of the `manuals` CLI. The module is called `clikit` here; rename it freely.

A host project supplies what it processes and how. The module supplies parsing, configuration, prompts, selection, progress screens, reports, logging, statuses and exit codes.

## Contents

1. [Scope](#1-scope)
2. [Stack](#2-stack)
3. [Package layout](#3-package-layout)
4. [Host contract](#4-host-contract)
5. [Arguments and configuration](#5-arguments-and-configuration)
6. [Interactive behaviour](#6-interactive-behaviour)
7. [Run engine](#7-run-engine)
8. [Output, screens and progress](#8-output-screens-and-progress)
9. [Visual style](#9-visual-style)
10. [Reports](#10-reports)
11. [Logging and events](#11-logging-and-events)
12. [Writing style](#12-writing-style)
13. [Code rules](#13-code-rules)
14. [Build order and acceptance](#14-build-order-and-acceptance)
15. [Differences from the manuals CLI](#15-differences-from-the-manuals-cli)

## 1. Scope

| The module owns | The host owns |
| --- | --- |
| Root parser, dispatch, menu | Program name, commands, menu titles |
| `.env`, settings resolution, `--help` text | Which settings exist |
| Terminal detection, prompts, checklist, run plan | Extra questions |
| Scan-select-run loop, timing, error boundary | Scanning and executing one item |
| Dashboard, plain lines, JSON stream, summary | Stage names and result rows |
| Logging, note capture, redaction | Production event names, if it already has a contract |
| Run profiles and ETA | Where profiles are stored |

Vocabulary: an **item** is one thing a run processes (a package, a file set, a job). A **unit** is the countable work inside an item. A **source** is one kind of item. A **stage** is a named phase of an item.

Out of scope: any parser, database, metric or benchmark logic. A host adds those as commands.

## 2. Stack

| Dependency | Floor | Use |
| --- | --- | --- |
| Python | 3.13 | PEP 695 generics |
| `argparse` | standard library | Parsing |
| `rich` | 15.0.0 | All screens and reports |
| `questionary` | 2.1.1 | All prompts |
| `structlog` | 26.1.0 | Console and JSON renderers over `logging` |
| `pydantic` | 2.14 | Validating stored run profiles |

No Click, Typer, Textual or `python-dotenv`. A host must install a console script whose name equals `AppSpec.prog`.

```toml
[project.scripts]
mytool = "mytool.__main__:HostCli.main"
```

## 3. Package layout

| Package | Scripts | Responsibility |
| --- | --- | --- |
| `model` | `codes`, `items`, `reports`, `vocabulary`, `errors` | Shared types, no behaviour beyond their own rules |
| `config` | `dotenv`, `settings`, `arguments`, `constants` | `.env`, settings, argparse actions |
| `output` | `channel`, `terminal`, `formats`, `theme`, `constants` | Streams, mode detection, formatting, style |
| `progress` | `events`, `reporter`, `stages`, `profile`, `eta`, `constants` | Stage records and time estimates |
| `logs` | `setup`, `collector`, `redaction`, `routing`, `constants` | Handlers, note capture, progress routing |
| `screen` | `board`, `view`, `presentation`, `plain`, `summary`, `constants` | Everything drawn during and after a run |
| `prompt` | `ask`, `menu`, `checklist`, `questions`, `plan`, `constants` | Everything that asks |
| `run` | `source`, `selection`, `engine`, `listing`, `events`, `constants` | The format-neutral loop |
| `app` | `application`, `command`, `run_command`, `constants` | Entry point, dispatch and the run command |

Each package may import only packages below it. `screen` and `prompt` never import each other. Enforce this with an import-linter `layers` contract.

```text
app
run
screen | prompt
logs
progress
output
config
model
```

## 4. Host contract

### Application

```python
# model/vocabulary.py
@dataclass(frozen=True, slots=True)
class Vocabulary:
    item: str
    items: str
    unit: str
    units: str
    done_header: str
    input_label: str
    output_label: str


# app/command.py
@dataclass(frozen=True, slots=True)
class AppSpec:
    prog: str
    description: str
    env_root: Path
    input_variable: str
    output_variable: str
    variable_prefix: str
    logger_name: str
    vocabulary: Vocabulary
    theme: Theme


class Command(Protocol):
    @property
    def name(self) -> str: ...

    @property
    def summary(self) -> str: ...

    @property
    def forwards_unknown_options(self) -> bool: ...

    @property
    def console_floor(self) -> ConsoleFloor: ...

    def add_arguments(self, *, parser: argparse.ArgumentParser) -> None: ...

    def run(self, *, invocation: Invocation) -> ExitCode: ...

    def menu_entry(self) -> MenuEntry | None: ...
```

Lower packages take the individual values they need, never `AppSpec`. `Theme` is in `output/theme`. `Invocation`, also in `app/command`, carries `spec`, `args`, `argv`, `extras`, `parser` (the active subparser), `channel`, `terminal`, `environ`, `monotonic` and `now`.

`CliApp(spec, commands, terminal, environ, monotonic, now)` receives everything from outside. `terminal` is a `TerminalMode`, which holds the three streams. `environ` is a `MutableMapping[str, str]`, `monotonic` is `Callable[[], float]` for elapsed time, `now` is `Callable[[], datetime]` for timestamps. Nothing below it reads `sys`, `os.environ` or a clock. There are two exceptions: `argparse` writes help and usage to the process streams and raises `SystemExit`, which `CliApp.run` turns into its return code, and `questionary` reads and draws on the process streams.

### The run command

The module ships it; hosts do not write their own loop.

```python
class RunCommand:
    def __init__(
        self,
        *,
        name: str,
        summary: str,
        menu_title: str,
        sources: tuple[Source, ...],
        fixed_source: str | None,
        settings: tuple[SettingDeclaration, ...],
        profile_store: ProfileStoreFactory | None,
    ) -> None: ...
```

`fixed_source` presets `--source` for an alias command. `profile_store` builds the store from the output root; `None` turns off profiles and seeded ETA. Its `console_floor` is `WARNINGS`.

### Items

```python
@dataclass(frozen=True, slots=True)
class WorkItem:
    source: str
    key: str
    label: str
    location: Path
    identity: str
    detail: ItemDetail


@dataclass(frozen=True, slots=True)
class SkippedItem:
    source: str
    location: str
    reason: str
    needs_attention: bool


@dataclass(frozen=True, slots=True)
class ScanResult:
    items: tuple[WorkItem, ...]
    skipped: tuple[SkippedItem, ...]
```

`key` is unique and is also where the item's output goes. `detail` is opaque to the module; `ItemDetail.of` returns it as the host's own type or raises.

### Source

```python
class Source(Protocol):
    @property
    def kind(self) -> str: ...

    @property
    def note_policy(self) -> NotePolicy: ...

    @property
    def recoverable_errors(self) -> tuple[type[Exception], ...]: ...

    def scan(self, *, root: Path, args: argparse.Namespace) -> ScanResult: ...

    def execute(self, *, item: WorkItem, report: ItemReport, context: RunContext) -> None: ...

    def is_complete(self, *, item: WorkItem, context: RunContext) -> bool: ...

    def matches(self, *, item: WorkItem, args: argparse.Namespace) -> bool: ...

    def scopes_selection(self, *, args: argparse.Namespace) -> bool: ...

    def run_rank(self, *, item: WorkItem) -> int: ...

    def stage_profile(self) -> StageProfile: ...

    def events(self) -> ProductionEvents: ...

    def add_arguments(self, *, parser: argparse.ArgumentParser) -> None: ...

    def owned_flags(self) -> frozenset[str]: ...

    def single_item_flags(self) -> frozenset[str]: ...

    def questions(self) -> tuple[Question, ...]: ...

    def plan_lines(self, *, args: argparse.Namespace) -> PlanLines: ...
```

`execute` only does the work and fills counts, groups and status. Timing, note capture, events and error handling belong to the engine, so no source repeats them. `is_complete` lets the engine leave out finished items (see [Order of work](#order-of-work)). Items run one at a time; `--workers` is parallelism inside an item, which the source applies.

### Supporting types

```python
# model/items.py
class ItemDetail:
    @classmethod
    def of(cls, *, detail: ItemDetail) -> Self: ...

    @classmethod
    def mismatch(cls) -> Exception: ...


# model/reports.py
@dataclass(frozen=True, slots=True)
class Note:
    level: str
    source: str
    message: str


@dataclass(frozen=True, slots=True)
class StageOutcome:
    name: str
    seconds: float
    detail: str
    ok: bool
    skipped: bool
    reason: str | None


@dataclass(frozen=True, slots=True)
class ResultGroup:
    title: str
    rows: tuple[tuple[str, str], ...]
    problem_rows: tuple[str, ...]


@dataclass(slots=True)
class ItemReport:
    item: WorkItem
    status: Status
    seconds: float
    found_units: int
    done_units: int
    failed_units: int
    resumed_units: int
    stages: list[StageOutcome]
    groups: list[ResultGroup]
    notes: tuple[Note, ...]
    note_policy: NotePolicy
    failure: str | None


@dataclass(slots=True)
class RunReport:
    started_at: datetime
    root: Path
    destination: str
    items: list[ItemReport]
    skipped: tuple[SkippedItem, ...]
    elapsed: float
    interrupted: bool
    scoped: bool
    requested: tuple[str, ...]


# prompt/questions.py and prompt/menu.py
class Question(Protocol):
    def ask(
        self,
        *,
        ask: Ask,
        args: argparse.Namespace,
        selected: Sequence[WorkItem],
        out: Path | None,
    ) -> list[str]: ...


@dataclass(frozen=True, slots=True)
class PlanLines:
    workers_note: str
    rows: tuple[tuple[str, str], ...]


@dataclass(frozen=True, slots=True)
class MenuBuilder(Protocol):
    def __call__(self, *, ask: Ask) -> list[str]: ...


@dataclass(frozen=True, slots=True)
class MenuEntry:
    title: str
    build_argv: MenuBuilder


# progress/profile.py
class RunProfile(BaseModel):
    model_config = ConfigDict(frozen=True)

    schema_version: int
    stage_seconds: dict[str, float]
    total_seconds: float
    resumed_units: int


class ProfileStoreFactory(Protocol):
    def __call__(self, *, root: Path) -> ProfileStore: ...


class ProfileStore(Protocol):
    def load(self, *, key: str) -> RunProfile | None: ...

    def save(self, *, key: str, profile: RunProfile) -> None: ...


# run/source.py
@dataclass(frozen=True, slots=True)
class RunContext:
    args: argparse.Namespace
    settings: ResolvedSettings
    out: Path
    known: tuple[WorkItem, ...]
    selected: tuple[WorkItem, ...]
    reporter: StageReporter


# run/events.py
class ProductionEvents(Protocol):
    def listed(self, *, discovered: ScanResult) -> None: ...

    def nothing_to_run(self, *, discovered: ScanResult, reason: str) -> None: ...

    def run_started(self, *, selected: Sequence[WorkItem], workers: int) -> None: ...

    def item_started(self, *, item: WorkItem) -> None: ...

    def item_finished(self, *, report: ItemReport) -> None: ...

    def run_finished(self, *, report: RunReport) -> None: ...
```

`model/codes.py` holds `ExitCode`, `Status`, `NotePolicy`, `OutputMode` and `ConsoleFloor` (`WARNINGS`, `SILENT`). `SettingKind` and `SettingSource` live in `config/constants`. `TerminalMode(stdin, stdout, stderr)` lives in `output/terminal.py` with `is_interactive()` and `resolve(requested, environment)`.

## 5. Arguments and configuration

### Parser

- One root parser with one subparser per command; `dest="command"`, `metavar="COMMAND"`.
- Flags are grouped: `input`, `execution`, `output`, `selection`, then one group per source.
- Unknown options are errors unless the command forwards them.
- Code that finds bad usage raises `UsageError`. `CliApp` reports it through the active subparser, so usage, prefix and exit code `2` are the same as argparse's own.

| Action | Accepts | Error text |
| --- | --- | --- |
| `PathValue` | Non-empty path, stripped | `path must not be empty; check that the shell variable is set` |
| `PositiveIntValue` | Integer of at least 1 | `value must be an integer`, `value must be at least 1` |
| `IntListValue` | Comma-separated integers of at least 1 | names the flag and the value |

Every path flag uses `PathValue`.

### Settings

A setting is declared once and drives the flag, the variable, the help text, the resolution and the run log.

```python
class SettingDeclaration(Protocol):
    @property
    def name(self) -> str: ...

    def register(self, *, parser: argparse.ArgumentParser) -> None: ...

    def describe(self, *, args: argparse.Namespace, environ: Mapping[str, str]) -> str: ...

    def source(
        self, *, args: argparse.Namespace, environ: Mapping[str, str]
    ) -> SettingSource: ...


class ValueParser[T](Protocol):
    def __call__(self, *, text: str) -> T: ...


class ValueFormatter[T](Protocol):
    def __call__(self, *, value: T) -> str: ...


@dataclass(frozen=True, slots=True)
class Setting[T]:
    name: str
    flags: tuple[str, ...]
    off_flags: tuple[str, ...]
    variable: str | None
    kind: SettingKind
    parse: ValueParser[T]
    show: ValueFormatter[T]
    fallback: T
    help: str

    def read(
        self, *, args: argparse.Namespace, environ: Mapping[str, str]
    ) -> tuple[T, SettingSource]: ...


class ResolvedSettings:
    def __init__(
        self,
        *,
        declarations: tuple[SettingDeclaration, ...],
        args: argparse.Namespace,
        environ: Mapping[str, str],
    ) -> None: ...

    def value[T](self, *, setting: Setting[T]) -> T: ...

    def source(self, *, name: str) -> SettingSource: ...

    def describe(self) -> str: ...
```

Mixed settings are held as `SettingDeclaration`, which `Setting[T]` satisfies. `ResolvedSettings.value(setting=...)` calls `setting.read`, so it returns `T` with no `Any` and no cast. `source(name=...)` returns `flag`, `env` or `default`.

| Kind | Flag | Variable |
| --- | --- | --- |
| `VALUE` | Converted by `parse` | Converted by `parse` |
| `SWITCH` | `flags` store true, `off_flags` store false | `1`, `true`, `yes`, `on` or `0`, `false`, `no`, `off` |
| `LIST` | Repeatable, collected into a tuple | `parse` splits a comma list or a JSON list |

- `register` converts through an `argparse.Action` that calls `parse(text=...)`, not through `type=`.
- Every setting flag has `default=None`, so "not given" differs from "given the default".
- Help text is generated: `<help> (default <value>; <VARIABLE>).` It cannot drift from behaviour.
- Precedence: flag, exported variable, `.env`, fallback.
- A host setting's `variable` starts with `AppSpec.variable_prefix`.
- The module declares two of its own: `--workers` (`<PREFIX>WORKERS`, fallback 1) and `--no-resume` (`<PREFIX>RESUME`, fallback on).
- Path variables are `AppSpec.input_variable` and `output_variable`.
- An invalid variable raises `UsageError` with `VARIABLE: reason`, joined by `; `.
- A variable with the host's prefix that no setting reads warns: `{name} is not a recognised setting and was ignored (check the spelling)`.
- Each run logs one line:

```text
Runtime settings: workers=2 (env), resume=on (default)
```

### `.env`

Read from `AppSpec.env_root`, never the working directory. Never override an existing variable. Ignore a missing or unreadable file. Support `KEY=value`, an `export ` prefix, single and double quotes, and ` # comment` on unquoted values. Do not expand variables.

## 6. Interactive behaviour

### When to ask

Ask only when stdin, stdout and stderr are all terminals, the output mode is not `json`, and `--all` is absent. A script never blocks. `--all` means "ask nothing": with no other selection flag every item runs.

### Two kinds of question

| Kind | Rule | Example |
| --- | --- | --- |
| Setting | Skipped when a flag or variable answered it | workers, switches |
| Path | Offers the variable's value for confirmation; skipped when a flag gave it | input and output roots |

Every question maps to one flag and returns it. A secret is never echoed and never added to the printed flags; if its variable is set, it is used without asking. A destructive choice defaults to No.

### Prompt primitives

`Ask` offers `select`, `confirm`, `text`, `password`, `path` (directories) and `checkbox` (type-to-filter, `j`/`k` off). A cancelled prompt raises `KeyboardInterrupt`. A hint prints above the question, indented two spaces, dim, on the same stream as the prompt. `questionary` draws on stdout, so both go there.

The module asks one setting question itself, from `prompt/questions`, before the source questions: `Workers`, hint `{Units} processed in parallel within one {item}. 1 is safe.`, default 1, validation `enter a whole number of at least 1`.

### Menu

Run the program with no subcommand on a terminal in a local environment to open the menu. Otherwise, including production, print help and exit `2`: production is `json`, where nothing is asked.

1. `What do you want to do?` lists each command's `MenuEntry` title, then `Quit` (exit `0`).
2. The entry asks what it needs and returns an argument list.
3. Print `Equivalent command:  <prog> <args>` with `shlex.join`.
4. Run it through the same dispatch, once.

### Checklist

- Shown when asking, with more than one item and no `--only`, `--limit` or source selection flag.
- Message `Which <items>?`, instruction `(space toggles, type to filter)`.
- `All <items>` is first and pre-ticked, so Enter runs everything. It wins over individual ticks.
- Entries read `<key>  (<label>)`.
- Nothing ticked: `no <item> was selected; tick "All <items>" or one or more <items>` (exit `1`).

### Run plan

After the questions, clear the terminal and print on stderr: input root (bold cyan), source, output, item count, workers with source notes, source rows, then `Command`: the line that repeats this run. It holds the program and subcommand, the flags the user typed, the answered flags, `--all`, and one `--only <key>` per item picked in the checklist (none when all were picked). Secrets are left out; the plan names the variable to set instead.

## 7. Run engine

### Flags

| Flag | Behaviour |
| --- | --- |
| `--root`, `--out` | Input and output roots; `--out` required unless `--list` |
| `--source` | Required; one source per run |
| `--all` | Ask nothing, run everything |
| `--only TEXT` | An exact key match wins; otherwise a case-insensitive substring of label, key or location. Repeatable, OR-ed |
| `--limit N` | First N in run order |
| `--list` | List and exit; `1` when nothing is found |
| `--workers N` | Parallelism inside an item |
| `--no-resume` | Run complete items again |
| `--fail-fast` | Stop after the first `failed` item |
| `--output` | `auto`, `live`, `plain`, `json` |
| `--environment` | `local`, `prod` |
| `--verbose`, `--log-file`, `--log-level`, `--log-format` | Logging |

### Order of work

1. Ask for missing roots; with `--list`, only the input root.
2. Require `--root`, and `--out` unless `--list` (`2` when missing), then configure logging. A root that does not exist scans as empty (`1`).
3. Scan, then apply each source's own selection. Keep the full roster for dependency lookups.
4. With `--list`, print and exit.
5. Ask or apply `--only`; sort by `run_rank`, keeping scan order; apply `--limit`.
6. Guard: duplicate keys (`1`), a source flag with no item of its source (`2`), a single-item flag with several (`2`).
7. Ask run settings and resolve them.
8. Unless `--no-resume`, leave out items for which `is_complete` is true.
9. Show the plan, when anything was asked.
10. Run each item under the chosen presentation.
11. Emit events, print the summary, return the exit code.

When every selected item is already complete, run with an empty list: events and summary are the normal ones with zero items, plus `every selected {item} is already complete; use --no-resume to run again`. The exit code follows the normal rules.

To know which source flags the user typed, register them again on a probe parser with every default set to `argparse.SUPPRESS`.

### Per item

```text
report = ok
start collector, clock, item_started
try execute
  recoverable error -> failed, "ErrorType: message"
  KeyboardInterrupt -> failed, "interrupted", re-raise
  any other exception -> failed, "ErrorType: message", re-raise
finally:
  seconds, notes, stages
  status ok and (failed units or a failed or incomplete stage) -> partial
  save profile
  item_finished
```

Any other exception is a bug and propagates, after the item is recorded as failed. The engine fills `stages` from the collected `stage.completed` records and appends any the source added itself. An `incomplete` or `failed` record gives `ok=False`; a `skipped` one sets `skipped=True`.

### Statuses, policy and exit codes

| Status | Meaning |
| --- | --- |
| `ok` | Everything finished |
| `partial` | A result exists, with failed units or incomplete stages |
| `failed` | No result |

`NotePolicy.EVERY_NOTE` fails a run on any warning or error; `ERRORS_ONLY` on `ERROR` and `CRITICAL`. An item fails the run on a failure, a blocking note, failed units, a failed or skipped stage, or a problem row. `has_problems` also counts non-blocking notes and drives the `!!` mark.

| Exit | Name | When |
| --- | --- | --- |
| 0 | `CLEAN` | Nothing needs attention |
| 1 | `PROBLEMS` | A failed item or check, nothing matched, empty checklist, duplicate keys |
| 2 | `USAGE` | Bad command line or configuration |
| 130 | `INTERRUPTED` | Ctrl-C |

`CliApp` catches `KeyboardInterrupt` once, for prompts and runs alike, and returns `130` with no traceback. An interrupted run still prints its summary.

Skipped items: an unscoped run counts every skip that needs attention. A run narrowed by `--only` or a selection flag counts only skips whose location matches `--only`; the rest are information.

## 8. Output, screens and progress

### Channel

All writing outside prompts goes through `Channel`, built with `machine=True` when the resolved output mode is `json`. Commands without `--output` use the environment: production is `json`.

| Method | Stream | When `machine` |
| --- | --- | --- |
| `status` (plan, screens) | stderr | dropped |
| `result` (summary, listing, reports) | stdout | dropped; events carry the facts |
| `data` (machine-readable output of a command) | stdout | written |
| `problem` (errors, nothing matched) | stderr | logged as `WARNING` |

`--help` and usage errors stay plain text in every mode. An explicit `--output live` or `plain` in production is honoured and writes human text.

Build every Rich `Console` with `markup=False` and `highlight=False`, and pass dynamic text as `Text`. Brackets in a path or error message are then printed, not interpreted.

### Modes

| `--output` | Terminal | Not a terminal |
| --- | --- | --- |
| `live` | live | plain |
| `plain` | plain | plain |
| `json` | json | json |
| `auto`, production | json | json |
| `auto`, local | live | plain |

`json` draws no screen, always uses the JSON log renderer (it wins over `--log-format`) and streams the requested log level instead of the command's floor. A presentation is a context manager with `run(item, runner)`; the engine picks one and never checks the mode again.

### Progress records

Work reports progress through the logger, so a library needs no dependency on the module. The record name is the log message and the fields are passed as `extra`, on the logger named `AppSpec.logger_name` or a child of it. With an unknown total, `total` is `None`, there is no `percent`, and the screen shows `running`.

| Record | Fields |
| --- | --- |
| `stage.started` | `stage`, `unit`, `total`, `status` |
| `stage.progress` | `stage`, `unit`, `current`, `total`, `percent`, `elapsed_seconds` |
| `stage.completed` | `stage`, `unit`, `current`, `total`, `status` (`ok`, `incomplete`, `failed`, `skipped`), `elapsed_seconds` |
| `stage.failed` | `stage`, `unit`, `error_type`, `error`, `elapsed_seconds` |

A failed stage emits `stage.failed` with the error and then, from the same `finally`, `stage.completed` with status `failed`.

A source takes the reporter from `RunContext.reporter`. `StageReporter.stage(name, total, unit)` is a context manager that emits them and yields a `StageHandle` with `advance(step)` and `skip()`. A heartbeat is due every `max(1, total // 20)` steps or after 5 seconds; the live screen asks for 1 second. `LOG_PROGRESS` set to `log` forces records; `0`, `off`, `false` or `none` disable them; `LOG_PROGRESS_INTERVAL` sets the seconds. `logs.LogRouting` writes both into the injected `environ`, attaches the listener, mutes the console for the live screen, and restores everything on exit.

The reporter draws a Rich bar only when `LOG_PROGRESS` is unset, stderr is a terminal and the environment is local. `LogRouting` sets it to `log` for every run presentation, and `CliApp` sets it to `log` whenever the resolved mode is `json`. The bar goes to stderr: state (`...`, `OK`, `FAIL`), description, bar, `done/total`, percent, elapsed. A single-step stage shows a spinner in place of the bar.

### Stage profile

```python
@dataclass(frozen=True, slots=True)
class StageSpec:
    event_name: str
    label: str
    profile_name: str | None


@dataclass(frozen=True, slots=True)
class StageProfile:
    stages: tuple[StageSpec, ...]
    progress_stage: str | None
    profile_key: str | None
    shown_unit: str | None
```

The screen shows listed stages plus every record whose unit equals `shown_unit`.

### Run profile and ETA

The engine saves per item through the host's `ProfileStore`, under `<item key>/<profile_key>`: `schema_version`, stage wall times, total wall time and `resumed_units`. A `profile_key` of `None` stores nothing.

| Case | Estimate |
| --- | --- |
| Running, with profile | Unfinished stages (progress stage scaled by the share left) times calibration |
| Running, no profile | `elapsed × (1 − fraction) / fraction` |
| Queued, with profile | Profile wall time times calibration |
| Queued, no profile | Mean of items finished in this run |
| Any part unknown | `estimating` |

Calibration is actual over profiled time, 1.0 until there is evidence. Ignore a profile that is missing, invalid, of another schema version, or from a resumed run.

## 9. Visual style

### Theme

`Theme` holds every color and glyph; `Theme.standard()` builds this one. Rich and `questionary` styles both derive from it, so a run reads as one screen.

| Role | Rich | Prompt | Used for |
| --- | --- | --- | --- |
| muted | `bright_black` | `ansibrightblack` | labels, headers, hints, queued |
| identity | `bold cyan` | `cyan bold` | input root, answers, highlighted choice |
| section | `bold` | `bold` | section titles, questions |
| success | `bold green` | `green` | finished, ticked |
| active | `yellow` | `yellow bold` | running, prompt mark |
| attention | `yellow` | | warnings |
| failure | `red` | | failures, failed counts above zero |
| info | `dim` | | informational lines |

Named ANSI colors only. Color is never the only signal.

| Glyph | Meaning |
| --- | --- |
| `▶` | Prompt mark, pointer, running item |
| `✔` | Finished cleanly |
| `✘` | Failed stage |
| `!!` | Failed (red) or needs attention (yellow) |
| `ok` | Finished cleanly, in the narrow layout |
| `--` | Skipped item in a listing |
| `dots` | Spinner |
| `·` | Separator |
| `…` | Truncation |

One function maps a report to its mark, and both the dashboard and the summary call it.

### Layout

| Property | Value |
| --- | --- |
| Tables | `Table.grid(padding=(0, 2))`, no borders |
| Label column | muted, `min_width=11` |
| Value column | `no_wrap`, `overflow="ellipsis"` |
| Mark column | width 2 |
| Name column | `min_width=26` |
| Numeric columns | right-aligned, `min_width=7` |
| Section titles | preceded by a blank line |
| Progress bar | 32 characters |
| Refresh | 4 per second |
| Narrow threshold | below 100 columns, use plain text |
| Detail column | `max(16, width - 70 - 14)` |

### Formats

| Value | Format |
| --- | --- |
| Counts | `1,204` |
| Elapsed, ETA, stage durations on the dashboard | `42.1s`, `18m 04s`, `1h 02m` |
| Durations in tables and plain lines | `42.1s` |
| Report start | `YYYY-MM-DD HH:MM:SS` |
| Line timestamps | ISO 8601 with offset, to the second |
| Percent | `42%` on the dashboard, `33.2%` in plain lines |

## 10. Reports

### Dashboard

```text
<Input>      <root>
<Output>     <destination>
<Items>      12

Overall      ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
             5/12 · 42% · elapsed 18m 04s · ETA 24m 10s

Done
    NAME                 <done_header>   FAILED     TIME  WARNINGS
✔   <key>                      1,204        0   372.0s

Running
▶   <key>
✔   <stage>                                                     0.4s
⠋   <stage>              ━━━━━━━━━━━━━━━━        612/1,071  57%

Queued  7 waiting
```

The final frame stays on screen. Cache one spinner per stage, or it never animates.

### Plain lines

```text
<time> INFO  <item> 1/12 start <key>
<time> INFO  stage    <name padded to 24> start
<time> INFO  stage    <name>              400/1204 33.2%
<time> INFO  stage    <name>              ok 0.4s
<time> ERROR <item> 2/2 failed <key> 0 done 0 failed 0.0s
```

### Summary

1. Header: input root, `Started`, output, item count.
2. Item table: mark, `NAME`, `<UNITS>`, `<done_header>`, `FAILED`, `STAGES` (produced over attempted), `TIME`, `DETAIL`. These columns are fixed; only the vocabulary words change, on the dashboard too.
3. `Totals`: `Complete x/y`, failed items, found units, done units, failed units.
4. `info` lines for non-problem skips.
5. `Problems`, only when there is one: interrupt, skipped items, then per item `<item>`, `stage`, `result` and each note as `error` or `warning`.
6. `Completed in Xs` and the output.

One report model feeds the wide and narrow layouts, so headings, order and columns match. A column header means the same thing on every screen.

`DETAIL` is the failure, else result groups as `label=value` pairs with flags in parentheses, joined by `; `. A result group has a `title`, `rows` of `(label, value)` where an empty value is a flag, and `problem_rows`.

### Listing and single item

```text
N <items> under <root>

  <identity> <location>
  --  <location>: <reason>
```

A command that runs one item shows: header, `Stages` (mark, name, time, detail), `Results` (counts and groups), `Problems`, `Completed in Xs`, output path.

## 11. Logging and events

| Handler | Level |
| --- | --- |
| Console (stderr) | `json` mode, production or `--verbose`: requested. Otherwise the command's floor |
| File (`--log-file`) | Requested, always JSON, parents created |
| Collector | `DEBUG`; keeps warnings, errors and completed stages |

- `APP_ENV` values `local`, `dev`, `development`, `test` are local; anything else is production. Default local. `--environment` beats it and is written back to `environ`.
- Level: `--log-level`, `LOG_LEVEL`, else `DEBUG` local and `INFO` production. The logger is at least `INFO` so reports see events.
- Renderer: `--log-format`, `LOG_FORMAT`, else console local and JSON production.
- A local verbose run forces progress records, so bars and lines do not compete.
- `bind_log_context` adds item identity to every record of an item.
- Redact keys containing `password`, `secret`, `token`, `api_key`, `private_key`, `dsn`, and `argv`. Redact path keys (`path`, `cwd`, `*_path`).
- A source states facts through its report, never by having the module match log message text.

`ProductionEvents` has `listed`, `nothing_to_run`, `run_started`, `item_started`, `item_finished` and `run_finished`. `StandardEvents(namespace=...)` implements it:

| Event | Fields |
| --- | --- |
| `<ns>.started` | `items`, `workers` |
| `<ns>.item.started` | `source`, `key`, `label`, `identity` |
| `<ns>.item.finished` | `key`, `status`, `found_units`, `done_units`, `failed_units`, `resumed_units`, `elapsed_seconds` |
| `<ns>.item.completed`, `<ns>.item.needs_attention` | `source`, `key`, `identity`, `status`, `found_units`, `done_units`, `failed_units`, `stages`, `failure`, `notes` |
| `<ns>.completed`, `<ns>.completed_with_problems` | `items`, `complete_items`, `failed_items`, `found_units`, `done_units`, `failed_units`, `elapsed_seconds`, `interrupted` |
| `<ns>.item.discovered` | `source`, `key`, `location` |
| `<ns>.item.skipped` | `source`, `location`, `reason`, `needs_attention` |
| `<ns>.discovery.completed` | `items`, `skipped` (counts) |
| `<ns>.failed` | `reason`, `skipped` (count) |

`location` is relative to the input root. `stages` and `notes` are lists of the `StageOutcome` and `Note` fields.

Events are a contract: changing a name or field breaks consumers. Write end events in `finally`.

## 12. Writing style

| Element | Rule | Example |
| --- | --- | --- |
| Question | Sentence case, short, ends with `?` | `Drop the tables first?` |
| Hint | Full sentence stating the consequence | `No appends to what already exists.` |
| Menu option | Verb first | `Parse deliveries` |
| Error | Lower case, no period, names the flag or variable, remedy after `;` | `no item was selected; tick ...` |
| Flag help | Sentence with a period; default and variable in parentheses | generated |
| Column header | Upper case | `FAILED` |
| Section title | Sentence case | `Totals` |
| Event | Dotted lower case | `batch.item.finished` |

Use the `Vocabulary` words everywhere; never mix synonyms. All user text lives in constants, with `{item}`, `{items}`, `{unit}` placeholders.

## 13. Code rules

- Keyword-only signatures; no parameter or field defaults; no `Any`; no `print()`.
- No import-time I/O. No `utils` module. No pass-through wrappers.
- Constants, enums and errors in dedicated scripts; at most 8 scripts per package.
- `Protocol` for host seams; frozen slotted dataclasses for records, mutable ones only for reports and board rows.
- Inject streams, environment and both clocks.
- Docstring every module, class and method.
- `mypy --strict`, ruff, functions at most 80 lines, complexity at most 15.

## 14. Build order and acceptance

Build one package at a time, bottom up, test first: `model`, `config`, `output`, `progress`, `logs`, `screen`, `prompt`, `run`, `app`, then an example host with a folder-scanning source.

Keep a fake source and a fake terminal in the module's tests, not in the package. Done means each of these has a passing test:

1. No subcommand: menu on a local terminal, help and `2` otherwise.
2. Nothing is asked with a redirected stream or `--all`.
3. Ctrl-C at any prompt or during a run returns `130` with no traceback; finished rows are reported.
4. Flag beats variable beats `.env` beats fallback, and the source is logged.
5. A bad variable returns `2` and names it; a misspelt one warns.
6. `--list` executes nothing.
7. `--only` with an exact key selects only that item.
8. Each guard fails before any item executes.
9. A recoverable error fails one item and the rest run.
10. `--output json` emits only JSON log records.
11. A `json` run of any command writes no human text, apart from `--help` and usage errors.
12. `[/x]` in a path or error message is printed literally.
13. Narrow and wide summaries have the same sections.
14. The printed `Command` line repeats the run.
15. The dashboard arithmetic passes with a fake clock.
16. The import-linter layers contract holds.

## 15. Differences from the manuals CLI

Behaviour and styling are the same except where the original has a defect or a domain tie.

| Area | Manuals CLI | `clikit` |
| --- | --- | --- |
| Names | delivery, corpus, artifact root, parsed | item, input, output, host vocabulary |
| Per-source runner code | Timing, events and errors repeated | Owned by the engine |
| Settings | One method per knob, hand-written help | Declared once, help generated |
| Ctrl-C at the checklist | Traceback | `130` |
| Text with brackets | Parsed as markup | Printed as is |
| Rich automatic highlighting | On for printed lines | Off; only theme styles apply |
| `--output json` locally | No JSON | JSON |
| Narrow summary | No `Problems` heading | Same sections as wide |
| Clean row in wide summary | `ok` | `✔`, as on the dashboard |
| Workers question with variable set | Asked | Skipped |
| Flags line | Omits selection | Full repeatable command |
| `--only` | Substring | Exact key wins, then substring |
| `json` mode | Some commands print text | No command does |
| Incomplete stage | Shown as failed live, counted as produced | Item is `partial`, exit `1` |
| Usage errors in code | Root usage, some exit `1` | Subcommand usage, `2` |
| Console script | None | Required |
| Run profile | Written by the parser library | Written by the engine |
| Catalog facts | Matched from log messages | Returned by the source |
