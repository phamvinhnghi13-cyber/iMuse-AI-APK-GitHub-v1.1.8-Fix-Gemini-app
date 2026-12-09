# iMuse AI v1.1.8 — Gemini Key fix

- Nhận khoá Gemini dạng cũ và dạng mới như AQ., không bắt buộc tiền tố AIza.
- Dùng header x-goog-api-key, model gemini-3.5-flash-lite; nút Kiểm tra gọi API thật (có thể tính vào hạn mức/chi phí).
- Hiển thị lỗi HTTP, che khoá, không tự vượt hạn mức 429.
- Không thay đổi applicationId, keystore, tên thư mục gốc hoặc STORAGE_KEY để hỗ trợ cập nhật đè.
- API Key vẫn lưu localStorage như bản gốc; chỉ dùng ứng dụng cá nhân đáng tin cậy. Không phát hành keystore hoặc mật khẩu ký lên repo công khai. Nếu đã công khai, cần đánh giá bảo mật chữ ký.

## Build
Giải nén, đưa nội dung dự án lên repo riêng tư hiện có, giữ nguyên cấu trúc. GitHub Actions chạy workflow Build & Release iMuse AI Android APK khi push main hoặc workflow_dispatch. APK dự kiến nằm ở Releases, tag v1.1.8. Cài đè bản cũ nếu chữ ký trùng khớp; không gỡ app trước.

## Kiểm tra
Cài đặt > dán toàn bộ khoá mới từ https://aistudio.google.com/apikey > + Thêm > Kiểm tra. Không tự thêm AQ. nếu chưa xác minh khoá gốc. Thử lại chức năng phân tích sản phẩm.

Lưu ý: đây là sửa mã nguồn, chưa build APK hoặc kiểm thử Google API trực tiếp. Không có cam kết miễn phí/không giới hạn từ Google hay Muse AI.
