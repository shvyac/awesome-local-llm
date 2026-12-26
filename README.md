# Awesome Local LLM

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of useful **local LLM** resources — inference engines, desktop apps and chat UIs, local-first RAG / agents, fine-tuning, and tools for picking a model that fits your hardware. Prefer durable official / project URLs.

**Discovery list only** — not a benchmark or ranking. Check each model's license and your hardware (VRAM / RAM) before downloading. ⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io).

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

- [Ollama](https://ollama.com/) ![GitHub stars](https://img.shields.io/github/stars/ollama/ollama?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ollama/ollama?style=flat) - The most popular way to pull and run open models with one command; local REST API. ([GitHub](https://github.com/ollama/ollama))
- [llama.cpp](https://github.com/ggml-org/llama.cpp) ![GitHub stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ggml-org/llama.cpp?style=flat) - LLM inference in C/C++; home of the GGUF format and the engine behind many other tools.
- [LocalAI](https://localai.io/) ![GitHub stars](https://img.shields.io/github/stars/mudler/LocalAI?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mudler/LocalAI?style=flat) - OpenAI- and Anthropic-compatible API server for LLMs, vision, voice, image, and video; no GPU required. ([GitHub](https://github.com/mudler/LocalAI))
- [llamafile](https://github.com/mozilla-ai/llamafile) ![GitHub stars](https://img.shields.io/github/stars/mozilla-ai/llamafile?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mozilla-ai/llamafile?style=flat) - Distribute and run an LLM as a single cross-platform executable (Mozilla.ai).
- [Xinference](https://github.com/xorbitsai/inference) ![GitHub stars](https://img.shields.io/github/stars/xorbitsai/inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/xorbitsai/inference?style=flat) - Unified, OpenAI-compatible inference API across llama.cpp, vLLM, SGLang, transformers, and more.
- [PowerInfer](https://github.com/Tiiny-AI/PowerInfer) ![GitHub stars](https://img.shields.io/github/stars/Tiiny-AI/PowerInfer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Tiiny-AI/PowerInfer?style=flat) - High-speed LLM serving for local deployment on consumer GPUs.
- [ExLlamaV2](https://github.com/turboderp-org/exllamav2) ![GitHub stars](https://img.shields.io/github/stars/turboderp-org/exllamav2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F07%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/turboderp-org/exllamav2?style=flat) - Fast inference library for running LLMs on modern consumer GPUs (succeeded by ExLlamaV3).
- [ExLlamaV3](https://github.com/turboderp-org/exllamav3) ![GitHub stars](https://img.shields.io/github/stars/turboderp-org/exllamav3?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/turboderp-org/exllamav3?style=flat) - Successor to ExLlamaV2: optimized EXL3 quantization and inference library for consumer GPUs.
- [RamaLama](https://github.com/containers/ramalama) ![GitHub stars](https://img.shields.io/github/stars/containers/ramalama?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/containers/ramalama?style=flat) - Pull, run, and serve models in containers (Podman / Docker) with llama.cpp or vLLM backends and RAG.
- [Docker Model Runner](https://github.com/docker/model-runner) ![GitHub stars](https://img.shields.io/github/stars/docker/model-runner?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/docker/model-runner?style=flat) - Pull and run models as OCI artifacts from Docker Hub / Hugging Face with an OpenAI-compatible API, built into Docker Desktop and Docker Engine.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LostRuins/koboldcpp?style=flat) - Single-file, zero-install runner for GGUF models built on llama.cpp, with the bundled KoboldAI Lite web UI.
- [mistral.rs](https://github.com/EricLBuehler/mistral.rs) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/EricLBuehler/mistral.rs?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/EricLBuehler/mistral.rs?style=flat) - Rust inference engine for text, vision, video, and audio models with in-situ quantization; OpenAI- and Anthropic-compatible server.

---

## Serving frameworks (GPU / server)

High-throughput engines for a workstation or on-prem server.

- [vLLM](https://docs.vllm.ai/) ![GitHub stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/vllm-project/vllm?style=flat) - High-throughput, memory-efficient inference and serving engine. ([GitHub](https://github.com/vllm-project/vllm))
- [SGLang](https://github.com/sgl-project/sglang) ![GitHub stars](https://img.shields.io/github/stars/sgl-project/sglang?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sgl-project/sglang?style=flat) - High-performance serving framework for LLMs and multimodal models.
- [AX Engine SGLang](https://github.com/defai-digital/ax-engine-sglang) ![GitHub stars](https://img.shields.io/github/stars/defai-digital/ax-engine-sglang?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F10-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/defai-digital/ax-engine-sglang?style=flat) - Adds DFlash2 accepted-prefix state replay to SGLang on supported NVIDIA GPUs.
- [LMDeploy](https://github.com/InternLM/lmdeploy) ![GitHub stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/InternLM/lmdeploy?style=flat) - Toolkit for compressing, deploying, and serving LLMs (TurboMind engine).
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/TensorRT-LLM?style=flat) - NVIDIA's optimized LLM inference library and runtime for NVIDIA GPUs (RTX workstations to data center).
- [KTransformers](https://github.com/kvcache-ai/ktransformers) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/kvcache-ai/ktransformers?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F15-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kvcache-ai/ktransformers?style=flat) - Framework for CPU-GPU heterogeneous LLM inference and fine-tuning, aimed at running large MoE models on limited GPU memory.

---

## Apple Silicon, edge & special hardware

- [MLX](https://github.com/ml-explore/mlx) ![GitHub stars](https://img.shields.io/github/stars/ml-explore/mlx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F25-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ml-explore/mlx?style=flat) - Apple's array framework for Apple silicon. ([mlx-lm](https://github.com/ml-explore/mlx-lm) ![GitHub stars](https://img.shields.io/github/stars/ml-explore/mlx-lm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ml-explore/mlx-lm?style=flat) for running LLMs)
- [oMLX](https://github.com/jundot/omlx) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/jundot/omlx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jundot/omlx?style=flat) - MLX-based LLM server for Apple Silicon with continuous batching and SSD caching, managed from the macOS menu bar.
- [MLC LLM](https://llm.mlc.ai/) ![GitHub stars](https://img.shields.io/github/stars/mlc-ai/mlc-llm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mlc-ai/mlc-llm?style=flat) - Universal deployment engine with ML compilation (phones, browsers, GPUs). ([GitHub](https://github.com/mlc-ai/mlc-llm))
- [exo](https://github.com/exo-explore/exo) ![GitHub stars](https://img.shields.io/github/stars/exo-explore/exo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/exo-explore/exo?style=flat) - Run large models across a cluster of your own devices.
- [BitNet](https://github.com/microsoft/BitNet) ![GitHub stars](https://img.shields.io/github/stars/microsoft/BitNet?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/microsoft/BitNet?style=flat) - Microsoft's official inference framework for 1-bit LLMs (CPU-friendly).
- [Lemonade](https://github.com/lemonade-sdk/lemonade) ![GitHub stars](https://img.shields.io/github/stars/lemonade-sdk/lemonade?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lemonade-sdk/lemonade?style=flat) - Local LLM server optimized for AMD GPUs and NPUs (Ryzen AI, Radeon; ROCm / Vulkan / ONNX).
- [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai) ![GitHub stars](https://img.shields.io/github/stars/openvinotoolkit/openvino.genai?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/openvinotoolkit/openvino.genai?style=flat) - Run generative models with a simple C++ / Python API on Intel CPUs, GPUs, and NPUs (OpenVINO Runtime).
- [WebLLM](https://github.com/mlc-ai/web-llm) ![GitHub stars](https://img.shields.io/github/stars/mlc-ai/web-llm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mlc-ai/web-llm?style=flat) - In-browser LLM inference with WebGPU; OpenAI-compatible JavaScript API (MLC).
- [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) ![GitHub stars](https://img.shields.io/github/stars/google-ai-edge/LiteRT-LM?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/google-ai-edge/LiteRT-LM?style=flat) - Google's open-source inference framework for LLMs on edge devices (Android, iOS, desktop, embedded); powers on-device GenAI in Chrome and Pixel.
- [ExecuTorch](https://github.com/pytorch/executorch) ![GitHub stars](https://img.shields.io/github/stars/pytorch/executorch?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/pytorch/executorch?style=flat) - PyTorch runtime for on-device AI on mobile, embedded, and edge hardware (Llama and other LLMs).
- [Cactus](https://github.com/cactus-compute/cactus) ![GitHub stars](https://img.shields.io/github/stars/cactus-compute/cactus?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/cactus-compute/cactus?style=flat) - Sub-50 MB on-device inference SDK for phones and consumer devices with LLM, voice, vision, and tool calling.
- [Apple Foundation Models framework](https://developer.apple.com/foundation-models-framework/) - Swift API for the on-device foundation model built into Apple Intelligence (no model download needed); the same API can also call server models, and Apple provides a Python SDK.
- [Gemini Nano](https://developer.android.com/ai/gemini-nano) - Google's on-device model built into Android (AICore) and Chrome, used through ML Kit GenAI APIs and the Chrome Prompt API (supported devices only).

---

## Desktop apps

All-in-one apps for downloading models and chatting offline.

- [LM Studio](https://lmstudio.ai/) - Popular desktop app for discovering and running local models (app is closed source; [lms CLI](https://github.com/lmstudio-ai/lms) ![GitHub stars](https://img.shields.io/github/stars/lmstudio-ai/lms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/lmstudio-ai/lms?style=flat) is open source). The same team also offers [Bionic](https://lmstudio.ai/blog/introducing-lm-studio-bionic), a separate agent app for open models.
- [Jan](https://jan.ai/) ![GitHub stars](https://img.shields.io/github/stars/janhq/jan?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/janhq/jan?style=flat) - Open-source ChatGPT alternative that runs 100% offline. ([GitHub](https://github.com/janhq/jan))
- [GPT4All](https://www.nomic.ai/gpt4all) ![GitHub stars](https://img.shields.io/github/stars/nomic-ai/gpt4all?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F02%2F25-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/nomic-ai/gpt4all?style=flat) - Run local LLMs on any device (Nomic; no commits since May 2025). ([GitHub](https://github.com/nomic-ai/gpt4all))
- [textgen (formerly text-generation-webui)](https://github.com/oobabooga/textgen) ![GitHub stars](https://img.shields.io/github/stars/oobabooga/textgen?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/oobabooga/textgen?style=flat) - Open-source desktop app for local LLMs with OpenAI / Anthropic-compatible API.
- [AnythingLLM](https://anythingllm.com/) ![GitHub stars](https://img.shields.io/github/stars/Mintplex-Labs/anything-llm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Mintplex-Labs/anything-llm?style=flat) - Local-first desktop / self-hosted app with RAG and agents. ([GitHub](https://github.com/Mintplex-Labs/anything-llm))

---

## Chat UIs & front-ends

Connect to Ollama, llama.cpp, or any OpenAI-compatible endpoint.

- [Open WebUI](https://openwebui.com/) ![GitHub stars](https://img.shields.io/github/stars/open-webui/open-webui?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-webui/open-webui?style=flat) - Feature-rich self-hosted web UI for Ollama and OpenAI-compatible APIs (RAG, MCP). ([GitHub](https://github.com/open-webui/open-webui))
- [LobeHub](https://github.com/lobehub/lobehub) ![GitHub stars](https://img.shields.io/github/stars/lobehub/lobehub?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lobehub/lobehub?style=flat) - Agent workspace / chat UI (formerly Lobe Chat) supporting local and cloud models.
- [Cherry Studio](https://github.com/CherryHQ/cherry-studio) ![GitHub stars](https://img.shields.io/github/stars/CherryHQ/cherry-studio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/CherryHQ/cherry-studio?style=flat) - Desktop AI client with assistants and agents; works with Ollama and other providers.
- [Chatbox](https://github.com/chatboxai/chatbox) ![GitHub stars](https://img.shields.io/github/stars/chatboxai/chatbox?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/chatboxai/chatbox?style=flat) - Cross-platform AI client with Ollama support.
- [SillyTavern](https://github.com/SillyTavern/SillyTavern) ![GitHub stars](https://img.shields.io/github/stars/SillyTavern/SillyTavern?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/SillyTavern/SillyTavern?style=flat) - LLM front-end for power users (character / role-play oriented).

---

## Local-first RAG, knowledge & agents

- [PrivateGPT](https://github.com/zylon-ai/private-gpt) ![GitHub stars](https://img.shields.io/github/stars/zylon-ai/private-gpt?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/zylon-ai/private-gpt?style=flat) - API layer for private AI apps on local models: RAG, tools, MCP, text-to-SQL.
- [Khoj](https://khoj.dev/) ![GitHub stars](https://img.shields.io/github/stars/khoj-ai/khoj?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F03%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/khoj-ai/khoj?style=flat) - Self-hostable AI second brain over your docs and the web; works with local LLMs (Khoj Cloud was sunset in April 2026; no commits since August 2026). ([GitHub](https://github.com/khoj-ai/khoj))
- [Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) ![GitHub stars](https://img.shields.io/github/stars/chatchat-space/Langchain-Chatchat?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F07%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/chatchat-space/Langchain-Chatchat?style=flat) - Local knowledge-base RAG and agent app (ChatGLM, Qwen, Llama; Chinese-oriented).
- [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) ![GitHub stars](https://img.shields.io/github/stars/LearningCircuit/local-deep-research?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LearningCircuit/local-deep-research?style=flat) - Deep-research assistant using local LLMs, multiple search engines, and private documents.
- [AgenticSeek](https://github.com/Fosowl/agenticSeek) ![GitHub stars](https://img.shields.io/github/stars/Fosowl/agenticSeek?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Fosowl/agenticSeek?style=flat) - Fully local autonomous agent that browses, codes, and plans.
- [llmware](https://github.com/llmware-ai/llmware) ![GitHub stars](https://img.shields.io/github/stars/llmware-ai/llmware?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/llmware-ai/llmware?style=flat) - Framework for enterprise RAG pipelines with small, specialized models.
- [Meetily](https://github.com/Zackriya-Solutions/meetily) ![GitHub stars](https://img.shields.io/github/stars/Zackriya-Solutions/meetily?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Zackriya-Solutions/meetily?style=flat) - Privacy-first AI meeting note taker for Windows / macOS: on-device Whisper / Parakeet transcription and speaker diarization, summaries via Ollama and others.

---

## Fine-tuning

- [Unsloth](https://unsloth.ai/) ![GitHub stars](https://img.shields.io/github/stars/unslothai/unsloth?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/unslothai/unsloth?style=flat) - Fast, memory-efficient fine-tuning and RL, plus Unsloth Desktop, a free open-source app to run and train models on your own computer. ([GitHub](https://github.com/unslothai/unsloth))
- [LlamaFactory](https://github.com/hiyouga/LlamaFactory) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/hiyouga/LlamaFactory?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/hiyouga/LlamaFactory?style=flat) - Unified fine-tuning framework for 100+ LLMs and vision-language models (LoRA, QLoRA, RLHF methods) with CLI and web UI.
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/axolotl-ai-cloud/axolotl?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/axolotl-ai-cloud/axolotl?style=flat) - Config-file (YAML) driven fine-tuning for a wide range of open models, from a single GPU to multi-GPU setups.

---

## Model selection & utilities

- [whichllm](https://github.com/Andyyyy64/whichllm) ![GitHub stars](https://img.shields.io/github/stars/Andyyyy64/whichllm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Andyyyy64/whichllm?style=flat) - Finds the local LLM that runs and performs best on your hardware, ranked by recent benchmarks.
- [quantized.uk](https://quantized.uk/tools/vram-calc/) - Browser VRAM & speed calculator for local LLMs: exact GGUF bytes, hybrid-attention KV cache, MoE `--n-cpu-moe` offload, multi-GPU sizing; calibrated on real llama.cpp runs.
- [llama-swap](https://github.com/mostlygeek/llama-swap) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/mostlygeek/llama-swap?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mostlygeek/llama-swap?style=flat) - OpenAI-compatible proxy that hot-swaps models on demand in front of llama.cpp or any local inference server.
- [Hugging Face Hub](https://huggingface.co/models) - Main source of open model weights (search for GGUF, MLX, or AWQ / GPTQ variants).

---

## Archived / inactive

Kept for reference; no longer maintained.

- [h2oGPT](https://github.com/h2oai/h2ogpt) ![GitHub stars](https://img.shields.io/github/stars/h2oai/h2ogpt?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F06%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/h2oai/h2ogpt?style=flat) - Private document / image chat with local models (archived).
- [IPEX-LLM](https://github.com/intel/ipex-llm) ![GitHub stars](https://img.shields.io/github/stars/intel/ipex-llm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F04%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/intel/ipex-llm?style=flat) - Local LLM acceleration on Intel CPU / iGPU / NPU / Arc (archived).
- [Hugging Face TGI](https://github.com/huggingface/text-generation-inference) ![GitHub stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F12%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/huggingface/text-generation-inference?style=flat) - Text Generation Inference server (archived).

---

## Related lists

- [rafska/awesome-local-llm](https://github.com/rafska/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/rafska/awesome-local-llm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/rafska/awesome-local-llm?style=flat) - Platforms, tools, practices, and resources for running LLMs locally.
- [janhq/awesome-local-ai](https://github.com/janhq/awesome-local-ai) ![GitHub stars](https://img.shields.io/github/stars/janhq/awesome-local-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/janhq/awesome-local-ai?style=flat) - Local AI tools curated by the Jan team.
- [vince-lam/awesome-local-llms](https://github.com/vince-lam/awesome-local-llms) ![GitHub stars](https://img.shields.io/github/stars/vince-lam/awesome-local-llms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/vince-lam/awesome-local-llms?style=flat) - Compares local LLM projects by popularity and activity metrics.
- [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) ![GitHub stars](https://img.shields.io/github/stars/Hannibal046/Awesome-LLM?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Hannibal046/Awesome-LLM?style=flat) - General LLM resources.
- [tensorchord/Awesome-LLMOps](https://github.com/tensorchord/Awesome-LLMOps) ![GitHub stars](https://img.shields.io/github/stars/tensorchord/Awesome-LLMOps?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/tensorchord/Awesome-LLMOps?style=flat) - LLMOps and serving tools.
- [xlite-dev/Awesome-LLM-Inference](https://github.com/xlite-dev/Awesome-LLM-Inference) ![GitHub stars](https://img.shields.io/github/stars/xlite-dev/Awesome-LLM-Inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F06%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/xlite-dev/Awesome-LLM-Inference?style=flat) - LLM inference papers with code.
- [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![GitHub stars](https://img.shields.io/github/stars/awesome-selfhosted/awesome-selfhosted?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F08%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/awesome-selfhosted/awesome-selfhosted?style=flat) - Self-hosted software in general.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![GitHub stars](https://img.shields.io/github/stars/sindresorhus/awesome?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sindresorhus/awesome?style=flat) - The Awesome meta-list.

---

## Contributing

Contributions welcome — open a pull request to add a resource, fix a broken link, or suggest a category.

Prefer **durable official / project URLs**, short blurbs, and actively maintained open-source projects. Add a ⭐ star badge for GitHub projects, and note when an app is closed source or a project is archived. Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
