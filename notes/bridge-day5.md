# Мостик дня 4 → дня 5: десять команд недели
1. systemctl status ssh — жива ли служба (active/failed)
2. journalctl -u ssh --since "24 hours ago" — журнал службы по окну
3. journalctl -u ssh | grep "Failed password" | sort | uniq -c — считалка попыток входа
4. id; who — моя карточка и текущие входы
5. getent passwd | tail -3 — хвост табельной
6. sudo cat /etc/shadow | grep '^sec-student' — хеш пароля ($y$)
7. passwd -S sec-student — сроки пароля
8. ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" — пара ключей
9. ssh-copy-id -i ~/.ssh/id_ed25519.pub sec-student@localhost — регистрация пропуска
10. sudo sshd -T | grep -i permitrootlogin — факт действующей конфигурации
