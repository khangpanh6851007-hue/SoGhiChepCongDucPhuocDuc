# V2007 – GOLDEN DIVINE ETERNAL EMPEROR

Website sổ ghi chép Công Đức và Phước Đức, giao diện hoàng kim.

## Triển khai lên GitHub Pages

1. Tạo một repository GitHub mới.
2. Đưa các tệp của website vào thư mục gốc repository:
   - `index.html` — tệp website chính (đổi tên tệp HTML V2007 thành `index.html`).
   - `README.md`
   - `.github/workflows/deploy.yml`
3. Vào **Settings → Pages** và chọn **GitHub Actions** làm nguồn triển khai.
4. Commit và push các tệp lên nhánh `main`.
5. Mở tab **Actions** để theo dõi quá trình triển khai. Khi workflow thành công, website sẽ được xuất bản tại địa chỉ GitHub Pages của repository.

## Tính năng

- Ghi nhận Công Đức và Phước Đức, cộng hoặc trừ.
- Thống kê số dư và tổng số ghi nhận.
- Tìm kiếm, lọc và phân trang nhật ký.
- Sửa hoặc xóa từng ghi nhận.
- Xuất CSV và sao lưu/khôi phục JSON.
- Lưu dữ liệu cục bộ bằng trình duyệt (`localStorage`).

## Lưu ý dữ liệu và bảo mật

- Dữ liệu được lưu trên trình duyệt của thiết bị đang sử dụng; website tĩnh không tự đồng bộ dữ liệu giữa các thiết bị.
- Hãy xuất bản sao JSON định kỳ và trước khi xóa dữ liệu trình duyệt.
- Không đưa thông tin cá nhân nhạy cảm lên repository công khai.
- Cơ chế KEY trong website tĩnh chỉ là lớp giao diện, không phải xác thực an toàn phía máy chủ. Không dùng để bảo vệ dữ liệu bí mật.
- GitHub Pages chỉ lưu trữ và phân phối website tĩnh; workflow này không tạo máy chủ hoặc cơ sở dữ liệu.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```
