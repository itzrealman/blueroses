# Blue Roses

Лаунчер ботов для GTA5RP. Десктопное приложение на C# WPF с сервером управления.

## Возможности

- 9 автоматизированных ботов (GymBot, CookingBot, CowBot, StroikaBot, DemorganBot, PortBot, PochtalyotBot, AntiAfkBot, ShahtaBot)
- Система лицензий с подписками и пробным периодом
- Автообновление клиента через GitHub Releases
- Горячая клавиша F5 для запуска/остановки ботов
- Тёмная и светлая тема
- Звуковые эффекты и всплывающие уведомления
- Статистика работы ботов
- Админ-панель для управления лицензиями и версиями

## Структура

| Репозиторий | Описание |
|---|---|
| [blueroses](https://github.com/itzrealman/blueroses) | Основной репозиторий (этот) |
| [blueroses_bots](https://github.com/itzrealman/blueroses_bots) | Клиентская часть (C# WPF) |
| [blueroses_server](https://github.com/itzrealman/blueroses_server) | Серверная часть (Node.js) |

## Сервер

Сервер развернут на Railway: `https://bluerosesserver-production.up.railway.app`

### Эндпоинты

| Метод | Путь | Описание |
|---|---|---|
| GET | `/api/status` | Статус сервера и версии |
| POST | `/api/validate` | Валидация лицензии |
| GET | `/api/health` | Health check |
| GET | `/api/update/download` | Скачать последнее обновление |
| POST | `/api/admin/version` | Управление версией (требует admin key) |
| POST | `/api/admin/upload` | Загрузить ZIP обновления |
| POST | `/api/admin/unbind` | Отвязать HWID от лицензии |
| GET | `/admin` | Админ-панель |
| GET | `/check` | Проверка статуса лицензии |

### Переменные окружения

| Переменная | Описание |
|---|---|
| `ADMIN_KEY` | Ключ доступа к админ-панели |
| `CURRENT_VERSION` | Текущая версия клиента |
| `MIN_VERSION` | Минимально допустимая версия |
| `LATEST_VERSION` | Последняя доступная версия |
| `DOWNLOAD_URL` | URL для скачивания обновления |
| `MAINTENANCE_MODE` | Режим техработ (`true`/`false`) |

## Сборка клиента

```bash
dotnet build BotLauncher.csproj
```

Требуется .NET 10 SDK.

## Контакты

- Telegram: [@id44004](https://t.me/id44004)
- Канал: [@gta5rp_blueroses](https://t.me/gta5rp_blueroses)
