---
name: hak-offline-licensing
description: Triển khai cấp phép offline cho repo khác. App HAK dùng HAK v4 (HAK4./HAKA4., .haksetup) khi người dùng xác nhận là app HAK; repo ngoài HAK chỉ khi đồng ý đề xuất thì tạo giấy phép riêng và HTML cấp phép riêng, không dùng khóa HAK.
---

# Cấp phép offline HAK v4 cho app HAK

> Quy trình đầy đủ (kiểm tra → cài đặt → quản lý tài khoản → phục hồi mật khẩu, bảng lỗi, kiểm thử, bàn giao): `docs/QUY_TRINH_CAI_DAT_VA_PHUC_HOI_TAI_KHOAN.md` trong HAK_AI_AGENT_CONTROL_CENTER. Đọc tài liệu này trước khi triển khai.

## Điều kiện dùng
- **Chỉ dùng khi người dùng xác nhận repo đích là ứng dụng của HAK.** Repo khác: không kiểm tra, không hỏi, không tạo.
- **Không áp dụng cho HAK_AI_AGENT_CONTROL_CENTER và HAK_AI_SKILLS** (kể cả phần tài khoản người dùng); hai repo này chỉ chứa công cụ và hướng dẫn.
- Control Center tự kiểm tra repo đích (`src/licensing-audit.js`); nếu thiếu, nó hỏi người dùng tên hiển thị và mã app trước khi tạo.

## Nguồn chuẩn
- Khóa công khai Ed25519: `config/licensing/HAK-PublicKey.jwk` trong HAK_AI_AGENT_CONTROL_CENTER. SHA-256 của 32 byte giải mã `x` phải là `d30874bfa60984599b21222284e9b1a14bcd41146f947771531b99b3cf07b34a`. Nhúng khóa vào Setup và app chính; dùng lại qua mọi phiên bản.
- Mã giao thức tham chiếu: HAK_BAOCAONGAY tag `installer-v2.6.0-16.1`, `desktop-app/licensing/LicenseProtocol.cs`, `Program.cs`, `HAK-CapPhep.html`.
- Mẫu Node chạy được: `templates/hak-licensing/node` trong HAK_AI_AGENT_CONTROL_CENTER, kèm `docs/HAK_LICENSING.md`.

## Các bước
1. Đọc repo: hệ điều hành, ngôn ngữ, màn hình khởi động, cách đóng bộ cài. Lấy tên hiển thị từ cấu hình đóng gói (ví dụ `build.productName`). Chốt mã app ổn định `com.hakgroup.<ma-app>` (`com.hakgroup.baocaongay` dành cho Báo cáo ngày). Gửi HAK đúng cặp mã app → tên để thêm vào `productNames` của HTML quản trị. Không tự sửa HTML dùng chung; ghi rõ mọi thay đổi cần HAK cập nhật.
2. Mỗi phiên yêu cầu mới: nonce 16 byte từ bộ sinh số ngẫu nhiên mật mã, cặp X25519 mới. Mã máy = Base64URL 16 byte đầu của SHA-256(`"hak-device-v1\n" + mã định danh hệ điều hành + "\n" + số seri phần cứng`); Windows: MachineGuid + BaseBoard/UUID/ổ đĩa 0, nền tảng khác dùng định danh ổn định tương đương. Hiện tên app và nút sao chép mã. Giữ mã yêu cầu và khóa riêng X25519 trên máy.
3. Mã yêu cầu: `HAK4.` + Base64URL không đệm của JSON UTF-8 `{product,machine,nonce,key}` (machine, nonce 16 byte; key 32 byte). Dùng nguyên chuỗi đầy đủ làm đầu vào ký, salt và AAD.
4. Yêu cầu **cả** mã `HAKA4.` và file `.haksetup` (`haksetup-ed25519-v4`). Xác minh: chữ ký mã phản hồi trên UTF-8 `"hak-unlock-v4\n" + HAK4…`; chữ ký file trên UTF-8 `"hak-setup-v4\n" + body` gốc. Đối chiếu chính xác yêu cầu còn chờ, mã app, mã máy, hạn dùng (`issuedAt <= now < expiresAt`). Giải mã X25519 → HKDF-SHA256 (salt = HAK4 đầy đủ, info `hak-company-v4`) → AES-256-GCM (AAD = HAK4 đầy đủ). Chỉ dùng thư viện mật mã chuẩn. Base64URL phải chặt (không đệm, tái mã hóa phải khớp).
5. App chỉ cần kích hoạt chấp nhận cấu hình `{}`. Trường riêng của app phải báo HAK để bổ sung vào HTML dùng chung.
6. Lưu bằng vùng bảo vệ của hệ điều hành (Windows DPAPI CurrentUser, macOS Keychain hoặc tệp mã hóa theo thiết bị, Linux tệp 0600 mã hóa theo thiết bị). Kiểm tra lại chữ ký, mã app, mã máy và hạn dùng trước mỗi lần chạy; mọi lối mở trực tiếp phải qua kiểm tra. Cài lại cần yêu cầu mới. Giữ nguyên chức năng hiện có. Giữ `.hakkey` và mật khẩu ở máy quản trị HAK.
7. Tài khoản người dùng, chọn khi cài (hoặc lần chạy đầu): **1 người sử dụng** = bấm Bỏ qua, đăng nhập không cần tài khoản/mật khẩu, bật tài khoản sau trong Cấu hình; **sử dụng tài khoản đăng nhập** = bắt buộc tạo tài khoản + mật khẩu (băm scrypt/argon2), hỗ trợ **một hoặc nhiều tài khoản**: tài khoản đầu là quản trị, chỉ quản trị thêm/xóa/đổi mật khẩu, không có vai trò khác, luôn còn ít nhất một quản trị; khóa tạm khi nhập sai tính riêng từng tên đăng nhập; chuyển sang không dùng tài khoản phải nhập đúng user/mật khẩu của một quản trị. Bỏ phân quyền và chức năng tạo tài khoản cũ. Mẫu: `account-store.js`, `access.js`.
8. Kiểm thử bằng khóa thử (không dùng khóa thử trong bản phát hành): thành công, máy khác, mã app khác, yêu cầu cũ, hết hạn, sửa chữ ký hoặc file, thiếu HAKA4 hoặc file, chạy trực tiếp khi chưa kích hoạt, mở lại sau khởi động; cả hai chế độ tài khoản, sai mật khẩu, tắt tài khoản khi nhập sai. Chỉ sửa mã, không phát hành. Báo rõ bước đã chạy, kết quả và phần HAK cần xác nhận trên máy thật.
9. Bàn giao: URL repo, tên hiển thị, mã app, các file sửa, cách chạy kiểm thử, commit hoặc PR, cặp mã app → tên.

## Repo ngoài HAK (giấy phép riêng, không liên quan HAK)
Chỉ khi người dùng đồng ý đề xuất. Không dùng khóa công khai, mã `HAK4.`/`HAKA4.`, miền ký, đuôi file hay HTML của HAK.
- Mã app `com.<nha-phat-hanh>.<ma-app>` (không dùng không gian tên HAK); tên hiển thị lấy từ cấu hình đóng gói.
- Từ HAK_AI_AGENT_CONTROL_CENTER chạy `node scripts/scaffold-standalone-licensing.mjs --name "<Tên>" --id com.<nha>.<app> --out <repo đích>`: sinh giao thức với tiền tố, miền ký và định dạng riêng, màn kích hoạt, chọn tài khoản, và `tools/<nha>-license-issuer.html`.
- HTML cấp phép riêng chạy offline: tạo khóa Ed25519 riêng, giữ bản sao lưu mã hóa `.<nha>key` và mật khẩu ở máy quản trị (không commit), xuất khóa công khai lưu thành `src/licensing/issuer-public-key.jwk`. Chưa có khóa công khai thì app từ chối kích hoạt.
- Tích hợp vào luồng khởi động thật, chọn 1 người dùng/tài khoản khi cài, bỏ phân quyền cũ, kiểm thử từ chối bằng khóa thử, mở PR; không phát hành.

## Phục hồi mật khẩu quản trị bằng giấy phép
Dùng khi app đã có cấp phép v4 và chế độ tài khoản mà chưa có đường phục hồi. Control Center hỏi khi kiểm tra repo; chỉ làm khi người dùng đồng ý. Prompt đầy đủ: [references/PROMPT_PHUC_HOI_BANG_GIAY_PHEP.md](references/PROMPT_PHUC_HOI_BANG_GIAY_PHEP.md) (điền `<owner>/<repo>`, tên hiển thị, mã app).
- Dùng lại luồng yêu cầu → phản hồi → file của giao thức; không viết lại mật mã. Yêu cầu mới mỗi lần (nonce + X25519 mới + mã máy tính lại); chấp nhận khi cả `HAKA4.` và file đạt, đúng yêu cầu đang chờ, mã app, mã máy, hạn dùng.
- Mã phục hồi 32 byte, chỉ trong bộ nhớ tiến trình chính, hết hạn 10 phút, dùng một lần, mất hiệu lực khi bắt đầu phiên mới. Kênh `recover.*` nằm ở tầng cổng cấp phép, tách khỏi kênh API nghiệp vụ.
- Chỉ khi tài khoản đăng nhập đang bật; đặt lại mật khẩu đúng một tài khoản quản trị do người dùng chọn (danh sách chỉ gồm quản trị, chỉ hiện sau khi file hợp lệ), giữ nguyên các tài khoản khác, mở khóa, hủy phiên, mật khẩu ≥ 8 ký tự nhập hai lần; giấy phép mới chỉ thay cũ sau khi thành công; nhật ký `AUTH_RESET_BY_LICENSE` không chứa bí mật; giữ biến môi trường dự phòng nếu đã có.
- Kiểm thử bắt buộc: đúng; từ chối đúng lý do (`signature`/`request`/`device`/`expired`/`invalid`/`decrypt`) cho khóa khác, phản hồi của yêu cầu khác, file yêu cầu cũ, máy khác, mã app khác, hết hạn, sửa file/mã, file > 32 KB, tải trọng không phải đối tượng, Base64URL không chuẩn; mã dùng một lần/hết hạn/mất hiệu lực; giấy phép đang dùng không mất khi thất bại. Đối chiếu giao thức bằng chính hàm `createSetup` của HTML quản trị.
- Bài học: Windows lưu bằng DPAPI CurrentUser trực tiếp (không `safeStorage`); mã máy có timeout đủ dài và thử lại một lần; smoke dùng thư mục dữ liệu riêng; script nghiệm thu in chẩn đoán; không biến môi trường hay cờ nào đổi khóa công khai ở bản phát hành.

### Checklist rà soát repo khác
(a) có chế độ tài khoản mà không có đường phục hồi → cảnh báo; (b) lưu giấy phép bằng `safeStorage` trên Windows → cảnh báo; (c) bản phát hành chứa `policy.qa.json` hoặc lệnh `--qa-*` → chặn; (d) smoke dùng lại thư mục dữ liệu → cảnh báo; (e) script nghiệm thu không in chẩn đoán → cảnh báo.

### Mẫu bàn giao cho HAK
"Mã app → tên cần thêm vào `productNames`"; "không cần đổi tải trọng `{}`"; "cần xác minh người xin phục hồi qua kênh khác trước khi cấp" (yêu cầu giống yêu cầu kích hoạt thông thường trong HTML quản trị).

## Thông tin công ty từ giấy phép và đối chiếu mã số thuế
- **Nguồn duy nhất là giấy phép (capphep).** Thông tin công ty là đối tượng phẳng `{TenCty, MST, DiaChi, SDT, ...}` trong phần cấu hình mã hóa của file cấp phép (đúng dạng Báo cáo ngày). App chỉ đọc, không có chỗ sửa. Mỗi lần đổi thông tin phải cấp lại mã yêu cầu, mã phản hồi và file. Mã số thuế (MST: 10 số, hoặc 10 số-3 số) là khóa nhận diện công ty; bỏ khoảng trắng và dấu chấm khi so sánh.
- **Cài đặt có hai kiểu bắt buộc chọn:** *Cài mới* (thông tin công ty trong app đúng như giấy phép; từ chối nếu máy đang có dữ liệu của công ty khác, nêu rõ hai MST) và *Cập nhật thay đổi* (đối chiếu MST với dữ liệu gắn trên máy và dữ liệu app; khớp thì thay thông tin theo giấy phép và giữ dữ liệu, không khớp thì từ chối).
- **Đối chiếu MST ở ba chỗ:** khi cài/cập nhật; khi phục hồi mật khẩu quản trị (MST của file cấp phép phải khớp dữ liệu trên máy và dữ liệu app, nếu không thì không đổi mật khẩu); và **mỗi lần mở app**, so MST giấy phép với công ty gắn trên máy lúc cài và công ty trong dữ liệu của chính app. Không khớp thì khóa app, hiện màn kích hoạt kèm **lý do rõ ràng** và đề nghị cấp phép lại.
- Mẫu: `company.js`, `gate.js` (`complete({mode})`, `dataCompany`, `requireCompany`), `recovery.js`, `web/activate.*` trong `templates/hak-licensing/node` của HAK_AI_AGENT_CONTROL_CENTER. App chỉ cần kích hoạt: `requireCompany:false` và cấu hình `{}`.
- Kiểm thử bắt buộc: cài mới lấy đúng thông tin giấy phép; cài mới đè công ty khác bị từ chối; cập nhật cùng MST đổi thông tin, khác MST bị từ chối; phục hồi mật khẩu với MST khác bị từ chối; mỗi lần mở app đối chiếu với dữ liệu gắn trên máy và dữ liệu app; giấy phép không có công ty bị từ chối khi `requireCompany`. Mỗi từ chối đúng mã lý do (`company-mismatch`, `company-conflict`, `company-unbound`, `company-missing`, `install-mode`).
- Bàn giao cho HAK: tải trọng công ty là đối tượng phẳng; app mới cần công ty thì HTML quản trị dùng chung phải cho nhập và cấp ít nhất `TenCty` và `MST`. Đây là thay đổi (nếu có) trên HTML dùng chung, HAK cập nhật.

## Các chức năng của quy trình kiểm tra cài đặt và phục hồi
Khi Control Center kiểm tra một repo, kết quả báo riêng: **cài đặt cấp phép** (`licenseInstall`), **1 hoặc nhiều tài khoản** (`accountChoice`, `multiAccount`), **phục hồi mật khẩu** (`passwordRecovery`) và **gắn thông tin công ty, đối chiếu mã số thuế** (`companyBinding`). Thiếu chức năng nào thì hỏi và nâng cấp đúng phần đó, chỉ khi người dùng đồng ý.
