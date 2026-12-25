# locksmith


Use `locksmith` to set your project's version and keep `version.lock` valid:

Run `locksmith --version 1.2.3` where `1.2.3` is the version of your next release, `locksmith` will do the rest.


[![Madlib Project Badge](https://img.shields.io/badge/madlib-purple?logo=github&logoSize=auto)](//github.com/madlib-lang/madlib) <!-- $MADLIB.projectBadge -->
[![locksmith v0.2.0](https://img.shields.io/badge/v0.2.0-purple?label=version)](//github.com/brekk/locksmith) <!-- $MADLIB.json.version -->

---

## Usage

```sh
locksmith --version 0.1.1
```

Preview without writing:

```sh
locksmith --version 0.1.1 --dry-run
```

## What it does

1. Writes the expected version to `madlib.json`.
2. Updates `versionHash` and `buildHash` in `version.lock`.

It does not regenerate `jsApi` or `llvmApi`, or check the version against
your API changes.

## Options

| Flag | Description |
|---|---|
| `--version`, `--set-version`, `-V` | Version to set (required) |
| `--cwd`, `-c` | Project directory (default `.`) |
| `--madlib`, `-m` | `madlib.json` path, relative to `--cwd` |
| `--version-lock`, `-L` | `version.lock` path, relative to `--cwd` |
| `--dry-run`, `-D` | Show proposed changes only |
| `--auto`, `--automatic`, `-A` | If `version.lock` can't be read, run `madlib package` (default on) |
| `--color`, `-K` | Colored help (default on) |
| `--help`, `-h` | Show help |


## Important: end-of-file fixing

`madlib package` writes files that do not have a trailing newline. Certain tools will automatically fix this and add a trailing newline. `prek`'s `end-of-file-fixer` is one of these: it adds a trailing newline that Madlib doesn't write, which can invalidate the project's hash.

Until this is fixed upstream, remember to skip that hook when committing a version change:

```sh
locksmith --version 0.1.1
git add madlib.json version.lock
```
Then skip the end of file fixer, either with
```
SKIP=end-of-file-fixer git commit
```
or `git commit --no-verify` if you wish.
This will ensure that the produced hashes in `version.lock` are consistent downstream. 


## Requirements

- `madlib` and `jq` on your `PATH`
- A project with `madlib.json` and `version.lock`
