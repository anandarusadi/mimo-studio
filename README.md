# MiMo Studio — AI Workspace

A full-stack AI-powered workspace built on **Xiaomi MiMo V2.5** — featuring 6 integrated tools for developers and creators.

![MiMo Studio](https://img.shields.io/badge/Powered%20by-MiMo%20V2.5-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

## Features

| Tool | Description |
|------|-------------|
| 💬 **AI Chat** | General-purpose conversational AI |
| ⚡ **Code Generator** | Generate code with explanations |
| 📊 **Data Analyzer** | Analyze data, find patterns, statistics |
| ✍️ **Writing** | Creative writing, emails, articles |
| 🌐 **Translator** | Auto-detect language, translate |
| 🔍 **Code Review** | Security, performance, best practices |

## Tech Stack

- **Frontend**: Vanilla JavaScript, CSS Custom Properties, Flexbox/Grid
- **API**: MiMo Open Platform (OpenAI-compatible)
- **Model**: Xiaomi MiMo V2.5 Pro (reasoning), V2.5 Flash (fast)
- **Design**: Light theme, responsive, Inter font

## Setup

1. Get API key from [MiMo Platform](https://platform.xiaomimimo.com)
2. Open `index.html` in browser
3. Go to Settings → paste API key
4. Start chatting!

## Architecture

```
index.html
├── CSS (custom properties, grid/flex layout)
├── JavaScript (vanilla, no framework)
│   ├── Tab routing & state management
│   ├── MiMo API integration (OpenAI-compatible)
│   ├── Markdown renderer
│   ├── Token usage tracking
│   └── LocalStorage persistence
└── 6 AI tool modules with specialized system prompts
```

## Links

- **Demo**: [GitHub Pages](https://anandarusadi.github.io/mimo-studio/)
- **MiMo API**: [platform.xiaomimimo.com](https://platform.xiaomimimo.com)
- **MiMo Docs**: [platform.xiaomimimo.com/#/docs/welcome](https://platform.xiaomimimo.com/#/docs/welcome)
