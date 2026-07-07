---
title: "Agent"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "28 minutes"
skills:
  - "Agent Loop"
  - "Planning"
  - "Tool Use"
  - "Memory Awareness"
prerequisites:
  - "Prompt"
  - "Context Window"
  - "Tool Calling"
next:
  - "AI Agent Runtime"
  - "AI Architecture"
---

# Agent

## 1. Khái niệm ngắn gọn

Agent là hệ thống dùng model để theo đuổi một mục tiêu qua nhiều bước. Agent thường có instruction, model, tools, state, guardrails và runtime điều phối các lượt làm việc.

Khác chatbot trả lời một lượt, agent có thể lập kế hoạch, gọi tool, đọc kết quả, sửa hướng đi và tiếp tục cho đến khi đủ điều kiện dừng.

## 2. Vì sao quan trọng?

Agent hữu ích khi task không thể giải quyết bằng một câu trả lời duy nhất. Ví dụ: phân tích log, tìm file liên quan, chạy test, sửa lỗi, chạy lại test rồi báo cáo.

Nhưng agent cũng tốn cost hơn, chậm hơn và khó kiểm soát hơn workflow đơn giản. Vì vậy cần biết khi nào thật sự cần agent, và khi nào chỉ cần một workflow cố định.

## 3. Giải thích dễ hiểu

Chatbot giống người trả lời câu hỏi tại quầy. Agent giống một kỹ sư nhận ticket. Kỹ sư không chỉ nói “có thể lỗi ở database”; họ xem log, kiểm tra code, chạy test, cập nhật giả thuyết và kết luận.

Nhưng nếu việc chỉ là đổi tên nút bấm, dùng cả agent loop có thể là quá mức.

Minh họa:

    Goal
     |
     v
    Plan -> Act with tool -> Observe result
     ^                         |
     |                         v
     +--------- Revise --------+
     |
     v
    Final answer

Một agent tốt cần stop condition rõ: khi nào dừng, khi nào hỏi user, khi nào retry, khi nào báo lỗi an toàn.

![Agent loop flow](./assets/09-agent-loop.svg)

## 4. Ví dụ trong sản phẩm thật

Một log analysis agent có thể đọc error, tìm service liên quan, kiểm tra deployment gần nhất, query metric và đề xuất fix. Trong OVTeleport, agent có thể hỗ trợ learner làm lab bằng cách gợi ý bước tiếp theo, nhưng không nên làm thay toàn bộ bài.

Agent runtime nên hiển thị timeline: agent đã nghĩ mục tiêu gì, gọi tool nào, nhận kết quả gì, và vì sao đưa ra kết luận cuối.

## 5. Lỗi hiểu nhầm thường gặp

- **Agent luôn tốt hơn workflow.** Không. Workflow cố định thường rẻ và an toàn hơn.
- **Agent chỉ là prompt dài.** Không. Agent cần runtime, tool, state, memory và stop condition.
- **Memory làm agent nhớ đúng mọi thứ.** Memory vẫn cần retrieval, validation và permission.
- **Càng nhiều tool càng mạnh.** Nhiều tool quá dễ làm agent chọn sai và tăng rủi ro.

## 6. Khi nào cần quan tâm topic này?

- Khi task nhiều bước và có uncertainty.
- Khi cần tool, observation và revise.
- Khi không thể mô tả bằng workflow cố định đơn giản.
- Không nên dùng cho task ngắn, deterministic hoặc action nhạy cảm chưa có guardrail.

## 7. Liên hệ sang bài tiếp theo

Sau AI Foundations, bạn đã có nền để học **AI Agent Runtime**: cách hiện thực loop, planner/executor, tool execution, state, memory và error recovery.
