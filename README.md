# 🚀 EMS Server

## 📌 Giới thiệu

Ứng dụng back-end được xây dựng bằng **Node.js** và **Express 5** để vận hành hệ thống quản lý trung tâm EMS (Education Management System). Dự án triển khai kiến trúc module hóa, tách biệt rõ ràng giữa controllers, services (models) và routes. Các chức năng chính bao gồm quản lý người dùng, lớp học, điểm danh, học phí và tích hợp đa dạng dịch vụ như Cloudinary, Google OAuth.

> Ứng dụng sử dụng cơ sở dữ liệu PostgreSQL được triển khai sẵn để giảm thiểu bước khởi tạo. Khi cần sử dụng cơ sở dữ liệu nội bộ, vui lòng xem hướng dẫn khôi phục ở phần bên dưới.

---

## 📂 Cấu trúc thư mục

```
📦 src
├── 📂 configs            # Thiết lập chung (database, cloudinary, mail, ...)
├── 📂 constants          # Các hằng số dùng xuyên suốt hệ thống
├── 📂 controllers        # Xử lý request/response cho từng module nghiệp vụ
├── 📂 docs               # Định nghĩa OpenAPI/Swagger
├── 📂 middlewares        # Middleware tùy chỉnh (auth, error handler, ...)
├── 📂 models             # Truy vấn dữ liệu & business logic
├── 📂 routes             # Khai báo router cho từng module
├── 📂 scripts            # Tiện ích CLI, seed dữ liệu
├── 📂 utils              # Helpers dùng chung (format, mã hóa, ...)
└── index.js              # Điểm vào của ứng dụng Express
```

---

## 🛠 Cài đặt

### **1️⃣ Yêu cầu hệ thống**

- [Node.js](https://nodejs.org/) >= 22.12.0
- [Yarn](https://classic.yarnpkg.com/lang/en/docs/install/#windows-stable)
- [PostgreSQL](https://www.postgresql.org/) >= 14 (chỉ khi tự host dữ liệu)

### **2️⃣ Clone dự án**

```bash
git clone https://github.com/WuanDuc/edutech.git
cd edutech/be
```

### **3️⃣ Cài đặt dependencies**

```bash
yarn install
```

### **4️⃣ Cấu hình môi trường**

Tạo file `.env` từ template có sẵn:

```bash
cp .env.template .env
```

Sau đó cập nhật thông tin kết nối và cấu hình dịch vụ:

```
PG_USER=postgres
PG_HOST=localhost
PG_DATABASE_NAME=ems
PG_PASSWORD=your_password
PG_PORT=5432
ACCESS_TOKEN_SECRET=change_me
REFRESH_TOKEN_SECRET=change_me_too
CLIENT_URL="http://localhost:3000"
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
APP_EMAIL=
APP_EMAIL_PASSWORD=
```

> **Lưu ý:**
>
> - `ACCESS_TOKEN_SECRET` và `REFRESH_TOKEN_SECRET` phải đủ mạnh để bảo vệ JWT.
> - Nếu triển khai gửi mail qua Gmail, hãy dùng App Password và bật xác thực 2 lớp.
> - Khi sử dụng cơ sở dữ liệu từ xa, đảm bảo firewall cho phép kết nối từ server.

### **5️⃣ Khởi chạy ứng dụng**

#### 👉 Chạy ở chế độ development

```bash
yarn dev
```

#### 👉 Chạy ở chế độ production

```bash
yarn start
```

Ứng dụng mặc định lắng nghe ở `http://localhost:8080` (hoặc giá trị cấu hình trong biến môi trường).

---

## 🚀 Sử dụng

### 1️⃣ Đăng nhập tài khoản có sẵn

Hệ thống đã cấu hình một số tài khoản để trải nghiệm nhanh:

```text
Admin:            ems.admin@gmail.com
Student:          hocvien1@gmail.com
Teacher:          giaovien1@gmail.com
Consultant:       tuvanvien1@gmail.com
Finance/Academic: taichinh1@gmail.com
Password chung:   Abcd@1234
```

### 2️⃣ API xác thực

- `POST /auth/sign-in`: đăng nhập bằng email & mật khẩu.
- `POST /auth/google-signin`: đăng nhập bằng Google OAuth token.
- `GET /auth/new-access-token`: tạo access token mới từ refresh token.
- `GET /auth/sign-out`: đăng xuất và xoá refresh token.

Access token cần được đính kèm vào header:

```
Authorization: Bearer <access_token>
```

### 3️⃣ Các mô-đun nghiệp vụ nổi bật

| Module         | Endpoint chính                  | Mô tả                                    |
| -------------- | ------------------------------- | ---------------------------------------- |
| Lớp học        | `/classes`                      | Quản lý lớp học, lịch học                |
| Điểm danh      | `/attendance`                   | Ghi nhận và tra cứu trạng thái điểm danh |
| Học viên       | `/students`                     | Hồ sơ học viên, nhập học, tư vấn         |
| Học phí        | `/tuition`, `/tuition-discount` | Quản lý học phí, giảm trừ                |
| Bài tập & điểm | `/exercise-score`               | Quản lý điểm bài tập                     |
| Báo cáo        | `/reports`                      | Tổng hợp dữ liệu vận hành                |
| Hình ảnh       | `/images`                       | Upload và quản lý ảnh với Cloudinary     |

---

## 🗄️ Khôi phục cơ sở dữ liệu mẫu

1. Cài đặt PostgreSQL và pgAdmin.
2. Tạo database mới (ví dụ: `ems`).
3. Khôi phục từ file backup `database.backup` (nếu được cung cấp). Khi restore, chọn tuỳ chọn **không** giữ Owner và Privileges.
4. Cập nhật thông tin kết nối vào `.env` như hướng dẫn ở trên.
5. Khởi động lại server và client (nếu dùng giao diện web) để áp dụng cấu hình mới.

---

## 📜 Các lệnh hữu ích

| Lệnh         | Chức năng                                        |
| ------------ | ------------------------------------------------ |
| `yarn start` | Chạy ứng dụng ở chế độ production                |
| `yarn dev`   | Chạy ứng dụng ở chế độ development với Nodemon   |
| `yarn lint`  | (Tuỳ chọn) Thêm script linting để chuẩn hoá code |

---

## 📌 Ghi chú quan trọng

- JWT access token có thời hạn 1 giờ, refresh token 30 ngày và được lưu bằng HTTP-only cookie `dacntt1_rf_t`.
- Khi cập nhật cấu hình `.env`, cần restart server.
- Kiểm tra kỹ quyền truy cập khi mở các API quản trị.
- Các dịch vụ bên ngoài (Cloudinary, SMTP) cần cấu hình đúng để tránh lỗi runtime.

---

---

## 🌐 Môi trường triển khai

- Production: (đang cập nhật)

---

## 📧 Liên hệ

Nếu gặp lỗi hoặc cần hỗ trợ, hãy tạo **Issue** hoặc liên hệ email: `anhhuy2099@gmail.com`.

---
