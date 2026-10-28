## Структура репозитория

### Используется текущей сборкой (`build.bat`)

- `src/boot/boot.asm` — загрузчик (реальный режим → защищённый режим, чтение
  ядра с диска).
- `src/boot/switch_to_pm.asm` — переключение в защищённый режим (подключается
  через `%include` из `boot.asm`).
- `src/lib/string.asm` — строковые функции для загрузчика (`%include` из
  `boot.asm`).
- `src/kernel/gdt.asm` — таблица GDT (ring0/ring3 сегменты + TSS),
  подключается через `%include` из `boot.asm`.
- `src/kernel/kernel_entry.asm` — точка входа `_start`, вызывает
  `kernel_main()`.
- `src/kernel/idt.asm` — таблица прерываний и низкоуровневые обработчики
  (таймер, клавиатура, page fault, `int 0x80`).
- `src/kernel/syscalls.asm` — мост `int 0x80` → `syscall_dispatch()`.
- `src/kernel/usermode.asm` — переход в ring3 (`enter_usermode`).
- `src/kernel/kernel.c` — основная логика ядра: инициализация, shell,
  обработчики прерываний на C, таблица syscall'ов.
- `src/kernel/screen.c` — вывод текста, скроллинг, `clear_screen`,
  `backspace`.
- `src/kernel/paging.c`/`paging.h` — страничная память, identity-map,
  read-only `.text`, `#PF`-обработчик, `paging_create_user_directory`
  (приватный PD/PT для изолированных `run`-задач).
- `src/kernel/tss.c`/`tss.h` — настройка TSS (переключение стека
  ring3 → ring0).
- `src/kernel/heap.c`/`heap.h` — `malloc`/`free`.
- `src/kernel/tasking.c`/`tasking.h` — preemptive round-robin планировщик
  (`task_create`, `task_create_user`, `task_create_user_isolated`,
  `schedule`).
- `src/kernel/selftest.c`/`selftest.h` — регрессионные тесты heap/paging/FAT12
  (команда `selftest`, `run_self_tests`).
- `src/kernel/vfs.c`/`vfs.h` — тонкий VFS-слой (vtable `vfs_driver_t`):
  `kernel.c`/`selftest.c` обращаются к `vfs_*`, единственный
  зарегистрированный драйвер - FAT12.
- `src/fs/fat12.c`/`fat12.h` — драйвер FAT12-тома на `build/disk.img`
  (`fat12_init`/`fat12_flush` через IDE, чтение и запись).
- `src/drivers/ide.c`/`ide.h` — PIO-драйвер ATA/IDE (primary master, LBA28),
  доступ к `build/disk.img` (команды `diskinfo`/`diskread`/`diskwrite`).
- `src/drivers/pci.c`/`pci.h` — драйвер шины PCI (config space mechanism #1,
  порты `0xCF8`/`0xCFC`): `pci_scan()` обходит bus 0 и рекурсивно мосты
  PCI-PCI, `pci_class_name()` — таблица базовых PCI class code. Доступ из
  ring3 — `lspci.bin` (`src/user/lspci.c`, `SYS_PCI_GET_DEVICE`), confined
  классом `pci_raw` (см. "MAC" выше) — как и `disktool.bin`, обычный запуск
  получает `avc: denied`.
- `src/drivers/keyboard.h` — порты ввода-вывода и таблица скан-кодов
  клавиатуры.
- `src/user/syscall.h` — общий ABI системных вызовов (`SYS_*`-константы и
  структуры аргументов) для ядра и ring3-программ.
- `src/user/start.asm`, `src/user/user.ld` — общая точка входа `_start`
  (вызывает `user_main()`, затем `SYS_EXIT`) и линковка на `0x100000` для
  всех ring3-демо.
- `src/user/hello.c`, `src/user/exitdemo.c`, `src/user/crashdemo.c` —
  исходники демо-программ, собираются в `build/*.bin` и копируются в
  `fs/HELLO.BIN`/`fs/EXIT.BIN`/`fs/CRASH.BIN`. `hello.c` — бесконечный цикл
  (демонстрирует syscalls, `run HELLO.BIN`), `exitdemo.c` — нормальный
  выход через `SYS_EXIT` (`run EXIT.BIN`), `crashdemo.c` — выход за пределы
  своего окна → page fault → kill (`run CRASH.BIN`). См. "Жизненный цикл
  задач".
- `kernel.ld` — линкер-скрипт (`ENTRY(_start)`, секции начинаются с `0x1000`).
- `fs/` — содержимое FAT12-раздела (`MOTD.TXT`, `STARTUP.CFG`), упаковывается
  `tools/make_fat12.py`. `fs/HELLO.BIN` генерируется при сборке (см. выше) и
  не хранится в git (`*.bin` в `.gitignore`).
- `tools/make_fat12.py`, `tools/nasm.exe` — генератор FAT12-образа и
  ассемблер.
- `tools/smoke_test.py`, `tools/regression_test.py`,
  `tools/exec_regression_test.py`, `tools/ai_ask_regression_test.py` —
  headless-тесты в QEMU через monitor (`smoke_test.py` — загрузка до
  шелла, `regression_test.py` — команда `selftest`, `exec_regression_test.py`
  — ELF-загрузчик: `echo` с аргументами и через AxSH/`ax_exec`, и через
  kernel-shell `run` — у `selftest` нет своего покрытия `do_exec`/`run`,
  без этого теста загрузчик проверялся бы только косвенно, через
  автозапуск AxSH; `ai_ask_regression_test.py` — режим `ai ask`: точное
  совпадение по ключевой фразе, совпадение по одному "голому" ключевому
  слову, дефолтный ответ при отсутствии совпадений, и чистый `exit`
  обратно в AxSH-промпт); общий код (`find_qemu`/`decode_vga`/`send_text`/
  `launch_qemu`/`dump_screen`) вынесен в `tools/qemu_test_helpers.py` —
  раньше каждый тест нёс свою копию, и именно расхождение копий
  (забытый `.lower()` для `sendkey`) стало причиной первого же бага в
  `exec_regression_test.py`. Используются в CI.
- `build.bat` — основной скрипт сборки, `run.bat` — запуск в QEMU.

### RISC-V порт (`build_riscv.bat`)

Полностью отдельное дерево, не пересекается с x86-сборкой:

- `src/arch/riscv64/boot/entry.S` — точка входа + обработчик trap'ов.
- `src/arch/riscv64/kernel_main.c` — инициализация, `trap_handler()`.
- `src/arch/riscv64/paging.c`/`paging.h` — Sv39, W^X-харднинг, приватные
  таблицы на процесс.
- `src/arch/riscv64/proc.c`/`proc.h` — планировщик, приоритеты (`nice`).
- `src/arch/riscv64/syscall.c`/`syscall.h` — диспетчер и ABI syscall'ов.
- `src/arch/riscv64/elf_loader.c` — загрузчик ELF64 пользовательских
  программ.
- `src/arch/riscv64/heap.c` — куча ядра (tag+redzone+канарейка+карантин).
- `src/arch/riscv64/fat12.c`, `vfs.c`/`vfs.h`, `pmem.c` — файловая система
  и физический аллокатор страниц.
- `src/arch/riscv64/virtio_blk.c`, `virtio_gpu.c`, `virtio_input.c`,
  `console.c` — драйверы блочного устройства/GPU/ввода и графическая
  консоль.
- `src/user/rv64/*.c` — пользовательские программы (см. "RISC-V порт" выше
  за полным списком), `crt0.S`/`syscall.h`/`malloc.h`/`window.h`/
  `cursor.h`/`gfx_ui.h`/`bmp.h` — общий рантайм и заголовки.
- `tools/make_fat12_rv64.py` — генератор FAT12-образа для этого порта.
- `build_riscv.bat` — сборка (отдельный тулчейн `riscv-gcc/`).

### hardware/rv32i_core — отдельный проект, не часть AxOS

Виртуальный RISC-V (RV32I) процессор на Verilog — см. раздел
"hardware/rv32i_core" выше за полным описанием. `build.bat`/
`build_riscv.bat`/CI его не трогают; своя команда сборки/тестов —
`hardware\rv32i_core\run_sim.bat`.

### Легаси / не используется текущей сборкой

Эти файлы остались от ранних экспериментов и **не подключены** в
`build.bat` — не удаляются, чтобы не терять историю, но при доработке ядра
ориентируйтесь на список выше:

- `src/boot/boot_kernel.asm`, `src/boot/disk_load.asm` — альтернативный
  второй этап загрузчика и низкоуровневое чтение диска.
- `src/kernel/kernel_start.asm`, `src/kernel/ui_colors.asm` — старая точка
  входа ядра и константы цветов интерфейса.
- `src/drivers/gui.asm`, `src/drivers/print_string.asm`, `src/drivers/ui.asm`,
  `src/drivers/screen.h` — ранние варианты экранного вывода (заменены на
  `screen.c`).
- `src/lib/io.asm`, `src/lib/math.asm`, `src/lib/mem.asm`, `src/lib/print.asm`
  — низкоуровневые утилиты из ранних версий загрузчика.
- `linker.ld`, `build.bat.bak`, `build_cp866.bat`, `build_en.bat`,
  `build_simple.bat`, `run_with_devkit.bat` — старые варианты линкер-скрипта
  и сборочных скриптов (`run_with_devkit.bat` зовёт `build_simple.bat`).

## Формат итогового образа

Подробности и историю формата см. в [`docs/image-format.md`](https://github.com/mdudnikov82-beep/AxOS/blob/main/docs/image-format.md).
Текущий `build.bat` собирает `build/os-image.bin` (1.44 МБ, как дискета)
так:

1. `build/boot.bin` + `build/kernel.bin` склеиваются друг за другом
   (`copy /b`);
2. файл дополняется нулями до `1 474 560` байт (1.44 МБ).

QEMU запускает образ как floppy (`-drive format=raw,file=build\os-image.bin,if=floppy -boot a`).

Отдельно `build/disk.img` (10 МБ, физический диск IDE) содержит в первых
256 КБ (LBA 0-511) FAT12-том, сгенерированный `tools/make_fat12.py` из
содержимого `fs/` (`build/fat12.bin`) — его грузит `fat12_init()` через IDE
при старте ядра.

---
← [Главная](Home) · исходники: [https://github.com/mdudnikov82-beep/AxOS](https://github.com/mdudnikov82-beep/AxOS)
