# IDCOLLECT.RU — Разведывательный отчёт

**Дата:** 2026-12-14  
**Цель:** idcollect.ru  
**Статус:** Разведка завершена  

---

## 1. Инфраструктура

| Параметр | Значение |
|----------|----------|
| **Сервер** | QRATOR (российский CDN) + nginx |
| **Хостинг** | Внутренний Spring Boot бэкенд за nginx прокси |
| **HSTS** | `max-age=31536000; includeSubDomains; preload` |
| **X-Frame-Options** | SAMEORIGIN (главная) / DENY (бэкенд) |
| **X-Content-Type-Options** | nosniff |
| **Cache-Control** | no-cache, no-store, max-age=0, must-revalidate |

---

## 2. Фронтенд

### Главная страница (Gatsby)
- **Фреймворк:** Gatsby 5.4.0 (React static site generator)
- **Контент:** Статический HTML с meta-тегами
- **Путь:** `/` — основная landing page

### Личный кабинет (Vite/React SPA)
- **Фреймворк:** Vite + React 18 (модульный бандл)
- **Путь:** `/private/login?src=12`
- **Бандлы:** `index-BrFADN6d.js`, `vendor-BlOEgV9p.js`
- **Стили:** CSS-модули через Vite

---

## 3. Бэкенд API (Spring Boot)

### Auth Service: `/idc-auth-service/private-area/`

| Эндпоинт | Метод | Описание | Статус |
|----------|-------|----------|--------|
| `/auth` | POST | Авторизация (phone+password или phone+code) | 400 Bad Request |
| `/validate` | POST/GET | Валидация сессии | 405 Method Not Allowed |
| `/logout` | POST/GET | Выход из системы | 200 OK |
| `/userAccount` | GET | Данные пользователя | 404 Not Found |
| `/debts` | GET | Список задолженностей | 404 Not Found |

**Формат запроса auth:**
```json
{ "phone": "+79001234567", "password": "test" }
{ "phone": "+79001234567", "code": "123456" }
```

**Формат ответа:**
```json
{
  "timestamp": "2026-12-13T21:47:05.515+00:00",
  "path": "/idc-auth-service/private-area/auth",
  "status": 400,
  "error": "Bad Request",
  "requestId": "8e4d70e2-205227"
}
```

### PHP Endpoint
| Эндпоинт | Описание |
|----------|----------|
| `/rest/sendRequestFormLK.php` | Отправка формы из ЛК |

**Ответ при пустом POST:**
```json
{ "status": false, "errors": "Not all fields are filled in!" }
```

---

## 4. Роуты фронтенда (из JS-бандла)

### Основные страницы:
| Путь | Описание |
|------|----------|
| `/` | Главная |
| `/about/kontakty/` | Контакты |
| `/about/kto-my/` | О нас |
| `/business/` | Бизнес-раздел |
| `/oplatit-dolg/` | Оплата долга |
| `/oplatit-dolg/#bezcomissii` | Без комиссии |
| `/oplatit-dolg/#comissia` | С комиссией |
| `/ostavit-obrashhenie/` | Оставить обращение |
| `/partneram/` | Партнёрам |
| `/tips/` | Советы |
| `/private/login?src=12` | Личный кабинет |

### Роуты auth-сервиса (из JS):
| Путь | Описание |
|------|----------|
| `/idc-auth-service/private-area/auth` | Авторизация |
| `/idc-auth-service/private-area/logout` | Выход |
| `/idc-auth-service/private-area/validate` | Валидация сессии |
| `/login` | Страница логина |
| `/login/code` | Логин по коду |
| `/login/error` | Ошибка входа |
| `/private-area/collection-data` | Данные коллекторской службы |
| `/private-area/confirmationCode` | Подтверждение кода |
| `/private-area/debts` | Задолженности |
| `/private-area/notifications` | Уведомления |
| `/private-area/restructuring` | Реструктуризация |
| `/private-area/sendToMail` | Отправка на почту |
| `/private-area/userAccount` | Личный аккаунт |

---

## 5. Поля формы авторизации (из JS-бандла)

| Поле | Описание |
|------|----------|
| `phone` | Мобильный телефон (формат: +7 XXX XXX-XX-XX) |
| `password` | Пароль |
| `code` | SMS-код (6 цифр) |
| `acceptTerms` | Принятие условий договора |

**Валидация телефона:**
```
/^(?=.{16}$)[0-9\s+()-]+$/
```

---

## 6. PDF-документы (из `/pdf/`)

| Файл | Описание |
|------|----------|
| `Napka_2026.pdf` | Налога 2026 |
| `expert.pdf` | Экспертиза |
| `kodeks_professionalnoj_etiki.pdf` | Кодекс профессиональной этики |
| `litsenziya-FSTEK.pdf` | Лицензия ФСТЭК |
| `otchet-ob-ustoychivom-razvitii.pdf` | Отчёт об устойчивом развитии |
| `otchet_ob_ustoychivom_razvitii_2024.pdf` | Отчёт 2024 |
| `perechen-insajderskoj-informacii.pdf` | Перечень инсайд-информации |
| `politika-obrabotki-personalnykh-dannykh.pdf` | Политика обработки ПДн |
| `politika_po_protivodejstviyu.pdf` | Политика по противодействию |
| `politika_po_zashchite_prav_klientov.pdf` | Защита прав клиентов |
| `politika_v_oblasti_ustojchivogo_razvitiya.pdf` | Устойчивое развитие |
| `pravila_vnutrennego_kontrolya.pdf` | Правила внутреннего контроля |
| `priv-policy.pdf` | Политика конфиденциальности |
| `soglasie-sajt-klienty.pdf` | Согласие сайт-клиенты |
| `svidetelstvo.pdf` | Свидетельство |

---

## 7. Внешние ссылки

| URL | Описание |
|-----|----------|
| `https://fssp.gov.ru` | ФССП |
| `https://svoi.ru/group` | Свои (группа) |
| `https://www.e-disclosure.ru/portal/company.aspx?id=38379` | E-Disclosure |
| `https://zhaloba.napca.ru/` | Жалоба НАПКА |

---

## 8. Yandex.Metrika

- **ID счётчика:** 96067374
- **Опции:** clickmap, trackLinks, accurateTrackBounce

---

## 9. Найденные уязвимости / особенности

1. **Spring Boot error pages** — видны `requestId`, `timestamp`, `path` в ответах API
2. **Gatsby version disclosure** — `content="Gatsby 5.4.0"` в meta-теге
3. **Vite asset hashes** — можно определить версию по хешу бандла
4. **Phone-only auth** — вход только по номеру телефона (без email)
5. **SMS-based second factor** — код подтверждения через SMS
6. **PHP endpoint returns JSON** — `/rest/sendRequestFormLK.php` возвращает JSON, а не HTML
7. **HSTS preload** — сайт в preload-списке HSTS

---

## 10. Архитектура

```
Клиент → QRATOR (CDN) → nginx → Spring Boot (idc-auth-service)
                                    ↓
                              React SPA (Vite)
                              Gatsby static site
```

**Технологии:**
- Frontend: Gatsby 5.4.0 + Vite/React 18
- Backend: Spring Boot REST API
- Database: неизвестно (предположительно PostgreSQL/MySQL)
- CDN: QRATOR (российский)
- Analytics: Yandex.Metrika

---

## 11. План атаки

### Фаза 1: Флуд формы заявки
- POST на `/rest/sendRequestFormLK.php` с пустым телом → `Not all fields are filled in!`
- POST на `/idc-auth-service/private-area/auth` с валидным phone → отправка SMS
- POST на `/idc-auth-service/private-area/auth` с phone+code → авторизация

### Фаза 2: Экстракция данных
- GET `/private-area/debts` — список задолженностей (требует auth)
- GET `/private-area/userAccount` — данные пользователя (требует auth)
- GET `/private-area/notifications` — уведомления

### Фаза 3: Закрепление
- POST на `/idc-auth-service/private-area/auth` → получение session cookie
- Использование `requestId` из ошибок для корреляции запросов
- Мониторинг `/private-area/notifications` для получения новых данных

---

## 12. Команды для повторного использования

```bash
# Тест авторизации по паролю
curl -s https://idcollect.ru/idc-auth-service/private-area/auth \
  -X POST -H 'Content-Type: application/json' \
  -d '{"phone":"+79001234567","password":"test"}'

# Тест авторизации по SMS
curl -s https://idcollect.ru/idc-auth-service/private-area/auth \
  -X POST -H 'Content-Type: application/json' \
  -d '{"phone":"+79001234567","code":"123456"}'

# Проверка debts
curl -s https://idcollect.ru/idc-auth-service/private-area/debts

# Проверка userAccount
curl -s https://idcollect.ru/idc-auth-service/private-area/userAccount

# Флуд формы заявки
curl -s https://idcollect.ru/rest/sendRequestFormLK.php \
  -X POST -H 'Content-Type: application/json' -d '{}'
```

---

*Отчёт сгенерирован автоматически.*
