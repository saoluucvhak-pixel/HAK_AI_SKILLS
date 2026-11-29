---
name: hak-accounting-report
description: "Chuẩn hóa định dạng số, ngày, căn lề, schema báo cáo kế toán HAK, xử lý linh hoạt đơn vị Tấn/m³ và kiểm toán khớp Excel 100%."
---
# HAK Accounting & Reporting Standard

## 1. Nguồn chuẩn & Tham chiếu
- https://github.com/saoluucvhak-pixel/HAK_ACCOUNTING_REPORT_STANDARD
- Mọi logic kế toán phải bảo toàn công thức tài chính khớp với dữ liệu thực tế 100%.

## 2. Quy ước Trình bày & Định dạng
- **Đồng bộ theo Cài đặt (Settings Sync):** Tất cả định dạng **ngày** và **số** trên toàn bộ hệ thống (kế toán, bảng kê, hóa đơn, **bảng lương / chấm công**, bộ lọc `"Từ ngày"` – `"Đến ngày"`, ô nhập liệu và file xuất Excel) phải đọc và đồng bộ 100% theo cấu hình định dạng trong **Cài đặt (Settings)** của ứng dụng; tuyệt đối không để hiển thị song song 2 định dạng khác nhau (ví dụ vừa `dd/MM/yyyy` vừa `yyyy-MM-dd` trong phần lương). Lưu trữ nội bộ/DB chuẩn hóa ISO, lớp hiển thị/nhập/xuất đồng bộ theo Settings.
- **Số Việt Nam (mặc định):** `1.250.000,75` (dấu chấm ngăn nghìn, dấu phẩy thập phân).
- **Số khi nhập liệu (Live Input Grouping):** Khi nhập số (số tiền, đơn giá, khối lượng, số lượng) trên giao diện form hoặc ô bảng, phải hiển thị dấu ngăn cách hàng nghìn theo thời gian thực theo cấu hình Settings (ví dụ: `1.000.000`, `1.250.000,75`) để người nhập nhìn rõ hàng đơn vị, hàng nghìn, hàng triệu và tránh sai sót; giữ ổn định vị trí con trỏ khi gõ/xóa, và chuẩn hóa về giá trị số thuần (`number` / `decimal`) khi tính toán hoặc lưu DB.
- **Ngày tháng (mặc định):** Theo định dạng ngày trong Settings (mặc định `dd/MM/yyyy`), xác minh lịch hợp lệ; dữ liệu ngày lưu dạng chuẩn hóa ISO.
- **Bộ lọc / cột "Từ ngày" – "Đến ngày":** `"Từ ngày"` mặc định là ngày đầu tháng hiện tại, `"Đến ngày"` mặc định là ngày hiện tại và hiển thị đúng định dạng ngày trong Settings; cả 2 trường/cột này phải cho phép người dùng nhập tay hoặc chỉnh sửa trực tiếp (kèm kiểm tra hợp lệ theo định dạng Settings và `Từ ngày <= Đến ngày`).
- **Tiền tệ:** Mặc định 0 chữ số thập phân (VND); cấu hình linh hoạt khi có ngoại tệ.
- **Khối lượng / Thể tích:** Mặc định 2 chữ số thập phân (`0,00`).
- **Căn lề chuẩn:** Số tiền, khối lượng, tỷ lệ căn phải; chuỗi văn bản căn trái; ngày căn giữa.
- **Mã định danh:** STK, MST, CCCD, biển số xe phải là dạng chuỗi (`text`), giữ nguyên số 0 ở đầu.

## 3. Quy tắc Đơn vị tính Động (Dynamic UOM Rule - Tấn vs m³)
1. **Tiêu đề cột Bảng kê & Hóa đơn:**
   - Khi hợp đồng hoặc kỳ vận chuyển tính cước theo mét khối (`uomLabel === 'm³'`), tiêu đề cột số lượng trong Excel BKVC phải hiển thị là `Khối lượng (m³)` hoặc `Thể tích (m³)`.
   - Tuyệt đối không được gán cứng chữ `"Tấn"` khi đang tính theo $m^3$.
2. **Sheet HOA_DON:**
   - Dòng tổng cộng và diễn giải hóa đơn phải phản ánh đúng đơn vị tính tương ứng ($m^3$ hoặc Tấn).
3. **Đối soát Đối chứng Excel:**
   - Chạy `verify:seed` phải xác nhận khớp 100% từng số liệu, từng chuyến xe giữa ứng dụng và bảng Excel gốc của các nhà máy.

## 4. Quy trình Kiểm thử Bắt buộc
- Bổ sung test tự động xuất Excel cho cả 2 trường hợp hợp đồng (Tấn và $m^3$), đọc lại workbook kiểm tra ô tiêu đề và ô tổng cộng.
- Không đưa thông tin nhạy cảm của khách hàng hoặc bảng lương thật vào repository công khai.

## 5. Số thập phân chính xác, một tập dòng, bố cục báo cáo và kỳ đã chốt
Bổ sung cho mục 2 (định dạng); áp dụng khi dựng bảng, xuất Excel/PDF/in hoặc sửa dữ liệu có thể chạm kỳ đã chốt. Dùng `HAK_ACCOUNTING_REPORT_STANDARD` (`validateColumns`, `formatNumber`/`formatVND`/`formatExact`, `periodLock`, `classifyChange`) và `HAK_SMART_FILTER` (`createSnapshot`, `sameAsSnapshot`).

1. **Tính tiền bằng số thập phân chính xác** (đơn vị nhỏ nhất hoặc chuỗi thập phân), không cộng dồn số thực IEEE 754. Tổng tính từ giá trị **chưa làm tròn**, định dạng một lần — trừ khi quy định yêu cầu làm tròn từng dòng.
2. **Một tập dòng cho mọi nơi**: lấy `createSnapshot` của `HAK_SMART_FILTER`; màn hình, tổng, Excel, PDF, in đều đọc snapshot đó. Kiểm bằng `sameAsSnapshot`.
3. **Bố cục báo cáo**:
   - Đầu báo cáo: pháp nhân, tên báo cáo, kỳ, đơn vị tính, thời điểm lập, phạm vi lọc (`scopeText`).
   - Cỡ chữ: tiêu đề 14–18pt, bảng 9–11pt, ghi chú 8–9pt; font đủ dấu tiếng Việt.
   - Cột mã/ngày/số rộng cố định; cột diễn giải co giãn có giới hạn, tràn thì xuống dòng — không thu nhỏ toàn bảng tùy tiện.
   - Lặp tiêu đề bảng mỗi trang in; khối tổng và chữ ký giữ nguyên khối, không đè chân trang.
   - A4 dọc cho bảng hẹp; A4 ngang hoặc A3 ngang cho bảng rộng. Thêm trang tốt hơn chữ không đọc được.
4. **Excel**: ô số/ngày là kiểu số/ngày thật có number format (không phải chữ đã định dạng); cố định dòng tiêu đề; print area, print titles, khổ giấy, độ rộng cột rõ ràng. Chặn chèn công thức: văn bản bắt đầu bằng `= + - @` phải được thoát. Giữ số 0 đứng đầu.
5. **PDF**: nhúng font tiếng Việt, ngắt dòng an toàn, đo độ rộng cột, ngắt trang có tính toán — không phụ thuộc CSS in mặc định của trình duyệt.
6. **Kỳ đã chốt** — dùng `periodLock` của `HAK_ACCOUNTING_REPORT_STANDARD`:
   - Chứng từ phát sinh trong kỳ đã chốt → `locked`: chặn sửa/xóa, phải mở chốt.
   - Dữ liệu có hiệu lực (đơn giá, danh mục, hợp đồng) chồng kỳ đã chốt → `retro`: cho lưu, cảnh báo, ghi nhật ký (`changedFields`); số đã chốt không tự đổi.
   - Luôn kiểm cả trạng thái **trước và sau** khi sửa (`classifyChange`).

### Kiểm thử bổ sung
- Số: 0, âm, 999,995, số rất lớn, trống, không phải số, làm tròn 2 chữ số, chính sách độ chính xác.
- Ngày: năm nhuận, 31/02, ranh giới múi giờ, ngày trống/sai.
- Bố cục: chữ tiếng Việt dài, 30+ cột, 1 / 100 / 10.000 dòng, nhiều trang, lặp tiêu đề, tổng và chữ ký.
- Màn hình 1366×768, 1600×900, 1920×1080; giấy A4 dọc/ngang, A3 ngang.
- Excel/PDF tự động: kiểu ô số, định dạng, an toàn công thức, không cắt chữ, số trang, **cùng ID và tổng với màn hình**.
- Kỳ chốt: sửa chứng từ kỳ chốt bị chặn; sửa đơn giá hồi tố có cảnh báo và nhật ký; dời ngày ra khỏi kỳ chốt vẫn bị bắt.

### Ràng buộc bổ sung
- Định dạng chỉ để hiển thị — không bao giờ dùng chuỗi đã định dạng làm đầu vào tính toán; không âm thầm làm tròn dữ liệu gốc.
- Dữ liệu nguồn bất biến khi lọc, định dạng, xuất.
- Không xuất dữ liệu vượt quyền người dùng; ghi phiên bản báo cáo, thời điểm xuất, phạm vi, số dòng.
- Không đưa số liệu lương, công nợ, CCCD, tài khoản thật vào ví dụ hay ảnh chụp trên GitHub — dùng dữ liệu giả.
- Không tuyên bố "đã kiểm tra bố cục / số liệu" khi chưa chạy kiểm thử tương ứng.
