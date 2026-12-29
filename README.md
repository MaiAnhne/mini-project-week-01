# Tuần 01 – API và JWT

Đăng ký, đăng nhập và quản lý phiên bằng FastAPI.

Mốc gốc `9f03e115bca32413599bb156aa05a647ee808f0d`. Xem [hướng dẫn chi tiết](src/README.md).

## Chạy trong PowerShell

Từ thư mục tuần, tạo cấu hình riêng rồi thay các giá trị mẫu trong `src/.env` trước khi chạy.

```powershell
cd src
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

Dùng môi trường Python riêng cho mỗi tuần.

```powershell
python -m venv .venv
./.venv/Scripts/Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
python -m uvicorn main:app --reload
```

Mở [ứng dụng](http://localhost:8000/docs).
