Primeseta — Chrome Extensions Suite

A small collection / merged bundle of Chrome extensions designed to improve browsing workflows and automate common actions. Includes:

YouTube AutoPause — prevents autoplay on YouTube.

SEO RANK — simulates human-like browsing (scrolling/clicking) for testing or RPA scenarios.

Cookie Consent Clicker (Random Delay) — finds and clicks cookie consent/accept buttons after a randomized delay.

No AdsPower Start Page — blocks the AdsPower start page so RPA workflows proceed.

Website: https://primeseta.co.za/

Overview

This repository contains multiple small Chrome extensions (and also a merged 4-in-1 extension manifest) that are useful for automation, testing, and small UI behavior changes. Each extension is self-contained in its own folder and can be loaded individually during development, or you can use the merged manifest to load them as one combined extension for convenience.

Features
YouTube AutoPause (youtube/)

Prevents YouTube from autoplaying videos.

Lightweight: no special permissions required (content script only).

Ideal for users who prefer to manually start videos.

SEO RANK (scroll/)

Simulates ultra-human-like browsing behavior after page load (scrolling, idle times, simulated mouse moves/clicks).

Configurable via an options page (options.html / options.js).

Uses scripting, activeTab, and storage permissions; host_permissions set to <all_urls>.

Cookie Consent Clicker (cook/)

Detects typical cookie consent / accept buttons and clicks them with a random delay to appear more human.

Configurable delay and selectors via options page.

Uses minimal permissions (storage); content script runs on pages (<all_urls>).

No AdsPower Start Page (adspower/)

Blocks or closes AdsPower default start page so RPA workflows start immediately.

Uses declarativeNetRequest rules and specific host permissions for https://start.adspower.net/*.

Installation (local / testing)

Load a specific extension (developer mode):

Unzip the repo (if needed).

Open Chrome and go to chrome://extensions/.

Toggle Developer mode (top-right).

Click Load unpacked and choose the directory for the extension you want to load, e.g. youtube/, scroll/, cook/, or adspower/.

The extension will appear in your extensions list and is ready to test.

Load the merged extension:

If you want the combined behavior, load the root folder (the repo root that contains manifest.json) as the unpacked extension. Be aware the merged manifest requests broad permissions (<all_urls>, scripting, etc.) so Chrome will show an extended permission prompt.

Packaging / Publishing

For Chrome Web Store publishing, review manifest v3 requirements and follow Google’s publishing workflow (pack the extension, create a developer account, upload, set privacy policy, etc.). (Note: publishing steps and policies change — check Google’s docs before publishing.)

Usage & Configuration

Each extension with an options.html provides a simple UI to configure behavior (delays, selectors, enable/disable, etc.). After loading the extension, open the extension settings page via Chrome’s extension menu → “Details” → “Extension options”.

For the SEO RANK extension, tune simulation parameters (scroll speed, idle times, allowed hosts) to match the testing needs. Consider using domain white/blacklists to avoid unintended automation on sensitive sites.

For the Cookie Consent Clicker, review and adjust the set of selectors (if present) to ensure it targets only the consent elements you intend.

Permissions & Security (important)

Several components (particularly the merged extension and scroll/) request powerful permissions (<all_urls>, scripting, tabs, declarativeNetRequest). These are necessary for site-wide automation and request interception but can be high risk if misused.

Be responsible:

Do not use automation to bypass paywalls, perform fraud, or violate terms of service.

Avoid automated interactions on sites where automation is prohibited.

Always respect privacy and legal regulations (e.g., GDPR) when interacting with user data or performing automated actions.

If you intend to publish to the Chrome Web Store, include a clear privacy policy and ensure your behavior matches the store policy.
