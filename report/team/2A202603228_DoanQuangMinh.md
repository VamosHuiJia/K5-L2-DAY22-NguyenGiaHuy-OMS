# Báo cáo cá nhân Day 22 OMS

- Họ tên: Đoàn Quang Minh
- MSSV: 2A202603228
- Nhóm: NguyenGiaHuy (K5-L2, ca chiều, gói `class-b`)
- Vai trò: gán nhãn độc lập lần hai

## Phần việc phụ trách

- OMS độc lập trên 5 ảnh: `d22_wb08`, `d22_wb11`, `d22_wb13`, `d22_wb15`, `d22_wb17`.
- Pose 17 điểm độc lập trên 3 ảnh: `d22_wb08`, `d22_wb13`, `d22_wb20`.
- Hai task CVAT riêng bắt đầu từ ảnh trống, không nạp prelabel `work_noisy.xml`.
- Export CVAT for images 1.1 để bàn giao cho reviewer Nguyễn Gia Huy.

## Đóng góp và kiểm chéo

### Kết quả gán OMS: 14 box

| Ảnh | `person` | `child_seat` | `item` |
|---|---|---|---|
| wb08 | 1 trẻ S3, 1 người lớn S5 | S3 | – |
| wb11 | 2 người lớn S3, S5 | – | – |
| wb13 | 1 trẻ S3 | S3 | S5 (thùng carton) |
| wb15 | 1 người lớn S3, 1 trẻ S5 | S5 | – |
| wb17 | 1 trẻ S3 | S3 và S5 (ghế S5 trống) | – |
| **Tổng** | **8** (4 người lớn, 4 trẻ) | **5** | **1** |

- Cả 4 box trẻ đều bật `can_review`. Căn cứ xác định trẻ là người nhỏ ngồi hoặc nằm trên ghế trẻ.
- `belt`: 7 người là `not_fastened` vì thấy thân người mà không thấy dây chéo vai–hông. Trẻ ở wb13 là `unknown` vì ảnh quá tối, không đủ bằng chứng.

### Kết quả gán pose: 4 skeleton

| Ảnh | Người | Visible | Occluded | Outside |
|---|---|---:|---:|---:|
| wb08 | trẻ S3 | 15 | 2 | 0 |
| wb08 | người lớn S5 | 13 | 2 | 2 |
| wb13 | trẻ S3 | 8 | 9 | 0 |
| wb20 | trẻ S5 | 16 | 1 | 0 |

Cả 4 người đều đủ scope: ít nhất 6 điểm visible và có mốc đầu. Hai điểm outside là hai cổ chân của người lớn ở wb08, nằm ngoài khung ảnh.

### Ca đã giải quyết: em bé ở wb13

Em bé nằm trong ghế sơ sinh, đầu hướng về camera, ảnh rất tối. Bản đầu có hai lỗi:

1. Box trẻ bỏ sót phần đầu vì tóc đen chìm vào nền. Sau khi xem ảnh tăng sáng, box được sửa từ (233, 374, 389, 549) thành (165, 379, 341, 605) để ôm từ đầu đến chân.
2. Pose đặt đầu, vai, khuỷu là `outside` dù các phần này nằm trong ảnh, và cổ tay trái ảnh sai chỗ. Bản cuối đặt lại điểm theo mặt, hai cánh tay và chỗ áo giáp đùi. Điểm không thấy rõ nhưng còn căn cứ là `occluded`.

Bài học: với ảnh tối cần tăng sáng trước khi gán. Checker không báo hai lỗi này vì nó không so nhãn với ảnh.

### Các chỗ khác đã sửa trước khi bàn giao

- wb08, wb15, wb17: mở rộng box trẻ bị cắt giày, bàn chân hoặc tóc.
- wb08, wb17: chỉnh box ghế trẻ cho đủ đáy ghế và không lấn lên tựa đầu xe.
- wb08, wb15, wb17: đổi `belt` của trẻ từ `unknown` sang `not_fastened` cho nhất quán với người lớn.
- wb08, wb20: dời gối, khuỷu, cổ tay về đúng khớp.

### Kiểm chéo

Lượt gán này là bản thứ hai để reviewer đối chiếu với bản đầu của Mai Quang Khải (wb08) và Nguyễn Quốc Khánh (OMS wb11, wb13, wb15, wb17; pose wb08, wb13, wb20). Bất đồng và cách chốt được ghi trong `qc/review_log.csv`.

Hai điểm đề nghị reviewer xem kỹ:

- Pose wb13: 9 điểm `occluded` là vị trí suy ra trên ảnh tối.
- Cờ `occluded` khi người bị mép ảnh cắt: wb15 đang bật, wb08 và wb11 đang tắt. Guideline chưa nói rõ trường hợp này, nhóm cần thống nhất.

### Sử dụng AI

Dùng Claude Code để giải thích guideline, viết script tạo task CVAT, export, chạy checker, rà vị trí box và điểm trên ảnh tăng sáng, và soạn báo cáo này. Các góp ý vị trí được chỉnh lại trong CVAT qua nhiều vòng, nên bản này độc lập với nhãn của thành viên khác nhưng không độc lập với góp ý của AI.

## Bằng chứng

- Task CVAT cục bộ: `class-b-NguyenGiaHuy-Independent-OMS` và `class-b-NguyenGiaHuy-Independent-Pose`.
- Tệp bàn giao: `work/independent/oms.xml` và `work/independent/pose.xml`, giữ nội bộ, không nằm trong fork.
- Mã annotation do lệnh `normalize` tạo từ hai tệp trên:

| Ảnh | Box trẻ | Skeleton |
|---|---|---|
| wb08 | `845c2db7baf30990-b2` | `845c2db7baf30990-p1` (S3), `845c2db7baf30990-p2` (S5) |
| wb13 | `b3c031e8f6ed0651-b1` | `b3c031e8f6ed0651-p1` |
| wb15 | `1d68e48fb28ae4c4-b3` | – |
| wb17 | `6ff1d6acf6ed5832-b2` | – |
| wb20 | – | `899305b791615060-p1` |

- Kết quả checker: 0 ERROR, 4 REVIEW. Cả 4 mục là `R_PENDING` do box trẻ bật `can_review`, đúng guideline.
- Lệnh chạy lại trên máy có tệp bàn giao:

```text
python -m oms_lab normalize --input work/independent --manifest qc/pack_manifest.jsonl --out work/independent_norm
python -m oms_lab check --input work/independent_norm --out reports/independent --config config/lab.yaml
```
