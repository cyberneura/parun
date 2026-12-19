# What parun can do

parun runs shell commands at the same time and shows each one in its own pane of the terminal. This page shows
what you can do with it.

![Running build, test and lint at once: three panes fill with output, the test pane turns red, and a summary follows](images/demo.gif)

- [Watch every command in its own pane](#watch-every-command-in-its-own-pane)
- [See at once which command failed](#see-at-once-which-command-failed)
- [Read the output of failed commands after the run](#read-the-output-of-failed-commands-after-the-run)
- [Get one log with names when the output is piped](#get-one-log-with-names-when-the-output-is-piped)
- [Keep the commands in a file](#keep-the-commands-in-a-file)
- [Close the panes of commands that are done](#close-the-panes-of-commands-that-are-done)
- [Ctrl-C stops everything it started](#ctrl-c-stops-everything-it-started)

## Watch every command in its own pane

![Three panes named build, test and lint, each showing the newest lines of its command](images/panes.png)

```shell
parun -n build,test,lint 'cargo build' 'npm test' 'ruff check .'
```

Each command gets a pane with the newest lines of what it prints, updated as the lines arrive. `-n` gives the
commands short names for the pane titles. Each command goes to `sh -c`, so pipes, `&&` and redirections work as they
do at a prompt.

A pane keeps the last 2,000 lines. You can scroll back while the commands run or after they end (Up / Down, `j` /
`k`, PageUp / PageDown, or the mouse wheel). `1` to `9` or Tab choose the pane the keys go to.

## See at once which command failed

![The build and lint panes are green with "done", the test pane is red with "FAILED" and "exit 1"](images/outcome.png)

When a command ends, its pane title turns green (`done`) or red (`FAILED`), and the last line of the pane shows the
exit status and the time it took. The bottom line counts how many are done, ok and failed.

## Read the output of failed commands after the run

![After the run, a summary lists each command with ok or exit 1 and its time, followed by the last lines of the failed test](images/summary.png)

When you leave the screen (Enter), parun prints a summary of every command on the terminal, then the last lines of
output of each command that failed. The exit code is 1 if any command failed, so `parun ... && git push` pushes only
when everything passed.

## Get one log with names when the output is piped

![The output of build and lint mixed in one log, each line starting with [build] or [lint], then a summary](images/plain.png)

When the output goes to a pipe or a file (in CI, or from cron), parun prints the lines of all commands as they come,
each with the command's name in front, and then the summary. `--plain` does the same on a terminal.

## Keep the commands in a file

![A checks.txt file with a comment line and a commented-out command, and parun -j 2 -f checks.txt running the other three](images/file.png)

`-f checks.txt` reads one command per line. Empty lines and lines starting with `#` are skipped, so you can write
notes and turn a command off without deleting it. `-f -`, or a pipe with no commands on the command line, reads the
commands from standard input. `-j 2` runs two at a time, and `-C <dir>` runs them in another folder.

```shell
parun -j 2 -f checks.txt
printf 'make -C a\nmake -C b\n' | parun
```

## Close the panes of commands that are done

![The build and lint panes say "closes in 2s" and "closes in 1s" while docs is still running](images/close-after.png)

A short command next to a long one (a dev server, say) would keep its pane for the whole run. With `--close-after`,
the pane of a command that succeeded closes after that many seconds, and the other panes get its rows. A command that
failed keeps its pane. Give one value for every command, or one per command separated by commas:

```shell
parun --close-after ',3' 'npm run dev' 'open http://localhost:5173/'
```

## Ctrl-C stops everything it started

The first Ctrl-C asks every running command to stop, and a second one kills them. Each command runs in its own
process group, and parun stops the whole group when the run ends, so a process that a command left running in the
background does not stay behind. Commands get an empty standard input, so none of them waits for your keyboard.
