# LunGram · iOS 0.1
Независимый клиент на исходниках Telegram-iOS, не официальный Telegram. Не макет: checkout официального Telegram-iOS закреплён на SHA `4334a025cfdfcbf10ed5d98d5f07914797e7c19f` (13.5, Xcode 27.1, macOS 27, Bazel 9.2.0) и накладывается небольшим проверяемым патчем.

В этой ревизии:
- Свое имя **LunGram**, bundle ID `ru.lunder.lungram`, URL scheme `lungram`, уникальная иконка с двумя чат-волнами. Установка рядом с обычным Telegram требует собственных корректных Apple provisioning profiles.
- Нативное приложение, существующий MTProto, чат, голос и видеозвонки, механизмы Liquid Glass и темы из upstream не заменены и не отключены. Реальное качество/доступность этих функций в нашей сборке ещё не проверено. В upstream минимальная iOS — 15.0; оформление зависит от версии ОС.
- Новый быстрый пункт **Прокси** в меню долгого нажатия иконки после входа. Открывает штатный контроллер настроек Telegram (без замены протокола и без активации прокси). Пользователь самостоятельно задаёт MTProto/SOCKS5, сервер, параметры; клиент не добавляет неизвестный сервер. При нескольких аккаунтах пункт занимает слот «Новое сообщение», при одном — слот выбора значка. Обычная кнопка создания сообщения и настройки значков в самом приложении сохранены. Схема вызова не обходит блокировку приложения.
- Звонки, прокси для звонков, стандартные настройки, Premium/Stars/реклама, приватность, статусы и таймеры сохраняют поведение исходника. Не обещаем, что любой прокси обеспечит звонки или доступ в РФ.
- Android отдельно позже: пока только iOS.

## Проверка и сборка
Linux: `python3 -m unittest discover -s tests -v`. Для подготовки: `python3 scripts/prepare.py` (загрузит исходники и закреплённые подмодули, проверит SHA и версии; не сотрёт существующие изменения). Используйте отдельную рабочую папку. Скрипт отказывается работать с грязным checkout. На Mac — точный Xcode 27.1, macOS 27; никаких override версии. GitHub runner `xcode-27` GA и по официальному списку от 16 декабря включает Xcode 27.1: https://github.com/actions/runner-images/blob/main/images/macos/xcode-27-arm64-Readme.md.

GitHub Actions — только ручной запуск. `preflight` по умолчанию тестирует overlay, не запускает Mac. `simulator-project` генерирует настоящий Xcode проект, не обещает готовый симуляторный бинарник; `signed-ipa` вызывает upstream Make.py для release_arm64 и выдаёт IPA при успешной сборке. Перед режимом Mac проверяются секреты и явная отметка разрешения вычислений. Private GitHub Actions macOS могут расходовать платную квоту и значительное место/время; при нулевом бюджете не запускайте до проверки лимита и отключения платных расходов.

**Секреты только в GitHub Settings → Secrets and variables → Actions**, не в чат и не в код:
- `LUNGRAM_API_ID`, `LUNGRAM_API_HASH`: собственная регистрация https://my.telegram.org/apps. API hash используется самим официальным native build-конфигом; хеш неизбежно в клиентском приложении, поэтому не публикуйте приватные артефакты без понимания этого. Чужие/шаблонные ID не используются.
- `LUNGRAM_TEAM_ID`: собственная команда Apple, 10 символов.
- Для IPA: `LUNGRAM_CERT_P12_BASE64`, `LUNGRAM_CERT_PASSWORD`, `LUNGRAM_PROFILES_ZIP_BASE64` (ZIP только с настоящими flat .mobileprovision). Профили должны соответствовать ru.lunder.lungram и его extension IDs (.Share, .NotificationContent, .NotificationService, .SiriIntents, .Widget, .BroadcastUpload; .WidgetRuntime опционален). Нужны entitlements согласно источнику и поддержка Push Notifications. Срок и identifiers проверяются до сборки. Watch app не добавляется.
- Если Apple даёт только бесплатное Xcode-managed development signing, возможности push/app groups/extension/device may be limited: не гарантируем installable IPA. Не использовать чужие provisioning или сертификаты.

Проверка upstream: README https://github.com/TelegramMessenger/Telegram-iOS/blob/4334a025cfdfcbf10ed5d98d5f07914797e7c19f/README.md. Официальный API и правила: https://core.telegram.org/api/obtaining_api_id, https://core.telegram.org/api/terms, https://core.telegram.org/mtproto/security_guidelines.
Telegram-iOS лицензирован GNU GPL v2 или позднее: https://telegram.org/apps. Изменения этого overlay предоставляются на тех же условиях, см. COPYING; лицензии зависимостей upstream остаются. При распространении бинарника обеспечьте полный соответствующий исходный код и выполнение требований GPL и условия Telegram API (официальный README просит публиковать свои изменения). Пока репозиторий приватный для разработки; не публиковать IPA без проверки этих требований.

Статус проверки: фактический upstream commit был скачан, патч проверен `git apply --check` на точной ревизии; тесты Python проверены. Xcode и iPhone в текущей Linux среде недоступны, запуск, Apple signing, rendering нового Icon Composer icon, звонки и авторизация не тестировались. Это исходная интеграция, не готовая IPA.

### Почему нет unsigned-ipa режима
На закреплённой версии Make.py опция `--disableProvisioningProfiles` доступна только при `generateProject`; upstream прямо предупреждает, что сборка на устройство в таком режиме не пройдёт. Команда `build --configuration=release_arm64` не предлагает соответствующего переключателя. Исторический upstream CI, называющий артефакт unsigned, использует свой каталог `fake-codesigning`, сертификаты и конфигурацию официального приложения. Мы не переиспользуем их или чужие entitlements. До подтверждения настоящего режима неподписанной device ARM64 сборки на Mac остаётся собственная Apple-подпись для IPA либо генерация проекта для симулятора.
