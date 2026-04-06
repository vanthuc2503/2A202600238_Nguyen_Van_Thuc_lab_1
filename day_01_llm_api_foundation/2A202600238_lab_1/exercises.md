# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature=0.0, câu trả lời thường rất ổn định, ít sáng tạo thiên về diễn đạt ngắn gọn và giống nhau giữa các lần chạy. Khi tăng temperature lên 0.5 → 1.0 → 1.5, nội dung trở nên đa dạng và sáng tạo hơn, nhưng cũng dễ lan man và có rủi ro hallucination cao hơn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Em sẽ chọn khoảng 0.2 đến 0.4 để câu trả lời nhất quán, đúng trọng tâm và giảm hallucination

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
>Workload mỗi ngày được tính như sau:
10,000 × 3 × 350 = 10,500,000 token output, tương đương khoảng 10,500 đơn vị 1K tokens.
Chi phí cho từng model:
- GPT-4o: 10,500 × 0.010 ≈ 105 USD mỗi ngày
- GPT-4o-mini: 10,500 × 0.0006 ≈ 6.3 USD mỗi ngày

So sánh chi phí:
GPT-4o đắt hơn khoảng 105 / 6.3 ≈ 16.7 lần so với GPT-4o-mini.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> - GPT-4o đáng tiền khi cần lập luận phức tạp, yêu cầu chính xác cao và rủi ro sai thấp (ví dụ: tóm tắt hợp đồng, hỗ trợ quyết định nghiệp vụ quan trọng, phân tích tình huống khó, trả lời có nhiều ràng buộc).
> - GPT-4o-mini phù hợp cho tác vụ lặp lại, đơn giản, khối lượng lớn (FAQ, phân loại ticket, viết nháp phản hồi CS, trích xuất thông tin cơ bản)

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi câu trả lời dài hoặc thời gian suy nghĩ lâu, vì nó cải thiện perceived latency. Người dùng thấy bot đang phản hồi ngay, giảm cảm giác bị treo và tăng trải nghiệm tương tác (đặc biệt trong chat). Ngược lại, non-streaming phù hợp khi phản hồi ngắn, hoặc khi ta cần kết quả đúng định dạng để xử lý tiếp (ví dụ trả về JSON chuẩn), hoặc khi UI không cần hiển thị dần từng token và muốn đơn giản hóa xử lý hiển thị.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
