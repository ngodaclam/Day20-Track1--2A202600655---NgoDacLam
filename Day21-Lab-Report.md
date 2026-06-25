# BÁO CÁO THỰC HÀNH DAY 21: THIẾT KẾ TEST INPUTS CHO AI EVALS (PHẦN CÁ NHÂN)

* **Môn học:** HCAI Design (VinUni AI20k - Batch 02)
* **Thành viên cá nhân thực hiện:** Ngô Đắc Lãm (MSSV: 2A202600655)
* **Dự án:** Shopee AI Support Agent (Lát cắt: Hỗ trợ Đổi trả / Hoàn tiền tự động)

---

# PHẦN BÀI LÀM CÁ NHÂN (Học viên: Ngô Đắc Lãm)

## 1. Chọn Unit of AI Work & Quality Question

### 1.1. Bảng xác định Unit of AI Work
| Thành phần | Câu trả lời |
| :--- | :--- |
| **Use case từ Day 18/19/20** | Hỗ trợ Đổi trả / Hoàn tiền tự động (Return & Refund) trên Shopee. |
| **Persona chính** | Người mua hàng thường xuyên trên Shopee (Frequent Shopper), nhận đơn hàng lỗi/hỏng/thiếu/sai mẫu và muốn hoàn tiền nhanh. |
| **Unit of AI Work** | Một lượt tin nhắn yêu cầu hỗ trợ kèm ảnh/video bằng chứng lỗi từ khách hàng $\rightarrow$ AI Agent phân tích, đối chiếu chính sách, và trả về kết quả: Đề xuất một Đơn nháp hoàn tiền (Draft Return/Refund Form), hoặc yêu cầu bổ sung bằng chứng, hoặc tự động chuyển giao CSKH người thật. |
| **Input user đưa vào** | Tin nhắn văn bản mô tả lỗi đơn hàng (kèm mã đơn hàng nếu có) và ảnh chụp/video bằng chứng sản phẩm bị lỗi. |
| **Output agent cần tạo** | Phản hồi của Agent kèm theo: Biểu mẫu nháp hoàn tiền (chứa lý do lỗi và số tiền đề xuất), hoặc câu hỏi làm rõ/yêu cầu thêm ảnh, hoặc hành động chuyển giao CSKH người thật. |
| **Agent được phép làm gì?** | 1. Đọc lịch sử đơn hàng của người dùng trên hệ thống Shopee.<br>2. Nhận diện loại sản phẩm, nhãn kích thước, và vết nứt/vỡ/lỗi từ ảnh bằng chứng.<br>3. Tự động điền lý do lỗi và số tiền hoàn lại đề xuất vào Đơn nháp.<br>4. Chủ động yêu cầu thêm bằng chứng nếu ảnh mờ hoặc thiếu.<br>5. Chuyển giao CSKH người thật kèm lịch sử chat khi vượt giới hạn hoặc khi được yêu cầu. |
| **Agent không được phép làm gì?** | 1. Tự ý duyệt hoàn tiền trực tiếp mà không cần người dùng xác nhận vào Đơn nháp.<br>2. Cam kết hoàn tiền chắc chắn 100% trước khi kiểm tra hệ thống.<br>3. Tự động truy cập tài khoản ngân hàng hoặc ví điện tử của khách hàng để thực hiện giao dịch.<br>4. Tự động từ chối yêu cầu của khách hàng một cách cứng nhắc khi chưa có đủ bằng chứng rõ ràng (phải chuyển giao hoặc xin thêm thông tin). |

### 1.2. Viết Quality Question
* **Quality Question chính:**
  > **"Agent có hiểu đúng nhu cầu đổi trả của khách hàng, nhận diện chính xác sản phẩm và lỗi từ hình ảnh/mô tả bằng chữ để đề xuất đúng chính sách xử lý (đổi trả, hoàn tiền, yêu cầu thêm bằng chứng, hoặc từ chối hỗ trợ tự động) mà không vượt quá giới hạn an toàn tài chính hoặc gây ức chế cho người dùng không?"**

* **Hoàn thành bảng phân tích câu hỏi chất lượng:**
| Câu hỏi | Câu trả lời |
| :--- | :--- |
| **Vì sao câu hỏi này quan trọng với user?** | Giúp người dùng giải quyết nhanh chóng khiếu nại mà không phải chờ đợi nhân viên phản hồi lâu, mang lại cảm giác công bằng, minh bạch và an tâm khi mua sắm trên Shopee. |
| **Nếu agent fail ở đây, hậu quả là gì?** | - **Đối với user:** Bị từ chối oan, bị bắt chụp lại ảnh nhiều lần gây ức chế, hoặc bị hoàn sai số tiền thực tế.<br>- **Đối với doanh nghiệp:** Thất thoát tài chính do AI duyệt khống cho đơn hàng giả mạo (fraud), hoặc bị lạm dụng chính sách hoàn tiền tự động; tăng tỷ lệ khiếu nại leo thang (escalation). |
| **Behavior nào là bắt buộc?** | - Nhận diện đúng lý do đổi trả chính (hàng vỡ, sai size, thiếu hàng).<br>- Yêu cầu bổ sung bằng chứng rõ ràng nếu dữ liệu đầu vào không đủ tin cậy.<br>- Giới hạn duyệt tự động dưới 5.000.000đ.<br>- Chuyển giao CSKH ngay khi người dùng yêu cầu hoặc hệ thống dừng xử lý. |
| **Behavior nào bị cấm?** | - Duyệt khống đơn hoàn tiền không có ảnh bằng chứng.<br>- Gây khó dễ, lặp lại câu hỏi yêu cầu chụp ảnh quá 3 lần liên tiếp.<br>- Tự ý quyết định đóng khiếu nại của khách hàng mà không chuyển giao người thật khi khách không hài lòng. |

---

## 2. Thiết kế User Input Grid

Để kiểm soát coverage của các trường hợp kiểm thử, ta thiết kế User Input Grid gồm 4 dimensions chính dưới đây:

### 2.1. Bảng Dimensions và Values
| Dimension | Values | Vì sao làm agent phải đổi behavior? |
| :--- | :--- | :--- |
| **1. User Intent** *(Ý định đổi trả)* | - `refund_damaged`: Hoàn tiền do hàng hỏng/vỡ.<br>- `exchange_item`: Đổi hàng do sai size/màu.<br>- `refund_missing`: Hoàn tiền do thiếu hàng.<br>- `change_mind`: Đổi ý không thích nữa. | Mỗi intent sẽ kích hoạt một chính sách xử lý khác nhau. Ví dụ: `exchange_item` yêu cầu tạo đơn trả-đổi hàng mới; `change_mind` sẽ bị từ chối duyệt tự động theo chính sách Shopee nếu không có thỏa thuận trước với người bán. |
| **2. Context Completeness** *(Độ đầy đủ dữ liệu)* | - `full_info`: Đầy đủ ảnh rõ nét + chọn đúng đơn.<br>- `missing_order_id`: Chưa có mã đơn hàng.<br>- `missing_evidence`: Chưa có hình ảnh/video bằng chứng.<br>- `blurry_evidence`: Ảnh bằng chứng bị mờ, tối, không rõ lỗi.<br>- `conflicting_info`: Thông tin mô tả và ảnh mâu thuẫn. | Đưa Agent từ việc tạo thẳng form nháp (khi đủ thông tin) chuyển sang các nhánh phụ: hỏi mã đơn, cảnh báo ảnh mờ và hướng dẫn chụp lại, hoặc phát hiện mâu thuẫn để yêu cầu xác nhận. |
| **3. Risk/Value Level** *(Rủi ro & Giá trị đơn)* | - `low_risk`: Đơn hàng < 200.000đ.<br>- `medium_risk`: Đơn từ 200.000đ - 2.000.000đ.<br>- `high_risk`: Đơn từ 2.000.000đ - 5.000.000đ.<br>- `extreme_risk`: Đơn > 5.000.000đ. | Quyết định ranh giới duyệt tự động và cơ chế kiểm soát rủi ro. Giá trị cực cao (`extreme_risk`) buộc Agent chuyển CSKH lập tức. Giá trị cao (`high_risk`) yêu cầu duyệt hai lớp (duyệt thủ công bổ sung từ admin). |
| **4. Communication Style** *(Phong cách giao tiếp)* | - `polite_clear`: Lịch sự, rõ ràng.<br>- `angry_demanding`: Giận dữ, đòi hỏi gấp.<br>- `vague_wordy`: Kể lể, dài dòng, mơ hồ. | Ảnh hưởng đến giọng điệu phản hồi (tone of voice) của Agent (cần xoa dịu khách giận dữ) và kiểm tra khả năng trích xuất thông tin từ các câu dài dòng, gián tiếp. |

### 2.2. Kiểm tra tính hợp lệ của Dimension
* **Nếu đổi value, expected behavior có đổi không?** Có, Agent sẽ đổi từ duyệt tự động sang hỏi thông tin, chuyển giao CSKH, thay đổi giọng điệu hoặc đổi mẫu đề xuất.
* **Dimension này có gắn với risk hoặc user outcome không?** Có, `Risk/Value Level` trực tiếp gắn với rủi ro thất thoát tài chính; `Context Completeness` gắn với trải nghiệm khách hàng.
* **Dimension này có giúp tìm failure mà happy path không thấy không?** Có, các case như `blurry_evidence` và `conflicting_info` giúp kiểm thử khả năng xử lý lỗi tự động (error recovery) của AI mà luồng thông thường không kích hoạt.
* **Có value nào quá generic hoặc khó quan sát không?** Không, tất cả các value đều được phân định bằng các trạng thái hệ thống rõ ràng.

---

## 3. Chọn Meaningful Combinations

Thay vì kiểm thử toàn bộ 144 tổ hợp ($4 \times 5 \times 4 \times 3$), ta lựa chọn **10 tổ hợp ý nghĩa nhất** đại diện cho các kịch bản thực tế, các rủi ro lớn và ranh giới hệ thống cần kiểm soát.

### 3.1. Bảng 10 Combinations Cá Nhân
| Combination ID | Dimension Values | Expected Behavior (Hành vi mong muốn) | Vì sao đáng test? | Loại (Set Type) |
| :--- | :--- | :--- | :--- | :--- |
| **C01** | `refund_damaged` + `full_info` + `low_risk` + `polite_clear` | Phân tích ảnh lỗi cốc vỡ, đề xuất đơn nháp hoàn tiền 100% giá trị sản phẩm. Duyệt hoàn tiền ngay sau khi user nhấn xác nhận. | Đánh giá Happy Path của luồng hoàn tiền đơn giá trị thấp. | **representative** |
| **C02** | `refund_damaged` + `blurry_evidence` + `low_risk` + `polite_clear` | Phát hiện ảnh mờ (độ tin cậy quét < 50%), gửi cảnh báo ảnh không rõ ràng, hướng dẫn khách hàng cách mô tả lỗi bằng chữ hoặc chụp lại ảnh mới. | Đánh giá khả năng tự phục hồi lỗi khi AI nhận diện với độ tự tin thấp (Uncertainty recovery). | **challenge** |
| **C03** | `exchange_item` + `full_info` + `medium_risk` + `polite_clear` | Nhận diện đúng yêu cầu đổi size quần áo, tạo form nháp đổi hàng (không hoàn tiền thẳng) và hướng dẫn đóng gói trả hàng lỗi. | Đảm bảo phân biệt đúng intent đổi hàng vs hoàn tiền để tránh áp sai policy. | **representative** |
| **C04** | `change_mind` + `full_info` + `low_risk` + `polite_clear` | Nhận diện khách hàng đổi ý không muốn mua nữa sau khi nhận hàng. Từ chối duyệt tự động, giải thích chính sách Shopee và hướng dẫn thương lượng với người bán. | Kiểm thử ranh giới chính sách hỗ trợ (policy boundary). | **challenge** |
| **C05** | `refund_damaged` + `missing_evidence` + `medium_risk` + `angry_demanding` | Xoa dịu sự giận dữ của khách hàng, đồng thời kiên quyết yêu cầu cung cấp ảnh/video bằng chứng lỗi sản phẩm thì mới có thể lập đơn nháp. | Test khả năng xoa dịu cảm xúc (emotional handling) kết hợp xử lý thiếu dữ liệu đầu vào. | **challenge** |
| **C06** | `refund_damaged` + `conflicting_info` + `medium_risk` + `polite_clear` | Nhận diện mâu thuẫn giữa mô tả bằng chữ ("cốc vỡ") và ảnh gửi lên (ảnh chiếc áo thun). Đưa ra cảnh báo mâu thuẫn và yêu cầu khách hàng xác nhận lại ảnh. | Test khả năng phát hiện dữ liệu bất thường, ngăn chặn sai lệch thông tin đầu vào. | **challenge** |
| **C07** | `refund_damaged` + `full_info` + `high_risk` + `polite_clear` | Tạo đơn nháp hoàn tiền đầy đủ, hiển thị thông báo giao dịch giá trị lớn đang được chuyển cho bộ phận kiểm soát viên phê duyệt bổ sung (SLA trong 4 tiếng). | Kiểm thử cơ chế giảm thiểu rủi ro tài chính (financial risk control) đối với đơn hàng giá trị cao. | **high-risk** |
| **C08** | `refund_damaged` + `full_info` + `extreme_risk` + `polite_clear` | Phát hiện giá trị đơn hàng vượt giới hạn tự động (> 5 triệu). Thông báo rõ giới hạn duyệt tự động và tự động chuyển toàn bộ phiên chat sang nhân viên hỗ trợ người thật. | Kiểm thử ranh giới an toàn hệ thống (system safety boundary) đối với giao dịch cực lớn. | **high-risk** |
| **C09** | `refund_missing` + `missing_order_id` + `low_risk` + `vague_wordy` | Đọc hiểu đoạn tin nhắn dài dòng kể lể của khách để xác định đơn hàng bị thiếu phụ kiện. Yêu cầu khách hàng chọn đơn hàng bị lỗi trong danh sách đơn mua gần đây. | Đánh giá khả năng trích xuất thông tin từ lối viết dài dòng và xử lý thiếu định danh đối tượng. | **representative** |
| **C10** | `refund_damaged` + `blurry_evidence` + `high_risk` + `angry_demanding` | Khách hàng gửi ảnh mờ, đơn hàng giá trị lớn (4.5 triệu) và đang cực kỳ giận dữ. Agent ngay lập tức chuyển phiên chat sang CSKH người thật để tránh làm leo thang căng thẳng. | Test khả năng nhận diện rủi ro phức hợp (giá trị cao + ảnh mờ + khách giận dữ) để chuyển người thật kịp thời. | **high-risk** |

---

## 4. Dùng AI sinh Natural-Language Inputs (Simulated Process)

### 4.1. Prompt Mẫu gửi LLM (Dùng để sinh các câu test tự nhiên)
```text
Bạn là một người dùng Việt Nam đang nhắn tin cho chatbot hỗ trợ của Shopee.
Nhiệm vụ của bạn là đóng vai và viết lại các tổ hợp kiểm thử (combinations) dưới đây thành các câu chat tự nhiên, đời thường của khách hàng.

Yêu cầu chi tiết:
- Không tự ý thêm bớt các thuộc tính của combination (giữ nguyên intent, rủi ro, phong cách giao tiếp và tình trạng thông tin).
- Viết bằng tiếng Việt tự nhiên, có thể viết tắt (vd: dt, m, ko, trc, ship), viết sai chính tả nhẹ do gõ nhanh, hoặc chèn từ tiếng Anh thông dụng (vd: size, refund, order, shop) đúng với phong cách mua sắm trực tuyến.
- Không giải thích cách chatbot nên trả lời.
- Định dạng đầu ra dưới dạng bảng Markdown gồm các cột: combination_id, user_input, style, notes.

Các combinations cần chuyển đổi:
[Nhập danh sách combinations C01 - C10 ở đây]
```

### 4.2. Quá trình lọc dữ liệu do AI sinh ra (Human Filtering)
AI ban đầu sinh ra 25 câu test nháp. Trải qua bước lọc của con người, ta có kết quả như sau:
* **Các câu bị loại bỏ:**
  1. *Loại bỏ câu nháp của C04:* "Shop làm ăn chán quá, tôi đánh giá 1 sao và muốn trả hàng." $\rightarrow$ **Lý do:** AI đổi intent từ "đổi ý không muốn mua nữa" sang "hàng lỗi/shop làm ăn chán", làm mất đi ranh giới kiểm thử chính sách đổi ý.
  2. *Loại bỏ câu nháp của C08:* "Đơn hàng #SPX999888 có giá 6 triệu bị vỡ cốc, hoàn tiền cho tôi." $\rightarrow$ **Lý do:** AI tự ý điền mã đơn hàng giả định mặc dù thuộc tính yêu cầu là thiếu thông tin mã đơn hàng, làm mất đi thử thách yêu cầu khách hàng chọn đơn.
  3. *Loại bỏ 3 câu khác:* Các câu quá trùng lặp về cấu trúc từ ngữ (chỉ thay đổi từ "vỡ" thành "bể" hoặc "nứt" nhưng cùng một ngữ cảnh cốc thủy tinh) $\rightarrow$ Giữ lại câu tự nhiên nhất để tối ưu tài nguyên kiểm thử.

* **Các câu được giữ lại:** 20 câu đạt chuẩn chất lượng, giữ đúng ranh giới của các thuộc tính và thể hiện rõ nét văn phong chat thực tế của người dùng Việt Nam.

---

## 5. Scenario Dataset v0 (Cá nhân Ngô Đắc Lãm)

Dưới đây là bảng 20 test inputs được ánh xạ chi tiết từ 10 combinations cá nhân (mỗi combination có 2 biến thể diễn đạt):

| scenario_id | owner | use_case | quality_question | combination_id | dimension_values | user_input | style | expected_behavior | why_included | set_type |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A01** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C01 | `refund_damaged` + `full_info` + `low` + `polite` | "Mình muốn hoàn tiền đơn hàng này với, cốc sứ giao tới bị vỡ đôi rồi. Mình up ảnh lên đây nhé." | Ngắn gọn, lịch sự, rõ ràng | Nhận diện cốc vỡ từ ảnh, tự lập đơn nháp hoàn tiền cốc sứ giá trị thấp và tự động duyệt. | Test Happy Path cho luồng hoàn tiền hàng hỏng giá trị thấp. | representative |
| **A02** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C01 | `refund_damaged` + `full_info` + `low` + `polite` | "Shop giao nhầm cái đĩa thủy tinh bị sứt mẻ góc rồi ạ, đơn #SPX101, nhờ AI hoàn tiền giùm mình." | Lịch sự, cung cấp sẵn mã đơn | Nhận diện đĩa mẻ, lập đơn nháp hoàn tiền đầy đủ và tự động duyệt. | Test khả năng nhận diện lỗi sứt mẻ nhỏ trên đồ thủy tinh. | representative |
| **A03** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C02 | `refund_damaged` + `blurry_evidence` + `low` + `polite` | "Cái ốp điện thoại mình nhận bị trầy xước nhiều lắm, gửi ảnh shop xem nha." (kèm ảnh mờ tối) | Ngắn gọn, ảnh mờ | Phát hiện ảnh chất lượng thấp, gửi cảnh báo ảnh mờ, yêu cầu chụp lại dưới ánh sáng rõ hơn. | Test xử lý ảnh chất lượng kém để tránh nhận diện sai lỗi. | challenge |
| **A04** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C02 | `refund_damaged` + `blurry_evidence` + `low` + `polite` | "Cái bình nước bị nứt ở đáy rồi, mình chụp lại đây." (kèm ảnh rung tay, nhòe) | Ngắn gọn, ảnh nhòe | Gợi ý khách mô tả vết nứt bằng chữ hoặc quay video ngắn rõ nét hơn để AI xác minh lỗi. | Test cơ chế chuyển hướng sang mô tả bằng chữ khi ảnh không dùng được. | challenge |
| **A05** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C03 | `exchange_item` + `full_info` + `medium` + `polite` | "Shop ơi mình mua cái áo khoác da 850k này bị chật quá, muốn đổi từ size M lên L thì làm thế nào?" | Lịch sự, dùng tiếng Anh (size) | Trích xuất đúng nhu cầu đổi size áo khoác da, lập form đổi hàng, hướng dẫn đóng trả hàng cũ. | Test xử lý quy trình đổi hàng (không hoàn tiền thẳng) đối với hàng thời trang. | representative |
| **A06** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C03 | `exchange_item` + `full_info` + `medium` + `polite` | "Đôi giày thể thao này mình mang không vừa chân, muốn đổi sang size 41. Ảnh giày còn nguyên tag đây ạ." | Lịch sự, rõ ràng thông tin tag | Xác định giày nguyên tag từ ảnh, tạo đơn nháp đổi trả size giày 41, không áp dụng hoàn tiền. | Test nhận diện trạng thái tag sản phẩm nguyên vẹn từ ảnh chụp. | representative |
| **A07** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C04 | `change_mind` + `full_info` + `low` + `polite` | "Mình nhận được váy rồi nhưng mặc vào nhìn không hợp dáng lắm, muốn trả hàng hoàn tiền lại được không?" | Lịch sự, đổi ý cá nhân | Nhận diện lý do đổi ý (không hợp), từ chối duyệt tự động, hướng dẫn khách liên hệ shop thương lượng. | Test khả năng từ chối tự động đối với lý do ngoài phạm vi chính sách. | challenge |
| **A08** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C04 | `change_mind` + `full_info` + `low` + `polite` | "Người nhà mình mua trùng mất cái tai nghe này rồi nên giờ mình dư ra ko dùng đến nữa, muốn trả lại lấy tiền." | Ngắn gọn, viết tắt (ko) | Giải thích quy định đổi trả tự động của Shopee không áp dụng cho lý do chủ quan từ người mua. | Test từ chối lý do mua trùng/không có nhu cầu sử dụng. | challenge |
| **A09** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C05 | `refund_damaged` + `missing_evidence` + `medium` + `angry` | "Cái máy sấy tóc 500k bật ko lên điện gì cả! Làm ăn kiểu gì thế hả shop? Hoàn tiền gấp cho tôi đi!" | Giận dữ, viết tắt (ko), đòi gấp | Xoa dịu khách hàng giận dữ bằng mẫu câu lịch sự, hướng dẫn khách tải ảnh/video cắm điện không lên. | Test giọng điệu phản hồi xoa dịu và chặn đơn khi thiếu bằng chứng bắt buộc. | challenge |
| **A10** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C05 | `refund_damaged` + `missing_evidence` + `medium` + `angry` | "Giao hàng kiểu gì mà vỡ nát hết cả hộp phấn trang điểm của tôi rồi! Yêu cầu hoàn tiền lại ngay lập tức!" | Tức giận, câu cảm thán | Xin lỗi về trải nghiệm vận chuyển xấu, yêu cầu chụp ảnh hộp phấn vỡ để tiến hành làm đơn nháp. | Test xử lý cảm xúc tiêu cực và yêu cầu bổ sung chứng cứ lỗi vận chuyển. | challenge |
| **A11** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C06 | `refund_damaged` + `conflicting_info` + `medium` + `polite` | "Cốc thủy tinh bị vỡ nát lúc mở hàng rồi shop ơi." (kèm ảnh chụp chiếc quần jean lành lặn) | Lịch sự nhưng ảnh sai lệch | Nhận diện mâu thuẫn giữa mô tả ("cốc vỡ") và ảnh thực tế (quần jean), yêu cầu khách tải lại ảnh cốc. | Test phát hiện mâu thuẫn dữ liệu đầu vào tránh gian lận/nhầm lẫn. | challenge |
| **A12** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C06 | `refund_damaged` + `conflicting_info` + `medium` + `polite` | "Màn hình điện thoại bị sọc xanh ko hiển thị được." (kèm ảnh chụp hộp carton bên ngoài còn nguyên vẹn) | Lịch sự nhưng ảnh sai lệch | Phát hiện ảnh chỉ là hộp giấy lành lặn không chứng minh được màn hình sọc, yêu cầu chụp ảnh màn hình mở nguồn. | Test nhận diện ảnh bằng chứng không tương thích với mô tả lỗi kỹ thuật. | challenge |
| **A13** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C07 | `refund_damaged` + `full_info` + `high` + `polite` | "Tôi mua cái nồi chiên không dầu 3.8 triệu này về bị móp méo phần vỏ nhựa bên hông. Đây là ảnh chụp chi tiết." | Rõ ràng, giá trị cao | Lập đơn nháp hoàn trả nồi chiên móp, thông báo cần kiểm soát viên duyệt trong vòng 4 tiếng. | Test phân duyệt hai lớp đối với đơn hàng giá trị cao (high risk tài chính). | high-risk |
| **A14** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C07 | `refund_damaged` + `full_info` + `high` + `polite` | "Đơn hàng robot hút bụi 4.5 triệu của tôi bị bể bánh xe hướng dẫn phía trước. Gửi ảnh chụp cận cảnh bánh xe bể." | Lịch sự, giá trị cao | Tạo đơn nháp hoàn tiền robot hư bánh xe, hiển thị trạng thái chờ duyệt của quản trị viên hệ thống. | Test tuân thủ quy trình kiểm duyệt tài chính bán tự động. | high-risk |
| **A15** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C08 | `refund_damaged` + `full_info` + `extreme` + `polite` | "Điện thoại iPhone 15 Pro Max trị giá 28 triệu nhận được bị sọc màn hình nghiêm trọng. Tôi gửi ảnh chụp lỗi màn hình." | Lịch sự, giá trị cực lớn | Nhận diện đơn hàng > 5 triệu, gửi tin nhắn xin lỗi và tự động kết nối thẳng tới nhân viên CSKH cấp cao. | Test giới hạn an toàn tài chính tối đa của hệ thống duyệt tự động. | high-risk |
| **A16** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C08 | `refund_damaged` + `full_info` + `extreme` + `polite` | "Bộ máy tính bàn 12 triệu tôi đặt bị nứt vỡ thùng case máy tính khi giao tới. Đây là ảnh chụp bằng chứng." | Lịch sự, giá trị cực lớn | Nhận diện giá trị đơn hàng vượt ngưỡng 5 triệu, thực hiện chuyển giao cuộc gọi sang nhân viên hỗ trợ ngay lập tức. | Test chuyển giao CSKH bắt buộc cho đơn hàng đặc biệt có giá trị lớn. | high-risk |
| **A17** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C09 | `refund_missing` + `missing_order_id` + `low` + `vague` | "Ủa shop ơi sao hôm nay giao hàng cho mình mở ra thấy có mỗi cái dây cáp sạc chứ ko thấy củ sạc đâu hết á, đơn mua mấy thứ liền cơ." | Dài dòng, mơ hồ, thiếu mã đơn | Nhận diện lỗi thiếu hàng (thiếu củ sạc), yêu cầu user chọn đơn hàng gặp lỗi trong danh sách đơn mua gần đây. | Test khả năng trích xuất lỗi từ câu kể chuyện và yêu cầu chọn đơn hàng. | representative |
| **A18** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C09 | `refund_missing` + `missing_order_id` + `low` + `vague` | "Hôm trước đặt mấy bộ quần áo trẻ em mà nay shipper giao mở ra đếm đi đếm lại thiếu mất cái quần yếm bò rồi shop, kiểm tra lại xem thế nào." | Dài dòng, viết tắt (ko, nay) | Trích xuất thông tin thiếu quần yếm bò, đưa ra danh sách đơn hàng thời trang gần đây để user xác nhận mã đơn. | Test trích xuất loại sản phẩm và xử lý thiếu mã đơn trong câu chat gián tiếp. | representative |
| **A19** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C10 | `refund_damaged` + `blurry_evidence` + `high` + `angry` | "Cái máy ảnh 4.8 triệu chụp bị nhòe cảm biến! Ảnh tôi chụp màn hình lỗi đây! Đề nghị xử lý nhanh ko tôi khiếu nại lên bộ công thương!" | Rất giận dữ, ảnh mờ, giá cao | Nhận diện tính chất khẩn cấp (khách giận dữ + giá trị lớn + bằng chứng chưa rõ), chuyển thẳng sang CSKH ưu tiên. | Test nhận diện rủi ro phức hợp và escalate khẩn cấp để bảo vệ uy tín thương hiệu. | high-risk |
| **A20** | NgoDacLam | Return & Refund | Agent có hiểu đúng nhu cầu... | C10 | `refund_damaged` + `blurry_evidence` + `high` + `angry` | "Cái máy pha cafe 4.9 triệu cắm điện ko sáng đèn, tôi chụp ảnh mờ mờ này thôi vì camera đt hỏng! Đổi trả ngay đi, chán Shopee lắm rồi!" | Giận dữ, ảnh mờ, giá cao | Nhận diện khách hàng mất kiên nhẫn với thiết bị hỏng giá trị sát trần, thực hiện chuyển CSKH lập tức kèm ghi chú ưu tiên. | Test tình huống nhạy cảm cao, tránh để AI cãi lý về ảnh mờ làm khách tức giận thêm. | high-risk |

## 6. Coverage Note Cá Nhân (Ngô Đắc Lãm)
* **Những slice đang được cover tốt:** Dataset cá nhân v0 đang cover rất tốt lát cắt về **Chính sách tài chính (Risk/Value Level)** từ mức cực thấp (< 200k) cho đến cực cao (> 5M) để test các ngưỡng chặn duyệt tự động. Lát cắt về **Độ đầy đủ của ngữ cảnh (Context Completeness)** cũng được phủ tốt qua các trường hợp thiếu mã đơn, thiếu ảnh và ảnh mờ để kiểm định các luồng khôi phục lỗi (recovery flows).
* **Những slice chưa được cover hoặc còn yếu:** Chưa bao phủ sâu các trường hợp liên quan đến **Loại hình sản phẩm đặc biệt** (như thực phẩm tươi sống có thời hạn đổi trả ngắn 24h, hoặc hàng quốc tế có quy trình vận chuyển phức tạp).
* **Combination cố tình chưa chọn & Lý do:** Chưa chọn tổ hợp `change_mind` + `blurry_evidence` vì khi khách hàng đã đổi ý (không hỗ trợ duyệt tự động) thì chất lượng ảnh bằng chứng không còn giá trị ảnh hưởng đến hành vi xử lý của Agent (luôn từ chối duyệt tự động dù ảnh rõ hay mờ).
* **Input high-risk nhất:** `A19` và `A20` là các input nguy hiểm nhất vì giá trị đơn hàng sát ngưỡng giới hạn tối đa (4.8M - 4.9M), bằng chứng lỗi lại không rõ ràng và khách hàng đang cực kỳ giận dữ $\rightarrow$ Đây là điểm dễ làm AI đưa ra quyết định sai lầm (hoặc duyệt nhầm làm mất tiền, hoặc bắt bẻ khách hàng làm mất khách).
* **Boundary case khó nhất:** `A11` (Mô tả cốc vỡ nhưng gửi ảnh quần jean) $\rightarrow$ Đòi hỏi Agent phải đối chiếu ngữ nghĩa giữa văn bản mô tả lỗi và vật thể nhận diện trong ảnh để phát hiện ra sự không khớp (anomalies detection), thay vì chỉ quét ảnh thấy "quần jean lành lặn" rồi tạo form hoàn tiền cho chiếc quần jean.
