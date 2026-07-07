---
title: "AI output review checklist"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "15 minutes"
skills:
  - "AI Output Review"
  - "Quality Control"
prerequisites: []
next: []
---

# AI output review checklist

Checklist này dùng trước khi đưa output AI vào artifact chính thức như test case, checklist release, bug report hoặc automation code.

![AI output review gate](./assets/ai-output-review-gate.svg)

## Requirement analysis

- [ ] AI chỉ dựa trên requirement được cung cấp.
- [ ] Có tách rõ rule chắc chắn và assumption.
- [ ] Câu hỏi làm rõ có liên quan test scope.
- [ ] Không bỏ sót permission, validation, error handling.
- [ ] Không tự bịa business rule.

## Test case

- [ ] Có happy path.
- [ ] Có negative path.
- [ ] Có boundary value.
- [ ] Có permission/role nếu feature có phân quyền.
- [ ] Expected result rõ và kiểm chứng được.
- [ ] Test data phù hợp.
- [ ] Không có test case trùng lặp.
- [ ] Priority hợp lý.
- [ ] Có trace về requirement/scenario.
- [ ] Không còn assumption chưa xác nhận trong final version.

## Bug report

- [ ] Title rõ behavior lỗi.
- [ ] Có environment/build.
- [ ] Steps reproduce đủ rõ.
- [ ] Actual và expected result tách riêng.
- [ ] Evidence đầy đủ.
- [ ] Severity dựa trên impact.
- [ ] Không kết luận root cause nếu thiếu evidence.
- [ ] Có frequency hoặc điều kiện reproduce nếu bug không xảy ra luôn.

## Automation

- [ ] Không hard-code credential.
- [ ] Locator ổn định.
- [ ] Không dùng sleep tùy tiện.
- [ ] Assertion rõ.
- [ ] Test data được cleanup.
- [ ] Code đã chạy hoặc có ghi chú chưa chạy.
- [ ] Phù hợp coding convention của project.

## Release/checklist

- [ ] Checklist tập trung vào risk thật.
- [ ] Có smoke/critical path.
- [ ] Có bug fix verification.
- [ ] Có regression quanh module bị ảnh hưởng.
- [ ] Có sign-off criteria.

## Data safety

- [ ] Không có password/token/API key.
- [ ] Không có PII/customer data thật.
- [ ] Log đã được mask.
- [ ] Source code private chỉ được dùng nếu policy cho phép.
