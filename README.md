# Mô Hình Tế Bào Thực Vật — Lớp 10/1 · THPT Hoàng Diệu

Website học tập tương tác sử dụng hình mô hình tế bào thực vật 3D và hồ sơ 14 thành phần/bào quan.

## Chạy nhanh

1. Giải nén thư mục `tb-thuc-vat-3d`.
2. Mở Terminal/Command Prompt tại thư mục đó.
3. Chạy máy chủ tĩnh:
   - Python: `python -m http.server 8000`
   - Hoặc Node.js: `npx serve .`
4. Mở `http://localhost:8000` trong trình duyệt.

Có thể đưa toàn bộ thư mục lên GitHub Pages, Netlify hoặc dịch vụ host website tĩnh. Không cần backend.

## Yêu cầu

- Trình duyệt hiện đại (Chrome, Edge, Firefox, Safari).
- Kết nối Internet để tải phông chữ từ CDN.
- Hỗ trợ màn hình cảm ứng, chuột và bàn phím.

## Tính năng

- Hình mô hình tế bào thực vật có 14 nút đánh số tương tác.
- Chọn một số trên hình hoặc một thành phần trong danh sách để mở hồ sơ tương ứng.
- Thu phóng bằng nút +/- hoặc con lăn chuột; kéo hình khi đã phóng lớn để xem vùng khác.
- Hồ sơ từng thành phần có hình minh họa, cấu tạo, đặc điểm, công dụng, vai trò, tính chất vật lý – hóa học – sinh học và kiến thức nâng cao.
- Tìm kiếm, nhãn chú giải, điều hướng trước/sau và bộ câu hỏi trắc nghiệm 8 câu.
- Giao diện responsive cho điện thoại, máy tính bảng và máy tính; không yêu cầu WebGL.
- Hình mô hình, sơ đồ đối chiếu và ảnh minh họa bào quan được giữ trong thư mục `assets`.

## Ghi chú khoa học

Nội dung được biên soạn từ tài liệu 14 bào quan người dùng cung cấp. Một số chú giải làm rõ các điểm dễ gây hiểu nhầm: thành tế bào không phải màng tế bào; lỗ sinh chất/desmotubule; sterol ở màng thực vật; hệ sợi khung xương ở thực vật; ribosome ti thể/lục lạp; tỉ lệ thể tích không bào và sự chuyển dạng của plastid. Hình mô hình 3D mang tính minh họa, không theo tỉ lệ kích thước thực.
