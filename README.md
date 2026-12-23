# Change Qwen4's thinking level without rereading the chat

Qwen4-35B-A3B's chat template puts the thinking level in the first line of the prompt. Change the level mid-chat and everything after that line has to be read again. This template keeps the first line fixed and puts the level at the end, so the cached chat survives.

## Use it

1. Download [`qwen4-fast-switch.jinja`](qwen4-fast-switch.jinja).
2. Add one flag when you start your server.

   llama.cpp:

   ```
   llama-server -m your-Qwen4-35B-A3B.gguf --jinja --chat-template-file qwen4-fast-switch.jinja
   ```

   Splash:

   ```
   splash serve --model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M --chat-template-file qwen4-fast-switch.jinja
   ```

3. Set `reasoning_effort` to `low`, `high`, `xhigh` or `off` on any request, as before.

To check it: in a long chat, send one message on `high` and the next on `low`. The second reply should start almost at once. To undo it, remove the flag.

## Results

Time to the first token after changing the level, on a 48 GB M5 Pro:

| Engine | Chat length | Qwen's template | This one |
|---|---|---|---|
| Splash 1.9.1 | 51K tokens | 23-24 s | 0.1 s |
| llama.cpp b13666 | 25K tokens | 35 s | 0.4 s |

Coding tasks passed, 10 per level, on Splash:

| Level | Qwen's template | This one |
|---|---|---|
| off | 2 | 4 |
| low | 7 | 6 |
| high | 7 | 8 |
| xhigh | 7 | 8 |

`high` gets exactly the same prompt either way, so a one-task gap is noise. Tool calls worked at every level on both engines.

## Limits

- Qwen4 wasn't trained with the level at the end. It followed each level in these tests, but they were small.
- Tested on a Q4_K_M build of a community variant of Qwen4-35B-A3B. Its template is the same as Qwen's.
- Other servers that accept a Jinja template may work. I haven't tried them.

## What changed

- The first line always says `Reasoning effort is set to high.`
- Any other level is added as a last system turn, just before the reply. It sits outside `add_generation_prompt`, because llama.cpp can't parse the reply otherwise.

Strata has [an open PR](https://github.com/Niko1221/Strata/pull/10031) with the same idea for its own engine.

Based on [Qwen's template](https://huggingface.co/Qwen/Qwen4-35B-A3B), Apache 2.0. Same license here.
