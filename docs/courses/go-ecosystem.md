# Go ecosystem: scope of each course

The scope file of Go ecosystem: what the module names do not show. Read by `ingrain-exercises` before it writes the exercises of a Go ecosystem module. The modules themselves are in each `course.json`; this file holds the scope (where a course stops) and the rules per module. Terms: `docs/glossary.md`.

**Audience.** The reader already codes and has done Go Core. Every module teaches the library's forms, rules and traps, never a Go concept or a general idea.

Rules:
- An exercise uses Go Core, what the module teaches and what the modules before it taught (the catalog order, `content/prod/go/catalog.json`)
- A line here wins over what the module name suggests
- When a module is renamed, moved or removed, change its line here

## Where each course stops
| Course | Leaves to |
|---|---|
| cobra | config files and environment variables (viper), interactive screens (bubbletea). The `cobra-cli` generator, man-page docs and plugins are too rare to teach |

## Rules per module
**cobra** (redrawn 2026-12-21: 16 modules)

- `root-command` (basic): `cobra.Command`, `Use`, `Short`, `Long` named only, `Run` with `(cmd, args)`, `Execute` and its error. A command with no `Run` prints its help
- `subcommands` (basic): `AddCommand`, nested trees, the command path, which `Run` executes, `Commands()` to list children
- `flags` (basic): `Flags()`, typed flags and their `Var` forms, shorthands (`StringP`), defaults, slice flags, `GetString` and friends, `Changed`. A flag belongs only to its command
- `persistent-flags` (medium): `PersistentFlags()`, inheritance to a branch or the whole tree, flag position on the command line. Local versus persistent; it never re-teaches flag types
- `required-flags-and-groups` (medium): `MarkFlagRequired`, `MarkPersistentFlagRequired`, `MarkFlagsRequiredTogether`, `MarkFlagsMutuallyExclusive`, `MarkFlagsOneRequired`. Trap: required checks that the flag was given, not that it has a value
- `positional-arguments` (medium): `args`, `Args` with `NoArgs`, `ExactArgs`, `MinimumNArgs`, `MaximumNArgs`, `RangeArgs`, `OnlyValidArgs` with `ValidArgs`, `MatchAll` and your own check
- `run-with-errors` (medium): `RunE`, `SilenceUsage`, `SilenceErrors`, errors reaching `Execute`, exit codes with `os.Exit` in `main`
- `hooks` (medium): `PersistentPreRun`, `PreRun`, `PostRun`, `PersistentPostRun` and their `E` forms, the order, a child's persistent hook replacing the parent's, `EnableTraverseRunHooks`. A failing hook stops the run
- `input-and-output-streams` (medium): `OutOrStdout`, `ErrOrStderr`, `InOrStdin`, `SetOut`, `SetErr`, `SetIn`. Trap: `cmd.Println` writes to stderr when no output is set
- `command-context` (medium): `ExecuteContext`, `cmd.Context()`, `SetContext`, values for subcommands, deadlines, Ctrl-C with `signal.NotifyContext`
- `help-and-usage` (medium): `Long`, `Example`, flag descriptions and value names, `Version`, command groups (`AddGroup`, `GroupID`, the help command's group), custom help and usage
- `aliases-and-suggestions` (medium): `Aliases`, `CalledAs`, `EnableCaseInsensitive`, `SuggestFor`, `SuggestionsMinimumDistance`, `DisableSuggestions`. Command groups are in `help-and-usage`
- `hidden-and-deprecated` (medium): `Hidden`, `Deprecated`, `MarkHidden`, `MarkDeprecated`, `MarkShorthandDeprecated`, and what each one still runs and shows
- `project-layout` (medium): only the cobra part: constructors (`newRootCmd()`) instead of global commands and `init`, flags bound to an options struct, one function per command, wiring in one place. No general Go package design
- `shell-completion` (advanced): the built-in `completion` command and `CompletionOptions`, `ValidArgsFunction`, `ShellCompDirective`, `RegisterFlagCompletionFunc`, `FixedCompletions`, `MarkFlagFilename`, `MarkFlagDirname`, trying it with `__complete`
- `testing-commands` (advanced): a fresh command per test, `SetArgs`, `SetOut` into a `bytes.Buffer`, `SetIn`, `Execute`, checking errors and help. The `testing` package itself is Go Core
