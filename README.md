# 👻 Ghost NLG

> **Natural Language Generator for Ghost CMS** — Describe a post in plain English. Ghost publishes it.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green)](https://nodejs.org)
[![Ghost](https://img.shields.io/badge/Ghost-5.x-15171a?logo=ghost)](https://ghost.org)
[![Claude API](https://img.shields.io/badge/Powered%20by-Claude%20API-ff0095)](https://anthropic.com)

---

## ✨ What Is This?

**Ghost NLG** is an AI-powered content generation layer for [Ghost CMS](https://ghost.org). It takes a short natural language prompt and produces a fully structured blog post — complete with headings, SEO metadata, and tags — then publishes it directly via the Ghost Admin API.

No manual writing. No copy-paste. Just describe what you want.

---

## 🚀 Quick Start

```bash
# Install
npm install -g ghost-nlg

# Configure your Ghost instance
ghost-nlg init

# Generate and publish a post
ghost-nlg generate --prompt "Write a beginner's guide to Docker" \
  --tone professional \
  --tags devops,docker \
  --publish
```

---

## 📦 Installation

### Prerequisites

- Node.js 18+
- A running Ghost instance (self-hosted or Ghost Pro)
- Ghost Admin API key
- Anthropic API key

### Setup

```bash
git clone https://github.com/yourname/ghost-nlg.git
cd ghost-nlg
npm install
cp .env.example .env
```

Edit `.env`:

```env
GHOST_URL=https://your-ghost-site.com
GHOST_ADMIN_API_KEY=your_admin_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
```

---

## 🛠️ Usage

### Generate a Draft

```bash
ghost-nlg generate --prompt "Top 10 VSCode extensions for Python developers" --draft
```

### Generate and Publish Immediately

```bash
ghost-nlg generate \
  --prompt "How to set up CI/CD with GitHub Actions" \
  --tone technical \
  --tags github,devops,ci-cd \
  --publish
```

### Generate a Multi-Part Series

```bash
ghost-nlg series \
  --topic "Mastering Python" \
  --parts 5 \
  --tone professional \
  --draft
```

### CLI Options

| Flag | Description | Default |
|------|-------------|---------|
| `--prompt` | Natural language description of the post | *(required)* |
| `--tone` | Writing tone: `professional`, `casual`, `technical`, `storytelling` | `professional` |
| `--tags` | Comma-separated tag list | Auto-inferred |
| `--length` | Target word count: `short`, `medium`, `long` | `medium` |
| `--publish` | Publish immediately (omit to save as draft) | `false` |
| `--draft` | Explicitly save as draft | `true` |

---

## 🏗️ Architecture

```
User Prompt
    │
    ▼
┌─────────────────┐
│   CLI / Web UI  │  ← ghost-nlg generate ...
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Claude API    │  ← Generates structured post content
│  (claude-sonnet)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Ghost Admin API │  ← Creates post with metadata, tags, SEO
│   (JWT Auth)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Ghost DB     │  ← Post stored, live on your site
└─────────────────┘
```

---

## ✅ Features

- **Prompt-to-Post** — One sentence becomes a fully structured article with H2/H3 headings
- **SEO Metadata** — Auto-generates meta title, description, Open Graph tags, and canonical URL
- **Tone Control** — Professional, Casual, Technical, or Storytelling writing modes
- **Tag Inference** — Automatically suggests relevant tags from the content
- **Series Support** — Chain prompts into a consistent multi-part blog series
- **Draft or Publish** — Flexible workflow; review before going live or publish instantly
- **Ghost Admin API v3** — Secure JWT-authenticated integration

---

## 📁 Project Structure

```
ghost-nlg/
├── src/
│   ├── cli.js          # CLI entry point
│   ├── generator.js    # Claude API integration
│   ├── publisher.js    # Ghost Admin API client
│   ├── seo.js          # SEO metadata builder
│   └── series.js       # Multi-part series logic
├── tests/
├── .env.example
├── package.json
└── README.md
```

---

## 🗺️ Roadmap

- [x] Core prompt-to-draft pipeline
- [x] Ghost Admin API authentication (JWT)
- [ ] SEO metadata auto-generation
- [ ] Tag inference from content
- [ ] Web UI (Next.js)
- [ ] Image generation via DALL-E integration
- [ ] Scheduled publishing
- [ ] Multi-user support with role-based access
- [ ] Analytics dashboard

---

## 🤝 Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change.

```bash
# Run tests
npm test

# Lint
npm run lint
```

---

## 📄 License

[MIT](LICENSE) © 2026 Your Name
