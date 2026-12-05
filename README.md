[![Build Status](https://github.com/pqrs-org/cpp-osx-launchctl/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-launchctl/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-launchctl/blob/main/LICENSE.md)

# cpp-osx-launchctl

A utility for `/bin/launchctl`.

## Requirements

cpp-osx-launchctl depends the following classes.

- [pqrs::process](https://github.com/pqrs-org/cpp-process)
- [pqrs::string](https://github.com/pqrs-org/cpp-string)
- [type_safe](https://github.com/foonathan/type_safe)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
