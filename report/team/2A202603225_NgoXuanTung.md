# Báo cáo cá nhân Day 22 OMS

**Họ và tên:** Ngô Xuân Tùng  
**MSSV:** 2A202603225  
**Nhóm:** NhomNhoNho (L2 — Ca chiều `class-b`)  
**Vai trò:** Lead (Thành viên 4) — Gán độc lập lần 2, Reviewer/QC, quản trị repo & bàn giao

## Phần việc phụ trách

- Thiết lập môi trường làm việc, cài đặt gói dữ liệu ca chiều (`class-b-student`) bằng `python -m oms_lab install-pack`, kiểm tra `pytest` và `preflight`, điều phối calibration 4 ảnh `d22_c01`–`d22_c04` và phân công công việc cho 4 thành viên.
- Gán độc lập lần 2 trên CVAT local từ ảnh trống (không mở bài của TV1–TV3 trước khi cả hai bên export):
  - **OMS độc lập (5 ảnh):** `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg` (14 bounding box).
  - **Pose 17 điểm độc lập (3 ảnh):** `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` (4 skeleton).
- Gộp XML từ các thành viên thành `exports/before/{oms,pose}.xml` và `exports/after/{oms,pose}.xml`, chạy chuỗi lệnh `normalize`, `check`, `compare`, `strip-metadata`, `verify-submission`.
- Thực hiện review, lập phiếu QC 4 (`qc/qc_form.csv`), ghi nhận bất đồng (`qc/review_log.csv`), tổng hợp báo cáo nhóm (`report/team/group_report.md`) và gắn tag nộp bài `day22-submission`.

## Đóng góp và kiểm chéo

- **Phát hiện lỗi bỏ sót trẻ em nghiêm trọng (cứu nhóm khỏi Rework):** Khi đối chiếu tự động bản `before` của nhóm với bản gán độc lập của mình, tôi phát hiện phần sửa prelabel của TV3 bỏ sót 3 box `person` (`age=child`) trên các ảnh `d22_wb13.jpg` (`S3`), `d22_wb15.jpg` (`S5`) và `d22_wb17.jpg` (`S3`). Từ lỗi hệ thống này, tôi yêu cầu TV3 rà soát lại toàn bộ cụm `wb11`–`wb20` và phát hiện bổ sung thêm 2 box trẻ bị bỏ sót nữa tại `d22_wb18.jpg` (`S3`) và `d22_wb20.jpg` (`S5`).
- **Kiểm chéo & chốt quy ước với TV2:** Trên `d22_wb08.jpg`, đối chiếu giữa TV2 và bản độc lập có 2 điểm khác biệt (`belt`: `unknown` vs `not_fastened` ở `person@S3`; `occluded`: `true` vs `false` ở `child_seat@S3`). Sau khi đối chiếu lại ảnh gốc, guideline và mẫu `D3_corrected.xml`, tôi chốt `belt=not_fastened` (vùng ngực rõ ràng không có dây) và giữ `occluded=true` cho `child_seat@S3`. Ngoài ra, tôi góp ý TV2 chỉnh lại box `child_seat@S3` trên `d22_wb06.jpg` mở rộng xuống đáy (`ybr=640`) để ôm trọn phần nhìn thấy.
- **Kiểm tra TV1 và phần Pose:** Rà soát bản `after` cụm `wb01`–`wb05` của TV1 (tắt `can_review` thừa cho `adult` ở `wb03`, chỉnh mép trái box `person@S5` ở `wb02`, xác nhận pose sát ngưỡng scope 6/17 `visible` ở `wb01`) và 8 ảnh Pose (10 skeleton), xác nhận 10/10 người đủ scope đều có skeleton đủ 17 ID.
- **Xử lý `R_CHILD_REVIEW_FLAG`:** Trên bản độc lập ban đầu phát sinh 4 cảnh báo `R_CHILD_REVIEW_FLAG`; tôi đã cập nhật bật `can_review=true` cho toàn bộ các box `age=child` và đảm bảo bản cuối `exports/after/oms.xml` đạt `0 ERROR`, `0 R_CHILD_REVIEW_FLAG` (8/8 dòng review đều là `R_PENDING` hợp lệ khớp đúng 8 box trẻ em).

## Bằng chứng

- **Bản gán độc lập & sửa của Lead:**
  - `handover/member4/independent/oms.xml`, `pose.xml`, `summary.json`, `issues.csv` (6 ảnh duy nhất, 14 box, 4 pose, `0 ERROR`, 4 `R_PENDING`).
  - `handover/member4/after/oms.xml` (5 ảnh đã chốt sau review, sạch `<meta>`).
- **Sản phẩm gộp & kết quả checker:**
  - `exports/before/{oms,pose}.xml` → `20 ảnh`, `35 box`, `10 pose`, `0 ERROR`, `4 REVIEW`.
  - `exports/after/{oms,pose}.xml` → `20 ảnh`, `40 box`, `10 pose`, `0 ERROR`, `8 REVIEW` (8/8 `R_PENDING` cho `wb04`, `wb05`, `wb08`, `wb13`, `wb15`, `wb17`, `wb18`, `wb20`).
- **Các ca tiêu biểu đã xử lý:**
  - `d22_wb06.jpg` (`4764e3b7dcf40ef0-b1`), `d22_wb08.jpg` (`845c2db7baf30990-b2`, `845c2db7baf30990-b3`), `d22_wb13.jpg` (`b3c031e8f6ed0651-b1`), `d22_wb15.jpg` (`1d68e48fb28ae4c4-b2`), `d22_wb17.jpg` (`6ff1d6acf6ed5832-b2`), `d22_wb18.jpg` (`7056a4b8651142f5-b1`), `d22_wb20.jpg` (`899305b791615060-b1`).
- **Tệp QC và báo cáo liên quan:** `qc/qc_form.csv`, `qc/review_log.csv`, `report/team/group_report.md`, `TEAM.md`.
