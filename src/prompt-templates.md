---
title: "Prompt templates"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "20 minutes"
skills:
  - "Prompt Templates"
  - "QA Workflow"
prerequisites: []
next: []
---

# Prompt templates

Các template dưới đây là điểm bắt đầu. Trước khi dùng, hãy thay phần `[paste]` bằng dữ liệu đã mask và thêm context thật của dự án.

![Prompt template map](./assets/prompt-template-map.svg)

## Requirement review

```text
Bạn là QA senior.
Hãy phân tích requirement dưới đây.

Output:
1. Summary trong 5 bullet
2. Business rules
3. Validation/permission rules
4. Ambiguities hoặc conflict
5. Questions for PO/BA
6. High-level test scenarios

Không tự thêm rule ngoài requirement.
Nếu thiếu thông tin, ghi "Cần làm rõ".

Requirement:
[paste]
```

## Test scenario

```text
Bạn là QA engineer.
Tạo test scenarios cho feature dưới đây.

Output dạng bảng:
ID | Area | Scenario | Type | Priority | Notes

Type chỉ dùng: Happy path, Negative, Boundary, Permission, Error handling, Regression.
Không tạo scenario trùng lặp.

Feature:
[paste]
```

## Test case

```text
Bạn là QA engineer.
Từ scenarios dưới đây, viết test case chi tiết.

Output:
Test Case ID | Precondition | Steps | Test data | Expected result | Priority

Yêu cầu:
- Expected result phải cụ thể và kiểm chứng được.
- Không dùng "works correctly".
- Nếu có assumption, ghi ở Notes.

Scenarios:
[paste]
```

## Edge case

```text
Bạn là QA engineer.
Liệt kê edge cases cho feature dưới đây.

Nhóm theo:
- Input validation
- Permission
- State transition
- Network/API failure
- Concurrency
- Large data
- Browser/device
- Security

Feature:
[paste]
```

## Bug report rewrite

```text
Bạn là QA lead.
Viết lại bug report dưới đây.

Output:
- Title
- Environment
- Preconditions
- Steps to reproduce
- Actual result
- Expected result
- Evidence
- Severity suggestion
- Missing information

Không tự kết luận root cause.
Severity chỉ là suggestion và phải nêu lý do.

Draft:
[paste]
```

## Log summary

```text
Bạn là QA engineer.
Tóm tắt log lỗi dưới đây.

Output:
- Main error
- Timestamp
- Service/module
- Request ID
- Evidence
- Need developer check

Không kết luận chắc chắn nếu log chưa đủ.

Log:
[paste masked log]
```

## Automation review

```text
Bạn là Automation QA reviewer.
Review automation test code dưới đây.

Focus:
- Flaky risk
- Locator stability
- Wait strategy
- Assertion quality
- Test data cleanup
- Maintainability

Output:
Issue | Risk | Suggested fix

Code:
[paste]
```

## Release checklist

```text
Bạn là QA lead.
Tạo release QA checklist từ thông tin dưới đây.

Context:
- Feature included:
- Bug fixes:
- Known risks:
- Platforms:

Output nhóm theo:
- Smoke
- Critical path
- Bug fix verification
- Regression focus
- Known issues
- Sign-off criteria

Checklist phải ưu tiên risk cao, không liệt kê quá rộng.
```

## AI output self-review

```text
Hãy review lại output vừa tạo.

Kiểm tra:
- Có rule nào tự bịa không?
- Có assumption nào chưa ghi rõ không?
- Có expected result nào mơ hồ không?
- Có case trùng lặp không?
- Có missing coverage quan trọng không?

Output dạng bảng:
Issue | Why it matters | Suggested fix
```
