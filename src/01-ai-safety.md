---
title: "Nguyên tắc sử dụng AI an toàn"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "20 minutes"
skills:
  - "AI Safety"
  - "Data Privacy"
  - "QA Responsibility"
prerequisites: []
next:
  - "Token và Context Window cho QA/QC"
---

# Nguyên tắc sử dụng AI an toàn

## Mục tiêu bài học

Sau bài này, QA/QC cần nắm được ba nguyên tắc: không lộ dữ liệu, không tin output AI tuyệt đối và luôn giữ trách nhiệm review chuyên môn.

![AI safety gate](./assets/01-ai-safety-gate.svg)

## 1. AI hỗ trợ, không thay thế QA/QC

AI có thể gợi ý test case, edge case, câu hỏi làm rõ requirement hoặc cách viết bug report. Nhưng AI không biết toàn bộ hệ thống, dữ liệu thật, rule nội bộ và ưu tiên sản phẩm nếu bạn không cung cấp context.

Vì vậy, output AI luôn cần được QA/QC review lại trước khi dùng.

## 2. Không đưa dữ liệu nhạy cảm vào AI

Không gửi các dữ liệu sau vào ChatGPT hoặc AI tool bên ngoài nếu chưa được phép:

- Password, token, API key, secret.
- Dữ liệu khách hàng thật.
- Email, số điện thoại, địa chỉ, CMND/CCCD, thông tin thanh toán.
- Source code private hoặc log production có dữ liệu nhạy cảm.
- Tài liệu nội bộ có NDA hoặc thông tin chưa public.

Nếu cần hỏi AI, hãy ẩn hoặc thay thế dữ liệu trước:

```text
User A -> user_001
real.email@company.com -> user@example.com
sk_live_xxx -> [API_KEY]
Order #928318 -> Order #[ORDER_ID]
```

Nguyên tắc thực tế:

```text
Nếu dữ liệu không được phép gửi cho người ngoài công ty, đừng paste nguyên văn vào AI public.
```

## 3. Không tin output AI tuyệt đối

AI có thể:

- Bịa rule không có trong requirement.
- Bỏ sót edge case quan trọng.
- Tạo test case trùng lặp.
- Viết expected result không kiểm chứng được.
- Đề xuất automation không phù hợp framework hiện tại.

Nguyên tắc kiểm tra:

```text
AI output chỉ là draft.
QA/QC phải đối chiếu lại với requirement, design và behavior thật.
```

## 4. Khi nào nên dùng AI?

Nên dùng AI khi:

- Requirement dài, cần tóm tắt.
- Cần tìm ambiguity hoặc missing acceptance criteria.
- Cần brainstorm edge case.
- Cần draft test case nhanh.
- Cần viết lại bug report cho rõ.
- Cần tạo test data mẫu.
- Cần giải thích log hoặc error message.

Không nên dùng AI như nguồn quyết định duy nhất khi:

- Có tác động bảo mật, thanh toán, dữ liệu cá nhân.
- Requirement còn mơ hồ nhưng chưa hỏi lại PO/BA.
- Bug cần kết luận root cause chính thức.
- Automation liên quan production credential hoặc data thật.

## 5. Ma trận rủi ro nhanh

| Loại dữ liệu/task | Có thể dùng AI? | Điều kiện |
| --- | --- | --- |
| Requirement public hoặc đã được phép chia sẻ | Có | Mask thông tin nhạy cảm nếu có |
| Test case draft | Có | QA/QC review coverage |
| Log staging đã mask | Có | Không có token/PII |
| Log production thô | Không nên | Chỉ dùng khi policy cho phép và đã mask |
| Bug severity cao | Có, để hỗ trợ viết | Không để AI tự quyết severity/root cause |
| Automation code | Có, như draft | Review code và chạy test |

## 6. Quy tắc dùng trong team

- Không paste dữ liệu nhạy cảm vào AI public.
- Luôn ghi assumption nếu AI phải suy luận.
- Với test case do AI hỗ trợ, QA/QC vẫn phải review coverage.
- Với bug report, chỉ dùng AI để cải thiện cách viết, không để AI tự kết luận severity/root cause nếu chưa có evidence.
- Với automation, chỉ dùng code AI tạo như draft, phải review và chạy test.

## 7. Checklist trước khi dùng AI

- [ ] Đã xác định task cần AI hỗ trợ.
- [ ] Đã mask dữ liệu nhạy cảm.
- [ ] Đã biết output sẽ được review bởi ai.
- [ ] Đã chuẩn bị requirement/log/test data liên quan.
- [ ] Đã thêm yêu cầu "không tự bịa, ghi rõ assumption" vào prompt.
