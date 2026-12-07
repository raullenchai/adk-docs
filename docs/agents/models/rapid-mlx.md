# Rapid-MLX model host for ADK agents

<div class="language-support-tag">
    <span class="lst-supported">Supported in ADK</span><span class="lst-python">Python v0.1.0</span>
</div>

[Rapid-MLX](https://github.com/raullenchai/Rapid-MLX) is an open-source inference
server for Apple Silicon Macs built on MLX. It serves models through an
OpenAI-compatible API, including streaming and tool calling, so ADK connects
to it through the [LiteLLM](/agents/models/litellm/) model connector with the
`openai/` provider prefix.

## Start the server

Install Rapid-MLX:

```bash
pip install rapid-mlx
```

Alternatively, install with `brew install rapid-mlx`.

Start serving a model:

```bash
rapid-mlx serve qwen3.5-4b-4bit --port 8000
```

The server listens on `http://localhost:8000/v1` and binds to loopback only by
default. To list the served model ID, run:

```bash
curl http://localhost:8000/v1/models
```

Tool calling is auto-configured for supported model families, such as Qwen.
No extra flags are needed.

## Get started

Use the LiteLLM connector to create an agent with the served model. This
example references the `roll_die` and `check_prime` tools from your agent code:

```py
from google.adk.agents import Agent
from google.adk.models.lite_llm import LiteLlm

root_agent = Agent(
    model=LiteLlm(
        model="openai/qwen3.5-4b-4bit",
        api_base="http://localhost:8000/v1",
        api_key="not-needed",
    ),
    name="dice_agent",
    description=(
        "hello world agent that can roll a dice of 8 sides and check prime"
        " numbers."
    ),
    instruction="""
      You roll dice and answer questions about the outcome of the dice rolls.
    """,
    tools=[
        roll_die,
        check_prime,
    ],
)
```

The part after `openai/` must match the model ID served, as shown by
`/v1/models`. Rapid-MLX ignores the API key unless the server was started with
`--api-key`, but LiteLLM requires a non-empty value. If you enabled
authentication, replace `not-needed` with your configured key.

!!! tip "Use environment variables"

    Set the API base and key in your shell before running ADK:

    ```bash
    export OPENAI_API_BASE=http://localhost:8000/v1
    export OPENAI_API_KEY=not-needed
    adk web
    ```

    Include the `/v1` suffix in `OPENAI_API_BASE`. With these variables set,
    you can omit `api_base` and `api_key` from the connector:

    ```py
    LiteLlm(model="openai/qwen3.5-4b-4bit")
    ```

## Model choice

For agents that use tools, choose a model with tool-calling support. See the
[model list in the Rapid-MLX README](https://github.com/raullenchai/Rapid-MLX#choose-your-model)
for available models.
