---
title: "Token và Context Window cho QA/QC"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "20 minutes"
skills:
  - "Token Awareness"
  - "Context Management"
  - "AI-assisted QA"
prerequisites:
  - "Nguyên tắc sử dụng AI an toàn"
next:
  - "Cách viết prompt cho QA/QC"
---

# Token và Context Window cho QA/QC

## Mục tiêu bài học

QA/QC không cần tính token chính xác như engineer, nhưng cần hiểu vì sao prompt quá dài, log quá nhiều hoặc context thiếu rule có thể làm AI trả lời chậm, nhiễu hoặc tự đoán.

![Token and context budget](./assets/02-token-context-budget.svg)

## 1. Token là gì?

Token là đơn vị nhỏ mà AI dùng để đọc và sinh nội dung. Có thể hiểu đơn giản:

```text
Token = mảnh nhỏ của text/code/log mà AI xử lý
```

Một token có thể là:

- Một từ.
- Một phần của từ.
- Một dấu câu.
- Một đoạn code.
- Một phần JSON, HTML, API response hoặc log.

Với QA/QC, token quan trọng vì requirement, test case, log, API response và bug report đều biến thành token khi gửi vào AI.

## 2. Vì sao QA/QC cần hiểu token?

Token ảnh hưởng đến:

- **Chi phí:** input càng dài, chi phí càng cao nếu dùng AI API/tool tính phí.
- **Tốc độ:** log hoặc tài liệu quá dài làm AI trả lời chậm hơn.
- **Chất lượng:** quá nhiều thông tin không liên quan làm AI dễ nhiễu.
- **Giới hạn request:** nếu vượt giới hạn, AI có thể không xử lý hết hoặc mất phần context quan trọng.

Ví dụ không tốt:

```text
Paste toàn bộ requirement 50 trang + toàn bộ log production + toàn bộ test case cũ
```

Cách tốt hơn:

```text
Paste requirement liên quan
Paste log quanh timestamp lỗi
Paste API request/response đã mask dữ liệu nhạy cảm
Nêu rõ mục tiêu QA cần AI hỗ trợ
```

## 3. Context Window là gì?

Context Window là lượng thông tin AI có thể nhìn thấy trong một lần xử lý. Nó gồm:

- System instruction của tool.
- Prompt bạn viết.
- Requirement bạn paste.
- Test case hoặc checklist bạn đưa vào.
- Log/API response.
- Câu trả lời AI đang sinh ra.

AI không tự nhớ chắc chắn thông tin nằm ngoài context hiện tại. Nếu bạn không đưa requirement hoặc rule liên quan vào prompt, AI có thể đoán.

## 4. Context tốt cho QA/QC là gì?

Context tốt là thông tin vừa đủ để AI làm đúng task.

Một context tốt thường có 5 phần:

```text
Feature + platform + business rules + constraint + output format
```

Ví dụ khi nhờ AI viết test case cho login:

```text
Feature: Login bằng email/password
Platform: Web
Rules:
- Email required, đúng format email
- Password required, tối thiểu 8 ký tự
- Sai password 5 lần khóa account 15 phút
- Có Remember me

Task:
Tạo test scenarios dạng bảng.
```

Context xấu:

```text
Viết test case login.
```

Vì thiếu rule, AI sẽ tự đoán.

## 5. Khi phân tích requirement dài

Không nên paste mọi thứ một lần nếu tài liệu quá dài. Có thể chia thành các bước:

1. Yêu cầu AI tóm tắt từng phần.
2. Yêu cầu AI liệt kê business rules.
3. Yêu cầu AI tìm điểm mơ hồ.
4. Sau khi đã rõ context, mới yêu cầu tạo test scenarios.

Prompt mẫu:

```text
Bạn là QA senior.
Tôi sẽ gửi requirement theo từng phần.
Với mỗi phần, hãy trích xuất:
- Business rules
- Validation rules
- Permission rules
- Open questions

Chưa tạo test case cho đến khi tôi nói "DONE".
```

Sau khi gửi xong các phần, dùng prompt kết thúc:

```text
DONE.
Hãy tổng hợp toàn bộ business rules, open questions và test scenarios cấp cao.
Phân biệt rõ thông tin chắc chắn và assumption.
```

## 6. Khi phân tích log dài

Không paste toàn bộ log nếu không cần. Hãy chọn:

- Timestamp quanh thời điểm lỗi.
- Request ID/trace ID nếu có.
- Error stack chính.
- API endpoint liên quan.
- Status code.
- Environment/build.

Prompt mẫu:

```text
Bạn là QA engineer.
Hãy phân tích đoạn log đã được mask dưới đây.

Mục tiêu:
- Tìm error chính.
- Tóm tắt evidence.
- Gợi ý thông tin cần bổ sung vào bug report.

Không kết luận root cause nếu log chưa đủ.

Log:
[paste log liên quan]
```

## 7. Cách giảm token nhưng vẫn đủ context

Nên làm:

- Tóm tắt requirement dài trước khi yêu cầu test case.
- Chỉ paste phần liên quan đến feature đang test.
- Mask dữ liệu nhạy cảm.
- Bỏ log noise.
- Gộp test case cũ thành summary nếu chỉ cần regression idea.
- Yêu cầu AI hỏi lại nếu thiếu thông tin.

Không nên làm:

- Paste toàn bộ tài liệu không chọn lọc.
- Paste nhiều màn hình/API không liên quan.
- Paste toàn bộ log nhiều giờ.
- Dùng prompt quá dài nhưng mục tiêu không rõ.

## 8. Checklist trước khi gửi context vào AI

- [ ] Đã loại bỏ dữ liệu nhạy cảm.
- [ ] Đã nêu rõ task QA cần làm.
- [ ] Đã cung cấp requirement/rule liên quan.
- [ ] Đã bỏ phần không liên quan.
- [ ] Đã yêu cầu AI ghi rõ assumption.
- [ ] Đã yêu cầu output format dễ review.

## 9. Lỗi thường gặp

- Paste quá nhiều tài liệu nhưng không nói AI cần làm gì.
- Paste log dài nhưng thiếu timestamp lỗi.
- Yêu cầu viết test case khi requirement còn thiếu rule.
- Không yêu cầu AI tách assumption khỏi fact.
- Không chỉ định format nên output khó đưa vào test management tool.

## 10. Ghi nhớ

```text
Context tốt không phải là nhiều nhất.
Context tốt là đúng phần AI cần để hỗ trợ QA/QC.
```

Hiểu token và context window giúp QA/QC dùng AI hiệu quả hơn: nhanh hơn, ít nhiễu hơn và giảm rủi ro AI tự đoán.
