# YanHH3D Android

Ứng dụng Android mẫu mở website https://yanhh3d.you/ trong WebView.

## Mở và build
1. Giải nén ZIP.
2. Mở thư mục `YanHH3D_Android` bằng Android Studio.
3. Chờ Gradle Sync hoàn tất.
4. Chọn Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug nằm trong `app/build/outputs/apk/debug/`.

## Ghi chú
- Cần kết nối Internet để tải nội dung website.
- Video toàn màn hình được hỗ trợ thông qua WebChromeClient.
- Các liên kết ngoài sẽ mở bằng trình duyệt của máy.
- Đây là ứng dụng WebView mẫu, không tải hoặc lưu trữ phim.
- Chỉ phân phối ứng dụng khi bạn có quyền sử dụng tên thương hiệu, website và nội dung được hiển thị. Website có thể thay đổi chính sách hoặc cơ chế phát video, ảnh hưởng đến khả năng tương thích.
