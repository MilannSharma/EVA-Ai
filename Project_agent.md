# EVA - Local AI Companion & Personal Assistant

## Project Overview
We are building **EVA**, a fully local, privacy-first AI companion distributed as a Windows desktop application (.exe). EVA is designed to be more than just a chatbot; she combines three distinct roles into one persistent, always-available character:
1. **Emotionally Consistent Companion:** Features a persistent mood and memory that carry across sessions, reacting naturally to the user.
2. **Jarvis-style PC Assistant:** Capable of controlling the PC (files, music, browser) on the user's behalf.
3. **Self-Updating Research Assistant:** Able to research unknown topics via free-tier APIs and remember them permanently using a local vector database.

The entire system is heavily optimized to run on an **8GB RAM Windows machine** without requiring a dedicated GPU for daily use. All core identity, memory, and emotional behaviors are processed entirely on-device to ensure absolute privacy.

## Core Architecture & Modules

### 1. Core Brain (Local LLM)
*   **Engine:** Local LLM served via Ollama (targeting Llama 3 8B Instruct or Mistral 7B).
*   **Resource Management:** The LLM is only loaded into memory during active conversations and unloaded when idle to conserve RAM.
*   **Personality:** Initially driven by a complex system prompt injected with mood and memory. A future phase involves LoRA/QLoRA fine-tuning on a dedicated dataset to deepen her unique personality.

### 2. Emotional & Mood System
*   Maintains a persistent state model (e.g., `mood_score`, `trust_level`, `last_interaction_time`).
*   Reacts gently and predictably to events (e.g., gets annoyed if the app is closed abruptly, misses the user if ignored for days).
*   State is saved locally (JSON/SQLite) so EVA "remembers how she felt" across PC restarts.

### 3. Memory System
*   **Short-Term Memory:** Current session context.
*   **Long-Term Personal Memory:** Facts about the user (preferences, relationship history), extracted automatically and stored in SQLite/JSON.
*   **Long-Term Knowledge Memory:** World knowledge and research findings stored in a local vector database (ChromaDB or FAISS) using a lightweight embedding model (`all-MiniLM-L6-v2`).

### 4. Self-Updating Research Layer
*   When EVA doesn't know something, she queries external sources in a strict priority fallback chain: **Local Vector DB -> Gemini (Free) -> Groq (Free) -> DeepSeek (Free) -> Live Browser Search**.
*   Uses progressive/streaming responses so the user isn't left waiting silently.
*   Learned information is permanently saved to the local vector DB for instant future retrieval.

### 5. Tool & Action Layer (Jarvis Capabilities)
*   **File/Browser Control:** Open files, play local music, navigate URLs.
*   **Routine Tracking:** Ask about and log daily habits.
*   **Screen Awareness:** Lightweight tracking of the active window title. Full screenshot vision analysis (via Moondream) is strictly *on-demand*.

### 6. Avatar Layer
*   **Visuals:** A stylized, Pixar-inspired 3D avatar (.glb) with animations (Idle, Talking, Thinking, Waving) and facial blendshapes.
*   **Rendering:** Powered by Three.js inside an always-on-top **Electron** overlay window, allowing EVA to exist on the desktop rather than just inside a browser tab.
*   **Voice:** Real-time lip-syncing driven by audio amplitude, eventually integrating Whisper (STT) and Piper (TTS).

## Technical Stack & Constraints
*   **Target Platform:** Windows 10/11 (packaged as a single installable `.exe`).
*   **Resource Ceiling:** 8GB RAM.
*   **Cost:** $0 dependency on paid APIs for core functionality.
*   **Privacy:** No personal data, mood data, or conversation logs ever leave the device.

## Phased Development Roadmap
1.  **Phase 1 - Core Brain:** Local text-chat, persistent mood, and basic personal memory.
2.  **Phase 2 - Knowledge & Research:** Vector DB integration and multi-API fallback chain.
3.  **Phase 3 - Tool Layer:** PC control and active-window awareness.
4.  **Phase 4 - Avatar & Voice:** 3D Electron overlay, text-to-speech, and speech-to-text.
5.  **Phase 5 - Personality Fine-Tuning:** LoRA adapter training for a deeply ingrained personality.
6.  **Phase 6 - Polish:** Extended behaviors, screen-walking avatar, and hardware hardening.
