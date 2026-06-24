# Day 20 Lab — Retention, Engagement & Habit Loop
**Sản phẩm:** Shopee AI Support Agent (HCAI Design)
**Use case:** Yêu Cầu Đổi Trả / Hoàn Tiền Tự Động

---

## Bài 1 — Hành vi tự nhiên và Use Case
### 1. Customer Retention Canvas — Use Case

| Thành phần | Câu trả lời của nhóm |
| :--- | :--- |
| **The Problem** | "Tôi cảm thấy mệt mỏi và mất thời gian khi phải điền đơn khiếu nại, chat và chờ đợi nhân viên hỗ trợ phản hồi mỗi khi nhận phải hàng vỡ/hỏng hoặc sai size trên Shopee." |
| **The Persona** | Người mua hàng thường xuyên trên Shopee (Frequent Shopper), vừa nhận được một đơn hàng bị lỗi/sai sót và muốn lấy lại tiền nhanh nhất có thể. |
| **Anti-persona** | Người bán hàng (Seller) hoặc Người mua hàng muốn khiếu nại các vấn đề phức tạp ngoài chính sách (đơn hàng giá trị quá lớn > 5 triệu). |
| **The Why** | Muốn nhận lại tiền hoàn ngay lập tức, tiết kiệm thời gian chờ đợi và tránh thủ tục rườm rà. |
| **The Alternative** | Điền form trả hàng thủ công dài dòng trên app, chat với nhân viên CSKH qua Live Chat và chờ 1-3 ngày làm việc để được duyệt. |
| **The Frequency** | **Irregular / Quarterly (Không đều / Vài tháng 1 lần).** Tần suất đổi trả phụ thuộc vào tỷ lệ đơn hàng lỗi, thường rất thấp (chỉ vài phần trăm). Một user có thể gặp vấn đề này vài tháng một lần hoặc thậm chí cả năm mới gặp một lần. |

---

## Bài 2 — Từ Use Case tới Retention Metric
### 2. Core Action
- **Core job của use case là gì?** Xử lý yêu cầu đổi trả/hoàn tiền nhanh chóng.
- **Core action là gì?** Bấm nút **"Xác nhận hoàn tiền"** trên form nháp do AI đề xuất.
- **Vì sao action này cho thấy user nhận được value?** Vì hành động này xác nhận quy trình kiểm tra lỗi tự động của AI đã hoàn tất và thành công, người dùng biết chắc chắn yêu cầu của họ đã được duyệt và tiền sẽ được hoàn lại ngay.
- **Khi nào action được tính là đã xảy ra?** Khi user bấm nút xác nhận và hệ thống hiển thị thông báo duyệt thành công.

### 3. Định nghĩa Active User
Một user được tính là active khi **hoàn thành ít nhất một yêu cầu hoàn tiền tự động qua AI** trong **một quý (Quarterly)**.

### 4. Chọn Retention Metric theo Natural Frequency

| Thành phần | Câu trả lời |
| :--- | :--- |
| Persona và use case | Người mua hàng Shopee cần yêu cầu hoàn tiền tự động do lỗi sản phẩm. |
| Natural frequency | Irregular / Quarterly (Không đều / Hàng quý) |
| Core action | Bấm "Xác nhận hoàn tiền" do AI đề xuất. |
| Active user definition | Hoàn thành 1 lần "Xác nhận hoàn tiền" qua AI trong 1 quý. |
| **Retention metric** | **Quarterly Active Users (QAU)** hoặc **Quarterly Cohort Retention**. |
| Vì sao metric phù hợp với frequency? | Không ai muốn mua hàng lỗi hằng ngày hay hằng tuần. Tần suất xảy ra sự cố đổi trả tự nhiên rất thưa. Ép dùng DAU hay WAU cho tính năng Support là vô lý. QAU phản ánh đúng chu kỳ mua sắm và tỷ lệ rủi ro đơn hàng của một người dùng thông thường. |

---

## Bài 3 — Onboarding tới First Core Action
### 5. Audit prototype Ngày 18 (Friction Audit)
**Current-State Journey:**
`Entry point` -> `Onboarding screen (Hiểu quy định/giới hạn AI)` -> `Setup: Bấm "Bắt Đầu Yêu Cầu"` -> `Chat: Chọn lý do (Hàng vỡ/sai size)` -> `Setup: Tải ảnh bằng chứng lên` -> `AI phân tích & ra form` -> `First Core Action: Xác nhận hoàn tiền` -> `Aha moment: Báo duyệt thành công`.

**Friction Audit:**
- Màn hình Onboarding: **Simplify** (Chứa quá nhiều chữ, có thể rút gọn lại các ý chính bằng icon nổi bật để user đọc lướt nhanh hơn).
- Chat hỏi lý do: **Delay / Remove** (AI có thể yêu cầu user tải ảnh lên luôn và tự phân tích lý do dựa vào hình ảnh và lịch sử đơn hàng, không cần hỏi trắc nghiệm lý do từ đầu).

### 6. Before/After Comparison

| Tiêu chí | Before (Prototype Ngày 18) | After (Redesigned) | Vì sao thay đổi? |
| :--- | :--- | :--- | :--- |
| Số bước tới core action | 5 bước (Onboarding -> Start -> Chọn lý do -> Up ảnh -> Xác nhận) | 4 bước (Onboarding -> Start -> Up ảnh -> Xác nhận) | Bỏ bước chọn lý do thừa thãi, để AI tự nhận diện lý do từ ảnh, giảm số lần click. |
| Số trường phải nhập | 0 (nhưng phải click 3 lần) | 0 (chỉ click 2 lần) | Tăng tốc độ TTV. |
| Permission trước core action | Cho phép dùng Camera | Cho phép dùng Camera | Bắt buộc (Keep) để lấy bằng chứng. |
| Time to First Core Action | ~15-20 giây | ~10-15 giây | User được đưa thẳng vào phần cung cấp bằng chứng nhanh hơn. |
| Time to Value | ~20-25 giây | ~15-20 giây | Giảm text ở Onboarding và bỏ qua bước hỏi lý do giúp tới Value nhanh hơn. |

---

## Bài 4 — Measurement Ladder và North Star Metric
### 7. Đặt metric vào Measurement Ladder
- **Visitor / Traffic:** Số user truy cập vào tính năng AI Support.
- **Activation:** Số user hoàn thành First Core Action (Bấm xác nhận hoàn tiền lần đầu).
- **Core Action:** Tỷ lệ số đơn hoàn tiền được AI tự động duyệt thành công.
- **Retention:** Tỷ lệ user tiếp tục chọn dùng AI Support (thay vì Live Chat nhân viên) cho lần đổi trả/khiếu nại tiếp theo.
- **Revenue/Cost Saving:** Chi phí CSKH (Operation Cost) tiết kiệm được nhờ AI.

### 8. North Star Metric và Input Metrics
- **North Star Metric:** **Tỷ lệ yêu cầu hoàn tiền được giải quyết tự động thành công (Automated Resolution Rate - ARR)**.
  - *Vì sao?* Thể hiện rõ giá trị tạo ra: User được hoàn tiền nhanh, Công ty tiết kiệm chi phí nhân sự CSKH.
- **Input Metrics:**
  - `AI Opt-in Rate` (Tỷ lệ user đồng ý sử dụng AI thay vì đợi CSKH thật).
  - `AI Recognition Accuracy Rate` (Tỷ lệ AI nhận diện đúng lỗi từ hình ảnh/mô tả).
  - `Form Confirmation Rate` (Tỷ lệ user đồng ý với đề xuất hoàn tiền của AI và bấm xác nhận).
- **Leading / Lagging Indicators:**
  - *Leading:* AI Recognition Accuracy Rate (Nhận diện càng đúng thì khả năng giải quyết thành công càng cao).
  - *Lagging:* Automated Resolution Rate, CSAT (Sự hài lòng của khách hàng).
- **Trade-off:** Cố gắng tăng Automation Rate (duyệt tự động quá nhiều) có thể dẫn đến **tăng rủi ro gian lận (Fraud/Abuse)**, làm tăng thiệt hại tài chính cho công ty nếu AI duyệt sai cho các đơn hàng không thực sự lỗi.

---

## Bài 5 — Nature, Nurture và Habit Loop
### 9. Nature vs Nurture
- **Nature (Nhịp tự nhiên):** Vấn đề (hàng lỗi) xảy ra rất thưa thớt, vài tháng hoặc cả năm một lần. Hành vi đổi trả là một quá trình **phục hồi trải nghiệm xấu (Recovery)**.
- **Nurture:** Không thể "nurture" user bằng cách ép họ đổi trả hàng nhiều lần. 
  - *Hoạt động nurture phù hợp:* Mở rộng use case của "Shopee AI Agent" sang các nhu cầu có tần suất cao hơn (ví dụ: AI tư vấn chọn size quần áo trước khi mua, AI theo dõi đơn hàng) để user quen với việc tương tác với AI Agent.

### 10. Hook Model
**Kiểm tra sản phẩm có thực sự cần habit không?**
- **Trả lời:** **KHÔNG.** 
- **Giải thích:** Hành vi khiếu nại, đổi trả hàng lỗi là hành vi user **KHÔNG BAO GIỜ muốn lặp lại**. Tần suất quá thấp và mang ý nghĩa tiêu cực (sự cố mua sắm). Việc áp dụng Hook Model để tạo thói quen (Habit) khiếu nại hàng lỗi là hoàn toàn phi logic và đi ngược lại lợi ích của cả user lẫn business. 
- **Kết luận:** **Không ép một habit loop giả tạo cho tính năng này.** Thay vào đó, tập trung thiết kế luồng giải quyết vấn đề cực kỳ trơn tru, dứt khoát (giải quyết xong là đóng app) để mang lại trải nghiệm WOW, tăng lòng trung thành với nền tảng (Platform Loyalty).

---

## Bài 6 — Metric Tracking Requirement
### 11. Bảng định nghĩa metric & Bảng yêu cầu tracking event

**Metric: Automated Resolution Rate (ARR)**
- **Định nghĩa:** Tỷ lệ % các yêu cầu hỗ trợ được AI giải quyết tự động hoàn toàn (không cần chuyển giao sang nhân viên thật) trên tổng số yêu cầu gửi tới AI.

**Danh sách Tracking Event:**

| Trường | Nội dung |
| :--- | :--- |
| **Event name** | `ai_support_started` |
| Event được ghi khi nào? | Khi user bấm nút "Bắt Đầu Yêu Cầu" ở màn hình Onboarding của AI. |
| User identity | `user_id`, `order_id` |
| Properties | `scenario_type` (vỡ, sai size, v.v...) |

| Trường | Nội dung |
| :--- | :--- |
| **Event name** | `ai_evidence_uploaded` |
| Event được ghi khi nào? | Khi user tải lên hình ảnh bằng chứng lỗi thành công. |
| User identity | `user_id`, `order_id` |
| Properties | `image_clarity_score`, `detected_issue_type` |

| Trường | Nội dung |
| :--- | :--- |
| **Event name** | `ai_refund_confirmed` *(Core Action)* |
| Event được ghi khi nào? | Khi user bấm "Xác nhận hoàn tiền" trên form đề xuất của AI. |
| User identity | `user_id`, `order_id` |
| Properties | `refund_amount`, `refund_reason` |
| Tránh ghi trùng | Vô hiệu hóa nút sau khi bấm (loading state), debounce, kiểm tra status đơn hàng backend không tạo event lần 2 nếu đơn đã ở trạng thái "refunded". |

| Trường | Nội dung |
| :--- | :--- |
| **Event name** | `ai_escalated_to_human` |
| Event được ghi khi nào? | Khi user bấm "Gặp nhân viên hỗ trợ" hoặc AI tự động chuyển giao khi có lỗi không chắc chắn. |
| User identity | `user_id`, `order_id` |
| Properties | `escalation_reason` (dwell_time, low_confidence, user_requested) |

*(Automated Resolution Rate = `ai_refund_confirmed` / (`ai_refund_confirmed` + `ai_escalated_to_human`))*
