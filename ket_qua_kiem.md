# Phiếu kết quả kiểm

Họ tên: Phạm Thị Thu Hà
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chromium 

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không kiểm được: dịch vụ W3C HTML Validator đang offline do sự cố bảo mật |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không kiểm được: dịch vụ W3C CSS Validator đang offline do sự cố bảo mật |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng (`#ffffff`). Bộ chọn `.footer-col h2` có 1 lớp và 1 thẻ (0-1-), trong khi `h1, h2, h3` có 0 lớp và 1 thẻ (0-0-1); bộ chọn đầu tiên có độ ưu tiên cao hơn nên thắng dù viết trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa (`#1f5f8b`). Cả `h2` và `h1, h2, h3` đều có 0 lớp và 1 thẻ (0-0-1); khi độ ưu tiên bằng nhau, quy tắc xuất hiện sau trong tệp thắng, nên quy tắc tiêu đề chung xanh mưa được áp dụng |
