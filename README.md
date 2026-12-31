# Awesome Local LLM

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of useful **local LLM** resources — inference engines, desktop apps and chat UIs, local-first RAG / agents, fine-tuning, and tools for picking a model that fits your hardware. Prefer durable official / project URLs.

**Discovery list only** — not a benchmark or ranking. Check each model's license and your hardware (VRAM / RAM) before downloading. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Inference engines & runtimes](#inference-engines--runtimes)
- [Serving frameworks (GPU / server)](#serving-frameworks-gpu--server)
- [Apple Silicon, edge & special hardware](#apple-silicon-edge--special-hardware)
- [Desktop apps](#desktop-apps)
- [Chat UIs & front-ends](#chat-uis--front-ends)
- [Local-first RAG, knowledge & agents](#local-first-rag-knowledge--agents)
- [Fine-tuning](#fine-tuning)
- [Model selection & utilities](#model-selection--utilities)
- [Archived / inactive](#archived--inactive)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Inference engines & runtimes

Run models on your own PC (CPU and / or consumer GPU).

- [Ollama](https://ollama.com/) ![](https://shvyac.github.io/b/ollama/ollama.svg) - The most popular way to pull and run open models with one command; local REST API. ([GitHub](https://github.com/ollama/ollama))
- [llama.cpp](https://github.com/ggml-org/llama.cpp) ![](https://shvyac.github.io/b/ggml-org/llama.cpp.svg) - LLM inference in C/C++; home of the GGUF format and the engine behind many other tools.
- [LocalAI](https://localai.io/) ![](https://shvyac.github.io/b/mudler/LocalAI.svg) - OpenAI- and Anthropic-compatible API server for LLMs, vision, voice, image, and video; no GPU required. ([GitHub](https://github.com/mudler/LocalAI))
- [llamafile](https://github.com/mozilla-ai/llamafile) ![](https://shvyac.github.io/b/mozilla-ai/llamafile.svg) - Distribute and run an LLM as a single cross-platform executable (Mozilla.ai).
- [Xinference](https://github.com/xorbitsai/inference) ![](https://shvyac.github.io/b/xorbitsai/inference.svg) - Unified, OpenAI-compatible inference API across llama.cpp, vLLM, SGLang, transformers, and more.
- [PowerInfer](https://github.com/Tiiny-AI/PowerInfer) ![](https://shvyac.github.io/b/Tiiny-AI/PowerInfer.svg) - High-speed LLM serving for local deployment on consumer GPUs.
- [ExLlamaV2](https://github.com/turboderp-org/exllamav2) ![](https://shvyac.github.io/b/turboderp-org/exllamav2.svg) - Fast inference library for running LLMs on modern consumer GPUs (succeeded by ExLlamaV3).
- [ExLlamaV3](https://github.com/turboderp-org/exllamav3) ![](https://shvyac.github.io/b/turboderp-org/exllamav3.svg) - Successor to ExLlamaV2: optimized EXL3 quantization and inference library for consumer GPUs.
- [RamaLama](https://github.com/containers/ramalama) ![](https://shvyac.github.io/b/containers/ramalama.svg) - Pull, run, and serve models in containers (Podman / Docker) with llama.cpp or vLLM backends and RAG.
- [Docker Model Runner](https://github.com/docker/model-runner) ![](https://shvyac.github.io/b/docker/model-runner.svg) - Pull and run models as OCI artifacts from Docker Hub / Hugging Face with an OpenAI-compatible API, built into Docker Desktop and Docker Engine.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LostRuins/koboldcpp.svg) - Single-file, zero-install runner for GGUF models built on llama.cpp, with the bundled KoboldAI Lite web UI.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/EricLBuehler/mistral.rs.svg) - Rust inference engine for text, vision, video, and audio models with in-situ quantization; OpenAI- and Anthropic-compatible server.

---

## Serving frameworks (GPU / server)

High-throughput engines for a workstation or on-prem server.

- [vLLM](https://docs.vllm.ai/) ![](https://shvyac.github.io/b/vllm-project/vllm.svg) - High-throughput, memory-efficient inference and serving engine. ([GitHub](https://github.com/vllm-project/vllm))
- [SGLang](https://github.com/sgl-project/sglang) ![](https://shvyac.github.io/b/sgl-project/sglang.svg) - High-performance serving framework for LLMs and multimodal models.
- [AX Engine SGLang](https://github.com/defai-digital/ax-engine-sglang) ![](https://shvyac.github.io/b/defai-digital/ax-engine-sglang.svg) - Adds DFlash2 accepted-prefix state replay to SGLang on supported NVIDIA GPUs.
- [LMDeploy](https://github.com/InternLM/lmdeploy) ![](https://shvyac.github.io/b/InternLM/lmdeploy.svg) - Toolkit for compressing, deploying, and serving LLMs (TurboMind engine).
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) ![](https://shvyac.github.io/b/NVIDIA/TensorRT-LLM.svg) - NVIDIA's optimized LLM inference library and runtime for NVIDIA GPUs (RTX workstations to data center).
- [KTransformers](https://github.com/kvcache-ai/ktransformers) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/kvcache-ai/ktransformers.svg) - Framework for CPU-GPU heterogeneous LLM inference and fine-tuning, aimed at running large MoE models on limited GPU memory.

---

## Apple Silicon, edge & special hardware

- [MLX](https://github.com/ml-explore/mlx) ![](https://shvyac.github.io/b/ml-explore/mlx.svg) - Apple's array framework for Apple silicon. ([mlx-lm](https://github.com/ml-explore/mlx-lm) ![](https://shvyac.github.io/b/ml-explore/mlx-lm.svg) for running LLMs)
- [oMLX](https://github.com/jundot/omlx) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/jundot/omlx.svg) - MLX-based LLM server for Apple Silicon with continuous batching and SSD caching, managed from the macOS menu bar.
- [MLC LLM](https://llm.mlc.ai/) ![](https://shvyac.github.io/b/mlc-ai/mlc-llm.svg) - Universal deployment engine with ML compilation (phones, browsers, GPUs). ([GitHub](https://github.com/mlc-ai/mlc-llm))
- [exo](https://github.com/exo-explore/exo) ![](https://shvyac.github.io/b/exo-explore/exo.svg) - Run large models across a cluster of your own devices.
- [BitNet](https://github.com/microsoft/BitNet) ![](https://shvyac.github.io/b/microsoft/BitNet.svg) - Microsoft's official inference framework for 1-bit LLMs (CPU-friendly).
- [Lemonade](https://github.com/lemonade-sdk/lemonade) ![](https://shvyac.github.io/b/lemonade-sdk/lemonade.svg) - Local LLM server optimized for AMD GPUs and NPUs (Ryzen AI, Radeon; ROCm / Vulkan / ONNX).
- [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai) ![](https://shvyac.github.io/b/openvinotoolkit/openvino.genai.svg) - Run generative models with a simple C++ / Python API on Intel CPUs, GPUs, and NPUs (OpenVINO Runtime).
- [WebLLM](https://github.com/mlc-ai/web-llm) ![](https://shvyac.github.io/b/mlc-ai/web-llm.svg) - In-browser LLM inference with WebGPU; OpenAI-compatible JavaScript API (MLC).
- [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) ![](https://shvyac.github.io/b/google-ai-edge/LiteRT-LM.svg) - Google's open-source inference framework for LLMs on edge devices (Android, iOS, desktop, embedded); powers on-device GenAI in Chrome and Pixel.
- [ExecuTorch](https://github.com/pytorch/executorch) ![](https://shvyac.github.io/b/pytorch/executorch.svg) - PyTorch runtime for on-device AI on mobile, embedded, and edge hardware (Llama and other LLMs).
- [Cactus](https://github.com/cactus-compute/cactus) ![](https://shvyac.github.io/b/cactus-compute/cactus.svg) - Sub-50 MB on-device inference SDK for phones and consumer devices with LLM, voice, vision, and tool calling.
- [Apple Foundation Models framework](https://developer.apple.com/foundation-models-framework/) - Swift API for the on-device foundation model built into Apple Intelligence (no model download needed); the same API can also call server models, and Apple provides a Python SDK.
- [Gemini Nano](https://developer.android.com/ai/gemini-nano) - Google's on-device model built into Android (AICore) and Chrome, used through ML Kit GenAI APIs and the Chrome Prompt API (supported devices only).

---

## Desktop apps

All-in-one apps for downloading models and chatting offline.

- [LM Studio](https://lmstudio.ai/) - Popular desktop app for discovering and running local models (app is closed source; [lms CLI](https://github.com/lmstudio-ai/lms) ![](https://shvyac.github.io/b/lmstudio-ai/lms.svg) is open source). The same team also offers [Bionic](https://lmstudio.ai/blog/introducing-lm-studio-bionic), a separate agent app for open models.
- [Jan](https://jan.ai/) ![](https://shvyac.github.io/b/janhq/jan.svg) - Open-source ChatGPT alternative that runs 100% offline. ([GitHub](https://github.com/janhq/jan))
- [GPT4All](https://www.nomic.ai/gpt4all) ![](https://shvyac.github.io/b/nomic-ai/gpt4all.svg) - Run local LLMs on any device (Nomic; no commits since May 2025). ([GitHub](https://github.com/nomic-ai/gpt4all))
- [textgen (formerly text-generation-webui)](https://github.com/oobabooga/textgen) ![](https://shvyac.github.io/b/oobabooga/textgen.svg) - Open-source desktop app for local LLMs with OpenAI / Anthropic-compatible API.
- [AnythingLLM](https://anythingllm.com/) ![](https://shvyac.github.io/b/Mintplex-Labs/anything-llm.svg) - Local-first desktop / self-hosted app with RAG and agents. ([GitHub](https://github.com/Mintplex-Labs/anything-llm))

- [Ergo](https://github.com/tudor-22/Ergo) ![](https://shvyac.github.io/b/tudor-22/Ergo.svg) - Local-first desktop AI workspace for chat, coding, deep research and browser automation; run local LLMs (Ollama, LM Studio, llama.cpp, vLLM) or cloud providers, with computer use, persistent memory and MCP support (macOS; Apache-2.0).
---

## Chat UIs & front-ends

Connect to Ollama, llama.cpp, or any OpenAI-compatible endpoint.

- [Open WebUI](https://openwebui.com/) ![](https://shvyac.github.io/b/open-webui/open-webui.svg) - Feature-rich self-hosted web UI for Ollama and OpenAI-compatible APIs (RAG, MCP). ([GitHub](https://github.com/open-webui/open-webui))
- [LobeHub](https://github.com/lobehub/lobehub) ![](https://shvyac.github.io/b/lobehub/lobehub.svg) - Agent workspace / chat UI (formerly Lobe Chat) supporting local and cloud models.
- [Cherry Studio](https://github.com/CherryHQ/cherry-studio) ![](https://shvyac.github.io/b/CherryHQ/cherry-studio.svg) - Desktop AI client with assistants and agents; works with Ollama and other providers.
- [Orkas](https://github.com/Orkas-AI/Orkas) ![](https://shvyac.github.io/b/Orkas-AI/Orkas.svg) - Local-first desktop agent workspace (MIT) for macOS and Windows; connect compatible local or remote model endpoints and coordinate specialist work over project files. Model setup is separate.
- [Chatbox](https://github.com/chatboxai/chatbox) ![](https://shvyac.github.io/b/chatboxai/chatbox.svg) - Cross-platform AI client with Ollama support.
- [SillyTavern](https://github.com/SillyTavern/SillyTavern) ![](https://shvyac.github.io/b/SillyTavern/SillyTavern.svg) - LLM front-end for power users (character / role-play oriented).

---

## Local-first RAG, knowledge & agents

- [JDE](https://github.com/Titanium-Devops/jde) ![](https://shvyac.github.io/b/Titanium-Devops/jde.svg) - TypeScript library and MCP server that checks agent completion claims against task parts and receipts, using a local Jebadiah decision model by default.
- [PrivateGPT](https://github.com/zylon-ai/private-gpt) ![](https://shvyac.github.io/b/zylon-ai/private-gpt.svg) - API layer for private AI apps on local models: RAG, tools, MCP, text-to-SQL.
- [Khoj](https://khoj.dev/) ![](https://shvyac.github.io/b/khoj-ai/khoj.svg) - Self-hostable AI second brain over your docs and the web; works with local LLMs (Khoj Cloud was sunset in April 2026; no commits since August 2026). ([GitHub](https://github.com/khoj-ai/khoj))
- [Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) ![](https://shvyac.github.io/b/chatchat-space/Langchain-Chatchat.svg) - Local knowledge-base RAG and agent app (ChatGLM, Qwen, Llama; Chinese-oriented).
- [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) ![](https://shvyac.github.io/b/LearningCircuit/local-deep-research.svg) - Deep-research assistant using local LLMs, multiple search engines, and private documents.
- [AgenticSeek](https://github.com/Fosowl/agenticSeek) ![](https://shvyac.github.io/b/Fosowl/agenticSeek.svg) - Fully local autonomous agent that browses, codes, and plans.
- [llmware](https://github.com/llmware-ai/llmware) ![](https://shvyac.github.io/b/llmware-ai/llmware.svg) - Framework for enterprise RAG pipelines with small, specialized models.
- [Meetily](https://github.com/Zackriya-Solutions/meetily) ![](https://shvyac.github.io/b/Zackriya-Solutions/meetily.svg) - Privacy-first AI meeting note taker for Windows / macOS: on-device Whisper / Parakeet transcription and speaker diarization, summaries via Ollama and others.

---

## Fine-tuning

- [Unsloth](https://unsloth.ai/) ![](https://shvyac.github.io/b/unslothai/unsloth.svg) - Fast, memory-efficient fine-tuning and RL, plus Unsloth Desktop, a free open-source app to run and train models on your own computer. ([GitHub](https://github.com/unslothai/unsloth))
- [LlamaFactory](https://github.com/hiyouga/LlamaFactory) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/hiyouga/LlamaFactory.svg) - Unified fine-tuning framework for 100+ LLMs and vision-language models (LoRA, QLoRA, RLHF methods) with CLI and web UI.
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/axolotl-ai-cloud/axolotl.svg) - Config-file (YAML) driven fine-tuning for a wide range of open models, from a single GPU to multi-GPU setups.

---

## Model selection & utilities

- [whichllm](https://github.com/Andyyyy64/whichllm) ![](https://shvyac.github.io/b/Andyyyy64/whichllm.svg) - Finds the local LLM that runs and performs best on your hardware, ranked by recent benchmarks.
- [quantized.uk](https://quantized.uk/tools/vram-calc/) - Browser VRAM & speed calculator for local LLMs: exact GGUF bytes, hybrid-attention KV cache, MoE `--n-cpu-moe` offload, multi-GPU sizing; calibrated on real llama.cpp runs.
- [LLM Memory Calculator](https://nocthost.com/tools/llm-memory-calculator) - Browser calculator for Ollama RAM and VRAM by model, quantization, and context length, including CPU-only estimates (closed source).
- [llama-swap](https://github.com/mostlygeek/llama-swap) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/mostlygeek/llama-swap.svg) - OpenAI-compatible proxy that hot-swaps models on demand in front of llama.cpp or any local inference server.
- [Hugging Face Hub](https://huggingface.co/models) - Main source of open model weights (search for GGUF, MLX, or AWQ / GPTQ variants).
- [LocalForge](https://localai.hexmobius.com/en) - Decision reference for picking a local model or machine: separates memory fit, practical context, third-party measured speed (with quantization, runtime and concurrency) and unknowns, then shows a deployment command. Owns no test hardware and publishes no speed numbers of its own.
- [RunOnMine](https://runonmine.com/) - Free browser planner for comparing local model memory requirements by GPU or Mac configuration and task (closed source).

---

## Archived / inactive

Kept for reference; no longer maintained.

- [h2oGPT](https://github.com/h2oai/h2ogpt) ![](https://shvyac.github.io/b/h2oai/h2ogpt.svg) - Private document / image chat with local models (archived).
- [IPEX-LLM](https://github.com/intel/ipex-llm) ![](https://shvyac.github.io/b/intel/ipex-llm.svg) - Local LLM acceleration on Intel CPU / iGPU / NPU / Arc (archived).
- [Hugging Face TGI](https://github.com/huggingface/text-generation-inference) ![](https://shvyac.github.io/b/huggingface/text-generation-inference.svg) - Text Generation Inference server (archived).

---

## Related lists

- [rafska/awesome-local-llm](https://github.com/rafska/awesome-local-llm) ![](https://shvyac.github.io/b/rafska/awesome-local-llm.svg) - Platforms, tools, practices, and resources for running LLMs locally.
- [janhq/awesome-local-ai](https://github.com/janhq/awesome-local-ai) ![](https://shvyac.github.io/b/janhq/awesome-local-ai.svg) - Local AI tools curated by the Jan team.
- [vince-lam/awesome-local-llms](https://github.com/vince-lam/awesome-local-llms) ![](https://shvyac.github.io/b/vince-lam/awesome-local-llms.svg) - Compares local LLM projects by popularity and activity metrics.
- [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) ![](https://shvyac.github.io/b/Hannibal046/Awesome-LLM.svg) - General LLM resources.
- [tensorchord/Awesome-LLMOps](https://github.com/tensorchord/Awesome-LLMOps) ![](https://shvyac.github.io/b/tensorchord/Awesome-LLMOps.svg) - LLMOps and serving tools.
- [xlite-dev/Awesome-LLM-Inference](https://github.com/xlite-dev/Awesome-LLM-Inference) ![](https://shvyac.github.io/b/xlite-dev/Awesome-LLM-Inference.svg) - LLM inference papers with code.
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - Self-hosted software in general.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - The Awesome meta-list.

---

## Contributing

Contributions welcome — open a pull request to add a resource, fix a broken link, or suggest a category.

Prefer **durable official / project URLs**, short blurbs, and actively maintained open-source projects. Add a ⭐ star badge for GitHub projects, and note when an app is closed source or a project is archived. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
