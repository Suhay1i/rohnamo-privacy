# Политика конфиденциальности Rohnamo

**Дата вступления в силу:** 4 мая 2026 г.

## Введение

Rohnamo ("мы", "наше приложение") — это навигатор общественного транспорта для города Душанбе. Мы серьезно относимся к защите вашей конфиденциальности и стремимся быть прозрачными в отношении того, какие данные мы собираем и как их используем.

## Собираемые данные

### 1. Данные о местоположении

**Что собирается:**
- Приблизительное местоположение (ACCESS_COARSE_LOCATION)
- Точное местоположение (ACCESS_FINE_LOCATION)

**Как используется:**
- Отображение вашего текущего положения на карте
- Построение маршрутов от вашего местоположения до пункта назначения
- Поиск ближайших остановок и точек межгородского такси

**Важно:**
- Данные о местоположении обрабатываются **только локально** на вашем устройстве
- Мы **не передаем** координаты на внешние серверы
- Вы можете отказаться от предоставления доступа к местоположению — приложение продолжит работать, но без функции "Моё местоположение"

### 2. Аналитические данные

Мы используем Firebase Analytics для сбора анонимной статистики использования приложения.

**Что собирается:**
- События взаимодействия с приложением (просмотр маршрутов, поиск остановок, построение маршрутов)
- Время, проведенное на различных экранах
- Язык интерфейса
- Информация об ошибках приложения
- Версия приложения и операционной системы

**Что НЕ собирается:**
- Личная информация (имя, email, телефон)
- Точные координаты местоположения
- История перемещений
- Контакты или другие данные с устройства

**Как используется:**
- Улучшение работы приложения
- Исправление ошибок
- Понимание, какие функции наиболее востребованы
- Оптимизация пользовательского опыта

### 3. Локальные данные

**Что хранится на устройстве:**
- Избранные маршруты, остановки и сохраненные планы поездок
- Настройки приложения (язык, тема, масштаб интерфейса)
- Статус прохождения онбординга
- Данные о маршрутах и остановках общественного транспорта Душанбе

**Важно:**
- Все эти данные хранятся **только на вашем устройстве**
- Мы не имеем доступа к этим данным
- При удалении приложения все локальные данные удаляются

## Разрешения приложения

### Обязательные разрешения:
- **INTERNET** — для загрузки карт, поиска адресов через Nominatim, проверки обновлений приложения

### Опциональные разрешения:
- **ACCESS_COARSE_LOCATION / ACCESS_FINE_LOCATION** — для определения вашего местоположения на карте

## Передача данных третьим лицам

### Firebase Analytics (Google)
Мы используем Firebase Analytics для сбора анонимной статистики. Google может обрабатывать эти данные в соответствии со своей [Политикой конфиденциальности](https://policies.google.com/privacy).

### Nominatim (OpenStreetMap)
При использовании поиска адресов (если доступен интернет) запросы отправляются в сервис Nominatim. Подробнее: [OSMF Privacy Policy](https://wiki.osmfoundation.org/wiki/Privacy_Policy).

### Картографические данные
Приложение использует картографические тайлы OpenStreetMap и Mapbox. При загрузке карт ваш IP-адрес может быть виден провайдерам тайлов.

## Безопасность данных

- Приложение работает в режиме **offline-first** — большинство функций доступны без интернета
- Данные о местоположении не покидают ваше устройство
- Мы не создаем учетные записи и не требуем регистрации
- Мы не собираем персональные данные

## Права пользователей

Вы имеете право:
- Отключить аналитику, удалив и переустановив приложение (Firebase Analytics не имеет встроенного opt-out в приложении)
- Отозвать разрешение на доступ к местоположению в настройках Android
- Удалить все локальные данные, удалив приложение

## Изменения в политике конфиденциальности

Мы можем обновлять эту политику конфиденциальности. О существенных изменениях мы уведомим через обновление приложения с указанием новой даты вступления в силу.

## Контакты

Если у вас есть вопросы о политике конфиденциальности, свяжитесь с нами:

**Email:** suhaylitaj@gmail.com

---

## Privacy Policy (English)

**Effective Date:** May 4, 2026

## Introduction

Rohnamo ("we", "our app") is a public transport navigator for Dushanbe city. We take your privacy seriously and aim to be transparent about what data we collect and how we use it.

## Data We Collect

### 1. Location Data

**What is collected:**
- Approximate location (ACCESS_COARSE_LOCATION)
- Precise location (ACCESS_FINE_LOCATION)

**How it's used:**
- Display your current position on the map
- Build routes from your location to destination
- Find nearby stops and intercity taxi points

**Important:**
- Location data is processed **locally only** on your device
- We **do not transmit** coordinates to external servers
- You can deny location access — the app will continue to work without "My Location" feature

### 2. Analytics Data

We use Firebase Analytics to collect anonymous usage statistics.

**What is collected:**
- App interaction events (viewing routes, searching stops, planning routes)
- Time spent on different screens
- Interface language
- App error information
- App and OS version

**What is NOT collected:**
- Personal information (name, email, phone)
- Precise location coordinates
- Movement history
- Contacts or other device data

**How it's used:**
- Improve app performance
- Fix bugs
- Understand which features are most used
- Optimize user experience

### 3. Local Data

**What is stored on device:**
- Favorite routes, stops, and saved trip plans
- App settings (language, theme, UI scale)
- Onboarding completion status
- Dushanbe public transport routes and stops data

**Important:**
- All this data is stored **only on your device**
- We have no access to this data
- When you uninstall the app, all local data is deleted

## App Permissions

### Required permissions:
- **INTERNET** — for loading maps, address search via Nominatim, checking app updates

### Optional permissions:
- **ACCESS_COARSE_LOCATION / ACCESS_FINE_LOCATION** — to determine your location on the map

## Data Sharing with Third Parties

### Firebase Analytics (Google)
We use Firebase Analytics to collect anonymous statistics. Google may process this data according to their [Privacy Policy](https://policies.google.com/privacy).

### Nominatim (OpenStreetMap)
When using address search (if internet is available), requests are sent to Nominatim service. Details: [OSMF Privacy Policy](https://wiki.osmfoundation.org/wiki/Privacy_Policy).

### Map Data
The app uses OpenStreetMap and Mapbox map tiles. When loading maps, your IP address may be visible to tile providers.

## Data Security

- The app works in **offline-first** mode — most features are available without internet
- Location data does not leave your device
- We do not create accounts or require registration
- We do not collect personal data

## User Rights

You have the right to:
- Disable analytics by uninstalling and reinstalling the app (Firebase Analytics has no built-in opt-out in the app)
- Revoke location permission in Android settings
- Delete all local data by uninstalling the app

## Changes to Privacy Policy

We may update this privacy policy. We will notify about significant changes through an app update with a new effective date.

## Contact

If you have questions about this privacy policy, contact us:

**Email:** suhaylitaj@gmail.com
