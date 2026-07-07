---
title: "Context Window"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "22 minutes"
skills:
  - "Context Management"
  - "Context Compression"
  - "Retrieval Strategy"
prerequisites:
  - "Token"
  - "Prompt"
next:
  - "Temperature"
  - "Embedding"
---

# Context Window

## 1. Khái niệm ngắn gọn

Context Window là lượng thông tin model có thể xử lý trong một request. Nó gồm system prompt, user prompt, lịch sử chat, tài liệu được retrieve, tool results và phần output model đang sinh.

Context không phải trí nhớ vĩnh viễn. Nếu thông tin không nằm trong request hiện tại, hoặc không được hệ thống đưa lại qua memory/retrieval, model không thể dựa vào nó một cách chắc chắn.

## 2. Vì sao quan trọng?

Nhiều lỗi AI đến từ context chứ không đến từ model. Nếu thiếu context, model đoán. Nếu dư context, model bị nhiễu. Nếu context chứa thông tin cũ hoặc mâu thuẫn, câu trả lời có thể lệch.

Vì vậy context management là kỹ năng rất quan trọng khi làm chatbot nhiều lượt, RAG, document Q&A và agent runtime.

## 3. Giải thích dễ hiểu

Hãy tưởng tượng bạn chuẩn bị tài liệu cho một người xử lý ticket. Đưa đúng 2 trang liên quan thường tốt hơn đưa cả thư mục dự án. Context tốt là phần tài liệu đủ để trả lời, nhưng không thừa đến mức làm người đọc lạc hướng.

Minh họa:

    Nguồn dữ liệu có sẵn
      docs + chat + logs + memory
                  |
                  v
           chọn lọc / tóm tắt
                  |
                  v
          context gửi vào model

Retrieval là bước chọn phần liên quan. Context compression là bước tóm tắt phần dài. Cả hai đều giúp model đọc đúng thứ cần đọc.

![Context window flow](./assets/04-context-window-flow.svg)

## 4. Ví dụ trong sản phẩm thật

AI Mentor không cần toàn bộ lịch sử học của learner mỗi lần trả lời. Nó cần lesson hiện tại, câu hỏi, skill liên quan và vài note gần nhất. Agent Runtime cũng không nên đưa nguyên văn mọi tool result trở lại model; nên biến chúng thành observation ngắn và rõ.

Trong OVTeleport, context tốt có thể gồm: bài học hiện tại, câu trả lời của học viên, rubric liên quan và 2-3 khái niệm trong glossary. Context xấu là nhồi toàn bộ course, mọi note cũ và log không liên quan.

## 5. Lỗi hiểu nhầm thường gặp

- **Context Window là memory.** Không đúng. Nó chỉ là phần model thấy trong request hiện tại.
- **Context càng dài càng tốt.** Dài nhưng nhiễu có thể làm câu trả lời kém hơn.
- **Model luôn nhớ phần chat cũ.** Chỉ khi phần đó còn trong context hoặc được phục hồi lại.
- **RAG là nhét toàn bộ tài liệu vào prompt.** RAG tốt là chọn đúng tài liệu.

## 6. Khi nào cần quan tâm topic này?

- Khi build chat nhiều lượt.
- Khi build RAG hoặc document Q&A.
- Khi agent có nhiều tool result.
- Khi model dùng thông tin cũ, thiếu evidence hoặc trả lời lạc đề.

## 7. Liên hệ sang bài tiếp theo

Sau khi biết model nhìn thấy gì, ta cần hiểu nó sinh câu trả lời ổn định hay đa dạng thế nào. Đó là **Temperature**.
