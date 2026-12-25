# Shorebird Patch

[![ci](https://github.com/shorebirdtech/shorebird-patch/actions/workflows/main.yaml/badge.svg)](https://github.com/shorebirdtech/shorebird-patch/actions/workflows/main.yaml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

Create a new patch using the [Shorebird CLI](https://github.com/shorebirdtech/shorebird) for use in GitHub Actions.

## Features

✅ Create new releases for iOS, Android, macOS, Linux, and Windows

✅ Outputs the patch number

## Usage

```yaml
steps:
  - uses: shorebirdtech/setup-shorebird@v1
  - uses: shorebirdtech/shorebird-patch@v1
    id: shorebird-patch
    with:
      platform: android
      release-version: latest
      track: stable
      working-directory: ./path/to/app

  - run: echo patch-number ${{ steps.shorebird-patch.outputs.patch-number }}
    shell: bash
```

## Inputs

The action takes the following inputs:

- `args`: Any arguments to pass to `shorebird patch`. Use YAML `>-` to split them across lines.
  - Use an extra `--` to pass arguments to Flutter (e.g. `-- --dart-define=KEY=VALUE`)
- `platform`: Which platform to create a patch for (e.g. `android` or `ios`)
- `release-version`: Which release version to patch.
  - Use `latest` to target the release that was most recently updated.
- `track`: Which track to publish the patch to (e.g. `stable`, `beta`, `staging`, or a track you created).
  - Set it for every new patch. Use `stable` for production, or `staging` to test a patch before you promote it.
  - Publishing without a track, here or in `args`, is deprecated: the patch goes to `stable` and the run shows a warning. The Shorebird CLI is moving to requiring a track when it can't ask for one.
  - Leave it empty with `--add-to-patch`, where the patch keeps the track it's on.
- `working-directory`: Which directory to run `shorebird patch` in.

## Outputs

The actions outputs the following:

- `patch-number`: The number of the patch that was successfully created. Empty when `args` includes `--dry-run`.

## Requirements

With Shorebird CLI 1.6.152 or newer and `jq` on the runner, the action reads the patch number from `shorebird patch --json`. GitHub-hosted runners have `jq`. With an older CLI, or without `jq`, it reads the CLI's log as before.
