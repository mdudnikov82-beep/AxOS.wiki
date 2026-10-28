## MAC: Type Enforcement в духе SELinux (`kernel.c`)

Настоящий SELinux — Linux Security Module: хуки на inode/dentry/socket/
capability внутри Linux-ядра, security-контексты, политику грузит userspace.
Ничего из этого в AxOS нет и не может быть буквально — это не Linux и не
AOSP. Реализован тот же ПРИНЦИП (Type Enforcement: субъект в домене, объект
в классе, политика "домен × класс → разрешено/запрещено", default-deny),
нативно для собственных ресурсов ядра — без претензии на совместимость с
настоящим SELinux.

- **Домены** (`ax_domain_t`) — как security context процесса: изолированные
  `run`-задачи (`task_current_is_isolated()`, т.е. вообще все программы,
  загруженные через `run`/AxSH) — confined `user_t`; ядро и неизолированные
  демо-задачи (`heartbeat`/`ring3demo`) — unconfined `kernel_t`.
- **Классы** (`ax_class_t`) — по одному на syscall, который решили confine, в
  `kernel.c`:

  | Класс           | Syscall(ы)                                              | Политика для `user_t` |
  |-----------------|----------------------------------------------------------|------------------------|
  | `disk_raw`      | `SYS_DISK_READ_SECTOR`/`WRITE_SECTOR`/`SYS_DISK_IDENTIFY` (минуя FAT12) | deny |
  | `system_reboot` | `SYS_REBOOT`                                              | deny |
  | `file_write`    | `SYS_WRITE_FILE`, `SYS_OPEN` (флаг ≠ `O_RDONLY`), `SYS_MKDIR` | allow |
  | `file_unlink`   | `SYS_UNLINK`                                              | allow |
  | `fs_lock`       | `SYS_FS_LOCK` (`lock`/`unlock`)                           | allow |
  | `exec`          | `SYS_EXEC`/`SYS_EXEC_REDIR`                               | allow |
  | `clipboard`     | `SYS_CLIPBOARD_SET`                                       | allow (но см. MLS ниже) |
  | `task_info`     | `SYS_PS` (имена/`heap_brk` ДРУГИХ задач — info-disclosure поверхность) | allow |
  | `pci_raw`       | `SYS_PCI_GET_DEVICE` (порты `0xCF8`/`0xCFC`, минуя любую абстракцию ядра) | deny |

  Запрещены только `disk_raw`/`system_reboot`/`pci_raw` (прямой доступ к
  железу мимо абстракций ядра — одна и та же категория риска во всех
  трёх) — остальные пять allow-правил (как и большинство правил в
  настоящей политике SELinux): запрещать
  повседневные операции AxSH и демо-программ (`write.bin`/`rm.bin`/`mkdir.bin`/
  `lock`/`unlock`) без причины означало бы ломать рекламируемую
  функциональность. Ценность — единообразная, проверяемая граница для
  каждой операции, которую можно сузить позже без правок в самих `sys_*`.
- При отказе `ax_mac_check()` печатает audit-подобную строку (формат — привет
  от настоящего `avc: denied` в `dmesg`/`auditd`) и возвращает 0; syscall
  отказывает вызывающему как при любой другой ошибке (`result=0`) — с точки
  зрения вызывающего denied неотличим от обычного отказа, как и в реальном
  SELinux.

```
avc:  denied  { disk_raw }  for comm="disktool.bin"  scontext=axos:user_t  tclass=disk_raw
```

Добавление новой confined-операции — это новый класс в `ax_class_t` + строка
в `ax_policy` + вызов `ax_mac_check(...)` в начале нужного `sys_*`.

### MLS: уровни чувствительности (`SYS_SET_LEVEL`, буфер обмена)

Полный security context в SELinux — `user:role:type:level`, где `level`
(MLS/MCS) — отдельная "шкала" чувствительности (`s0`..`s15`, опционально с
категориями `c0`..`c1023`), проверяемая ПОВЕРХ Type Enforcement через
доминирование (Bell-LaPadula: субъект должен доминировать над объектом,
чтобы его прочитать — "no read up"). Добавлена аналогичная шкала для одного
конкретного ресурса — буфера обмена:

- `SYS_SET_LEVEL` (`0x21`) — задача поднимает СЕБЕ MLS-уровень (`s0`..`s15`,
  `task_set_current_mls_level()`, `tasking.c`). Самодекларация без проверки
  полномочий: в AxOS нет ни аутентификации, ни ролей, которые могли бы её
  ограничить (в отличие от настоящего SELinux MLS, где переход уровня сам
  подчинён политике) — честно задокументированное упрощение, как и 4-битный
  tag кучи (см. "Куча" выше).
- Каждый успешный `SYS_CLIPBOARD_SET` "окрашивает" буфер уровнем ПИСАТЕЛЯ
  (`clipboard_level`, `kernel.c`). `SYS_CLIPBOARD_GET` отказывает
  (`out_size=0` + `avc: denied { read } ... (MLS: no read up)`), если уровень
  читателя ниже уровня, на котором буфер был заполнен последний раз.
- Поднятый уровень живёт только до конца ЭТОГО процесса (как и контекст
  процесса в SELinux — не переживает следующий `exec`). Поэтому `clip.bin`
  совмещает подъём уровня и операцию в одном запуске:

  ```
  $ run CLIP.BIN level 5 set top secret    # пишет на s5
  $ run CLIP.BIN get                       # читатель на s0 (по умолчанию) - denied
  $ run CLIP.BIN level 5 get                # читатель s5 >= s5 - "top secret"
  ```

**Вторая защищённая поверхность: `ps` (класс `task_info`).** Каждая задача
несёт собственный MLS-уровень (`task_t.mls_level`, по умолчанию `s0`).
`SYS_PS` отдаёт ту же dominance-проверку (`ax_mls_dominates(level, "task")`)
по каждой записи: задачу с уровнем выше уровня наблюдателя видно (запись не
пропадает из списка — иначе цикл `ps.bin` прервался бы раньше времени), но
её `NAME`/`TICKS`/`heap_brk` заменены на `<hidden>`/`0`/`0x0` — наблюдатель
не узнаёт о ней ничего, кроме самого факта существования (тот же принцип,
что у `hidepid` в Linux/Android).

Поскольку свежий `ps` всегда стартует на `s0`, продемонстрировать редакцию
нужно ДВУМЯ процессами: один поднимает себе уровень и остаётся живым
(`clip.bin level N idle <ms>`, в фоне через `&`), второй (`ps`) смотрит на
него со стороны:

```
$ CLIP.BIN level 5 idle 9000 &
[1] bg
$ ps
   5  <hidden>             0  user:1  heap=0x0
avc:  denied  { read }  for comm="ps.bin"  scontext=axos:user_t:s0  tcontext=axos:object_r:task:s5  (MLS: no read up)
```

---
← [Главная](Home) · исходники: [https://github.com/mdudnikov82-beep/AxOS](https://github.com/mdudnikov82-beep/AxOS)
