# Bài thực hành 12 – Distributed File System

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

Mô phỏng hệ thống tệp phân tán với một server và ba client TCP. Kiểm tra cách mở tệp qua FileHandle, hiệu lực cache và khả năng khôi phục sau khi một DataNode dừng.

## 3. Cách thực hiện

Client gọi LOOKUP qua lớp VFS để nhận FileHandle. Khi mở lại tệp, client kiểm tra thuộc tính trên server ngay cả khi TTL chưa hết. Trong lúc tệp đang mở, cache có thể cũ cho tới khi TTL hết và client kiểm tra lại mtime. Server chia tệp thành các chunk tối đa 64 byte và đặt mỗi chunk trên hai DataNode.

[Báo cáo thiết kế](output/pdf/lab12-design-report.pdf) · [Trạng thái sau sự cố](docs/evidence/demo/cluster/after-failure.json)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12 và thư viện chuẩn. Chạy trong PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 -m dfs_lab
```

Thư mục `runs/` chứa kết quả từng lần chạy. Đối chiếu mã chunk giữa `before-failure.json` và `after-failure.json` trong thư mục cluster của lần chạy.

## 5. Kết quả thực hiện

Client 1 còn đọc bản cũ trong TTL. Sau khi client 2 đóng tệp, client 3 mở lại và thấy nội dung mới. Tệp 390 byte có 7 chunk. Khi DataNode_2 dừng, cả 7 chunk có đủ hai bản sao trên DataNode_1 và DataNode_3. SHA-256 của tệp đọc lại khớp bản gốc.

![FileHandle, cache và phục hồi đủ 7 chunk](screenshots/dfs.png)

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
```

35/35 kiểm thử đạt. Bộ kiểm thử kiểm tra cả trường hợp thiếu hoặc trùng chunk trong kết quả phục hồi.
