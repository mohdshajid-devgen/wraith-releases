# Wraith

**Wraith is an Android AI agent that operates your phone for you.**
Give it a voice or text command and your chosen AI model looks at the
screen (screenshot + UI text) and acts one step at a time: open apps,
tap, long-press, type and scroll through Android's Accessibility
Service — for example, "open WhatsApp and send hello to Myself".

This repository contains **APK downloads only**. The source code is
private.

## Download

Latest: **Wraith 0.5.0**

Direct download:
https://github.com/mohdshajid-devgen/wraith-releases/releases/download/v0.5.0/Wraith-0.5.0.apk

Or go to the [latest release](https://github.com/mohdshajid-devgen/wraith-releases/releases/latest)
and download `Wraith-0.5.0.apk`.

Installing over an older version keeps your API keys, settings and
profile.

## What's new in 0.5.0

- Full restructure and polish: matte black, bone and amber design
  system across every screen, the floating Wraith Eye,
  ask/confirmation cards and the launcher icon.
- Shorter copy, clearer hierarchy, no emoji icons or generic
  blue-purple gradient. English-only UI.
- Behaviour and safety are unchanged.

Recent fixes before that: an approved Send actually sends (no
confirmation-card loop, approval remembered per task, send verified),
the floating Eye tap is silent, and the Piper natural voice is a
separate optional download (recommended, not required) so the APK
stays small.

## Features

- Voice or text tasks, plus takeover mode: open a form yourself and
  Wraith continues from that screen, asking by voice or type when a
  detail is missing.
- Floating **Wraith Eye**: tap for Talk / Type / Open / Hide,
  long-press for voice takeover, tap while running to stop.
- Bring your own API key: Groq, Gemini, OpenRouter, SambaNova,
  Cloudflare Workers AI, Inferway, OpenAI, Ollama, or any custom
  OpenAI-compatible endpoint.
- Optional key pool with a whole-pool Active switch: on = pool keys
  rotate on a rate limit, off = only the single active provider.
- Precise targeting by exact on-screen text, loop detection and
  recovery, and clear provider errors in the log — no silent failures.
- A greeting is not a task: saying only "hello" asks what to do.

## Install

1. Download the APK and install it. If Play Protect blocks it,
   temporarily turn off Play Protect scanning, install, then turn
   scanning back on.
2. Android 13+: Settings → Apps → Wraith → ⋮ → **Allow restricted
   settings**, then enable the Wraith Accessibility service.
3. Allow the overlay (display over other apps) and microphone
   permissions for the floating Wraith Eye and voice commands.

## Setup

Wraith uses your own API key. Open the Providers tab, choose a
provider, paste your key (stored encrypted with the Android Keystore,
shown masked), fetch models and pick one — a vision model works best.
Add backup keys to the pool only if you want rotation on rate limits.

## Safety

- Banking and UPI apps are blocklisted — Wraith refuses to operate
  them.
- Typing into password/PIN/OTP fields is refused; you enter those
  yourself.
- Sensitive actions (send, submit, pay, delete) always ask first, with
  a plain-words, text-only confirmation card.
- You can stop a running task at any time by tapping the floating Eye.
- Your API keys stay on your phone, encrypted with the Android
  Keystore. Screenshots and screen text go only to the provider you
  chose, so the model can decide the next action.

## Built by

Mohd Shajid — https://shajid-portfolio.vercel.app
