---
title: "Phân tích requirement bằng AI"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "Requirement Analysis"
  - "Acceptance Criteria"
  - "Clarifying Questions"
prerequisites:
  - "Cách viết prompt cho QA/QC"
next:
  - "Thiết kế test case bằng AI"
---

# Phân tích requirement bằng AI

## Mục tiêu bài học

Requirement analysis là bước AI hỗ trợ rất tốt, nhưng cũng dễ sai nếu QA/QC để AI tự suy luận quá nhiều. Mục tiêu là dùng AI để tìm điểm mơ hồ nhanh hơn, không dùng AI để thay PO/BA định nghĩa rule.

![Requirement to test flow](./assets/04-requirement-to-test-flow.svg)

## 1. AI giúp gì ở bước requirement?

AI có thể hỗ trợ:

- Tóm tắt requirement dài.
- Tách user flow chính.
- Tìm acceptance criteria còn thiếu.
- Tìm điểm mơ hồ hoặc mâu thuẫn.
- Gợi ý câu hỏi cho PO/BA.
- Đề xuất test scenario ban đầu.

Nên dùng bài này khi:

- Requirement dài hoặc nhiều rule.
- Acceptance criteria chưa rõ.
- Feature có nhiều role, trạng thái hoặc validation.
- QA cần chuẩn bị câu hỏi trước refinement/kickoff.

## 2. Prompt phân tích requirement

```text
Bạn là QA senior.
Hãy phân tích requirement dưới đây.

Output gồm:
1. Tóm tắt feature trong 5 bullet.
2. User flow chính.
3. Business rules được nêu rõ.
4. Điểm mơ hồ/cần làm rõ.
5. Câu hỏi nên hỏi PO/BA.
6. Test scenario cấp cao.

Không tự bịa rule. Nếu thiếu thông tin, ghi "Cần làm rõ".

Requirement:
[paste requirement]
```

Nếu requirement rất dài, hãy dùng bài [Token và Context Window cho QA/QC](./02-token-context-window.md) để chia nhỏ trước.

## 3. Những điểm QA nên yêu cầu AI kiểm tra

- Field nào required/optional?
- Validation rule là gì?
- Permission theo role?
- Error message cần hiển thị thế nào?
- Data có được lưu/cập nhật/xóa không?
- Có audit log không?
- Có notification/email/webhook không?
- Có giới hạn số lần retry không?
- Có trạng thái pending/failed/canceled không?
- Có ảnh hưởng backward compatibility không?

Có thể thêm vào prompt:

```text
Hãy kiểm tra riêng các nhóm: validation, permission, state transition, integration, notification, audit log, error handling.
```

## 4. Output AI cần được review lại

Khi AI đưa ra danh sách điểm mơ hồ, QA/QC cần:

- Xóa câu hỏi không liên quan.
- Gộp câu hỏi trùng.
- Ưu tiên câu hỏi ảnh hưởng test scope.
- Gửi câu hỏi rõ ràng cho PO/BA.

Nên phân loại câu hỏi:

| Nhóm | Ví dụ |
| --- | --- |
| Blocking | Không có câu trả lời thì chưa viết test case được |
| Important | Ảnh hưởng coverage hoặc priority |
| Nice to have | Có thể hỏi sau, không chặn test design |

## 5. Ví dụ câu hỏi làm rõ tốt

Thay vì hỏi:

```text
Login lỗi thì sao?
```

Hỏi rõ:

```text
Khi user nhập sai password quá 5 lần, hệ thống có khóa tài khoản không? Nếu có, khóa trong bao lâu và message hiển thị là gì?
```

## 6. Checklist review requirement analysis

- [ ] AI đã tách rule rõ ràng khỏi assumption.
- [ ] Câu hỏi làm rõ có thể gửi cho PO/BA ngay.
- [ ] Có đủ nhóm validation, permission, error handling.
- [ ] Có nhắc đến data/state nếu feature thay đổi dữ liệu.
- [ ] Không có rule AI tự thêm ngoài requirement.
