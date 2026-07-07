---
title: "AI cho automation QA"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "Automation QA"
  - "Test Code Review"
  - "Debugging"
prerequisites:
  - "Regression, exploratory và release checklist"
next:
  - "Quy trình áp dụng trong team"
---

# AI cho automation QA

## Mục tiêu bài học

AI có thể tăng tốc automation QA, nhưng code AI tạo ra phải được xem như draft. Mục tiêu là dùng AI để gợi ý cấu trúc, locator, assertion và debug, không để AI tự quyết implementation cuối cùng.

![Automation review flow](./assets/09-automation-review-flow.svg)

## 1. AI hỗ trợ automation như thế nào?

AI có thể hỗ trợ:

- Draft test script.
- Gợi ý locator strategy.
- Refactor test code.
- Giải thích test failure.
- Tạo API test payload.
- Viết assertion.
- Tạo helper function.

AI-generated code luôn cần review và chạy test.

Nên cung cấp cho AI:

- Framework đang dùng.
- Coding convention.
- Selector/locator thật nếu có.
- Test data strategy.
- Setup/teardown rule.

## 2. Prompt tạo automation test

```text
Bạn là Automation QA.
Hãy viết test script cho scenario dưới đây.

Framework:
- Playwright
- TypeScript

Scenario:
[mô tả scenario]

Yêu cầu:
- Dùng locator ổn định.
- Có assertion rõ.
- Không hard-code credential.
- Nếu thiếu selector, ghi TODO thay vì tự bịa.
```

Nếu muốn AI viết code tốt hơn, đưa thêm một test mẫu hiện có để nó theo style của repo.

## 3. Prompt debug test failure

```text
Hãy phân tích test failure dưới đây.

Output gồm:
- Lỗi chính
- Nguyên nhân có thể
- Cách kiểm tra thêm
- Đề xuất sửa test hoặc sửa app

Không kết luận chắc chắn nếu log chưa đủ.

Failure log:
[paste log đã mask dữ liệu nhạy cảm]
```

## 4. Prompt review automation code

```text
Bạn là reviewer automation test.
Hãy review đoạn test code dưới đây.

Tập trung vào:
- Flaky risk
- Locator stability
- Wait strategy
- Assertion quality
- Test data cleanup
- Maintainability

Code:
[paste code nếu được phép]
```

## 5. Lưu ý

- Không paste secret hoặc credential.
- Không để AI tự tạo selector không tồn tại.
- Không merge code AI tạo nếu chưa chạy test.
- Không tối ưu quá mức làm test khó đọc.
- Ưu tiên clarity và reliability hơn clever code.

## 6. Checklist review code AI tạo

- [ ] Locator có ổn định không?
- [ ] Có assertion đủ mạnh không?
- [ ] Có phụ thuộc timing/flaky không?
- [ ] Có cleanup test data không?
- [ ] Có hard-code account/password/token không?
- [ ] Có phù hợp convention của project không?
- [ ] Đã chạy test local/CI chưa?
