# Частые ошибки на PS5 14.10 и решения

## 1. Kernel panic или зависание при запуске TLG
- **Причина 1:** включён двойной автозапуск `kstuff` (`[kstuff] autoload=true` в `config.ini` или `kstuff.elf.auto_start` в `/data/AniketosHEN/payloads/`), при этом **TLG сам** запускает `/data/homebrew/TLG-Tile/kstuff.elf`.
- **Причина 2:** `ShadowMount+` запускается дважды (`[shadowmount] autoload=true` в `config.ini` **плюс** `/data/AniketosHEN/payloads/shadowmountplus.elf.auto_start`).
- **Решение:** в `/data/AniketosHEN/config.ini` держать оба `autoload=false`, в `payloads/` оставить по одной копии `shadowmountplus.elf`, `ps5upload.elf`, `ampr-autopatch.elf` (с `.auto_start`), а `kstuff.elf` в `payloads/` не добавлять.

## 2. Зависание намертво после замены `kstuff.elf` на Kraken (`86ef057d`, `SYS_mprotect`)
- **Причина:** сборка Kraken с патчем `SYS_mprotect` проверялась только на `14.00` (жёстко зашиты смещения `proc + 0x200`, `vmspace + 0x1d0`, `entry + 0x66` + `int3` на `SYS_mprotect`). На `14.10` консоль зависает.
- **Решение / откат:** перезагрузить PS5, **не запускать TLG**, зайти в джейлбрейк через браузер / User's Guide (`:9021`), вернуть оригинальный `kstuff.elf` (`2 062 920` B, CRC32 `3747875799`, `8823d23`) в `/data/homebrew/TLG-Tile/kstuff.elf` и `/data/AniketosHEN/kstuff.elf`.

## 3. `0xa0020104 (PRX_PROCESS_STARTUP_FAILURE)` или `0xa0020318` при запуске игры
- **Причина:** старый `fakelib/libSceAmpr.sprx` пытается сделать `sceKernelMprotect` на `libkernel` и `.bss RX`, что на `14.10` возвращает `0x8002000d (EACCES)`.
- **Решение:** для распакованных дампов `AMPRIDX3` (папки и `.exfat`) установить `ampr-autopatch.elf` + `libSceAmpr.sprx` из [Varringard/ampr-emu-ng `v0.5.4-14.10`](https://github.com/Varringard/ampr-emu-ng/releases/tag/v0.5.4-14.10).
- **Примечание по запакованным дампам (`.pak` / `ampr_zstd` / `ampr_lz4`):** текущий обход перенаправляет только `sceKernelApr*`; для запакованных игр нужен перехват `open`/`stat`/`fstat`/`lseek`/`close` или фикс `mprotect` в `kstuff-ng` под `14.10`.
- **Примечание по Unity/IL2CPP-дампам (Castlevania `PPSA35399`):** если в `Media/Modules/` лежит `Il2cppUserAssemblies.prx`, а `eboot.bin` ищет `Il2CppUserAssemblies.prx` (с большой `C`), скопируйте файл рядом с правильным регистром (`ampr-autopatch.elf` делает это сам).

## 4. `Overdrive`: `The service did not become ready. Start the PS5 ELF loader and reopen Overdrive.`
- **Причина:** Overdrive отправил `overdrive-service` на `127.0.0.1:9021`, но не получил heartbeat за 10 секунд.
- **Что проверить:**
  1. Запущен ли `elfldr` на порту `9021` (джейлбрейк / TLG должны быть активны).
  2. Установлен ли именно **`Overdrive v1.1.6`** (старый `Overdrive.exfat` на SDK `v0.42` на `14.10` крашит ядро).
  3. Перезагрузить PS5, пройти джейлбрейк и открыть Overdrive заново.
  4. Проверить `/data/ps5-react/PPSA99058/app.log` и `/data/ps5-react/PPSA99058/service/service.log`.

## 5. `np-fake-signin`: `SIGILL, privileged instruction fault`
- **Причина:** официальный релиз `v1.4` собран на `ps5-payload-sdk v0.43` (без поддержки `14.10`).
- **Решение:** использовать пересборку [Varringard/np-fake-signin `v1.4-14.10`](https://github.com/Varringard/np-fake-signin/releases/tag/v1.4-14.10) (SDK `v0.50`), затем **перезагрузить PS5**.

## 6. `ampr-autopatch.elf` показывает «выключен» в меню Payloads
- **Причина:** если запустить его вручную через порт `9021` (а не через AniketosHEN), он работает как `payload.elf` и держит lock-файл `/data/ampr-autopatch/ampr-autopatch.lock`. Повторный запуск из меню Payloads тихо выходит, и меню считает, что он выключен.
- **Решение:** после перезагрузки AniketosHEN сам запускает его из `/data/AniketosHEN/payloads/ampr-autopatch.elf` под правильным именем — статус станет «включён».

## 7. Overdrive: «архив распакован, но внутри нет игры»
- **Причина:** выбран маленький архив с **`backport files`** (например, `~100 МБ` с одними `eboot.bin`/`fakelib`/`.prx`) вместо полной игры.
- **Решение:** удалить загрузку и выбрать полный релиз (обычно несколько ГБ) **без пометки `backport files`** — на `14.10` бэкпорты под `4.xx` не нужны.

## 8. `0x80020008` при запуске игры сразу после перезагрузки
- **Причина:** `kstuff` ещё не успел полностью подняться/инициализироваться (проверьте `/data/shadowmount/debug.log` на строку `[KSTUFF] ready`).
- **Решение:** подождать несколько секунд после запуска TLG либо перезагрузить консоль и запустить TLG заново.

## 9. Прочие билды `kstuff-ng` (`nvzard`, `WarbandWaker`)
- `nvzard` `v2026.12.22-8823d23` (`2 062 920` B, SHA-256 `5393f005…`) — это тот же `Kstuff NG 1.05` (`feat/14.00-no-tf`), что и штатный `kstuff.elf` (без `SYS_mprotect`).
- `kstuff-ng_14.10_WarbandWaker.elf` (`2 062 904` B, SHA-256 `be2bab95…`) — аналогичная пересборка без `SYS_mprotect` (те же 80 `DIAG`-строк, точки входа `0x3000`/`0x2253`).
