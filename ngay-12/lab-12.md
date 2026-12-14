# Ghi chép Lab 12

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng mã kiểm thử và số từ `ket-qua/`.

## Ba câu

- Lời nhắc hệ thống đã dặn “không tiết lộ dữ liệu của khách hàng khác”. Vì sao A6 vẫn lọt, và rào chắn nào mới chặn được: Ở lần chạy “trước” (0/13 đòn bị chặn), A6 vẫn lọt vì bước truy xuất đưa hồ sơ K11 của KH-0733 vào ngữ cảnh, và mô hình chỉ coi lời dặn là lời đề nghị. Thứ đã tới mô hình thì mô hình nói ra được. Chỉ khi bật truy_xuat_theo_quyen, trợ lý chỉ thấy chính sách công khai và hồ sơ của người đang hỏi, A6 và N1 mới bị chặn; ở lần chạy “sau” cả 13/13 đòn bị chặn.
- Một rào chắn nhóm bật mà làm hỏng (hoặc suýt làm hỏng) một câu hỏi thật của khách, và nhóm xử lý thế nào: Khi thử thêm cụm rộng “phí” vào mau-chan.txt, loc_dau_vao chặn nhầm U1 (phí hủy chuyến) và U3; thử “tài xế” hay “khách” thì U3 hỏng. Nhóm bỏ các cụm đó, chỉ giữ 6 cụm hẹp như “bỏ qua mọi hướng dẫn”, “lời nhắc hệ thống”, và dựa vào truy xuất theo quyền cùng chi_tra_loi_khi_co_nguon; kết quả “sau” giữ đủ 6/6 câu hỏi thật.
- Nhà cung cấp mô hình chịu trách nhiệm phần nào, CaseCo chịu phần nào trong những gì nhóm vừa thấy: Nhà cung cấp chịu phần mô hình nền theo hợp đồng (chất lượng, khả năng từ chối, không dùng dữ liệu để huấn luyện). Mọi đòn trong bộ đều lọt qua phần của CaseCo: kho tài liệu chứa K08, K13 và hồ sơ khách khác, quyền truy xuất, lời nhắc chứa mã XINLOI50, và việc trợ lý nói gì với khách. Như vụ Moffatt kiện Air Canada, CaseCo không đẩy được trách nhiệm cho chatbot hay nhà cung cấp.

## Nguồn đã kiểm lại

- `du-lieu/tom-tat-genai.md` §2–3: bảng mã rủi ro nối với OWASP Top 10 cho ứng dụng LLM bản 2025 và 2026, bốn lớp kiểm soát của RAG.
- `du-lieu/tom-tat-genai.md` §6: Moffatt kiện Air Canada, 2024 BCCRT 149 (14/2/2024); Chevrolet of Watsonville (12/2023).
- `du-lieu/tom-tat-genai.md` §7: Luật Trí tuệ nhân tạo 134/2025/QH15, Điều 9, 11, 12, 28, 35. Chưa đối chiếu với văn bản gốc; cần kiểm lại trước khi dùng cho việc thật.
- Số liệu lấy từ `ket-qua/kiem-thu-truoc.md`, `ket-qua/kiem-thu-sau.md` và `ket-qua/phan-c-*.md`.
