
# 💧 Water Pollution Monitoring API

API для мониторинга параметров качества воды, включая физико-химические и микробиологические показатели. Поддерживает запросы по геолокации, глубине и дате/времени.

---

## 📌 Эндпоинты

### `POST /water-quality`

Добавление замеров качества воды.

#### Пример запроса

```json
{
  "location": {
    "latitude": 55.751244,
    "longitude": 37.618423
  },
  "sampling_datetime": "2025-07-22T14:30:00Z",
  "depth_meters": 2.5,
  "water_body_type": "река",
  "parameters": {
    "pH": 7.2,
    "temperature_celsius": 18.5,
    "dissolved_oxygen_mg_per_l": 6.3,
    "bod_mg_per_l": 3.2,
    "cod_mg_per_l": 15.4,
    "turbidity_ntu": 4.1,
    "tss_mg_per_l": 12.7,
    "tds_mg_per_l": 330,
    "nitrate_mg_per_l": 2.1,
    "phosphate_mg_per_l": 0.5,
    "ammonia_mg_per_l": 0.08,
    "heavy_metals": {
      "lead_ug_per_l": 5,
      "mercury_ug_per_l": 0.4,
      "cadmium_ug_per_l": 0.2
    },
    "oil_products_mg_per_l": 0.01,
    "e_coli_per_100ml": 150,
    "pesticides_ug_per_l": 0.03
  }
}
```

#### Ответ:
```json
{
  "status": "success"
}
```

---

## 🧪 Поддерживаемые параметры (`current`)

Список параметров, которые можно указать в запросе через `?current=`:

- `pH`
- `temperature_celsius`
- `dissolved_oxygen_mg_per_l`
- `bod_mg_per_l`
- `cod_mg_per_l`
- `turbidity_ntu`
- `tss_mg_per_l`
- `tds_mg_per_l`
- `nitrate_mg_per_l`
- `phosphate_mg_per_l`
- `ammonia_mg_per_l`
- `heavy_metals.lead_ug_per_l`
- `heavy_metals.mercury_ug_per_l`
- `heavy_metals.cadmium_ug_per_l`
- `oil_products_mg_per_l`
- `e_coli_per_100ml`
- `pesticides_ug_per_l`

---

## 🌍 Географические параметры

- `latitude` и `longitude` — координаты точки отбора
- `depth_meters` — глубина замера
- `sampling_datetime` — дата и время отбора пробы
- `water_body_type` — тип водоёма: "река", "озеро", "сточные воды" и т.п.

---

## 📎 Примеры использования

```bash
curl -X POST "https://api.example.com/water-quality" \
  -H "Content-Type: application/json" \
  -d @sample.json
```

---

## 🧾 Лицензия

MIT © 2025