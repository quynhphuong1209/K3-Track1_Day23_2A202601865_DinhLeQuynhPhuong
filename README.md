# Báo cáo Lab - Track 1 - Day 23

## Thông tin học viên
* **Họ và tên:** Đinh Lê Quỳnh Phương
* **Mã học viên (MHV):** 2A202601865
* **Dự án chọn làm:** VNutriCare AI Agent (Trợ lý cá nhân hóa dinh dưỡng lâm sàng cho bệnh nhân Đái tháo đường Type 2)

---

## Tài liệu & Sản phẩm
* **LINK tệp Metrics Pack chính (Bác sĩ / Chuyên gia dinh dưỡng):** [METRICS_PACK_BAC_SI.md](./METRICS_PACK_BAC_SI.md)
* **LINK tệp Metrics Pack tham khảo (Bệnh nhân ĐTĐ2 - Template gửi đồng đội):** [METRICS_PACK_BENH_NHAN.md](./METRICS_PACK_BENH_NHAN.md)

> [!NOTE]
> Đảm bảo tệp Metrics Pack của bạn có đầy đủ cấu trúc sau:
> * **00** - Dự án, persona, core job
> * **01** - Core Action Card (+ kết quả tự kiểm 5 tiêu chí)
> * **02** - Action Nature card + kết quả luận cadence
> * **03** - Metric System (activation / engagement / NSM / leading / counter)
> * **04** - Retention Definition (6 thành phần)
> * **05** - Product Loop (2 chu kỳ + metric hypothesis)
> * **06** - Tracking nhanh (4-8 events + 2 acceptance criteria)
> * **07** - Revision (nếu có thay đổi lớn: lý do đổi core action / cadence)

---

## Bài học và Điều đúc rút áp dụng vào thực tế
*Những điều tôi mang về áp dụng cho dự án thực tế của mình:*
1. **Thiết lập Core Action dựa trên giá trị cốt lõi thực tế:** Phải định nghĩa Core Action bằng một hành động cụ thể chứng minh giá trị đạt được (`meal_log_submitted` kèm chất lượng carb thực tế) thay vì các vanity metrics như lượt click hoặc mở app.
2. **Nhịp tự nhiên (Natural Cadence) quyết định Retention:** Nhịp giữ chân người dùng (Retention Window) phải xuất phát từ nhịp sinh học và nhu cầu tự nhiên của người bệnh (ăn uống hàng ngày) chứ không phải áp đặt chủ quan theo tuần hay tháng của đội ngũ phát triển.
3. **Phân tách trách nhiệm để bảo vệ an toàn hệ thống (Safe Routing):** Áp dụng kiến trúc phân tuyến y khoa (Tuyến A tính toán luật cứng không LLM, Tuyến B trích xuất thực phẩm bằng LLM) là nguyên tắc an toàn bắt buộc khi xây dựng các AI Agent tác động trực tiếp tới sức khỏe con người.
4. **Hệ thống đo lường đối trọng (Counter-metrics):** Khi tối ưu hóa chỉ số NSM (như số lượng nhật ký tuân thủ), cần giám sát chặt chẽ các chỉ số đối trọng (như thời gian duyệt của bác sĩ hoặc tỷ lệ bỏ app khi bị cảnh báo đỏ quá nhiều) để cân bằng trải nghiệm và hiệu năng vận hành thực tế.
