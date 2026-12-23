# PS5 14.10 — Сборник фиксов и инструкция по настройке

> **English version:** [README.en.md](README.en.md)  
> **Разбор ошибок и частых проблем:** [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

Набор адаптированных под **PS5 FW 14.10** (`ps5-payload-sdk v0.50`) инструментов, собранных и проверенных вживую на retail PS5 **14.10** (`AniketosHEN` + `kstuff-ng 14.10` + `ShadowMount+` + `TLG's Jailbreak`).

> **Важно:** всё ПО экспериментальное. Не ставьте автообновления прошивки, отключайте PSN/серверы Sony, делайте бэкапы сохранений и держите под рукой официальный `PS5UPDATE.PUP` для `14.10`.

---

## Что входит в этот набор

| Компонент | Версия / Релиз | Что исправлено / зачем нужен | Проверено на 14.10 |
|---|---|---|---|
| **[kstuff-ng 14.10](https://github.com/nvzard/unofficial-kstuff-14.10-elf/releases/tag/v2026.12.22-8823d23)** | `v2026.12.22-8823d23` | Патчер ядра (`feat/14.00-no-tf`, `P2/P3`, `noxo=1`) для запуска FPKG/fake-SELF. **Ровно этот файл (`2 062 920` B, SHA-256 `5393f005…`) стоит на нашей PS5.** | Да (основной рабочий `kstuff.elf`) |
| **[ShadowMount+](https://github.com/drakmor/ShadowMountPlus/releases/tag/1.7beta13)** | `1.7beta13` | Автомонтирование папок, `.exfat`, `.ufs`, `.pfs`, регистрация игр и `fakelib`. В `1.7beta13` добавлены retail-офсеты `14.00–14.42` *(на нашей PS5 проверялся `1.7beta12-10-gc6c6b2`)*. | Да (`1.7beta12-10-gc6c6b2`; `1.7beta13` свежее) |
| **[Overdrive](https://github.com/Varringard/overdrive/releases/tag/v1.1.6)** | `v1.1.6` | Пересобран под `ps5-payload-sdk v0.50` (старый `Overdrive.exfat` на SDK `v0.42` вызывал kernel panic на `14.10`). | Да (`PPSA99058`, 60 fps, сервис и загрузки работают) |
| **[ampr-emu-ng](https://github.com/Varringard/ampr-emu-ng/releases/tag/v0.5.4-14.10)** | `v0.5.4-14.10` | Обход запрета `sceKernelMprotect` (`0x8002000d EACCES`): прямой экспорт всех 17 APR-функций из `libSceAmpr.sprx`, патчер `patch_eboot_apr.py` и фоновый демон **`ampr-autopatch.elf`** (автоматически патчит папки **и образы `.exfat`**!). | Да: `PPSA35399` (Castlevania, папка), `PPSA06981` (Naruto, `.exfat`), цикл `.exfat` в `ampr-autopatch.elf` |
| **[np-fake-signin](https://github.com/Varringard/np-fake-signin/releases/tag/v1.4-14.10)** | `v1.4-14.10` | Пересобран под `ps5-payload-sdk v0.50` — убран краш **`SIGILL`** на `14.10` (апстрим `v1.4` собран на SDK `v0.43`). | Да (`auth.dat`, `config.dat` и реестр `USER1` записаны без краша; Remote Play проверяется после ребута) |

### Прямые ссылки на файлы релизов

- **kstuff-ng `14.10` (сторонний апстрим, `nvzard` `v2026.12.22-8823d23`):**
  - `kstuff.elf` (`2 062 920` B) — [скачать](https://github.com/nvzard/unofficial-kstuff-14.10-elf/releases/download/v2026.12.22-8823d23/kstuff.elf) → класть в `/data/homebrew/TLG-Tile/kstuff.elf` и `/data/AniketosHEN/kstuff.elf` *(в `payloads/*.auto_start` **НЕ** добавлять — его сам запускает TLG!)*
  - `kstuff.elf.sha256` — [скачать](https://github.com/nvzard/unofficial-kstuff-14.10-elf/releases/download/v2026.12.22-8823d23/kstuff.elf.sha256)
- **ShadowMount+ `1.7beta13` (сторонний апстрим, `drakmor`):**
  - `ShadowMountPlus_1.7beta13.zip` (`1 907 337` B) — [скачать](https://github.com/drakmor/ShadowMountPlus/releases/download/1.7beta13/ShadowMountPlus_1.7beta13.zip) → распаковать `shadowmountplus.elf` в `/data/AniketosHEN/payloads/shadowmountplus.elf` + создать `.auto_start` (`1`)
- **Overdrive `v1.1.6`:**
  - `Overdrive.exfat` (`223 346 688` B) — [скачать](https://github.com/Varringard/overdrive/releases/download/v1.1.6/Overdrive.exfat)
  - `update.zip` (`48 361 538` B) — [скачать](https://github.com/Varringard/overdrive/releases/download/v1.1.6/update.zip)
- **ampr-emu-ng `v0.5.4-14.10`:**
  - `ampr-autopatch.elf` (`154 264` B) — [скачать](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/ampr-autopatch.elf)
  - `libSceAmpr.sprx` (`714 448` B) — [скачать](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/libSceAmpr.sprx)
  - `patch_eboot_apr.py` (`5 320` B) — [скачать](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/patch_eboot_apr.py)
  - `SHA256SUMS` — [скачать](https://github.com/Varringard/ampr-emu-ng/releases/download/v0.5.4-14.10/SHA256SUMS)
- **np-fake-signin `v1.4-14.10`:**
  - `np-fake-signin-ps5.elf` (`122 048` B) — [скачать](https://github.com/Varringard/np-fake-signin/releases/download/v1.4-14.10/np-fake-signin-ps5.elf)
  - `SHA256SUMS` — [скачать](https://github.com/Varringard/np-fake-signin/releases/download/v1.4-14.10/SHA256SUMS)

---

## Нужен ли Kraken перед TLG?

**Нет**, запускать Kraken *перед* TLG не обязательно — **оба** стартуют напрямую через User's Guide WebKit на PS5:

- **[PS5-TLG-Jailbreak](https://github.com/thelogicalgate/PS5-TLG-Jailbreak)** — **только 14.10**, запускается с **macOS / Linux / Windows (через Docker Desktop или WSL2)**. При первом запуске ставит на саму PS5 офлайн-плитку **`TLG's Jailbreak` (`TLGJ14101`)**, `AniketosHEN` и `kstuff.elf` (`/data/homebrew/TLG-Tile/kstuff.elf`). **Дальше ПК вообще не нужен.**
- **[PS5-Kraken-Jailbreak](https://github.com/MotoSquid/PS5-Kraken-Jailbreak)** — **14.00 и 14.10**, веб-лаунчер Inkjet (кнопки *Jailbreak* / *Load HEN*).

> [!CAUTION]
> **Не ставьте экспериментальный `kstuff-ng` из Kraken (`kstuff-ng-14.00-notf-fpkgp2-p3.elf`, SHA-256 `86ef057d…`, патч `SYS_mprotect`) на PS5 14.10!**  
> Он проверен только на `14.00`. На retail `14.10` при запуске он **намертво вешает консоль**. Используйте штатный `kstuff.elf` от TLG / `mja00/kstuff-ng` (`feat/14.00-no-tf`, например `8823d23`, `2 062 920` B).

---

## Пошаговая установка с нуля (PS5 14.10)

### Шаг 1. Джейлбрейк и офлайн-плитка TLG
1. На ПК/Mac/Linux запустите [PS5-TLG-Jailbreak](https://github.com/thelogicalgate/PS5-TLG-Jailbreak):
   - **macOS:** двойной клик по `run_1410_hen.command`
   - **Linux:** `sudo python3 run_1410_hen.py`
   - **Windows (Docker Desktop):** `python3 scripts/docker_run.py`
   *(Docker нужен на Windows только один раз — это просто готовый Linux-контейнер с `openssl` и пробросом портов `UDP 53`, `TCP 443`, `TCP 8444`.)*
2. На PS5 пропишите DNS = IP вашего ПК и откройте **Настройки → Руководство пользователя**.
3. Дождитесь установки **`AniketosHEN`**, **`kstuff.elf`** и офлайн-плитки **`TLG's Jailbreak` (`TLGJ14101`)**.
4. **Дальше после каждой перезагрузки** достаточно нажимать только плитку **`TLG's Jailbreak`** на главном экране PS5.

### Шаг 2. Настройка автозагрузки БЕЗ конфликтов и паник
> [!WARNING]
> **Самая частая причина kernel panic при запуске TLG — двойной запуск `kstuff` или `ShadowMount+`.**

1. В `/data/AniketosHEN/config.ini` **ОСТАВЬТЕ ВЫКЛЮЧЕННЫМ**:
   ```ini
   [kstuff]
   autoload=false

   [shadowmount]
   autoload=false
   ```
   *(TLG сам запускает `/data/homebrew/TLG-Tile/kstuff.elf`, а `ShadowMount+` должен запускаться только один раз — из `/data/AniketosHEN/payloads/`.)*

2. В папку `/data/AniketosHEN/payloads/` положите (по одной копии!) нужные `.elf` и рядом с каждым создайте файл `<имя>.elf.auto_start` с содержимым `1`:
   - `shadowmountplus.elf` + `shadowmountplus.elf.auto_start` — из [drakmor/ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus/releases) *(для 14.10 подходит `1.7beta12-10-gc6c6b2` или `1.7beta13` с retail-офсетами `14.00–14.42`)*
   - `ps5upload.elf` + `ps5upload.elf.auto_start` — для удобного доступа с ПК
   - `ampr-autopatch.elf` + `ampr-autopatch.elf.auto_start` — из шага 3 ниже
   - **`kstuff.elf` сюда НЕ класть!** (Его уже запускает сам TLG из `/data/homebrew/TLG-Tile/kstuff.elf`.)

### Шаг 3. Установка `ampr-autopatch` (автофикс игр с `ampr_emu`)
1. Скопируйте `libSceAmpr.sprx` (`714 448` B) → **`/data/ampr-autopatch/libSceAmpr.sprx`**
2. Скопируйте `ampr-autopatch.elf` (`154 264` B) → **`/data/AniketosHEN/payloads/ampr-autopatch.elf`**
3. Создайте **`/data/AniketosHEN/payloads/ampr-autopatch.elf.auto_start`** с содержимым `1`
4. Перезагрузите PS5 и запустите TLG — AniketosHEN сам поднимет `ampr-autopatch.elf` под правильным именем (в меню **Payloads** будет отображаться как **включён**).

**Что делает `ampr-autopatch.elf` сам каждые 15 секунд:**
- Сканирует `/data/homebrew`, `/data/etaHEN/games`, `/mnt/usb{0,1}/homebrew`, `/mnt/ext{0,1}/homebrew` — и **папки**, и **образы `.exfat`**.
- Для распакованных дампов **`AMPRIDX3`**:
  - сохраняет бэкапы `eboot.bin.orig` и `libSceAmpr.sprx.orig` (вне `fakelib/`);
  - подменяет `fakelib/libSceAmpr.sprx` на нашу 17-экспортную сборку (`714 448` B);
  - перенаправляет все импорты `sceKernelApr*` в `eboot.bin` на `libSceAmpr` (обходит `sceKernelMprotect`);
  - чинит известный баг регистра `Il2cppUserAssemblies.prx` → `Il2CppUserAssemblies.prx`;
  - для `.exfat` временно монтирует образ на запись через LVD + `exfatfs`, патчит, делает `sync()` → `unmount()` → `lvd_detach()` и кэширует в `/data/ampr-autopatch/seen_exfat.txt`.
- Лог работы: **`/data/ampr-autopatch/autopatch.log`**.

> **Ограничение:** запакованные `ampr_emu`-дампы (`.pak` / `ampr_zstd` / `ampr_lz4`) требуют также перехвата `open`/`stat`/`fstat`/`lseek`/`close` в `libkernel`, поэтому пока автоматически пропускаются — до появления рабочего `SYS_mprotect` в `kstuff-ng` для `14.10`.

### Шаг 4. Установка Overdrive `v1.1.6`
1. Скачайте **`Overdrive.exfat`** (`223 346 688` B) из [Varringard/overdrive `v1.1.6`](https://github.com/Varringard/overdrive/releases/tag/v1.1.6).
2. Положите его в `/data/homebrew/Overdrive.exfat` (убедитесь, что **нет** старой копии `Overdrive.exfat` от SDK `v0.42` — она паникует ядро `14.10`!).
3. `ShadowMount+` сам смонтирует и зарегистрирует `Overdrive` (`PPSA99058`).
4. Для работы сервиса Overdrive обязательно должен быть запущен ELF loader (`elfldr`) на порту **`9021`**.

### Шаг 5. Удалённый доступ / Remote Play (`np-fake-signin`)
Если нужен офлайн-вход PSN (например, для Remote Play / Chiaki / PS5Upload):
1. Убедитесь, что профиль предварительно активирован офлайн (`offact`, ненулевой `account_id`).
2. Скачайте **`np-fake-signin-ps5.elf`** (`122 048` B) из [Varringard/np-fake-signin `v1.4-14.10`](https://github.com/Varringard/np-fake-signin/releases/tag/v1.4-14.10).
3. Отправьте его на порт `9021` (или выберите вручную в PS5Upload через **Use a file instead…**).
4. **Перезагрузите PS5**, чтобы изменения реестра применились.

---

## Быстрая проверка

| Что | Команда / Проверка |
|---|---|
| `ampr-autopatch` работает | В `/data/ampr-autopatch/autopatch.log` есть строка `ampr-autopatch started (..., exfat=on)` |
| `.exfat` закэширован | Файл `/data/ampr-autopatch/seen_exfat.txt` |
| `ShadowMount+` | Лог `/data/shadowmount/debug.log`, веб-панель `http://<PS5_IP>:10101` |
| `kstuff` | Лог `/data/kstuff_p3.log` |
| `Overdrive` | Логи `/data/ps5-react/PPSA99058/app.log` и `service/service.log` |

---

## Благодарности

- [thelogicalgate/PS5-TLG-Jailbreak](https://github.com/thelogicalgate/PS5-TLG-Jailbreak)
- [MotoSquid/PS5-Kraken-Jailbreak](https://github.com/MotoSquid/PS5-Kraken-Jailbreak)
- [drakmor/ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus)
- [mja00/kstuff-ng](https://github.com/mja00/kstuff-ng) и [EchoStretch/kstuff-ng](https://github.com/EchoStretch/kstuff-ng)
- [quer3q/ampr-emu-ng](https://github.com/quer3q/ampr-emu-ng) и [drakmor/ampr_emu](https://github.com/drakmor/ampr_emu)
- [MyLuxy/overdrive](https://github.com/MyLuxy/overdrive)
- [earthonion/np-fake-signin](https://git.etawen.dev/earthonion/np-fake-signin)
- [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk)
