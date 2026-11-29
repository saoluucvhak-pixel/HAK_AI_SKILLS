---
name: hak-electron-security
description: "Rà soát bảo mật ứng dụng Electron offline của HAK (contextIsolation, sandbox, CSP, kênh IPC, đường dẫn tệp, sao lưu/khôi phục). Dùng khi người dùng yêu cầu kiểm tra bảo mật, hardening hoặc review preload/main của ứng dụng Electron."
---

# HAK Electron Security

## Mục đích
Rà soát bảo mật ứng dụng Electron offline.

## Quy trình
1. Kiểm tra contextIsolation, nodeIntegration, sandbox và preload.
2. Rà soát toàn bộ IPC, xác thực/ủy quyền trước khi đọc hoặc ghi dữ liệu.
3. Kiểm tra bảo vệ dữ liệu, lưu mật khẩu, backup và nhật ký.
4. Kiểm tra nội dung HTML động, CSP và phụ thuộc.
5. Đưa ra test khai thác an toàn và bản vá tối thiểu.

## Mẫu chuẩn
Đọc `references/PATTERNS.md` trước khi sửa. Hai module tham chiếu chép nguyên văn từ một app HAK Electron đang dùng:
- `references/ipc-guard.js` — IPC chỉ nhận từ đúng trang app, main tự đăng nhập, phiên hết hạn, khóa khi sai mật khẩu nhiều lần.
- `references/backup-crypt.js` — sao lưu mã hóa AES-256-GCM + scrypt, phát hiện sửa/đảo/cắt cụt.
Khi app đích chưa có, đề xuất port các mẫu này (kèm test) thay vì viết mới từ đầu.

Lưu ý: `ipc-guard.js` có phần cấp quyền theo vai trò của phiên bản cũ. Quy ước tài khoản hiện nay (skill `hak-offline-licensing`) chỉ có cờ quản trị, không có vai trò hay phân quyền chi tiết; khi port, giữ phần kiểm tra nguồn IPC, phiên và khóa sai mật khẩu, đổi phần quyền theo cờ quản trị.

## Ràng buộc
Không ghi log bí mật; không công bố dữ liệu nhân sự.
