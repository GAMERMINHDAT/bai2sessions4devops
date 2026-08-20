# Giải thích cơ chế Healthcheck & Persistence trong Docker Compose

1. **PostgreSQL Healthcheck:**
    - Lệnh `pg_isready -U admin -d storex_db` được chạy định kỳ để kiểm tra PostgreSQL đã thực sự sẵn sàng nhận kết nối hay chưa.

2. **Redis Healthcheck:**
    - Lệnh `redis-cli ping` gửi tín hiệu PING tới Redis server. Khi trả về `PONG`, service được xác nhận đã sẵn sàng.

3. **Phụ thuộc Service (depends_on - service_healthy):**
    - `backend` áp dụng `condition: service_healthy` đối với cả `postgres` và `redis`, giúp container backend chỉ khởi động khi 2 service trên đạt trạng thái Healthy, tránh lỗi crash do kết nối sớm.

4. **Dữ liệu bền vững (Volumes):**
    - Mount named volume `postgres_data` vào `/var/lib/postgresql/data` giúp giữ lại dữ liệu PostgreSQL ngay cả khi chạy `docker compose down`.