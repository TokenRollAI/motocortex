# Command-line interaction

A command may be read by a person at a terminal or by another program in a pipeline. Keep the useful result predictable for both.

## Keep output composable

Send the payload to `stdout` and diagnostics, progress, and prompts to `stderr`. Check each stream's TTY status independently so redirected output stays usable. Keep human output line-oriented and preserve field names and meanings in structured modes such as `--json`. Add fields compatibly.

Honor explicit color flags. Otherwise suppress ANSI color on redirected output, with a nonempty `NO_COLOR`, or under `TERM=dumb`. Keep meaning visible in text. Use cursor movement and progress animation only on an interactive display.

## Make recovery possible without guessing

Validate inputs before changing state. Use stable exit codes to distinguish errors scripts can handle differently, such as bad usage, missing authorization, a conflict, or a temporary outage. Name the corrective flag, command, or permission in the error. Keep traces available through a diagnostic flag and secrets out of output. Suggest plausible corrections to mistyped commands and leave execution to the user.

Make `--help` safe to run and lead with common examples. Use named flags for parameters whose order is hard to remember, honor `--` to end option parsing, and document the actual precedence of flags, environment, project and user configuration, and defaults.

## Respect unattended use

Give prompts flag equivalents. If input is piped or `--no-input` was chosen, exit with the missing information instead of waiting for a response. Make significant changes previewable with `--dry-run`. For irreversible remote changes, require confirmation tied to the affected resource, including cases such as setting retention to zero.

Acknowledge slow work promptly on an interactive diagnostic stream. Bound network and disk waits, allow cleanup on the first `SIGINT` and immediate exit on a second, and make reruns safe after interruption. Where completion is uncertain, offer a way to inspect state before repeating the command.
