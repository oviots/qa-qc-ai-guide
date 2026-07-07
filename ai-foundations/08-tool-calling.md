---
title: "Tool Calling"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "Tool Schema"
  - "Function Calling"
  - "Safety and Permissions"
prerequisites:
  - "Prompt"
  - "RAG"
next:
  - "Agent"
---

# Tool Calling

## 1. Khái niệm ngắn gọn

Tool Calling là cơ chế cho phép model yêu cầu runtime gọi một tool hoặc function theo schema rõ ràng. Model không tự chạy tool. Nó chỉ trả về yêu cầu: cần gọi tool nào, với arguments gì. Runtime kiểm tra quyền, chạy tool và gửi kết quả lại cho model.

## 2. Vì sao quan trọng?

Model giỏi viết và suy luận, nhưng nó không tự biết dữ liệu mới nhất, không tự tính toán chính xác mọi thứ và không tự truy cập hệ thống nội bộ. Tool Calling giúp model làm việc với thế giới thật: search tài liệu, đọc file, tính toán, gọi API, tạo ticket.

Vì tool có thể đụng đến dữ liệu thật, safety phải được thiết kế nghiêm túc: permission, validation, confirmation và audit log.

## 3. Giải thích dễ hiểu

Hãy tưởng tượng model là một trợ lý giỏi ngồi tại bàn. Nếu không có công cụ, trợ lý chỉ trả lời từ những gì bạn đưa. Nếu có tool, trợ lý có thể tra tài liệu, dùng calculator hoặc kiểm tra trạng thái đơn hàng. Nhưng bạn sẽ không đưa mọi quyền hệ thống cho trợ lý mà không có quy tắc.

Minh họa:

    Model: cần thêm dữ liệu
              |
              v
    Tool call: document_lookup({ query })
              |
              v
    Runtime kiểm tra + chạy tool
              |
              v
    Tool result trả về model

Tool schema càng rõ, runtime càng dễ validate và model càng ít gọi sai.

![Tool calling flow](./assets/08-tool-calling-flow.svg)

## 4. Ví dụ trong sản phẩm thật

Trong OVTeleport, AI Mentor có thể gọi tool lấy lesson progress hoặc quiz attempt. RAG retrieval có thể được đóng gói thành document_lookup tool. Coding agent dùng tool đọc file, search code hoặc chạy test.

Với tool có side effect như gửi email, tạo invoice hoặc cập nhật database, cần confirmation và audit log. Không nên chỉ dựa vào prompt để đảm bảo an toàn.

## 5. Lỗi hiểu nhầm thường gặp

- **Model tự chạy code.** Không. Runtime mới thực thi.
- **Tool càng rộng càng tiện.** Tool quá rộng khó kiểm soát và nguy hiểm.
- **Tool Calling giống RAG.** RAG là retrieval; Tool Calling là cơ chế gọi nhiều loại function.
- **Chỉ cần prompt dặn cẩn thận là an toàn.** Cần permission, validation, confirmation và log.

## 6. Khi nào cần quan tâm topic này?

- Khi model cần dữ liệu real-time.
- Khi cần tính toán hoặc lookup chính xác.
- Khi cần gọi API nội bộ.
- Khi agent phải tương tác với môi trường thay vì chỉ trả lời text.

## 7. Liên hệ sang bài tiếp theo

Tool Calling là nền móng của **Agent**. Agent dùng tool qua nhiều bước để lập kế hoạch, hành động, quan sát và điều chỉnh.
