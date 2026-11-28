<div align="center">

# LocalBro

**Fast standalone MQTT 5.0 / 3.1.1 broker with interactive TUI, built-in console, and background daemon**

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FKsiw%2FLocalBro_releases%2Fmain%2Flatest%2Frelease.json&query=%24.version&label=version&color=2ea44f&style=flat-square)](latest/release.json)
[![Protocol](https://img.shields.io/badge/MQTT-5.0%20%7C%203.1.1-blue?style=flat-square)](#features)
[![License](https://img.shields.io/badge/license-Freeware-orange?style=flat-square)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-MQTT%20Control%20RS-26A5E4?style=flat-square&logo=telegram)](https://t.me/mqtt_control_rs)

**[English](#english)** · **[Русский](#русский)**

Part of the **[MQTT Control RS](https://mqtt-control-rs.ru)** ecosystem · Binary releases for **Linux** and **Windows**

</div>

---

## Screenshots / Интерфейс

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/localbro-console.png" alt="LocalBro TUI Console" />
      <br />
      <sub><b>Console</b> — commands, Tab autocomplete, timestamps, live telemetry</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/localbro-help.png" alt="LocalBro TUI Help" />
      <br />
      <sub><b>Help & Daemon</b> — daemon controls and keyboard shortcuts</sub>
    </td>
  </tr>
</table>

---

## English

### Features

- **Protocols & Transports:** MQTT `5.0` and `3.1.1`, TCP (`1883`), WebSocket (`/mqtt`), TLS (`MQTTS`), WSS.
- **Terminal TUI:** system overview, live client & traffic telemetry, user and server settings management.
- **Built-in Console:** command history (`↑` / `↓`), `Tab` autocomplete, timestamps, `1000`-line scrollable output buffer.
- **Users & ACL:** **Argon2id** password hashing, `r` / `w` / `rw` / `deny` permissions, one-time device keys (`user genkey`).
- **Bridge:** topic forwarding to an upstream MQTT broker with TLS support.
- **Background Daemon & CLI:** Unix/Windows socket control (`localbro ctl ...`, `--json`, `ctl -` stdin pipe), persistent broker `auto_start` state across restarts.
- **6 UI Languages:** `en`, `ru`, `zh`, `es`, `de`, `fr` (switchable on the fly via `lang`).

### Download & Install

All latest packages are published in [`latest/`](latest/) (manifest: [`latest/release.json`](latest/release.json)) and on **[mqtt-control-rs.ru/en/localbro](https://mqtt-control-rs.ru/en/localbro)**.

#### Linux

| Platform | Package | Install |
|---|---|---|
| **Debian / Ubuntu (`x86_64`)** | [`*_amd64.deb`](latest/) | `sudo apt install ./localbro_*_amd64.deb` |
| **Debian / Ubuntu / Armbian SBC (`arm64`)** | [`*_arm64.deb`](latest/) | `sudo apt install ./localbro_*_arm64.deb` |
| **Fedora / RHEL / openSUSE (`x86_64`)** | [`*.x86_64.rpm`](latest/) | `sudo dnf install ./localbro-*.x86_64.rpm` |
| **Arch Linux (`x86_64`)** | [`*.pkg.tar.zst`](latest/) | `sudo pacman -U localbro-*.pkg.tar.zst` |

> Installing a Linux package automatically enables and starts `localbro.service`.

<details>
<summary>Uninstall on Linux</summary>

- **Debian / Ubuntu:** `sudo apt remove localbro` (`sudo apt purge localbro` also removes `/etc/localbro`)
- **Fedora / RHEL:** `sudo dnf remove localbro`
- **Arch Linux:** `sudo pacman -R localbro`

</details>

#### Windows (`x86_64`)

- Installer: [`*-x86_64-setup.exe`](latest/)
- The uninstaller automatically terminates any running `localbro.exe` background process and removes its autostart registry entry.

### Quick Start

```bash
# Start TUI (runs locally or attaches to an active daemon)
localbro

# Force local TUI without attaching to a daemon
localbro --local

# Run background daemon only
localbro --headless

# Control running daemon via CLI
localbro ctl status
localbro ctl stats --json
localbro ctl shutdown
```

| Shortcut / Button | Action |
|---|---|
| `F1` .. `F6` | Switch tabs (mouse clicks supported) |
| `s` | Save settings to config |
| `Shift+K` / `[ Start daemon ]` / `[ Kill daemon ]` | Start or stop background daemon (kill asks confirmation) |
| `q` / `Esc` / `[ Exit ]` | Close TUI (daemon keeps running in background) |

### License & Contacts

- **License:** [LocalBro Freeware License](LICENSE) — free for personal and commercial use (closed source; modification, decompilation, and disassembly are prohibited).
- **Third-Party Notices:** [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)
- **Community & Support:** [Telegram @mqtt_control_rs](https://t.me/mqtt_control_rs) · `stewhiki@gmail.com`

---

## Русский

### Возможности

- **Протоколы и транспорт:** MQTT `5.0` и `3.1.1`, TCP (`1883`), WebSocket (`/mqtt`), TLS (`MQTTS`), WSS.
- **TUI-панель в терминале:** системная информация, живая телеметрия клиентов и трафика, управление пользователями и настройками.
- **Встроенная консоль:** история команд (`↑` / `↓`), автодополнение (`Tab`), метки времени, `1000` строк буфера с прокруткой.
- **Пользователи и ACL:** хэширование паролей **Argon2id**, права `r` / `w` / `rw` / `deny`, генерация одноразовых ключей устройств (`user genkey`).
- **Bridge (мост):** проброс топиков к внешнему MQTT-брокеру с поддержкой TLS.
- **Фоновый демон и CLI-автоматизация:** управление через сокет (`localbro ctl ...`, `--json`, pipe `ctl -`), сохранение состояния брокера (`auto_start`) между перезапусками.
- **6 языков интерфейса:** `ru`, `en`, `zh`, `es`, `de`, `fr` (переключение на лету командой `lang`).

### Скачать и установить

Актуальные сборки всегда находятся в [`latest/`](latest/) (манифест: [`latest/release.json`](latest/release.json)) и на сайте **[mqtt-control-rs.ru/ru/localbro](https://mqtt-control-rs.ru/ru/localbro)**.

#### Linux

| Платформа | Пакет | Установка |
|---|---|---|
| **Debian / Ubuntu (`x86_64`)** | [`*_amd64.deb`](latest/) | `sudo apt install ./localbro_*_amd64.deb` |
| **Debian / Ubuntu / Armbian SBC (`arm64`)** | [`*_arm64.deb`](latest/) | `sudo apt install ./localbro_*_arm64.deb` |
| **Fedora / RHEL / openSUSE (`x86_64`)** | [`*.x86_64.rpm`](latest/) | `sudo dnf install ./localbro-*.x86_64.rpm` |
| **Arch Linux (`x86_64`)** | [`*.pkg.tar.zst`](latest/) | `sudo pacman -U localbro-*.pkg.tar.zst` |

> При установке Linux-пакета автоматически регистрируется и запускается системный сервис `localbro.service`.

<details>
<summary>Удаление на Linux</summary>

- **Debian / Ubuntu:** `sudo apt remove localbro` (`sudo apt purge localbro` — также удалит `/etc/localbro`)
- **Fedora / RHEL:** `sudo dnf remove localbro`
- **Arch Linux:** `sudo pacman -R localbro`

</details>

#### Windows (`x86_64`)

- Установщик: [`*-x86_64-setup.exe`](latest/)
- При удалении через деинсталлятор фоновый процесс `localbro.exe` завершается автоматически, а запись из автозапуска удаляется.

### Быстрый старт

```bash
# Запустить TUI (локально или подключиться к работающему демону)
localbro

# Принудительно локальный TUI (не подключаясь к демону)
localbro --local

# Запустить только фонового демона
localbro --headless

# Управление работающим демоном из CLI
localbro ctl status
localbro ctl stats --json
localbro ctl shutdown
```

| Клавиша / кнопка | Действие |
|---|---|
| `F1` .. `F6` | Переключение вкладок (работает и клик мышью) |
| `s` | Сохранить настройки в конфиг |
| `Shift+K` / `[ Запустить демон ]` / `[ Убить демон ]` | Запустить или остановить фонового демона (остановка с подтверждением) |
| `q` / `Esc` / `[ Выход ]` | Закрыть TUI (демон продолжит работу в фоне) |

### Лицензия и контакты

- **Лицензия:** [LocalBro Freeware License](LICENSE) — программа распространяется бесплатно для личного и коммерческого использования (исходный код закрыт; декомпиляция и модификация бинарных файлов запрещены).
- **Сторонние компоненты:** [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)
- **Сообщество и поддержка:** [Telegram @mqtt_control_rs](https://t.me/mqtt_control_rs) · `stewhiki@gmail.com`
