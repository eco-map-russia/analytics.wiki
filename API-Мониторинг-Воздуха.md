
# 🌫️ Air Pollution Monitoring API

API для мониторинга параметров загрязнения воздуха, включая концентрации частиц, газов, индекс качества воздуха (AQI), пыльцу и прочее. Поддерживает прогноз и текущие условия по координатам.

---
[Спецификация AIR API (Gist)] (https://gist.github.com/Foskrosk/78d6ac3452fc5a827d1f7dd6d65eca20)
## 📌 Эндпоинты

### `GET /v1/air-quality`

Получение прогноза и текущих данных о загрязнении воздуха по координатам.

#### Пример запроса

```http
GET /v1/air-quality?latitude=55.75&longitude=37.61&current=pm10,ozone
```

#### Пример ответа

```json
{
  "latitude": 55.75,
  "longitude": 37.61,
  "generationtime_ms": 0.294,
  "current": {
    "time": "2025-07-22T14:00",
    "pm10": 21.3,
    "ozone": 94.8
  }
}
```

---

## 🌬️ Поддерживаемые параметры (`current`, `hourly`)

Список загрязнителей воздуха, доступных в ответе:

- `pm10`
- `pm2_5`
- `carbon_monoxide`
- `nitrogen_dioxide`
- `sulphur_dioxide`
- `ozone`
- `carbon_dioxide`
- `ammonia`
- `aerosol_optical_depth`
- `methane`
- `dust`

---

## 🌍 Географические параметры

- `latitude` и `longitude` — координаты точки наблюдения
- `timezone` — часовой пояс (например, `Europe/Berlin`, `auto`)
- `timeformat` — формат времени: `iso8601` или `unixtime`
- `past_days` и `forecast_days` — число дней в прошлом/будущем
- `start_date`, `end_date`, `start_hour`, `end_hour` — временные интервалы

---

## 🧾 Дополнительно

- `domains`: выбор между `auto`, `cams_global`, `cams_europe`
- `cell_selection`: `nearest`, `land`, `sea`
- `apikey`: ключ для доступа к API

---

## 🧪 Пример использования

```bash
curl -X GET "https://api.example.com/v1/air-quality?latitude=55.75&longitude=37.61&current=ozone,pm10"
```

---

## 🧾 Лицензия

MIT © 2025
