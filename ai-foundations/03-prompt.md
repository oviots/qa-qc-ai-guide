---
title: "Prompt"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "22 minutes"
skills:
  - "Prompt Design"
  - "Instruction Design"
  - "Output Formatting"
prerequisites:
  - "Token"
  - "Model"
next:
  - "Context Window"
  - "Prompt/System Design"
---

# Prompt

## 1. Khái niệm ngắn gọn

Prompt là nội dung bạn đưa cho model để nó biết cần làm gì. Một prompt có thể rất ngắn, như “tóm tắt đoạn này”, hoặc có cấu trúc hơn, gồm mục tiêu, context, ràng buộc và format trả lời.

System prompt thường chứa vai trò và nguyên tắc chung của AI system. User prompt là yêu cầu cụ thể trong từng lượt.

## 2. Vì sao quan trọng?

Model không tự biết bạn muốn câu trả lời theo kiểu nào. Nếu prompt mơ hồ, model phải đoán: trả lời dài hay ngắn, có dùng bullet không, có được suy luận ngoài dữ liệu không, có cần JSON không.

Prompt rõ giúp output ổn định hơn, dễ đưa vào UI hơn và dễ debug hơn. Nhưng prompt không thay thế được architecture tốt. Nếu retrieval sai, tool thiếu permission hoặc không có evaluator, prompt hay vẫn không cứu được toàn bộ hệ thống.

## 3. Giải thích dễ hiểu

Prompt giống ticket giao việc. Ticket “review giúp tôi” quá mơ hồ. Ticket tốt sẽ nói review cái gì, theo tiêu chí nào, người nhận ở level nào, cần output ra sao và không được làm gì. Model cũng cần kiểu brief như vậy.

Minh họa:

    Prompt tốt
      |
      +-- Goal: cần làm gì?
      +-- Context: dựa vào dữ liệu nào?
      +-- Constraints: giới hạn gì?
      +-- Output format: trả lời theo dạng nào?

Một prompt ngắn nhưng rõ thường tốt hơn một prompt dài mà yêu cầu lẫn lộn.

![Prompt anatomy flow](./assets/03-prompt-anatomy.svg)

## 4. Ví dụ trong sản phẩm thật

Prompt cho AI Lab Review trong OVTeleport nên có submission của học viên, rubric, skill cần đánh giá và format feedback. Prompt cho RAG Q&A nên yêu cầu chỉ trả lời dựa trên evidence và nói rõ khi thiếu thông tin. Prompt cho coding agent nên nói rõ khi nào được đọc file, khi nào chạy test và khi nào dừng.

## 5. Lỗi hiểu nhầm thường gặp

- **Prompt là câu thần chú.** Không. Prompt là bản giao việc có cấu trúc.
- **Càng nhiều rule càng tốt.** Không hẳn. Rule mâu thuẫn làm model khó xử lý hơn.
- **System prompt nên chứa toàn bộ logic sản phẩm.** Không. Logic quan trọng nên nằm trong code, schema, permission và evaluation.
- **Output format chỉ để đẹp.** Sai. Format giúp parser, UI và test hoạt động ổn định.

## 6. Khi nào cần quan tâm topic này?

- Khi model trả lời chung chung.
- Khi output không đúng format.
- Khi cần chấm rubric, review hoặc structured JSON.
- Khi team cần version và test prompt như một phần của sản phẩm.

## 7. Liên hệ sang bài tiếp theo

Prompt dù hay đến đâu cũng phải nằm trong giới hạn model có thể đọc. Bài tiếp theo là **Context Window**.
