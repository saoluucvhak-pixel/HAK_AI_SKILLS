---
name: hak-windows-acceptance
description: "Tự động nghiệm thu cài đặt và nâng cấp app HAK trên Windows của GitHub Actions. Dùng khi chuẩn bị bộ cài, chạy hồi quy nâng cấp hoặc xác minh bản phát hành. Tách ca nghiệp vụ dùng dữ liệu giả và khóa thử khỏi ca kiểm tra đúng EXE production, để không cần chủ sở hữu gửi gói cấp phép trong quy trình thông thường."
---

# HAK Windows Acceptance

## Chọn đúng bản nền và ứng viên

1. Đọc hướng dẫn của repo đích. Xác định app, công nghệ đóng gói, cách kiểm giấy phép và quyền phát hành từ cấu hình có thật. Tìm workflow Windows, test cài đặt và fixture trong repo. Dùng lại chúng trước khi thêm job hoặc harness.
2. Ghim bản nền Stable mà người dùng đang nâng cấp từ đó và ứng viên sẽ phát hành. Ghi tag, phiên bản, SHA nguồn, run ID và artifact ID khi có, tên EXE và SHA-256. Nếu repo dùng nhiều mốc nâng cấp, ưu tiên Stable liền trước và giữ các mốc hồi quy đã có. Thấy thiếu hoặc lệch bản thì dừng ca tương ứng để xác minh.
3. Đọc CI mới nhất trên đúng SHA của ứng viên. Job bắt buộc phải hoàn thành và đạt. Bằng chứng xanh của SHA cũ hoặc lần chạy cũ không đáp ứng cổng phát hành.

## Chạy tự động trên Windows

### 1. Nâng cấp và kiểm dữ liệu bằng khóa thử

- Dùng Windows runner cách ly và dữ liệu tổng hợp. Dựng bản nền và ứng viên từ đúng hai SHA đã ghim bằng chính quy trình đóng gói của app. Nếu app cần giấy phép, tạo khóa thử tạm riêng cho lượt chạy và dùng chung khóa công khai thử cho hai bộ cài. Cấp giấy phép thử bằng cơ chế cấp và xác minh bình thường của app. Giữ các cổng kiểm giấy phép hoạt động trong ca thử. Khóa riêng thử chỉ tồn tại trên runner, không đưa vào sản phẩm, log hay artifact.
- Cài bản nền, mở đúng công ty hoặc kho dữ liệu thử, tạo dữ liệu, tài khoản, cấu hình và bản sao lưu phù hợp. Chụp trạng thái trước. Chạy cài đè qua giao diện và cài im lặng nếu app hỗ trợ, mỗi ca bắt đầu từ cùng trạng thái nền. Khởi động lại và kiểm tra truy cập bằng chế độ tài khoản đã thử.
- Đối chiếu phiên bản, định danh hồ sơ, giấy phép thử, vai trò, dữ liệu và sao lưu. So từng dòng, tổng và tệp xuất thuộc phạm vi. Kiểm cài mới, Repair, gỡ hoặc cài lại và quay về phiên bản nền theo phạm vi áp dụng của app. Ghi bằng chứng cụ thể cho mọi ca được yêu cầu.
- Đánh dấu đây là **nghiệm thu Windows bằng khóa thử**. Khi runner không dựng được bản nền đúng SHA hoặc app chưa có fixture cấp phép thử, sửa harness hoặc báo đúng bước bị chặn. Quy trình thường lệ không yêu cầu chủ sở hữu gửi mã HAK4/HAKA4, `.haksetup`, `owner.id`, fingerprint hay `resp.hakx`.

### 2. Kiểm riêng đúng EXE production

- Dựng ứng viên production với chế độ chưa phát hành, ghi nguồn gốc bản dựng và SHA-256. Tải lại chính artifact đó lên Windows runner, tự tính SHA-256 và so với manifest. Kiểm chứng thực build nếu repo có. Xác minh khóa công khai HAK chính thức, chính sách production và việc tách biệt chế độ thử theo quy tắc của repo. Giữ Recovery production ở trạng thái đã được duyệt.
- Với hồ sơ thử sạch, mở trình cài thật và kiểm tra nó hiển thị màn kích hoạt. Chạy ca cài im lặng chưa cấp phép nếu có hỗ trợ, kiểm mã thoát theo hợp đồng hiện có và kiểm thư mục đích để xác nhận ứng dụng không bị cài dở. Dùng quy trình tương đương nếu loại bộ cài khác. Kiểm Authenticode theo chính sách hiện hành.
- Ghi là **kiểm tra đúng EXE production**. Kết quả này cùng với ca khóa thử là hai bằng chứng khác nhau. Chỉ ghi **nâng cấp bằng giấy phép HAK thật** khi đã thực hiện chính ca đó. Nếu repo hoặc chỉ đạo hiện hành bắt buộc ca giấy phép thật, ghi `BLOCKED` cho tiêu chí đó khi chưa có môi trường được ủy quyền. Tiếp tục phần QA độc lập và giữ cổng công bố đóng nếu tiêu chí chặn release.

## Chốt phiên bản và lưu bằng chứng

- Lưu phiên bản và SHA nguồn của cả hai đầu, Run ID, SHA-256 các EXE đã dùng, chế độ cấp phép, trạng thái từng ca và đường dẫn artifact bằng chứng. Đánh dấu `PASS`, `FAIL`, `BLOCKED`, `NOT_RUN` hoặc `N/A` theo kết quả thực tế. Ghi lý do cho ca chưa chạy hoặc không áp dụng. Dùng fixture tổng hợp, kết quả so sánh và hash trong artifact.
- Sau khi tất cả ca bắt buộc đạt và có quyền phát hành, đưa **đúng EXE đã kiểm** cùng checksum và manifest lên bản nháp release. Kiểm tài sản và tag đúng SHA rồi mới công bố. Tải lại EXE công khai để đối chiếu SHA-256. Khi cần đổi code hoặc dựng EXE khác, chạy lại các cổng áp dụng cho SHA và artifact mới.
- Theo dõi Actions tới kết quả cuối. Tìm nguyên nhân khi đỏ, sửa trong phạm vi, chạy lại và xác nhận bằng chứng. Nhánh thử chỉ chứa workflow tạm không cần gộp vào mã ứng dụng. Ưu tiên ghi rõ việc đã đạt và phần còn thiếu trước khi bàn giao.

Phối hợp với [hak-release-builder](../hak-release-builder/SKILL.md) và [hak-business-regression](../hak-business-regression/SKILL.md). Xem [mẫu áp dụng và bằng chứng chạy thật](references/github-actions.md).
