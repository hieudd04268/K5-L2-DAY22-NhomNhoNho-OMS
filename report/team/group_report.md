# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- **Nhóm:** NhomNhoNho — **Level / Ca:** L2, ca chiều (`class-b`)
- **Mã gói đề:** `class-b-student` (20 ảnh bài làm `d22_wb01.jpg`–`d22_wb20.jpg`, kích thước `960×640`, ảnh tổng hợp RGB từ camera hàng ghế sau `sviro_zoe_rear`).
- **Seat map áp dụng:** `zoe_rear_v1` ([config/seat_maps/zoe_rear.json](../../config/seat_maps/zoe_rear.json)):
  - `S1` (ghế lái) và `S2` (ghế phụ): `not_present` (không quan sát được trên camera hàng sau, không gán).
  - `S3` (trái ảnh), `S4` (giữa băng sau), `S5` (phải ảnh): `observable`. Trong bộ ảnh `class-b` sau review, toàn bộ 40 box đều nằm ở `S3` (25 box) và `S5` (15 box), không có lỗi `E_SEAT_LAYOUT`.
- **Phạm vi gán nhãn:**
  - **OMS (`oms.xml`):** đủ 20 ảnh (`wb01`–`wb10` gán mới từ ảnh trống; `wb11`–`wb20` sửa từ prelabel `data/prelabels/work_noisy.xml`).
  - **Pose 17 điểm (`pose.xml`):** 8 ảnh có `pose_required=true` (`d22_wb01`, `wb03`, `wb04`, `wb05`, `wb08`, `wb09`, `wb13`, `wb20`).
  - **Gán độc lập lần 2 (Lead):** 5 ảnh OMS (`wb08`, `wb11`, `wb13`, `wb15`, `wb17`) và 3 ảnh Pose (`wb08`, `wb13`, `wb20`).
- **Quyền sử dụng và giấy phép dữ liệu:** Bộ ảnh gốc thuộc tập dữ liệu **SVIRO** (`zoe_RGB_wholeImage`), phát hành theo giấy phép **CC BY-NC-SA 4.0** (xem [docs/DATA_USAGE.md](../../docs/DATA_USAGE.md) và [data/licenses/SVIRO.md](../../data/licenses/SVIRO.md)). Nhóm chỉ lưu `qc/pack_manifest.jsonl` và các tệp XML đã xóa `<meta>` trên fork public; toàn bộ ảnh JPEG gói lớp và `work_noisy.xml` được giữ cục bộ ngoài repo.

## Before/after và ca khó

### So sánh chỉ số Before → After

| Chỉ số | `exports/before/` | `exports/after/` | Thay đổi |
|---|---:|---:|---|
| Số ảnh OMS / Pose | 20 / 8 | 20 / 8 | Đủ phạm vi |
| Tổng số bounding box | 35 | 40 | **+5 box `person` (`age=child`)** |
| Phân bố lớp (`after`) | — | `person`: 20 (12 adult, 8 child), `child_seat`: 15, `item`: 5 | Đầy đủ mọi đối tượng |
| Tổng số skeleton Pose | 10 | 10 | 100% phủ 10/10 `person` trên 8 ảnh Pose |
| `ERROR` (checker) | 0 | 0 | 0 lỗi schema/layout |
| `REVIEW` (checker) | 4 | 8 | 8/8 đều là `R_PENDING` (`can_review is set`) khớp đúng 8 box `child`, 0 `R_CHILD_REVIEW_FLAG` |

### Bất đồng giữa hai lượt gán và cách Reviewer xử lý
1. **Lỗi hệ thống bỏ sót trẻ em trong cụm prelabel `wb11`–`wb20` (5 ca — `fixed`):**
   - Đối chiếu bản `before` của TV3 với bản độc lập của Lead phát hiện 3 ảnh bỏ sót box `person` (`age=child`) trên ghế trẻ em: `d22_wb13.jpg` (`b3c031e8f6ed0651-b1`, ghế `S3` — dù bên `pose.xml` đã có skeleton `S3`), `d22_wb15.jpg` (`1d68e48fb28ae4c4-b2`, ghế `S5`) và `d22_wb17.jpg` (`6ff1d6acf6ed5832-b2`, ghế `S3`).
   - Từ lỗi lặp lại này, Reviewer yêu cầu TV3 rà toàn bộ cụm `wb11`–`wb20`, phát hiện thêm 2 ca bỏ sót tương tự ở `d22_wb18.jpg` (`7056a4b8651142f5-b1`, ghế `S3`) và `d22_wb20.jpg` (`899305b791615060-b1`, ghế `S5`). Cả 5 box trẻ đã được bổ sung kèm `can_review=true` và bật `occluded=true` cho `child_seat` tương ứng.
2. **Bất đồng thuộc tính trên `d22_wb08.jpg` (`fixed`):**
   - Giữa TV2 và Lead khác nhau ở `person@S3` (`845c2db7baf30990-b2`: `belt=unknown` vs `not_fastened`) và `child_seat@S3` (`845c2db7baf30990-b3`: `occluded=true` vs `false`). Reviewer kiểm lại ảnh gốc và mẫu chuẩn `D3_corrected.xml`, chốt `belt=not_fastened` (vùng ngực trẻ nhìn rõ không có dây chéo) và giữ `occluded=true` cho `child_seat@S3` (bị trẻ ngồi đè và chạm mép dưới khung hình).
3. **Chỉnh biên box và tắt cờ thừa trên `d22_wb02.jpg`, `d22_wb03.jpg`, `d22_wb06.jpg` (`fixed`):**
   - `d22_wb02.jpg`: TV1 chỉnh mép trái box `person@S5` (`ec4606aa0b22007a-b1`, `x: 555 → 547`) ôm sát phần nhìn thấy.
   - `d22_wb03.jpg`: TV1 tắt `can_review` thừa trên `person@S3` (`736df97a23bc2eb4-b1`) sau khi xác nhận là `age=adult`.
   - `d22_wb06.jpg`: TV2 chỉnh box `child_seat@S3` (`4764e3b7dcf40ef0-b1`) mở rộng ôm trọn đáy ghế (`ybr: 608 → 640`).
4. **Đối chiếu Pose và phạm vi (scope):**
   - Trên cả 8 ảnh `pose_required=true` có tổng cộng 10 `person` và **cả 10/10 người đều đủ scope** (≥ 6/17 điểm `visible` và có mốc đầu ID 1–5; cụ thể từ 6 đến 16 điểm `visible`), **không có ca nào bị loại do `UNCERTAIN_SCOPE`**. Riêng `d22_wb01.jpg` (`e8e680bd647e83b3-p1`, ghế `S3`) sát ngưỡng scope (đúng 6/17 điểm `visible`, 5 mốc đầu `occluded`) đã được Reviewer xác nhận hợp lệ và giữ nguyên.
   - Trên `d22_wb08.jpg` và `d22_wb20.jpg`, tọa độ Pose giữa hai lượt khớp rất sát (0 điểm lệch > 20 px); trên `d22_wb13.jpg` (`b3c031e8f6ed0651-p1`), sau khi đối chiếu ảnh gốc, nhóm giữ bản Pose ổn định đủ 17 ID và đúng quy ước ID chẵn/lẻ theo phía ảnh.

## QC và quyết định bàn giao

- **Hồ sơ QC:**
  - Phiếu QC 4 (8/8 mục `yes` kèm bằng chứng): [qc/qc_form.csv](../../qc/qc_form.csv)
  - Nhật ký review (13 mục gồm 9 `fixed`, 4 `confirmed`): [qc/review_log.csv](../../qc/review_log.csv)
- **Quyết định đề xuất:** **Release**
- **Căn cứ:**
  1. Toàn bộ lỗi nghiêm trọng ở vòng `before` (5 ca bỏ sót trẻ em `age=child` — nếu giữ nguyên sẽ vi phạm điều kiện Rework) và lỗi biên box/thuộc tính (`wb06`, `wb08`) đã được phát hiện qua đối chiếu độc lập, sửa triệt để và kiểm lại trên bản `after`.
  2. Bản cuối `exports/after/` qua 100% kiểm tra schema với **`0 ERROR`**, không còn `R_CHILD_REVIEW_FLAG`; cả 8 dòng `REVIEW` còn lại đều là `R_PENDING` (`can_review is set`) khớp đúng 8 box `age=child` để Coach duyệt C4.
  3. 10/10 `person` trên 8 ảnh Pose đều có skeleton 17 điểm khớp `seat` với box OMS, đúng quy ước trạng thái `visible`/`occluded`/`outside`.
  4. Hồ sơ QC 4, review log, manifest nguồn và giấy phép SVIRO đã hoàn thiện đầy đủ. *(Nhóm ghi nhận Coach sẽ chấm thêm tỷ lệ lỗi box `n_bad/n` và độ chính xác thuộc tính trên gold riêng của ca `class-b` để chốt quyết định cuối cùng.)*

## Phân công và lệnh chạy lại

- **Bảng phân công nhóm:** xem [TEAM.md](../../TEAM.md) (4 thành viên, để trống hàng 5; mỗi thành viên nộp 1 báo cáo cá nhân trong `report/team/<MSSV>_<HoTen>.md`).
- **Lệnh cài gói, chuẩn hóa, chạy checker, so sánh và kiểm bài nộp:**

```powershell
# 1. Kiểm tra môi trường và cài gói ảnh ca chiều (giải nén ngoài thư mục repo)
python -m pytest -q
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab install-pack --pack "../class-b-student"

# 2. Chuẩn hóa, kiểm tra vòng before và after, so sánh hai vòng
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

# 3. Xóa metadata CVAT và xác thực toàn bộ hồ sơ nộp bài
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
