# my_scripts

Набор скриптов для первичной настройки серверов, усиления безопасности SSH, оптимизации сети/ядра под VPN (Remnawave / 3x-ui) и автоматизации бэкапов.

---

## 1. Начальная настройка сервера и оболочки

| Файл | Описание | Запуск |
| :--- | :--- | :--- |
| `new_server.sh` | Полная первичная настройка нового сервера Ubuntu/Debian: запуск в `tmux`, обновление пакетов, `unattended-upgrades`, лимит логов `journald`, hostname, timezone/NTP, опционально swap (2G), Docker (с ротацией логов), Node.js, Redis, PostgreSQL, Python; создание пользователя `www` с автоматической установкой публичного SSH-ключа, перенос SSH на порт `2244` с hardening и откатом, настройка UFW и опциональное отключение входа по паролю. | `sudo bash new_server.sh` |
| `setup_zsh.sh` | Установка и настройка Zsh, Oh My Zsh, темы Powerlevel10k и плагинов (`zsh-syntax-highlighting`, `zsh-autosuggestions`, `zsh-history-substring-search`, `you-should-use`), смена оболочки по умолчанию. | `bash setup_zsh.sh` |

---

## 2. SSH и безопасность

| Файл | Описание | Запуск |
| :--- | :--- | :--- |
| `fix-ssh-auth.sh` | Аудит и исправление проблемы OpenSSH «first match wins» (отключение `PasswordAuthentication` и устранение конфликтов с `cloud-init` / `sshd_config.d`). Работает как локально, так и удалённо по списку серверов. | Локально: `sudo ./fix-ssh-auth.sh [--check]`<br>По списку: `./fix-ssh-auth.sh -f servers.txt [--check]` |
| `toggle-ssh.sh` | Переключение порта SSH между `22` и `2244` с обновлением `sshd_config.d`, `ssh.socket` (Ubuntu 24.04) и правил UFW. | `sudo ./toggle-ssh.sh [22\|2244]` |
| `servers.txt` | Список серверов (по одному хосту на строку) для массового запуска `fix-ssh-auth.sh -f servers.txt`. | — |

---

## 3. VPN, сеть и оптимизация (Remnawave / 3x-ui)

| Файл | Описание | Запуск |
| :--- | :--- | :--- |
| `optimize-remnanode.sh` | Оптимизация хоста Ubuntu/Debian для Remnawave / Remnanode (Docker, host-network): профили по RAM/CPU, BBR, swap, sysctl, RPS/RFS, CPU governor + THP через systemd-юнит, conntrack hashsize, опциональное отключение IPv6. | `sudo bash optimize-remnanode.sh`<br>Флаги: `DISABLE_IPV6=0`, `SWAP_SIZE_MB=2048` |
| `setup-remna-relay-guard.sh` | Установка guard-скрипта и systemd-таймера для поддержания разрешающего правила Relay IP в nftables-цепочке `ip remnanode input`. | `sudo ./setup-remna-relay-guard.sh <IP_1> [IP_2 ...]` |
| `optimize-3xui_all.sh` | Полная production-оптимизация v3 для 3x-ui: профили RAM/CPU, модули ядра, swap, sysctl (TCP/BBR), RPS/RFS, CPU governor, IRQ affinity, NIC offloading, отключение THP, I/O scheduler, OOM-защита `x-ui`, лимиты дескрипторов, conntrack, ротация логов `x-ui`, отключение IPv6 в GRUB. | `sudo bash optimize-3xui_all.sh` |
| `optimize-3xui.sh` | Базовая адаптивная оптимизация сервера под 3x-ui (профили по RAM и CPU, sysctl, BBR, RPS/RFS, лимиты). | `sudo bash optimize-3xui.sh` |
| `optimize_net.sh` | Сетевая оптимизация (`sysctl`, BBR, conntrack, TCP-буферы) для 3x-ui на VPS с ~1GB RAM. | `sudo bash optimize_net.sh` |
| `optimize_net_2gb.sh` | Сетевая оптимизация для 3x-ui на VPS с 2GB RAM / 2 CPU (увеличенные буферы/лимиты и отключение IPv6). | `sudo bash optimize_net_2gb.sh` |
| `setup_ufw_vpn.sh` | Настройка UFW с NAT (`MASQUERADE` в `/etc/ufw/before.rules`) и IP forwarding для 3x-ui (с удалением `iptables-persistent`). | `sudo bash setup_ufw_vpn.sh` |
| `vpn_stats_new.sh` | Сводка активных VPN-подключений на порту `443`: сопоставляет установленные сокеты (`ss`) с `/usr/local/x-ui/access.log` и выводит таблицу по пользователям (сокеты, количество и список IP). | `bash vpn_stats_new.sh` |

---

## 4. Бэкапы

| Файл | Описание | Запуск |
| :--- | :--- | :--- |
| `setup_backup_s3.sh` | Дамп базы данных PostgreSQL (`pg_dump -Fc`) и загрузка в S3 / S3-совместимое хранилище (`aws s3 cp`, поддержка кастомного `ENDPOINT_URL`) с удалением локального файла после загрузки. Перед использованием заполните переменные `DB_NAME`, `S3_BUCKET`, `S3_PATH`, `ENDPOINT_URL` в начале файла. | `bash setup_backup_s3.sh` |
