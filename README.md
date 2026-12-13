<div align="center">

<img src="docs/icon.png" width="128" alt="NotchHub icon">

# NotchHub

**Your MacBook notch, turned into a small control center.**

AI agent limits · music · quick actions · prayer times — one hover away.
Private by design: no accounts, no analytics, works fully offline.

[![Download](https://img.shields.io/github/v/release/oneline101/notchhub?label=Download&style=for-the-badge&color=f5a623)](https://github.com/oneline101/notchhub/releases/latest)
&nbsp;
![macOS 14.2+](https://img.shields.io/badge/macOS-14.2%2B-black?style=for-the-badge&logo=apple)
&nbsp;
![Apple Silicon & Intel](https://img.shields.io/badge/Apple%20Silicon%20%26%20Intel-universal-444?style=for-the-badge)

**English** · [Русский](#русский)

<img src="docs/notch.png" width="760" alt="NotchHub open under the notch">

</div>

---

## Why NotchHub

The notch is dead space. NotchHub makes it the one place you glance at while you work —
how much of your **Claude / Codex / Gemini** limit is left, what's playing, a timer, your clipboard,
and whether your Mac is allowed to sleep while agents run. Move the mouse to the notch and it opens;
move away and it gets out of the way.

## Features

| | |
|---|---|
| 🤖 **AI agent cards** | Weekly / 5-hour limits for Claude Code, Codex and Antigravity (Gemini), live "agents running" status. Add any other agent (Cursor, aider, …). |
| 🎵 **Now playing** | Track, artwork, progress and controls for any player. Optional music glow around the notch. |
| ⚡ **Quick actions** | Up to 14 buttons, your order: keep-awake, timer, focus, clipboard, file shelf, note, terminal, system, sound, display, calendar, prayer times, servers, weather — plus your own (link, app, folder, command). |
| ☕ **Keep awake** | 15 min to "always", or automatically only while AI agents are working. Clear status, no guesswork. |
| 🕌 **Prayer times** | Calculated on your Mac — 8 methods, Hanafi option, ~60 built-in cities. No internet needed. |
| 🌍 **4 languages** | English, Oʻzbekcha (Latin), Ўзбекча (Cyrillic), Русский. |
| 🔄 **Safe updates** | Automatic, notify-first, or manual. Every update is checked (SHA-256 + developer signature) and shows "What's new". |
| 🧹 **Clean uninstall** | One click reverts everything NotchHub changed and moves it to the Trash. |

<div align="center">
<img src="docs/awake.png" width="300" alt="Keep awake">
<img src="docs/prayer.png" width="300" alt="Prayer times">
<br>
<img src="docs/timer.png" width="300" alt="Timer">
<img src="docs/clip.png" width="300" alt="Clipboard">
</div>

## Install

### Option A — one line in Terminal (recommended, no warnings)

Open **Terminal** (⌘ Space → “Terminal”) and paste:

```bash
curl -fsSL https://github.com/oneline101/notchhub/releases/latest/download/install.sh | bash
```

It downloads the latest version, **verifies the SHA-256 checksum and the NotchHub developer signature**,
installs it into Applications and starts it. No `sudo`, nothing else on your Mac is touched.
Run the same line again any time to update. Prefer to read it first?
[`install.sh`](https://github.com/oneline101/notchhub/releases/latest/download/install.sh) is short and commented.

### Option B — disk image

1. **[Download the latest `.dmg`](https://github.com/oneline101/notchhub/releases/latest)** and open it.
2. Drag **NotchHub** into **Applications**, then open it.
3. macOS may show **“Apple could not verify ‘NotchHub’ is free of malware…”**.
   This appears for *every* free app that isn't run through Apple's paid notarization service — it is not a detection.
   Click **Done** (not *Move to Trash*), then open **System Settings → Privacy & Security**, scroll down,
   click **Open Anyway** and confirm with your password. Only once — updates install without it.

Then hover the notch. Settings are behind the ⚙︎ in the top-right corner.

No notch? It works on any Mac — the hot zone sits at the top center of the screen.
Works on Apple Silicon and Intel, macOS 14.2 Sonoma or newer.

## Privacy

NotchHub does not collect, log, or send your data. There are **no accounts, no analytics, no telemetry**.
It never records the screen and never uses the microphone or camera.

The network is used only for: weather and online city search (if you turn them on), checks of servers you add,
and a once-a-day update check on GitHub (no data or identifiers are sent; choose *Manual* to stop it).
**Settings → General → Offline mode** switches all of them off at once.

- Clipboard history is off by default, lives in memory only, skips password managers and is wiped when the screen locks.
- The optional music glow analyses system audio in memory only; nothing is stored.
- Hardened Runtime: other programs can't inject code into NotchHub to borrow its permissions.
- Updates install only if the new app is signed with the same developer certificate, its version is newer, and the checksum matches.

## Uninstall

⚙︎ → **Uninstall NotchHub…**, or double-click **Uninstall NotchHub** in the disk image.
The login item, Claude Code status line, settings and the app itself are removed — your
original Claude Code status line (if you had one) is restored. From Terminal:

```bash
curl -fsSL https://github.com/oneline101/notchhub/releases/latest/download/install.sh | bash -s -- --uninstall
```

## Requirements

macOS 14.2 Sonoma or newer · Apple Silicon or Intel.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/oneline101/notchhub/issues).
Please don't paste personal data, tokens or logs with secrets into issues.

---

## Русский

**NotchHub** превращает «чёлку» MacBook в небольшой центр управления: лимиты Claude / Codex / Gemini,
музыка, быстрые кнопки (не спать, таймер, фокус, буфер обмена, полка файлов, заметка, терминал…), время намаза.
Без аккаунтов, аналитики и слежки — полностью работает офлайн.

**Установка (проще всего, без предупреждений):** откройте **Терминал** и вставьте:

```bash
curl -fsSL https://github.com/oneline101/notchhub/releases/latest/download/install.sh | bash
```

Скачивает последнюю версию, **проверяет контрольную сумму и подпись разработчика**, устанавливает в «Программы» и запускает.
Для обновления запустите ту же строку ещё раз.

**Или через `.dmg`:** [скачайте](https://github.com/oneline101/notchhub/releases/latest) → перетащите NotchHub в **Программы** → откройте.
Если macOS пишет *«Apple не удалось проверить, что NotchHub не содержит вредоносного ПО»* — так бывает с любым
бесплатным приложением без платной нотаризации Apple, это не обнаружение вируса. Нажмите **Готово** (не *В Корзину*) →
**Системные настройки → Конфиденциальность и безопасность → Всё равно открыть** → пароль (один раз).

**Конфиденциальность:** данные никуда не отправляются. Сеть используется только для того, что вы включили
(погода, поиск города, проверка серверов, обновления). **Офлайн-режим** выключает всё сразу.

**Обновления:** автоматически, с уведомлением или вручную — каждое проверяется (подпись + контрольная сумма).
**Удаление:** ⚙︎ → «Удалить NotchHub…» — всё, что меняла программа, возвращается как было.

---

<div align="center"><sub>NotchHub · free for personal use · made for people who live in their terminal</sub></div>
