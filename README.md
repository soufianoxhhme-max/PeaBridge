# PeaBridge
PeaBridge is a browser popup extension that translates natural language prompts into automated Photopea design actions using the Gemini API and a secure Cloudflare Worker proxy. Built with JavaScript, HTML, and CSS. Currently in active development from v0.2 to v0.3.
# PeaBridge

PeaBridge is a browser popup extension designed to connect natural language AI prompts with **Photopea**, translating text instructions into automated design actions.

> **Status:** In active development (`v0.2` → `v0.3`). Core popup interaction and request routing are being refined ahead of a full code release.

## Overview

PeaBridge aims to make working inside Photopea smoother by letting users describe actions in plain language instead of repeating manual steps. A Cloudflare Worker acts as an intermediary layer handling requests and keeping sensitive server configuration and API credentials separate from client-facing code.

## Languages and Technologies

- **Extension Interface:** JavaScript, HTML, CSS
- **Serverless Layer:** Cloudflare Workers
- **AI Integration:** Gemini API
- **Design Workspace:** Photopea

## Current Progress

- **v0.2:** Initial popup interface and basic proxy communication flow
- **v0.3 (In Progress):** Improved command handling, cleaner workflow, and expanded Photopea capabilities
- **Upcoming:** Full public code release, setup instructions, and usage examples

## Security and Privacy Note

API keys, tokens, and private server configurations are kept out of the repository and managed securely on the server side rather than exposed in public files.
