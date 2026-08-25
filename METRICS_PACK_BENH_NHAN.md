# 🍏 VNutriCare - Metrics Pack: Persona Bệnh Nhân ĐTĐ2

Tài liệu này xác định chuỗi quyết định thiết kế chỉ số sản phẩm cho nhóm đối tượng **Bệnh nhân Đái tháo đường Type 2 (Patient)** của dự án VNutriCare AI Agent.

---

## 00 - Dự án, Persona & Core Job

### 1. Thông tin dự án
* **Tên dự án:** VNutriCare AI Agent (VMEC-10 / P-031)
* **Bệnh lý trọng tâm:** Đái tháo đường Type 2 (ĐTĐ2) tại Việt Nam.
* **Người dùng trọng tâm:** Bệnh nhân ĐTĐ2 hoặc người chăm sóc.

### 2. Persona & Core Job (Job-to-be-Done)
* **Persona:** Người trưởng thành mắc ĐTĐ2 tại Việt Nam, cần kiểm soát đường huyết mỗi ngày qua chế độ ăn nhưng gặp khó khăn khi ước lượng carbohydrate trong các món ăn Việt Nam truyền thống.
* **Core Job (JTBD — lời người dùng):**
  > "Mỗi bữa ăn tôi không biết mình ăn đúng không — ăn nhiều quá sợ đường tăng, ăn ít quá thì đói và mệt. Tôi cần biết ngay sau khi ăn xong rằng hôm nay mình có đang kiểm soát được không."

---

## 01 — Core Action Card

### Phân biệt 4 khái niệm

| Khái niệm | Câu hỏi | Câu trả lời |
|---|---|---|
| Core job | User đang cố hoàn thành việc gì? | Kiểm soát lượng carb thực tế ăn vào mỗi ngày để đường huyết ổn định |
| Core action | User làm gì trong sản phẩm để tiến tới giá trị? | Ghi nhận thực đơn ăn thực tế (Log Meal) |
| Core value | User nhận được lợi ích gì? | Biết ngay sau bữa ăn mình có đang tuân thủ phác đồ không |
| Core value event | Sự kiện nào chứng minh value đã xảy ra? | `meal_log_submitted` với trạng thái `compliant` hoặc `warning` |

### Core Action Card

| Thành phần | Câu trả lời |
|---|---|
| **Target user** | Bệnh nhân ĐTĐ2 đã được bác sĩ kê thực đơn |
| **Core job** | Biết mình ăn đúng phác đồ hay chưa sau mỗi bữa, không bị đường huyết tăng đột biến |
| **Core action** | Ghi nhận thực đơn ăn thực tế (Log Meal) |
| **Object** | Nhật ký ăn uống hàng ngày (Daily Meal Log) |
| **Preconditions** | Đã có thực đơn được bác sĩ duyệt; đã ăn xong bữa |
| **Completion rule** | Bệnh nhân submit ít nhất 1 bữa trong ngày — hệ thống ghi nhận món, khối lượng và tính tổng carb — event `meal_log_submitted` được bắn |
| **Core value** | Ngay sau khi ghi nhận, biết mình có đang an toàn không (xanh/đỏ) và tích lũy lịch sử cho AI tối ưu tuần sau |
| **Evidence of value** | Bệnh nhân nhận được trạng thái `compliant` hoặc `warning` ngay sau khi submit |
| **Candidate event** | `meal_log_submitted` (kèm property `status: compliant / warning / danger`) |

### Kết quả tự kiểm 5 tiêu chí

| Tiêu chí | Kết quả | Lý giải |
|---|---|---|
| **Gần core value** | ✅ Đạt | Ghi nhận bữa ăn → hệ thống tính carb → user nhận phản hồi ngay; không cần bước trung gian nào |
| **Có thể lặp lại** | ✅ Đạt | Nhu cầu ăn uống hàng ngày là sinh học, action lặp lại 3 lần/ngày tự nhiên |
| **Có thể quan sát** | ✅ Đạt | Biết chính xác khi nào hoàn tất: event `meal_log_submitted` bắn sau khi user nhấn submit và hệ thống trả kết quả |
| **Có ý nghĩa** | ✅ Đạt | Log meal tăng → có dữ liệu thực tế để AI cá nhân hóa → kiểm soát đường huyết tốt hơn |
| **Có thể tác động** | ✅ Đạt | Team có thể cải thiện: UI ghi nhanh, gợi ý món từ thực đơn có sẵn, push nhắc nhở sau giờ ăn |

> **Kết luận:** 5/5 tiêu chí đạt. Core action không phải "mở app" (thao tác UI) hay "hỏi AI" (output hệ thống) — đây là hành vi chủ động của user tạo ra dữ liệu thực tế và nhận value ngay lập tức.

---

## 02 — Action Nature Card & Cadence

### Action Nature Card

| Thành phần | Câu trả lời |
|---|---|
| **Actor** | Bệnh nhân ĐTĐ2 đã được kê thực đơn (individual user) |
| **Intent** | Kiểm tra và xác nhận mình đã ăn đúng phác đồ trong bữa vừa rồi |
| **Trigger** | Chủ động sau khi ăn xong (user-initiated); hỗ trợ bởi push notification 30 phút sau giờ ăn dự kiến (system-nudge — nurture, không phải nature) |
| **Effort** | Thấp — tích chọn món từ danh sách thực đơn có sẵn, nhập khối lượng ước tính; mất khoảng 1–3 phút/bữa |
| **Value timing** | Ngay lập tức: nhận trạng thái `compliant / warning / danger` trong vài giây sau submit; tích lũy dài hạn: AI học khẩu vị và điều chỉnh gợi ý cho tuần sau |
| **State** | Nhật ký ngày được lưu vào hồ sơ bệnh nhân; lịch sử carb tích lũy để bác sĩ xem khi tái khám; AI cập nhật mô hình cá nhân hóa |
| **Dependency** | Phụ thuộc thực đơn đã được bác sĩ duyệt (nếu chưa có thực đơn, bệnh nhân không có danh sách món để chọn) |
| **Repeat condition** | Mỗi bữa ăn trong ngày tạo ra một lần nhu cầu log mới; lặp lại 2–3 lần/ngày theo sinh học; lặp lại hàng ngày miễn bệnh nhân còn điều trị ĐTĐ2 |

### Kết luận Cadence

> **Đối với** bệnh nhân ĐTĐ2 đã có thực đơn được duyệt, **core action** ghi nhận nhật ký bữa ăn (`meal_log_submitted`) **thường xuất hiện 2–3 lần/ngày vì** ăn uống là nhu cầu sinh học hàng ngày và kiểm soát carb theo từng bữa là yêu cầu y tế bắt buộc để ổn định đường huyết — không phải thói quen được bịa ra bởi sản phẩm. **Do đó, nhịp đo phù hợp là hàng ngày (daily) ở cấp bữa ăn (meal-level), tổng hợp lên weekly để đo compliance và retention.**

---

## 03 — Metric System

### 1. Activation Metric

| Thành phần | Định nghĩa |
|---|---|
| **Start event** | `first_menu_approved` — ngày bác sĩ duyệt thực đơn đầu tiên cho bệnh nhân (lúc này bệnh nhân mới có đủ điều kiện để dùng core action) |
| **Activation event** | `meal_log_submitted` lần đầu tiên với ít nhất 1 bữa ăn đầy đủ (có món + khối lượng) |
| **Time window** | Trong vòng **3 ngày** kể từ `first_menu_approved` |

> **Lý do không dùng "hoàn thành tutorial" hay "đăng nhập":** Hai thao tác đó không chứng minh bệnh nhân đã chạm core value. Chỉ khi bệnh nhân thực sự ghi nhận bữa ăn và nhận được phản hồi `compliant/warning` thì mới xác nhận được rằng họ hiểu và đang dùng sản phẩm đúng cách.

### 2. Engagement Metric

* **Frequency:** Số ngày có ít nhất 1 `meal_log_submitted` trong tuần (target: ≥ 5 ngày/tuần)
* **Depth:** Tỷ lệ ngày log đủ 3 bữa (sáng + trưa + tối) trong tổng số ngày có log

### 3. North Star Metric (NSM)

> **"Số bệnh nhân ĐTĐ2 đạt ≥ 4 ngày ghi nhận nhật ký bữa ăn tuân thủ phác đồ (carb thực tế ≤ 110% mức bác sĩ chỉ định) trong một tuần bất kỳ"**

Công thức 3 thành phần:
* **Unit of value:** Bệnh nhân ghi nhận bữa ăn thực tế (không phải số lượt mở app hay số câu hỏi AI)
* **Quality threshold:** Log ngày được tính là "tuân thủ" khi tổng carb thực tế ≤ 110% mức bác sĩ chỉ định cho ngày đó (ngưỡng cứng từ phác đồ lâm sàng)
* **Frequency:** Đạt ≥ 4 ngày/tuần trong window 7 ngày liên tiếp

### 4. Leading Indicators

| Leading Indicator | Vì sao tin nó dự báo được core action lặp lại |
|---|---|
| Tỷ lệ mở xem thực đơn hàng ngày (`menu_viewed` / ngày) | Bệnh nhân xem thực đơn trước bữa ăn → biết hôm nay nên ăn gì → có cơ sở để log đúng; nếu không xem thực đơn thì không có gì để đối chiếu khi log |
| Số lượng thực đơn bác sĩ duyệt mỗi tuần | Thực đơn được duyệt là precondition của core action — nếu bác sĩ duyệt chậm hoặc ít, bệnh nhân không có danh sách món để log, core action tắc ngay từ đầu |
| Tỷ lệ bữa log nhận trạng thái `compliant` (xanh) | Bệnh nhân nhận tín hiệu tích cực (xanh) → cảm thấy kiểm soát được → có động lực log bữa tiếp; ngược lại, `danger` liên tục → nản → bỏ app |

### 5. Counter-Metric

| Counter-Metric | Ý nghĩa |
|---|---|
| **Post-warning churn rate** | Tỷ lệ bệnh nhân bỏ log ≥ 3 ngày liên tiếp sau khi nhận ≥ 2 cảnh báo `danger` liên tiếp. NSM tăng không có nghĩa là tốt nếu bệnh nhân đang log sai (ghi thiếu khối lượng thực tế để tránh cảnh báo đỏ) |
| **AI response latency** | Thời gian trung bình từ lúc submit đến khi nhận trạng thái `compliant/warning`. Nếu > 5 giây, tỷ lệ bỏ dở sẽ tăng dù core action đã được kích hoạt |

---

## 04 — Retention Definition (6 thành phần)

| Thành phần | Định nghĩa |
|---|---|
| **Unit** | Bệnh nhân ĐTĐ2 cá nhân (individual patient account) |
| **Cohort Entry** | Ngày đầu tiên bệnh nhân có `meal_log_submitted` thành công sau khi nhận thực đơn được duyệt (`first_meal_log_after_activation`) |
| **Return Event** | `meal_log_submitted` với ít nhất 1 bữa/ngày — phải là hành vi ghi nhận thực tế, không tính `menu_viewed` hay `profile_activated` |
| **Window** | **Hàng tuần (W1, W2, W3...)** — khớp với nhịp tự nhiên của việc kiểm soát carb theo tuần và lịch tái khám bác sĩ hàng tuần/2 tuần |
| **Threshold** | Tối thiểu **4 ngày có log** trong cửa sổ 7 ngày (≥ 4/7) — không yêu cầu mỗi ngày vì bệnh nhân có thể bỏ log 1–2 ngày cuối tuần khi đi ăn ngoài |
| **Segment** | (1) HbA1c đầu vào: `<7%` (kiểm soát tốt) vs `≥7%` (cần can thiệp mạnh); (2) Vùng miền: Bắc/Nam (khẩu vị và món ăn khác nhau ảnh hưởng friction khi log) |

> **Lý do chọn Weekly thay vì Daily retention:** Nature của hành vi là daily nhưng *retention có ý nghĩa* cần đo theo chu kỳ đủ để quan sát habit formation. Rolling weekly retention với threshold 4/7 ngày phản ánh đúng hơn là đòi hỏi 7/7 ngày — bệnh nhân thực tế không log 100% và điều đó không có nghĩa là họ đã bỏ sản phẩm.

---

## 05 — Product Loop

### Cấu trúc Loop (2 chu kỳ)

**Loại loop:** Habit Loop (thói quen hàng ngày theo nhịp sinh học)

```
=== CHU KỲ 1 ===
[Natural Trigger]
  → Bữa ăn sắp đến / vừa ăn xong (nhu cầu sinh học, không cần notification)

[Core Action]
  → Bệnh nhân mở app, tích chọn món từ thực đơn đã duyệt, nhập khối lượng
  → Nhấn "Submit bữa ăn" → event: meal_log_submitted

[Immediate Value]
  → Nhận ngay trạng thái: ✅ Xanh (compliant) / ⚠️ Vàng (warning) / 🔴 Đỏ (danger)
  → Biểu đồ carb trong ngày cập nhật real-time

[Saved State / Investment]
  → Nhật ký ngày được lưu vào hồ sơ
  → AI cập nhật mô hình khẩu vị cá nhân (học món nào user hay chọn)
  → Streak ngày log được tính (+1 ngày tuân thủ)

        ↓ (đến bữa tiếp theo trong ngày hoặc ngày hôm sau)

=== CHU KỲ 2 ===
[Next Natural Trigger]
  → Bữa ăn tiếp theo (trưa / tối / sáng hôm sau) — cùng cơ chế sinh học
  → App hiển thị "Bạn còn [X]g carb cho bữa tối hôm nay" → nhắc nhở có ngữ cảnh

[Core Action]
  → Bệnh nhân log bữa tiếp theo — lần này AI đã gợi ý sẵn món phù hợp dựa trên
    lịch sử bữa trước và "budget" carb còn lại trong ngày

[Repeat Value]
  → Nhận trạng thái tuân thủ bữa 2
  → Nhìn thấy progress bar ngày đang xanh dần → cảm giác kiểm soát tích lũy

[Deeper Investment]
  → Lịch sử đủ tuần → bác sĩ thấy được compliance khi tái khám
  → AI cá nhân hóa sâu hơn (biết user thích phở hơn cơm vào sáng thứ 2)
  → Bệnh nhân thấy HbA1c cải thiện trong lần xét nghiệm tiếp → trust tăng
```

### Reason to Return (không có notification)

> Nếu bỏ notification đi, bệnh nhân vẫn quay lại vì: (1) nhu cầu ăn uống hàng ngày là không thể tránh — mỗi bữa ăn là một trigger tự nhiên; (2) app hiển thị "budget carb còn lại hôm nay" — đây là **saved state** tạo ra reason to return ngay trong session tiếp theo; (3) bác sĩ xem lịch sử tại buổi tái khám — **social accountability** là external loop reinforcer không phải notification.

### Metric Hypothesis

> Nếu loop này hoạt động, **metric `Weekly Compliant Meal Logs` (bệnh nhân đạt ≥ 4 ngày log tuân thủ/tuần)** sẽ **tăng từ 55% lên 70%** trong **vòng 8 tuần đầu sau activation**, vì khi bệnh nhân thấy trạng thái xanh ngay sau bữa ăn (immediate value) và AI gợi ý được ngữ cảnh từ bữa trước (saved state), friction để log bữa tiếp theo giảm đủ để habit hình thành.

---

## 06 — Tracking Nhanh

### Bảng Events

| Tên Event | Ý nghĩa (điều đã xảy ra) | Thời điểm ghi nhận | Metric sử dụng |
|---|---|---|---|
| `meal_log_submitted` | Bệnh nhân đã hoàn tất ghi nhận ít nhất 1 bữa ăn (có món + khối lượng) và nhận được phản hồi trạng thái từ hệ thống | Sau khi hệ thống tính xong tổng carb và trả trạng thái `compliant/warning/danger` cho bệnh nhân | NSM (Weekly Compliant Meal Logs), Activation, Retention (return event), Engagement (frequency) |
| `menu_viewed` | Bệnh nhân đã mở xem thực đơn được bác sĩ duyệt cho ngày hôm đó | Ngay khi màn hình thực đơn render đầy đủ (không tính nếu thoát trong < 2 giây) | Leading indicator (tỷ lệ mở thực đơn hàng ngày) |
| `first_menu_approved` | Bác sĩ đã duyệt và publish thực đơn đầu tiên cho bệnh nhân | Khi bác sĩ nhấn "Duyệt & Gửi" và hệ thống gửi notification thành công | Activation (start event), Cohort entry điều kiện |
| `custom_dish_searched` | Bệnh nhân đã tìm kiếm một món ăn không có trong thực đơn chuẩn | Khi user nhập từ khóa và gửi tìm kiếm (không tính gõ chưa submit) | Engagement (depth); phát hiện gap trong thực đơn |
| `exception_request_sent` | Bệnh nhân đã gửi yêu cầu bác sĩ duyệt thêm một món ăn ngoài thực đơn | Khi request được gửi lên hệ thống và bác sĩ nhận được notification xét duyệt | Counter (thời gian bác sĩ phản hồi exception request) |
| `compliant_streak_broken` | Bệnh nhân đã bỏ log ít nhất 1 ngày sau chuỗi ngày tuân thủ liên tiếp | Vào 23:59 của ngày không có `meal_log_submitted` nào sau chuỗi streak ≥ 3 ngày | Counter (post-warning churn risk signal); trigger intervention flow |

### Acceptance Criteria (≥ 2 tiêu chí nghiệm thu)

**Tiêu chí 1 — Không bắn event khi chưa hoàn tất:**
> Với mỗi cặp `(patient_id, meal_date, meal_type)`, hệ thống chỉ ghi `meal_log_submitted` khi: (a) bệnh nhân đã chọn ít nhất 1 món với khối lượng > 0g, VÀ (b) hệ thống đã tính xong tổng carb và trả về trạng thái `compliant/warning/danger`. Việc bấm nút "Submit" nhưng hệ thống đang loading không được tạo event. Reload trang hay retry không được tạo thêm event thứ hai cho cùng `(patient_id, meal_date, meal_type)`.

**Tiêu chí 2 — Không đếm trùng nhật ký cùng session:**
> Trong vòng 60 phút kể từ `meal_log_submitted` đầu tiên cho cùng `meal_type` trong ngày, nếu bệnh nhân chỉnh sửa và submit lại (edit & resubmit), hệ thống ghi event `meal_log_updated` thay vì `meal_log_submitted` mới. Chỉ `meal_log_submitted` (lần đầu trong ngày cho mỗi `meal_type`) được tính vào Retention return event và NSM. `meal_log_updated` không được tính vào các metric đó để tránh inflate số liệu.

---

## 07 — Revision History

* **Bản v1.0 (ban đầu):** Template cơ bản — thiếu Action Nature Card đầy đủ 8 trường, thiếu 4 cột tracking, thiếu acceptance criteria và loop chu kỳ 2.
* **Bản v2.0 (hoàn chỉnh):** Bổ sung Action Nature Card đủ 8 trường; viết kết luận cadence đúng template; bổ sung đủ 4 cột tracking cho 6 events; viết 2 acceptance criteria chi tiết; vẽ loop 2 chu kỳ đầy đủ với reason to return ngoài notification; làm rõ quality threshold của NSM (carb ≤ 110% chỉ định); thêm lý do "vì sao tin" cho từng leading indicator; đổi tên 5 tiêu chí tự kiểm về đúng tên gốc của đề bài.

---

*Metrics Pack — VNutriCare AI Agent | Persona: Bệnh nhân ĐTĐ2 | Version 2.0 | 2026-08-25*
