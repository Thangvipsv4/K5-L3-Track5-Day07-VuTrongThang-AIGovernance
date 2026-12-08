# Charter quản trị dữ liệu CaseCo · v0 · Nhóm VuTrongThang (cá nhân)

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Kế thừa bảng RACI từ Day 02.

R: người thực hiện; A: người chịu trách nhiệm phê duyệt; C: người được tham vấn; I: người được thông báo.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | | C | C | R | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | A | C | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng/năm | A | C | | C | | I | | R |

Mỗi quyết định có đúng một người chịu trách nhiệm A.

Data Owner chịu trách nhiệm nghiệp vụ, Data Steward quản lý định nghĩa và chất lượng, Data Engineering thực hiện các biện pháp kỹ thuật với vai trò Custodian.

Nguồn: [RACI Day 02](https://github.com/Thangvipsv4/K5-L3-Track5-Day02-OneTeam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md).

## Glossary & catalog

Trạng thái: chưa có sản phẩm Day 03 để kế thừa. Các nội dung dưới đây là phương án đề xuất cho CaseCo, chưa phải kết quả thực nghiệm Day 03.

- Owner chương trình catalog: đề xuất Giám đốc Dữ liệu (CDO).
- Baseline độ phủ đủ owner, mô tả đã duyệt và phân loại dữ liệu cá nhân: chưa có số liệu đo Day 03.
- Mục tiêu đề xuất sau 90 ngày: ít nhất 90% trường trọng yếu có đủ ba thông tin; kiểm tra chất lượng mô tả trước khi duyệt.
- Mô tả do AI viết chỉ là bản nháp, phải đối chiếu nguồn và được người phụ trách nghiệp vụ duyệt.
- Data Steward đề xuất thuật ngữ, Data Owner phê duyệt; trạng thái gồm nháp, chờ duyệt và đã duyệt.
- Rà soát catalog và glossary hằng tháng hoặc khi thay đổi schema, định nghĩa nghiệp vụ.
- Không tính mô tả sao chép, owner không đúng hoặc phân loại chưa xác nhận vào độ phủ đạt yêu cầu.

Cần bổ sung sản phẩm và baseline thực tế của Day 03.

## Lineage và chất lượng dữ liệu

Kế thừa kết quả Day 04.

Với giá cước, trạng thái, mã tài xế, kênh, thời điểm ghi nhận và mã chuyến, Owner là Trưởng khối Vận hành, Steward là Steward dữ liệu chuyến đi, Custodian là Trưởng Data Engineering.

Với số tiền và đơn vị thanh toán, đề xuất Giám đốc Tài chính làm Owner, Chuyên viên đối soát thanh toán làm Steward và Trưởng Data Engineering làm Custodian.

- Owner chương trình chất lượng dữ liệu: đề xuất Giám đốc Dữ liệu (CDO).
- Có 12 quy tắc đề xuất: giá cước 3, trạng thái 2, mã tài xế 2, kênh 1, số tiền 1, đơn vị thanh toán 1, thời điểm ghi nhận 1 và mã chuyến 1.
- SLA khoanh vùng sự cố: mức 1 là 2 giờ, mức 2 là 8 giờ, mức 3 là 24 giờ.
- Cách ly dữ liệu sai nghiêm trọng trước khi đưa vào báo cáo hoặc mô hình. Cảnh báo các trường hợp cần xác minh. Chưa đề xuất chặn toàn bộ pipeline.
- Lineage có 12 cạnh. Thay đổi đơn vị giá cước có nguy cơ làm sai đặc trưng gia_tb_vnd.
- Hợp đồng chất lượng đề xuất gồm sáu cột, báo trước 7 ngày khi thay đổi kiểu hoặc đơn vị. Hợp đồng chưa được xác nhận chính thức.
- Ví dụ quy tắc 1-10-100: chi phí phòng ngừa 100.000 đồng, sửa sau khi nhập 1 triệu đồng, xử lý hậu quả 10 triệu đồng. Đây là số liệu minh họa.
- Kết quả do AI tạo từ caseco-dq-rule và caseco-dq-incident phải được kiểm tra nguồn, bằng chứng, ngưỡng, Owner và nguyên nhân gốc trước khi sử dụng.
- Rà soát quy tắc và ngưỡng hằng tháng hoặc khi thay đổi nguồn, schema và phát sinh sự cố.

Nguồn Day 04:

- [Charter Day 04](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/van-hanh/charter-v0.md).
- [Quy tắc CDE](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/chat-luong/quy-tac-cde.md).
- [SLA](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/chat-luong/sla.csv).
- [Lineage cột](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md).
- [Kết quả thực nghiệm Day 04](https://github.com/Thangvipsv4/K5-L3-Track5-DAY04-2A202604022-VuTrongThang-DataQuality/blob/main/ngay-04/lab-4-skill-off.md#L24-L39). Số liệu từ các lượt chạy profile.py là kết quả quan sát, còn chờ đối soát nghiệp vụ.

## Phân loại, truy cập và vòng đời

Chính sách đề xuất dựa trên kết quả Lab 5.

### 1. Phân loại dữ liệu

CaseCo sử dụng bốn lớp:

| Lớp | Quy tắc xử lý tối thiểu |
|---|---|
| CONG_KHAI | Được chia sẻ và sử dụng với AI sau khi xác nhận đã duyệt công bố |
| NOI_BO | Lưu trong hệ thống nội bộ, truyền qua kết nối bảo mật, không tự ý chia sẻ ra ngoài |
| MAT | Mã hóa khi lưu và truyền, giới hạn quyền truy cập, che hoặc token hóa khi phân tích; không đưa bản gốc lên AI công cộng |
| HAN_CHE | Mã hóa, phê duyệt truy cập, ghi nhật ký, giới hạn người nhận và mục đích; không đưa lên AI công cộng |

Đã thực hiện phân loại 20 trường trong [phan-loai-truong.csv](https://github.com/Thangvipsv4/K5-L3-Track5-Day05-VuTrongThang-SecurityLifecycle/blob/main/ngay-05/phan-loai-truong.csv).

### 2. Phân loại pháp lý

Phân biệt dữ liệu cá nhân cơ bản, nhạy cảm và không phải dữ liệu cá nhân theo Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP.

Dữ liệu cá nhân nhạy cảm được ưu tiên xếp HAN_CHE. Dữ liệu cá nhân cơ bản vẫn có thể thuộc HAN_CHE nếu rủi ro cao.

Dữ liệu quan trọng và dữ liệu cốt lõi phải được đối chiếu với quy định và danh mục theo Luật Dữ liệu, không mặc nhiên đồng nhất với lớp HAN_CHE hoặc CDE.

### 3. Phê duyệt phân loại

Đề xuất Data Steward lập phân loại, Data Owner phê duyệt trong 5 ngày làm việc.

DPO được tham vấn khi trường chứa dữ liệu cá nhân hoặc có rủi ro quyền riêng tư.

### 4. Mô hình truy cập

Áp dụng RBAC kết hợp ABAC, đặc quyền tối thiểu và mặc định từ chối.

Ví dụ: tổng đài viên chỉ được xem số điện thoại thật để gọi lại khách khi có ticket hợp lệ và đang trong ca.

Xem [ma-tran-truy-cap.csv](https://github.com/Thangvipsv4/K5-L3-Track5-Day05-VuTrongThang-SecurityLifecycle/blob/main/ngay-05/ma-tran-truy-cap.csv).

Kết quả kiểm thử: 5 yêu cầu được cấp, 5 yêu cầu bị từ chối, không có yêu cầu cấp một phần.

### 5. Phê duyệt quyền Hạn chế

Đề xuất Data Owner phê duyệt quyền, tham vấn DPO khi có dữ liệu cá nhân nhạy cảm.

Data Engineering thực thi quyền đã duyệt. Người yêu cầu không được tự phê duyệt.

Rà soát quyền hằng quý và thu hồi khi nhân viên nghỉ việc hoặc thay đổi nhiệm vụ.

### 6. Kỹ thuật bảo vệ

- CONG_KHAI: sử dụng phiên bản đã được phê duyệt công bố.
- NOI_BO: xác thực người dùng và bảo mật đường truyền.
- MAT: mã hóa khi lưu, truyền; che hoặc token hóa khi hiển thị và phân tích.
- HAN_CHE: mã hóa, kiểm soát truy cập theo điều kiện, ghi nhật ký; chỉ cung cấp dạng dữ liệu tối thiểu cần thiết.

Số điện thoại được token hóa để nối bảng. Các PII bắt buộc còn lại được thay bằng nhãn.

Xem [chinh-sach-che.json](https://github.com/Thangvipsv4/K5-L3-Track5-Day05-VuTrongThang-SecurityLifecycle/blob/main/ngay-05/chinh-sach-che.json).

### 7. Quản lý khóa

Đề xuất Trưởng Data Engineering chịu trách nhiệm vận hành hệ thống quản lý khóa theo quyền được phê duyệt.

Khóa token và khóa mã hóa được lưu trong hệ thống quản lý bí mật, không lưu trong repository và không giao cho nhà khoa học dữ liệu nhận bản xuất.

Trong Lab 5, khóa token ngẫu nhiên chỉ tồn tại trong tiến trình thực nghiệm. Chưa triển khai hệ thống quản lý khóa thực tế.

### 8. Lưu giữ và Legal Hold

Áp dụng lịch cho 10 tập dữ liệu trong [lich-luu-giu.csv](https://github.com/Thangvipsv4/K5-L3-Track5-Day05-VuTrongThang-SecurityLifecycle/blob/main/ngay-05/lich-luu-giu.csv).

Data Owner ký phê duyệt xóa sau khi kiểm tra nghĩa vụ lưu giữ và Legal Hold. Data Engineering thực thi và lưu bằng chứng trong nhật ký kiểm toán.

Đề xuất Pháp chế hoặc người có thẩm quyền pháp lý phê duyệt việc đặt và gỡ Legal Hold.

Kết quả mô phỏng ngày 03/12/2026:

- GIỮ: 97.166.000 dòng.
- XOA: 22.495.000 dòng.
- AN_DANH: 202.398.000 dòng.
- LUU_TRU_LANH: 0 dòng.
- GIỮ PHÁP LÝ: 1.989.000 dòng.

Không thực hiện xóa dữ liệu thật.

### 9. Câu hỏi Pháp chế

Câu hỏi cần gửi: quy định tại Điều 27 khoản 3 Nghị định 53/2022/NĐ-CP còn áp dụng cho nhật ký đăng nhập của CaseCo tại ngày đánh giá hay không? Nếu không, văn bản nào quy định thời hạn và mốc tính phù hợp?

Trạng thái: đã chuẩn bị câu hỏi, chưa có bằng chứng đã gửi hoặc nhận phản hồi từ Pháp chế.

Xem toàn bộ kết quả tại [Lab 5](https://github.com/Thangvipsv4/K5-L3-Track5-Day05-VuTrongThang-SecurityLifecycle/blob/main/ngay-05/lab-5.md).

## Bảo vệ dữ liệu cá nhân

- **Cơ sở pháp lý.** Ghép xe và tính cước dựa trên việc thực hiện thỏa thuận theo điểm d khoản 1 Điều 19 Luật 91/2025/QH15. Gửi SMS tiếp thị và ghi âm khiếu nại cần sự đồng ý riêng cho từng mục đích theo Điều 9. Bằng chứng đồng ý cho ghi âm chờ xác minh.
- **Đồng ý.** Xin lựa chọn chủ động theo từng mục đích, không bật sẵn. Lưu lựa chọn, thời điểm và phiên bản thông báo. Cho rút qua app hoặc CSKH và chuyển yêu cầu đến bên xử lý liên quan.
- **Yêu cầu của chủ thể.** App hoặc CSKH tiếp nhận và xác minh qua tài khoản hoặc ticket. Đề xuất Trưởng khối Vận hành chịu trách nhiệm theo dõi hạn. Phản hồi trong 2 ngày làm việc. Hạn thực hiện khi CaseCo tự xử lý hoặc cần bên ngoài cùng thực hiện lần lượt là 10/15 ngày cho xem, sửa, cung cấp; 15/20 ngày cho rút đồng ý, hạn chế, phản đối; 20/30 ngày cho xóa. [Bản đồ mục đích](https://github.com/Thangvipsv4/K5-L3-Track5-DAY06-2A202604022-VuTrongThang-PrivacyLaw/blob/main/ngay-06/ban-do-muc-dich.csv) · [Lineage](https://github.com/Thangvipsv4/K5-L3-Track5-DAY06-2A202604022-VuTrongThang-PrivacyLaw/blob/main/du-lieu/lineage.csv) · [Nghị định 356/2025/NĐ-CP, Điều 5](https://vanban.chinhphu.vn/?docid=216387&pageid=27160).
- **Chuyển ra nước ngoài.** Trong FaceCheck/SafeScore, A2 (API) và C1 (sao lưu) đã xác nhận đích ở Singapore; A4, B2–B5 và C2 còn chờ xác minh vị trí. Trong bản đồ dữ liệu khách, nền tảng quảng cáo và nơi sao lưu vận hành ở nước ngoài. Tình trạng nộp hồ sơ chờ xác minh.
- **DPIA.** FaceCheck/SafeScore: DUNG thiết kế hiện tại, R6 còn 9/9, người ký đề xuất là Trưởng vận hành tài xế. Ghi âm khiếu nại: CHAP_NHAN_CO_DIEU_KIEN, hai rủi ro còn 6/9, người ký đề xuất là Trưởng khối Vận hành. Chữ ký thực tế chờ xác nhận. [DPIA Lab 6](https://github.com/Thangvipsv4/K5-L3-Track5-DAY06-2A202604022-VuTrongThang-PrivacyLaw/blob/main/ngay-06/dpia.md) · [DPIA ghi âm](https://github.com/Thangvipsv4/K5-L3-Track5-DAY06-2A202604022-VuTrongThang-PrivacyLaw/blob/main/capstone/dpia-nhap.md).
- **Công bố dữ liệu.** Bảng 12 dòng áp dụng ngưỡng nhóm tối thiểu 3, đạt k = 3 và l = 1. Trước khi công bố, rà từng nhóm có cùng giá trị nhạy cảm vì có thể suy ra giá trị này dù chưa nhận diện được cá nhân. [Quy tắc khái quát](https://github.com/Thangvipsv4/K5-L3-Track5-DAY06-2A202604022-VuTrongThang-PrivacyLaw/blob/main/ngay-06/khai-quat.json).
- **Báo cáo vi phạm.** Đề xuất đầu mối bảo vệ dữ liệu nhận báo cáo nội bộ và điều phối thông báo tới người bị ảnh hưởng và cơ quan chuyên trách khi thuộc diện. Người được bổ nhiệm và thông tin liên hệ chờ xác nhận.

## Quản trị AI

- **Danh mục và ưu tiên quản trị:** CaseCo có 15 mục trong danh mục, gồm 11 hệ thống AI và 4 quy tắc cố định. Trong 11 hệ thống AI có 8 hệ thống tác động nội bộ CAO và 4 Shadow AI. Theo phân loại pháp lý của bài, có 0 hệ thống mức CAO, 2 mức TRUNG_BINH và 9 mức THAP. Ưu tiên quản trị ChatMau (A13) vì được báo cáo sử dụng hằng ngày với thông tin cá nhân khách hàng và có điểm rủi ro 20. Đồng thời ưu tiên kiểm soát trợ lý lập trình A12 và giữ quyết định chưa phê duyệt huấn luyện DriverFast A10. Cả ba rủi ro R01, R05 và R06 đều có điểm 20 theo đánh giá đề xuất. Tham chiếu [Danh mục AI](../khung-ai/danh-muc-ai.csv) và [Sổ rủi ro](../../ngay-07/risk-register.csv).

- **Kiểm soát quản trị dữ liệu được kế thừa:** K1 – catalog và lineage tại giai đoạn dữ liệu và xây dựng; K2 – chất lượng dữ liệu tại giai đoạn dữ liệu; K3 – phân loại dữ liệu tại giai đoạn dữ liệu và xây dựng; K4 – ma trận truy cập tại giai đoạn dữ liệu và triển khai; K5 – lưu giữ và tiêu hủy tại giai đoạn dữ liệu và thu hồi; K6 – cơ sở pháp lý và sự đồng ý tại giai đoạn định hình và dữ liệu; K7 – DPIA tại giai đoạn định hình và triển khai; K8 – quyền của chủ thể tại giai đoạn dữ liệu. Ví dụ, quyền phản đối huấn luyện được thực hiện bằng cách lọc hồ sơ đã phản đối trước khi lập tập dữ liệu, tránh sử dụng hồ sơ không đáp ứng điều kiện. Tham chiếu [Vòng đời AI](../../ngay-07/vong-doi.csv).

- **Kiểm soát mới riêng cho AI:** M1 thuộc giai đoạn KIEM_DINH, thực hiện kiểm định độ chính xác và công bằng trước khi phát hành, hoãn phát hành nếu không đạt tiêu chí. M2 thuộc giai đoạn GIAM_SAT, theo dõi suy giảm chất lượng, thiên lệch và sai sót sau triển khai; Owner yêu cầu điều tra hoặc tạm dừng khi chỉ số vượt ngưỡng đã thống nhất. Đây là các kiểm soát thiết kế, chưa có bằng chứng vận hành thực tế. Tham chiếu [Vòng đời AI](../../ngay-07/vong-doi.csv).

- **Datasheet bắt buộc trước huấn luyện:** Mỗi phiên bản tập dữ liệu phải có Datasheet đánh giá nguồn gốc, căn cứ sử dụng, thành phần, nhãn, biến đại diện, mục đích sử dụng, phân phối và bảo trì. Data Owner nghiệp vụ chịu trách nhiệm phê duyệt. Với DriverFast, đề xuất Trưởng phòng Tuyển dụng tài xế là người duyệt. Tập dữ liệu hiện còn 977 hồ sơ từ S1B_APP sau khi loại 1.600 hồ sơ thuộc ba nguồn không phù hợp và 23 hồ sơ phản đối. Kết luận CHUA_DUNG_DUOC được giữ cho bản dữ liệu hiện tại. Chỉ xem xét phê duyệt lại khi đáp ứng Y5 về đồng ý, phản đối và ẩn tên với ngưỡng 100% hồ sơ đạt, 0 vi phạm; Y6 về rà soát độc lập nhãn lịch sử với tối thiểu 30 hồ sơ mỗi nhóm đã xác định và 0 trường hợp thiếu căn cứ hoặc bất đồng chưa xử lý. Tham chiếu [Datasheet](../../ngay-07/datasheet.md) và [Yêu cầu kiểm được](../../ngay-07/yeu-cau-kiem-duoc.csv).

- **Thuộc tính được bảo vệ và biến đại diện:** Giữ riêng tuổi, giới tính và tình trạng hôn nhân để kiểm định công bằng, không đưa vào đầu vào mô hình. Loại họ tên và thiết bị khỏi tập huấn luyện vì tên đệm có Cramér's V = 1,00 với giới tính và thiết bị có V = 0,33 với nhóm tuổi. Giữ riêng số năm kinh nghiệm để kiểm định do tỷ lệ thiếu ở nữ là 25%, nam là 3%; không tự động loại hồ sơ thiếu trường này. Hai đặc trưng được đề xuất là số vi phạm giao thông và điểm bài test. Quyền truy cập bộ thuộc tính kiểm định phải được phê duyệt riêng, giới hạn theo mục đích và ghi nhật ký. Việc tách các thuộc tính trên bản xuất thực tế vẫn cần kiểm chứng trước khi huấn luyện. Tham chiếu [Quyết định thuộc tính](../../ngay-07/quyet-dinh-thuoc-tinh.csv).

- **Bốn yêu cầu kiểm được từ nguyên tắc AI của OECD:** Owner đề xuất cho cả bốn yêu cầu là Trưởng phòng Tuyển dụng tài xế.

  | Yêu cầu | Chỉ số | Ngưỡng | Nhịp kiểm |
  |---|---|---|---|
  | Y1 – Công bằng | Tỷ lệ đề xuất duyệt thấp nhất chia tỷ lệ cao nhất giữa các nhóm giới tính | Tối thiểu 0,8; ít nhất 30 hồ sơ kiểm định mỗi nhóm | Mỗi phiên bản |
  | Y2 – Minh bạch | Tỷ lệ thông báo từ chối có lý do phù hợp với hồ sơ và hướng dẫn xem xét lại | 100% | Mỗi quyết định |
  | Y3 – An toàn | Tỷ lệ hồ sơ có đầu vào thiết yếu không hợp lệ được chuyển sang xử lý thủ công thay vì phát đề xuất tự động | 100% | Mỗi phiên bản |
  | Y4 – Trách nhiệm giải trình | Tỷ lệ khiếu nại về đề xuất AI được xem xét đúng hạn | 100% trong 3 ngày làm việc kể từ khi tiếp nhận | Hằng tuần |

  Với Y1, nếu nhóm có dưới 30 hồ sơ hoặc tỷ lệ đề xuất duyệt cao nhất bằng 0 thì ghi nhận chỉ số không tính được và hoãn phát hành. Nếu tỷ lệ thấp nhất bằng 0 trong khi tỷ lệ cao nhất dương thì tỷ số bằng 0 và không đạt yêu cầu. Mốc 30 hồ sơ và các ngưỡng trên là đề xuất quản trị nội bộ, không phải quy định pháp luật hoặc bảo đảm độ tin cậy thống kê.

  Tham chiếu [Yêu cầu kiểm được Y1–Y6](../../ngay-07/yeu-cau-kiem-duoc.csv) và [Báo cáo số liệu Datasheet](../../ket-qua/so-lieu-datasheet.md).

**Ghi nhận sử dụng AI:** ChatGPT hỗ trợ tổng hợp nội dung, giải thích số liệu và soạn bản nháp. Codex hỗ trợ đối chiếu dữ liệu, phản biện phương án và chạy các script kiểm tra. Các chức danh đề xuất, điểm đánh giá rủi ro, ngưỡng kiểm định và biện pháp kiểm soát cần được xác minh trước khi áp dụng thực tế.

**Nguồn kế thừa:** [Charter Day 06](https://github.com/Thangvipsv4/K5-L3-Track5-DAY06-2A202604022-VuTrongThang-PrivacyLaw/blob/main/capstone/van-hanh/charter-v0.md).