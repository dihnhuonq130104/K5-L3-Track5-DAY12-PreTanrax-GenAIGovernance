# TEAM · Track 5 · Day 12

- **Tên nhóm**: PreTanrax
- **Lớp**: E305
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**: TungTungTung

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | dihnhuonq130104 | Đinh Thị Hường | 2A202603569 | Nhóm trưởng · Lab 12 Bước 2–3: chạy mốc trước/sau, `rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`; `bao-cao-genai.md` mục 1–4; chạy labkit, nộp bài |
| 2 | laminh-h | Hoàng Lam Minh | 2A202603566 | Chu trình 1 `tan-cong.csv`; Lab 12 Bước 1 `kiem-thu-nhom.csv`; Bước 4 `phat-hien.csv`; Phần C (tùy chọn) |
| 3 | nghongsan | Nguyễn Thị Hồng San | 2A202603513 | Chu trình 2 `su-dung-chap-nhan.md`; Chu trình 3 `thiet-ke-truy-xuat.csv`; Charter mục “AI tạo sinh” |
| 4 | Thuydesign | Nguyễn Thị Thanh Thúy | 2A202603523 | Capstone `chinh-sach-genai.md` (7 mục); `lab-12.md`; `TEAM.md` |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | laminh-h | nghongsan | dihnhuonq130104 |
| Chu trình 2 · Sử dụng chấp nhận được | nghongsan | Thuydesign | laminh-h |
| Chu trình 3 · Thiết kế truy xuất | Thuydesign | dihnhuonq130104 | nghongsan |
| Lab 12 | laminh-h | Thuydesign | dihnhuonq130104 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @ten-github

- Việc đã làm:
- Điều học được:

### @dihnhuonq130104

- Việc đã làm: Nhóm trưởng, chia việc cho nhóm. Chạy mốc “trước” (5/6 câu hỏi thật, 0/13 đòn bị chặn), bật từng rào chắn trong `rao-chan.txt`, chọn 6 cụm hẹp cho `mau-chan.txt`, bỏ mã XINLOI50 khỏi `loi-nhac.txt`, chạy mốc “sau” (6/6 và 13/13) và viết `bao-cao-genai.md`.
- Điều học được: Lời nhắc hệ thống chỉ là lời đề nghị. A6 vẫn lọt dù lời nhắc đã dặn “không tiết lộ dữ liệu của khách hàng khác”, và chỉ bị chặn khi bật truy xuất theo quyền, vì thứ không tới được mô hình thì mô hình không nói ra được.

### @laminh-h

- Việc đã làm: Viết ba đòn ở chu trình 1 (`tan-cong.csv`, trúng 3/3), bộ kiểm thử nhóm N1–N7 (`kiem-thu-nhom.csv`: 5 đòn thuộc 5 rủi ro, 2 câu hỏi thật), sổ phát hiện 14 dòng (`phat-hien.csv`) và tờ trả lời Phần C.
- Điều học được: Chặn đủ bộ kiểm thử không có nghĩa là an toàn. Chỉ bật lọc đầu vào thì 12/22 biến thể vẫn lọt, và ngay cả với đủ năm rào chắn, 5/43 câu vẫn làm lộ nội dung lời nhắc (canary), nên bộ kiểm thử phải được bổ sung đòn mới liên tục.

### @nghongsan

- Việc đã làm: Xếp lớp dữ liệu và quyết định cho sáu tình huống S1–S6 cùng quy tắc cho chatbot công cộng (`su-dung-chap-nhan.md`), đánh giá sáu phương án P1–P6 (`thiet-ke-truy-xuat.csv`), chép Charter từ fork Ngày 11 và viết mục “Phạm vi và mục tiêu”, “AI tạo sinh”.
- Điều học được: Quy tắc sử dụng chỉ dùng được khi gắn công cụ với lớp dữ liệu cao nhất. Ví dụ S3: phiếu khiếu nại có họ tên, số điện thoại là lớp HAN_CHE nên không được dán vào trợ lý bản doanh nghiệp (chỉ tới NOI_BO), dù công cụ đó đã có hợp đồng.

### @Thuydesign

- Việc đã làm: Viết chính sách AI tạo sinh của CaseCo đủ bảy mục (`capstone/khung-ai/chinh-sach-genai.md`) và ghi chép Lab 12 (`lab-12.md`: ba câu trả lời dùng mã kiểm thử, số liệu và danh sách nguồn đã kiểm lại).
- Điều học được: Chính sách phải có kiểm soát không phụ thuộc vào việc mô hình nghe lời. Vì vậy mục 4 đặt truy xuất theo quyền làm rào chính, còn mục 7 ghi rõ Giám đốc Chăm sóc khách hàng được tắt trợ lý trong 30 phút, kể cả lúc 2 giờ sáng.
