# Contributing

Thank you for your interest in contributing to a dyalog-labs project.

## Before you start

Projects in this organisation are shared on a best-effort basis. We
read every issue and pull request, but we cannot guarantee a response
time. If you are planning a substantial change, please open an issue
first to discuss the approach before writing the code.

## Issues

Search existing issues before opening a new one. When reporting a bug,
include:

- The Dyalog APL version and platform, where relevant.
- The smallest example that reproduces the problem.
- What you expected to happen and what actually happened.

## Pull requests

- Base your work on the default branch of the repository.
- Keep changes focused. One logical change per pull request.
- Match the existing code style of the repository. If the repository
  has formatter or linter configuration, run it before submitting.
- Update the documentation and tests where appropriate.
- By submitting a pull request, you agree that your contribution will
  be licensed under the same terms as the repository (MIT, unless the
  repository states otherwise).

## APL code

Where a repository contains APL source, follow the conventions used in
the rest of that repository. If the repository does not have an
established style, the [Dyalog APL style guide](https://abrudz.github.io/style) is a reasonable starting point.

## Generated and vendored files

If you introduce generated or vendored paths to a repository, add the
corresponding `linguist-generated=true` or `linguist-vendored=true`
entries to `.gitattributes` so that language statistics and diffs
remain accurate.

## Commercial support

These projects are not commercially supported. Customers with a Dyalog
support contract should not raise dyalog-labs issues through their
support channel; please use the GitHub issue tracker for the specific
repository.
