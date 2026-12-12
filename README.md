# Minishell

A small Bash-like shell written in C: it reads a line, tokenises and parses it, expands variables, and runs the resulting pipeline with real processes, pipes and redirections.

![A minishell session with a pipe, redirections, a heredoc, exit codes and Ctrl-C](docs/images/minishell-demo.gif)

The recording above is a real session: variable expansion inside quotes, a pipe into a redirection, input redirection, a heredoc feeding a pipe, a failing command turning the prompt red, and `Ctrl-C` interrupting `sleep` with exit status 130.

## About

Minishell is a 42 school project, built by two people (see [Authors](#authors)). The goal is to understand what a shell does between the moment you press Enter and the moment the next prompt appears. Apart from GNU Readline for line editing, everything is written from scratch in about 3,000 lines of C: the lexer, the parser, the expansion rules, the built-ins and the process handling.

## Features

- Interactive prompt with history (GNU Readline); the prompt is green after a success and red after a failure
- Pipelines of any length: `cmd1 | cmd2 | cmd3`
- Redirections: `<`, `>`, `>>` and heredoc `<<`
- Single and double quotes, with `$VAR` expanded inside double quotes only
- `$VAR`, `$?` (last exit status) and `$$` expansion
- Built-ins: `echo` (with `-n`), `cd` (no argument or `~` goes to `HOME`), `pwd`, `export`, `unset`, `env`, `exit`
- External commands resolved through `PATH`, or run by absolute or relative path
- Bash-style exit statuses: 127 for command not found, 126 for a directory or a non-executable file, 2 for a syntax error, 128 + signal number for a command killed by a signal
- Signals: `Ctrl-C` gives a new prompt (or interrupts the running command or heredoc), `Ctrl-\` is ignored at the prompt, `Ctrl-D` exits

## How it works

```mermaid
flowchart LR
    R["readline<br/>input line"] --> L["lexer<br/>typed token list"]
    L --> Q["check_quotes<br/>unclosed quote?"]
    Q --> P["parse_preprocess<br/>quotes, $ expansion,<br/>merge adjacent words"]
    P --> G["generate_commands<br/>t_cmd list: args + redirections"]
    G --> S["check_syntax<br/>empty command, missing target"]
    S --> H["handle_heredoc<br/>read heredocs into a temp file"]
    H --> E["execute_pipeline<br/>fork, pipe, dup2, execve"]
    E --> W["wait_childs<br/>exit status → $?"]
    W --> R
```

- **Lexer** (`src/lexer`). Splits the line into a doubly linked list of tokens. There are ten token types: word, whitespace, pipe, the four redirection operators, single quote, double quote and dollar. Quotes and dollars are kept as separate tokens so later stages can decide what they mean.
- **Parser** (`src/parser`). First rejects unclosed quotes. `parse_preprocess` then resolves quoting, expands each dollar token (an expanded value is re-tokenised, so a value with spaces becomes several words), merges adjacent pieces such as `a"b"'c'` into one word and removes the quote tokens. `generate_commands` walks the result and builds a linked list of commands, each with an argument array and a list of redirections. `check_syntax` reports empty commands between pipes and redirections without a target.
- **Executor** (`src/exec`). Heredocs are read first and stored in a temporary file, which then acts as a normal input redirection. Each command gets a pipe and a `fork`; the child wires up `stdin`/`stdout` with `dup2`, applies its redirections and calls `execve`. A single built-in with no pipe (`cd`, `export`, `unset`, `exit`, `env`, `pwd`) runs in the shell process itself so it can change the shell's state.
- **Memory** (`src/_GC`). Allocations are registered in one of three tracked lists (per command line, environment, executor) and each list is freed in one call, which keeps error paths short.
- **Signals** (`src/signal`). Three modes are installed as needed: prompt, heredoc and child process.

## Build and run

Requirements: `cc`, `make` and the GNU Readline development package.

```bash
sudo apt install build-essential libreadline-dev
```

```bash
git clone --recurse-submodules https://github.com/Tuncayarda/Minishell.git
cd Minishell
make
./minishell
```

`make` plays a short ASCII animation while compiling and prints `Build succeeded` at the end. Use `make minishell` for a plain build without the animation. Libft is pulled in as a submodule under `lib/libft`.

Other targets: `clean`, `fclean`, `re`, `run_valgrind` (runs the shell under Valgrind with `valgrind.supp`), `help`.

## Usage

Output of a few commands, copied from a real session (prompt shortened to `$`):

```
$ echo "$HOME" is expanded, '$HOME' is not
/tmp is expanded, $HOME is not
$ nosuchcmd
OIIA OIIA: nosuchcmd: command not found
$ echo $?
127
$ /bin
OIIA OIIA: /bin: Is a directory
$ echo $?
126
$ echo a | | b
syntax_error
$ export A=1 B=2
$ env | grep -E "^(A|B)="
A=1
B=2
$ unset A
$ echo [$A] [$B]
[] [2]
```

## Project structure

```
include/            minishell.h: shell state, prompt
src/lexer/          input line → tokens
src/token/          token list helpers
src/parser/         quotes, expansion, command list, syntax checks
src/exec/           pipeline, redirections, heredoc, PATH lookup
src/exec/built_in/  echo, cd, pwd, export, unset, env, exit
src/env/            environment list
src/signal/         signal modes
src/_GC/            allocation tracking
src/utils/          errors, exit code, prompt, string helpers
lib/libft/          Libft (submodule)
ascii_anim/         build animation
```

## Known limitations

- **Not implemented:** `&&`, `||`, `;`, subshells, wildcards and background jobs. These characters are treated as ordinary text.
- **Heredoc bodies are not expanded.** `$VAR` inside a heredoc is passed through literally.
- **Quoting bug.** If a single-quoted string containing `$` comes first on the line, a later `"$VAR"` on the same line is not expanded: `echo '$A' "$A"` prints `$A $A`.
- **`export` without arguments** skips the first variable of the environment in its listing.
- **macOS build.** The Makefile supports Homebrew's Readline, but the build stops on two missing includes (`sys/stat.h`, `stdio.h`). This works as a workaround without touching the source:

  ```bash
  make minishell CFLAGS="-Wall -Wextra -Werror -g -include sys/stat.h -include stdio.h"
  ```

- The Makefile's `test_parse` target refers to a `tests/` directory that is not in the repository.

## Authors

- [Tuncayarda](https://github.com/Tuncayarda)
- [kdrturan](https://github.com/kdrturan)
