# erraid & tadmor — a task-scheduling daemon in C

Team project for the **Operating Systems** course, Bachelor's in Computer Science (L3), Université Paris Cité, 2025–2026.

**erraid** is a Unix daemon that runs commands on a schedule, similar to `cron`. **tadmor** is the command-line client that controls it. The two programs talk through named pipes (FIFOs) using a custom binary protocol.

## Features

- **Scheduling**: run tasks at chosen minutes, hours and days of the week, in a cron-like style. Tasks can also be created without a schedule.
- **Complex tasks**: besides simple commands, tasks can combine other tasks:
  - sequences (`-s`);
  - pipelines (`-p`);
  - conditionals (`-i`).
- **Monitoring**: list tasks, view the history of execution times and exit codes, and read the standard output and standard error of the last run.
- **Task management**: remove a task, or stop the daemon from the client.
- **Persistence**: tasks and their outputs are stored on disk in a run directory, so they survive a restart of the daemon.

## Technical highlights

- **Unix systems programming in C**:
  - daemonization;
  - process creation and command execution (`fork`, `exec`);
  - file-descriptor redirection;
  - named pipes;
  - signals;
  - `select()`-based event loop with a timer aligned on each minute.
- **Binary serialization layer** (`src/Serialisation`), shared by both programs, for commands, schedules, arguments and strings. Schedules are stored compactly as bitsets.
- **Tests**: unit tests per module (`Tests/`), a test script (`test.sh`) and continuous integration on GitLab.

## Project structure

```
.
├── Makefile
├── src/
│   ├── Serialisation/   # Shared binary format: commands, timings, arguments, strings
│   ├── erraid/          # The daemon: scheduling, execution, storage
│   └── tadmor/          # The client: parses options, sends requests, prints replies
├── Tests/               # Unit tests for each module
└── test.sh
```

## Build and run

Requirements: Linux, `gcc` and `make`.

```bash
make                # builds ./erraid and ./tadmor
./erraid            # starts the daemon (-F to stay in the foreground)
```

Examples with the client:

```bash
./tadmor -n -c echo hello                      # create a task without a schedule
./tadmor -m 0 -H 9 -c ./backup.sh              # run at 9:00
./tadmor -l                                    # list tasks
./tadmor -x 3                                  # execution times and exit codes of task 3
./tadmor -o 3                                  # standard output of the last run of task 3
./tadmor -q                                    # stop the daemon
```

By default, data is stored in `/tmp/$USER/erraid`. You can change the storage directory with `-R` and the pipes directory with `-P`.

## Team

Team project by Thanus Nanthagopalan, Anis Talbi and Kenz Bounzou. Original repository hosted on the university's GitLab.
