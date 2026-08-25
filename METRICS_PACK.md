# 🍏 VNutriCare - Product Metrics Pack

Tài liệu này xác định bộ chỉ số đo lường sản phẩm và các chuỗi quyết định sản phẩm (Product Metrics & Loops) cho dự án **VNutriCare AI Agent** (Trợ lý cá nhân hóa dinh dưỡng lâm sàng cho bệnh nhân Đái tháo đường Type 2 - ĐTĐ2).

---

## 00 - Dự án, Persona & Core Job

### 1. Thông tin dự án
* **Tên dự án:** VNutriCare AI Agent
* **Phân khúc bệnh lý:** Bệnh nhân Đái tháo đường Type 2 (ĐTĐ2) tại Việt Nam.
* **Định hướng giải pháp:** Trợ lý AI kết hợp lõi tính toán luật cứng (Tuyến A) và LLM để cá nhân hóa thực đơn ăn uống an toàn, có sự phê duyệt của chuyên gia dinh dưỡng (Human-in-the-Loop).

### 2. Persona & Core Job (Job-to-be-Done)

#### Persona A: Bác sĩ / Chuyên gia dinh dưỡng (Clinical Expert)
* **Chân dung:** Bác sĩ hoặc chuyên gia dinh dưỡng lâm sàng tại bệnh viện/phòng khám, quản lý hàng chục bệnh nhân ĐTĐ2 cùng lúc.
* **Core Job (JTBD):** *Khi* lập phác đồ dinh dưỡng cho bệnh nhân ĐTĐ2 mới hoặc tái khám, *tôi muốn* xây dựng và phê duyệt nhanh chóng một thực đơn món ăn Việt đáp ứng đúng ngưỡng Carb/GI/GL và không bị tương tác với thuốc đang điều trị, *để* tôi tiết kiệm thời gian tính toán thủ công và đảm bảo an toàn y khoa tuyệt đối trước khi gửi tới bệnh nhân.

#### Persona B: Bệnh nhân ĐTĐ2 (Patient)
* **Chân dung:** Người trưởng thành mắc ĐTĐ2 tại Việt Nam, gặp khó khăn trong việc tự đếm carbohydrate trong các món ăn truyền thống (cơm, bún, phở...).
* **Core Job (JTBD):** *Khi* đến bữa ăn hàng ngày, *tôi muốn* biết rõ mình nên ăn món gì với khối lượng bao nhiêu (đã được bác sĩ của tôi kiểm duyệt), *để* tôi tự tin ăn uống kiểm soát đường huyết ổn định mà không lo bị tăng đường huyết đột ngột.

---

## 01 - Core Action Card
Hành vi cốt lõi chứng minh người dùng nhận được giá trị thực tế từ sản phẩm:

### 1. Xác định Core Action (Bệnh nhân)
* **Actor:** Bệnh nhân ĐTĐ2 (Patient).
* **Action:** Ghi nhận thực đơn ăn thực tế (Log Meal).
* **Object:** Nhật ký ăn uống hàng ngày (Daily Meal Log).
* **Completion Rule:** Nhấp nút "Hoàn thành nhật ký ngày" sau khi điền thông tin món ăn và khối lượng thực tế tiêu thụ trong ngày.

### 2. Kết quả tự kiểm 5 tiêu chí Core Action
1. **Giá trị cốt lõi (Core Value):** **ĐẠT.** Việc ghi nhật ký đối chiếu trực tiếp với thực đơn được duyệt giúp người bệnh tự kiểm soát lượng carb thực tế nạp vào và cung cấp dữ liệu tuân thủ cho bác sĩ.
2. **Tần suất lặp lại (Repeatability):** **ĐẠT.** Bệnh nhân ăn uống hàng ngày, do đó hành động này lặp lại tối thiểu 1 lần/ngày.
3. **Đo lường được (Measurability):** **ĐẠT.** Đo bằng sự kiện hệ thống `meal_log_submitted` thành công trong database.
4. **Thuộc quyền kiểm soát của User:** **ĐẠT.** Bệnh nhân tự chủ động nhập thông tin ăn uống thực tế, không phụ thuộc vào hệ thống tự chạy.
5. **Đơn giản, dễ thực hiện:** **ĐẠT.** Giao diện hỗ trợ chọn nhanh món ăn có sẵn từ thực đơn đã duyệt của ngày, chỉ cần điều chỉnh gram hoặc tích chọn "Ăn đúng thực đơn".

---

## 02 - Action Nature Card & Cadence

* **Natural Cadence (Nhịp tự nhiên):** **Hàng ngày (Daily)**.
* **Lý giải (Nature):** Nhu cầu ăn uống và kiểm soát đường huyết của bệnh nhân diễn ra hàng ngày (3 bữa chính + các bữa phụ). Lượng carbohydrate nạp vào cần được phân bổ đều mỗi ngày để tránh biến động HbA1c. Vì vậy, thói quen ghi nhận và đối chiếu thực đơn có nhịp tự nhiên là hàng ngày.
* **Nurture (Hành động từ phía sản phẩm để nuôi dưỡng nhịp):**
  * Gửi push notification nhắc nhở ghi nhật ký vào cuối mỗi buổi (sáng, trưa, tối) sau giờ ăn dự kiến 30 phút.
  * Hiển thị nhanh biểu đồ xu hướng đường huyết dự báo dựa trên lượng carb đã ghi nhận trong ngày.

---

## 03 - Metric System

```mermaid
graph TD
    NSM[Weekly Compliant Meal Logs]
    LI1[Weekly Approved Meal Plans] --> NSM
    LI2[Daily Log Completion Rate] --> NSM
    LI3[AI First-time Approval Rate] --> NSM
    EM1[Weekly Active Loggers] --> NSM
    NSM --> CM1[Average Doctor Approval Time]
    NSM --> CM2[Post-Warning Churn Rate]
```

### 1. North Star Metric (NSM)
* **Tên chỉ số:** **Weekly Compliant Meal Logs** (Số lượng nhật ký ăn uống tuần tuân thủ lâm sàng).
* **Công thức tính:** Tổng số nhật ký ngày gửi lên hệ thống đạt tiêu chí an toàn dinh dưỡng (lượng carbohydrate và năng lượng thực tế tiêu thụ lệch không quá $\pm 10\%$ so với định mức lâm sàng được bác sĩ duyệt).
* **Lý do lựa chọn:** Chỉ số này phản ánh đồng thời cả sự hoạt động tích cực của bác sĩ (phải duyệt thực đơn trước) và sự tuân thủ nghiêm túc của bệnh nhân (ghi nhận và ăn đúng chỉ định) - là nhân tố cốt lõi giúp cải thiện chỉ số HbA1c thực tế.

### 2. Activation Metric
* Bệnh nhân hoàn thành ghi nhật ký ăn uống đầu tiên (`meal_log_submitted`) trong vòng 3 ngày kể từ khi được bác sĩ kích hoạt hồ sơ trên hệ thống.

### 3. Engagement Metric
* Tỷ lệ bệnh nhân đạt $\ge 5$ ngày ghi nhật ký ăn uống trong một tuần.

### 4. Leading Indicators (Chỉ số dẫn dắt)
* **Weekly Approved Meal Plans:** Số lượng thực đơn nháp được chuyên gia duyệt thành công mỗi tuần (đầu vào bắt buộc để bệnh nhân có thực đơn đối chiếu).
* **First-time Approval Rate:** Tỷ lệ thực đơn do AI tạo ra được chuyên gia duyệt ngay lập tức mà không cần chỉnh sửa món ăn/khối lượng (đo năng lực tối ưu của Tuyến B & CP-SAT).

### 5. Counter-metrics (Chỉ số đối trọng)
* **Average Doctor Approval Time:** Thời gian trung bình chuyên gia duyệt một thực đơn nháp (nếu quá lâu sẽ gây tắc nghẽn hệ thống khiến bệnh nhân không có thực đơn ăn theo).
* **Post-Warning Churn Rate:** Tỷ lệ bệnh nhân ngừng sử dụng app/ngừng ghi nhật ký trong vòng 48h sau khi gặp cảnh báo đỏ (tương tác thuốc nguy hiểm hoặc vi phạm nặng) liên tục từ hệ thống (tránh việc cảnh báo quá dày đặc gây hoang mang, giảm trải nghiệm người dùng).

---

## 04 - Retention Definition
Định nghĩa giữ chân người dùng theo mô hình 6 thành phần:

1. **Unit (Thành phần):** Bệnh nhân ĐTĐ2 (Active Patient).
2. **Cohort Entry (Điểm bắt đầu):** Ngày bệnh nhân nhận được thực đơn được duyệt đầu tiên từ chuyên gia dinh dưỡng (sự kiện `menu_approved` đầu tiên gắn với profile).
3. **Return Event (Hành động quay lại):** Ghi nhận nhật ký ăn uống thực tế thành công (`meal_log_submitted`).
4. **Window (Khung thời gian):** Hàng tuần (7 ngày).
5. **Threshold (Ngưỡng đạt):** Đạt tối thiểu 4 ngày ghi nhận nhật ký ăn uống trong tuần.
6. **Segment (Phân khúc để phân tích):** 
   * Phân khúc theo chỉ số HbA1c đầu vào (Nhóm kiểm soát kém HbA1c $\ge 7\%$ vs Nhóm kiểm soát tốt HbA1c $< 7\%$).
   * Phân khúc theo vùng miền (Miền Bắc vs Miền Nam) để phân tích thói quen ăn uống đặc thù.

---

## 05 - Product Loop

### Loop 1: Vòng lặp phản hồi dinh dưỡng tức thì (Nutrition Feedback Loop)
* **Trigger:** Đến giờ ăn (nhịp tự nhiên) + Push notification hiển thị món ăn gợi ý trong ngày.
* **Action:** Bệnh nhân thực hiện bữa ăn và bấm xác nhận "Ghi nhận đã ăn đúng khẩu phần" trên giao diện.
* **Reward:** Giao diện hiển thị ngay dự báo mức an toàn đường huyết (dưới dạng biểu đồ xanh lá) kèm thông tin định lượng tinh bột đã kiểm soát tốt.
* **Investment:** Lịch sử bữa ăn được tích lũy vào hồ sơ bệnh án cá nhân, giúp AI Agent hiểu khẩu vị và tối ưu hóa thực đơn đề xuất cho tuần kế tiếp tốt hơn.

### Loop 2: Vòng lặp tương tác Chuyên gia - Bệnh nhân (Clinical Loop)
* **Trigger:** Hệ thống tự động gửi báo cáo tuân thủ dinh dưỡng tuần của bệnh nhân vào dashboard của bác sĩ.
* **Action:** Bác sĩ xem báo cáo, gửi lời nhận xét khích lệ nhanh hoặc điều chỉnh nhẹ thực đơn tuần tới.
* **Reward:** Bệnh nhân nhận được thông điệp quan tâm trực tiếp từ bác sĩ của mình kèm thực đơn tuần mới được tinh chỉnh kỹ lưỡng hơn.
* **Investment:** Người bệnh tăng cường mức độ tin cậy vào giải pháp và cam kết tiếp tục ghi nhật ký ăn uống đều đặn.

### Metric Hypothesis
> **Giả thuyết:** "Nếu triển khai thành công **Loop 1** (Hiển thị biểu đồ dự báo đường huyết tức thì ngay sau khi Log Meal), thì tỷ lệ bệnh nhân ghi nhật ký ăn uống tối thiểu 4 ngày/tuần (Weekly Retention) sẽ tăng từ **55%** lên **72%** nhờ được củng cố động lực trực quan."

---

## 06 - Tracking Plan

### 1. Danh sách các sự kiện cốt lõi (Core Events)

| Tên Event | Actor | Metadata đi kèm | Ý nghĩa đo lường |
| :--- | :--- | :--- | :--- |
| `profile_created` | Bác sĩ | `profile_id`, `age`, `gender`, `hba1c`, `medication_list` | Theo dõi số lượng bệnh nhân mới được đưa vào hệ thống từ NHANES |
| `draft_menu_generated` | AI Agent | `profile_id`, `target_kcal`, `target_carb_g`, `engine_type` (CP-SAT/Gemini) | Đo lường hiệu suất sinh thực đơn của lõi Agent |
| `menu_approved` | Bác sĩ | `menu_id`, `profile_id`, `override_count`, `duration_seconds` | Đo lường hiệu quả HITL và thời gian duyệt của bác sĩ |
| `meal_log_submitted` | Bệnh nhân | `log_id`, `profile_id`, `logged_kcal`, `logged_carb_g`, `is_compliant` | Đo lường Core Action và mức độ tuân thủ dinh dưỡng |
| `clinical_warning_triggered` | Hệ thống | `profile_id`, `warning_type` (carb_limit/drug_interaction), `severity` | Giám sát các sự cố an toàn y khoa được phát hiện |

### 2. Acceptance Criteria (Tiêu chí nghiệm thu tracking)
1. **Đối với sự kiện `menu_approved`:**
   * *Điều kiện kích hoạt:* Chỉ được phép bắn lên hệ thống phân tích khi bác sĩ bấm nút "Duyệt thực đơn" thành công, trạng thái thực đơn trong database chuyển hẳn sang `approved` và thực đơn đó không còn bất kỳ vi phạm y khoa nghiêm trọng nào (hard violations).
   * *Ràng buộc dữ liệu:* Bắt buộc phải đính kèm đầy đủ `override_count` (số lần bác sĩ sửa món/gram trước khi duyệt) và `duration_seconds` (thời gian từ lúc mở bản nháp đến khi bấm duyệt).
2. **Đối với sự kiện `meal_log_submitted`:**
   * *Điều kiện kích hoạt:* Chỉ được bắn lên khi dữ liệu ghi nhận bữa ăn đã ghi thành công vào database. Tuyệt đối không được bắn sự kiện khi bệnh nhân mới chỉ mở form nhập mà chưa bấm nút lưu hoàn thành, hoặc khi có lỗi kết nối mạng gây thất bại trong việc ghi log ăn uống.

---

## 07 - Revision History
*(Chưa có thay đổi lớn đối với thiết kế Core Action và Cadence trong phiên bản đầu tiên này)*
