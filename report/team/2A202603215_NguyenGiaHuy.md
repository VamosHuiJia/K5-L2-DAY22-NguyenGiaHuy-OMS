# Báo cáo cá nhân Day 22 OMS

- Họ tên: Nguyễn Gia Huy
- MSSV: 2A202603215
- Lớp và ca: K5-L2, ca chiều, class-b

## Phần việc phụ trách

Em phụ trách điều phối, tiếp nhận export của Khải, Khánh và Minh, tổng hợp XML, kiểm tra chất lượng và chuẩn bị hồ sơ bàn giao. Phạm vi kiểm tra gồm 20 ảnh OMS, 8 ảnh pose và các ảnh được gán độc lập theo đề. Nhãn gốc do các thành viên phụ trách thực hiện; phần của em tập trung vào đối chiếu và tổng hợp kết quả.

## Đóng góp và kiểm chéo

Em tổng hợp bản đầu của Khải và Khánh thành `exports/before/oms.xml` và `exports/before/pose.xml`, giữ nguyên nhãn và tọa độ. Bản độc lập của Minh được giữ riêng trong `work/independent/`. Khi đối chiếu, box được ghép theo ảnh, lớp và ghế; pose được ghép theo ảnh, ghế và ID điểm.

Qua kiểm tra, bản pose của Khánh thiếu skeleton ở wb13 trong khi bản Minh có một skeleton S3 đủ 17 ID. Skeleton này được bổ sung vào bản after sau khi đối chiếu ảnh. Các sửa đổi khác gồm 5 cờ occluded của box và trạng thái mắt ID 3 trên hai skeleton wb08. Tổng số box giữ nguyên là 41, số skeleton tăng từ 9 lên 10.

Em giữ `belt=unknown` cho trẻ ở wb08 vì chưa đủ bằng chứng để đổi sang not_fastened. Khải đã xác nhận việc sửa hai ca pose wb05 và wb03. Ở wb05, mũi ID 1 bị thanh xách che nên được đặt occluded dựa trên phần đầu còn quan sát được, giúp skeleton thỏa điều kiện scope. Ở wb03, cổ tay phía phải ảnh của người S3 không suy được vị trí đủ tin cậy nên ID 10 được chuyển sang outside. Bản before được giữ nguyên; nội dung và lý do sửa nằm trong review log.

Phiếu QC giữ đủ 8 câu hỏi, có bằng chứng và người kiểm. Review log có 25 mục: 10 mục đã sửa và 15 mục được giữ lại sau đối chiếu, không còn mục open. Checker của bản đầu và bản sau đều có 0 ERROR, 8 REVIEW; tám REVIEW là cờ can_review của trẻ và được giữ theo guideline. Cả 10 skeleton của bản after đều thỏa scope theo trạng thái điểm đã ghi.

Bản after hiện được tổng hợp và sửa từ XML, còn bước xác nhận lưu và xuất bản cuối trên CVAT. Với vai trò người kiểm tra, em giữ quyết định Hold cho đến khi bước này hoàn tất; không dùng kết quả 0 ERROR để kết luận mọi tọa độ đều đúng với gold. Sau khi cập nhật main, em đã đọc đủ báo cáo do các thành viên tự viết và tổng hợp [báo cáo nhóm](group_report.md), đối chiếu các mô tả với XML và review log.

## Bằng chứng

- [TEAM.md](../../TEAM.md): danh sách thành viên và phân công.
- [Phiếu QC](../../qc/qc_form.csv): đủ 8 câu hỏi, giữ nguyên cột và nội dung câu hỏi.
- [Review log](../../qc/review_log.csv): 25 mục; gồm các thay đổi ở wb04, wb05, wb08, wb13 và hai ca wb05, wb03 đã sửa, có xác nhận của Khải do trưởng nhóm ghi nhận.
- [OMS sau review](../../exports/after/oms.xml) và [pose sau review](../../exports/after/pose.xml): 20 ảnh OMS, 8 ảnh pose, 41 box và 10 skeleton.
- Kết quả checker trên máy: `reports/before/summary.json`, `reports/after/summary.json` và `reports/compare/compare.json`.

Các lệnh em dùng để chuẩn hóa và kiểm tra kết quả, chạy từ gốc repo:

```powershell
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
.\.venv\Scripts\python.exe -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
.\.venv\Scripts\python.exe -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
.\.venv\Scripts\python.exe -m oms_lab compare --before reports/before --after reports/after --out reports/compare
```
