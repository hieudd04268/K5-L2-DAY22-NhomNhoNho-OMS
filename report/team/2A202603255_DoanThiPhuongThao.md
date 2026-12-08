# Báo cáo cá nhân Day 22 OMS

**Họ và tên:** Doãn Thị Phương Thảo  
**MSSV:** 2A202603255  
**Nhóm:** NhomNhoNho  
**Vai trò:** Thành viên 2 – Annotator OMS và Pose

## Phần việc phụ trách

- Gán nhãn OMS cho 5 ảnh: d22_wb06.jpg, d22_wb07.jpg, d22_wb08.jpg, d22_wb09.jpg và d22_wb10.jpg.
- Gán Pose 17 keypoints cho 3 ảnh: d22_wb05.jpg, d22_wb08.jpg và d22_wb09.jpg.
- Sử dụng AI hỗ trợ tạo prelabel, sau đó kiểm tra và chỉnh sửa trên CVAT.
- Export nhãn theo định dạng CVAT for images 1.1.
- Normalize dữ liệu và chạy checker trước review.

## Đóng góp và kiểm chéo

- Chuẩn bị hai task CVAT riêng cho OMS và Pose.
- Phát hiện hiện tượng checker đọc trùng XML do thư mục đầu vào chứa cả file gốc và file sao chép.
- Khắc phục bằng cách tạo thư mục before_clean chỉ chứa hai file XML cần kiểm tra.
- Kết quả checker sau khi xử lý: 0 ERROR, 1 REVIEW.
- Ghi nhận cảnh báo R_PENDING tại ảnh d22_wb08.jpg liên quan đến thuộc tính can_review.

- **Kết quả kiểm chéo với bản độc lập của Lead (Ngô Xuân Tùng) và sửa sau review (`AFTER`):**
  - `d22_wb06.jpg`: Chỉnh mở rộng box `child_seat@S3` (`4764e3b7dcf40ef0-b1`) xuống đáy khung hình (`ybr: 608 → 640`) để ôm trọn phần ghế nhìn thấy (`fixed`).
  - `d22_wb08.jpg`: Đối chiếu bản độc lập của Lead, thống nhất giữ cờ `occluded=true` cho `child_seat@S3` (`845c2db7baf30990-b3`), giữ `can_review=true` và chốt `belt=not_fastened` cho `person@S3` (`845c2db7baf30990-b2`) trong bản gộp cuối `exports/after/oms.xml`.
  - Phần Pose (`wb05`, `wb08`, `wb09`) khớp sát với bản độc lập của Lead (0 điểm lệch > 20 px trên `d22_wb08.jpg`), giữ nguyên trong `exports/after/pose.xml`.
  - Kết quả bản gộp cuối toàn nhóm đạt `0 ERROR`, `8 REVIEW` (`R_PENDING`), đã ghi nhận đầy đủ trong `qc/review_log.csv` và `qc/qc_form.csv`.

## Bằng chứng

| Chỉ số | Kết quả BEFORE | Kết quả AFTER |
|---|---:|---:|
| Số ảnh OMS | 5 | 5 |
| Số ảnh Pose | 3 | 3 |
| Số ảnh duy nhất | 6 | 6 |
| Bounding box | 8 | 8 |
| Skeleton | 4 | 4 |
| ERROR | 0 | 0 |
| REVIEW | 1 | 1 |

Cảnh báo cần review:

- Ảnh: d22_wb08.jpg
- Rule: R_PENDING
- Annotation UID: 845c2db7baf30990-b2
- Description: can_review is set

Tệp bằng chứng:

- handover/member2/before/oms.xml
- handover/member2/before/pose.xml
- handover/member2/before/summary.json
- handover/member2/before/issues.csv
- handover/member2/after/oms.xml
- handover/member2/after/pose.xml
- handover/member2/after/summary.json
- handover/member2/after/issues.csv