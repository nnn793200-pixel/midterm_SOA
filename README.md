# DỰ ÁN GIỮA KỲ: PHÂN HỆ ĐÓNG HỌC PHÍ CỦA ỨNG DỤNG iBANKING (TDTU)
**Môn học:** Kiến Trúc Hướng Dịch Vụ (504070) – HK1/2026-2027  
**Trường Đại học Tôn Đức Thắng – Khoa Công nghệ Thông tin**

### Thông tin Thành viên Nhóm Thực hiện:
| STT | Họ và tên Sinh viên | Mã số Sinh viên (MSSV) | Email Sinh viên |
| :---: | :--- | :---: | :--- |
| 1 | **Trần Minh Nghĩa** | `524K0032` | `524k0032@student.tdtu.edu.vn` |
| 2 | **Huỳnh Trung Tín** | `524K0033` | `524k0033@student.tdtu.edu.vn` |
| 3 | **Phan Nguyễn Thảo Như** | `524V0007` | `524v0007@student.tdtu.edu.vn` |

### Video demo
[Xem video demo dự án trên Google Drive](https://drive.google.com/drive/folders/185pG6-bDHHZxst_yDEqfQFXf4_deQE16)

### Tài khoản đăng nhập & MSSV dùng khi Demo (mật khẩu chung: `Password@123`, username không phân biệt hoa/thường):
| Username | Password | Họ và tên | Email nhận OTP | Số dư |
| :--- | :--- | :--- | :--- | ---: |
| `524K0032` | `Password@123` | Trần Minh Nghĩa | `524k0032@student.tdtu.edu.vn` | `50,000,000 VNĐ` |
| `524K0033` | `Password@123` | Huỳnh Trung Tín | `524k0033@student.tdtu.edu.vn` | `35,000,000 VNĐ` |
| `524V0007` | `Password@123` | Phan Nguyễn Thảo Như | `524v0007@student.tdtu.edu.vn` | `50,000,000 VNĐ` |
| `phuhuynh1` | `Password@123` | Nguyễn Văn An | `524k0032@student.tdtu.edu.vn` *(dùng chung email thật của Nghĩa)* | `25,000,000 VNĐ` |
| `phuhuynh2` | `Password@123` | Trần Thị Bình | `524k0033@student.tdtu.edu.vn` *(dùng chung email thật của Tín)* | `30,000,000 VNĐ` |

**MSSV tra cứu học phí:** `524K0032` (15,000,000 VNĐ) • `524K0033` (15,000,000 VNĐ) • `524V0007` (14,000,000 VNĐ) • `52200001`, `52200002` (14,500,000 VNĐ) • `52200003` (12,000,000 VNĐ) • `52200004` (16,000,000 VNĐ) • `52200005` (13,500,000 VNĐ, đã `PAID`).

> Email OTP & biên lai được gửi thật qua Gmail SMTP (cấu hình `SMTP_*` trong file `.env`, xem `.env.example`). Thêm tài khoản cho giảng viên: tìm khối `[CHỖ THÊM TÀI KHOẢN / EMAIL CỦA GIẢNG VIÊN KHI DEMO TRÊN LỚP]` trong `services/auth-account-service/app/seed.py` (và `services/tuition-service/app/seed.py`), bỏ comment, điền thông tin rồi bấm **Reset Demo**.

---

## 1. TỔNG QUAN & ĐỐI CHIẾU TIÊU CHÍ CHẤM ĐIỂM

Hệ thống mô phỏng **phân hệ đóng học phí trực tuyến của ứng dụng TDTU iBanking**. Người dùng có thể sử dụng số dư khả dụng trong tài khoản để thanh toán toàn bộ khoản học phí của một sinh viên TDTU, cho chính mình hoặc cho sinh viên khác.

| Tiêu chí Rubric | Trọng số | Hiện thực trong Dự án | Tài liệu / Code Minh chứng |
| :--- | :---: | :--- | :--- |
| **1. Phân tích nghiệp vụ & UML** | `1.0đ` | Use Case Diagram và ERD mô tả các actor, entity, thuộc tính, khóa và quan hệ của 4 phân vùng dữ liệu (bao gồm `otp_tokens` và `notification_logs`). | [`docs/use_case_diagram.puml`](./docs/use_case_diagram.puml), [`docs/erd_diagram.puml`](./docs/erd_diagram.puml) |
| **2. Kiến trúc Microservices** | `1.5đ` | `api-gateway` + 4 Microservices độc lập (`auth-account`, `tuition`, `payment`, `notification-otp`), Database-per-Service trên PostgreSQL 16 + Redis 7 + Gmail SMTP. | [`docs/architecture_diagram.puml`](./docs/architecture_diagram.puml), [`docs/sequence_diagram.puml`](./docs/sequence_diagram.puml) |
| **3. Thiết kế REST API** | `1.0đ` | Các API chính được mô tả theo REST, có request/response model, Pydantic v2 validation, error responses, `Idempotency-Key` và `X-Request-ID`. | [`docs/api_spec.md`](./docs/api_spec.md) |
| **4. Database & Data Persistence** | `1.0đ` | 4 PostgreSQL Databases độc lập với `CHECK (available_balance >= 0)`, `UNIQUE`, `FK`, `version` và tự động nạp Seed Data khi khởi chạy. | [`infra/postgres/init-multiple-dbs.sql`](./infra/postgres/init-multiple-dbs.sql) |
| **5. Hiện thực chức năng & Payment Workflow** | `2.0đ` | Đăng nhập JWT, tra cứu học phí theo MSSV, khởi tạo thanh toán toàn bộ, sinh và gửi OTP (TTL 5 phút, dùng một lần), trừ tiền, gạch nợ, lưu lịch sử và gửi email biên lai. | `services/` |
| **6. Transaction & Concurrency** | `1.5đ` | Không giữ row lock trong thời gian chờ OTP; dùng Redis Distributed Lock + **pessimistic locking (`SELECT ... FOR UPDATE`)** khi xử lý giao dịch và Saga compensation khi phát hiện thanh toán trùng. | [`services/payment-service/app/routers/payments.py`](./services/payment-service/app/routers/payments.py) |
| **7. User Interface & Integration** | `0.5đ` | Giao diện React 18 + Vite + Tailwind CSS hiện đại, tích hợp thật với Backend qua API Gateway. | `frontend/` |
| **8. Documentation, Deployment & Demonstration** | `1.5đ` | Có hướng dẫn chạy bằng `docker-compose.yml` và bộ kiểm thử E2E, 2 kịch bản concurrency cùng các test biên/bảo mật. | [`docker-compose.yml`](./docker-compose.yml), `tests/` |

---

## 2. KIẾN TRÚC MICROSERVICES & SƠ ĐỒ TỔNG QUAN

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        UI["React 18 + Vite + Tailwind CSS\n(Port: 5173)"]
    end

    subgraph GatewayLayer["API Gateway Layer (public_network + internal_network)"]
        GW["api-gateway (FastAPI Reverse Proxy)\nJWT Auth + X-Request-ID + Internal Token\n(Port: 8000)"]
    end

    subgraph Services["Core Microservices Layer (internal_network - expose only)"]
        AUTH["auth-account-service\n(Internal Port: 8001)"]
        TUITION["tuition-service\n(Internal Port: 8002)"]
        PAYMENT["payment-service\nSaga Orchestrator & Idempotency\n(Internal Port: 8003)"]
        OTP["notification-otp-service\nOTP Lua & SMTP Mailer\n(Internal Port: 8004)"]
    end

    subgraph DataLayer["Data Persistence Layer (Database-per-Service)"]
        DB_ACC[("account_db\n(PostgreSQL 16)")]
        DB_TUI[("tuition_db\n(PostgreSQL 16)")]
        DB_PAY[("payment_db\n(PostgreSQL 16)")]
        DB_NOTIF[("notification_db\n(PostgreSQL 16)")]
        REDIS[("Redis 7\nOTP TTL 300s, Lua Lock & Cache")]
    end

    subgraph External["External Infrastructure"]
        SMTP["Gmail SMTP (:587)\n(Email OTP & Biên lai thật)"]
    end

    UI -->|REST + JWT + Idempotency-Key| GW
    GW --> AUTH
    GW --> TUITION
    GW --> PAYMENT

    PAYMENT -->|1. Pre-check / 2. Debit / 3. Refund| AUTH
    PAYMENT -->|1. Pre-check / 2. Mark Paid| TUITION
    PAYMENT -->|1. Generate OTP / 2. Verify OTP / 3. Receipt| OTP

    AUTH --> DB_ACC
    TUITION --> DB_TUI
    PAYMENT --> DB_PAY
    PAYMENT -->|Distributed Lock & Idempotency| REDIS
    OTP --> DB_NOTIF
    OTP --> REDIS
    OTP -->|SMTP TLS| SMTP
```

### Giải thích thiết kế concurrency và Saga:
1. **Không giữ Database Row Lock trong 5 phút chờ nhập OTP:**
   - Bước khởi tạo (`POST /api/v1/payments/initiate`) chỉ thực hiện **pre-check đọc dữ liệu** (kiểm tra học phí tồn tại, đang `UNPAID`, và `available_balance >= amount`), tạo bản ghi `PENDING_OTP` và gửi mã OTP qua email.
   - Khóa bi quan **`SELECT ... FOR UPDATE`** (kết hợp Redis Distributed Lock `lock:account` & `lock:tuition`) chỉ được kích hoạt khi người dùng xác thực mã OTP (`POST /api/v1/payments/{id}/confirm-otp`), thay vì giữ khóa trong thời gian chờ nhập OTP.
2. **Xử lý Concurrency 1 (Nhiều giao dịch đồng thời trên cùng 1 tài khoản):**
   - `auth-account-service` thực thi `SELECT ... FROM users_accounts WHERE id = :id FOR UPDATE` trong transaction trừ tiền, kết hợp kiểm tra `available_balance >= amount` và ràng buộc `CHECK (available_balance >= 0)`. Giao dịch đến sau khi số dư không còn đủ sẽ bị từ chối (`409 Conflict - INSUFFICIENT_BALANCE`).
3. **Xử lý Concurrency 2 (Nhiều tài khoản cùng thanh toán cho 1 MSSV):**
   - `tuition-service` thực thi `SELECT ... FROM tuition_bills WHERE id = :id FOR UPDATE` và chỉ cho phép chuyển trạng thái khi `status == 'UNPAID'`.
   - Chỉ một giao dịch gạch nợ thành công (`200 OK`). Giao dịch thứ hai nhận `409 Conflict`.
   - Khi nhận lỗi gạch nợ sau khi đã trừ tiền, **Saga Orchestrator (`payment-service`) gọi Compensating API (`POST /internal/accounts/refund`, retry tối đa 3 lần)** để hoàn trả số tiền đã trừ và ghi nhận trạng thái `COMPENSATED` (hoặc `COMPENSATION_FAILED` nếu hoàn tiền cũng lỗi sau 3 lần thử).

---

## 3. HƯỚNG DẪN CÀI ĐẶT & KHỞI CHẠY HỆ THỐNG

### Yêu cầu môi trường:
- **Docker** và **Docker Compose** (Docker Desktop trên Windows/macOS hoặc Docker Engine trên Linux).

### Khởi chạy toàn bộ hệ thống với 1 lệnh duy nhất:
```bash
docker compose up --build -d
```

### Danh sách Cổng dịch vụ (Service Ports):
> **Lưu ý cô lập mạng nội bộ:** Toàn bộ REST API công khai & Swagger UI đi qua điểm truy cập duy nhất **API Gateway (`:8000`)**. Các port `8001–8004`, PostgreSQL (`5432`) và Redis (`6379`) chỉ được `expose` nội bộ trong Docker network (`internal_network`), **không mở công khai ra host**; các route `/internal/*` được bảo vệ bằng `X-Internal-Service-Token`.

| Thành phần | URL / Endpoint | Mô tả |
| :--- | :--- | :--- |
| **Giao diện Web (Frontend)** | [http://localhost:5173](http://localhost:5173) *(Public)* | Giao diện người dùng TDTU iBanking (React + Vite + Tailwind CSS) |
| **RedisInsight** | [http://localhost:5540](http://localhost:5540) *(Public)* | Giao diện quản trị Redis; thêm database với host `redis` và port `6379` |
| **API Gateway (Swagger UI)** | [http://localhost:8000/docs](http://localhost:8000/docs) *(Public)* | Cổng vào duy nhất & tài liệu Swagger tập trung cho mọi REST API (`/api/v1/*`) |
| **Auth & Account Service** | `auth-account-service:8001` *(Cô lập nội bộ `internal_network`)* | Quản lý tài khoản, JWT & trừ/hoàn tiền nguyên tử |
| **Tuition Service** | `tuition-service:8002` *(Cô lập nội bộ `internal_network`)* | Quản lý sinh viên TDTU & gạch nợ học phí |
| **Payment Service (Saga)** | `payment-service:8003` *(Cô lập nội bộ `internal_network`)* | Saga Orchestrator, Redis Lock/Idempotency & Lịch sử giao dịch |
| **Notification & OTP Service** | `notification-otp-service:8004` *(Cô lập nội bộ `internal_network`)* | Sinh/Xác thực OTP trên Redis + PostgreSQL & gửi SMTP |

---

## 4. DỮ LIỆU MẪU TỰ ĐỘNG NẠP (SEED DATA)

### 4.1. Danh sách Tài khoản Người dùng (`Mật khẩu phát triển mặc định: Password@123`)
| Username | Password | Họ và tên | Email | Số dư khả dụng | Mục đích Kiểm thử / Demo |
| :--- | :--- | :--- | :--- | ---: | :--- |
| `524K0032` | `Password@123` | Trần Minh Nghĩa | `524k0032@student.tdtu.edu.vn` | `50,000,000 VNĐ` | Tài khoản thành viên nhóm phục vụ Demo trên lớp. |
| `524K0033` | `Password@123` | Huỳnh Trung Tín | `524k0033@student.tdtu.edu.vn` | `35,000,000 VNĐ` | Tài khoản thành viên nhóm phục vụ Demo trên lớp. |
| `524V0007` | `Password@123` | Phan Nguyễn Thảo Như | `524v0007@student.tdtu.edu.vn` | `50,000,000 VNĐ` | Tài khoản thành viên nhóm phục vụ Demo trên lớp. |
| `phuhuynh1` | `Password@123` | Nguyễn Văn An | `524k0032@student.tdtu.edu.vn` | `25,000,000 VNĐ` | Người nộp tiền: test luồng chính & **Concurrency 1** (2 khoản `14.5M`); email dùng chung để OTP về hộp thư thật. |
| `phuhuynh2` | `Password@123` | Trần Thị Bình | `524k0033@student.tdtu.edu.vn` | `30,000,000 VNĐ` | Người nộp tiền thứ hai: cùng `phuhuynh1` đóng cho 1 MSSV để test **hàng đợi chờ (Waiting Screen)**. |

### 4.2. Danh sách Sinh viên TDTU & Khoản Học phí Mẫu
| MSSV | Họ và tên Sinh viên | Khoa / Ngành | Số tiền Học phí | Trạng thái Ban đầu |
| :---: | :--- | :--- | ---: | :---: |
| `524K0032` | **Trần Minh Nghĩa** | CNTT – Kỹ thuật Phần mềm | `15,000,000 VNĐ` | `UNPAID` |
| `524K0033` | **Huỳnh Trung Tín** | CNTT – Khoa học Máy tính | `15,000,000 VNĐ` | `UNPAID` |
| `524V0007` | **Phan Nguyễn Thảo Như** | CNTT – Hệ thống Thông tin | `14,000,000 VNĐ` | `UNPAID` |
| `52200001` | Trần Minh Khoa | CNTT – Kỹ thuật Phần mềm | `14,500,000 VNĐ` | `UNPAID` |
| `52200002` | Lê Hoàng Nam | CNTT – Khoa học Máy tính | `14,500,000 VNĐ` | `UNPAID` |
| `52200003` | Nguyễn Ngọc Mai | Quản trị Kinh doanh – Marketing | `12,000,000 VNĐ` | `UNPAID` |
| `52200004` | Phạm Quốc Bảo | Điện - Điện tử – Tự động hóa | `16,000,000 VNĐ` | `UNPAID` |
| `52200005` | Võ Thị Thanh Tâm | Kế toán – Kế toán Kiểm toán | `13,500,000 VNĐ` | `PAID` *(Đã đóng sẵn)* |

---

## 5. CHẠY BỘ KIỂM THỬ TỰ ĐỘNG (E2E, CONCURRENCY & SECURITY)

Sau khi các container Docker đã khởi chạy (`docker compose up -d`), có thể chạy bộ kiểm thử tự động:

```bash
pip install -r tests/requirements.txt
python tests/run_all_tests.py
```
Hoặc chạy bằng `pytest`:
```bash
pytest tests/ -v -s
```

Bộ kiểm thử gồm 4 module (11 test cases):
1. **[`tests/test_e2e_workflow.py`](./tests/test_e2e_workflow.py):** Kiểm tra luồng E2E, `X-Request-ID`, `Idempotency-Key`, các quy tắc thanh toán, OTP một lần và Saga Step Logs.
2. **[`tests/test_concurrency_same_account.py`](./tests/test_concurrency_same_account.py):** Gửi đồng thời hai lệnh `confirm-otp` cho cùng tài khoản `phuhuynh1`, với hai khoản `14,500,000 VNĐ`. Kết quả mong đợi là một giao dịch `200 OK`, một giao dịch `409 INSUFFICIENT_BALANCE`, và số dư cuối cùng `10,500,000 VNĐ`.
3. **[`tests/test_concurrency_same_tuition.py`](./tests/test_concurrency_same_tuition.py):** `phuhuynh1` và `phuhuynh2` cùng thanh toán cho MSSV `524K0033`: người bấm sau nhận `202 WAITING_FOR_OTHER_PAYMENT` (chưa gửi OTP). Nếu người trước hủy khung OTP (`/cancel`) thì khoá `checkout_lock` được giải phóng và người chờ nhận OTP; nếu người trước thanh toán thành công thì người chờ thấy `PAID` và bị chặn `409 TUITION_ALREADY_PAID`.
4. **[`tests/test_edge_cases_and_security.py`](./tests/test_edge_cases_and_security.py):** Kiểm tra cô lập mạng `internal_network`, chặn `403` các `/internal/*` thiếu/sai `X-Internal-Service-Token`, mailer trả `"FAILED"` khi lỗi SMTP, `COMPENSATION_FAILED` khi refund lỗi sau 3 lần retry, giữ `COMPLETED` kèm `receipt_email_sent=False` khi lỗi email biên lai, công tắc `ENABLE_DEMO_ENDPOINTS`, `?status=` & Idempotency cho nhánh lỗi, Redis Lock/Idempotency cache, và cơ chế hàng đợi chờ `checkout_lock:{MSSV}`.
