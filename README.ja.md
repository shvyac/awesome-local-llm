# Awesome Local LLM（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**ローカル LLM** 向けの有用なリソースの厳選リストです。推論エンジン、デスクトップアプリ・チャット UI、ローカルファーストな RAG／エージェント、ファインチューニング、手元のハードに合うモデル選びのツールなどをまとめています。できるだけ公式／プロジェクトの耐久性のある URL を優先しています。

**発見・学習用のリストです。** ベンチマークやランキングではありません。ダウンロード前に各モデルのライセンスと、自分のハードウェア（VRAM／メモリ）を確認してください。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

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

- [Ollama（英語）](https://ollama.com/) ![](https://shvyac.github.io/b/ollama/ollama.svg) - コマンド1つでオープンモデルを取得・実行できる定番ツール。ローカル REST API 付き。（[GitHub](https://github.com/ollama/ollama)）
- [llama.cpp（英語）](https://github.com/ggml-org/llama.cpp) ![](https://shvyac.github.io/b/ggml-org/llama.cpp.svg) - C/C++ 製の LLM 推論エンジン。GGUF 形式の本家で、多くのツールの土台。
- [LocalAI（英語）](https://localai.io/) ![](https://shvyac.github.io/b/mudler/LocalAI.svg) - LLM・画像認識・音声・画像生成・動画に対応した OpenAI／Anthropic 互換 API サーバー。GPU なしでも動作。（[GitHub](https://github.com/mudler/LocalAI)）
- [llamafile（英語）](https://github.com/mozilla-ai/llamafile) ![](https://shvyac.github.io/b/mozilla-ai/llamafile.svg) - LLM を OS をまたいで動く単一の実行ファイルとして配布・実行（Mozilla.ai）。
- [Xinference（英語）](https://github.com/xorbitsai/inference) ![](https://shvyac.github.io/b/xorbitsai/inference.svg) - llama.cpp・vLLM・SGLang・transformers などを OpenAI 互換の統一 API で扱える推論基盤。
- [PowerInfer（英語）](https://github.com/Tiiny-AI/PowerInfer) ![](https://shvyac.github.io/b/Tiiny-AI/PowerInfer.svg) - 一般向け GPU でのローカル実行に特化した高速推論。
- [ExLlamaV2（英語）](https://github.com/turboderp-org/exllamav2) ![](https://shvyac.github.io/b/turboderp-org/exllamav2.svg) - 最近の一般向け GPU で LLM を高速に動かす推論ライブラリ（後継は ExLlamaV3）。
- [ExLlamaV3（英語）](https://github.com/turboderp-org/exllamav3) ![](https://shvyac.github.io/b/turboderp-org/exllamav3.svg) - ExLlamaV2 の後継。EXL3 量子化と一般向け GPU 向けの最適化推論ライブラリ。
- [RamaLama（英語）](https://github.com/containers/ramalama) ![](https://shvyac.github.io/b/containers/ramalama.svg) - コンテナ（Podman／Docker）でモデルを取得・実行・サービングする CLI。llama.cpp／vLLM バックエンド、RAG 対応。
- [Docker Model Runner（英語）](https://github.com/docker/model-runner) ![](https://shvyac.github.io/b/docker/model-runner.svg) - Docker Hub／Hugging Face のモデルを OCI アーティファクトとして取得・実行。OpenAI 互換 API 付きで Docker Desktop／Docker Engine に統合。
- [KoboldCpp（英語）](https://github.com/LostRuins/koboldcpp) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/LostRuins/koboldcpp.svg) - llama.cpp ベースの GGUF モデル実行ツール。単一ファイル・インストール不要で、KoboldAI Lite の Web UI を同梱。
- [mistral.rs（英語）](https://github.com/EricLBuehler/mistral.rs) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/EricLBuehler/mistral.rs.svg) - テキスト・画像・動画・音声モデルに対応する Rust 製推論エンジン。読み込み時量子化（ISQ）、OpenAI／Anthropic 互換サーバー付き。

---

## サービングフレームワーク（GPU／サーバー）

ワークステーションや社内サーバー向けの高スループットなエンジン。

- [vLLM（英語）](https://docs.vllm.ai/) ![](https://shvyac.github.io/b/vllm-project/vllm.svg) - 高スループットでメモリ効率の良い推論・配信エンジン。（[GitHub](https://github.com/vllm-project/vllm)）
- [SGLang（英語）](https://github.com/sgl-project/sglang) ![](https://shvyac.github.io/b/sgl-project/sglang.svg) - LLM・マルチモーダルモデル向けの高性能サービングフレームワーク。
- [LMDeploy（英語）](https://github.com/InternLM/lmdeploy) ![](https://shvyac.github.io/b/InternLM/lmdeploy.svg) - LLM の圧縮・デプロイ・配信ツールキット（TurboMind エンジン）。
- [TensorRT-LLM（英語）](https://github.com/NVIDIA/TensorRT-LLM) ![](https://shvyac.github.io/b/NVIDIA/TensorRT-LLM.svg) - NVIDIA GPU（RTX ワークステーションからデータセンターまで）向けに最適化された NVIDIA の LLM 推論ライブラリ・ランタイム。
- [KTransformers（英語）](https://github.com/kvcache-ai/ktransformers) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/kvcache-ai/ktransformers.svg) - CPU と GPU を組み合わせたヘテロジニアスな LLM 推論・ファインチューニング基盤。限られた GPU メモリで大規模 MoE モデルを動かす用途向け。

---

## Apple Silicon・エッジ・特殊ハードウェア

- [MLX（英語）](https://github.com/ml-explore/mlx) ![](https://shvyac.github.io/b/ml-explore/mlx.svg) - Apple による Apple Silicon 向け計算フレームワーク。（LLM の実行は [mlx-lm](https://github.com/ml-explore/mlx-lm) ![](https://shvyac.github.io/b/ml-explore/mlx-lm.svg)）
- [oMLX（英語）](https://github.com/jundot/omlx) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/jundot/omlx.svg) - Apple Silicon 向けの MLX ベース LLM サーバー。連続バッチ処理と SSD キャッシュに対応し、macOS のメニューバーから管理。
- [MLC LLM（英語）](https://llm.mlc.ai/) ![](https://shvyac.github.io/b/mlc-ai/mlc-llm.svg) - 機械学習コンパイルでスマホ・ブラウザ・GPU などへ展開できる汎用エンジン。（[GitHub](https://github.com/mlc-ai/mlc-llm)）
- [exo（英語）](https://github.com/exo-explore/exo) ![](https://shvyac.github.io/b/exo-explore/exo.svg) - 手持ちの複数デバイスをつないで大きなモデルを分散実行。
- [BitNet（英語）](https://github.com/microsoft/BitNet) ![](https://shvyac.github.io/b/microsoft/BitNet.svg) - Microsoft 公式の 1ビット LLM 推論フレームワーク（CPU でも軽快）。
- [Lemonade（英語）](https://github.com/lemonade-sdk/lemonade) ![](https://shvyac.github.io/b/lemonade-sdk/lemonade.svg) - AMD の GPU／NPU（Ryzen AI、Radeon。ROCm／Vulkan／ONNX）向けに最適化したローカル LLM サーバー。
- [OpenVINO GenAI（英語）](https://github.com/openvinotoolkit/openvino.genai) ![](https://shvyac.github.io/b/openvinotoolkit/openvino.genai.svg) - Intel の CPU／GPU／NPU 上で生成 AI モデルをシンプルな C++／Python API で実行（OpenVINO Runtime）。
- [WebLLM（英語）](https://github.com/mlc-ai/web-llm) ![](https://shvyac.github.io/b/mlc-ai/web-llm.svg) - WebGPU でブラウザ内だけで LLM を実行。OpenAI 互換の JavaScript API（MLC）。
- [LiteRT-LM（英語）](https://github.com/google-ai-edge/LiteRT-LM) ![](https://shvyac.github.io/b/google-ai-edge/LiteRT-LM.svg) - Google のエッジ向けオープンソース LLM 推論フレームワーク（Android・iOS・デスクトップ・組み込み）。Chrome や Pixel のオンデバイス生成 AI にも使われている。
- [ExecuTorch（英語）](https://github.com/pytorch/executorch) ![](https://shvyac.github.io/b/pytorch/executorch.svg) - スマホ・組み込み・エッジ機器でモデルを動かす PyTorch 公式のオンデバイス実行環境（Llama などの LLM に対応）。
- [Cactus（英語）](https://github.com/cactus-compute/cactus) ![](https://shvyac.github.io/b/cactus-compute/cactus.svg) - スマホなど一般向け端末で動く 50MB 未満のオンデバイス推論 SDK。LLM・音声・画像・ツール呼び出しに対応。
- [Apple Foundation Models framework（英語）](https://developer.apple.com/foundation-models-framework/) - iOS／iPadOS／macOS の Apple Intelligence に内蔵されたオンデバイス基盤モデルを Swift から呼ぶ API（モデルのダウンロード不要）。同じ API でサーバー側モデルも利用でき、Apple は Python SDK も提供。
- [Gemini Nano（英語）](https://developer.android.com/ai/gemini-nano) - Android（AICore）と Chrome に内蔵された Google のオンデバイスモデル。ML Kit GenAI API や Chrome の Prompt API から利用（対応端末のみ）。

---

## デスクトップアプリ

モデルのダウンロードからオフラインでのチャットまで完結するアプリ。

- [LM Studio（英語）](https://lmstudio.ai/) - ローカルモデルを探して実行できる人気のデスクトップアプリ（本体はクローズドソース。[lms CLI](https://github.com/lmstudio-ai/lms) ![](https://shvyac.github.io/b/lmstudio-ai/lms.svg) はオープンソース）。同じ開発元から、オープンモデル向けの別アプリのエージェント [Bionic](https://lmstudio.ai/blog/introducing-lm-studio-bionic) も提供。
- [Jan（英語）](https://jan.ai/) ![](https://shvyac.github.io/b/janhq/jan.svg) - 完全オフラインで動く、オープンソースの ChatGPT 代替。（[GitHub](https://github.com/janhq/jan)）
- [GPT4All（英語）](https://www.nomic.ai/gpt4all) ![](https://shvyac.github.io/b/nomic-ai/gpt4all.svg) - どの端末でもローカル LLM を動かせるアプリ（Nomic、2025 年 5 月以降コミットなし）。（[GitHub](https://github.com/nomic-ai/gpt4all)）
- [textgen（旧 text-generation-webui）（英語）](https://github.com/oobabooga/textgen) ![](https://shvyac.github.io/b/oobabooga/textgen.svg) - ローカル LLM 用のオープンソースデスクトップアプリ。OpenAI／Anthropic 互換 API 付き。
- [AnythingLLM（英語）](https://anythingllm.com/) ![](https://shvyac.github.io/b/Mintplex-Labs/anything-llm.svg) - RAG とエージェント機能を備えたローカルファーストのデスクトップ／セルフホストアプリ。（[GitHub](https://github.com/Mintplex-Labs/anything-llm)）

- [Ergo（英語）](https://github.com/tudor-22/Ergo) ![](https://shvyac.github.io/b/tudor-22/Ergo.svg) - チャット、コーディング、ディープリサーチ、ブラウザ自動化に使えるローカルファーストのデスクトップ AI ワークスペース。ローカル LLM（Ollama、LM Studio、llama.cpp、vLLM）またはクラウドプロバイダーを実行でき、コンピューター操作、永続メモリ、MCP に対応（macOS、Apache-2.0）。

---

## チャット UI・フロントエンド

Ollama、llama.cpp、各種 OpenAI 互換エンドポイントにつないで使う画面。

- [Open WebUI（英語）](https://openwebui.com/) ![](https://shvyac.github.io/b/open-webui/open-webui.svg) - Ollama や OpenAI 互換 API 向けの高機能なセルフホスト Web UI（RAG、MCP 対応）。（[GitHub](https://github.com/open-webui/open-webui)）
- [LobeHub（英語）](https://github.com/lobehub/lobehub) ![](https://shvyac.github.io/b/lobehub/lobehub.svg) - ローカル／クラウド両対応のエージェントワークスペース兼チャット UI（旧 Lobe Chat）。
- [Cherry Studio（英語）](https://github.com/CherryHQ/cherry-studio) ![](https://shvyac.github.io/b/CherryHQ/cherry-studio.svg) - アシスタントやエージェント機能を備えたデスクトップ AI クライアント。Ollama などに対応。
- [Orkas（英語）](https://github.com/Orkas-AI/Orkas) ![](https://shvyac.github.io/b/Orkas-AI/Orkas.svg) - macOS／Windows 向けのローカルファーストなデスクトップ型エージェントワークスペース（MIT）。互換性のあるローカル／リモートのモデル接続先を設定し、プロジェクトのファイルを基に専門エージェントの作業をまとめる。モデル環境は別途設定。
- [Chatbox（英語）](https://github.com/chatboxai/chatbox) ![](https://shvyac.github.io/b/chatboxai/chatbox.svg) - Ollama に対応したクロスプラットフォームの AI クライアント。
- [SillyTavern（英語）](https://github.com/SillyTavern/SillyTavern) ![](https://shvyac.github.io/b/SillyTavern/SillyTavern.svg) - 上級者向けの LLM フロントエンド（キャラクター／ロールプレイ向け）。

---

## ローカルファーストな RAG・ナレッジ・エージェント

- [JDE（英語）](https://github.com/Titanium-Devops/jde) ![](https://shvyac.github.io/b/Titanium-Devops/jde.svg) - エージェントの完了報告をタスクの各項目と実行記録に照らして確認する TypeScript ライブラリと MCP サーバー。既定ではローカルの Jebadiah 意思決定モデルを使用。
- [PrivateGPT（英語）](https://github.com/zylon-ai/private-gpt) ![](https://shvyac.github.io/b/zylon-ai/private-gpt.svg) - ローカルモデルでプライベート AI アプリを作るための API 基盤（RAG、ツール、MCP、Text-to-SQL）。
- [Khoj（英語）](https://khoj.dev/) ![](https://shvyac.github.io/b/khoj-ai/khoj.svg) - 手元の文書や Web をもとに答えるセルフホスト可能な「AI セカンドブレイン」。ローカル LLM にも対応（クラウド版 Khoj Cloud は 2026年4月に終了。2026年8月以降コミットなし）。（[GitHub](https://github.com/khoj-ai/khoj)）
- [Langchain-Chatchat（中国語／英語）](https://github.com/chatchat-space/Langchain-Chatchat) ![](https://shvyac.github.io/b/chatchat-space/Langchain-Chatchat.svg) - ローカルナレッジベースの RAG／エージェントアプリ（ChatGLM、Qwen、Llama。中国語圏向け）。
- [Local Deep Research（英語）](https://github.com/LearningCircuit/local-deep-research) ![](https://shvyac.github.io/b/LearningCircuit/local-deep-research.svg) - ローカル LLM・複数の検索エンジン・手元の文書を使うディープリサーチツール。
- [AgenticSeek（英語）](https://github.com/Fosowl/agenticSeek) ![](https://shvyac.github.io/b/Fosowl/agenticSeek.svg) - Web 閲覧・コーディング・計画を行う完全ローカルの自律エージェント。
- [llmware（英語）](https://github.com/llmware-ai/llmware) ![](https://shvyac.github.io/b/llmware-ai/llmware.svg) - 小型の特化モデルで企業向け RAG パイプラインを作るフレームワーク。
- [Meetily（英語）](https://github.com/Zackriya-Solutions/meetily) ![](https://shvyac.github.io/b/Zackriya-Solutions/meetily.svg) - プライバシー重視の AI 会議メモ（Windows／macOS）。端末内で Whisper／Parakeet 文字起こし・話者分離、要約は Ollama などで。

---

## ファインチューニング

- [Unsloth（英語）](https://unsloth.ai/) ![](https://shvyac.github.io/b/unslothai/unsloth.svg) - 高速・省メモリなファインチューニングと強化学習。手元の PC でモデルを実行・学習できる無料のオープンソースアプリ Unsloth Desktop も提供。（[GitHub](https://github.com/unslothai/unsloth)）
- [LlamaFactory（英語）](https://github.com/hiyouga/LlamaFactory) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/hiyouga/LlamaFactory.svg) - 100 以上の LLM・視覚言語モデルに対応する統合ファインチューニング基盤（LoRA、QLoRA、RLHF 系手法）。CLI と Web UI を提供。
- [Axolotl（英語）](https://github.com/axolotl-ai-cloud/axolotl) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/axolotl-ai-cloud/axolotl.svg) - YAML 設定ファイルで多様なオープンモデルをファインチューニング。単一 GPU からマルチ GPU まで対応。

---

## モデル選び・ユーティリティ

- [whichllm（英語）](https://github.com/Andyyyy64/whichllm) ![](https://shvyac.github.io/b/Andyyyy64/whichllm.svg) - 手元のハードで動き、最も性能が出るローカル LLM を最新ベンチマークで選んでくれるツール。
- [quantized.uk](https://quantized.uk/tools/vram-calc/) - ローカル LLM 向けブラウザ VRAM / 速度計算機。正確な GGUF バイト数、hybrid-attention KV、MoE `--n-cpu-moe` オフロード、マルチ GPU。llama.cpp 実測で校正。
- [LLM Memory Calculator](https://nocthost.com/tools/llm-memory-calculator) - Ollama 向けのブラウザ計算機。モデル、量子化、コンテキスト長ごとに RAM と VRAM を見積もり、CPU のみで実行する場合の RAM にも対応（クローズドソース）。
- [llama-swap（英語）](https://github.com/mostlygeek/llama-swap) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/mostlygeek/llama-swap.svg) - llama.cpp など任意のローカル推論サーバーの前段に置き、リクエストに応じてモデルを自動で切り替える OpenAI 互換プロキシ。
- [Hugging Face Hub（英語）](https://huggingface.co/models) - オープンモデルの主な入手先（GGUF、MLX、AWQ／GPTQ 版などで検索）。
- [LocalForge（英語）](https://localai.hexmobius.com/en) - ローカルモデルやマシンを選ぶための意思決定リファレンス。メモリ適合、実用コンテキスト、第三者が実測した速度（量子化・ランタイム・同時実行数つき）、不明点を分けて示し、デプロイ用コマンドを提示します。自前の検証機は持たず、独自の速度値も公開しません。
- [RunOnMine（英語）](https://runonmine.com/) - GPU や Mac の構成と用途に応じて、ローカルモデルのメモリ要件を比較できる無料のブラウザツール（クローズドソース）。

---

## アーカイブ済み・停止中

参考として残しています。メンテナンスは終了しています。

- [h2oGPT（英語）](https://github.com/h2oai/h2ogpt) ![](https://shvyac.github.io/b/h2oai/h2ogpt.svg) - ローカルモデルで文書や画像とチャットできるツール（アーカイブ済み）。
- [IPEX-LLM（英語）](https://github.com/intel/ipex-llm) ![](https://shvyac.github.io/b/intel/ipex-llm.svg) - Intel の CPU／内蔵 GPU／NPU／Arc 向けローカル LLM 高速化（アーカイブ済み）。
- [Hugging Face TGI（英語）](https://github.com/huggingface/text-generation-inference) ![](https://shvyac.github.io/b/huggingface/text-generation-inference.svg) - Text Generation Inference サーバー（アーカイブ済み）。

---

## 関連リスト

- [rafska/awesome-local-llm（英語）](https://github.com/rafska/awesome-local-llm) ![](https://shvyac.github.io/b/rafska/awesome-local-llm.svg) - LLM をローカルで動かすための基盤・ツール・実践・リソース集。
- [janhq/awesome-local-ai（英語）](https://github.com/janhq/awesome-local-ai) ![](https://shvyac.github.io/b/janhq/awesome-local-ai.svg) - Jan チームによるローカル AI ツール集。
- [vince-lam/awesome-local-llms（英語）](https://github.com/vince-lam/awesome-local-llms) ![](https://shvyac.github.io/b/vince-lam/awesome-local-llms.svg) - ローカル LLM プロジェクトを人気度・活発さの指標で比較。
- [Hannibal046/Awesome-LLM（英語）](https://github.com/Hannibal046/Awesome-LLM) ![](https://shvyac.github.io/b/Hannibal046/Awesome-LLM.svg) - LLM 全般のリソース。
- [tensorchord/Awesome-LLMOps（英語）](https://github.com/tensorchord/Awesome-LLMOps) ![](https://shvyac.github.io/b/tensorchord/Awesome-LLMOps.svg) - LLMOps・配信ツール。
- [xlite-dev/Awesome-LLM-Inference（英語）](https://github.com/xlite-dev/Awesome-LLM-Inference) ![](https://shvyac.github.io/b/xlite-dev/Awesome-LLM-Inference.svg) - LLM 推論の論文とコード。
- [awesome-selfhosted/awesome-selfhosted（英語）](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - セルフホスト用ソフト全般。
- [sindresorhus/awesome（英語）](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - Awesome のメタリスト。

---

## コントリビューション

コントリビューション歓迎です。リソース追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式／プロジェクトの耐久性のある URL**、短い説明、継続的にメンテナンスされているオープンソースプロジェクトを優先してください。GitHub のプロジェクトには ⭐ スター数バッジを付け、クローズドソースのアプリやアーカイブ済みのプロジェクトはその旨を明記してください。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
