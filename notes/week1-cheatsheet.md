# Шпаргалка недели 1 (07–11.12) — ubu-sec-01, sec-student

## Команды
- systemctl status ssh — жива ли служба (active/failed)
- journalctl -u ssh --since "24 hours ago" — журнал службы по окну
- journalctl -u ssh | grep "Failed password" | awk '{print $NF}' | sort | uniq -c — считалка попыток входа
- id; who — моя карточка и текущие входы
- getent passwd | tail -3 — хвост табельной
- getent passwd sshd — карточка сервиса (nologin)
- sudo cat /etc/shadow | grep '^sec-student' — хеш пароля ($y$)
- passwd -S sec-student — сроки пароля
- ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" — пара ключей
- ssh-copy-id -i ~/.ssh/id_ed25519.pub sec-student@localhost — регистрация пропуска
- ssh -i ~/.ssh/id_ed25519 sec-student@localhost — вход по ключу
- ssh-keygen -lf ~/.ssh/id_ed25519.pub — отпечаток ключа
- ssh -v -i ~/.ssh/id_ed25519 sec-student@localhost — отладка отказа (строка Offering public key)
- last -n 5 — история входов
- sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak-20261210 — копия конфига
- sudo sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config — правка одной директивы
- sudo sshd -t && echo CONFIG-OK — синтаксис до применения
- sudo systemctl reload ssh — перечитать конфиг без разрыва сессии
- sudo sshd -T | grep -i permitrootlogin — факт действующей конфигурации
- diff /etc/ssh/sshd_config /etc/ssh/sshd_config.bak-20261210 — разница конфига и копии
- ssh root@localhost — проверка запрета (Permission denied)
- sort data.txt | uniq -u — одиночная строка (Bandit 8)
- strings data.txt | grep "===" — печатаемые строки (Bandit 9)
- base64 -d data.txt — декодирование (Bandit 10)
- git add -A && git commit -m "week 1 done: cheatsheet and review" — коммит недели

## Правила недели
- снапшот перед изменением стенда — точка возврата (см. день 1)
- рестарт службы рвёт сессию, reload — перечитывает конфиг (см. день 3, часть B)
- подтверждение фактом, а не памятью: sshd -T после правки (см. день 4)
- конвейер: поток между процессами; сети — тот же поток между машинами (см. день 2)
- sudo держит окно доверия ~15 минут — следующий sudo его не спрашивает (см. день 4)
