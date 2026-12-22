systemctl list-units --type=service --state=running
Ожидаемый результат: список из двадцати–тридцати строк вида systemd-journald.service loaded active running Journal Service
 — в реальном выводе колонок больше (load, active, sub-state, описание); вы видите «список дежурных»: journald ведёт тетрадь,
 cron ходит по расписанию, ssh (или sshd) дежурит у двери.
 Если ssh в списке нет — вернитесь к занятию 1, часть C: OpenSSH ставился галочкой при установке.
