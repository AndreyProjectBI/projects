journalctl -u ssh --since "30 minutes ago" --no-pager | grep "Failed password" | grep -o '[0-9]\\+\\.[0-9]\\+\\.[0-9]\\+\\.[0-9]\\+' | sort | uniq -c | sort -rn

journalctl -u ssh --since "10 minutes ago" --no-pager | grep -A 2 -B 2 "Accepted"

Сводка опций части D:

Команда	Опция	Что делает
journalctl	--since "10 minutes ago"	окно времени под ваши попытки
grep	-c	счёт строк с совпадением (вторник)
grep	-o	счёт самих совпадений — различие, которое вам уже знакомо
grep	-o '[0-9]\+…'	вытащить адреса регулярным выражением
sort + uniq -c + sort -rn	—	топ повторов, от большего к меньшему


