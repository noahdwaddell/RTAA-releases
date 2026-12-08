# Ellijay Labs RTAA — Real-Time Agent Assist

**Live call transcription, local PII redaction, and instant knowledge-base answer cards for Windows 11.**

RTAA is an always-on-top desktop copilot that sits neatly beside your CRM, ticketing system, or softphone. It listens to both sides of your call, surfaces what to do and what to say in under two seconds, and never requires integrations or plugins in your phone software.

---

## Download & Install

1. Go to the **[Latest Release](https://github.com/noahdwaddell/RTAA-releases/releases/latest)**.
2. Download `EllijayLabsRTAA-Setup-<version>.exe`.
3. Run the installer and launch **Ellijay Labs RTAA** from the Start Menu or Desktop shortcut.

### System Requirements
- **OS:** Windows 11 (64-bit / x64)
- **Audio:** Any headset, speakers, or microphone recognized by Windows (no virtual audio cables required)
- **Disk Space:** ~500 MB for the app (plus ~4 GB free if you choose the built-in offline AI model)

---

## Key Features

- **Zero-Integration Dual-Channel Audio**
  Captures your **customer's voice** directly from Windows system audio (WASAPI loopback) and **your voice** from your microphone—simultaneously, with live input/output level meters.
- **Scannable Suggestion Cards**
  Every customer turn produces a compact card designed for a 1.5-second glance:
  - **Intent:** What the customer needs right now
  - **Action:** The exact next step, check, or menu path
  - **Say:** A natural, verbatim response with 1-click copy
  - **Watch Out:** Policy, compliance, or edge-case warnings
  - **Sources:** Clickable snippets from your own knowledge base
- **Automatic Local PII Redaction**
  Credit/debit cards, SSNs, EINs, phone numbers, email addresses, and bank account/routing numbers are redacted **on your PC** before transcripts are logged, displayed, or sent to any cloud AI provider.
- **Your Knowledge Base, Instantly Searchable**
  Drop Markdown (`.md`) SOPs, troubleshooting guides, or playbooks into the **Knowledge** tab (plus optional key terms/error codes) for hybrid keyword + semantic retrieval.
- **Call Checklist & Notes**
  Track required call steps with a customizable checklist and keep live call notes in the built-in **Thesis** panel.
- **Flexible AI Modes**
  - **Built-in Local AI:** Runs privately on your PC using portable Ollama (3B–4B model) with no API keys or per-token fees.
  - **Cloud API (Bring Your Own Key):** Connect **Google Gemini**, **OpenAI**, **Anthropic Claude**, or **OpenRouter**.
  - **Custom Local Server:** Point RTAA to your own **Ollama** or **LM Studio** instance.

---

## First-Run Setup

When you open RTAA for the first time, a quick setup wizard walks you through:
1. Choosing **Built-in Local AI** or **Cloud API** (you can switch anytime in **Settings**).
2. Selecting your **Speaker/Headset (Customer)** and **Microphone (You)** devices.
3. Adding your first knowledge base documents (a sample SOP is included so you can test right away).

---

## Global Keyboard Shortcuts

Control RTAA without clicking away from your CRM or call window:

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Alt + L` | Start / Stop listening |
| `Ctrl + Alt + H` | Pause / Resume AI suggestions |
| `Ctrl + Alt + S` | Generate a suggestion on demand |
| `Ctrl + Alt + C` | Copy the latest **Say** response to clipboard |

---

## Free Trial & Licensing

- **14-Day Free Trial:** Starts automatically—no credit card required.
- **Upgrade Anytime:** Purchase a **1-Year (\$19.99)** or **Lifetime (\$69.99)** license key directly from the app. Each key supports up to **3 Windows devices** and verifies offline once activated.

---

## Updates & Support

- **Automatic Updates:** RTAA checks this repository for new releases and lets you download and install updates right from **Settings**.
- **Found a bug or have a feature request?** [Open an issue](https://github.com/noahdwaddell/RTAA-releases/issues) on this repository.
