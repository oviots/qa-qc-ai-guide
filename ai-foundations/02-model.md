---
title: "Model"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "20 minutes"
skills:
  - "Model Selection"
  - "Provider Awareness"
  - "Cost-Latency Trade-off"
prerequisites:
  - "Token"
next:
  - "Prompt"
  - "Temperature"
---

# Model

## 1. Khái niệm ngắn gọn

Model là phần AI trực tiếp nhận input và sinh output. Khi bạn gọi một AI API, model là “bộ xử lý” đứng sau câu trả lời. Nhưng model không phải toàn bộ sản phẩm. Một AI product còn cần prompt, context, retrieval, tool, database, permission, UI, logging và evaluation.

Provider là bên cung cấp model hoặc hạ tầng chạy model. Cùng một sản phẩm có thể dùng nhiều model từ một hoặc nhiều provider khác nhau.

## 2. Vì sao quan trọng?

Chọn model ảnh hưởng đến chất lượng, chi phí và tốc độ. Một model nhỏ, nhanh có thể đủ cho việc phân loại câu hỏi hoặc tóm tắt ngắn. Nhưng nếu bạn cần review architecture, phân tích bug khó hoặc lập kế hoạch nhiều bước, model yếu có thể trả lời tự tin nhưng thiếu chiều sâu.

Ngược lại, dùng model mạnh nhất cho mọi việc cũng không phải cách tốt. Nó có thể làm sản phẩm chậm, đắt và khó scale.

## 3. Giải thích dễ hiểu

Chọn model giống chọn đúng người cho đúng việc. Một câu hỏi support đơn giản không cần architect xử lý. Nhưng một bài review kiến trúc không nên giao cho người chưa đủ kinh nghiệm. Với AI cũng vậy: câu hỏi không phải “model nào mạnh nhất?”, mà là “task này cần mức hiểu, tốc độ và chi phí như thế nào?”.

Minh họa:

    Task rõ, lặp lại       -> model nhỏ / nhanh
    Giải thích bài học      -> general chat model
    Review phức tạp         -> model mạnh hơn
    Lập kế hoạch nhiều bước -> reasoning model

Trong thực tế, một hệ thống tốt thường có model routing: task nhẹ dùng model nhanh, task khó dùng model mạnh hơn, task rủi ro cao thêm bước kiểm tra hoặc human review.

![Model routing flow](./assets/02-model-routing.svg)

## 4. Ví dụ trong sản phẩm thật

Trong OVTeleport, AI Mentor trả lời gợi ý ngắn có thể dùng model nhanh. AI Lab Review cần model ổn định hơn vì kết quả ảnh hưởng feedback của học viên. RAG Q&A cần model biết bám evidence. Architecture Design cần model phân tích trade-off, không chỉ viết câu nghe có vẻ hợp lý.

Nếu sau này OVTeleport có nhiều AI feature, provider layer nên che giấu chi tiết model/provider để app có thể đổi model mà không sửa toàn bộ code.

## 5. Lỗi hiểu nhầm thường gặp

- **Model là toàn bộ sản phẩm AI.** Sai. Model chỉ là một layer trong hệ thống.
- **Model lớn luôn tốt hơn.** Không hẳn. Nó có thể chậm và đắt hơn mức cần thiết.
- **Đổi model sẽ sửa mọi lỗi.** Nếu prompt mơ hồ hoặc context sai, model mạnh vẫn có thể trả lời sai.
- **Provider nào cũng giống nhau.** Không. Provider khác nhau về model, giá, latency, quota, API behavior và policy.

## 6. Khi nào cần quan tâm topic này?

- Khi bắt đầu một feature AI mới.
- Khi output chưa đạt dù prompt đã rõ.
- Khi latency hoặc cost tăng.
- Khi cần structured output, RAG answer, review hoặc reasoning nhiều bước.
- Khi muốn thiết kế model routing cho sản phẩm.

## 7. Liên hệ sang bài tiếp theo

Chọn được model rồi, bạn cần biết cách giao việc cho nó. Bài tiếp theo là **Prompt**: bản brief giúp model hiểu cần làm gì.
