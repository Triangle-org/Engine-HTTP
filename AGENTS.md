# Triangle Engine HTTP: инструкции для работы

## Область и контракты

`triangle/engine-http` связывает обработку HTTP-запросов Triangle с Localzet Server, Router и Middleware. Исходники находятся в `src/`, проверки — в `tests/`. Bootstrap приложения отвечает за конфигурацию, маршруты и запуск listener. Сохраняй совместимость HTTP request/response и middleware flow.

Composer задаёт PHP `^8.1`, `ext-curl`, Engine `^9.0`, Router `^2` и Middleware `^2`; пакет конфликтует с `triangle/engine-ws`. README описывает линию 3.x для Server 7.1+ и отличие от 2.x; сверяй ограничения манифеста и реализации при изменении совместимости.

## Проверки

```sh
composer test
```

Команда запускает `tests/Server7ResponseCompatibilityTest.php` и `tests/Server7HttpLoopbackTest.php`. CI также валидирует Composer, проверяет синтаксис PHP вне `vendor/` и запускает `composer audit --abandoned=report`; матрица PHP — 8.1–8.5.

Loopback тест подтверждает локальный путь запроса в тестовой среде, но не поведение production listener, конфигурации приложения или внешних клиентов.
