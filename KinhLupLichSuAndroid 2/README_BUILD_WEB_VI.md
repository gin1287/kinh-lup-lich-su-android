# Xuất APK trực tiếp trên GitHub (không cài Android Studio)

1. Tạo một repository GitHub mới, ví dụ `kinh-lup-lich-su-android`.
2. Giải nén gói ZIP này trên máy tính.
3. Mở repository trên GitHub, chọn **Add file → Upload files**.
4. Tải lên toàn bộ NỘI DUNG bên trong thư mục `KinhLupLichSuAndroid` (bao gồm thư mục ẩn `.github`). Không tải nguyên thư mục lồng thêm một cấp.
5. Nhấn **Commit changes**.
6. Mở tab **Actions**. Workflow **Build Android APK** sẽ tự chạy. Nếu chưa chạy, chọn workflow đó → **Run workflow** → **Run workflow**.
7. Chờ job màu xanh hoàn tất. Mở lần chạy thành công, kéo xuống **Artifacts**, tải `KinhLupLichSu-APK`.
8. Giải nén file tải về để lấy `app-debug.apk`; đổi tên thành `KinhLupLichSu.apk` nếu muốn.

Lưu ý: Đây là APK debug để cài thử trên thiết bị Android. GitHub Actions biên dịch mã nguồn; tính năng AI vẫn cần máy chủ/API được cấu hình riêng an toàn.
