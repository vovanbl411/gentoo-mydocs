# CHECKPOINT.md — Текущее состояние и следующий шаг

## Current snapshot

| Параметр | Значение |
|----------|----------|
| Checkpoint updated | 2026-12-12 |
| Full-system audit baseline | 2026-09-22 — опорная сверка ядра, boot/UKI, graphics и polkit; полный аудит `/etc/portage` — 2026-09-14 |
| Recent partial verification | USE policy после развёртывания, runtime графики, VDB и совместимость семи GPKG — 2026-12-12; метаданные ядра — 2026-12-08 |
| USE policy review | CLOSED — 2026-12-12; дополнительных действий по очистке не требуется |
| Builder/binhost production acceptance | CLOSED / PASS — 2026-10-10; automatic private binpkg consumption and source fallback entry accepted |
| Ветка | `main` |
| Система | Gentoo hardened/systemd, запущено ядро `7.3.8-bdsm` |
| Аппаратура | ASUS ExpertBook B5402CBA, Intel Core i7-1260P (Alder Lake) |
| Документация | Starlight RU/EN migration и documentation cleanup/reconciliation завершены; `check:i18n` входит в `npm run build` |

Это частичная сверка, а не новый полный аудит системы. Даты и границы
проверок остальных областей остаются в профильной документации.

## Current state summary

- **Portage на ноутбуке**. Установлено 1457 CPV; в `package.use/` — 133
  правила и 379 назначений. В `/var/lib/portage/world_sets` зарегистрировано
  15 функциональных наборов; `workstation-local-only` хранится отдельно и в
  `world_sets` не входит. В прямом `/var/lib/portage/world` есть только
  `sys-apps/portage`, который также входит в функциональный набор.
  [Структура Portage и USE policy](src/content/docs/systems/asus-b5402/system/boot-and-portage.md#use-policy).
  Категории от `00-toolchain` до `90-experiments` описаны в локальной
  шпаргалке `/etc/portage/README.md`. При предыдущей миграции удалено 49
  согласованных CPV, включая тестовые композиторы, Vicinae и Fuzzel. Deno
  остался зависимостью yt-dlp.
- **KeePassXC**. В локальном дереве `patches/` нет патча для KeePassXC.
  База Portage не содержит записи о пользовательском патче для
  установленного пакета. KeePassXC отсутствует в `--usepkg-exclude`
  на ноутбуке и `--buildpkg-exclude` на builder. В обоих списках
  одинаковые 12 атомов.
- **Профиль / toolchain**: `default/linux/amd64/23.0/no-multilib/hardened/systemd`;
  Clang и LLD `22.1.8`. В `/etc/portage/make.conf` заданы Alder Lake,
  `-O2` и ThinLTO. Глобальный `ACCEPT_KEYWORDS` — `amd64`, LLVM 22 —
  по умолчанию для userspace. Ядро, Firefox и Thunderbird используют LLVM 23.
  Принятые решения — в
  [сводке compiler optimization](src/content/docs/experiments/compiler-optimization/index.md)
  и [документе о загрузке и Portage](src/content/docs/systems/asus-b5402/system/boot-and-portage.md).
- **Ядро**. Запущено `7.3.8-bdsm`. Установлены
  `sys-kernel/gentoo-kernel` `7.3.6` и `7.3.8`, а также
  `virtual/dist-kernel` `7.3.8`. В `user_patch.digests` обоих пакетов ядра
  записаны патчи User-status LED и микрофона гарнитуры. Подробности процедуры — в
  [документе о загрузке и Portage](src/content/docs/systems/asus-b5402/system/boot-and-portage.md).
- **Boot / security**: документированная схема — systemd-boot + UKI через
  Dracut, Secure Boot и TPM2/LUKS2. Это не новая проверка boot security.
  Влияние cmdline на PCR 7 остаётся гипотезой; см. [boot/UKI](src/content/docs/systems/asus-b5402/system/boot-and-portage.md)
  и [troubleshooting](src/content/docs/troubleshooting/luks-tpm2-unlock-after-uki-rebuild.md).
- **Graphics**: Intel Iris Xe привязан к `i915`; эксперимент с Xe завершён
  откатом, миграция на Xe не принята. [Состояние графики](src/content/docs/systems/asus-b5402/hardware/graphics.md).
- **Desktop**: наблюдались Wayland и `XDG_CURRENT_DESKTOP=umbriel`.
  Основное окружение — Umbriel + Noctalia, Niri остаётся fallback. Файловый
  менеджер — Luciole. [Рабочее окружение](src/content/docs/systems/asus-b5402/desktop/environment.md).
- **Memory**: zram `11.5G`, `zstd`, priority `100`; `vm.swappiness=100`.
  Runtime-параметр zswap недоступен, `/sys/module/zswap` отсутствует; это
  согласуется с отключённым `CONFIG_ZSWAP` в savedconfig. [Память и кэши](src/content/docs/systems/asus-b5402/system/boot-and-portage.md#память-и-кэши-сборки).
- **User-status LED**: ABI `/sys/class/leds/:status` доступен, brightness `0`;
  `user-status-led.service` включён и активен. [Реализация](src/content/docs/systems/asus-b5402/hardware/user-status-indicator.md).
- **Headset mic**: ALC294 использует version-specific quirk. Подтверждение
  `Headset Mic=0x19` через kernel log и запись с совместимой CTIA-гарнитурой
  остаются неподтверждёнными. [Состояние микрофона](src/content/docs/systems/asus-b5402/hardware/headset-microphone.md).
- **KeePassXC backup / sync**: backup pipeline и обычная двусторонняя
  Syncthing-синхронизация приняты. Реальное восстановление после одновременных
  изменений и KeePassXC merge остаётся PENDING. [Приложения системы](src/content/docs/systems/asus-b5402/applications.md),
  [backup](src/content/docs/settings/keepassxc-backup.md) и
  [phone sync](src/content/docs/settings/keepassxc-phone-sync.md).
- **Builder / private binrepo**: архитектура builder → unsigned private binrepo
  → workstation принята. E2E binary merge и автоматический выбор GPKG обычным
  `emerge` прошли; source fallback вошёл в ebuild build path, но полный merge
  не проверялся. Unsigned repo принят. Acceptance snapshot от 2026-10-10 не
  переаудировался; детали — в
  [документе builder](src/content/docs/systems/gentoo-builder-01/index.md) и
  [документе Portage workstation](src/content/docs/systems/asus-b5402/system/boot-and-portage.md#private-binrepo-на-workstation).

## USE policy review — закрыта

После пересборки и перезагрузки:

| Проверка | Результат |
|----------|-----------|
| Обычный и source-only `@world` (`--update --deep --newuse`) | Оба плана: 0 операций. Сохраняется известное ограничение: `mesa_clc` на `LLVM_SLOT=22` требует `libclc-22*`, поэтому обновление `libclc` до 23 пропущено. |
| Depclean (`--with-bdeps=y`) | 0 удалений. `virtual/opencl`, `dev-libs/opencl-icd-loader`, `dev-util/opencl-headers` и `dev-util/bindgen` уже отсутствуют в VDB. |
| `@preserved-rebuild` | 0 пакетов — подтверждено владельцем. |
| Builder / binhost | Совместимость семи новых GPKG подтверждена: effective USE, выбор Portage и контрольные суммы установленных бинарных пакетов совпали. [Правила builder](src/content/docs/systems/gentoo-builder-01/index.md#репозитории-и-совместимость-пакетов). |
| Runtime workstation | Подтверждены аппаратная графика, кодирование H.264 через VA-API, кадры стека `strace` и запрос устройств `fwupdmgr`. |

Итоговый временный diff недоступен: полной сверки всех строк с принятым
candidate не было. Для Kdenlive проверены установка, runtime-пакет и
графические расширения Flatpak, но не запуск и не экспорт. Предупреждение
об отсутствии `fwupd-detect-cet` не помешало работе `fwupdmgr` и не
классифицировано как регрессия. Эти ограничения не требуют новых
обязательных работ. Depclean не нужен.

## Open items

| Пункт | Текущий статус | Следующее действие / trigger |
|-------|----------------|-----------------------------|
| Builder SSH public-key / key-only access | PENDING; обычный SSH login — PASS | Проверить public-key login и key-only configuration отдельно от закрытого binhost scope |
| KeePassXC conflict/merge recovery | PENDING / NOT YET ACCEPTED | Проверить восстановление после двух одновременно изменённых копий и KeePassXC merge по [phone-sync guide](src/content/docs/settings/keepassxc-phone-sync.md) |
| Waydroid `=1.6.3` | Маска; снятие не подтверждено | При появлении исправленного релиза проверить его и решить вопрос снятия маски |
| LLVM 23 для остальных потребителей | Глобально LLVM 22, отдельные правила для Firefox и Thunderbird | Когда нужные ebuild'ы объявят `llvm_slot_23`, проверить resolver; [toolchain](src/content/docs/systems/asus-b5402/system/boot-and-portage.md#toolchain) |
| ccache | Лимит в `make.conf` — 20G | Проверить `ccache -s`; при hit rate заметно ниже ~15% поднять лимит до 30G; [решение](src/content/docs/systems/asus-b5402/system/boot-and-portage.md#память-и-кэши-сборки) |
| TPM2 / PCR 7 | Влияние cmdline на PCR 7 остаётся гипотезой | При следующей смене cmdline снять `tpm2_pcrread sha256:7` до/после; при сбое unlock использовать [troubleshooting](src/content/docs/troubleshooting/luks-tpm2-unlock-after-uki-rebuild.md) |
| Bluetooth HID / uinput | Проверка живым BT-устройством не подтверждена | При доступном устройстве проверить работу; старую успешную сборку не считать runtime acceptance |
| Второй NVMe backup/data | PLAN — NOT APPLIED | Перед применением плана заново проверить устройства, разметку и данные; [план](src/content/docs/systems/asus-b5402/hardware/second-disk.md) |

## Active work / Next step

**Kernel upstream:** v1 submitted / awaiting maintainer/reviewer feedback;
accepted или merged не подтверждены. v2 готовить только по конкретному review
feedback или при обнаружении новой проблемы. Подробности — в
[исследовании LED](src/content/docs/experiments/asus-user-status-indicator/index.md#upstream-v1).

Следующий шаг остаётся trigger-based; обязательная новая техническая работа
после documentation cleanup не назначена.

## Sources of truth

- [AGENTS.md](AGENTS.md) — правила работы с репозиторием.
- [DOCUMENTATION_POLICY.md](DOCUMENTATION_POLICY.md) и
  [CONTRIBUTING.md](CONTRIBUTING.md) — контракты и подготовка изменений.
- [Системные документы ASUS B5402](src/content/docs/systems/asus-b5402/index.md)
  — текущее состояние, даты verification и границы проверок.
- Профильные guides и troubleshooting — процедуры и ограничения; общие
  примеры не подтверждают live-состояние машины.
- Git history и history/verification в профильных документах — история
  изменений; checkpoint не дублирует её.
