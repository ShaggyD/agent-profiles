# Platform Overrides

Provider-specific configuration overrides for Hermes agent profiles.

## Supported Platforms

- `openrouter.yaml` — OpenRouter provider config
- `opencode.yaml` — OpenCode provider config
- `anthropic.yaml` — Anthropic provider config
- `openai.yaml` — OpenAI provider config

## Usage

Override files follow the same structure as `hermes/config.yaml` but specify platform-specific model names, endpoints, and provider settings. The profile authoring guide (Rowan's deliverable) will define the override merge strategy.
