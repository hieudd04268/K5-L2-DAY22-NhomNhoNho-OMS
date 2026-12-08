# Báo cáo cá nhân Day 22 OMS

**Họ và tên:** Đinh Đức Hiếu  
**MSSV:** 2A202603327  
**Nhóm:** NhomNhoNho  
**Vai trò:** Thành viên 1 – Annotator OMS và Pose

## Phần việc phụ trách

- Gán nhãn OMS từ ảnh trống (`prelabel=none`) cho 5 ảnh: d22_wb01.jpg, d22_wb02.jpg, d22_wb03.jpg, d22_wb04.jpg và d22_wb05.jpg.
- Gán Pose 17 keypoints cho 3 ảnh: d22_wb01.jpg, d22_wb03.jpg và d22_wb04.jpg (4 skeleton).
- Export nhãn theo định dạng CVAT for images 1.1, bản trước và sau khi sửa.
- Normalize dữ liệu, chạy checker trên bản before và after, so sánh hai lượt.
- Tổng hợp các mục cần ghi vào review log của phần mình và bàn giao cho Lead trong `handover/member1/`.

## Đóng góp và kiểm chéo

- Bản before: 8 bounding box, 4 skeleton, checker báo 0 ERROR và 3 REVIEW (`R_PENDING` tại wb03, wb04, wb05).
- Ca đã giải quyết: **d22_wb03.jpg**, person S3 (`736df97a23bc2eb4-b1`) mang `age=adult` nhưng đang bật `can_review`. Hai giá trị này mâu thuẫn. Đối chiếu ảnh xác nhận đây là người lớn, nên đã tắt `can_review` ở bản after.
- Giữ `can_review` cho trẻ trong child_seat S3 ở d22_wb04.jpg và d22_wb05.jpg, đúng theo guideline. Ghi `confirmed` trong review log.
- Chỉnh mép trái box person S5 ở d22_wb02.jpg (x 555 → 547) để box ôm sát phần nhìn thấy.
- Ghi nhận pose S3 ở d22_wb01.jpg sát ngưỡng scope: đúng 6/17 điểm visible, 5 mốc đầu đều occluded. Đã chuyển cho reviewer quyết định (status `open`).
- Bản after: 8 bounding box, 4 skeleton, 0 ERROR, 2 REVIEW (chỉ còn cờ `can_review` của trẻ ở wb04, wb05).

- **Kết quả kiểm chéo và chốt bản cuối với Lead (Ngô Xuân Tùng):** Bản `after` của TV1 đã được đối chiếu và gộp vào `exports/after/{oms,pose}.xml`. Các mục `d22_wb02.jpg` (`fixed`), `d22_wb03.jpg` (`fixed`, tắt `can_review` trên `adult`), `d22_wb04.jpg`/`d22_wb05.jpg` (`confirmed`) và pose sát ngưỡng scope trên `d22_wb01.jpg` (`confirmed`, đủ ≥6/17 `visible` và có mốc đầu `occluded`) đã được ghi nhận trong `qc/review_log.csv`; bản gộp cuối toàn nhóm đạt `0 ERROR`, `8 REVIEW` (`R_PENDING`).

## Bằng chứng

| Chỉ số | BEFORE | AFTER |
|---|---:|---:|
| Số ảnh OMS | 5 | 5 |
| Số ảnh Pose | 3 | 3 |
| Bounding box | 8 | 8 |
| Skeleton | 4 | 4 |
| ERROR | 0 | 0 |
| REVIEW | 3 | 2 |

Cảnh báo checker và cách xử lý:

| Ảnh | Rule | Annotation UID | Xử lý |
|---|---|---|---|
| d22_wb03.jpg | R_PENDING | 736df97a23bc2eb4-b1 | `fixed`: người lớn, tắt `can_review` |
| d22_wb04.jpg | R_PENDING | 92258c17549c4aac-b1 | `confirmed`: trẻ trên ghế trẻ, giữ cờ |
| d22_wb05.jpg | R_PENDING | 34a27eb5dca8b327-b1 (before), -b2 (after) | `confirmed`: trẻ trên ghế trẻ, giữ cờ |

Thay đổi khác (không do checker báo):

| Ảnh | Annotation UID | Nội dung |
|---|---|---|
| d22_wb02.jpg | ec4606aa0b22007a-b1 | Chỉnh mép trái box person S5 |
| d22_wb01.jpg | e8e680bd647e83b3-p1 | Pose S3 sát ngưỡng scope, chờ reviewer |

Tệp bằng chứng:

- [handover/member1/before/oms.xml](../../handover/member1/before/oms.xml)
- [handover/member1/before/pose.xml](../../handover/member1/before/pose.xml)
- [handover/member1/before/issues.csv](../../handover/member1/before/issues.csv)
- [handover/member1/before/summary.json](../../handover/member1/before/summary.json)
- [handover/member1/after/oms.xml](../../handover/member1/after/oms.xml)
- [handover/member1/after/pose.xml](../../handover/member1/after/pose.xml)
- [handover/member1/after/issues.csv](../../handover/member1/after/issues.csv)
- [handover/member1/after/summary.json](../../handover/member1/after/summary.json)
