# CLI

Повседневные штуки в терминале, чтобы не лезть каждый раз в мануалы.

pwd
ls -la
cat file
file target — смотрю реальный тип файла, а не верю расширению

find / -name "*.conf" 2>/dev/null
grep -rn "token" /etc 2>/dev/null

systemctl status <unit>
systemctl restart <unit>

chmod / chown — слежу за правами, особенно когда что-то не запускается или не читается из-за доступа.
