# Tick-Tick Releases

Welcome to the official release repository for **Tick-Tick**.

Tick-Tick is a high-security desktop application designed to protect sensitive files using time-locked encryption and mandatory password authentication. It ensures that data is only accessible within a verified temporal window and employs an aggressive self-corruption mechanism to permanently destroy expired files.

> **Note:** Tick-Tick is a closed-source application. This repository is used strictly for distributing official release binaries and tracking user issues. The source code is not hosted here.

## Download

To get the latest version of Tick-Tick:
1. Navigate to the [Releases](../../releases/latest) page.
2. Download the `TickTick-Windows.zip` binary from the Assets section.
3. Extract the folder and launch `Tick-Tick.exe`. *(The application includes a built-in auto-updater to fetch future releases directly from this repository).*

## Core Security Features

- **Time-Locked Encryption**: Files are encrypted into a custom `.tlock` format using AES-256-GCM.
- **Dual-Key Cloud Architecture**: Access keys are wrapped and stored on a centralized Cloudflare KV server. When expiration hits, the server permanently deletes the key—rendering local files cryptographically dead, even if the system is offline or the clock is manipulated.
- **NTP Time Verification**: Validates a "True Global Time" by querying multiple trusted network time servers. The application intentionally fails secure and denies access if a consensus cannot be established.
- **Active Mid-View Ejection**: An aggressive background daemon strictly monitors active viewers. If a file expires while open, decryption keys are immediately wiped from RAM, the UI is force-closed, and the file is physically corrupted on disk.
- **RAM-Only Media Streaming**: Media (Video, Audio, PDF, Images) is decrypted exclusively in memory. Plaintext payload data never touches physical storage.

## 🐞 Issues & Feedback

If you encounter a bug, experience an unexpected crash, or want to suggest an improvement:
Please open a detailed issue in our [Issue Tracker](../../issues).

---
**Copyright (c) 2026 Ahmed Essam Yassin. All Rights Reserved.**  
*This software is proprietary. Unauthorized decompilation, reverse-engineering, or modification is prohibited.*
