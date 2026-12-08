# llama.confg — a llama.cpp server config tool — review request

## What this is

I built a small config tool called **llama.confg** for running llama.cpp's `llama-server` on a Windows home PC that has **no NVIDIA GPU** (CPU-only for now, but all GPU settings are included for later use). It is styled after the FINAL FANTASY XI Config window: several tabs, a Help button, a reset-to-defaults button, and settings that take effect when you restart the server.

The tool has **7 tabs**:

1. **General** — model path, host, port, context size, threads
2. **Sampling** — temperature, top-k, top-p, min-p, repeat penalty, repeat-last-n, n-predict
3. **Parallel / Performance** — parallel sequences, batch size, ubatch, continuous batching
4. **KV Cache** — cache type K/V, cache reuse, defrag threshold
5. **GPU** — GPU layers, device, flash attention (all included, defaults disabled / auto since the PC has no NVIDIA GPU yet)
6. **Acceleration** — speculative decoding, including MTP (draft-mtp) settings
7. **Launch Command** — generates the Windows `llama-server.exe` command, with copy and .bat download

All numeric settings use a **slider linked to a number input** (move the slider and the number updates; type a number and the slider moves), with the current value always displayed. Each item has a "?" help button, and there is an overall Help dialog. Settings are saved, and the tool tells the user to restart llama-server for them to take effect. There are also 5 presets and named profiles.

## Example generated command (defaults, after changing the port to 9090)

```
llama-server.exe -m "C:\models\model.gguf" --host 127.0.0.1 --port 9090 -c 8192 -t 8 --threads-batch 8 -np 1 -b 2048 -ub 512 --cont-batching --cache-type-k f16 --cache-type-v f16 --cache-reuse 256 --defrag-thold 0.1 --temp 0.8 --top-k 40 --top-p 0.95 --min-p 0.05 --repeat-penalty 1.1 --repeat-last-n 64 --n-predict -1
```

## Questions for you

1. Is this generated command valid for a current llama.cpp `llama-server`? Are all the flags spelled correctly, and are any of them deprecated, renamed, or removed in recent llama.cpp versions?
2. Are the defaults sensible for a CPU-only Windows PC (no NVIDIA GPU)? Anything that would hurt performance or fail on CPU-only?
3. The tool currently has 7 tabs. Are there important llama.cpp server parameters missing that a config tool like this should include? Which ones matter most for a CPU-only user?
4. The tool includes MTP speculative decoding (`--spec-type draft-mtp`) under the Acceleration tab. On a CPU-only machine, is MTP worth enabling, or is it GPU-dependent? What would you set `--spec-draft-n-max` to on CPU?
5. The tool's GPU tab defaults everything to disabled / auto because the PC has no NVIDIA GPU. Is that the right approach, or should some GPU settings still be set explicitly for a CPU-only run?
6. Any other mistakes, missing pieces, or improvements you would make to this config tool?

Please answer in English. Be concrete: name the exact flag, value, or tab you are commenting on.
