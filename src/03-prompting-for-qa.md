---
title: "Cách viết prompt cho QA/QC"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "Prompting"
  - "Structured Output"
  - "QA Workflow"
prerequisites:
  - "Token và Context Window cho QA/QC"
next:
  - "Phân tích requirement bằng AI"
---

# Cách viết prompt cho QA/QC

## Mục tiêu bài học

Prompt tốt giúp AI tạo output có cấu trúc, dễ review và ít tự đoán hơn. Với QA/QC, mục tiêu không phải viết prompt dài, mà là đưa đúng context và yêu cầu output phù hợp workflow.

## 1. Prompt tốt cần gì?

Một prompt tốt cho QA/QC nên có:

- **Role:** AI đóng vai gì.
- **Context:** feature, requirement, màn hình, API hoặc flow liên quan.
- **Task:** cần AI làm gì.
- **Constraint:** giới hạn, assumption, không được bịa.
- **Output format:** bảng, checklist, JSON hoặc bullet.

Công thức dễ nhớ:

```text
Role + Context + Task + Constraints + Output format
```

![QA/QC prompt formula](./assets/03-prompt-formula.svg)

Mẫu ngắn:

```text
Bạn là QA senior.
Hãy phân tích requirement dưới đây.
Nhiệm vụ:
- Tóm tắt feature.
- Tìm điểm mơ hồ.
- Gợi ý câu hỏi cho PO/BA.
- Đề xuất test scenarios chính.

Chỉ dựa trên requirement được cung cấp. Nếu thiếu thông tin, ghi rõ "Cần làm rõ".

Requirement:
[paste requirement đã ẩn dữ liệu nhạy cảm]
```

## 2. Prompt chưa tốt

```text
Viết test case cho màn hình login.
```

Vấn đề:

- Không có requirement.
- Không biết platform.
- Không biết login bằng email, phone, SSO hay OTP.
- Không có output format.
- Không có rule bảo mật hoặc validation.

## 3. Prompt tốt hơn

```text
Bạn là QA engineer cho web app.
Hãy tạo test case cho login bằng email/password.

Context:
- User nhập email và password.
- Email phải đúng format.
- Password tối thiểu 8 ký tự.
- Sai password 5 lần thì khóa tài khoản 15 phút.
- Có checkbox Remember me.

Output dạng bảng:
ID | Scenario | Steps | Test data | Expected result | Priority

Bao gồm happy path, negative path, boundary và security cases.
Nếu có assumption, ghi ở cuối.
```

Điểm khác biệt:

- Có platform và rule cụ thể.
- Có loại case cần bao phủ.
- Có format để QA/QC dễ review.
- Có yêu cầu ghi assumption.

## 4. Cách yêu cầu AI không bịa

Dùng các câu sau trong prompt:

```text
Chỉ dựa trên thông tin được cung cấp.
Không tự thêm business rule nếu requirement không nói.
Nếu thiếu thông tin, ghi vào mục "Cần làm rõ".
Phân biệt rõ "Test case chắc chắn" và "Test case dựa trên assumption".
```

## 5. Cách yêu cầu output dễ review

Nên yêu cầu bảng có cột rõ:

```text
ID | Type | Scenario | Steps | Test data | Expected result | Priority | Notes
```

Hoặc checklist:

```text
- [ ] Happy path
- [ ] Required field validation
- [ ] Boundary value
- [ ] Permission
- [ ] Error handling
- [ ] Audit/logging nếu có
```

## 6. Quy trình prompt 3 bước

1. Yêu cầu AI phân tích requirement và hỏi lại điểm mơ hồ.
2. Sau khi bổ sung thông tin, yêu cầu AI tạo test scenarios.
3. Cuối cùng mới yêu cầu AI viết test case chi tiết.

Cách này tốt hơn việc yêu cầu AI viết test case ngay từ đầu khi requirement còn thiếu.

## 7. Prompt chống output chung chung

Nếu AI trả lời quá chung, dùng prompt follow-up:

```text
Output vẫn còn chung.
Hãy viết lại theo rule cụ thể trong requirement.
Mỗi scenario phải có expected result kiểm chứng được.
Không dùng câu như "hoạt động đúng" hoặc "hiển thị phù hợp".
```

## 8. Prompt yêu cầu AI tự kiểm tra output

```text
Hãy review lại output vừa tạo.
Kiểm tra:
- Có rule nào tự bịa không?
- Có expected result nào mơ hồ không?
- Có scenario trùng lặp không?
- Có missing case quan trọng không?

Trả về bảng: Issue | Why it matters | Suggested fix.
```
