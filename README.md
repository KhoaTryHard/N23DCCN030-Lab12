# Bài thực hành 12 – Distributed File System

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Mô tả bài tập

### Bài tập thuộc chương

**Lecture 12 – Distributed File Systems**

Nguồn đề: slide 38–39 của bài giảng và dòng Lecture 12 trong bảng Group 1 - Attendance Labs.

### Đề bài như đã giao

| Mục | Nội dung trong bảng bài tập |
|---|---|
| Lab Assignment Title | Distributed File System (NFS/HDFS) Simulator |
| Language / Stack | Python, Java, or Go (Sockets) |
| Architecture & Core Technical Task | Socket-based VFS/Metadata Server and 3 Clients implementing NFS file handles, Close-to-Open TTL, and HDFS 2x chunks. |
| Key Deliverables | Server & client source code, RPC interaction console trace, design report. |
| Grading Rubric | • NFS File Handle & RPC VFS Lookup Implementation (30%): Opaque file handle generation and VFS path lookup table.<br>• Close-to-Open Caching & TTL Attribute Validation (30%): Client caching with mtime TTL expiration and cache invalidation.<br>• HDFS Chunk Slicing & Replication Recovery (25%): 2x chunk replication across simulated DataNodes and failure recovery.<br>• Code Quality, Documentation & Design Report (15%): Clean socket architecture, trace logs, and concise report. |

Nội dung trên slide:

> **Slide 38 – Practical Programming Lab: Distributed File System (NFS/HDFS) Simulator**
>
> - Assignment Title: Distributed File System (NFS / HDFS Protocol) Simulator.
> - Language Support: Python, Java, or Go.
> - Architecture: Build a socket-based Server process (VFS/Metadata Manager) and 3 Client processes.
>
> **Required Technical Features**
>
> 1. Implement File Handle generation and VFS lookup table.
> 2. Implement Close-to-Open consistency caching with `mtime` TTL validation.
> 3. Implement HDFS 2x Chunk Replication across simulated DataNode storage directories.
> 4. Log client/server RPC interaction traces to terminal console.
>
> **Slide 39 – Sample Console Output Trace**
>
> ```text
> [CLIENT_1] LOOKUP path='/docs/file.txt' -> Obtained FileHandle 0x8F92A1.
> [CLIENT_1] OPEN -> Fetched Attributes (mtime=17000000). Cached locally.
> [CLIENT_2] WRITE FileHandle 0x8F92A1 -> Modified server file (mtime=17000050).
> [CLIENT_1] READ -> TTL expired. Re-validated mtime (17000050 != 17000000). Local cache invalidated!
> [HDFS_MASTER] DataNode_2 failed! Re-replicating Chunk 104 to DataNode_3 (2x restored).
> ```
>
> **Slide 39 – Grading Rubric Breakdown**
>
> - NFS File Handle & RPC VFS Lookup Implementation (30%).
> - Close-to-Open Caching & TTL Attribute Validation Logic (30%).
> - HDFS Chunk Slicing & Replication Recovery (25%).
> - Code Quality, Documentation & Design Report (15%).

### Yêu cầu bằng tiếng Việt

Xây dựng một tiến trình server dùng socket (quản lý VFS và metadata) và ba tiến trình client.

1. Sinh File Handle và bảng tra cứu đường dẫn VFS.
2. Cache theo Close-to-Open, kiểm tra lại `mtime` khi TTL hết hạn.
3. Chia tệp thành chunk, lưu mỗi chunk hai bản trên các thư mục DataNode mô phỏng và phục hồi khi một DataNode lỗi.
4. In trace RPC giữa client và server ra console.

Sản phẩm cần nộp gồm mã nguồn server và client, trace RPC trên console, báo cáo thiết kế.

### Đối chiếu yêu cầu

| Yêu cầu | Vị trí trong repo |
|---|---|
| File Handle, bảng tra cứu VFS | [storage.py](dfs_lab/storage.py) |
| RPC qua socket | [server.py](dfs_lab/server.py), [protocol.py](dfs_lab/protocol.py) |
| Close-to-Open, TTL và mtime | [client.py](dfs_lab/client.py) |
| Chunk hai bản và phục hồi | [before-failure.json](docs/evidence/demo/cluster/before-failure.json), [after-failure.json](docs/evidence/demo/cluster/after-failure.json) |
| Trace trên console | [console.txt](docs/evidence/demo/console.txt), [ảnh](screenshots/dfs.png) |
| Báo cáo thiết kế | [BaoCao_Lab12_N23DCCN030.pdf](report/BaoCao_Lab12_N23DCCN030.pdf) |

## 3. Cách thực hiện

```text
CLIENT_1 ┐                 ┌─ VFS: đường dẫn → FileHandle → metadata
CLIENT_2 ┼── RPC / TCP ──► SERVER
CLIENT_3 ┘                 └─ chunk 64 byte, mỗi chunk hai bản
(cache riêng)                 DataNode_1   DataNode_2   DataNode_3
```

- **FileHandle:** client gọi LOOKUP để đổi đường dẫn lấy handle 64 bit ngẫu nhiên. Các RPC sau chỉ dùng handle.
- **Close-to-Open:** OPEN luôn hỏi `mtime` trên server, kể cả khi TTL chưa hết. WRITE chỉ sửa cache, CLOSE mới gửi lên server.
- **TTL:** khi tệp đang mở, READ dùng cache tới khi hết 3 giây. Sau đó client hỏi lại `mtime` và bỏ cache nếu tệp đã đổi.
- **Phục hồi:** khi một DataNode dừng, server sao chép các chunk chỉ còn một bản sang DataNode đang hoạt động và kiểm tra SHA-256.

[Báo cáo thiết kế](report/BaoCao_Lab12_N23DCCN030.pdf)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12, không cần cài thêm thư viện. Mở PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 -m dfs_lab
```

Lệnh tự khởi động một server và ba client, chạy kịch bản ở slide 39 rồi dừng cả bốn tiến trình. Kết quả từng lần chạy nằm trong thư mục `runs/`.

## 5. Kết quả thực hiện

CLIENT_1 còn đọc bản cũ trong TTL. Sau khi CLIENT_2 đóng tệp, CLIENT_3 mở lại và thấy ngay nội dung mới. Khi TTL hết, CLIENT_1 thấy `mtime` đã đổi và bỏ cache.

Tệp 390 byte được chia thành 7 chunk. Khi DataNode_2 dừng, cả 7 chunk được phục hồi đủ hai bản trên DataNode_1 và DataNode_3. Nội dung đọc lại khớp SHA-256.

![FileHandle, cache và phục hồi đủ 7 chunk](screenshots/dfs.png)

[Trạng thái trước sự cố](docs/evidence/demo/cluster/before-failure.json) · [Trạng thái sau sự cố](docs/evidence/demo/cluster/after-failure.json)

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
```

30/30 kiểm thử đạt, gồm trường hợp kết quả phục hồi bị thiếu hoặc trùng chunk.
