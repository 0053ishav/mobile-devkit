# Process Supervisor Specification

## Purpose
Provide the only supported boundary for launching and managing external tools such as Node, Expo, Gradle, Git and ADB.

## Responsibilities
Resolve executable paths; validate working directory; construct argument arrays; configure a restricted environment; spawn processes; stream output; track descendants; cancel and reap owned processes; record exit status and duration.

## Non-responsibilities
The supervisor does not decide build semantics, parse all tool-specific output or apply project changes. Those belong to adapters and orchestration services.

## Execution contract
Input includes executable identity/path, argument array, working directory, environment policy, timeout policy, output policy and owning job/session ID. Output includes process ID, timestamps, exit code/signal, duration and log references.

Never concatenate untrusted values into shell commands. Prefer direct process creation. If a tool requires a shell, isolate that adapter, show the exact operation and validate every argument.

## Windows lifecycle
Use Windows Job Objects or an equivalent tested process-tree strategy. Track child processes and prevent orphaned Gradle/Java processes. Do not terminate unrelated processes. Handle races where a process exits while cancellation is requested.

## Output
Read stdout and stderr concurrently. Apply bounded buffers, log rotation, UTF-8 handling and secret redaction. Keep structured metadata separate from raw output.

## Cancellation and timeout
Cancellation is cooperative where possible, then terminates only the owned process tree. Report cleanup failure distinctly. Timeouts are configured per operation; never impose arbitrary timeouts on a legitimate long build without user-visible policy.

## Security
No elevation by default. Restrict inherited environment variables. Do not put credentials in command-line arguments. Treat project scripts and Gradle logic as executable untrusted code.

## Tests and acceptance
Test paths with spaces/non-ASCII, large output, simultaneous streams, non-zero exit, spawn failure, timeout, cancellation, child spawning, process exit races and secret redaction. Acceptance: no orphaned owned descendants in supported cancellation tests and no unrelated process termination.
