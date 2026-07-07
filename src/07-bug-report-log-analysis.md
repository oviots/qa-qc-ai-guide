---
title: "Viết bug report và phân tích log"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "Bug Reporting"
  - "Log Analysis"
  - "Evidence"
prerequisites:
  - "Tạo test data và edge case"
next:
  - "Regression, exploratory và release checklist"
---

# Viết bug report và phân tích log

## Mục tiêu bài học

AI giúp bug report rõ hơn và log dễ đọc hơn, nhưng bug report vẫn phải dựa trên evidence. Không để AI tự kết luận root cause, severity hoặc owner nếu chưa có dữ liệu xác nhận.

![Bug report and log analysis flow](./assets/07-bug-log-flow.svg)

## 1. AI giúp gì với bug report?

AI có thể:

- Viết lại bug report cho rõ ràng.
- Tách actual/expected result.
- Tóm tắt steps to reproduce.
- Gợi ý thông tin còn thiếu.
- Tóm tắt log dài.
- Gợi ý khu vực cần developer kiểm tra.

AI không nên tự kết luận root cause nếu không có evidence.

Nên dùng AI khi bug draft còn rời rạc, steps chưa rõ hoặc log quá dài cần tóm tắt phần liên quan.

## 2. Prompt viết lại bug report

```text
Bạn là QA lead.
Hãy viết lại bug report dưới đây cho rõ ràng và chuyên nghiệp.

Output gồm:
- Title
- Environment
- Preconditions
- Steps to reproduce
- Actual result
- Expected result
- Evidence
- Severity suggestion
- Missing information

Không tự thêm root cause nếu chưa có evidence.

Bug draft:
[paste draft đã ẩn dữ liệu nhạy cảm]
```

Prompt follow-up hữu ích:

```text
Hãy chỉ ra bug report này còn thiếu thông tin gì để developer reproduce nhanh hơn.
Output: Missing info | Why needed | Suggested question.
```

## 3. Prompt tóm tắt log

```text
Bạn là QA engineer.
Hãy đọc log dưới đây và tóm tắt phần liên quan đến lỗi.

Output gồm:
- Error chính
- Timestamp liên quan
- Service/module liên quan
- Request ID nếu có
- Dấu hiệu root cause có evidence
- Phần cần developer kiểm tra thêm

Không kết luận chắc chắn nếu log chưa đủ.

Log:
[paste log đã mask thông tin nhạy cảm]
```

## 4. Bug report tốt cần có

- Title ngắn, rõ behavior lỗi.
- Environment rõ: build, browser, device, account role.
- Steps có thể reproduce.
- Actual result và expected result tách riêng.
- Evidence: screenshot, video, log, request/response.
- Impact hoặc severity suggestion.
- Frequency: always/sometimes/once.

Mẫu title tốt:

```text
[Checkout] Submit order fails with 500 when user applies expired voucher
```

Mẫu title chưa tốt:

```text
Checkout bug
```

## 5. Cẩn thận với severity

AI có thể đánh severity sai nếu không hiểu business impact. QA/QC nên dùng AI để gợi ý, sau đó đối chiếu với severity matrix của team.

## 6. Checklist trước khi gửi bug

- [ ] Steps reproduce đủ rõ.
- [ ] Actual/Expected tách riêng.
- [ ] Có evidence kèm theo.
- [ ] Log đã mask dữ liệu nhạy cảm.
- [ ] Severity có lý do.
- [ ] Không có root cause suy đoán nếu chưa có evidence.
