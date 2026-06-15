<h1 align="center">Wecko</h1>

<p align="center">
  Building tools for <strong>local AI</strong> — run powerful models on your own machine, no cloud required.
</p>

<p align="center">
  <a href="https://modelfit.io">🌐 modelfit.io</a> ·
  <a href="https://www.npmjs.com/package/@wecko-ai/modelfit">📦 npm</a> ·
  <a href="https://twitter.com/modelfit_io">𝕏 @modelfit_io</a> ·
  <a href="mailto:hi@modelfit.io">✉️ hi@modelfit.io</a>
</p>

---

### 🚀 ModelFit — the best local LLM for your hardware

[**modelfit.io**](https://modelfit.io) tells you exactly which open models (Ollama) your Mac or
GPU can actually run — with the right `ollama run` command, ready to go.

```bash
npx @wecko-ai/modelfit
```

> Detects your machine and names the single most capable model it can run, comfortably.

[![npm version](https://img.shields.io/npm/v/@wecko-ai/modelfit?color=00b3a4&label=%40wecko-ai%2Fmodelfit)](https://www.npmjs.com/package/@wecko-ai/modelfit)
[![license](https://img.shields.io/npm/l/@wecko-ai/modelfit?color=00b3a4)](https://github.com/Wecko-ai/modelfit/blob/main/LICENSE)
[![node](https://img.shields.io/node/v/@wecko-ai/modelfit?color=00b3a4)](https://github.com/Wecko-ai/modelfit)

- 🧠 **Curated, registry-verified models** — no noise, every `ollama` tag checked
- 🍎 **Apple Silicon** + 🖥️ **NVIDIA GPU** aware (unified memory / VRAM budgets)
- 📦 **Offline, zero-dependency** — and an embeddable library, so any local-AI app can ship with the right default model:

```js
import { bestModel } from '@wecko-ai/modelfit'

const m = bestModel()   // → { name, ollamaCommand, comfortable, ... }
```

---

### 🛠️ What I work on

`local LLMs` · `developer tools` · `Apple Silicon` · `Ollama` · `Next.js` · `agent-readable web`

<sub>tok/s figures are estimates, not measured benchmarks. ModelFit data is published under CC BY 4.0.</sub>
