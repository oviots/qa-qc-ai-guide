---
title: "Embedding"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "22 minutes"
skills:
  - "Semantic Search"
  - "Vector Representation"
  - "Retrieval Basics"
prerequisites:
  - "Token"
  - "Model"
next:
  - "RAG"
---

# Embedding

## 1. Khái niệm ngắn gọn

Embedding là cách biểu diễn text thành vector số để máy có thể so sánh mức độ liên quan giữa các đoạn nội dung. Nói đơn giản: embedding giúp hệ thống tìm những câu hoặc tài liệu có ý nghĩa gần nhau, ngay cả khi chúng không dùng cùng từ khóa.

Embedding model không viết câu trả lời. Nó chủ yếu giúp search, recommendation, clustering và retrieval.

## 2. Vì sao quan trọng?

Trong sản phẩm AI, người dùng thường hỏi bằng cách khác với cách tài liệu viết. Embedding giúp hệ thống tìm được tài liệu liên quan dù câu chữ không trùng nhau.

Nếu embedding hoặc chunking kém, RAG sẽ lấy nhầm tài liệu. Khi đó model có thể trả lời sai dù prompt nhìn có vẻ ổn.

## 3. Giải thích dễ hiểu

Keyword search tìm chữ giống nhau. Semantic search tìm ý gần nhau.

Ví dụ user hỏi “không đăng nhập được”, nhưng tài liệu viết “reset credential”. Keyword search có thể bỏ lỡ vì không trùng từ. Embedding có thể nhận ra hai nội dung này liên quan đến cùng một vấn đề.

Minh họa:

    Câu hỏi: không đăng nhập được
              |
              v
       tạo embedding vector
              |
              v
    Tìm vector gần nhất
      - reset password
      - account recovery
      - login troubleshooting

Vector database thường được dùng để lưu embedding và tìm các vector gần nhau nhanh hơn trên tập dữ liệu lớn.

![Embedding semantic search flow](./assets/06-embedding-search.svg)

## 4. Ví dụ trong sản phẩm thật

Trong OVTeleport, embedding có thể tìm lesson liên quan đến câu hỏi của học viên hoặc gợi ý bài tiếp theo. Trong RAG chatbot, query được embed rồi so với vector của các chunk tài liệu.

Với code/log, thường cần hybrid search. Error code, path, tên hàm hoặc tên file cần keyword search chính xác; còn câu hỏi mô tả vấn đề có thể dùng semantic search.

## 5. Lỗi hiểu nhầm thường gặp

- **Embedding là memory hoàn chỉnh.** Không. Nó chỉ giúp tìm thông tin gần nghĩa.
- **Semantic search luôn tốt hơn keyword search.** Không đúng với ID, error code hoặc tên hàm.
- **Vector gần nhau nghĩa là câu trả lời đúng.** Chưa đủ; vẫn cần evidence và context tốt.
- **Có vector database là RAG tự tốt.** RAG còn cần chunking, retrieval, reranking và prompt.

## 6. Khi nào cần quan tâm topic này?

- Khi cần search theo ý nghĩa, không chỉ theo từ khóa.
- Khi tài liệu và câu hỏi dùng cách diễn đạt khác nhau.
- Khi build RAG, recommendation hoặc memory retrieval.
- Khi muốn tìm bài học/note/tài liệu liên quan trong Knowledge OS.

## 7. Liên hệ sang bài tiếp theo

Embedding là một viên gạch quan trọng của **RAG**. Bài tiếp theo ghép retrieval và generation thành một pipeline hoàn chỉnh.
