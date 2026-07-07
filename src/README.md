---
title: "QA/QC AI Guide"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "4 hours"
skills:
  - "AI-assisted QA"
  - "Prompting"
  - "Test Design"
  - "Bug Reporting"
prerequisites: []
next:
  - "AI Foundations"
  - "Test Automation"
---

# QA/QC AI Guide

Tài liệu này hướng dẫn QA/QC sử dụng AI assistant như ChatGPT trong công việc hằng ngày: phân tích requirement, thiết kế test case, tìm edge case, viết bug report, tạo test data, phân tích log và hỗ trợ automation.

Tinh thần chính: **AI tạo draft nhanh hơn, QA/QC quyết định chất lượng cuối cùng.** Không dùng output AI như kết luận chính thức nếu chưa kiểm chứng bằng requirement, hệ thống thật hoặc evidence.

![QA/QC AI learning flow](./assets/00-qa-ai-learning-flow.svg)

## Nguyên tắc lõi

- Không đưa dữ liệu nhạy cảm vào AI nếu chưa được phép.
- Luôn cung cấp context đủ rõ: feature, rule, platform, role, constraint.
- Yêu cầu AI ghi rõ assumption và điểm cần làm rõ.
- Review output AI trước khi đưa vào test case, bug report hoặc automation code.
- Với vấn đề risk cao như payment, permission, security, data deletion, cần QA lead review.

## Lộ trình

Tổng thời lượng giảng chính: **4 giờ**.

| Bài | Nội dung | Thời lượng |
| --- | --- | --- |
| 1 | [Nguyên tắc sử dụng AI an toàn](./01-ai-safety.md) | 20 phút |
| 2 | [Token và Context Window cho QA/QC](./02-token-context-window.md) | 20 phút |
| 3 | [Cách viết prompt cho QA/QC](./03-prompting-for-qa.md) | 25 phút |
| 4 | [Phân tích requirement bằng AI](./04-requirement-analysis.md) | 25 phút |
| 5 | [Thiết kế test case bằng AI](./05-test-case-design.md) | 30 phút |
| 6 | [Tạo test data và edge case](./06-test-data-edge-cases.md) | 25 phút |
| 7 | [Viết bug report và phân tích log](./07-bug-report-log-analysis.md) | 25 phút |
| 8 | [Regression, exploratory và release checklist](./08-regression-exploratory-release.md) | 25 phút |
| 9 | [AI cho automation QA](./09-automation-qa.md) | 25 phút |
| 10 | [Quy trình áp dụng trong team](./10-team-process.md) | 20 phút |

## Tài liệu dùng nhanh

Phụ lục tự học/ôn tập: **45 phút**.

| Tài liệu | Thời lượng |
| --- | --- |
| [Prompt templates](./prompt-templates.md) | 20 phút |
| [AI output review checklist](./ai-output-review-checklist.md) | 15 phút |
| [FAQ](./faq.md) | 10 phút |

Tổng thời lượng nếu học cả phụ lục: **4 giờ 45 phút**.

## Cách học đề xuất

1. Đọc bài 1-3 trước khi dùng AI vào task thật.
2. Với mỗi workflow, copy prompt mẫu và thay bằng context dự án.
3. Review output bằng checklist.
4. Lưu lại prompt tốt để dùng lại trong team.

## Mục tiêu sau khi học

- Biết dùng AI để tăng tốc các bước QA/QC phổ biến.
- Biết prompt sao cho output có cấu trúc và dễ review.
- Biết nhận diện output AI sai, thiếu hoặc tự bịa.
- Biết bảo vệ dữ liệu nhạy cảm khi dùng AI.
- Có bộ template dùng ngay trong dự án.
