# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm em học K5-L2 ca chiều, sử dụng gói `class-b-student.zip`. Bộ bài làm gồm 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg`, kích thước 960 × 640. Trong đó có 8 ảnh cần pose: wb01, wb03, wb04, wb05, wb08, wb09, wb13 và wb20. SHA-256 của 20 JPEG khớp [manifest gói](../../qc/pack_manifest.jsonl).

Seat map áp dụng là `zoe_rear_v1`: S3 ở bên trái ảnh, S4 ở giữa và S5 ở bên phải ảnh. Nhóm xác định ghế theo vị trí hông trên bệ ghế, không dùng vị trí đầu hoặc tâm box. S1 và S2 không quan sát được nên không gán. Các đối tượng trong bài nằm ở S3 hoặc S5; S4 vẫn là ghế hợp lệ dù không có người trong các ảnh này.

Dữ liệu là ảnh cabin tổng hợp từ SVIRO/DFKI, giấy phép CC BY-NC-SA 4.0. JPEG bài làm, prelabel, ZIP và bản export gốc được giữ trên máy, ngoài fork public. Quy tắc được đối chiếu theo [guideline](../../docs/GUIDELINE.md), [quy định dữ liệu](../../docs/DATA_USAGE.md) và [đề bài](../../STUDENT_LAB.md).

## Before/after và ca khó

Khải bàn giao 17 box OMS trên wb01–wb10 và 5 skeleton trên 4 ảnh pose. Khánh bàn giao 24 box OMS trên wb11–wb20 và 4 skeleton trên 4 ảnh pose; wb13 có tên ảnh nhưng chưa có skeleton vì phần đầu chưa xác định được scope. Minh bàn giao bản độc lập gồm 14 box trên 5 ảnh OMS và 4 skeleton trên 3 ảnh pose. Nhóm giữ các bản riêng trước khi reviewer đối chiếu.

Em tổng hợp bản đầu của Khải và Khánh vào `exports/before/`, giữ nguyên nhãn, thuộc tính và tọa độ đã nhận; chỉ bỏ metadata và đánh lại ID ảnh để tránh trùng giữa các tệp. Bản sau sửa nằm trong `exports/after/`. Khi có khác biệt giữa mô tả trong báo cáo cá nhân và XML bàn giao, số liệu tổng hợp được lấy từ XML; quyết định cuối được ghi trong review log.

| Nội dung | Before | After |
|---|---:|---:|
| Ảnh OMS | 20 | 20 |
| Box OMS | 41 | 41 |
| Ảnh pose | 8 | 8 |
| Skeleton | 9 | 10 |
| ERROR của checker | 0 | 0 |
| REVIEW của checker | 8 | 8 |

OMS có 20 person, 15 child_seat và 6 item. Tám box trẻ đều mang `age=child` và `can_review=true`. Bản after có đủ 17 ID ở mỗi skeleton; cả 10 skeleton thỏa điều kiện scope theo các trạng thái điểm đã ghi.

Các ca review chính:

- **wb04, wb05, wb08:** bật `occluded` cho child_seat bị người hoặc thanh xách che. **wb05 và wb13:** bật `occluded` cho person bị che. Giữ nguyên tọa độ box.
- **wb08, trẻ S3:** bản đầu ghi `belt=unknown`, bản Minh ghi `not_fastened`. Giữ unknown vì góc nhìn và tay che chưa cho đủ bằng chứng. Với pose S3 và S5, mắt bên trái ảnh ID 3 chuyển sang occluded, giữ tọa độ bản đầu.
- **wb13, trẻ S3:** bản Khánh chưa có skeleton; bản Minh có đủ 17 ID, gồm 8 visible và 9 occluded. Sau đối chiếu ảnh trẻ nằm trong ghế sơ sinh, bổ sung skeleton của Minh vào bản after. Các mốc đầu giữ occluded, không chuyển thành visible chỉ để đạt scope.
- **wb15, person S3:** hai bản khác cờ occluded. Người bị cắt ở mép ảnh không tự đồng nghĩa bị vật khác che, nên giữ cờ false của bản đầu.
- **wb20, pose S5:** ID 12 khác trạng thái giữa hai bản. Giữ occluded của bản Khánh vì vùng hông bị tay và quần áo che.
- **wb05, pose S3:** bản đầu có 11 visible, 1 occluded nhưng cả 5 mốc đầu đều outside, nên chưa thỏa scope. Mũi ID 1 được đặt occluded tại (288, 433) dựa trên phần đầu còn quan sát được và vị trí thanh xách; giữ 4 mốc đầu còn lại outside. Sau sửa có 11 visible, 2 occluded, 4 outside. Khải đã xác nhận sửa theo thông tin trưởng nhóm ghi nhận.
- **wb03, pose S3:** cổ tay phía phải ảnh ID 10 nằm trong vùng hai người chồng tay, không suy được vị trí đủ tin cậy. Chuyển điểm này từ occluded sang outside, không đổi các điểm còn lại. Khải đã xác nhận sửa.

Đối chiếu OMS độc lập ghép được 14 cặp cùng lớp và ghế, IoU giữa hai lượt là 0,8494–0,9931. Đây là độ đồng thuận giữa người gán, không phải IoU với gold. Pose được ghép theo ảnh, seat và ID điểm, không ghép theo thứ tự node XML. Nhóm không tính tỷ lệ lỗi box, accuracy thuộc tính hoặc PCK khi không có gold của Coach.

## QC và quyết định bàn giao

Phiếu [QC](../../qc/qc_form.csv) giữ đủ 8 câu hỏi và các cột của mẫu. [Review log](../../qc/review_log.csv) có 25 mục: 10 mục đã sửa, 15 mục được giữ lại sau đối chiếu, không còn mục open. Tám REVIEW còn lại của checker đều là `R_PENDING` do giữ can_review của trẻ theo guideline; không tắt cờ để làm giảm cảnh báo.

Nhóm hiện ghi **Hold** cho bước xác nhận export cuối trên CVAT. Bốn XML đã đủ phạm vi, không có metadata, bản after qua kiểm tra schema và đủ liên kết pose–person theo ảnh, ghế. Cả bốn báo cáo cá nhân đã có sau khi cập nhật main. Tuy nhiên bản after được sửa trực tiếp từ XML và chưa được import/export lại qua task chung CVAT, nên câu QC số 8 vẫn là no.

Người sửa cập nhật nhãn theo các mục đã thống nhất trong review log. Người kiểm tra đối chiếu bản trước và sau sửa, kiểm tra thuộc tính, phạm vi ảnh và trạng thái từng điểm pose. Bước lưu và xuất bản cuối trên CVAT cần được xác nhận trước khi chốt bàn giao.

[Kết quả kiểm tra](../../qc/validation_summary.json) ghi số lượng nhãn, SHA-256 của bốn XML, scope từng skeleton và trạng thái hồ sơ. Sau khi xác nhận export cuối, nhóm cập nhật QC, chạy lại kiểm tra và chốt quyết định bàn giao. Coach đối chiếu gold riêng của ca để tính tỷ lệ lỗi và duyệt điều kiện Release.

## Phân công và lệnh chạy lại

Phân công chi tiết nằm trong [TEAM.md](../../TEAM.md). Đóng góp được đối chiếu với các báo cáo do từng thành viên cập nhật:

| Thành viên | Phần việc | Báo cáo cá nhân |
|---|---|---|
| Nguyễn Gia Huy | Tiếp nhận và tổng hợp XML, review, QC, checker, hồ sơ bàn giao | [2A202603215_NguyenGiaHuy.md](2A202603215_NguyenGiaHuy.md) |
| Mai Quang Khải | Vẽ mới OMS wb01–wb10; pose wb01, wb03, wb04, wb05; xác nhận hai ca sửa | [2A202603204_MaiQuangKhai.md](2A202603204_MaiQuangKhai.md) |
| Nguyễn Quốc Khánh | Sửa OMS wb11–wb20; pose wb08, wb09, wb13, wb20; ghi ca wb13 chưa đủ căn cứ ở lượt đầu | [2A202603238_NguyenQuocKhanh.md](2A202603238_NguyenQuocKhanh.md) |
| Đoàn Quang Minh | Gán độc lập 5 ảnh OMS, 3 ảnh pose; cung cấp skeleton wb13 và các bất đồng để đối chiếu | [2A202603228_DoanQuangMinh.md](2A202603228_DoanQuangMinh.md) |

Các lệnh kiểm tra từ gốc repo, dùng Python trong `.venv`:

```powershell
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
.\.venv\Scripts\python.exe -m oms_lab check --input work/before --out reports/before --config config/lab.yaml --fail-on-confirmed-errors
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
.\.venv\Scripts\python.exe -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
.\.venv\Scripts\python.exe -m oms_lab compare --before reports/before --after reports/after --out reports/compare
.\.venv\Scripts\python.exe -m oms_lab strip-metadata
.\.venv\Scripts\python.exe -m oms_lab verify-submission
```

Nếu dùng bản clone mới, cần cài gói class-b trước để có `work/images.jsonl`. Kết quả checker hiện tại của cả hai lượt là 0 ERROR, 8 REVIEW; bản after có thêm một skeleton ở wb13. `verify-submission` kiểm định dạng và schema, không thay cho việc xem ảnh, duyệt bằng chứng hoặc chấm với gold.
