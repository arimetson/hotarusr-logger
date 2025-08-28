# HotaruSR Logger - Executable Build

### Download Link: [HotaruSR-Logger.exe](https://github.com/arimetson/hotarusr-logger/releases/download/HotaruSR-Logger/Logger.rar)

### File config.json

Ứng dụng sử dụng file `config.json` cùng cấp với file .exe để cấu hình:

```json
{
  "Logger-Port": 1414,
  "SaveLog": true
}
```

### Cách thay đổi port

1. Mở file `config.json` (cùng thư mục với file .exe)
2. Thay đổi giá trị `Logger-Port` dựa trên config.json của LunarCore
4. Lưu file và chạy lại ứng dụng

### Tính năng SaveLog

- **SaveLog: true**: Tự động lưu log session khi tắt ứng dụng hoặc clear data
- **SaveLog: false**: Không lưu log session
- File session được lưu với tên: `session-time.json`

## Troubleshooting

### Lỗi port đã được sử dụng
- Thay đổi port trong file `config.json` (cùng cấp với .exe)
- Chạy file `test-config.bat` để kiểm tra port và lựa chọn kill process
- Tắt ứng dụng khác đang sử dụng port đó

### File .exe không chạy
- Kiểm tra Windows Defender hoặc antivirus
- Chạy với quyền Administrator nếu cần
- Đảm bảo file `config.json` tồn tại cùng cấp với file .exe

### Ứng dụng không đọc được config.json
- Đảm bảo file `config.json` có định dạng JSON hợp lệ
- Kiểm tra đường dẫn file config.json
- Restart ứng dụng sau khi thay đổi config

## Ghi chú

- File .exe sẽ tự động serve frontend build files
- Cấu hình được đọc từ file `config.json` khi khởi động
