---
name: mesoscope-vr-cli-reference
description: >-
  Documents the human-facing `sle mesoscope` command group. Covers all sixteen Click nodes and all thirty-three options
  with their short form, long form, type, default, and required or flag status, the MCP tool to which each command maps,
  and the per-command failure modes. Use when a user asks what an `sle mesoscope` command or option does, or when a run
  or maintenance command must be prepared for an experimenter. Use it also when the MCP server is unavailable and the
  user must be told what to run by hand.
user-invocable: false
---

# Mesoscope-VR CLI reference

> **The `sle mesoscope` CLI is a HUMAN-FACING tool. You MUST never invoke it.** Print the command, ask the user to run
> it, and ask them to paste the output back.

**The one exemption** is `--help`. `sle mesoscope --help` and `sle mesoscope COMMAND --help` may be run, and no other
`sle mesoscope` invocation is exempt. `experiment:experiment-mcp-environment-setup` owns the `sle --help` smoke test.

---

## Scope

**Covers:**
- The complete `sle mesoscope` command surface: every Click node, its purpose, and the MCP tool to which it maps
- Every declared option: short form, long form, type, default, required or flag status, and effect
- Per-command failure modes, the exception each raises, and the guard order inside each command body
- Which commands have no MCP equivalent, which MCP tools have no CLI equivalent, and where paired surfaces differ
- What to tell a user to run when the MCP server cannot be restored in this session

**Does not cover:**
- The system-agnostic `sle` root, the `sle mcp` command, and the `sle get` surface. Owned by
  `experiment:cli-reference`.
- What a runtime does once a command starts: the state machine, the two GUIs, the per-mode logic, threshold seeding,
  and the pre-start checkpoint. Owned by `/mesoscope-vr-runtime`.
- The system configuration YAML field schema the `configure system` command writes. Owned by `/mesoscope-vr`.
- The experiment configuration field schema the `configure experiment` command writes. Owned by
  `/mesoscope-vr-experiment-schema`.
- The session descriptor and hardware-state schemas the descriptor tools carry. Owned by `/mesoscope-vr-session-schema`.
- The Zaber and mesoscope-objective position schemas the four position tools carry. Owned by `/mesoscope-vr-snapshots`.
- The shared preprocessing, transfer, and purge primitives behind `preprocess`, `delete`, and `migrate`. Owned by
  `experiment:data-management`.
- Diagnosing why an MCP server is down, and the response envelope its tools return. Owned by
  `experiment:experiment-mcp-environment-setup` for `sle` and by `assets:assets-mcp-environment-setup` for `slsa`.

**Handoff rules:** If the user wants a configuration or data-management operation performed rather than explained, use
the MCP tool and invoke the owning skill. If the MCP tools are unavailable, invoke the environment-setup skill that
owns the blocked tool's server first, and fall back to the handoff table below only after the server cannot be
restored. Every `run` subcommand and `maintain` is handed to the experimenter regardless of server health.

---

## Agent requirements

You MUST answer CLI questions from this skill or from `sle mesoscope COMMAND --help`, never from memory. When a user's
report disagrees with this reference, ask them to run that help command and read the installed build's answer.

**The `run` subcommands and `maintain` drive real laboratory hardware.** They actuate the water valve, the gas puff
valve, the wheel brake, the Zaber motors, and the mesoscope, with a head-fixed animal on the rig. `window-checking` is
the narrower case, because it starts no microcontrollers and therefore reaches only the Zaber motors, the mesoscope, and
the face camera. They are operated by an experimenter standing at the rig. `lick-training`, `run-training`,
`experiment`, and `maintain` each open a blocking control GUI, while `window-checking` blocks on terminal prompts
instead. Every one of them expects a human at the keyboard. You MUST explain and prepare these commands, print the exact
command line the experimenter types, and never execute one. This holds even when the user asks you to start a session
for them.

Your own path for everything that has an MCP equivalent is the MCP tool. Reach for `check_mesoscope_bridge_tool`,
`check_system_mounts_tool`, `validate_system_configuration_tool`, `preprocess_session_tool`, `delete_session_tool`, and
`migrate_animal_tool` rather than printing the paired command, and print a command line only for a surface no tool
covers, or after the server is confirmed unrecoverable.

The CLI refuses an AI agent's call to every command that maps to an MCP tool, with a PermissionError that names the
replacing tools, before the command does any work. Help requests and the commands that map to no MCP tool pass the
guard, and the rule above still forbids running the hardware commands. Prefix a single call with `ATARAXIS_AGENT_CLI=1`,
as in `ATARAXIS_AGENT_CLI=1 sle mesoscope check-mounts`, only when the user explicitly instructs you to use the CLI or
`/experiment-mcp-environment-setup` is unable to restore the server.

---

## Command surface

The group declares sixteen Click nodes, those being the `mesoscope` group, the `configure` and `run` subgroups, and
thirteen leaf commands. `interfaces/entry_points.py::_register_subcommands` attaches the group to the top-level `sle`
group, so every node below is reached as `sle mesoscope ...`. Every node lives in `interfaces/mesoscope_vr.py`.

| Click node                           | Kind    | Purpose                                                               | MCP equivalent                            |
|--------------------------------------|---------|-----------------------------------------------------------------------|-------------------------------------------|
| `sle mesoscope`                      | group   | Entry point for the system. Dispatches and prints the listing         | None, dispatch only                       |
| `sle mesoscope configure`            | group   | Dispatches the two configuration file authoring commands              | None, dispatch only                       |
| `sle mesoscope configure system`     | command | Writes the default system configuration file to the working directory | `write_system_configuration_tool`         |
| `sle mesoscope configure experiment` | command | Builds an experiment configuration from a named task template         | `create_experiment_from_vr_template_tool` |
| `sle mesoscope maintain`             | command | Opens the hardware maintenance GUI. Acquires no data                  | None, and none is possible                |
| `sle mesoscope check-bridge`         | command | Probes the ScanImagePC `runAcquisition` MQTT control loop             | `check_mesoscope_bridge_tool`             |
| `sle mesoscope check-mounts`         | command | Verifies every filesystem path the active configuration declares      | `check_system_mounts_tool`                |
| `sle mesoscope validate-config`      | command | Validates the active configuration and its DeepLabCut project         | `validate_system_configuration_tool`      |
| `sle mesoscope run`                  | group   | Parses the four session identifiers its four subcommands share        | None, dispatch only                       |
| `sle mesoscope run window-checking`  | command | Runs the cranial window quality session                               | None, and none is possible                |
| `sle mesoscope run lick-training`    | command | Runs the lick training session                                        | None, and none is possible                |
| `sle mesoscope run run-training`     | command | Runs the run training session                                         | None, and none is possible                |
| `sle mesoscope run experiment`       | command | Runs the named experiment session                                     | None, and none is possible                |
| `sle mesoscope preprocess`           | command | Preprocesses one locally stored session's data                        | `preprocess_session_tool`                 |
| `sle mesoscope delete`               | command | Purges one session from every acquisition and storage machine         | `delete_session_tool`                     |
| `sle mesoscope migrate`              | command | Moves one animal's sessions from a source project to a target project | `migrate_animal_tool`                     |

`configure system` is paired rather than equivalent, because the CLI writes a defaults-only file where the tool writes
a caller-supplied payload. The divergence table below states the difference. `create_experiment_from_vr_template_tool`
is the one equivalent above that lives on the `slsa` server, and the Mesoscope-VR tool module on the `sle` server
registers every other one. See `/mesoscope-vr-runtime` for what each `run` subcommand and `maintain` then does once the
command starts.

**Note on `-h`:** the group sets `context_settings` to `{"max_content_width": 120}` alone, leaving Click's
`help_option_names` at its `["--help"]` default, so `-h` is never a help alias. No node in this group binds `-h` to an
option either, so `-h` aborts on the unknown option at exit code 2. Every node inherits the 120-character content
width from the group's context, so every `--help` rendering wraps at that width.

---

## Option reference

The group declares thirty-three options across eight nodes. "Required" means Click rejects the invocation without the
option at exit code 2. "Optional" with a `None` default means Click accepts the omission and something downstream
decides what the omission means.

### `sle mesoscope configure system`

Declares no options. The command writes the Mesoscope-VR defaults and binds the host-machine to this acquisition
system, with nothing to parameterize.

### `sle mesoscope configure experiment`

| Short | Long                     | Type    | Default    | Form     | Effect                                                              |
|-------|--------------------------|---------|------------|----------|---------------------------------------------------------------------|
| `-p`  | `--project`              | `str`   | (required) | required | The project under whose configuration directory the file is written |
| `-e`  | `--experiment`           | `str`   | (required) | required | The experiment name, used as the stem of the created file           |
| `-t`  | `--template`             | `str`   | (required) | required | The task template filename stem, given without the `.yaml` suffix   |
| `-sc` | `--state-count`          | `int`   | `1`        | optional | The number of default-valued runtime states to generate             |
| none  | `--reward-size`          | `float` | `5.0`      | optional | Default lick-trial water reward volume, in microliters              |
| none  | `--reward-tone-duration` | `int`   | `300`      | optional | Default lick-trial reward tone duration, in milliseconds            |
| none  | `--puff-duration`        | `int`   | `100`      | optional | Default occupancy-trial gas puff duration, in milliseconds          |
| `-f`  | `--force`                | flag    | `False`    | flag     | Replaces an existing configuration file at the destination          |

The three duration and volume options carry no short form at all, so the long form is the only way to give them. Every
defaulted option declares `show_default=True`, so `--help` prints the value above. `-f` reaches the library as its
`overwrite` argument and is the only way to replace an existing file.

### `sle mesoscope maintain`, `check-bridge`, `check-mounts`, and `validate-config`

None of the four declares an option. Each takes its entire input from the active system configuration file.

### `sle mesoscope run` group options

| Short | Long              | Type    | Default | Form     | Effect                                                   |
|-------|-------------------|---------|---------|----------|----------------------------------------------------------|
| `-u`  | `--user`          | `str`   | `None`  | optional | The ID of the user supervising the session               |
| `-p`  | `--project`       | `str`   | `None`  | optional | The name of the project to which the animal belongs      |
| `-a`  | `--animal`        | `str`   | `None`  | optional | The ID of the animal undergoing the session              |
| `-w`  | `--animal-weight` | `float` | `None`  | optional | The animal's weight in grams at the start of the session |

**All four are parsed on the group**, so they must be supplied **before** the subcommand name, as in
`sle mesoscope run -u <user> -p <project> -a <animal> -w <grams> lick-training`. Click itself requires none of them.
The group callback bundles them into a frozen `_SharedSessionParameters` on the Click context, and each subcommand
demands only what its session consumes, which is why `window-checking` runs without `-w`.

### `sle mesoscope run window-checking`

Declares no options of its own. It consumes `-u`, `-p`, and `-a` from the group, and ignores `-w`.

### `sle mesoscope run lick-training`

| Short  | Long                   | Type    | Default | Form     | Effect                                                           |
|--------|------------------------|---------|---------|----------|------------------------------------------------------------------|
| `-t`   | `--maximum-time`       | `int`   | `None`  | optional | Session cap in minutes. Help text states a 20 minute fallback    |
| `-min` | `--minimum-delay`      | `int`   | `None`  | optional | Minimum seconds between two rewards. Help text states 6 seconds  |
| `-max` | `--maximum-delay`      | `int`   | `None`  | optional | Maximum seconds between two rewards. Help text states 18 seconds |
| `-v`   | `--maximum-volume`     | `float` | `None`  | optional | Water cap in milliliters. Help text states 1.0 mL                |
| `-ur`  | `--unconsumed-rewards` | `int`   | `None`  | optional | Unconsumed reward ceiling. Help text states 1, and `0` lifts it  |

### `sle mesoscope run run-training`

| Short  | Long                   | Type    | Default | Form     | Effect                                                              |
|--------|------------------------|---------|---------|----------|---------------------------------------------------------------------|
| `-t`   | `--maximum-time`       | `int`   | `None`  | optional | Session cap in minutes. Help text states a 40 minute fallback       |
| `-is`  | `--initial-speed`      | `float` | `None`  | optional | Starting speed threshold in cm/s. Help text states 0.8 cm/s         |
| `-id`  | `--initial-duration`   | `float` | `None`  | optional | Starting duration threshold in seconds. Help text states 1.5 s      |
| `-it`  | `--increase-threshold` | `float` | `None`  | optional | Water in mL that triggers a threshold step. Help text states 0.1 mL |
| `-ss`  | `--speed-step`         | `float` | `None`  | optional | Speed threshold step in cm/s. Help text states 0.05 cm/s            |
| `-ds`  | `--duration-step`      | `float` | `None`  | optional | Duration threshold step in seconds. Help text states 0.1 s          |
| `-v`   | `--maximum-volume`     | `float` | `None`  | optional | Water cap in milliliters. Help text states 1.0 mL                   |
| `-mit` | `--maximum-idle-time`  | `float` | `None`  | optional | Below-threshold grace in seconds. Help text states 0.3 s            |
| `-ur`  | `--unconsumed-rewards` | `int`   | `None`  | optional | Unconsumed reward ceiling. Help text states 1, and `0` lifts it     |

**`-id` on this command is `--initial-duration`, a float in seconds.** It is not a job or session identifier, and no
node in this group takes one.

### `sle mesoscope run experiment`

| Short | Long                   | Type  | Default    | Form     | Effect                                                          |
|-------|------------------------|-------|------------|----------|-----------------------------------------------------------------|
| `-e`  | `--experiment`         | `str` | (required) | required | The name of the experiment configuration to carry out           |
| `-ur` | `--unconsumed-rewards` | `int` | `None`     | optional | Unconsumed reward ceiling. Help text states 1, and `0` lifts it |

`-e` is the only required option on any `run` subcommand, and it names a configuration that `configure experiment` or
`create_experiment_from_vr_template_tool` wrote.

### `sle mesoscope preprocess` and `sle mesoscope delete`

| Short | Long             | Type         | Default    | Form     | Effect                                           |
|-------|------------------|--------------|------------|----------|--------------------------------------------------|
| `-sp` | `--session-path` | `click.Path` | (prompted) | required | The session directory to preprocess or to remove |

Both commands declare the identical option, typed
`click.Path(exists=True, file_okay=False, dir_okay=True, path_type=Path)`, marked `required=True`, and carrying a
`prompt=` string. The `prompt=` means an omitted `-sp` opens an interactive prompt rather than aborting, so the command
blocks on a human instead of exiting 2. Click rejects a path that does not exist and a path that is a file.

### `sle mesoscope migrate`

| Short | Long            | Type  | Default    | Form     | Effect                                                   |
|-------|-----------------|-------|------------|----------|----------------------------------------------------------|
| `-s`  | `--source`      | `str` | (required) | required | The name of the source project of the migrated data      |
| `-d`  | `--destination` | `str` | (required) | required | The name of the destination project of the migrated data |
| `-a`  | `--animal`      | `str` | (required) | required | The ID of the animal whose sessions are migrated         |

`-d` reaches the library as its `target_project` keyword, so a report quoting `target_project` is naming this option.

### Short forms that collide

The same short form means different things in different commands, so quote the long form whenever one is handed to a
user. `-t` expands to `--template` on `configure experiment` and to `--maximum-time` on both training commands. `-s`
expands to `--source` on `migrate`, while `-sc` and `-sp` are separate options on other commands rather than `-s` with
an argument. `-d` expands to `--destination` on `migrate`, while `-ds` is `--duration-step` on `run-training`. `-p`
means `--project` on both `configure experiment` and the `run` group, and `-e` means `--experiment` on both
`configure experiment` and `run experiment`, so those two carry the same sense throughout the group.

---

## Command behavior and failure modes

### How a failure reaches the user

Three commands catch. `check-bridge` catches every exception its probe raises, and `check-mounts` and `validate-config`
each catch every exception the configuration load raises. All three echo a WARNING and return at exit 0. Every other
failure leaves a Python traceback and a non-zero exit, and the message text identifies the fault, so ask the user to
paste the traceback rather than the exit status.

| Path                                                                | Mechanism                                  | Observable outcome                        |
|---------------------------------------------------------------------|--------------------------------------------|-------------------------------------------|
| A missing required option, or a `-sp` path that is absent or a file | Click's own parameter validation           | Usage message, exit 2                     |
| A `run` subcommand missing an identifier the group did not receive  | `click.UsageError` through `console.error` | Usage message naming the omission, exit 2 |
| Any guard inside a command body                                     | `console.error` raises the named class     | Traceback, non-zero exit                  |
| `check-bridge` meeting any exception at all                         | Caught, echoed at WARNING level            | Warning line, exit 0                      |
| A configuration load failing in `check-mounts` or `validate-config` | Caught, echoed at WARNING level            | Warning line, exit 0                      |

`console.error(message=..., error=X)` raises `X` after logging it, so every guard named in this section terminates the
command. There is no version option, no verbosity option, and no dry-run option anywhere on this surface.

### `configure system` replaces without asking

The command takes no overwrite guard and no confirmation. It writes the Mesoscope-VR defaults over any existing
Mesoscope-VR configuration file, then removes every other acquisition system's configuration file from the same
directory once that write succeeds, so the host-machine belongs to exactly one system. Re-running it on a configured
rig therefore discards the hand-edited hardware parameters the file held. Warn the user before handing it over, and
prefer `write_system_configuration_tool` with the current payload when the goal is editing rather than initializing.

### `configure experiment` guard order

Three guards fire in a fixed order, and each raises uncaught.

| Order | Condition                                              | Raises              |
|-------|--------------------------------------------------------|---------------------|
| 1     | The named project does not exist under the data root   | `ValueError`        |
| 2     | The destination file exists and `-f` was not given     | `FileExistsError`   |
| 3     | The named task template is not in the templates folder | `FileNotFoundError` |

The existence check precedes the template check, so a wrong `-t` on an experiment that already exists reports the file
collision rather than the bad template name. The template error lists every available template stem, which makes a
deliberate bad `-t` on a fresh experiment name the fastest way to enumerate the installed templates.

### `check-bridge` never reports failure as failure

The command wraps `check_mesoscope_bridge()` in a `try/except Exception`. An exception from the call itself, which
includes a missing or wrong-system configuration file and a broker that refuses the connection, is echoed as a WARNING
and the command returns at exit code 0. A successful probe echoes the returned status at SUCCESS when reachable and at
WARNING when not. The user therefore sees two visually similar warnings for two different faults, so ask for the message
text. An unreachable bridge means the operator has not launched `runAcquisition` on the ScanImagePC.

### `check-mounts` and `validate-config` read the configuration and nothing else

Both commands load the active system configuration and report on it, so neither opens a serial port, a camera, or the
MQTT broker, and both are safe to hand to a user at any point in a session's life. A host whose active configuration
belongs to another acquisition system fails at that load, and so does a host that carries no configuration file at all.
Each command catches that failure, echoes `Unable to check the Mesoscope-VR filesystem paths. {exception}` or
`Unable to validate the Mesoscope-VR system configuration. {exception}` at WARNING level, and returns at exit code 0,
while the paired tools return `{"error": ...}` carrying the loader's `TypeError`. A script gating on the exit status
therefore reads a failed load as a healthy rig, so read the echoed line rather than the exit code.

`check-mounts` verifies every filesystem path the configuration declares, covering the platform data root, the mesoscope
acquisition directory, every configured long-term storage destination, the two stored camera GenICam configuration
files, and the DeepLabCut project. Directories are write-probed, and the read-only input files are checked for existence
and read access instead. An optional path left unset reports as not configured and still passes. An unset
`filesystem.mesoscope_directory` reports as both not configured and failed, because this acquisition system requires it,
and an unset platform data root fails the sweep on its own.

`validate-config` runs that same per-path report, turns every failing path into one entry of an issue list, then adds
the DeepLabCut project check. That check reads the project's `config.yaml` and confirms its `Task` field carries the
eye-tracking token. DeepLabCut embeds the field verbatim in the scorer string it appends to every prediction filename,
and session preprocessing accepts a prediction only when the filename carries the token. A project whose `Task` omits
the token aborts the transfer to long-term storage at the very end of a session's preprocessing, so running this command
before the day's first session turns that late failure into an early one. The check runs only on a project path that is
set and resolves, because an unset or unreadable project is already an issue the path report raised. No finding from
either command alters any acquisition behavior.

### The `run` group defers its own requirements

Click requires none of the four group options, so an omission is caught by the subcommand rather than by the parser.
Each `require_*` accessor on `_SharedSessionParameters` raises `click.UsageError` through `console.error` when the
subcommand reads a value the operator omitted, and the message names the exact short and long form to supply. Placing
one of the four after the subcommand name aborts on the unknown option instead, because the subcommand does not declare
it. `window-checking` reads three of the four and never reads `-w`.

### `preprocess` and `delete` are fenced to the local data root

Both commands resolve `get_data_root()` and the supplied path before comparing them, which defeats a `..` segment and
a symlink that would otherwise route an out-of-root session past the check, or refuse an in-root session reached
through a link. A session outside the resolved data root raises `FileNotFoundError` naming both paths. This fences the
commands to sessions on the host-machine, and in particular keeps them off sessions on long-term storage mounts.

`delete` then delegates to `purge_session`, which removes the session from every acquisition machine and every long-term
storage destination with no undo. Whether it prompts depends on the `nk.bin` marker. `purge_session` passes
`require_confirmation=not session_data.raw_data.nk_path.exists()`, and `SessionData.mark_runtime_initialized` clears
that marker as soon as the acquisition runtime initializes. Every session that carries real data therefore raises the
interactive `Permanently delete all data for session <session_name>?` prompt, which locks the terminal until the user
answers and aborts on the default. Only a session that never finished initializing still carries the marker and is
purged with no prompt at all. Never hand this command over without stating that plainly. `delete_session_tool` does not
replace this prompt. It adds an argument guard in front of the same `purge_session` call, so once
`confirm_deletion='yes'` clears that guard the tool reaches the identical prompt. A server process with no interactive
terminal cannot answer it, and the tool reports the failure as an `Error: ` string, while a server started from a
terminal blocks on it until someone answers there. Deleting an initialized session therefore belongs at a terminal on
the host-machine either way.

### `migrate` requires the target project to exist

The command raises `FileNotFoundError` when the target project directory is absent on the host-machine. On a host with
at least one configured long-term storage destination, each session is an isolated unit that removes its in-flight
source-project directory on failure. Re-running the command after fixing the error therefore resumes from the session
that failed rather than starting over. A host with no configured destination migrates on-premises with a move that is
not rolled back. A failure after the move leaves that session under the target project while its record still names the
source project, and a re-run no longer sees it. That case requires manual repair.

---

## How the CLI diverges from the MCP path

The response envelope every tool on the `sle` server returns, and the tri-state confirmation its destructive tools
take, are documented in the `## Response contract` section of `experiment:experiment-mcp-environment-setup`. The one
tool below on the `slsa` server is `create_experiment_from_vr_template_tool`, and the `## Response contract` section of
`assets:assets-mcp-environment-setup` documents its envelope.

### CLI commands with no MCP equivalent

**`maintain` and the four `run` subcommands** are the only commands on this surface with no MCP equivalent. Each blocks
on a human at the rig and drives hardware with an animal on it, so no tool exists and none should. `maintain`,
`lick-training`, `run-training`, and `experiment` block through a control GUI, and `window-checking` blocks through
terminal prompts. These are the experimenter's commands. `configure experiment` pairs with
`create_experiment_from_vr_template_tool`, which `assets:experiment-configuration` owns, so an agent asked to create an
experiment configuration calls that tool rather than handing the command to a user.

### MCP tools with no CLI equivalent

The Mesoscope-VR tool module registers fifteen tools, of which seven pair with a command. The remaining eight have no
CLI surface at all. `configure experiment` pairs with a tool on the `slsa` server instead, which brings the divergence
table below to eight rows.

| Tool                                        | What the CLI cannot do                                                  |
|---------------------------------------------|-------------------------------------------------------------------------|
| `read_system_configuration_tool`            | Read the active system configuration back as a structured payload       |
| `verify_camera_configuration_tool`          | Diff each camera's live GenICam nodes against its stored configuration  |
| `describe_system_configuration_schema_tool` | Return the recursive field description of the configuration dataclasses |
| `read_session_zaber_positions_tool`         | Read a session's stored Zaber motor positions                           |
| `write_session_zaber_positions_tool`        | Write a session's Zaber motor positions                                 |
| `read_session_mesoscope_positions_tool`     | Read a session's stored mesoscope positions                             |
| `write_session_mesoscope_positions_tool`    | Write a session's mesoscope positions                                   |
| `read_session_system_configuration_tool`    | Read the per-session snapshot of the system configuration               |

Every structured read of Mesoscope-VR state is therefore MCP-only. The CLI writes state and echoes human status lines,
and reads nothing back.

### Where a paired command and tool differ

| CLI command            | Nearest MCP tool                          | Server | Divergence                                                                                                                                                                                                                                                                                                                                                       |
|------------------------|-------------------------------------------|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `configure system`     | `write_system_configuration_tool`         | `sle`  | The CLI writes defaults only, takes no payload and no overwrite guard, and unbinds the host from every other system. The tool takes a full payload, validates it, and refuses an existing file unless `overwrite` is true                                                                                                                                        |
| `configure experiment` | `create_experiment_from_vr_template_tool` | `slsa` | The CLI names the project, the experiment, and the template stem, and resolves each one under the data root and the templates directory, while the tool takes an absolute `file_path` and an absolute `template_path`. The CLI also sets the three trial defaults, and the tool leaves them at the configuration class defaults                                  |
| `check-bridge`         | `check_mesoscope_bridge_tool`             | `sle`  | The same probe. The CLI swallows every exception into a WARNING at exit 0, while the tool returns an `error` key, and the CLI echoes rather than returning the `reachable` flag                                                                                                                                                                                  |
| `preprocess`           | `preprocess_session_tool`                 | `sle`  | The CLI resolves both operands before the data-root check and the tool compares them unresolved. The CLI validates the path through Click and prompts when it is omitted, and raises where the tool returns an `Error: ` string                                                                                                                                  |
| `delete`               | `delete_session_tool`                     | `sle`  | The confirmation argument is the only difference around the purge itself. The tool refuses to act until the caller passes `confirm_deletion`, and both surfaces then call the same `purge_session`, which reaches the same interactive prompt for any session that finished initializing. The same resolve and error-reporting differences as `preprocess` apply |
| `migrate`              | `migrate_animal_tool`                     | `sle`  | The same three arguments against the same library call. The CLI names them `-s`, `-d`, and `-a`, and the tool names them `source_project`, `destination_project`, and `animal_id`                                                                                                                                                                                |
| `check-mounts`         | `check_system_mounts_tool`                | `sle`  | The same sweep. The CLI echoes each path's verdict and the pass and fail tally as status lines, and the tool returns `system_name`, the per-path `paths` report, and the `summary` counts as a payload. The CLI also swallows a configuration-load failure into a WARNING at exit 0, while the tool returns an `error` key                                       |
| `validate-config`      | `validate_system_configuration_tool`      | `sle`  | The same validation. The CLI echoes the verdict and each issue as status lines, and the tool returns `valid`, the `issues` list, and the same per-path `paths` report. The CLI also swallows a configuration-load failure into a WARNING at exit 0, while the tool returns an `error` key                                                                        |

### The three rules behind the table

1. **Direction of travel.** Every unpaired tool reads, except `write_session_zaber_positions_tool` and
   `write_session_mesoscope_positions_tool`, which repair the per-session position snapshots that the unpaired `run`
   runtimes write during a session. Among the paired commands, `check-mounts` and `validate-config` read while every
   other one writes or acts, and both of them echo their verdict rather than returning it. An agent asking for the
   structured state of the rig therefore still has only the MCP path.
2. **Guard placement.** Both surfaces run the same `is_relative_to` containment check, differing only in whether they
   resolve the operands first, and on `delete` both reach the same interactive terminal prompt inside `purge_session`.
   Only a guard the caller passes as an argument is MCP-only: `confirm_deletion` on `delete_session_tool` and
   `overwrite` on `write_system_configuration_tool`.
3. **Hardware reach.** No command with an MCP equivalent touches hardware during a session, and every command that
   does has no equivalent by design.

---

## Fallback: what to tell a user when MCP is unavailable

Confirm the blocked tool's own server is genuinely unrecoverable before handing one of these over.
`experiment:experiment-mcp-environment-setup` diagnoses the `sle` server, and `assets:assets-mcp-environment-setup`
diagnoses the `slsa` server.

| Blocked MCP tool                          | Server | Tell the user to run                                                            |
|-------------------------------------------|--------|---------------------------------------------------------------------------------|
| `write_system_configuration_tool`         | `sle`  | `sle mesoscope configure system`, then edit the written file by hand            |
| `create_experiment_from_vr_template_tool` | `slsa` | `sle mesoscope configure experiment -p <project> -e <experiment> -t <template>` |
| `check_mesoscope_bridge_tool`             | `sle`  | `sle mesoscope check-bridge`                                                    |
| `check_system_mounts_tool`                | `sle`  | `sle mesoscope check-mounts`                                                    |
| `validate_system_configuration_tool`      | `sle`  | `sle mesoscope validate-config`                                                 |
| `preprocess_session_tool`                 | `sle`  | `sle mesoscope preprocess -sp <session>`                                        |
| `delete_session_tool`                     | `sle`  | `sle mesoscope delete -sp <session>`, after stating that it purges every copy   |
| `migrate_animal_tool`                     | `sle`  | `sle mesoscope migrate -s <source> -d <destination> -a <animal>`                |

Two caveats. The `configure system` substitute writes defaults and discards the current hardware parameters, so tell
the user to copy the existing file aside first. The `delete` substitute prompts the user only when the session's
`nk.bin` marker is already cleared, and purges a session that never finished initializing with no prompt, so obtain
the user's explicit go-ahead in the conversation before printing it.

Everything else genuinely blocks until the server is back. That covers reading the active system configuration as a
structured payload, diffing the camera configurations, describing the configuration schema, and reading or writing the
per-session Zaber positions, mesoscope positions, and configuration snapshot. Say so plainly rather than improvising a
substitute out of a shell command.

---

## Related skills

| Skill                                         | Relationship                                                                                    |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------|
| `experiment:cli-reference`                    | Owns the `sle` root, the `sle mcp` command, and the `sle get` surface                           |
| `experiment:experiment-mcp-environment-setup` | Owns the `sle --help` smoke test, the response contract, and MCP recovery                       |
| `/mesoscope-vr-runtime`                       | Owns what each `run` subcommand and `maintain` does once the command starts                     |
| `/mesoscope-vr`                               | Owns the system configuration field schema `configure system` writes                            |
| `/mesoscope-vr-experiment-schema`             | Owns the experiment configuration field schema `configure experiment` writes                    |
| `/mesoscope-vr-session-schema`                | Owns the descriptor and hardware-state schemas the descriptor tools carry                       |
| `/mesoscope-vr-snapshots`                     | Owns the Zaber and mesoscope-objective position schemas the position tools carry                |
| `experiment:data-management`                  | Owns the preprocessing, transfer, and purge primitives the three data commands run              |
| `experiment:system-health-check`              | Owns the pre-flight sweep into which `check-mounts` and `validate-config` report                |
| `assets:assets-mcp-environment-setup`         | Owns `slsa` server recovery and the response contract its tools follow                          |
| `assets:experiment-configuration`             | Owns `create_experiment_from_vr_template_tool`, the tool that pairs with `configure experiment` |
| `assets:task-templates`                       | Owns the task templates `configure experiment` instantiates through `-t`                        |
| `assets:working-directory`                    | Owns the working directory into which `configure system` writes the configuration file          |
| `assets:project-hierarchy`                    | Owns the on-disk hierarchy the `-sp`, `-p`, and `-a` values address                             |

---

## Verification checklist

```text
Answering a CLI question, reader-judged:
- [ ] Answered from this skill or from sle mesoscope COMMAND --help, never from memory
- [ ] Quoted the long option form, and never presented -h as a help alias
- [ ] Named the MCP tool to which the command maps, or said plainly that none exists
- [ ] Never read -id as a job identifier, since it is --initial-duration on run-training
- [ ] Invoked no sle mesoscope command other than --help

Handing a user a CLI command, reader-judged:
- [ ] Placed every shared identifier before the subcommand name on sle mesoscope run
- [ ] Warned that configure system discards the current hardware parameters before offering it
- [ ] Obtained an explicit go-ahead before printing sle mesoscope delete
- [ ] Confirmed the blocked tool's own server is unrecoverable through that server's environment-setup skill first

Preparing a hardware command, reader-judged:
- [ ] Printed the run or maintain command for the experimenter instead of running it
- [ ] Stated that an experimenter must be at the rig with the animal before the command starts
- [ ] Deferred to /mesoscope-vr-runtime for what the runtime then does
```
