# Some Custom Title for Complex App

This document contains the help content for the `complex-app` command-line program.

## `complex-app`

An example command-line tool

**Usage:** `complex-app [OPTIONS] [NAME] [COMMAND]`

###### **Subcommands:**

* `test` — does testing things
* `only-hidden-options` — Demo that `Options` is not printed if all options are hidden
* `help` — Print this message or the help of the given subcommand(s)

###### **Arguments:**

* `<NAME>` — Optional name to operate on

   Longer description

###### **Options:**

* `-c`, `--config <FILE>` [alias: `configuration`] — Sets a custom config file
* `--target <TARGET>`

  Default value: `local`

  Possible values:
  - `local`:
    Do the operation locally
  - `remote`

* `--very-very-verbose` [aliases: `vv`, `vvv`]

  Default value: `false`
* `-d`, `--debug` — Turn debugging information on

   Repeat this option to see more and more debug information.

  Default value: `0`
* `-h`, `--help` — Print help (see a summary with '-h')



## `complex-app test`

does testing things

**Usage:** `complex-app test [OPTIONS]`

###### **Options:**

* `-l`, `--list` — lists test values

  Default value: `false`
* `-h`, `--help` — Print help



## `complex-app only-hidden-options`

Demo that `Options` is not printed if all options are hidden

**Usage:** `complex-app only-hidden-options`

###### **Options:**

* `-h`, `--help` — Print help



## `complex-app help`

Print this message or the help of the given subcommand(s)

**Usage:** `complex-app help [COMMAND]`

###### **Subcommands:**

* `test` — does testing things
* `only-hidden-options` — Demo that `Options` is not printed if all options are hidden
* `help` — Print this message or the help of the given subcommand(s)



## `complex-app help test`

does testing things

**Usage:** `complex-app help test`



## `complex-app help only-hidden-options`

Demo that `Options` is not printed if all options are hidden

**Usage:** `complex-app help only-hidden-options`



## `complex-app help help`

Print this message or the help of the given subcommand(s)

**Usage:** `complex-app help help`



