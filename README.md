# scrippolib-registry

`llm` asks a question using a model named as `provider/model`:

```sh
scrippolib install llm -g
llm --model codex/gpt-6-luna --max-tokens 1024 --effort low "What is the capital of france"
llm --model claude/claude-haiku-5-5 "What is the capital of france"
llm --model ollama/qwen2.5-coder:7b "What is the capital of france"
llm --configure
```

Supported providers are `codex`, `claude`, `agy`, `fireworks`, and `ollama`. Configuration
requires `jq`. The first three providers use their installed CLI and its
authentication. Fireworks uses `curl` and
`FIREWORKS_API_KEY`, either exported or supplied by the configured `env_file`.
Use the full Fireworks model ID, for example
`fireworks/accounts/fireworks/models/gpt-oss-120b`.

`ollama` uses `curl` to call the Ollama server at `OLLAMA_HOST`, or at
`127.0.0.1:11434` if that variable is not set. Pull the model before you use it.
`--effort low` turns thinking off. All higher levels turn thinking on, and Ollama
rejects them for models that cannot think.

`--configure` edits the default `model` (`codex/gpt-6-luna`), `max_tokens` (2048),
`effort` (`low`), and `env_file` (empty). Command options override these defaults.
Effort levels depend on the selected model. Claude, Fireworks, and
Ollama use native output-token limits; Codex and agy receive the limit as a prompt instruction,
so their limits are advisory.

`llm` replaces `ai` and its provider subcommands. Install `llm` and update callers
to use `--model provider/model`. Configuration now lives in `llm.config.json`;
set any previous Fireworks `env_file` again through `llm --configure`.

`shellm` turns a request into a shell command and queues it on the command line.
By default it uses `ollama/shellm`, a local model that you create once:

```sh
shellm create-model
shellm whats using port 3000
```

`create-model` pulls `ollama.base_model` (`qwen2.5-coder:7b`) and builds the
`shellm` model from it. Use `--base` to build from a different model. To use
another provider, set `ai.model` with `shellm configure`. Before version 0.2.0,
`shellm` read `ai.model` from the `push` configuration. It now has its own file,
`shellm.config.json`.

`push` selects its AI backend through `ai.model`, for example
`"codex/gpt-6-luna"` or `"claude/claude-haiku-5-5"`. Edit it with
`push --configure`, or override it for one invocation with
`push --model claude/claude-haiku-5-5`. `ai.enabled` controls whether commit
messages use AI by default; `--model` enables AI for that invocation.

Run the CLI checks without contacting providers:

```sh
python3 -m unittest discover -s tests
```
