# AIChat.-
# [App Name]

A lightweight, 100% offline macOS desktop chat & voice assistant app inspired by modern team communication UIs. Powered by an embedded ultra-compact local LLM (**SmolLM2-135M-Instruct**), it runs completely on-device under **100MB**—with zero API keys, zero cloud dependencies, and complete privacy.

![macOS](https://shields.io)
![Size](https://shields.io)
![Offline](https://shields.io)
![License](https://shields.io)

## ✨ Features

- **100% Offline & Private**: No API keys, no accounts, and no internet connection required. Everything runs locally on your Mac.
- **Ultra-Lightweight (< 100MB)**: Built with Tauri and quantized SmolLM2, keeping the entire `.app` bundle compact and fast.
- **Familiar 3-Column Workspace UI**: Organize your thoughts, notes, and AI chats across customizable workspaces and channels (`#general`, `#ideas`, `#english-practice`, etc.).
- **Local Voice Chat (English)**: Talk directly to the built-in AI using macOS Web Speech API (Speech-to-Text & Text-to-Speech) in a dedicated voice room—great for hands-free brainstorming or English speaking practice.
- **Local File & Image Attachments**: Drag and drop images or files into your channels, stored safely on your local machine.

## 🚀 Installation

1. Go to the [**Releases**](../../releases) page.
2. Download the latest `.dmg` or `.app.zip` file for macOS.
3. Move **[App Name].app** into your **Applications** folder.
4. *(Note: Since this is an unsigned indie app, if macOS blocks it on first launch, right-click the app and select **Open**, or run `xattr -cr /Applications/[App Name].app` in Terminal.)*

## 🛠 Tech Stack

- **Framework**: [Tauri](https://tauri.app) + React + TypeScript + Tailwind CSS
- **Local AI Engine**: [Transformers.js](https://huggingface.co)
- **Embedded Model**: [`HuggingFaceTB/SmolLM2-135M-Instruct`](https://huggingface.co) (Quantized)
- **Voice**: Web Speech API (`en-US`)

## 💻 Development

```bash
# Install dependencies
npm install

# Run in development mode
npm run tauri dev

# Build the macOS .app bundle
npm run tauri build
```

## 📄 Licenses & Credits

- This project's source code is licensed under the **MIT License**.
- Includes the quantized **SmolLM2-135M-Instruct** model by Hugging Face, licensed under the **Apache License 2.0**.
- Built with **Tauri** (Apache-2.0 / MIT).
- *Disclaimer: This is an independent personal project and is not affiliated with, endorsed by, or connected to Discord Inc.*

---
Created by [@shointelligence](https://github.com)
