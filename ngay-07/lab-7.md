# Lab 7: ghi chép của nhóm

**Nhóm:** VuTrongThang (cá nhân)   **Thành viên có mặt:** Thangvipsv4

## Ba câu hỏi

1. Nguồn dữ liệu nào nhóm tranh luận lâu nhất trước khi quyết định? Điều gì làm nhóm chốt?

   Nguồn S1B_APP vì có sự đồng ý riêng cho mục đích huấn luyện nhưng vẫn có 23 hồ sơ đã phản đối. Quyết định là sử dụng có điều kiện, loại bỏ các hồ sơ phản đối và kiểm chứng việc ẩn tên trước khi huấn luyện.

2. Số liệu nào trong ket-qua/so-lieu-datasheet.md làm nhóm bất ngờ nhất, và nó thay đổi quyết định nào?

   Tỷ lệ thiếu thông tin số năm kinh nghiệm ở nữ là 25%, trong khi nam chỉ là 3%. Nếu loại bỏ toàn bộ hồ sơ thiếu kinh nghiệm, nhóm nữ sẽ càng ít đại diện. Vì vậy, quyết định giữ riêng trường `nam_kinh_nghiem` để kiểm định thay vì sử dụng làm đặc trưng.

3. Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời.

   Không. Biến `ten_dem` có Cramér’s V = 1,00 với giới tính trên tập dữ liệu đã lọc. Mô hình vẫn có thể học thông tin giới tính thông qua biến đại diện hoặc học thiên lệch từ nhãn tuyển dụng lịch sử. Vì vậy, cần giữ riêng giới tính để kiểm định công bằng.

4. Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 nhóm phải đọc kỹ phạm vi mới chốt được?

   DriverFast (A10) có mức rủi ro theo luật là THAP nhưng tác động nội bộ là CAO vì ảnh hưởng đến cơ hội việc làm của ứng viên. Theo cách phân loại của bài, mục VI.5 của Danh mục QĐ 33/2026 cần được đọc kỹ vì phạm vi quản lý nhà nước và dịch vụ công tại mục này không bao gồm hoạt động tuyển dụng nội bộ của DriverFast.

## Câu hỏi nhóm mang sang Ngày 8

- DriverFast không thuộc Danh mục QĐ 33/2026 nên theo luật là THAP, dù tác động lên ứng viên là CAO. Nếu muốn đề xuất bổ sung tuyển dụng vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần bằng chứng gì? Nhân viên tuyển dụng có giám sát thực chất (Điều 8 khoản 2 điểm b) không?

  Cần thu thập bằng chứng về tỷ lệ từ chối sai, chênh lệch kết quả giữa các nhóm, số lượng khiếu nại và hậu quả đối với cơ hội việc làm của ứng viên. Để chứng minh giám sát thực chất, cần có nhật ký cho thấy nhân viên tuyển dụng có quyền xem xét, sửa hoặc bác bỏ đề xuất của AI. Hiện chưa có đủ bằng chứng để xác nhận cơ chế giám sát này đã được thực hiện.

## Ghi nhận sử dụng AI

ChatGPT hỗ trợ giải thích kiến thức, phân tích số liệu, đề xuất phương án và soạn bản nháp. Codex hỗ trợ đối chiếu dữ liệu nguồn, phản biện các lựa chọn và chạy script kiểm tra.

Kết quả đối chiếu báo cáo xác nhận tỷ lệ thiếu số năm kinh nghiệm ở nữ là 25% và nam là 3%, làm căn cứ giữ riêng thuộc tính này để kiểm định.

Tỷ số 0,66 theo khu vực là số liệu quan sát từ nhãn tuyển dụng lịch sử. Điểm 20 của R01, R05 và R06 là đánh giá rủi ro đề xuất, không phải kết quả đo sự cố thực tế. Các điều kiện sử dụng dữ liệu và biện pháp kiểm soát vẫn cần được kiểm chứng trước khi áp dụng.