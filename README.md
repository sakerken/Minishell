# minishell

A small Unix shell written in C, modeled on bash: prompt, command parsing, pipes, redirections, environment variables and builtins.

42 Paris project, validated at 100/100.

## Features

- Interactive prompt with history (GNU readline).
- Commands found through `PATH`, or run from a relative or absolute path.
- Pipes: `cmd1 | cmd2 | cmd3`.
- Redirections: `<`, `>`, `>>` and here-documents with `<<`.
- Single and double quotes, with variable expansion inside double quotes only.
- Environment variables (`$VAR`) and exit status of the last command (`$?`).
- Signals: `Ctrl-C`, `Ctrl-D` and `Ctrl-\` behave as in bash.
- Builtins: `echo`, `cd`, `pwd`, `export`, `unset`, `env` and `exit`.

## Build and run

Requirements: `make`, a C compiler and the readline development files.

```bash
sudo apt install gcc make libreadline-dev
make
./minishell
```

```
minishell$ echo hello world | wc -w
2
minishell$ export FOO=bar
minishell$ echo $FOO "$FOO" '$FOO'
bar bar $FOO
minishell$ cat << EOF
> heredoc line
> EOF
heredoc line
minishell$ ls /nonexistent
ls: cannot access '/nonexistent': No such file or directory
minishell$ echo $?
2
```

## How it works

1. `parsing/` checks the syntax, splits the line into commands and arguments, expands variables and opens the redirection files.
2. `heredoc.c` reads here-documents before execution.
3. `exec/` and `pipes.c` create one process per command with `fork`, connect them with `pipe` and `dup2`, and run them with `execve`. Builtins that change the shell itself, such as `cd`, `export` or `exit`, run in the parent process.
4. The exit status of the last command is collected with `waitpid` and kept for `$?`.

## Layout

| Path | Content |
|---|---|
| `srcs/parsing/` | syntax check, tokens, expansion, redirections |
| `srcs/exec/`, `srcs/pipes.c` | processes, pipes, execution |
| `srcs/builtins/` | the seven builtins |
| `srcs/env/` | environment list |
| `srcs/heredoc.c` | here-documents |
