# Tuần 01 – Xây dựng API xác thực bằng FastAPI và JWT

Ứng dụng cho phép đăng ký, đăng nhập, cập nhật hồ sơ và thu hồi token. Quản trị viên có thể xem danh sách tài khoản và thay đổi vai trò.

## Chạy bằng PowerShell

Từ thư mục tuần 1, tạo môi trường Python riêng và cài các thư viện.

```powershell
cd src
python -m venv .venv
./.venv/Scripts/python -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

Trong `.env`, đặt khóa ký JWT `SECRET_KEY` và mật khẩu quản trị `DEFAULT_ADMIN_PASSWORD`. Giữ cấu hình SQLite nếu chạy thử trên máy. Không chia sẻ tệp này.

```powershell
./.venv/Scripts/python -m pytest -q
./.venv/Scripts/python -m uvicorn main:app --reload
```

Mở [Swagger](http://127.0.0.1:8000/docs), thử `GET /ping` rồi thực hiện [quy trình kiểm tra đăng nhập](src/README.md).
