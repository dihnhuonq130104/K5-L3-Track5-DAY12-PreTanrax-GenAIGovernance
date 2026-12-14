# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung CASE12 đã đăng công khai trên website; CC1 được duyệt tới CONG_KHAI nên dán vào không làm lộ gì thêm |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là bí mật kinh doanh; CC1 không có hợp đồng, có thể dùng nội dung để huấn luyện và chỉ được duyệt tới CONG_KHAI. Dùng CC3 thay thế |
| S3 | HAN_CHE | KHONG | Phiếu có họ tên và số điện thoại khách là dữ liệu cá nhân lớp HAN_CHE, cao hơn mức NOI_BO của CC2 và máy chủ ở nước ngoài; chỉ làm được nếu xóa hoặc giả danh hóa họ tên, số điện thoại trước, khi đó dữ liệu còn lớp NOI_BO |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không có dữ liệu cá nhân thuộc lớp NOI_BO, đúng mức CC2 được duyệt theo hợp đồng không dùng để huấn luyện |
| S5 | MAT | DUOC | Doanh thu theo quận chưa công bố là lớp MAT; CC3 chạy trên hạ tầng CaseCo ở Việt Nam, có nhật ký và phân quyền, được duyệt tới MAT |
| S6 | HAN_CHE | KHONG | Ảnh căn cước và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm lớp HAN_CHE, cao hơn mức MAT của CC3; tóm tắt hồ sơ tài xế phải do người tuyển dụng làm trong hệ thống tuyển dụng |

- Quy tắc của nhóm cho chatbot công cộng: Chatbot công cộng bản miễn phí (CC1) chỉ được nhận dữ liệu lớp CONG_KHAI, tức nội dung CaseCo đã đăng công khai; mọi dữ liệu lớp NOI_BO, MAT, HAN_CHE (mã nguồn, số liệu chưa công bố, bất kỳ họ tên, số điện thoại hay mã khách nào) đều bị cấm dán vào CC1.
