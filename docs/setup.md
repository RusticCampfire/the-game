# Prototype setup

## Runtime

Use a dedicated local OpenClaw agent with its own workspace and the native Codex runtime. Follow the [OpenClaw onboarding documentation](https://docs.openclaw.ai/start/onboarding-overview), [OpenAI setup](https://docs.openclaw.ai/providers/openai/setup) and [Codex authentication and isolation](https://docs.openclaw.ai/plugins/codex-harness-reference/auth).

1. Install OpenClaw and complete onboarding locally. Review runtime plugin capabilities before granting access.
2. Connect an OpenAI account and select the native Codex runtime. Verify the selected runtime and authentication.
3. Establish an isolated Agent workspace outside the public repository. Keep credentials and personal records local.
4. Provide the approved project instructions to the Agent in its local workspace.
5. Manually initialize the Agent and verify persistence before allowing unattended activity.

## Integration milestones

- Persistent workspace and shared identity across Codex turns.
- Bidirectional application communication.
- Voice interaction with shared contextual memory.
- Computational budget monitoring and enforcement.

Do not enable unattended jobs until permissions and resource limits have been tested. Provider subscription limits alone are not a unified application budget.

This is a setup plan, not an installed or validated runtime.
