# День 1. Подготовка, GitHub и первая Linux-ВМ

**Курс:** Linux-администратор, 30 рабочих дней
**Время:** 5–6 ч

## Что сделано
- Mac настроен (Homebrew, VS Code, Multipass, UTM)
- GitHub: 2FA, SSH-ключ, чистка профиля
- Репо: `sysadmin-journey` (дневник), `rpro15` (визитка)
- Первая ВМ: Ubuntu 24.04 LTS (`ubuntu-srv`), SSH с Mac по ключу
- Снапшоты: `clean-install`, `with-ssh-key`

## Ключевые команды
- `multipass launch 24.04 --name ubuntu-srv --cpus 2 --memory 2G --disk 15G`
- `multipass shell ubuntu-srv`
- `ssh ubuntu@<IP>`
- `multipass snapshot ubuntu-srv --name <name>`

## Понятия
ВМ, гипервизор, arm64 vs x86_64, SSH (приватный/публичный ключ), git (add/commit/push), FHS (/etc, /var/log, /home), root vs sudo.
