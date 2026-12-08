# Nhóm Day 22 OMS

## Thông tin nhóm

- Tên nhóm: NguyenGiaHuy
- Level và ca: K5-L2, ca chiều
- Mã gói đề: `class-b` — đã nhận và cài `class-b-student.zip` ngày 08/12/2026. Manifest xác nhận 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg`, kích thước 960 × 640; 8 ảnh cần pose và 10 ảnh có prelabel để sửa.
- Kiểm tra dữ liệu: SHA-256 của 20 JPEG khớp manifest; preflight không báo lỗi. Manifest bài nộp: `qc/pack_manifest.jsonl`; manifest chạy checker: `work/images.jsonl`.
- URL fork: https://github.com/VamosHuiJia/K5-L2-DAY22-NguyenGiaHuy-OMS

## Thành viên

| STT | Họ tên | MSSV | Vai trò và phần việc |
|---:|---|---|---|
| 1 | Nguyễn Gia Huy | 2A202603215 | Trưởng nhóm, reviewer: điều phối, kiểm quyền CVAT và đúng gói class-b; đối chiếu bản đầu với bản gán độc lập; quản lý QC, review log, checker, báo cáo nhóm và bàn giao. |
| 2 | Mai Quang Khải | 2A202603204 | Gán OMS lần đầu trên w01–w10; gán pose lần đầu trên w01, w03, w04, w05; sửa phần phụ trách theo review và ghi bằng chứng. |
| 3 | Nguyễn Quốc Khánh | 2A202603238 | Sửa OMS từ prelabel trên w11–w20; gán pose lần đầu trên w08, w09, w13, w20; sửa phần phụ trách theo review và ghi bằng chứng. |
| 4 | Đoàn Quang Minh | 2A202603228 | Gán OMS độc lập lần hai trên w08, w11, w13, w15, w17; gán pose độc lập lần hai trên w08, w13, w20; export và bàn giao bản riêng cho reviewer. |


Nhóm có 4 thành viên. Giữ nguyên các cột để lệnh tự kiểm đối chiếu MSSV. Phân công trên là kế hoạch; cập nhật theo đóng góp thực tế khi hoàn thành.

## Bộ file đã chuẩn bị cho từng người

Các thư mục và ZIP dưới đây chỉ dùng nội bộ trên máy lab, nằm trong `work/` được Git bỏ qua. Không đưa ảnh hoặc prelabel lên fork public. ZIP chứa ảnh, cấu hình nhãn, seat map, guideline, giấy phép và file `HUONG_DAN.txt` của từng người.

| Thành viên | Thư mục cục bộ | OMS | Pose | Prelabel |
|---|---|---|---|---|
| Huy | `work/assignments/NguyenGiaHuy/` | Đủ 20 ảnh để tạo task chính và review | Đủ 8 ảnh để tạo task chính | Có, dùng upload vào task OMS chính |
| Khải | `work/assignments/MaiQuangKhai/` | wb01–wb10: vẽ mới | wb01, wb03, wb04, wb05 | Không cần |
| Khánh | `work/assignments/NguyenQuocKhanh/` | wb11–wb20: sửa prelabel | wb08, wb09, wb13, wb20 | Có, nhãn khởi tạo có lỗi |
| Minh | `work/assignments/DoanQuangMinh/` | wb08, wb11, wb13, wb15, wb17: gán độc lập từ ảnh | wb08, wb13, wb20: gán độc lập từ ảnh | Không có |

Mỗi người có một ZIP cùng tên trong `work/assignments/`, ví dụ `work/assignments/MaiQuangKhai.zip`. `wb01` trong bảng là file `d22_wb01.jpg`, tương tự các ảnh khác.

### Tạo task và giao job

1. Huy tạo task `class-b-NguyenGiaHuy-OMS` từ 20 JPEG trong `work/assignments/NguyenGiaHuy/OMS/`, dùng `config/cvat_oms_labels.json`; segment size 5, overlap 0. Upload `data/prelabels/work_noisy.xml` rồi kiểm ảnh wb11 để xác nhận prelabel hiện đúng.
2. Nếu ảnh được sắp tăng dần theo tên, 4 job OMS tương ứng wb01–wb05, wb06–wb10, wb11–wb15, wb16–wb20. Giao 2 job đầu cho Khải, 2 job sau cho Khánh; luôn kiểm tên ảnh trước khi giao.
3. Huy tạo task `class-b-NguyenGiaHuy-Pose` từ 8 JPEG trong `work/assignments/NguyenGiaHuy/Pose/`, dùng `config/cvat_pose_labels.json`; segment size 4, overlap 0. Giao job gồm wb01, wb03, wb04, wb05 cho Khải; job gồm wb08, wb09, wb13, wb20 cho Khánh.
4. Tạo hai task riêng cho Minh: `class-b-NguyenGiaHuy-Independent-OMS` (5 ảnh trong thư mục OMS của Minh) và `class-b-NguyenGiaHuy-Independent-Pose` (3 ảnh trong thư mục Pose của Minh). Cả hai bắt đầu từ ảnh trống, dùng đúng cấu hình nhãn tương ứng, không upload prelabel hoặc bản gán đầu.
5. Các thư mục ảnh của Khải/Khánh dùng để biết đúng phạm vi và đối chiếu; hai người làm trên job trong task chính do Huy tạo. Bốn XML nộp bài phải export ở cấp task chính để đủ 20 ảnh OMS và 8 ảnh pose, không lấy export của một job làm bản nộp tổng.
6. Giữ bản export độc lập của Minh trong `work/independent/`. Huy chỉ bắt đầu đối chiếu sau khi bản đầu của task chính và bản độc lập đều đã export. Không đặt bản độc lập vào `exports/before/` hoặc `exports/after/`.

### Trạng thái chuẩn bị

- Đã cài môi trường Python tại `.venv/`, dependency và gói class-b; giữ nguyên manifest demo/calibration của starter.
- Đã nhận export lần đầu của Khải, Khánh và bản độc lập của Minh; tổng hợp đủ 20 ảnh OMS và 8 ảnh pose vào `exports/before/`. Sau review, `exports/after/` có 41 box và 10 skeleton; checker báo 0 ERROR, 8 REVIEW do giữ can_review của trẻ.
- Phiếu QC và review log đã được điền, giữ nguyên câu hỏi và cột của mẫu. Đã cập nhật main và có đủ bốn báo cáo cá nhân; báo cáo của Khải, Khánh và Minh được giữ nguyên theo bản từng thành viên tự viết. Huy đã tổng hợp báo cáo nhóm từ các báo cáo, XML và review log.
- Hai ca pose wb05 và wb03 đã được sửa; trưởng nhóm xác nhận Khải đã xác nhận cả hai. Review log không còn mục open. Hồ sơ cục bộ đủ và đã qua verify-submission. Người sửa và người kiểm tra cần xác nhận bước lưu, xuất bản cuối trên CVAT để hoàn tất QC số 8; quyết định hiện tại là Hold. Chưa commit hoặc push phần cập nhật báo cáo nhóm này.

## Phạm vi ảnh và cách phối hợp

- Trong tài liệu này, `w01`–`w20` tương ứng `d22_wb01.jpg`–`d22_wb20.jpg` của ca chiều. Giữ nguyên tên và kích thước ảnh được cấp.
- Cả nhóm cùng xem 4 ảnh calibration, thống nhất seat map, lớp nhãn, belt và quy tắc pose trước khi làm bài chính. Ghi chú calibration giữ nội bộ, không nộp.
- Task OMS có 20 ảnh, segment size 5, overlap 0: Khải phụ trách phạm vi w01–w10; Khánh phụ trách w11–w20. Kiểm thứ tự và tên ảnh thực tế trước khi giao job.
- Task Pose có 8 ảnh, segment size 4, overlap 0: Khải phụ trách w01, w03, w04, w05; Khánh phụ trách w08, w09, w13, w20. Mỗi người đủ scope trong guideline cần một skeleton 17 điểm, kể cả trẻ.
- Minh dùng task riêng và gán lại từ ảnh gốc, không xem nhãn của Khải/Khánh hoặc dùng prelabel cho lượt độc lập. Hai bên giữ bản riêng, không xem bản của nhau cho đến khi cả hai đã export.
- Huy đối chiếu ảnh gốc và các bản gán, ghi bất đồng cùng lý do xử lý; người phụ trách sửa nhãn, Huy kiểm lại trước khi xuất bản cuối.

## Trách nhiệm theo mốc

| Mốc | Người phụ trách | Việc cần hoàn thành |
|---|---|---|
| CP1 — Setup và calibration | Huy điều phối; cả nhóm tham gia | Gói B đã cài và preflight đã qua. Tiếp theo: tạo task, kiểm quyền sửa/export và thống nhất guideline trên ảnh calibration. |
| CP2 — Gán lần đầu và độc lập | Khải, Khánh, Minh; Huy hỗ trợ export | Hoàn thành đúng phạm vi; giữ bản độc lập riêng. Lưu bản đầu của nhóm vào `exports/before/oms.xml` và `exports/before/pose.xml` trước khi reviewer sửa. |
| CP3 — Review và sửa | Huy chủ trì; cả nhóm đối chiếu và sửa | Điền đủ 8 mục trong `qc/qc_form.csv`; ghi từng vấn đề vào `qc/review_log.csv` với người kiểm, lý do và trạng thái. Xuất hai XML vào `exports/after/`, chạy checker và so sánh before/after. |
| CP4 — Bàn giao | Huy tổng hợp; từng thành viên hoàn thiện báo cáo | Hoàn thành báo cáo nhóm/cá nhân, đề xuất Release/Hold/Rework có căn cứ; chạy `strip-metadata` và `verify-submission`; kiểm file được stage, commit/push và tạo tag `day22-submission`. |

## Báo cáo và nộp bài

- Huy tổng hợp [báo cáo nhóm](report/team/group_report.md) và liên kết bằng chứng QC. Khải, Khánh và Minh cung cấp tên ảnh, mã annotation, lỗi đã sửa và kết quả đối chiếu trong phần mình phụ trách.
- Mỗi thành viên sao chép [mẫu báo cáo cá nhân](report/team/MSSV_HoTen.md) và viết theo đóng góp thực tế:
  - Huy: `report/team/2A202603215_NguyenGiaHuy.md`.
  - Khải: `report/team/2A202603204_MaiQuangKhai.md`.
  - Khánh: `report/team/2A202603238_NguyenQuocKhanh.md`.
  - Minh: `report/team/2A202603228_DoanQuangMinh.md`.
- Giữ nguyên `qc/pack_manifest.jsonl` do lệnh cài gói tạo. Giữ JPEG bài làm, ZIP, prelabel và thông tin đăng nhập trên máy, ngoài fork public.
- Trưởng nhóm kiểm đủ thành viên, báo cáo và tag bằng cửa sổ chưa đăng nhập GitHub. Mỗi thành viên tự nộp cùng URL fork public của nhóm tại mục Day 22 trên LMS, theo hạn lớp công bố.
