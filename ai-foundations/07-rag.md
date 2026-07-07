---
title: "RAG"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "RAG Pipeline"
  - "Evidence-Based Answering"
  - "Retrieval Debugging"
prerequisites:
  - "Embedding"
  - "Context Window"
  - "Prompt"
next:
  - "Tool Calling"
---

# RAG

## 1. Khái niệm ngắn gọn

RAG là viết tắt của Retrieval-Augmented Generation. Nói đơn giản: trước khi model trả lời, hệ thống đi tìm tài liệu liên quan, đưa tài liệu đó vào context, rồi yêu cầu model trả lời dựa trên evidence.

RAG phù hợp khi câu trả lời cần dựa trên tài liệu riêng, tài liệu mới hoặc dữ liệu cần citation.

## 2. Vì sao quan trọng?

Không nên bắt model nhớ mọi thứ về sản phẩm, policy hoặc tài liệu nội bộ. RAG giúp model mở đúng tài liệu lúc cần. Nhưng RAG cũng có điểm yếu: nếu retrieve sai đoạn, answer sẽ sai; nếu citation không rõ, user khó kiểm chứng; nếu nhồi quá nhiều chunk, context lại nhiễu.

## 3. Giải thích dễ hiểu

RAG giống làm bài kiểm tra mở sách. Người làm bài không cần thuộc lòng toàn bộ sách, nhưng phải mở đúng trang. Mở nhầm trang thì câu trả lời vẫn sai, dù viết rất trôi chảy.

Vì vậy RAG không chỉ là “có search”. RAG tốt là chọn đúng đoạn, đưa đúng context và trả lời có nguồn.

Minh họa:

    User question
         |
         v
    Retrieve relevant chunks
         |
         v
    Build context with evidence
         |
         v
    Model answers + citation

Pipeline RAG cơ bản thường gồm: chunking, embedding, retrieval, context assembly và answer. Hệ thống production có thể thêm reranking, citation checker và evaluation.

![RAG pipeline flow](./assets/07-rag-pipeline.svg)

## 4. Ví dụ trong sản phẩm thật

Trong OVTeleport, AI Mentor có thể dùng RAG để trả lời dựa trên lesson hiện tại, glossary và exercise. Document Q&A dùng RAG để trả lời từ tài liệu nội bộ. Coding agent có thể retrieve architecture docs trước khi đề xuất sửa code.

Một câu trả lời RAG tốt nên nói rõ phần nào đến từ tài liệu, phần nào là gợi ý suy luận. Nếu tài liệu không đủ, hệ thống nên nói thiếu evidence thay vì bịa.

## 5. Lỗi hiểu nhầm thường gặp

- **RAG loại bỏ hallucination hoàn toàn.** Không. Nó chỉ giảm rủi ro nếu retrieval và prompt tốt.
- **RAG giống fine-tuning.** Không. RAG lấy dữ liệu lúc inference; fine-tuning thay đổi behavior của model.
- **Top-k càng cao càng tốt.** Không hẳn. Nhiều chunk hơn có thể thêm noise.
- **Citation tự sinh là đủ.** Citation phải trỏ về source thật.

## 6. Khi nào cần quan tâm topic này?

- Khi câu trả lời cần dựa trên tài liệu riêng.
- Khi dữ liệu thay đổi thường xuyên.
- Khi cần citation hoặc evidence.
- Khi model base không biết domain của bạn.

## 7. Liên hệ sang bài tiếp theo

RAG giúp model tìm tài liệu. **Tool Calling** đi xa hơn: model có thể yêu cầu hệ thống gọi function, API hoặc công cụ thật.
