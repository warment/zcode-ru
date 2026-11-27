<p align="center">
  <img src="https://zcode.z.ai/_next/image?url=%2Fimages%2Fhero-visual%2Fzcode-logo%402x.png&w=128&q=75" alt="ZCode" width="64">
</p>

<h1 align="center">ZCode Russian Localization</h1>

<p align="center">
  <strong>Полноценный русский язык (ru-RU) для ZCode Desktop (macOS)</strong><br>
  Третий язык в селекторе — System / English / <strong>Русский</strong>.
</p>

> [!IMPORTANT]
> **Проект закрыт 27.11.2026: русский язык встроен в ZCode официально.**
>
> С ZCode **3.18.2** (13.11.2026) в приложении есть родная локаль `ru-RU` — включается в **Настройки → Язык → Русский**. Этот пак больше не нужен, поддержка прекращена.
>
> - **Не ставьте пак на ZCode 3.18 и новее.** Сборки в Releases сделаны из кода 3.14.3 и откатят приложение назад.
> - Последний релиз — [v2.0.4](https://github.com/warment/zcode-ru/releases/tag/v2.0.4) для ZCode 3.14.3 (macOS arm64, Windows x64), без поддержки.
> - **История.** Пак вышел 15.06.2026, полный словарь на 5 018 строк — к 30.08.2026. Запросы разработчику: [feedback#13](https://github.com/zai-org/feedback/issues/13), [feedback#151](https://github.com/zai-org/feedback/issues/151), [Discussion #425](https://github.com/zai-org/feedback/discussions/425). Был ли словарь пака использован в официальном переводе — неизвестно: в [списке изменений 3.18.2](https://zcode.z.ai/en/changelog) сообщество не упомянуто.

<p align="center">
  <a href="https://github.com/warment/zcode-ru/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-7c3aed.svg" alt="MIT License">
  </a>
  <a href="https://github.com/warment/zcode-ru/releases">
    <img src="https://img.shields.io/badge/ZCode-только_3.14.3-7c3aed.svg" alt="ZCode 3.14.3 only">
  </a>
  <a href="#translation">
    <img src="https://img.shields.io/badge/Перевод-100%25-22c55e.svg" alt="100% translated">
  </a>
  <a href="https://github.com/warment/zcode-ru/releases">
    <img src="https://img.shields.io/badge/release-v2.0.4-7c3aed.svg" alt="v2.0.4">
  </a>
</p>

<p align="center">
  Русский · <a href="#english">English</a> · <a href="./README_CN.md">中文</a>
</p>

---

## Обзор

ZCode — Agentic Development Environment от Z.ai. Официально поддерживаются два языка интерфейса — китайский и английский; локали зашиты в JS-бандл, добавить новую через настройки невозможно.

Этот пак решает проблему одной командой: добавляет в приложение **нативную третью локаль `ru-RU`** — без подмены китайского, с английским fallback для строк будущих версий.

**Подход:**

```
  ZCode.app (до)                 ZCode.app (после)
┌───────────────────┐        ┌───────────────────┐
│  zh-CN  中文       │        │  zh-CN  中文       │
│  en-US  English   │   →    │  en-US  English   │
│                   │        │  ru-RU  Русский ← │
└───────────────────┘        └───────────────────┘
```

---

## Быстрый старт

Установка одной командой отключена: проект закрыт, в ZCode 3.18.2 и новее русский включается в настройках самого приложения.

<details>
<summary>Как ставился пак (для истории)</summary>

Скрипты `tools/install.sh` (macOS) и `tools/install.ps1` (Windows) выполняли пять шагов:

| Шаг | Действие |
| --- | --- |
| 1 | Находит приложение и показывает его версию (пак ставится на любую версию) |
| 2 | Бэкапит `app.asar` → `~/.zcode-ru-backup/` |
| 3 | Скачивает русифицированную сборку из Release и подменяет `app.asar` |
| 4 | Переподписывает приложение (ad-hoc) |
| 5 | Перезапускает ZCode; если не завелось — автоматически откатывает оригинал |

После этого открой ZCode — в настройках **три языка**, включая **Русский**. При русской системной локали выбрано автоматически.

Откат в любой момент:

```bash
bash install.sh --restore
```

**Windows (PowerShell):**

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1          # установка
powershell -ExecutionPolicy Bypass -File install.ps1 -Restore # откат
```

</details>

---

## Как это работает

### Словарь ru-RU

В `IntlProvider-*.js` находится реестр локалей — словари `zh-CN` и `en-US` (~5 000 ключей каждый). Пак добавляет третий словарь: **полная копия английского + русский оверлей**, поэтому непереведённые и новые строки апстрима показывают английский, а не «голые» ключи.

> Размер чанка: 654 KB → 1.1 MB. JS-парсер не ломается (проверяется при сборке).

### Патчи кода

После словаря обновляются точки, где код проверяет допустимые локали:

| Файл | Что изменяется |
| --- | --- |
| `IntlProvider-*.js` | Реестр словарей `g` — добавлен `ru-RU` (fallback через `Object.assign`) |
| `IntlProvider-*.js` | Валидация локали, системное определение (`ru*` → `ru-RU`) |
| `styles-*.js` | Селектор языка — третий пункт «Русский» (3 места) |
| `process-monitor-*.js` | Русский подсловарь окна мониторинга процессов |
| `cua-permission-panel-*.js` | Русский подсловарь панели разрешений Computer Use |
| `chunk-*.js` (main) | Zod-валидация настроек — `ru-RU` в enum |
| `index.js` (main) | `resolveSystemApplicationLocale` — системное определение |
| `host/index.js` | Описания встроенных агентов и стилей вывода (5 строк) |

**Итого:** 12 патчей в 6 файлах. Info.plist не затрагивается (fuse целостности asar в билде отключён).

---

## Translation

<a name="translation"></a>

| Метрика | Значение |
| --- | --- |
| Ключей в корпусе | 5 018 (82 namespace) |
| Переведено | 5 018 из 5 018 **(100%)** |
| Fallback | английский — для строк будущих версий |

Переведено: чат, настройки, плагины, скиллы, MCP, субагенты, git, автоматизации, боты, usage, вики, диалоги подтверждений, мониторинг процессов.

Не переведено осознанно: диалоги main process (About, трей) и CLI — отдельные корпуса; `Agent`, `MCP`, `GLM` — технические термины по глоссарию.

Не локализуется в принципе: **шаблоны автоматизаций** (Morning dev brief, Risk scan…) — их названия и описания приходят с сервера Z.ai как данные, мимо словаря интерфейса. Лечится только апстримом.

---

## Пересборка после обновления

ZCode обновится — перевод слетит. Порядок всегда такой: **сначала обновление ZCode, потом русификация** (обновление перезаписывает `app.asar`, русифицировать до обновления бессмысленно):

```bash
npm install
node scripts/extract.mjs        # корпус en+zh из установленной версии
node scripts/check.mjs          # что изменилось (детали: --strict, --plurals-report)
node scripts/build.mjs          # build/app-ru.asar — сам прогоняет strict-валидацию словаря
bash tools/apply.sh             # установка (сам дождётся закрытия приложения)
```

Сборка не начнётся (exit 1 до распаковки asar), если словарь не покрыл корпус на 100%,
плейсхолдеры разошлись или плюральные формы неполны.

После сборки — проверка на машине пользователя до любых публикаций: меню-бар, tray,
диалоги, переключение языка.

---

## Совместимость

| Параметр | Значение |
| --- | --- |
| ZCode | сборки v2.0.4 — только 3.14.3 (macOS arm64, Windows x64). В 3.18.2+ русский встроен официально, пак не нужен; на новых версиях его asar откатывает код приложения назад |
| ОС | macOS (arm64) · Windows 10/11 x64 (сборка из официального win-дистрибутива; на 3.14.3 протестирована macOS-сборка, win-сборка — та же кодовая база) |
| Electron | 41.x |
| Зависимости | `@electron/asar` (локально, через npm) |

---

## Контрибьюшены

PR приветствуются. Особенно:

- Улучшения перевода (`dict/ru/*.json`)
- Адаптация патч-точек под новые версии ZCode
- Локализация main process и CLI

```bash
git clone https://github.com/warment/zcode-ru.git
cd zcode-ru && npm install
# отредактируй dict/ru/*.json
node scripts/check.mjs --strict && node scripts/build.mjs
bash tools/apply.sh   # проверь в ZCode
```

---

## English

<a name="english"></a>

> **Project closed on 27.11.2026.** Russian is built into ZCode officially since **3.18.2** (13.11.2026) — enable it under Settings → Language. This pack is no longer needed. Do not install it on ZCode 3.18 or newer: the builds are made from 3.14.3 code and will roll the app back. The pack shipped on 15.06.2026 with a full dictionary (5,018 strings) by 30.08.2026; whether it was used for the official translation is unknown — the 3.18.2 changelog does not mention the community.

Unofficial community pack that added a **native third locale (`ru-RU`)** to the ZCode desktop app (macOS): **5,018 UI strings — 100% of the renderer corpus**, third entry in the language selector (System / English / Русский), English fallback for new upstream strings, translated built-in agent descriptions.

Restore (if the pack was installed earlier): `bash install.sh --restore`. The installer backs up `app.asar`, patches it, re-signs the app ad-hoc and relaunches it. See [SAFETY.md](./SAFETY.md) for risks (signature, updates, TCC permissions). Not affiliated with Z.ai — see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

---

<p align="center">
  <sub>Сделано для русскоязычного сообщества разработчиков</sub><br>
  <sub>ZCode — <a href="https://zcode.z.ai">zcode.z.ai</a></sub>
</p>
