# Nhật ký Hỗ trợ từ AI (AI Support Log)

Tài liệu này ghi lại quá trình bạn sử dụng AI để đồng hành, phản biện và tối ưu hóa các quyết định thiết kế Product Metrics trong bài Lab.

---

## 1. Các phiên làm việc với AI (AI Sessions)

*Liệt kê các chủ đề hoặc bài toán cụ thể mà bạn đã tham khảo ý kiến của AI:*

* **Phiên 1 — Đọc hiểu dự án P-031:**
  Dùng AI để phân tích cấu trúc file `METRICS_PACK.md` gốc của nhóm dự án VNutriCare AI Agent (P-031). Xác định 2 persona chính: Bác sĩ/Chuyên gia dinh dưỡng (Clinical Expert) và Bệnh nhân ĐTĐ2. Đọc hiểu kiến trúc 2 tuyến xử lý: **Tuyến A** (CP-SAT luật cứng, không dùng LLM, đảm bảo an toàn) và **Tuyến B** (Gemini LLM trích xuất thực phẩm từ ngôn ngữ tự nhiên của người dùng).

* **Phiên 2 — Xây dựng Core Action Card cho Persona Bệnh nhân:**
  Dùng AI để brainstorm ứng viên core action, phản biện từng lựa chọn. Ban đầu AI đề xuất "Xem thực đơn hàng ngày" — bị loại vì là thao tác đọc, không tạo ra dữ liệu value. Cuối cùng chốt `meal_log_submitted` (ghi nhận thực tế bữa ăn) — đúng với event gốc của dự án trong `METRICS_PACK.md` section 06.

* **Phiên 3 — Xây dựng Core Action Card cho Persona Bác sĩ:**
  Dùng AI để phân biệt core action của 2 persona. Bác sĩ → `menu_approved` (duyệt thực đơn sau khi AI Agent tạo nháp qua Tuyến B + Tuyến A safety check). Cadence của bác sĩ là per-visit (2–4 tuần/lần/bệnh nhân), hoàn toàn khác với daily cadence của bệnh nhân — điều này ảnh hưởng trực tiếp đến việc chọn Retention window (Monthly cho bác sĩ, Weekly cho bệnh nhân).

* **Phiên 4 — Thiết kế Action Nature Card 8 trường:**
  Dùng AI để điền đầy đủ Action Nature Card theo đúng template đề bài. AI giúp xác định rõ `Dependency` của bệnh nhân (phụ thuộc thực đơn đã duyệt từ bác sĩ — đây là điểm then chốt trong kiến trúc HITL của P-031: bệnh nhân không thể log đúng nếu bác sĩ chưa duyệt thực đơn) và `State` (AI cập nhật mô hình cá nhân hóa sau mỗi lần log — gắn với cơ chế học của Tuyến B trong dự án).

* **Phiên 5 — Hoàn thiện NSM, Leading Indicators và Counter-metrics:**
  Bám sát NSM gốc của dự án: `Weekly Compliant Meal Logs` (công thức tính: lệch không quá ±10% carb so với định mức bác sĩ duyệt). Thêm quality threshold cụ thể (carb thực tế ≤ 110% chỉ định) để NSM không bị game. Leading indicators bổ sung lý do "vì sao tin nó dự báo được" — phần này AI draft, tôi tự kiểm và chỉnh lại theo logic HITL của dự án.

* **Phiên 6 — Product Loop 2 chu kỳ + Tracking Plan:**
  Dựa trên 2 loop gốc trong `METRICS_PACK.md` (Nutrition Feedback Loop và Clinical Loop), mở rộng mỗi loop thành đầy đủ 4 bước theo template đề bài. Bổ sung "Reason to Return" không có notification để pass Gate 4. Tracking Plan bám sát 5 core events gốc của dự án (`profile_created`, `draft_menu_generated`, `menu_approved`, `meal_log_submitted`, `clinical_warning_triggered`) và thêm `compliant_streak_broken`, `safety_flag_overridden` cho phần counter-metric.

---

## 2. Các câu lệnh hiệu quả đã sử dụng (Effective Prompts)

*Ghi lại các câu lệnh (Prompts) mẫu giúp bạn nhận được phản hồi chất lượng từ AI:*

```markdown
Prompt 1 — Phản biện core action:
"Tôi đang xem xét 3 ứng viên core action cho bệnh nhân ĐTĐ2 trong dự án VNutriCare P-031:
(1) meal_log_submitted, (2) menu_viewed, (3) profile_activated.
Hãy đóng vai coach khó tính và phản biện từng lựa chọn theo 5 tiêu chí:
Gần core value / Có thể lặp lại / Có thể quan sát / Có ý nghĩa / Có thể tác động.
Lưu ý: dự án có kiến trúc HITL — bệnh nhân cần thực đơn bác sĩ duyệt trước mới log được đúng."
```

```markdown
Prompt 2 — Điền Action Nature Card:
"Dự án VNutriCare P-031 có Tuyến A (CP-SAT, luật cứng, không LLM) và Tuyến B (Gemini LLM).
Core action của bệnh nhân là meal_log_submitted.
Hãy điền Action Nature Card 8 trường: Actor / Intent / Trigger / Effort / Value timing /
State / Dependency / Repeat condition.
Đặc biệt: Dependency phải phản ánh đúng ràng buộc HITL — bệnh nhân cần thực đơn bác sĩ
duyệt mới log đúng được. State phải gắn với cơ chế Tuyến B học khẩu vị từng lần log."
```

```markdown
Prompt 3 — Kiểm tra cadence:
"Core action của bác sĩ trong VNutriCare là menu_approved — xảy ra per-visit (2–4 tuần/lần).
Tôi đang cân nhắc Retention window: Weekly vs Monthly.
Hãy lập luận ủng hộ và phản biện cả 2, sau đó chỉ ra lựa chọn nào không mâu thuẫn
với cadence tự nhiên. Đừng chọn weekly chỉ vì dashboard hay dùng."
```

---

## 3. Nhật ký điều chỉnh & sửa lỗi AI (AI Corrections & Refinements)

*AI không phải lúc nào cũng đúng. Ghi lại những lần phát hiện lỗi và cách tự sửa:*

**Lỗi 1 — AI đề xuất NSM là vanity metric (`draft_menu_generated`):**
* **Vấn đề:** AI lần đầu đề xuất NSM là "Số thực đơn AI tạo ra mỗi tuần". Thực đơn được tạo mà bác sĩ không duyệt và bệnh nhân không ăn thì HbA1c không thay đổi — đây là vanity metric thuần.
* **Cách sửa:** Chuyển NSM về `Weekly Compliant Meal Logs` — bám đúng định nghĩa gốc trong `METRICS_PACK.md` section 03 của dự án. Thêm quality threshold rõ: carb thực tế lệch ≤ 10% so với định mức bác sĩ chỉ định (±10% theo công thức gốc của P-031).

**Lỗi 2 — AI không phân biệt cadence của 2 persona:**
* **Vấn đề:** AI đề xuất dùng chung Weekly retention cho cả bác sĩ và bệnh nhân. Sai với nature của bác sĩ — một bác sĩ có thể không duyệt tuần 1 nhưng duyệt 5 BN tuần 2 (lịch tái khám dồn vào), weekly window sẽ đánh dấu họ là churned oan.
* **Cách sửa:** Tôi tự quyết định **Monthly window (≥3 BN/30 ngày)** cho bác sĩ, giữ **Weekly window (≥4 ngày log/7 ngày)** cho bệnh nhân. Hai persona, hai retention definition.

**Lỗi 3 — AI thiết kế loop phụ thuộc notification làm reason to return:**
* **Vấn đề:** AI thiết kế Product Loop bắt đầu bằng "Push notification nhắc ghi log" — vi phạm nguyên tắc "nurture chỉ khuếch đại nature". Bỏ notification thì loop sụp đổ.
* **Cách sửa:** Tôi bổ sung "Reason to Return không cần notification": bệnh nhân quay lại vì **saved state** (budget carb còn lại hôm nay hiển thị ngay khi mở app) + nhu cầu ăn uống sinh học hàng ngày; bác sĩ quay lại vì **lịch khám bệnh** (trigger lâm sàng tự nhiên) + **compliance log** là công cụ thiết yếu chuẩn bị tái khám.

**Lỗi 4 — Tracking event bắn sai thời điểm (trước khi DB ghi xong):**
* **Vấn đề:** AI đề xuất bắn `meal_log_submitted` khi bệnh nhân bấm submit, nhưng nếu hệ thống loading hoặc lỗi mạng, event bắn khi hành vi chưa hoàn tất.
* **Cách sửa:** Điều chỉnh acceptance criteria theo đúng quy định của dự án trong `METRICS_PACK.md` section 06: *"Chỉ được bắn lên khi dữ liệu ghi nhận bữa ăn đã ghi thành công vào database."* Thêm dedup rule: cùng `(patient_id, meal_date, meal_type)` trong 60 phút → chỉ 1 lần `meal_log_submitted`; edit sau đó → ghi `meal_log_updated`.

---

## 4. Tự đánh giá mức độ hỗ trợ (Self-Assessment)

* **Tỷ lệ đóng góp:** 35% AI đề xuất cấu trúc và điền template nháp, 65% tôi đọc `METRICS_PACK.md` gốc của P-031, phán đoán nghiệp vụ lâm sàng HITL và tự quyết định tất cả các lựa chọn lõi.

* **Các quyết định AI KHÔNG được phép thay tôi:**
  1. Chọn `meal_log_submitted` làm core action bệnh nhân (không phải `menu_viewed`)
  2. Chốt Monthly retention cho bác sĩ (không phải Weekly)
  3. Quality threshold của NSM: carb thực tế ≤ 110% chỉ định (±10% theo METRICS_PACK.md gốc)
  4. Kết luận cadence per-visit cho bác sĩ thay vì daily/weekly
  5. Metric hypothesis với con số cụ thể (55% → 70% trong 8 tuần)

* **Bài học kinh nghiệm:**
  1. Luôn đọc tài liệu dự án gốc trước khi hỏi AI — AI không biết kiến trúc Tuyến A/B của P-031 nếu không được cung cấp context.
  2. Khi AI đề xuất metric, hỏi ngay: *"Metric này có thể bị game không?"* — giúp phát hiện vanity metrics sớm (ví dụ: `draft_menu_generated`).
  3. Cadence phải từ nature của hành vi, không từ convention dashboard. Bác sĩ không cần DAU — cần số BN đang được phục vụ tích cực.
  4. Hai persona trong cùng sản phẩm có thể cần retention definition hoàn toàn khác nhau.

---

*AI Support Log — Kim Mạnh Hưng | MHV: 2A202601679 | VNutriCare P-031 | 2026-08-25*
