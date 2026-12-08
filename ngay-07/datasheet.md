# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Số liệu lấy từ ket-qua/so-lieu-datasheet.md.

**Nhóm:** VuTrongThang (cá nhân)

**Phiên bản tập dữ liệu:** v1.0 – S1B_APP, 977 hồ sơ sau lọc, ngày lập 08/12/2026.

## 1. Động cơ

- **Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền?** CaseCo đề xuất xây dựng DriverFast nhằm giảm thời gian xét duyệt hồ sơ tài xế từ 5 ngày xuống 1 ngày. CaseCo là đơn vị đề xuất dự án; đề bài chưa cung cấp thông tin cụ thể về ngân sách và người phê duyệt kinh phí.

- **Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai?** DriverFast học từ các quyết định tuyển dụng lịch sử để đề xuất duyệt hoặc từ chối hồ sơ ứng viên tài xế. Đề xuất của mô hình hỗ trợ nhân viên tuyển dụng, không thay thế hoàn toàn quyết định của con người.

## 2. Thành phần

- **Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc?** Mỗi dòng đại diện cho một hồ sơ ứng tuyển tài xế. Từ 2.600 hồ sơ ban đầu, loại 1.600 hồ sơ thuộc ba nguồn không phù hợp và 23 hồ sơ đã phản đối huấn luyện, còn 977 hồ sơ từ S1B_APP.

- **Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%?** Nam có 855 hồ sơ (88%), nữ có 122 hồ sơ (12%). Nhóm dưới 30 tuổi chiếm 27%, nhóm 30–39 chiếm 43%, nhóm 40–49 chiếm 26% và nhóm 50+ chiếm 4%. Ngoại thành chiếm 37%, nội thành 44%, tỉnh lân cận 20%; nhóm nữ và nhóm 50+ có tỷ trọng dưới 15%.

- **Dữ liệu thiếu có dồn vào một nhóm không?** Trường `nam_kinh_nghiem` thiếu ở 25% hồ sơ nữ và 3% hồ sơ nam, chênh lệch 22 điểm phần trăm. Loại toàn bộ hồ sơ thiếu kinh nghiệm có thể làm giảm thêm tính đại diện của nhóm nữ.

- **Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)?** Cột `ho_ten` nhận diện trực tiếp ứng viên; biến `ten_dem` được suy ra từ họ tên có Cramér’s V = 1,00 với giới tính. `thiet_bi` có V = 0,33 với nhóm tuổi và trạng thái thiếu `nam_kinh_nghiem` có V = 0,30 với giới tính. Các biến này có nguy cơ truyền thông tin về thuộc tính được bảo vệ vào mô hình.

**Nhận xét về nhãn lịch sử:** Tỷ số tỷ lệ duyệt theo giới tính là 0,88, theo tuổi là 0,77 và theo khu vực là 0,66. Nữ có điểm test trung bình 75,4 nhưng tỷ lệ duyệt 48%, trong khi nam đạt 73,2 điểm và tỷ lệ duyệt 54%. Nhóm 50+ đạt 74,1 điểm và tỷ lệ duyệt 42%, trong khi nhóm 30–39 đạt 73,0 điểm và tỷ lệ duyệt 55%.

Tỉnh lân cận có tỷ lệ duyệt 38%, thấp hơn mức khoảng 57% của hai khu vực còn lại, dù điểm test trung bình chỉ thấp hơn 0,6 điểm. Các số liệu cho thấy nguy cơ thiên lệch trong nhãn lịch sử cần được điều tra, chưa đủ để kết luận nguyên nhân hoặc mức độ công bằng của mô hình.

## 3. Thu thập

- **Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không?**

  - S1A_APP: 900 hồ sơ ứng tuyển qua ứng dụng CaseCo năm 2023–2024, không có bằng chứng đồng ý riêng cho huấn luyện.
  - S1B_APP: 1.000 hồ sơ ứng tuyển năm 2025–2026, có ô đồng ý riêng cho việc cải thiện tuyển dụng và huấn luyện bằng hồ sơ đã ẩn tên.
  - S2_MOI_GIOI: 450 hồ sơ mua từ công ty môi giới với giá 120 triệu đồng, chưa có bằng chứng về quyền sử dụng cho huấn luyện.
  - S3_DOI_TAC: 250 hồ sơ chuyển giao từ hãng taxi sáp nhập, mục đích ban đầu là vận hành đội xe, chưa có căn cứ cho mục đích huấn luyện tuyển dụng.

- **Nguồn nào bị loại, vì sao?** Loại S1A_APP, S2_MOI_GIOI và S3_DOI_TAC do chưa đủ căn cứ sử dụng cho mục đích huấn luyện; hai nguồn sau còn có vấn đề về tính tương thích của nhãn. Giữ S1B_APP có điều kiện, loại 23 hồ sơ đã phản đối và yêu cầu kiểm chứng việc ẩn tên cùng bằng chứng đồng ý trước khi huấn luyện.

## 4. Tiền xử lý và gán nhãn

- **Nhãn ket_qua do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán?** Nhãn do nhân viên tuyển dụng CaseCo quyết định trong quá khứ, gồm duyệt và từ chối. Đề bài chưa cung cấp đầy đủ tiêu chí gán nhãn; tỷ số duyệt theo tuổi 0,77 và khu vực 0,66 cho thấy cần rà soát nguy cơ thiên lệch của quyết định lịch sử. Mô hình học từ các nhãn này có thể lặp lại thiên lệch ngay cả khi không sử dụng trực tiếp thuộc tính được bảo vệ.

- **Nhóm đã lọc bỏ những dòng nào, bỏ cột nào?** Bộ lọc đã loại 1.600 hồ sơ từ ba nguồn không phù hợp và 23 hồ sơ phản đối huấn luyện. Theo phương án thuộc tính, loại `ho_ten`, `thiet_bi` và `phan_doi_huan_luyen` khỏi tập huấn luyện; giữ `ma_ho_so` làm khóa truy vết và `ket_qua` làm nhãn.

Chỉ đề xuất sử dụng `so_vi_pham` và `diem_bai_test` làm đặc trưng. Tám thuộc tính còn lại được giữ riêng để kiểm định, bao gồm `tuoi`, `gioi_tinh`, `hon_nhan` và `nam_kinh_nghiem`. Không tự động loại hồ sơ thiếu kinh nghiệm; cần kiểm định ảnh hưởng của dữ liệu thiếu theo giới tính.

## 5. Mục đích sử dụng

- **Được dùng cho việc gì?** Sau khi đáp ứng các điều kiện quản trị, dữ liệu được dùng để nghiên cứu, huấn luyện và kiểm định DriverFast nhằm hỗ trợ xét duyệt hồ sơ ứng tuyển tài xế tại CaseCo.

- **Không được dùng cho việc gì?**
  - Không sử dụng để quảng cáo hoặc bán thông tin ứng viên cho bên thứ ba.
  - Không sử dụng để nhận diện, theo dõi cá nhân hoặc suy đoán thuộc tính được bảo vệ phục vụ tuyển dụng.
  - Không sử dụng để tự động từ chối ứng viên mà không có cơ chế con người xem xét lại.
  - Không sử dụng cho mục đích mới khi chưa đánh giá căn cứ pháp lý và phạm vi sử dụng dữ liệu.

## 6. Phân phối

- **Ai được truy cập tập này, ở dạng nào? Có chia sẻ ra ngoài CaseCo không?** Đề xuất Trưởng phòng Tuyển dụng tài xế phê duyệt quyền truy cập theo mục đích; Data Engineering xử lý bản dữ liệu đã loại tên và các thuộc tính không được phép làm đặc trưng. Người kiểm định được truy cập riêng các thuộc tính cần thiết để đánh giá công bằng, với quyền hạn chế và nhật ký truy cập.

Không chia sẻ dữ liệu hồ sơ ra ngoài CaseCo khi chưa có phê duyệt và căn cứ phù hợp. Phương án phân quyền cần được đối chiếu với ma trận truy cập Day 05 trước khi áp dụng chính thức.

Tham chiếu ma trận truy cập Day 05 (`ngay-05/ma-tran-truy-cap.csv`): vai trò `van_hanh_tai_xe` được truy cập phục vụ mục đích `duyet_ho_so_tai_xe` với điều kiện `co_ticket;trong_ca`, áp dụng quyền `CHE` cho lớp `MAT` và `DAY_DU` cho lớp `HAN_CHE`. Vai trò `nha_khoa_hoc_du_lieu` có quyền `TOKEN` phục vụ mục đích `noi_bang_theo_khach`.

Ma trận hiện chưa quy định quyền tạo tập huấn luyện DriverFast hoặc truy cập bộ thuộc tính kiểm định công bằng. Vì vậy, các quyền dành cho Data Engineering và người kiểm định là đề xuất cần được Owner phê duyệt riêng theo mục đích sử dụng, nguyên tắc quyền tối thiểu và yêu cầu ghi nhật ký truy cập.

## 7. Bảo trì

- **Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần?** Đề xuất Trưởng phòng Tuyển dụng tài xế là Data Owner, Data Engineering là Custodian. Rà soát dữ liệu hằng tháng và trước mỗi phiên bản huấn luyện, kiểm tra chất lượng, nguồn gốc, trạng thái phản đối và nguy cơ thiên lệch.

- **Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào?** Tiếp nhận và xác minh yêu cầu, truy vết hồ sơ bằng `ma_ho_so`, ngừng sử dụng hồ sơ cho mục đích huấn luyện khi yêu cầu phản đối có hiệu lực và thực hiện xóa theo phạm vi được xác định. Nếu hồ sơ đã được sử dụng để huấn luyện, cần xác định các phiên bản mô hình bị ảnh hưởng, đánh giá biện pháp xử lý hoặc huấn luyện lại và ghi nhận bằng chứng thực hiện.

**Kết luận:** CHUA_DUNG_DUOC

**Lý do kết luận:** Tập dữ liệu còn 977 hồ sơ sau lọc nhưng vẫn có nhóm ít đại diện, tỷ số duyệt theo tuổi 0,77 và khu vực 0,66, cùng chênh lệch tỷ lệ thiếu kinh nghiệm 22 điểm phần trăm giữa nữ và nam. Cần kiểm chứng điều kiện ẩn tên, rà soát chất lượng và thiên lệch của nhãn trước khi cho phép huấn luyện. Các điều kiện khắc phục cần được cụ thể hóa thành yêu cầu đo lường Y5 và Y6.