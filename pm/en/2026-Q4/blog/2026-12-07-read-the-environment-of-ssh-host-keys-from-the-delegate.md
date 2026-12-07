<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Read the environment of SshHostKeys from the delegate

## Motivation

- gg runs embedded as well, compiled to WebAssembly, where
  `Platform.environment` of `dart:io` does not exist.
- `SshHostKeys` read `GIT_SSH_COMMAND` and the home folder from there and
  failed as soon as it was created.

## Strategy

- Read the environment from `GgPlatformDelegate`, which the host fills.
- Keep the behavior on the native platforms unchanged.

## SshHostKeys

- The default environment comes from `GgPlatformDelegate.current` in both
  places that need it.
- A test runs with an environment of its own and checks that it is used.

## Open Points

- None.
