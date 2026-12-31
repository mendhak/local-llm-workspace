This project provides a local, self-contained environment for running LLMs with chat or coding capabilities. It uses llama-server, Basalt, and pi.dev in docker containers, and provides preset configuration files to load the various models. 

Some aspects of the project are specific to my hardware, but the general approach should be transferable to other systems.  

# Motivation

I want to run LLMs locally for privacy, cost, and dependency reasons. While it won't achieve the same performance as cloud hosted models, it can be good enough for simple tasks like chat and coding. 

I also want to be able to run local models safely without compromising the security of my host system. This is achieved by running llama, Basalt, and pi.dev in isolated docker containers, and sharing only necessary files and ports.

The models chosen are aimed at running on my 16 GB VRAM system.

# How it works

Start the server with `docker compose up`, then open the web interface at http://localhost:9931 for llama, http://localhost:9932 for Basalt, or use pi.dev to connect to it. 

Both llama-server and Basalt start without loading any models. They only load a model when a message is sent, or when one is explicitly requested. 

To request a model in pi.dev, use the `/models` command for llama-server, or the `/basalt` command for Basalt. The web interfaces have model selectors too.


# Models

Each engine keeps its model list, load settings and download links in a single config file.

## llama-server (.GGUF files)

Llama.cpp is a general purpose inference engine, it runs .gguf files and also serves a web UI. These are the models I downloaded and tried and found useful:

* Qwen 35B 
* Qwen Coder Next
* Qwen 27B
* Gemma 4 26B

They are loaded from [configs/models.ini](configs/models.ini). Each section holds the arguments used to load that model optimally, along with its download link.

## Basalt (.basalt packs)

Basalt is an inference engine, tuned for NVIDIA Blackwell GPUs. It runs `.basalt` packs instead of GGUFs.

These are the packs I run:

* Qwen4-35B-A3B (NVFP4)
* Gemma-4-26B-A4B (NVFP4-F8)
* Muse Glimmer 1.5 30B (STQ 3.00bpw)

They are configured in [configs/basalt_config.json](configs/basalt_config.json), which also carries each pack's download command, for example:

```sh
uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt \
  Qwen4-35B-A3B-NVFP4.basalt \
  --local-dir /mnt/Extra/Models
```

# Pi.dev

Pi.dev is an agent harness that runs in the terminal. I want to let it use the llama-server and basalt servers, and operate on any arbitrary directory. It runs in a docker container instead of the host system. 

I've deliberately chosen this way so that the pi.dev interaction is assistive, and only operates on a single repo at a time. It also has no access to git, so that the act of reviewing code changes is deliberate part of the workflow.

Pi is launched per-project with `docker compose run --rm`, which creates a throwaway container with the current directory mounted as the workspace and removes it on exit.

To launch pi from anywhere, I add a function in `~/.bashrc`:

```
pi () {
    export PIDEV_DIR="/home/mendhak/Projects/local-llm-workspace"
    PROJECT_DIR="$(pwd)" docker compose -f "${PIDEV_DIR}/docker-compose.yml" run --rm pidev pi "$@"
}
```

I can then just run `pi` in any directory. It will start a container, connect to both servers, and let me use pi.dev in that directory. You can also pass arguments to pi directly:

* `pi` - starts pi interactively
* `pi -h` - shows the help message for pi
* `pi -r` - pick a session to resume

To use `?` as an adhoc inline helper, I use this bashrc function

```bash
? () {
    export PIDEV_DIR="/home/mendhak/Projects/local-llm-workspace"

    IS_LOADED=$(curl -s "http://127.0.0.1:9931/v1/models" | jq -r '.data[] | select(.id=="lightweight_qwen_9b") | .status.value')

    if [ "$IS_LOADED" != "loaded" ]; then
        curl -s -X POST "http://127.0.0.1:9931/models/load" \
          -H "Content-Type: application/json" \
          -d '{"model": "lightweight_qwen_9b"}' > /dev/null
    fi

    PROJECT_DIR="$(pwd)" docker compose -f "${PIDEV_DIR}/docker-compose.yml" run --rm pidev pi --no-session \
      --system-prompt "You are an inline, linux terminal based, adhoc question answering assistant. Always keep responses short." \
      --thinking off \
      --model lightweight_qwen_9b \
      --print "$*"
}
```
It is a bit more involved because I have to ensure the model is loaded before using it. 

I just call it like: 

`? What is the capital of Zambia`  - it simply loads a lightweight model, prints the answer, and exits. 

The image is built with these extensions:

* pi-llama-cpp - for connecting to the llama.cpp and basalt servers and automatically picking models
* pi-safeguard - prompts the user before executing some commands
* pi-exa-mcp - allows web search
* juicesharp/rpiv-ask-user-question - interactively ask user questions

## Pasting images

To allow pasting, the pi.dev image has `xclip` installed, along with these docker compose modifications

```
    environment:
      - DISPLAY=${DISPLAY:-:0}
     volumes:
      - /tmp/.X11-unix:/tmp/.X11-unix:ro
      - ~/.Xauthority:/home/ubuntu/.Xauthority:ro
```

To paste an image, copy to clipboard, then in pi.dev, just Ctrl+V. It will show a file path like `/tmp/pi-clipboard-xxx.png`. As long as the loaded model has vision capabilities, you can tell it to read the image. 

## Updating pi.dev

When it's necessary to rebuild pi.dev (e.g. a new pi version or extension), use

```
docker compose build pidev
```

If you do need to wipe away all the pi.dev data:

```
docker volume rm local-llm-workspace_pidev-data
```

# Extras

## MCP (llama-server)

The llama-server web UI has been configured to include two additional MCP servers, one for DuckDuckGo search and one for fetching URLs. They can be seen under `+` → `Tools`. 

Adding more is easy, follow the pattern in [configs/mcp_config.json](configs/mcp_config.json). 

## Helper scripts: finding which layers to offload to CPU

If you're GPU poor like me, you can offload the heaviest blocks of a model to CPU RAM with an `override-tensor` argument in `models.ini`. The two helper scripts figure out which blocks are heaviest for you:

```
uv run helper_gguf_layers_by_size_dense.py /mnt/Extra/Models/some-dense-model.gguf
uv run helper_gguf_layers_by_size_moe.py /mnt/Extra/Models/some-moe-model.gguf
```

They print the block sizes (heaviest first, MTP blocks excluded) and a ready-to-paste `override-tensor = blk.(...).ffn_.*=CPU` line. Keep removing blocks from the right until you hit out of memory, then go back one.