# Local Training Studio

**The local AI studio for developers.** Run any open model on your own computer, build on it from
Python, JavaScript or any OpenAI or Anthropic SDK, and fine-tune it on your own task with proof that it
got better. Free and MIT licensed, on Windows, Linux and macOS: your data never leaves your machine.

**Website:** https://ganeshshankaran-collab.github.io/local-training-studio/

This repository holds Studio's **releases and documentation**. Download the app from
[Releases](https://github.com/GaneshShankaran-collab/local-training-studio/releases/latest).

## Install

1. Download the latest **LocalTrainingStudio-&lt;version&gt;.zip** from
   [Releases](https://github.com/GaneshShankaran-collab/local-training-studio/releases/latest) and
   extract it to a folder you will keep, such as `Documents\LocalTrainingStudio`.
2. Double-click **Install Local Training Studio.cmd**. On a PC with an NVIDIA GPU, the first install
   downloads about 3.2 GB for training and takes 10–20 minutes; on any other PC it installs Chat, Models
   and the local API in a few minutes (add training later from **Train**). If Windows shows "Windows protected your PC", click **More info → Run
   anyway** (beta builds are not code-signed yet).
3. Studio opens in its own window with three areas: **Chat**, **Models** and **Train**.

**Linux and macOS:** extract the ZIP and run `bash install.sh`. Then open Studio with `./studio-app`
(Linux also gets an applications-menu entry; on a Mac, double-click `Local Training Studio.command`).
Use it from a terminal with `./studio --help`.

**Needs:** Windows 10 or 11, Linux (Ubuntu 22.04 or newer tested) or macOS, and Python 3.10+ on Linux
and macOS. Chat, Models, documents, pictures and tools work on any recent PC or Mac; Studio's engine
uses CUDA, Vulkan (any GPU), Apple Metal or the CPU. Training needs an NVIDIA GPU with 6 GB or more, on
Windows or Linux; training on a Mac is not available yet.

**Update:** from 0.9.5 on, Studio checks for new versions when it opens and every hour, shows them
in a banner, and installs them by itself as it opens (Help → Software Update to turn that off).
**Update Now** installs and restarts straight away. Your models, runs and data are always kept.
Older versions are marked *Deprecated* on the releases page. To update by hand, extract a newer
ZIP over your install folder and run the installer again.

## What you can do

**Chat and Models**

- **Chat** with any local model, with streaming answers, code blocks and speed per answer. **Compare** two
  models side by side on the same messages.
- **Branches:** edit any message or regenerate any answer and keep every version; **‹ 1/3 ›** switches.
  **Search** every chat, export as Markdown or JSON, and import chats.
- **Settings for each model:** system prompt, sampling (Top P, Top K, Min P, repeat penalty, longest
  answer, stop words), context and GPU layers, used by new chats and by the local API server.
- **Faster answers with a draft model** (speculative decoding): a small model of the same family guesses
  ahead and the big one checks it, for the same answers, faster.
- **Ask your documents:** attach PDFs, Word files and code; answers cite the file and page.
- **Pictures:** show pictures to models that can see, such as Gemma 3.
- **Models:** see what is installed and in memory and how each fits your GPU; download hand-picked
  models or any GGUF model from Hugging Face.
- **Studio's own engine** (llama.cpp): runs your model files directly, including models Ollama already
  downloaded, on Windows, Linux and macOS, plus large models split into several files. Ollama is optional.
- **Apple MLX on Macs:** install Apple's own engine from inside Studio and download MLX models from
  Hugging Face.
- **Python and JavaScript libraries** (in `sdk/` of the download, no dependencies): streaming,
  conversations, tools your model calls, JSON-schema answers, embeddings, and loading, settings and
  downloads for every model, in a few lines:

  ```python
  from local_training_studio import Studio
  print(Studio().model("qwen3:8b").respond("What is a Python decorator?").text)
  ```
- **Local API server:** OpenAI- and Anthropic-compatible, for OpenAI SDKs, Continue, Cline, the GitHub
  Copilot app and Claude Code. Start it in **Models** or with `studio serve`.
- **Pick the exact model file:** every quantization on Hugging Face, with its size and whether it fits.
- **Tested on every change** on clean Windows, Linux and macOS machines, with real model answers.
- **Tools:** models can use a clock, an exact calculator, Studio's video tool and any MCP server; anything
  that acts asks you first. JSON and schema answers, presets, and a command line (`studio`).

**Train your own model**

- **Data:** start from free datasets that allow commercial use, your own CSV or Excel file, or a
  5-minute demo. Studio checks the data and can draft more examples in your style.
- **Model:** Studio picks the strongest model that fits your graphics card.
- **Train:** live progress, time left and learning curves.
- **Test:** ask your own questions to the original and the trained model side by side, and get a
  before-and-after score on examples the model never saw.
- **Use it:** add it to Ollama, then follow the steps for a terminal, the GitHub Copilot app,
  VS Code, or your own app, and check the connection.

**Train a video style (Wan 2.1)**

- Give Studio a folder of short clips with captions; it trains a video LoRA on your GPU, shows
  before-and-after videos, and adds a **make_video** tool to the GitHub Copilot app so you can ask
  for videos in your style. Video needs about 16 GB of free graphics memory and a one-time
  download of about 19 GB.

## Beta testers

Start with [BETA.md](BETA.md). Send feedback privately from Studio's **Help → Send Feedback**.
Issues here are **public**: report problems with the **Problem report** or **Beta feedback** form,
and leave out private data.

## Privacy

Your examples, prompts and answers never leave your PC. Studio goes online only to download
models, the datasets you choose, and updates. If you agree when Studio asks, it also sends
anonymous usage statistics, never your data. See [TELEMETRY.md](TELEMETRY.md).

## License

[MIT](LICENSE). Models you download and train keep their own licenses, which Studio shows.
