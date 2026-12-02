# AGENTS.md — Apache Doris

## devais Fork Rules

This repository is the devais fork of Apache Doris. Read `EXTENSION_AGENTS.md` before any task: it sets the branches to work on, the rule that fork work is additive, and where pull requests go. Where it disagrees with this file about fork work, `EXTENSION_AGENTS.md` wins. Plans are under `devais/planning/`.

## Submodule Initialization

Submodules are not part of the default checkout or worktree setup. If the task does not compile Doris or run tests that require submodules, leave all submodules uninitialized. Build and test entry points initialize the submodule paths they require. Only initialize a submodule manually when the task actually needs it and an entry point does not handle it; initialize the exact required path instead of running an unscoped recursive update for every submodule.
