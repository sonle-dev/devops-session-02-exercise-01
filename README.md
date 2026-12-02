# Bài Tập 1: Khởi tạo môi trường phát triển cơ bản với Docker Compose

* **Dự án:** StoreX (Backend Spring Boot + Database PostgreSQL)
* **Học viên:** sonledev

---

## 1. Xác định và giải thích nguyên nhân lỗi `Connection refused`

Trong file `docker-compose.yml` ban đầu, service `backend` cấu hình:
```yaml
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/storex
```

### Nguyên nhân theo cơ chế mạng của Docker Compose:
1. **Cách ly Network Namespace giữa các container:** Khi chạy `docker compose up`, mỗi service (`backend` và `postgres`) được khởi chạy trong một container riêng biệt với network namespace riêng và địa chỉ loopback (`localhost` / `127.0.0.1`) riêng.
2. **Gọi nhầm `localhost`:** Khi code Spring Boot trong container `backend` gọi tới `localhost:5432`, hệ thống sẽ tìm dịch vụ đang lắng nghe trên cổng `5432` **bên trong chính container `backend`**. Container `backend` chỉ chạy ứng dụng Spring Boot ở cổng `8080`, không có PostgreSQL nào chạy ở cổng `5432`, dẫn đến lỗi `Connection refused`.
3. **Cơ chế phân giải tên miền nội bộ (Docker DNS):** Mặc định, Docker Compose tự động tạo một mạng bridge chung cho tất cả service trong cùng file `docker-compose.yml` kèm theo một máy chủ DNS nội bộ. Các container trong cùng mạng này giao tiếp với nhau bằng **tên service** (ví dụ `postgres`), không dùng `localhost`.

---

## 2. Nội dung đã chỉnh sửa trong `docker-compose.yml`

1. **Sửa địa chỉ kết nối Database:** Đổi host từ `localhost` sang tên service `postgres`:
   ```yaml
   SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/storex
   ```
2. **Chuẩn hóa định dạng YAML:** Sửa lỗi trộn ký tự Tab và khoảng trắng thụt đầu dòng trong file gốc.
3. **Đảm bảo thứ tự khởi động (`depends_on` + `healthcheck`):** Thêm `healthcheck` (`pg_isready`) cho `postgres` và `depends_on: condition: service_healthy` cùng `restart: on-failure` cho `backend` để tránh trường hợp `backend` kết nối trước khi PostgreSQL khởi tạo xong.

---

## 3. Lệnh chạy và kiểm tra log kết nối

```bash
# Kiểm tra cú pháp file cấu hình
docker compose config

# Khởi chạy các container ở chế độ nền
docker compose up -d

# Kiểm tra trạng thái các container
docker compose ps

# Theo dõi log kết nối giữa Backend và PostgreSQL
docker compose logs -f
```
