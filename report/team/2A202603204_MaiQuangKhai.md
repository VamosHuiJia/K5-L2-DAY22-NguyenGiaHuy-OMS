# Báo cáo cá nhân Day 22 OMS — Mai Quang Khải (2A202603204)

## Phần việc phụ trách

- **Gói dữ liệu:** `class-b` (ca chiều, K5-L2, camera hàng sau `sviro_zoe_rear`, seat map `config/seat_maps/zoe_rear.json`).
- **OMS lần đầu (`d22_wb01.jpg` – `d22_wb10.jpg`, 10 ảnh vẽ mới):**
  - `d22_wb01.jpg`: 1 `person` (`seat=S3`, `age=adult`, `belt=not_fastened`, `can_review=false`, `occluded=1`).
  - `d22_wb02.jpg`: 1 `person` (`seat=S5`, `age=adult`, `belt=not_fastened`, `can_review=false`, `occluded=1`).
  - `d22_wb03.jpg`: 2 `person` (`seat=S3` và `seat=S5`, `age=adult`, `belt=not_fastened`, `can_review=false`, `occluded=1`).
  - `d22_wb04.jpg`: 1 `person` (`seat=S3`, `age=child`, `belt=unknown`, `can_review=true`, `occluded=0`) + 1 `child_seat` (`seat=S3`, `occluded=1`).
  - `d22_wb05.jpg`: 1 `person` (`seat=S3`, `age=child`, `belt=unknown`, `can_review=true`, `occluded=1`) + 1 `child_seat` (`seat=S3`, `occluded=1`).
  - `d22_wb06.jpg`, `d22_wb07.jpg`: mỗi ảnh 1 `child_seat` trống (`seat=S3`, `occluded=1`).
  - `d22_wb08.jpg`: 1 `person` (`seat=S3`, `age=child`, `belt=not_fastened`, `can_review=true`, `occluded=0`), 1 `child_seat` (`seat=S3`, `occluded=1`), 1 `person` (`seat=S5`, `age=adult`, `belt=not_fastened`, `can_review=false`, `occluded=1`).
  - `d22_wb09.jpg`: 1 `child_seat` trống (`seat=S3`, `occluded=1`) + 1 `person` (`seat=S5`, `age=adult`, `belt=not_fastened`, `can_review=false`, `occluded=1`).
  - `d22_wb10.jpg`: 2 `item` (`seat=S3` và `seat=S5`, `occluded=0`).
- **Pose 17 lần đầu (`d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg`):**
  - Tổng cộng 5 skeleton `person` (ID 1–17 theo trái/phải ảnh, đủ ≥ 6 điểm `visible` và có mốc đầu 1–5; các điểm cổ chân ra ngoài khung ở `wb01`, `wb03` đặt `outside=1`).

## Đóng góp và kiểm chéo

- **Ca khó đã xử lý:** Các ảnh thiếu sáng nặng (`d22_wb01.jpg`, `d22_wb02.jpg`, `d22_wb10.jpg`) dễ bỏ sót đối tượng trong vùng tối, đặc biệt túi/balo tối màu ở ghế `S5` trong `d22_wb10.jpg`. Đã tăng sáng cục bộ (gamma enhancement trong `work/enhanced/`) để đối chiếu lại toàn bộ 10 ảnh, xác nhận đủ 2 `item` trong `d22_wb10.jpg` và loại trừ nhầm lẫn ở ghế tối.
- **Kiểm tra chéo & sửa theo review:** Đã chạy `oms_lab normalize` và `oms_lab check --fail-on-confirmed-errors` trên cả bản export OMS (10 ảnh, 17 box, `0 ERROR`, `3 REVIEW` do cờ `can_review=true` trên 3 trẻ ở `wb04`, `wb05`, `wb08`) và bản export Pose (4 ảnh, 5 skeleton, `0 ERROR`, `0 REVIEW`). Sẵn sàng bàn giao để trưởng nhóm (Nguyễn Gia Huy) đối chiếu với bản gán độc lập của Đoàn Quang Minh và cập nhật mục sửa sau review (nếu có).

## Bằng chứng

- **CVAT tasks & export cục bộ:** Task `class-b-MaiQuangKhai-OMS` (10 ảnh, 17 box) và `class-b-MaiQuangKhai-Pose` (4 ảnh, 5 skeleton) → `work/khai_export/oms.xml`, `work/khai_export/pose.xml`.
- **Kết quả checker:**
  - `.venv/bin/python -m oms_lab normalize --input work/khai_export/oms.xml --manifest work/images.jsonl --out work/khai_oms`
  - `.venv/bin/python -m oms_lab check --input work/khai_oms --out reports/khai_oms --config config/lab.yaml --fail-on-confirmed-errors` (`n_images=10, n_boxes=17, n_error=0, n_review=3`)
  - `.venv/bin/python -m oms_lab normalize --input work/khai_export/pose.xml --manifest work/images.jsonl --out work/khai_pose`
  - `.venv/bin/python -m oms_lab check --input work/khai_pose --out reports/khai_pose --config config/lab.yaml --fail-on-confirmed-errors` (`n_images=4, n_poses=5, n_error=0, n_review=0`)
