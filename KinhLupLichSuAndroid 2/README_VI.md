# Kính Lúp Lịch Sử của Trí — Android

Đây là dự án Android Studio đóng gói giao diện HTML gốc trong Android WebView.

## Cách tạo APK
1. Cài Android Studio trên máy tính.
2. Giải nén `KinhLupLichSuAndroid.zip`.
3. Android Studio → Open → chọn thư mục `KinhLupLichSuAndroid`.
4. Chờ Gradle Sync hoàn tất; nếu được hỏi, cài Android SDK Platform 35 và Build Tools theo gợi ý.
5. Chọn Build → Build Bundle(s) / APK(s) → Build APK(s).
6. APK debug thường nằm ở `app/build/outputs/apk/debug/app-debug.apk`.
7. Chép APK sang điện thoại Android và mở để cài (cho phép cài ứng dụng từ nguồn bạn chọn nếu Android hỏi).

## Chức năng
- Giao diện HTML gốc được giữ lại.
- WebView bật JavaScript và bộ nhớ cục bộ.
- Hỗ trợ xin quyền camera và chọn ảnh từ thiết bị.
- Các chế độ Đọc to / Gợi ý bài tập / Tóm tắt tranh, đèn trợ sáng và lịch sử giao diện vẫn có.

## Lưu ý quan trọng về AI
- API key Gemini có trong HTML gốc đã bị loại khỏi bản Android để tránh đóng gói bí mật vào APK.
- Vì vậy chức năng gửi ảnh phân tích AI chưa hoạt động cho đến khi bạn kết nối một backend an toàn. Không dán API key bí mật vào mã nguồn APK hoặc chia sẻ APK có chứa key.
- Tailwind, Font Awesome, Google Fonts và dịch vụ đọc dự phòng dùng tài nguyên trực tuyến; cần Internet để tải các tài nguyên này.
- Bản này là dự án nguồn Android Studio; môi trường tạo file hiện tại không có Android SDK/Gradle nên chưa thể biên dịch ra APK hoàn chỉnh tại đây.
