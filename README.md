# Bài tập 2: Quản lý dữ liệu (Volumes) và Dependency giữa các container

## 1. Giải thích cơ chế Healthcheck và `service_healthy`
- **Vấn đề mặc định:** Thuộc tính `depends_on` thông thường chỉ đợi tiến trình container được khởi tạo (`running`), không kiểm tra dịch vụ bên trong đã sẵn sàng nhận kết nối hay chưa, dẫn đến việc `backend` khởi động quá sớm và bị crash.
- **Cơ chế Healthcheck:**
  - **PostgreSQL:** Sử dụng lệnh `pg_isready -U admin -d storex_db` kiểm tra định kỳ mỗi `5s` (`interval`), tối đa `5` lần (`retries`). Khi database sẵn sàng nhận kết nối, Docker đánh dấu container ở trạng thái `healthy`.
  - **Redis:** Sử dụng lệnh `redis-cli ping` kiểm tra mỗi `5s`. Khi Redis phản hồi `PONG`, container được đánh dấu `healthy`.
- **Điều kiện khởi động (`condition: service_healthy`):** Buộc container `backend` phải chờ cho đến khi cả `postgres` và `redis` đều đạt trạng thái `healthy` thì mới bắt đầu khởi chạy.

## 2. Cơ chế lưu trữ bền vững (Volumes)
- Khai báo named volume `postgres_data` và mount vào thư mục `/var/lib/postgresql/data` của container `postgres`.
- Dữ liệu được lưu trữ độc lập trên máy chủ (host), đảm bảo toàn vẹn dữ liệu kể cả khi chạy `docker-compose down` để xóa container.
