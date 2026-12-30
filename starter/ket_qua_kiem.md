# Phiếu kết quả kiểm

Họ tên: Nguyễn Hải Anh
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 157 (môi trường kiểm tra trình duyệt tích hợp)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | Không chạy được do môi trường terminal từ chối quyền thực thi (Access is denied) |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không kiểm tra được: dịch vụ W3C hiện đang offline do sự cố bảo mật được công bố trên trang trạng thái |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không kiểm tra được: dịch vụ W3C hiện đang offline do sự cố bảo mật được công bố trên trang trạng thái |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc; 3 khối cao 320,8 px; khung lọc ẩn; 1 thẻ mỗi dòng; bề rộng thẻ khoảng 343,2 px |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc; 3 khối cao 320,8 px; khung lọc ẩn; 2 thẻ mỗi dòng; bề rộng thẻ khoảng 336,4 px |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | Một hàng; phần đầu cao 70,4 px; khung lọc 220 px; 4 thẻ mỗi dòng; bề rộng thẻ khoảng 161,2 px; Giỏ hàng cao 45,6 px |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Một hàng; phần đầu cao 70,4 px; khung lọc hiện, rộng 220 px; 4 thẻ mỗi dòng; bề rộng thẻ khoảng 225,2 px |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | Không; quét từng bước 16 px trong toàn khoảng, không có bề rộng nào có thanh cuộn ngang |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | `flex-basis: 20%` thắng trong khối `@media (min-width: 1024px)`; dòng `flex-basis: 40%` trong khối `@media (min-width: 768px)` bị gạch; cơ sở `100%` của quy tắc gốc bị thay |
