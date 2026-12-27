# V2007 – GOLDEN DIVINE ETERNAL EMPEROR

## Thông tin website

- **Dành riêng cho:** Nguyễn Duy Khang
- **Tên thường gọi:** Cọp
- **Trạng thái hiển thị:** PHÊ DUYỆT

Website sổ ghi chép Công Đức và Phước Đức với giao diện hoàng kim.

## Triển khai lên GitHub Pages

1. Tạo repository GitHub.
2. Đổi tên tệp website V2007 thành `index.html` và đặt tại thư mục gốc.
3. Đặt `README.md` tại thư mục gốc.
4. Đặt workflow tại `.github/workflows/deploy.yml`.
5. Trong **Settings → Pages**, chọn **GitHub Actions** làm nguồn triển khai.
6. Push các tệp lên nhánh `main`, sau đó kiểm tra tab **Actions**.

## Tính năng

- Ghi nhận Công Đức và Phước Đức, cộng hoặc trừ.
- Thống kê số dư và tổng số ghi nhận.
- Tìm kiếm, lọc và phân trang nhật ký.
- Sửa hoặc xóa từng ghi nhận.
- Xuất CSV, sao lưu và khôi phục JSON.
- Lưu dữ liệu cục bộ bằng trình duyệt (`localStorage`).

## Lưu ý

- Dữ liệu được lưu trên trình duyệt của thiết bị hiện tại, không tự đồng bộ giữa các thiết bị.
- Nên xuất bản sao JSON định kỳ.
- Không đưa thông tin cá nhân nhạy cảm vào repository công khai.
- KEY được kiểm tra ở phía trình duyệt, không phải cơ chế xác thực an toàn phía máy chủ.
- Dòng “PHÊ DUYỆT” là nội dung hiển thị do người quản lý website cung cấp, không phải xác nhận pháp lý hoặc chứng nhận của GitHub.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```
