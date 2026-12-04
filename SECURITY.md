# Security policy

## Supported versions

Security reports are evaluated against the current default branch. No backport schedule is published for older releases; use the latest compatible release and verify the installed package version.

## Report a vulnerability

Report suspected vulnerabilities privately to [security@localzet.com](mailto:security@localzet.com). Do not publish exploit details in an issue, discussion, or pull request. Include the affected `triangle/engine-http` version, PHP and Localzet Server versions, runtime backend, impact, and a minimal reproduction using synthetic data. Do not send credentials, customer data, or production traffic.

Reports are investigated as availability permits. No response-time or remediation SLA is published. Coordinate public disclosure after a fix or mitigation is available.

## Deployment boundary

The package does not configure every application’s network boundary. Operators remain responsible for TLS, trusted proxy configuration, request size and timeout limits, route authorization, and safe error responses.

---

# Политика безопасности

## Поддерживаемые версии

Сообщения о безопасности рассматриваются для текущей основной ветки. График переноса исправлений на старые версии не опубликован; используйте совместимый актуальный релиз и проверьте установленную версию пакета.

## Сообщить об уязвимости

Отправьте сообщение конфиденциально на [security@localzet.com](mailto:security@localzet.com). Не публикуйте детали эксплуатации в issue, обсуждении или pull request. Укажите версию `triangle/engine-http`, PHP и Localzet Server, runtime backend, влияние проблемы и минимальное воспроизведение на синтетических данных. Не отправляйте учётные данные, данные клиентов или production-трафик.

Сообщения рассматриваются по мере доступности команды; сроки ответа и исправления не обещаются. Согласуйте публичное раскрытие после появления исправления или меры снижения риска.

## Граница ответственности при эксплуатации

Пакет не настраивает сетевые границы каждого приложения. Оператор отвечает за TLS, доверенные прокси, ограничения размера запросов и времени ожидания, авторизацию маршрутов и безопасные сообщения об ошибках.
