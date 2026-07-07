---
title: "Thiết kế test case bằng AI"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "30 minutes"
skills:
  - "Test Case Design"
  - "Coverage"
  - "Priority"
prerequisites:
  - "Phân tích requirement bằng AI"
next:
  - "Tạo test data và edge case"
---

# Thiết kế test case bằng AI

## Mục tiêu bài học

AI có thể tạo test case rất nhanh, nhưng test case nhanh chưa chắc đúng. QA/QC cần dùng AI để tạo draft, sau đó chỉnh lại coverage, priority, expected result và test data.

![Test case review flow](./assets/05-test-case-review-flow.svg)

## 1. AI phù hợp với loại test case nào?

AI hữu ích khi tạo draft cho:

- Happy path.
- Negative path.
- Boundary value.
- Required field validation.
- Permission/role cases.
- Error handling.
- State transition.
- Regression checklist.

AI không thay thế được review của QA/QC về risk, priority và behavior thật.

Quy trình nên dùng:

```text
Requirement -> Test scenarios -> Test cases -> QA review -> Final test suite
```

## 2. Prompt tạo test scenario

```text
Bạn là QA engineer.
Từ requirement dưới đây, hãy tạo test scenarios cấp cao.

Output dạng bảng:
ID | Area | Scenario | Type | Priority | Notes

Type chỉ dùng một trong:
Happy path, Negative, Boundary, Permission, Error handling, Regression.

Requirement:
[paste requirement]
```

Test scenario nên được tạo trước test case chi tiết. Nếu nhảy thẳng vào test case, AI thường tạo nhiều case trùng hoặc thiếu coverage tổng quan.

## 3. Prompt tạo test case chi tiết

```text
Từ các test scenarios dưới đây, hãy viết test case chi tiết.

Output dạng bảng:
Test Case ID | Precondition | Steps | Test data | Expected result | Priority

Yêu cầu:
- Mỗi test case có expected result rõ ràng.
- Không tạo test case trùng lặp.
- Nếu thiếu thông tin, ghi vào Notes.

Scenarios:
[paste scenarios]
```

Nếu muốn output dễ import, thêm:

```text
Không dùng bullet trong Steps. Viết steps dạng 1, 2, 3 trong cùng một cell.
Expected result phải cụ thể, không dùng "works correctly".
```

## 4. QA/QC cần review gì?

Sau khi AI tạo test case, kiểm tra:

- Có đúng requirement không?
- Có tự thêm rule không?
- Có thiếu case quan trọng không?
- Expected result có kiểm chứng được không?
- Priority có hợp lý không?
- Có quá nhiều case trùng nhau không?
- Có test data phù hợp không?

Ví dụ expected result chưa tốt:

```text
System displays correct error.
```

Expected result tốt hơn:

```text
System displays "Password must be at least 8 characters" under the Password field and keeps the Submit button disabled.
```

## 5. Nên yêu cầu AI phân nhóm

Prompt tốt:

```text
Hãy nhóm test case theo:
- Functional
- Validation
- Permission
- Error handling
- Regression
```

Việc phân nhóm giúp test suite dễ review và dễ import vào test management tool hơn.

## 6. Prompt yêu cầu AI tìm lỗ hổng coverage

```text
Hãy review danh sách test case dưới đây.
Tìm các lỗ hổng coverage theo nhóm:
- Happy path
- Negative path
- Boundary
- Permission
- Error handling
- Regression

Output: Missing area | Why it matters | Suggested test case.
```

## 7. Definition of Done cho test case do AI hỗ trợ

- [ ] Có trace về requirement hoặc scenario.
- [ ] Expected result cụ thể.
- [ ] Test data rõ.
- [ ] Không có assumption chưa xác nhận trong final test case.
- [ ] Priority/risk đã được QA/QC chỉnh lại.
