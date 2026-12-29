# API xác thực và quản lý tài khoản

Xem [hướng dẫn cài đặt](../README.md) trước khi chạy. Các lệnh dưới đây bắt đầu tại thư mục `src`.

## Tổ chức mã nguồn

| Thành phần | Nhiệm vụ |
|---|---|
| `main.py` | Khởi tạo FastAPI, cấu hình CORS, ghi nhật ký và xử lý lỗi HTTP. |
| `routers/auth.py` | Đăng ký, đăng nhập, cấp lại mã truy cập và đăng xuất. |
| `routers/users.py` | Quản lý hồ sơ cá nhân và quyền quản trị. |
| `schemas/` | Dùng Pydantic để kiểm tra dữ liệu gửi lên và định dạng phản hồi. |
| `models/user_model.py` | Quản lý kết nối SQLAlchemy, tài khoản và token đã thu hồi. |
| `utils/` | Băm mật khẩu bằng bcrypt, tạo và xác minh JWT. |
| `tests/test_api.py` | Kiểm thử các luồng xác thực và phân quyền. |

## Danh sách chức năng

| Phương thức và đường dẫn | Chức năng | Điều kiện |
|---|---|---|
| `GET /ping` | Kiểm tra máy chủ | Công khai |
| `POST /register` | Tạo tài khoản | Công khai |
| `POST /login` | Nhận mã truy cập và mã làm mới | Tên đăng nhập hoặc email và mật khẩu |
| `POST /token/refresh` | Cấp mã truy cập mới | Mã làm mới hợp lệ |
| `GET /users/me` | Xem hồ sơ | Đã đăng nhập |
| `PUT /users/me` | Sửa họ tên hoặc email | Đã đăng nhập |
| `GET /users/all` | Liệt kê tài khoản | Quản trị viên |
| `PATCH /users/{user_id}/role` | Thay đổi vai trò | Quản trị viên |
| `DELETE /users/{user_id}` | Xóa tài khoản | Quản trị viên |
| `POST /logout` | Thu hồi mã truy cập và mã làm mới nếu được gửi kèm | Đã đăng nhập |

## Kiểm tra đăng nhập bằng Swagger

1. Mở [Swagger](http://127.0.0.1:8000/docs). Gọi `POST /register` với tên đăng nhập, email và mật khẩu.
2. Gọi `POST /login`. Sao chép giá trị `access_token` vào **Authorize** và giữ `refresh_token` để thử cấp lại mã.
3. Gọi `GET /users/me` để kiểm tra hồ sơ. Tài khoản thông thường sẽ nhận mã 403 khi gọi `GET /users/all`.
4. Gửi `refresh_token` trong nội dung yêu cầu `POST /token/refresh` để nhận mã truy cập mới.
5. Gọi `POST /logout` kèm mã làm mới. Thử lại bằng mã truy cập vừa dùng để đăng xuất và kiểm tra phản hồi 401.

Khi chưa có quản trị viên, ứng dụng tạo tài khoản theo `DEFAULT_ADMIN_USERNAME`, `DEFAULT_ADMIN_EMAIL` và `DEFAULT_ADMIN_PASSWORD`. Sửa tệp cấu hình không làm thay đổi mật khẩu của tài khoản đã tồn tại.

Xem [tài liệu ReDoc](http://127.0.0.1:8000/redoc) hoặc chạy `./.venv/Scripts/python -m pytest -v` để kiểm tra tự động.
