# Ephata Office: bản phát hành

Repo này chỉ chứa các bản phát hành của **Ephata Office** cho Windows. Ephata Office được dựng từ [ibisOffice](https://github.com/ibisjp/ibis-office) (ibis inc.), giao diện tiếng Việt và ribbon kiểu Office.

## Cài đặt

1. Mở [bản mới nhất](../../releases/latest).
2. Tải `EphataOffice-<phiên bản>-Setup.exe` rồi chạy. App cài cho riêng người dùng, không cần quyền quản trị.
3. Từ đó app tự báo khi có bản mới (Trợ giúp › Kiểm tra cập nhật).

Mỗi bản phát hành có:

- `EphataOffice-<phiên bản>-Setup.exe`: bộ cài.
- `EphataOffice-<phiên bản>-Windows.zip` và `version.txt`: dành cho bộ tự cập nhật của app.
- Các file `.sha256`: mã kiểm tra.
- `EphataOffice-<phiên bản>-source.zip`: mã nguồn đầy đủ của đúng bản đó.

## Giấy phép

Ephata Office dùng giấy phép AGPL-3.0, như ibisOffice. Mã nguồn tương ứng của mỗi bản nằm trong file `-source.zip` của bản đó. Các thư viện GPUI mà mã nguồn dùng (thư mục `forks/`) là các repo công khai của ibis inc., liệt kê trong `.gitmodules`.

Powered by ibisOffice: https://github.com/ibisjp/ibis-office