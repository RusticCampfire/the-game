# Prototype setup

## Runtime

Use the existing ChatGPT Project, The Game, as the initial Agent Environment. Start in Work mode in the ChatGPT desktop app. Use Codex directly for development or programmatic integration where appropriate. No external agent framework is required for the initial experiment.

1. Open The Game project in the desktop app.
2. Establish a dedicated local Agent workspace outside the public repository. Keep credentials, personality, memory, Diary and runtime state private.
3. Provide the Agent with [the Prompt](../PROMPT.md) and Seed 1 from the [design document](design.md).
4. Initialize the Agent manually and let it create and launch the Seed.
5. Verify continuity across sessions and establish the bidirectional connection between the running game and the Agent.

## Integration milestones

- Persistent workspace, personality and memory.
- Bidirectional gameplay observations and actions.
- Natural voice interaction with relevant shared context.
- Scheduled activities and activation on game startup, where supported.
- Computational budget monitoring and enforcement.

Do not assume that Codex inherits ChatGPT Project context automatically. Explicitly supply the relevant instructions and workspace access when needed. Do not enable unattended jobs until permissions and resource limits have been tested. Provider subscription limits alone are not a unified application budget.

This is a prototype setup plan, not an installed or validated runtime.
