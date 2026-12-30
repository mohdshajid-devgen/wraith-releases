# Wraith

**Wraith is an Android AI agent that operates your phone for you.** Give it a voice or text command and it opens apps, taps, types, scrolls and long-presses through Android Accessibility - for example, "open WhatsApp and send hello to Person Name".

This repository contains **APK downloads only**. The source code is private.

## Download

Go to the [latest release](https://github.com/mohdshajid-devgen/wraith-releases/releases/latest) and download `Wraith-0.4.4.apk`.

Direct download: https://github.com/mohdshajid-devgen/wraith-releases/releases/download/v0.4.7/Wraith-0.4.7.apk

## Install

1. Download the APK and install it. If Play Protect blocks it, temporarily turn off Play Protect scanning, install, then turn scanning back on.
2. Android 13+: Settings > Apps > Wraith > Allow restricted settings, then enable the Wraith Accessibility service.
3. Allow the overlay (display over other apps) and microphone permissions for the floating Wraith Eye button and voice commands.

## Setup

Wraith uses your own API key (bring your own key). Supported providers include Groq, Gemini, OpenRouter, SambaNova and Cloudflare Workers AI, plus any custom OpenAI-compatible endpoint. You can add multiple keys to a pool and Wraith rotates them automatically when one hits a rate limit.

## Safety

- Banking and UPI apps are blocklisted - Wraith refuses to operate them.
- Typing into password fields is refused.
- Sensitive actions (send, submit, pay, delete) always ask for your confirmation first, in plain words.
- You can stop a running task at any time by tapping the floating button.
- Your API keys stay on your phone, encrypted with the Android Keystore.

## Built by

Mohd Shajid - https://shajid-portfolio.vercel.app
