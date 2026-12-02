# Bài làm DevOps – ShopLite

Họ tên:Phạm Quốc Lộc
Mã sinh viên:PTIT-HN-097
Lớp:HN-KS24-CNTT4
Repository: https://github.com/Tamisimi/Tamisimi-HN-KS24-CNTT4_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` thoát ngay khi khởi động (`docker compose -f junior/docker-compose.yml logs db` báo `POSTGRES_PASSWORD` trống / chưa được đặt) | `junior/.env.example` chỉ khai báo biến `DB_PASSWORD`, nhưng `junior/docker-compose.yml` ở dịch vụ `db` lại dùng `${POSTGRES_PASSWORD}` | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` trong `junior/docker-compose.yml` để đọc đúng biến từ `junior/.env` | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` |
| 2 | Container `app` lỗi kết nối PostgreSQL (`UnknownHostException: postgres` trong `docker compose -f junior/docker-compose.yml logs app`) | Trong `junior/docker-compose.yml`, dịch vụ CSDL tên là `db` nhưng biến môi trường `DB_HOST` của `app` lại đặt là `postgres` | Đổi `DB_HOST: db` trong phần `environment` của dịch vụ `app` | `docker compose -f junior/docker-compose.yml logs app` và `curl http://localhost:8080/actuator/health` |
| 3 | Container `proxy` crash ngay khi khởi động (`logs proxy` báo `"server" directive is not allowed here in /etc/nginx/nginx.conf:1`) | `junior/docker-compose.yml` mount `./nginx/default.conf` vào `/etc/nginx/nginx.conf`, trong khi file `default.conf` chỉ chứa block `server {}` dành cho thư mục `conf.d` | Đổi đường dẫn mount trong `proxy` thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps proxy` và `docker compose -f junior/docker-compose.yml logs proxy` |
| 4 | `proxy` trả lỗi `502` / crash với thông báo `host not found in upstream "shop-app"` trong `logs proxy` | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;`, không khớp với tên dịch vụ `app` trong `docker-compose.yml` | Sửa `proxy_pass http://app:8080;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8080/api/products` (trả mã 200) |
| 5 | Lần chạy đầu trên volume trống, `app` khởi động trước khi `db` sẵn sàng nên lỗi kết nối CSDL; thiếu trạng thái `healthy` | `depends_on` của `app` chỉ dùng dạng danh sách `- db` (chỉ chờ container chạy, chưa chờ Postgres sẵn sàng) và chưa có `healthcheck` cho `db`, `app` | Thêm `healthcheck` cho `db` (`pg_isready -U shoplite -d shoplite`) và `app` (kiểm tra `/actuator/health` trả `UP`); cấu hình `app` `depends_on: db: condition: service_healthy` và `proxy` `depends_on: app: condition: service_healthy` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` (cả `db` và `app` đều `healthy`) |
| 6 | Nâng cao (4.3.4 a, b): thiếu chính sách tự khởi động lại và giới hạn bộ nhớ cho `app` | Các dịch vụ chưa khai báo `restart` và `app` chưa giới hạn RAM | Thêm `restart: unless-stopped` cho `db`, `app`, `proxy` (chỉ `proxy` mở cổng `8080:80`); thêm `mem_limit: 512m` cho `app` | `docker compose -f junior/docker-compose.yml config` và `docker stats --no-stream` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai (`branches` thay vì `tags`)**: Đổi `on.push.branches` thành `on.push.tags: ['release-*']` để workflow kích hoạt đúng khi push tag dạng `release-*`.
2. **Thiếu quyền đẩy package lên GHCR**: Thêm `permissions: contents: read` và `packages: write` cho job `image` để `GITHUB_TOKEN` có quyền push lên `ghcr.io`.
3. **Sai phiên bản Java**: Đổi `java-version: '11'` sang `'17'` trong `actions/setup-java@v4` (khớp với `app/build.gradle` yêu cầu Java 17) và bật cache Gradle.
4. **Sai thư mục chạy Gradle**: Thêm `working-directory: ./app` (kèm `chmod +x gradlew`) cho bước `Test` vì `gradlew` nằm trong `app/`, không phải ở thư mục gốc.
5. **Sai Docker build context**: Sửa `context: .` thành `context: ./app` và chỉ định `file: ./app/Dockerfile` trong `docker/build-push-action@v6`.
6. **Chữ hoa trong tên owner khi push GHCR**: Thêm bước chuẩn hoá `github.repository_owner` sang chữ thường (`tr '[:upper:]' '[:lower:]'`) vì GHCR/Docker từ chối tên repository có chữ hoa (ví dụ `Tamisimi` -> `tamisimi`).
7. **Nâng cao (4.3.4 c, d)**: Giữ bước `./gradlew test` chạy trước khi build/push; gắn thêm tag `latest` song song với `${{ github.ref_name }}`; truyền `build-args: APP_VERSION=${{ github.ref_name }}` khi build image để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra nguyên nhân `junior/docker-compose.yml` và `junior/nginx/default.conf` không chạy được khi `up` | Chỉ ra 4 lỗi chính (`POSTGRES_PASSWORD` vs `DB_PASSWORD`, `DB_HOST: postgres` vs `db`, mount nhầm `/etc/nginx/nginx.conf`, upstream `shop-app` vs `app`) và đề xuất thêm `healthcheck` + `depends_on: condition: service_healthy` | **Giữ** toàn bộ phần sửa 4 lỗi và `depends_on` theo `service_healthy`; **sửa** lệnh healthcheck của `app` dùng `wget ... || curl ...` để tương thích cả image Alpine lẫn Debian slim |
| 2 | Đề xuất hoàn thiện cấu hình nâng cao 4.3.4 cho hệ thống `junior/` | Gợi ý thêm `restart: unless-stopped` cho cả 3 dịch vụ, giữ nguyên việc chỉ `proxy` mở cổng `8080:80`, và thêm `mem_limit: 512m` cho `app` | **Giữ** `mem_limit: 512m` thay vì `deploy.resources.limits` để chạy trực tiếp với `docker compose up` không cần Docker Swarm |
| 3 | Kiểm tra lỗi trong `.github/workflows/release.yml` khi push tag `release-*` lên GHCR | Chỉ ra lỗi `branches` vs `tags`, thiếu `permissions: packages: write`, `java-version: '11'`, thiếu `working-directory: ./app`, sai `context: .`, lỗi chữ hoa ở `github.repository_owner`, và gợi ý thêm tag `latest` + `build-args: APP_VERSION` | **Giữ** toàn bộ các sửa lỗi và bổ sung `chmod +x gradlew` trước khi chạy test để tránh lỗi quyền thực thi trên Ubuntu runner |
