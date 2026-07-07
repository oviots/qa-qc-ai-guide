---
title: "FAQ"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "10 minutes"
skills:
  - "AI FAQ"
  - "QA Workflow"
prerequisites: []
next: []
---

# FAQ

![FAQ decision map](./assets/faq-decision-map.svg)

## AI có thay thế QA/QC không?

Không. AI hỗ trợ tạo draft, brainstorm và tóm tắt. QA/QC vẫn chịu trách nhiệm kiểm chứng coverage, expected result và risk.

## Có nên dùng ChatGPT để viết toàn bộ test case không?

Có thể dùng để tạo draft, nhưng không nên dùng nguyên output nếu chưa review. AI dễ thiếu context hoặc tự thêm rule.

## Có được paste requirement nội bộ vào AI không?

Phụ thuộc policy công ty. Nếu chưa rõ, hãy hỏi lead/manager và luôn mask dữ liệu nhạy cảm.

## AI có thể phân tích log production không?

Chỉ khi log đã được mask và policy cho phép. Không paste token, email, phone, user ID thật hoặc dữ liệu khách hàng.

## AI có thể viết automation code không?

Có thể viết draft. Nhưng code phải được review, chỉnh theo framework hiện tại và chạy test trước khi merge.

## Khi AI trả lời sai thì làm gì?

Cung cấp thêm context, yêu cầu AI chỉ ra assumption, hoặc chia task nhỏ hơn. Nếu vẫn không chắc, quay lại requirement, design hoặc nguồn chính thức của dự án.

## Prompt dài hơn có luôn tốt hơn không?

Không. Prompt tốt là prompt có đúng context. Prompt quá dài nhưng lẫn nhiều thông tin không liên quan có thể làm AI trả lời nhiễu hơn.

## Có nên lưu lại prompt đã dùng không?

Nên. Prompt tốt giúp team dùng AI nhất quán hơn. Nhưng chỉ lưu prompt đã được review và không chứa dữ liệu nhạy cảm.

## AI có thể quyết định pass/fail thay QA không?

Không nên. AI có thể hỗ trợ phân tích evidence, nhưng pass/fail cần dựa trên expected result, behavior thật và quyết định của QA/QC.
