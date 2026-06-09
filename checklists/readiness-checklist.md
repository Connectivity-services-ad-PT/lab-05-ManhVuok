# Readiness Checklist – Lab 05

Đây là danh sách kiểm tra (checklist) để đảm bảo stack Docker Compose của bạn đã sẵn sàng trước khi gửi bài. Hãy tick vào mỗi mục sau khi hoàn thành.

- [x] **Database ready:** container DB đã chạy và phản hồi `pg_isready`. Kiểm tra bằng `docker exec -it fit4110-db-lab05 pg_isready -U $POSTGRES_USER`.
- [x] **AI service ready:** container AI service trả về `200` cho endpoint `/health` và `/predict` hoạt động.
- [x] **API ready:** container API trả `200` cho `/health` và có thể tạo/lấy readings khi token hợp lệ.
- [x] **Environment variables:** `.env` đã được thiết lập đúng (APP_PORT, POSTGRES_USER, AUTH_TOKEN,…). Không sử dụng secret thật; lưu secret vào `.env` cục bộ, commit `.env.example`.
- [x] **Network & Ports:** mạng `team-internal` hoạt động; API gọi được AI bằng hostname `ai-service`; ports 8000 (API), 9000 (AI) và 5432 (DB) được map đúng.
- [ ] **Image tags:** đã build image với tag `v0.1.0-team-iot` (`fit4110/iot-ingestion:v0.1.0-team-iot`). Còn lại: `docker push` lên registry (ghcr.io hoặc Docker Hub) — cần đăng nhập registry bằng credential của nhóm.

Ghi chú thêm những vấn đề gặp phải hoặc điều chỉnh tại đây:

```
- Stack đã build & chạy được: db → ai-service → api (Compose depends_on + healthcheck), cả 3 container "healthy".
- Newman test trên stack Compose: 8 request / 19 assertion PASS, 0 fail.
  Report: reports/newman-lab05-compose.xml và reports/newman-lab05-compose.html.
  Evidence health: reports/evidence-health.md.
- Sửa lỗi template để stack chạy được:
  * ai-service (image python:3.11-slim) thiếu fastapi/uvicorn/pydantic -> cài qua command khi khởi động;
    healthcheck đổi từ `requests` sang `urllib` (không cần cài thêm).
  * api healthcheck trong compose dùng `curl` (không có trong image slim) -> đổi sang `urllib`.
  * src/iot_app/main.py dùng `starlette.status.HTTP_STATUS_CODES` (không tồn tại) khiến mọi lỗi 401/404
    trả về 500 -> thay bằng helper `http_reason()` dựa trên `http.HTTPStatus`.
  * Map thêm port 9000 (AI) và 5432 (DB) ra host để chạy đúng lệnh kiểm tra trong README.
- Image push lên registry: chưa thực hiện vì cần credential registry của nhóm.
```
