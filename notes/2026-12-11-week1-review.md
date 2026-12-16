# Неделя 1: обзор

## Bandit 16–20: краткие итоги
- 16 → 17: nmap -sV -p 31000-32000, сервис с SSL, `openssl s_client`
- 17 → 18: diff пары файлов, изменившиеся строки — пароль
- 18 → 19: вход с -t, обход .bashrc: `ssh bandit18@... /bin/sh`
- 19 → 20: SUID-файлы, `find / -perm -4000`, запуск setuid-бинарника
- 20 → 21: сетевой канал через setuid-бинарник, nc / tmux

## Что освоил
nmap, openssl s_client, diff, SUID-механика

## Что повторить
...
