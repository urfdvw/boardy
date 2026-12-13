# {{name}}

A {{type_label}} project developed with [boardy](https://github.com/urfdvw/boardy).

## Summary

<!-- One paragraph about what this project does. -->

## Versions and dependencies

- Runtime: {{type_label}} (see `boardy.json`)
- Libraries: everything in `src/lib/` is committed; checking out any version gives the exact board contents.

## Developing with an agent

- Everything in `src/` is the board's root filesystem; the rest of the repo stays in git only.
- Edit the files in `src/`; files that differ from the board are listed as unsaved in boardy's Files tab. Save them to the board there (per file or all), or let the agent call `sync_to_device`.
- Hardware notes live in `src/CIRCUIT.md`, goals and architecture in `DESIGN.md`.
