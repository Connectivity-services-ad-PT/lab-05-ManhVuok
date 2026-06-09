# Postman Collections

Collection cho Lab 05: [`FIT4110_lab05_iot_compose.postman_collection.json`](FIT4110_lab05_iot_compose.postman_collection.json).

Collection này kiểm thử IoT Ingestion API khi chạy trong stack Docker Compose:

- `GET /health` → 200
- `POST /readings` thiếu token → 401
- `POST /readings` hợp lệ → 201 (lưu `reading_id`)
- `POST /readings` nhiệt độ biên 80 → 201 + header `X-Warning: high-temperature`
- `POST /readings` value ngoài khoảng → 422
- `GET /readings/latest` → 200
- `GET /readings/{id}` → 200
- `GET /readings/{id}` không tồn tại → 404

Dùng environment [`../environments/FIT4110_lab05_local.postman_environment.json`](../environments/FIT4110_lab05_local.postman_environment.json)
(`baseUrl=http://localhost:8000`, `authToken=local-dev-token`).

Chạy bằng Newman (sinh report ra `reports/`):

```bash
npm run test:compose
```
