# День 2 — Права доступа, пользователи и группы, sudo, процессы, systemd

## Что изучил
- Пользователи/группы: useradd, usermod -aG, id, /etc/passwd, /etc/group, /etc/shadow.
- Права: chmod (цифры и символы), chown, umask, спецбиты SUID/SGID/sticky.
- Процессы: ps aux, pgrep, kill (SIGTERM/SIGKILL), Ctrl+Z/bg/fg/jobs — частично.
- systemd: systemctl status/start/enable, journalctl, socket activation.

## Что делал руками (команды + результат)
- Создал alice (UID 1001), группу devs (GID 1002), добавил alice в devs через `usermod -aG devs alice`. Проверил `id alice`.
- Задал пароль `sudo passwd alice`, проверил `sudo passwd -S alice` → `P`.
- Права: `chmod 600/755/644`, `chmod u+x`, `chmod go-r`, `chmod a+r`, `chmod u=rw,go=r`. Убедился, что `chmod 644` и `chmod u=rw,go=r` дают одно и то же.
- `umask` → `002` (не `022`!) из-за `USERGROUPS_ENAB yes` в `/etc/login.defs`. Файлы `664`, каталоги `775`.
- `chown alice:devs note.txt` — только с sudo. `chmod` своего файла — без sudo.
- SUID: `cp /bin/ls ./myls`, `chmod u+s` → `-rwsr-xr-x`. `/usr/bin/passwd` — живой SUID.
- SGID на `shared`: `chmod g+s`, `chown ubuntu:devs` — и тут поймал ловушку: `chown` сбрасывает SGID! Порядок: сначала `chown`, потом `chmod`.
- Sticky: `chmod +t sticky` → `drwxrwxr-t`, `/tmp` → `drwxrwxrwt`.
- systemd: `systemctl status ssh`, `is-enabled ssh` → `disabled`, но `TriggeredBy: ssh.socket` — socket activation.

## Что сломал и как починил
- `chmod g+s` + `chown` → SGID слетел. Починил: `chown`, потом `chmod g+s`.
- `grep USERGROUPS-ENAB` (дефис вместо подчёркивания) → пусто. Починил: `USERGROUPS_ENAB`.
- `cd /lab` → No such file. Понял: `/lab` от корня, `~/lab` от дома.

## Что не понял / вопросы
- Процессы (Ctrl+Z/bg/fg/kill) — практику перенёс в домашку, транскрипт пришлю.
- hello.service — не создавал, перенёс в домашку.

## Самопроверка
- Чем `usermod -G` отличается от `-aG`? `-G` заменяет список доп. групп, `-aG` добавляет.
- Что значит `s` в `-rwsr-xr-x`? SUID: программа работает с правами владельца файла.
- Почему `chown` требует sudo? Меняет собственника — вопрос безопасности.
- Что делает `kill -9`? SIGKILL, ядро убивает процесс без возможности перехвата.
