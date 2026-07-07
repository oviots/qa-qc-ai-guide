---
title: "Tạo test data và edge case"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "Test Data"
  - "Edge Cases"
  - "Boundary Value"
prerequisites:
  - "Thiết kế test case bằng AI"
next:
  - "Viết bug report và phân tích log"
---

# Tạo test data và edge case

## Mục tiêu bài học

AI rất mạnh ở brainstorming test data và edge case, nhưng QA/QC phải kiểm tra lại với schema, validation thật và policy dữ liệu của dự án.

![Test data matrix](./assets/06-test-data-matrix.svg)

## 1. AI giúp gì?

AI có thể tạo nhanh:

- Dữ liệu hợp lệ/không hợp lệ.
- Boundary value.
- Edge case theo field.
- Combination case.
- Data cho API payload.
- Data cho import CSV/Excel.

Nên dùng AI để tạo danh sách ban đầu, sau đó lọc theo risk và khả năng test trong môi trường hiện tại.

## 2. Prompt tạo test data

```text
Bạn là QA engineer.
Hãy tạo test data cho form dưới đây.

Fields:
- Email: required, valid email format
- Password: required, min 8 chars
- Age: optional, integer, 18-65

Output dạng bảng:
Field | Valid data | Invalid data | Boundary data | Notes
```

Nếu có API contract, thêm:

```text
Hãy tạo thêm JSON payload hợp lệ và không hợp lệ.
Không dùng dữ liệu cá nhân thật.
```

## 3. Prompt tìm edge case

```text
Hãy liệt kê edge cases cho feature sau.

Feature:
[mô tả feature]

Nhóm edge cases theo:
- Input validation
- Permission
- State transition
- Network/API failure
- Concurrency
- Large data
- Browser/device
- Security
```

Với feature có nhiều trạng thái, thêm:

```text
Hãy tạo edge case theo state transition: draft, submitted, approved, rejected, canceled.
```

## 4. Lưu ý với test data

- Không dùng dữ liệu khách hàng thật.
- Không dùng email/số điện thoại thật nếu không cần.
- Không tạo dữ liệu vi phạm chính sách nội bộ.
- Với payment, chỉ dùng sandbox card/token chính thức.
- Với production, luôn hỏi rule trước khi tạo hoặc mutate data.

## 5. QA/QC cần kiểm chứng lại

AI có thể tạo data không đúng format thật của hệ thống. Luôn kiểm tra lại với:

- Database schema.
- API contract.
- Frontend validation.
- Business rule.
- Test environment constraint.

## 6. Ví dụ nhóm test data nên có

| Nhóm | Mục đích |
| --- | --- |
| Valid | Xác nhận flow chính |
| Invalid | Xác nhận validation |
| Boundary | Xác nhận min/max/limit |
| Empty/null | Xác nhận required field |
| Special characters | Xác nhận encoding/sanitization |
| Large data | Xác nhận performance hoặc limit |

## 7. Lỗi thường gặp

- Dùng dữ liệu AI tạo nhưng không kiểm tra format thật.
- Tạo quá nhiều combination không có giá trị.
- Quên dữ liệu cleanup sau test.
- Dùng data thật thay vì synthetic/sandbox data.
