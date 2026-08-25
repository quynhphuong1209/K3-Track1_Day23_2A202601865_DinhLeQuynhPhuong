# 🍏 VNutriCare - Metrics Pack: Persona Bác Sĩ / Chuyên Gia Dinh Dưỡng

Tài liệu này xác định chuỗi quyết định thiết kế chỉ số sản phẩm cho nhóm đối tượng **Bác sĩ & Chuyên gia dinh dưỡng lâm sàng (Clinical Expert / HITL)** của dự án VNutriCare AI Agent.

---

## 00 - Dự án, Persona & Core Job

### 1. Thông tin dự án
* **Tên dự án:** VNutriCare AI Agent (VMEC-10 / P-031)
* **Bệnh lý trọng tâm:** Đái tháo đường Type 2 (ĐTĐ2) tại Việt Nam.
* **Người dùng trọng tâm của bài này:** Bác sĩ / Chuyên gia dinh dưỡng lâm sàng.

### 2. Persona & Core Job (Job-to-be-Done)
* **Persona:** Bác sĩ nội tiết / Chuyên gia dinh dưỡng lâm sàng tại bệnh viện hoặc phòng khám ĐTĐ2.
* **Core Job (JTBD — lời người dùng):**
  > "Sau khi khám xong, tôi mất thêm 20–30 phút tính toán thủ công Carb/GI/GL và kiểm tra tương tác thuốc cho từng bệnh nhân. Tôi cần thiết lập nhanh một thực đơn an toàn, cá nhân hóa cho bệnh nhân ngay trong buổi khám — và giữa hai kỳ tái khám, tôi cần biết họ có đang ăn đúng không mà không cần gọi điện hỏi thăm từng người."

---

## 01 — Core Action Card

### Phân biệt 4 khái niệm

| Khái niệm | Câu hỏi | Câu trả lời |
|---|---|---|
| Core job | User đang cố hoàn thành việc gì? | Thiết lập thực đơn dinh dưỡng cá nhân hóa, an toàn cho bệnh nhân ĐTĐ2 ngay sau khám |
| Core action | User làm gì trong sản phẩm để tiến tới giá trị? | Duyệt và gửi thực đơn dinh dưỡng cho bệnh nhân (`menu_approved`) |
| Core value | User nhận được lợi ích gì? | Tiết kiệm 15–30 phút tính toán thủ công; bệnh nhân nhận được phác đồ ăn uống an toàn ngay trong buổi khám |
| Core value event | Sự kiện nào chứng minh value đã xảy ra? | `menu_approved` — thực đơn đã pass safety check và được gửi thành công đến bệnh nhân |

### Core Action Card

| Thành phần | Câu trả lời |
|---|---|
| **Target user** | Bác sĩ nội tiết / Chuyên gia dinh dưỡng lâm sàng đang phụ trách bệnh nhân ĐTĐ2 |
| **Core job** | Thiết lập nhanh thực đơn chuẩn y khoa, cá nhân hóa theo chỉ số xét nghiệm; theo dõi tuân thủ bệnh nhân giữa các kỳ tái khám mà không tốn thêm thời gian |
| **Core action** | Duyệt và gửi thực đơn dinh dưỡng cá nhân hóa cho bệnh nhân |
| **Object** | Thực đơn dinh dưỡng cá nhân hóa (Personalized Meal Plan) |
| **Preconditions** | Đã có kết quả xét nghiệm bệnh nhân (HbA1c, chức năng gan thận); AI đã generate draft thực đơn với safety check tự động |
| **Completion rule** | Bác sĩ xem xét draft (bao gồm safety summary), tùy chọn chỉnh sửa, nhấn "Duyệt & Gửi" — hệ thống gửi thực đơn đến bệnh nhân và ghi nhận event `menu_approved` |
| **Core value** | Bác sĩ tiết kiệm 15–30 phút tính toán thủ công mỗi bệnh nhân; bệnh nhân nhận được phác đồ an toàn ngay trong buổi khám |
| **Evidence of value** | Thực đơn được gửi thành công đến bệnh nhân; trạng thái bệnh nhân chuyển sang `has_active_menu` |
| **Candidate event** | `menu_approved` (kèm property `time_to_approve_seconds`, `edits_count`, `patient_id`) |

### Kết quả tự kiểm 5 tiêu chí

| Tiêu chí | Kết quả | Lý giải |
|---|---|---|
| **Gần core value** | ✅ Đạt | Sau khi duyệt → bệnh nhân nhận thực đơn ngay → có thể bắt đầu kiểm soát carb hôm đó; không có bước trung gian nào |
| **Có thể lặp lại** | ✅ Đạt | Mỗi bệnh nhân mới và mỗi kỳ tái khám đều cần một lần duyệt thực đơn mới/cập nhật |
| **Có thể quan sát** | ✅ Đạt | Event `menu_approved` bắn ngay khi bác sĩ nhấn "Duyệt & Gửi" và hệ thống xác nhận gửi thành công |
| **Có ý nghĩa** | ✅ Đạt | Số lượt duyệt tăng → nhiều bệnh nhân được phục vụ hơn → kết quả điều trị tốt hơn ở quy mô |
| **Có thể tác động** | ✅ Đạt | Team có thể cải thiện: nâng chất lượng draft AI (ít cần chỉnh sửa) → rút ngắn thời gian duyệt → bác sĩ duyệt được nhiều bệnh nhân hơn/ngày |

> **Kết luận:** 5/5 tiêu chí đạt. Core action không phải "mở app" hay "đọc kết quả xét nghiệm" — đó là thao tác chuẩn bị. Hành vi duyệt thực đơn mới là điểm bác sĩ chính thức cam kết về mặt lâm sàng và value được trao cho bệnh nhân.

---

## 02 — Action Nature Card & Cadence

### Action Nature Card

| Thành phần | Câu trả lời |
|---|---|
| **Actor** | Bác sĩ nội tiết hoặc chuyên gia dinh dưỡng lâm sàng (individual doctor account) |
| **Intent** | Thiết lập phác đồ dinh dưỡng an toàn cho bệnh nhân mới hoặc cập nhật phác đồ sau khi có kết quả xét nghiệm mới |
| **Trigger** | Driven by patient visit (event-based): bệnh nhân đến khám → bác sĩ có kết quả xét nghiệm mới → trigger tự nhiên để duyệt/cập nhật thực đơn |
| **Effort** | Trung bình — xem draft AI, kiểm tra safety flags (tương tác thuốc, GI/GL), tùy chỉnh nếu cần; ước tính 5–15 phút/bệnh nhân so với 20–30 phút thủ công |
| **Value timing** | Gần tức thì cho bác sĩ (tiết kiệm thời gian ngay lập tức); trì hoãn cho hệ thống (bệnh nhân cần ít nhất 1 tuần tuân thủ mới thấy tác động lên đường huyết) |
| **State** | Thực đơn được lưu vào hồ sơ bệnh nhân; lịch sử duyệt của bác sĩ tích lũy; AI học preferences của bác sĩ để cải thiện draft lần sau |
| **Dependency** | Cần kết quả xét nghiệm + danh mục thuốc của bệnh nhân; cần hệ thống AI đã generate draft (Tuyến A safety check phải hoàn thành trước khi bác sĩ review) |
| **Repeat condition** | Mỗi lần bệnh nhân tái khám (thường 2–4 tuần/lần) hoặc khi HbA1c biến động cần cập nhật phác đồ; mỗi bệnh nhân mới trong danh sách tạo 1 lần duyệt |

### Kết luận Cadence

> **Đối với** bác sĩ nội tiết/dinh dưỡng lâm sàng phụ trách bệnh nhân ĐTĐ2, **core action** duyệt thực đơn (`menu_approved`) **thường xuất hiện 1 lần/bệnh nhân/kỳ tái khám (2–4 tuần/lần) vì** việc thiết lập phác đồ dinh dưỡng gắn chặt với chu kỳ khám bệnh và kết quả xét nghiệm định kỳ — không phải thói quen hàng ngày mà là hành động theo sự kiện lâm sàng (per-visit, event-driven). **Do đó, nhịp đo phù hợp là theo lượt duyệt (per-approval), tổng hợp hàng tuần/tháng ở cấp bác sĩ (số bệnh nhân được phục vụ/kỳ).**

> **Lưu ý:** Không đo Daily Active Doctors vì bác sĩ không cần vào app mỗi ngày — đó không phải nature của nghề. Đo số bệnh nhân đang được phục vụ tích cực mới phản ánh đúng value.

---

## 03 — Metric System

### 1. Activation Metric

| Thành phần | Định nghĩa |
|---|---|
| **Start event** | `doctor_account_activated` — ngày bác sĩ hoàn thành onboarding và được cấp quyền truy cập hệ thống |
| **Activation event** | `menu_approved` lần đầu tiên — bác sĩ đã duyệt và gửi thực đơn cho bệnh nhân đầu tiên của mình |
| **Time window** | Trong vòng **7 ngày** kể từ `doctor_account_activated` |

> **Lý do không dùng "hoàn thành tutorial" hay "đăng nhập lần đầu":** Một bác sĩ chỉ được tính là activated khi đã thực sự phục vụ được một bệnh nhân. Xem hướng dẫn hay đăng nhập không tạo ra giá trị lâm sàng nào.

### 2. Engagement Metric

* **Frequency:** Số lượt `menu_approved` mỗi tuần trên mỗi bác sĩ (target: ≥ 3 bệnh nhân được phục vụ/tuần)
* **Breadth:** Số bệnh nhân đang có thực đơn còn hiệu lực trong danh sách của bác sĩ tại bất kỳ thời điểm nào

### 3. North Star Metric (NSM)

> **"Số bệnh nhân ĐTĐ2 đang có thực đơn cá nhân hóa còn hiệu lực được bác sĩ duyệt (pass toàn bộ safety check tự động) trong tuần hiện tại"**

Công thức 3 thành phần:
* **Unit of value:** Bệnh nhân đang được phục vụ tích cực (không phải số lượt click hay số draft được tạo)
* **Quality threshold:** Thực đơn phải pass toàn bộ safety check tự động: không có flag tương tác thuốc, GI/GL trong ngưỡng an toàn theo phác đồ lâm sàng; bác sĩ đã ký duyệt (không chỉ AI generate)
* **Frequency:** Thực đơn còn hiệu lực trong tuần hiện tại (chưa hết hạn theo chu kỳ tái khám)

### 4. Leading Indicators

| Leading Indicator | Vì sao tin nó dự báo được core action lặp lại |
|---|---|
| Tỷ lệ draft AI không cần chỉnh sửa trước khi duyệt (`edits_count = 0`) | Draft chất lượng cao → bác sĩ duyệt nhanh hơn → thời gian phục vụ mỗi bệnh nhân giảm → bác sĩ có khả năng phục vụ nhiều bệnh nhân hơn trong cùng một buổi khám |
| Thời gian trung bình từ lúc AI generate đến khi bác sĩ duyệt (`time_to_approve_seconds`) | Nếu ngắn → bác sĩ tin tưởng AI và không cần kiểm tra lại nhiều → trải nghiệm tích cực → tiếp tục dùng; nếu dài → bác sĩ đang vất vả chỉnh sửa → risk bỏ tool |
| Tỷ lệ bác sĩ mở xem compliance log của bệnh nhân trước khi tái khám | Bác sĩ xem data compliance → thấy tool hữu ích trong việc theo dõi giữa kỳ → có lý do để tiếp tục duyệt thực đơn cho kỳ sau |

### 5. Counter-Metric

| Counter-Metric | Ý nghĩa |
|---|---|
| **Exception request overload rate** | Số yêu cầu duyệt món ngoài thực đơn/bác sĩ/tuần (nếu quá nhiều → thực đơn ban đầu chưa đủ linh hoạt hoặc AI không hiểu khẩu vị bệnh nhân → bác sĩ bị overload với công việc ngoài kế hoạch) |
| **Safety flag override rate** | Tỷ lệ lần bác sĩ bỏ qua cảnh báo an toàn và vẫn duyệt thực đơn. NSM tăng nhưng safety override tăng theo là dấu hiệu nguy hiểm — bác sĩ đang duyệt quá nhanh mà không review kỹ safety check |

---

## 04 — Retention Definition (6 thành phần)

| Thành phần | Định nghĩa |
|---|---|
| **Unit** | Bác sĩ cá nhân (individual doctor account) |
| **Cohort Entry** | Ngày bác sĩ thực hiện `menu_approved` lần đầu tiên (`first_menu_approved`) |
| **Return Event** | `menu_approved` hoặc `exception_approved` — bác sĩ tiếp tục tham gia tích cực vào hệ thống bằng cách phục vụ bệnh nhân |
| **Window** | **Hàng tháng (Monthly)** — khớp với nhịp tự nhiên per-visit; bác sĩ không cần duyệt hàng ngày nên weekly retention sẽ cho false negative cao |
| **Threshold** | Ít nhất **3 bệnh nhân được duyệt thực đơn** trong cửa sổ 30 ngày — mức tối thiểu để xác nhận bác sĩ đang dùng tool tích cực, không phải chỉ thử một lần |
| **Segment** | (1) Chuyên khoa: Nội tiết vs Dinh dưỡng (quy trình khám khác nhau, friction khác nhau); (2) Loại cơ sở: Bệnh viện lớn vs Phòng khám tư (khối lượng bệnh nhân và áp lực thời gian khác nhau) |

> **Lý do chọn Monthly thay vì Weekly:** Cadence tự nhiên của bác sĩ là per-visit (2–4 tuần/lần/bệnh nhân). Một bác sĩ có thể không duyệt thực đơn nào trong tuần 1 nhưng duyệt 5 bệnh nhân trong tuần 2 (lịch tái khám dồn vào) — weekly window sẽ đánh dấu họ là churned oan. Monthly window phản ánh đúng hơn.

---

## 05 — Product Loop

### Cấu trúc Loop (2 chu kỳ)

**Loại loop:** Workflow Loop (theo chu kỳ khám bệnh lâm sàng)

```
=== CHU KỲ 1 ===
[Natural Trigger]
  → Bệnh nhân ĐTĐ2 đến khám (mới hoặc tái khám)
  → Hệ thống hiển thị hồ sơ: kết quả xét nghiệm mới + lịch sử thuốc

[Core Action]
  → Bác sĩ mở draft thực đơn AI generate
  → Review safety summary (Tuyến A: không tương tác thuốc, GI/GL an toàn)
  → Tùy chỉnh nếu cần → Nhấn "Duyệt & Gửi"
  → event: menu_approved

[Immediate Value]
  → Tiết kiệm 15–30 phút tính toán thủ công cho bác sĩ
  → Bệnh nhân nhận thực đơn ngay trong buổi khám → bắt đầu tuân thủ hôm đó
  → Hồ sơ bệnh nhân được cập nhật: trạng thái "Đang điều trị tích cực"

[Saved State / Investment]
  → AI ghi nhận các chỉnh sửa của bác sĩ → học preference lâm sàng của bác sĩ đó
  → Dashboard của bác sĩ hiển thị: X bệnh nhân đang có thực đơn hoạt động
  → Lịch tái khám được gợi ý tự động dựa trên HbA1c ban đầu

        ↓ (2–4 tuần sau, bệnh nhân tái khám)

=== CHU KỲ 2 ===
[Next Natural Trigger]
  → Bệnh nhân đến tái khám → Bác sĩ mở hồ sơ
  → Hệ thống hiển thị: compliance log 2–4 tuần qua (bao nhiêu ngày bệnh nhân đã log đúng)
  → Không cần hỏi miệng bệnh nhân "anh/chị có ăn đúng không?"

[Core Action]
  → Bác sĩ review compliance data + kết quả xét nghiệm mới
  → AI gợi ý chỉnh sửa thực đơn dựa trên khẩu vị thực tế bệnh nhân (đã log được)
  → Bác sĩ duyệt thực đơn cập nhật → event: menu_approved (lần 2)

[Repeat Value]
  → Phác đồ tối ưu hơn (dựa trên dữ liệu thực tế)
  → Bác sĩ thấy rõ mối liên hệ compliance → HbA1c → tin tưởng tool hơn

[Deeper Investment]
  → AI ngày càng hiểu preference của bác sĩ → draft ít cần chỉnh sửa hơn → duyệt nhanh hơn
  → Bác sĩ xây dựng được danh sách bệnh nhân đang theo dõi → khó thay thế bằng công cụ khác
  → Kết quả HbA1c cải thiện → bác sĩ có bằng chứng lâm sàng để giới thiệu tool cho đồng nghiệp
```

### Reason to Return (không có notification)

> Nếu bỏ notification đi, bác sĩ vẫn quay lại vì: (1) **bệnh nhân đến tái khám là trigger tự nhiên không thể tránh** — đây là lịch khám không phải thói quen app; (2) **dashboard "X bệnh nhân cần cập nhật thực đơn tuần này"** là saved state hiển thị ngay khi mở app — bác sĩ thấy việc cần làm mà không cần notification; (3) **compliance log là công cụ làm việc** — bác sĩ cần nó để chuẩn bị cho buổi tái khám, không phải vì app nhắc.

### Metric Hypothesis

> Nếu loop này hoạt động, **metric `Số bệnh nhân đang có thực đơn hoạt động/bác sĩ/tuần`** sẽ **tăng trung bình 40% trong vòng 12 tuần sau khi bác sĩ activated**, vì khi draft AI ngày càng ít cần chỉnh sửa (AI học preference của bác sĩ từ chu kỳ trước), thời gian duyệt mỗi bệnh nhân giảm → bác sĩ có thể phục vụ thêm bệnh nhân trong cùng khung giờ khám mà không tăng workload.

---

## 06 — Tracking Nhanh

### Bảng Events

| Tên Event | Ý nghĩa (điều đã xảy ra) | Thời điểm ghi nhận | Metric sử dụng |
|---|---|---|---|
| `menu_approved` | Bác sĩ đã hoàn thành review và chính thức duyệt thực đơn cho bệnh nhân — thực đơn được gửi thành công đến bệnh nhân | Sau khi hệ thống xác nhận thực đơn đã được lưu vào hồ sơ và notification gửi đến bệnh nhân thành công | NSM (số bệnh nhân có thực đơn hoạt động), Activation, Retention (return event), Engagement (frequency) |
| `menu_draft_viewed` | Bác sĩ đã mở và đọc draft thực đơn AI generate cho bệnh nhân cụ thể | Khi màn hình draft render đầy đủ (không tính nếu thoát trong < 3 giây) | Leading indicator (tỷ lệ draft được review thực sự) |
| `menu_edited` | Bác sĩ đã chỉnh sửa ít nhất một trường trong draft trước khi duyệt (thêm/bớt món, đổi khối lượng) | Khi bác sĩ lưu chỉnh sửa — không tính hover hay click thử chưa save | Leading indicator (chất lượng AI draft — `edits_count`); counter (nếu edit nhiều → AI chưa tốt) |
| `exception_approved` | Bác sĩ đã xem xét và chấp thuận yêu cầu ăn món ngoài thực đơn của bệnh nhân | Khi bác sĩ nhấn "Cho phép" và hệ thống cập nhật permission cho bệnh nhân | Retention (return event phụ); counter (exception_overload nếu quá nhiều/tuần) |
| `patient_compliance_reviewed` | Bác sĩ đã mở và xem xét toàn bộ compliance log của bệnh nhân (ít nhất 30 giây trên màn hình) | Sau khi bác sĩ cuộn qua ít nhất 7 ngày dữ liệu hoặc ở lại màn hình ≥ 30 giây | Leading indicator (bác sĩ có dùng dữ liệu để ra quyết định lâm sàng không) |
| `safety_flag_overridden` | Bác sĩ đã chủ động bỏ qua một cảnh báo an toàn tự động và vẫn duyệt thực đơn | Ngay khi bác sĩ nhấn "Xác nhận bỏ qua cảnh báo" và tiến hành duyệt | Counter (safety risk signal — safety_flag_override_rate) |

### Acceptance Criteria (≥ 2 tiêu chí nghiệm thu)

**Tiêu chí 1 — Event chỉ được ghi khi thực đơn đã gửi thành công đến bệnh nhân:**
> Với mỗi cặp `(doctor_id, patient_id, menu_version)`, hệ thống chỉ ghi `menu_approved` khi: (a) bác sĩ đã nhấn "Duyệt & Gửi", VÀ (b) hệ thống đã xác nhận thực đơn được lưu vào hồ sơ bệnh nhân, VÀ (c) notification gửi đến bệnh nhân thành công (không tính failed delivery). Nếu hệ thống đang loading hoặc gặp lỗi mạng, không được tạo event. Retry sau lỗi chỉ tạo thêm event nếu lần retry đó thực sự gửi thành công lần đầu tiên.

**Tiêu chí 2 — Không đếm trùng khi bác sĩ hủy duyệt:**
> Nếu trong vòng 5 phút sau `menu_approved`, bác sĩ nhấn "Hủy duyệt" (undo), hệ thống ghi thêm event `menu_approval_cancelled` và đánh dấu `menu_approved` tương ứng là `cancelled = true`. Chỉ các `menu_approved` có `cancelled = false` được tính vào NSM, Activation và Retention. Tình huống này phân biệt với `menu_edited` + duyệt lại (là luồng bình thường, không bị cancelled).

---

## 07 — Revision History

* **Bản v1.0 (ban đầu):** Chỉ có phần 00 (Dự án, Persona, Core Job) và các placeholder trống cho mục 01–06.
* **Bản v2.0 (hoàn chỉnh):** Viết lại Core Job theo lời người dùng (bỏ format When/I want/So that); điền đầy đủ Core Action Card 9 trường + tự kiểm 5 tiêu chí đúng tên gốc; điền Action Nature Card 8 trường; viết kết luận cadence đúng template (per-visit, event-driven, không chọn daily/weekly tùy tiện); hoàn chỉnh Metric System gồm Activation 3 thành phần + NSM đúng công thức + leading indicator có lý do + 2 counter-metrics; Retention 6 thành phần với lý giải chọn Monthly window; Product Loop 2 chu kỳ đầy đủ + reason to return không có notification + metric hypothesis; Tracking 6 events đủ 4 cột + 2 acceptance criteria chi tiết.

---

*Metrics Pack — VNutriCare AI Agent | Persona: Bác sĩ / Chuyên gia dinh dưỡng lâm sàng | Version 2.0 | 2026-08-25*
