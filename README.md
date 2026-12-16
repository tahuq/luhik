# luhik

luhik exists because alias types on media types kept going wrong in our scripts.

Alias types checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alias types
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/luhik/releases) and [wiki](https://github.com/tahuq/luhik/wiki)

## The problem

File extensions map to types differently across operating systems. That alone justifies a check. Add the fact that parameters like charset are part of the media type and change its meaning.

## Quick start

```sh
npx luhik sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Application/octet-stream is the safe default for unknown binary data.
- Multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:tahuq/luhik
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[OK] luhik type=1 file extensions map to types differently across operating sy
[OK] luhik type=2 parameters like charset are part of the media type and chang
[WARN] luhik type=3 browsers sniff content and may ignore a declared type unless
[FIXABLE] luhik type=4 application/octet-stream is the safe default for unknown bin
[OK] luhik type=5 multipart boundaries must not appear inside any part body
[OK] luhik type=6 type and subtype are case-insensitive, parameter values may 
[WARN] luhik type=7 file extensions map to types differently across operating sy
[WARN] luhik type=8 parameters like charset are part of the media type and chang
[WARN] luhik type=9 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
