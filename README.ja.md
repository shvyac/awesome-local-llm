# Awesome Local LLM（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**ローカル LLM** 向けの有用なリソースの厳選リストです。推論エンジン、デスクトップアプリ・チャット UI、ローカルファーストな RAG／エージェント、ファインチューニング、手元のハードに合うモデル選びのツールなどをまとめています。できるだけ公式／プロジェクトの耐久性のある URL を優先しています。

**発見・学習用のリストです。** ベンチマークやランキングではありません。ダウンロード前に各モデルのライセンスと、自分のハードウェア（VRAM／メモリ）を確認してください。⭐ バッジは GitHub のスター数をリアルタイム表示します(shields.io)。release バッジは GitHub の最新リリース日(YYYY/MM/DD、最終更新時点)を示します。last commit バッジは最新コミット日をリアルタイム表示します(shields.io)。

## 目次

- [推論エンジン・ランタイム](#推論エンジンランタイム)
- [サービングフレームワーク（GPU／サーバー）](#サービングフレームワークgpuサーバー)
- [Apple Silicon・エッジ・特殊ハードウェア](#apple-siliconエッジ特殊ハードウェア)
- [デスクトップアプリ](#デスクトップアプリ)
- [チャット UI・フロントエンド](#チャット-uiフロントエンド)
- [ローカルファーストな RAG・ナレッジ・エージェント](#ローカルファーストな-ragナレッジエージェント)
- [ファインチューニング](#ファインチューニング)
- [モデル選び・ユーティリティ](#モデル選びユーティリティ)
- [アーカイブ済み・停止中](#アーカイブ済み停止中)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## 推論エンジン・ランタイム

自分の PC（CPU や一般向け GPU）でモデルを動かすためのもの。

- [Ollama（英語）](https://ollama.com/) ![GitHub stars](https://img.shields.io/github/stars/ollama/ollama?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ollama/ollama?style=flat) - コマンド1つでオープンモデルを取得・実行できる定番ツール。ローカル REST API 付き。（[GitHub](https://github.com/ollama/ollama)）
- [llama.cpp（英語）](https://github.com/ggml-org/llama.cpp) ![GitHub stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ggml-org/llama.cpp?style=flat) - C/C++ 製の LLM 推論エンジン。GGUF 形式の本家で、多くのツールの土台。
- [LocalAI（英語）](https://localai.io/) ![GitHub stars](https://img.shields.io/github/stars/mudler/LocalAI?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mudler/LocalAI?style=flat) - LLM・画像認識・音声・画像生成・動画に対応した OpenAI／Anthropic 互換 API サーバー。GPU なしでも動作。（[GitHub](https://github.com/mudler/LocalAI)）
- [llamafile（英語）](https://github.com/mozilla-ai/llamafile) ![GitHub stars](https://img.shields.io/github/stars/mozilla-ai/llamafile?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mozilla-ai/llamafile?style=flat) - LLM を OS をまたいで動く単一の実行ファイルとして配布・実行（Mozilla.ai）。
- [Xinference（英語）](https://github.com/xorbitsai/inference) ![GitHub stars](https://img.shields.io/github/stars/xorbitsai/inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/xorbitsai/inference?style=flat) - llama.cpp・vLLM・SGLang・transformers などを OpenAI 互換の統一 API で扱える推論基盤。
- [PowerInfer（英語）](https://github.com/Tiiny-AI/PowerInfer) ![GitHub stars](https://img.shields.io/github/stars/Tiiny-AI/PowerInfer?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Tiiny-AI/PowerInfer?style=flat) - 一般向け GPU でのローカル実行に特化した高速推論。
- [ExLlamaV2（英語）](https://github.com/turboderp-org/exllamav2) ![GitHub stars](https://img.shields.io/github/stars/turboderp-org/exllamav2?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F07%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/turboderp-org/exllamav2?style=flat) - 最近の一般向け GPU で LLM を高速に動かす推論ライブラリ（後継は ExLlamaV3）。
- [ExLlamaV3（英語）](https://github.com/turboderp-org/exllamav3) ![GitHub stars](https://img.shields.io/github/stars/turboderp-org/exllamav3?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/turboderp-org/exllamav3?style=flat) - ExLlamaV2 の後継。EXL3 量子化と一般向け GPU 向けの最適化推論ライブラリ。
- [RamaLama（英語）](https://github.com/containers/ramalama) ![GitHub stars](https://img.shields.io/github/stars/containers/ramalama?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/containers/ramalama?style=flat) - コンテナ（Podman／Docker）でモデルを取得・実行・サービングする CLI。llama.cpp／vLLM バックエンド、RAG 対応。
- [Docker Model Runner（英語）](https://github.com/docker/model-runner) ![GitHub stars](https://img.shields.io/github/stars/docker/model-runner?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/docker/model-runner?style=flat) - Docker Hub／Hugging Face のモデルを OCI アーティファクトとして取得・実行。OpenAI 互換 API 付きで Docker Desktop／Docker Engine に統合。
- [KoboldCpp（英語）](https://github.com/LostRuins/koboldcpp) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LostRuins/koboldcpp?style=flat) - llama.cpp ベースの GGUF モデル実行ツール。単一ファイル・インストール不要で、KoboldAI Lite の Web UI を同梱。
- [mistral.rs（英語）](https://github.com/EricLBuehler/mistral.rs) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/EricLBuehler/mistral.rs?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/EricLBuehler/mistral.rs?style=flat) - テキスト・画像・動画・音声モデルに対応する Rust 製推論エンジン。読み込み時量子化（ISQ）、OpenAI／Anthropic 互換サーバー付き。

---

## サービングフレームワーク（GPU／サーバー）

ワークステーションや社内サーバー向けの高スループットなエンジン。

- [vLLM（英語）](https://docs.vllm.ai/) ![GitHub stars](https://img.shields.io/github/stars/vllm-project/vllm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/vllm-project/vllm?style=flat) - 高スループットでメモリ効率の良い推論・配信エンジン。（[GitHub](https://github.com/vllm-project/vllm)）
- [SGLang（英語）](https://github.com/sgl-project/sglang) ![GitHub stars](https://img.shields.io/github/stars/sgl-project/sglang?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/sgl-project/sglang?style=flat) - LLM・マルチモーダルモデル向けの高性能サービングフレームワーク。
- [LMDeploy（英語）](https://github.com/InternLM/lmdeploy) ![GitHub stars](https://img.shields.io/github/stars/InternLM/lmdeploy?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/InternLM/lmdeploy?style=flat) - LLM の圧縮・デプロイ・配信ツールキット（TurboMind エンジン）。
- [TensorRT-LLM（英語）](https://github.com/NVIDIA/TensorRT-LLM) ![GitHub stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/NVIDIA/TensorRT-LLM?style=flat) - NVIDIA GPU（RTX ワークステーションからデータセンターまで）向けに最適化された NVIDIA の LLM 推論ライブラリ・ランタイム。
- [KTransformers（英語）](https://github.com/kvcache-ai/ktransformers) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/kvcache-ai/ktransformers?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F15-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/kvcache-ai/ktransformers?style=flat) - CPU と GPU を組み合わせたヘテロジニアスな LLM 推論・ファインチューニング基盤。限られた GPU メモリで大規模 MoE モデルを動かす用途向け。

---

## Apple Silicon・エッジ・特殊ハードウェア

- [MLX（英語）](https://github.com/ml-explore/mlx) ![GitHub stars](https://img.shields.io/github/stars/ml-explore/mlx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F25-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ml-explore/mlx?style=flat) - Apple による Apple Silicon 向け計算フレームワーク。（LLM の実行は [mlx-lm](https://github.com/ml-explore/mlx-lm) ![GitHub stars](https://img.shields.io/github/stars/ml-explore/mlx-lm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/ml-explore/mlx-lm?style=flat)）
- [oMLX（英語）](https://github.com/jundot/omlx) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/jundot/omlx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/jundot/omlx?style=flat) - Apple Silicon 向けの MLX ベース LLM サーバー。連続バッチ処理と SSD キャッシュに対応し、macOS のメニューバーから管理。
- [MLC LLM（英語）](https://llm.mlc.ai/) ![GitHub stars](https://img.shields.io/github/stars/mlc-ai/mlc-llm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/mlc-ai/mlc-llm?style=flat) - 機械学習コンパイルでスマホ・ブラウザ・GPU などへ展開できる汎用エンジン。（[GitHub](https://github.com/mlc-ai/mlc-llm)）
- [exo（英語）](https://github.com/exo-explore/exo) ![GitHub stars](https://img.shields.io/github/stars/exo-explore/exo?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F04%2F23-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/exo-explore/exo?style=flat) - 手持ちの複数デバイスをつないで大きなモデルを分散実行。
- [BitNet（英語）](https://github.com/microsoft/BitNet) ![GitHub stars](https://img.shields.io/github/stars/microsoft/BitNet?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/microsoft/BitNet?style=flat) - Microsoft 公式の 1ビット LLM 推論フレームワーク（CPU でも軽快）。
- [Lemonade（英語）](https://github.com/lemonade-sdk/lemonade) ![GitHub stars](https://img.shields.io/github/stars/lemonade-sdk/lemonade?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lemonade-sdk/lemonade?style=flat) - AMD の GPU／NPU（Ryzen AI、Radeon。ROCm／Vulkan／ONNX）向けに最適化したローカル LLM サーバー。
- [OpenVINO GenAI（英語）](https://github.com/openvinotoolkit/openvino.genai) ![GitHub stars](https://img.shields.io/github/stars/openvinotoolkit/openvino.genai?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/openvinotoolkit/openvino.genai?style=flat) - Intel の CPU／GPU／NPU 上で生成 AI モデルをシンプルな C++／Python API で実行（OpenVINO Runtime）。
- [WebLLM（英語）](https://github.com/mlc-ai/web-llm) ![GitHub stars](https://img.shields.io/github/stars/mlc-ai/web-llm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mlc-ai/web-llm?style=flat) - WebGPU でブラウザ内だけで LLM を実行。OpenAI 互換の JavaScript API（MLC）。
- [LiteRT-LM（英語）](https://github.com/google-ai-edge/LiteRT-LM) ![GitHub stars](https://img.shields.io/github/stars/google-ai-edge/LiteRT-LM?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/google-ai-edge/LiteRT-LM?style=flat) - Google のエッジ向けオープンソース LLM 推論フレームワーク（Android・iOS・デスクトップ・組み込み）。Chrome や Pixel のオンデバイス生成 AI にも使われている。
- [ExecuTorch（英語）](https://github.com/pytorch/executorch) ![GitHub stars](https://img.shields.io/github/stars/pytorch/executorch?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/pytorch/executorch?style=flat) - スマホ・組み込み・エッジ機器でモデルを動かす PyTorch 公式のオンデバイス実行環境（Llama などの LLM に対応）。
- [Cactus（英語）](https://github.com/cactus-compute/cactus) ![GitHub stars](https://img.shields.io/github/stars/cactus-compute/cactus?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/cactus-compute/cactus?style=flat) - スマホなど一般向け端末で動く 50MB 未満のオンデバイス推論 SDK。LLM・音声・画像・ツール呼び出しに対応。
- [Apple Foundation Models framework（英語）](https://developer.apple.com/foundation-models-framework/) - iOS／iPadOS／macOS の Apple Intelligence に内蔵されたオンデバイス基盤モデルを Swift から呼ぶ API（モデルのダウンロード不要）。同じ API でサーバー側モデルも利用でき、Apple は Python SDK も提供。
- [Gemini Nano（英語）](https://developer.android.com/ai/gemini-nano) - Android（AICore）と Chrome に内蔵された Google のオンデバイスモデル。ML Kit GenAI API や Chrome の Prompt API から利用（対応端末のみ）。

---

## デスクトップアプリ

モデルのダウンロードからオフラインでのチャットまで完結するアプリ。

- [LM Studio（英語）](https://lmstudio.ai/) - ローカルモデルを探して実行できる人気のデスクトップアプリ（本体はクローズドソース。[lms CLI](https://github.com/lmstudio-ai/lms) ![GitHub stars](https://img.shields.io/github/stars/lmstudio-ai/lms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/lmstudio-ai/lms?style=flat) はオープンソース）。同じ開発元から、オープンモデル向けの別アプリのエージェント [Bionic](https://lmstudio.ai/blog/introducing-lm-studio-bionic) も提供。
- [Jan（英語）](https://jan.ai/) ![GitHub stars](https://img.shields.io/github/stars/janhq/jan?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F28-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/janhq/jan?style=flat) - 完全オフラインで動く、オープンソースの ChatGPT 代替。（[GitHub](https://github.com/janhq/jan)）
- [GPT4All（英語）](https://www.nomic.ai/gpt4all) ![GitHub stars](https://img.shields.io/github/stars/nomic-ai/gpt4all?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F02%2F25-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/nomic-ai/gpt4all?style=flat) - どの端末でもローカル LLM を動かせるアプリ（Nomic、2025 年 5 月以降コミットなし）。（[GitHub](https://github.com/nomic-ai/gpt4all)）
- [textgen（旧 text-generation-webui）（英語）](https://github.com/oobabooga/textgen) ![GitHub stars](https://img.shields.io/github/stars/oobabooga/textgen?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F20-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/oobabooga/textgen?style=flat) - ローカル LLM 用のオープンソースデスクトップアプリ。OpenAI／Anthropic 互換 API 付き。
- [AnythingLLM（英語）](https://anythingllm.com/) ![GitHub stars](https://img.shields.io/github/stars/Mintplex-Labs/anything-llm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Mintplex-Labs/anything-llm?style=flat) - RAG とエージェント機能を備えたローカルファーストのデスクトップ／セルフホストアプリ。（[GitHub](https://github.com/Mintplex-Labs/anything-llm)）

---

## チャット UI・フロントエンド

Ollama、llama.cpp、各種 OpenAI 互換エンドポイントにつないで使う画面。

- [Open WebUI（英語）](https://openwebui.com/) ![GitHub stars](https://img.shields.io/github/stars/open-webui/open-webui?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/open-webui/open-webui?style=flat) - Ollama や OpenAI 互換 API 向けの高機能なセルフホスト Web UI（RAG、MCP 対応）。（[GitHub](https://github.com/open-webui/open-webui)）
- [LobeHub（英語）](https://github.com/lobehub/lobehub) ![GitHub stars](https://img.shields.io/github/stars/lobehub/lobehub?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F03-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lobehub/lobehub?style=flat) - ローカル／クラウド両対応のエージェントワークスペース兼チャット UI（旧 Lobe Chat）。
- [Cherry Studio（英語）](https://github.com/CherryHQ/cherry-studio) ![GitHub stars](https://img.shields.io/github/stars/CherryHQ/cherry-studio?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/CherryHQ/cherry-studio?style=flat) - アシスタントやエージェント機能を備えたデスクトップ AI クライアント。Ollama などに対応。
- [Chatbox（英語）](https://github.com/chatboxai/chatbox) ![GitHub stars](https://img.shields.io/github/stars/chatboxai/chatbox?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/chatboxai/chatbox?style=flat) - Ollama に対応したクロスプラットフォームの AI クライアント。
- [SillyTavern（英語）](https://github.com/SillyTavern/SillyTavern) ![GitHub stars](https://img.shields.io/github/stars/SillyTavern/SillyTavern?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/SillyTavern/SillyTavern?style=flat) - 上級者向けの LLM フロントエンド（キャラクター／ロールプレイ向け）。

---

## ローカルファーストな RAG・ナレッジ・エージェント

- [PrivateGPT（英語）](https://github.com/zylon-ai/private-gpt) ![GitHub stars](https://img.shields.io/github/stars/zylon-ai/private-gpt?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F06%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/zylon-ai/private-gpt?style=flat) - ローカルモデルでプライベート AI アプリを作るための API 基盤（RAG、ツール、MCP、Text-to-SQL）。
- [Khoj（英語）](https://khoj.dev/) ![GitHub stars](https://img.shields.io/github/stars/khoj-ai/khoj?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F03%2F26-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/khoj-ai/khoj?style=flat) - 手元の文書や Web をもとに答えるセルフホスト可能な「AI セカンドブレイン」。ローカル LLM にも対応（クラウド版 Khoj Cloud は 2026年4月に終了。2026年8月以降コミットなし）。（[GitHub](https://github.com/khoj-ai/khoj)）
- [Langchain-Chatchat（中国語／英語）](https://github.com/chatchat-space/Langchain-Chatchat) ![GitHub stars](https://img.shields.io/github/stars/chatchat-space/Langchain-Chatchat?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F07%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/chatchat-space/Langchain-Chatchat?style=flat) - ローカルナレッジベースの RAG／エージェントアプリ（ChatGLM、Qwen、Llama。中国語圏向け）。
- [Local Deep Research（英語）](https://github.com/LearningCircuit/local-deep-research) ![GitHub stars](https://img.shields.io/github/stars/LearningCircuit/local-deep-research?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F05-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/LearningCircuit/local-deep-research?style=flat) - ローカル LLM・複数の検索エンジン・手元の文書を使うディープリサーチツール。
- [AgenticSeek（英語）](https://github.com/Fosowl/agenticSeek) ![GitHub stars](https://img.shields.io/github/stars/Fosowl/agenticSeek?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Fosowl/agenticSeek?style=flat) - Web 閲覧・コーディング・計画を行う完全ローカルの自律エージェント。
- [llmware（英語）](https://github.com/llmware-ai/llmware) ![GitHub stars](https://img.shields.io/github/stars/llmware-ai/llmware?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F01-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/llmware-ai/llmware?style=flat) - 小型の特化モデルで企業向け RAG パイプラインを作るフレームワーク。
- [Meetily（英語）](https://github.com/Zackriya-Solutions/meetily) ![GitHub stars](https://img.shields.io/github/stars/Zackriya-Solutions/meetily?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Zackriya-Solutions/meetily?style=flat) - プライバシー重視の AI 会議メモ（Windows／macOS）。端末内で Whisper／Parakeet 文字起こし・話者分離、要約は Ollama などで。

---

## ファインチューニング

- [Unsloth（英語）](https://unsloth.ai/) ![GitHub stars](https://img.shields.io/github/stars/unslothai/unsloth?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/unslothai/unsloth?style=flat) - 高速・省メモリなファインチューニングと強化学習。手元の PC でモデルを実行・学習できる無料のオープンソースアプリ Unsloth Desktop も提供。（[GitHub](https://github.com/unslothai/unsloth)）
- [LlamaFactory（英語）](https://github.com/hiyouga/LlamaFactory) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/hiyouga/LlamaFactory?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F30-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/hiyouga/LlamaFactory?style=flat) - 100 以上の LLM・視覚言語モデルに対応する統合ファインチューニング基盤（LoRA、QLoRA、RLHF 系手法）。CLI と Web UI を提供。
- [Axolotl（英語）](https://github.com/axolotl-ai-cloud/axolotl) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/axolotl-ai-cloud/axolotl?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F10%2F27-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/axolotl-ai-cloud/axolotl?style=flat) - YAML 設定ファイルで多様なオープンモデルをファインチューニング。単一 GPU からマルチ GPU まで対応。

---

## モデル選び・ユーティリティ

- [whichllm（英語）](https://github.com/Andyyyy64/whichllm) ![GitHub stars](https://img.shields.io/github/stars/Andyyyy64/whichllm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Andyyyy64/whichllm?style=flat) - 手元のハードで動き、最も性能が出るローカル LLM を最新ベンチマークで選んでくれるツール。
- [quantized.uk](https://quantized.uk/tools/vram-calc/) - ローカル LLM 向けブラウザ VRAM / 速度計算機。正確な GGUF バイト数、hybrid-attention KV、MoE `--n-cpu-moe` オフロード、マルチ GPU。llama.cpp 実測で校正。
- [llama-swap（英語）](https://github.com/mostlygeek/llama-swap) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/mostlygeek/llama-swap?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mostlygeek/llama-swap?style=flat) - llama.cpp など任意のローカル推論サーバーの前段に置き、リクエストに応じてモデルを自動で切り替える OpenAI 互換プロキシ。
- [Hugging Face Hub（英語）](https://huggingface.co/models) - オープンモデルの主な入手先（GGUF、MLX、AWQ／GPTQ 版などで検索）。

---

## アーカイブ済み・停止中

参考として残しています。メンテナンスは終了しています。

- [h2oGPT（英語）](https://github.com/h2oai/h2ogpt) ![GitHub stars](https://img.shields.io/github/stars/h2oai/h2ogpt?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2024%2F06%2F04-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/h2oai/h2ogpt?style=flat) - ローカルモデルで文書や画像とチャットできるツール（アーカイブ済み）。
- [IPEX-LLM（英語）](https://github.com/intel/ipex-llm) ![GitHub stars](https://img.shields.io/github/stars/intel/ipex-llm?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F04%2F07-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/intel/ipex-llm?style=flat) - Intel の CPU／内蔵 GPU／NPU／Arc 向けローカル LLM 高速化（アーカイブ済み）。
- [Hugging Face TGI（英語）](https://github.com/huggingface/text-generation-inference) ![GitHub stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F12%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/huggingface/text-generation-inference?style=flat) - Text Generation Inference サーバー（アーカイブ済み）。

---

## 関連リスト

- [rafska/awesome-local-llm（英語）](https://github.com/rafska/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/rafska/awesome-local-llm?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/rafska/awesome-local-llm?style=flat) - LLM をローカルで動かすための基盤・ツール・実践・リソース集。
- [janhq/awesome-local-ai（英語）](https://github.com/janhq/awesome-local-ai) ![GitHub stars](https://img.shields.io/github/stars/janhq/awesome-local-ai?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/janhq/awesome-local-ai?style=flat) - Jan チームによるローカル AI ツール集。
- [vince-lam/awesome-local-llms（英語）](https://github.com/vince-lam/awesome-local-llms) ![GitHub stars](https://img.shields.io/github/stars/vince-lam/awesome-local-llms?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/vince-lam/awesome-local-llms?style=flat) - ローカル LLM プロジェクトを人気度・活発さの指標で比較。
- [Hannibal046/Awesome-LLM（英語）](https://github.com/Hannibal046/Awesome-LLM) ![GitHub stars](https://img.shields.io/github/stars/Hannibal046/Awesome-LLM?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/Hannibal046/Awesome-LLM?style=flat) - LLM 全般のリソース。
- [tensorchord/Awesome-LLMOps（英語）](https://github.com/tensorchord/Awesome-LLMOps) ![GitHub stars](https://img.shields.io/github/stars/tensorchord/Awesome-LLMOps?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/tensorchord/Awesome-LLMOps?style=flat) - LLMOps・配信ツール。
- [xlite-dev/Awesome-LLM-Inference（英語）](https://github.com/xlite-dev/Awesome-LLM-Inference) ![GitHub stars](https://img.shields.io/github/stars/xlite-dev/Awesome-LLM-Inference?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2025%2F06%2F17-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/xlite-dev/Awesome-LLM-Inference?style=flat) - LLM 推論の論文とコード。
- [awesome-selfhosted/awesome-selfhosted（英語）](https://github.com/awesome-selfhosted/awesome-selfhosted) ![GitHub stars](https://img.shields.io/github/stars/awesome-selfhosted/awesome-selfhosted?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2023%2F08%2F22-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/awesome-selfhosted/awesome-selfhosted?style=flat) - セルフホスト用ソフト全般。
- [sindresorhus/awesome（英語）](https://github.com/sindresorhus/awesome) ![GitHub stars](https://img.shields.io/github/stars/sindresorhus/awesome?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/sindresorhus/awesome?style=flat) - Awesome のメタリスト。

---

## コントリビューション

コントリビューション歓迎です。リソース追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式／プロジェクトの耐久性のある URL**、短い説明、継続的にメンテナンスされているオープンソースプロジェクトを優先してください。GitHub のプロジェクトには ⭐ スター数バッジを付け、クローズドソースのアプリやアーカイブ済みのプロジェクトはその旨を明記してください。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
