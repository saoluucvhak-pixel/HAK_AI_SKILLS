# Áp dụng trên GitHub Actions

## Tích hợp vào app của mình

1. **Khảo sát repo.** Đọc CI, workflow release, manifest đóng gói và test Windows. Lấy phiên bản từ manifest hoặc bộ cài. Kiểm nguồn phát hành và SHA-256 của bản nền Stable. Nếu chỉ đạo đã ghim bản nền, sử dụng bản được chỉ định.
2. **Chạy job nâng cấp.** Dùng `windows-latest` hoặc runner Windows được repo chỉ định. Checkout mã ứng viên và bản nền tại hai thư mục riêng bằng SHA đầy đủ. Chạy script đóng gói và thực hiện các bước cấp, cài và xác minh qua đường đi bình thường của sản phẩm với khóa thử. Kiểm tách bạch dữ liệu thử khỏi dữ liệu nghiệp vụ. Job này giữ quyền đọc mã nguồn và artifact nếu đủ.
3. **Chạy job EXE phát hành song song khi có ứng viên.** Tải EXE từ artifact theo Build Run ID đã ghim. Xác thực SHA-256, SHA nguồn và chính sách đóng gói trước khi mở Setup. Chạy test trên hồ sơ Windows trống. Kiểm kết quả từ executable, UI hoặc dữ liệu ghi trên Windows thay vì suy từ mã nguồn.
4. **Lưu bằng chứng và chạy cổng.** Dùng runner và dữ liệu đã được phép. Đặt thời hạn hợp lý cho từng job. Bất kỳ kết quả bắt buộc nào thiếu, bị bỏ qua hoặc sai SHA khiến lượt chưa đạt. Khi QA và kiểm EXE chạy ở hai lượt khác nhau, ghi rõ hai ID và hai SHA-256. Dùng lệnh như `gh run watch <run-id> --exit-status` để theo dõi lượt chạy và đọc log khi lỗi.
5. **Đăng đúng artifact nếu đã được giao phát hành.** Giữ job công bố tách riêng và chỉ cấp quyền ghi release cho job đó. Nếu công cụ ở phiên làm việc không tải tài sản lên được nhưng repo hỗ trợ job release đã được ủy quyền, dùng job đó để tải, đối chiếu và phát hành từ artifact đã kiểm. Giữ nguyên SHA-256, đối chiếu tag sau công bố và tải lại tệp.

Ghi lại ít nhất các trường sau trong báo cáo ngắn của từng app.

| Trường | Nội dung |
|---|---|
| Nền | Phiên bản, tag, SHA nguồn, SHA-256 EXE nền đã dùng |
| Ứng viên | Phiên bản, SHA nguồn, Build Run ID, artifact ID và SHA-256 EXE |
| Nâng cấp Windows | Run ID, chế độ cấp phép, các từ chối, ca qua giao diện và im lặng, kết quả so dữ liệu và quay về bản nền |
| EXE production | Run ID, SHA-256 đã đo, nguồn gốc, chính sách giấy phép và kết quả UI/cài chưa kích hoạt |
| Phát hành | Kết luận, lý do nếu chặn, tag và SHA-256 tải lại nếu đã đăng |

## Ví dụ đã chạy cho Báo cáo ngày 2.7.9

| Bằng chứng | Kết quả |
|---|---|
| [CI trên SHA `fcd630e`](https://github.com/saoluucvhak-pixel/HAK_BAOCAONGAY/actions/runs/50993410792) | 9 job đạt |
| [Nâng cấp 2.7.8 → 2.7.9 trên Windows bằng khóa thử](https://github.com/saoluucvhak-pixel/HAK_BAOCAONGAY/actions/runs/51062678923) | Giao diện và im lặng đạt, so dữ liệu và Excel/Word/PDF đạt, quay về 2.7.8 đạt |
| [Kiểm đúng EXE production](https://github.com/saoluucvhak-pixel/HAK_BAOCAONGAY/actions/runs/51063967518) | SHA-256 và chứng thực khớp, trình cài mở màn kích hoạt, cài im lặng chưa cấp phép bị từ chối |
| [Bản phát hành](https://github.com/saoluucvhak-pixel/HAK_BAOCAONGAY/releases/tag/installer-v2.7.9-97.1) | Công bố đúng EXE đã đối chiếu, SHA-256 tải lại khớp |

### Mẫu workflow đã dùng

- [Nâng cấp và hồi quy từ hai SHA đã ghim](https://github.com/saoluucvhak-pixel/HAK_BAOCAONGAY/blob/76e395e53b3a03808cf5ce9fcc4b73baba0aad1e/.github/workflows/qa-278-to-279.yml)
- [Kiểm đúng EXE production](https://github.com/saoluucvhak-pixel/HAK_BAOCAONGAY/blob/63deac0e85cbda5472f693753fb700afff9a5b46/.github/workflows/qa-279-exact-exe.yml)
- [Công bố đúng artifact đã kiểm](https://github.com/saoluucvhak-pixel/HAK_BAOCAONGAY/blob/a29cc0bc169e3a4a1acd8cd3cb0fbf30ebaad54c/.github/workflows/publish-pinned-279.yml)

Thay repo, phiên bản, SHA, run ID, đường dẫn test và mã thoát theo app đang xét. Các giá trị của Báo cáo ngày trong mẫu dùng để truy vết lượt 2.7.9.

## Prompt sao chép cho agent

> Áp dụng skill `hak-windows-acceptance` trong repo `saoluucvhak-pixel/HAK_AI_SKILLS` cho repo ứng dụng đang làm việc. Đọc workflow và test có sẵn để xác định bản Stable nền, SHA nguồn ứng viên, artifact và quy tắc phát hành. Tự chạy nâng cấp đúng cặp phiên bản trên Windows bằng dữ liệu giả và khóa thử, kiểm tra cài đè, dữ liệu, báo cáo và quay về bản nền theo phạm vi. Kiểm riêng chính EXE production bằng SHA-256, chứng thực khi có và hành vi kích hoạt khi chưa có giấy phép. Quy trình thường lệ không yêu cầu tôi gửi gói cấp phép. Theo dõi tới kết quả cuối và gửi link bằng chứng. Nếu tôi đã giao quyền phát hành và mọi điều kiện áp dụng đều đạt, hãy đăng đúng EXE đã kiểm và tải lại để xác minh.
