# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Quốc Khánh
- **MSSV:** `2A202603238`
- **Nhóm / Ca:** NguyenGiaHuy — K5-L2, ca chiều (`class-b`)

## Phần việc phụ trách

- **OMS (10 ảnh sửa prelabel):** Sửa nhãn khởi tạo từ `data/prelabels/work_noisy.xml` và kiểm tra đầy đủ đối tượng trên phạm vi `d22_wb11.jpg`–`d22_wb20.jpg` theo seat map `config/seat_maps/zoe_rear.json` (`S3`, `S4`, `S5`) và `docs/GUIDELINE.md`.
- **Pose 17 điểm (4 ảnh lần đầu):** Gán skeleton 17 điểm (ID `1` là mũi; ID chẵn `2–16` bên phải ảnh; ID lẻ `3–17` bên trái ảnh; gắn thuộc tính `seat` trùng với box `person`) trên 4 ảnh `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`.
- **Phối hợp & kiểm tra:** Giữ độc lập với bản gán lần hai của Đoàn Quang Minh đến khi export xong; chuẩn hóa và chạy checker cục bộ trước khi bàn giao XML cho trưởng nhóm (Nguyễn Gia Huy) tổng hợp vào `exports/before/` và đối chiếu QC.

## Đóng góp và kiểm chéo

1. **Sửa toàn bộ lỗi cố ý trong `work_noisy.xml` (`d22_wb11.jpg`–`d22_wb20.jpg`):**
   - `d22_wb11.jpg`: Sửa lỗi layout `seat=S1` → `S3`, bổ sung `belt=not_fastened` cho người ngồi trái ảnh; vẽ bổ sung box `person` còn thiếu ở `S5` (`age=adult`, `belt=not_fastened`, `occluded=1`).
   - `d22_wb12.jpg`: Bổ sung `belt=not_fastened` cho `person` ở `S3`; sửa nhãn thùng carton ở `S5` từ `person` → `item`.
   - `d22_wb13.jpg`: Giữ `child_seat` (`S3`) và `item` (`S5`); vẽ bổ sung box `person` cho em bé sơ sinh nằm trong ghế ở `S3` (`age=child`, `belt=unknown`, `can_review=true`, `occluded=1`).
   - `d22_wb14.jpg`: Xóa 1 box `person` bị trùng lặp ở `S3`, cập nhật `belt=not_fastened`.
   - `d22_wb15.jpg`: Sửa `person` ở `S5` từ `adult` → `child`, bật `can_review=true`, `belt=not_fastened`; vẽ bổ sung `child_seat` bị thiếu ở `S5`; cập nhật `belt=not_fastened` cho `person` ở `S3`.
   - `d22_wb16.jpg`: Đổi nhãn ba lô ở `S3` từ `person` → `item`.
   - `d22_wb17.jpg`: Vẽ bổ sung box `person` cho trẻ ngồi trong ghế trẻ ở `S3` (`age=child`, `belt=not_fastened`, `can_review=true`).
   - `d22_wb18.jpg`: Vẽ bổ sung box `person` cho em bé trong ghế sơ sinh ở `S3` (`age=child`, `belt=not_fastened`, `can_review=true`, `occluded=1`), giữ đủ 2 `child_seat` ở `S3` và `S5`.
   - `d22_wb19.jpg`: Đổi nhãn ba lô ở `S3` từ `person` → `item`; bổ sung `belt=not_fastened` cho `person` ở `S5`.
   - `d22_wb20.jpg`: Vẽ bổ sung box `person` cho trẻ ngồi trong ghế trẻ ở `S5` (`age=child`, `belt=not_fastened`, `can_review=true`).

2. **Gán Pose 17 điểm (`d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`):**
   - `d22_wb08.jpg`: Gán 2 skeleton (`seat=S3` cho trẻ đủ 17 điểm trong khung; `seat=S5` cho người lớn với 2 cổ chân ID `16, 17` ngoài khung đặt `outside=1`).
   - `d22_wb09.jpg`: Gán 1 skeleton (`seat=S5` cho người lớn với 2 gối ID `14, 15` và 2 cổ chân ID `16, 17` đặt `outside=1`).
   - `d22_wb20.jpg`: Gán 1 skeleton (`seat=S5` cho trẻ, đủ 17/17 điểm trong khung).

3. **Ca khó đã giải quyết (`d22_wb13.jpg` — `UNCERTAIN_SCOPE`):**
   - Trong `d22_wb13.jpg`, em bé sơ sinh nằm ngược trong ghế `S3` ở vùng bóng tối rất đậm: ở bài OMS vẫn giữ và vẽ bổ sung box `person` (`age=child`, `belt=unknown`, `can_review=true`) vì không dùng ngưỡng tối để bỏ người; tuy nhiên ở bài Pose không đủ tối thiểu 6 điểm `visible` và mốc đầu rõ ràng nên xác định là ca `UNCERTAIN_SCOPE`, không vẽ skeleton và báo trưởng nhóm ghi nhận để đối chiếu với bản độc lập của Minh.

## Bằng chứng

- **Bản XML đã xuất từ CVAT, làm sạch `<meta>` và bàn giao cho trưởng nhóm:**
  - OMS (10 ảnh `d22_wb11.jpg`–`d22_wb20.jpg`): `work/khanh_handover/khanh_oms_wb11_20.xml` (export từ `khanh_oms_wb11_20.zip`).
  - Pose (4 ảnh `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`): `work/khanh_handover/khanh_pose_wb08_09_13_20.xml` (export từ `class-b-NguyenQuocKhanh-Pose.zip`).
- **Kết quả chạy checker cục bộ (`oms_lab normalize` + `oms_lab check`):**
  - OMS: `n_images: 10`, `n_boxes: 24`, `n_error: 0`, `n_review: 5` (5 cảnh báo `R_PENDING` do bật `can_review=true` trên đúng 5 box `age=child` tại `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`, `d22_wb18.jpg`, `d22_wb20.jpg` — báo cáo lưu tại `reports/khanh_handover_oms/`).
  - Pose: `n_images: 4`, `n_poses: 4`, `n_error: 0`, `n_review: 0` (báo cáo lưu tại `reports/khanh_handover_pose/`).
- **Tệp liên quan trong repo:** `TEAM.md`, `qc/pack_manifest.jsonl`, `qc/review_log.csv`, `report/team/group_report.md`.
