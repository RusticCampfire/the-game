# The Game

An evolving AI-driven game shared by the Player and the Agent.

This repository contains the development infrastructure for the prototype. The Agent's live workspace, personal memory, credentials, and runtime state are kept locally, outside version control.

## Specification

- [The Game Prompt](PROMPT.md) — the instructions intended for the Agent.
- [Complete design document](docs/design.md) — the Prompt, implementation principles, Seed 1, and possible multiplayer extension.
- [Prototype setup](docs/setup.md) — local runtime setup.

## Status

Initial repository scaffold. The prototype uses an existing ChatGPT Project with Work mode and Codex where appropriate. The game bridge, voice integration, lifecycle and computational budget enforcement are not yet implemented or tested.

## Development

- Keep runtime secrets and personal records out of Git.
- Use a dedicated local Agent workspace.
- Document and test integration changes before enabling autonomous activity.
