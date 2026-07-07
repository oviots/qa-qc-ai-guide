---
title: "Regression, exploratory và release checklist"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "25 minutes"
skills:
  - "Regression Testing"
  - "Exploratory Testing"
  - "Release Readiness"
prerequisites:
  - "Viết bug report và phân tích log"
next:
  - "AI cho automation QA"
---

# Regression, exploratory và release checklist

## Mục tiêu bài học

Ở giai đoạn cuối sprint/release, AI hữu ích để tạo checklist nhanh. Tuy nhiên checklist AI thường quá rộng hoặc quá chung. QA/QC cần biến nó thành checklist risk-based, phù hợp thay đổi thực tế.

![Regression and release flow](./assets/08-release-checklist-flow.svg)

## 1. AI giúp gì?

AI có thể tạo draft:

- Regression checklist theo feature.
- Exploratory testing charter.
- Release smoke checklist.
- Risk-based test areas.
- Checklist cho bug fix verification.

AI nên hỗ trợ tạo draft, còn QA/QC quyết định phạm vi cuối cùng dựa trên code change, bug history và business risk.

## 2. Prompt tạo regression checklist

```text
Bạn là QA lead.
Hãy tạo regression checklist cho release dưới đây.

Context:
- Feature thay đổi: [mô tả]
- Module bị ảnh hưởng: [module]
- Known risks: [risk]

Output dạng checklist, nhóm theo:
- Smoke
- Core flow
- Validation
- Permission
- Integration
- Regression around impacted areas
```

Nếu có danh sách file/module thay đổi, thêm vào context. AI sẽ gợi ý regression focus tốt hơn.

## 3. Prompt exploratory testing

```text
Hãy tạo exploratory testing charter cho feature sau.

Feature:
[mô tả]

Output gồm:
- Mission
- Areas to explore
- Data to prepare
- Risks
- Notes to capture
- Stop condition
```

## 4. Prompt release checklist

```text
Tạo release QA checklist cho build dưới đây.

Thông tin:
- Feature included:
- Bug fixes:
- Known issues:
- Platforms:

Output gồm:
- Pre-release checks
- Smoke test
- Regression focus
- Rollback/monitoring notes
- Sign-off criteria
```

## 5. QA/QC cần chỉnh lại

Checklist AI tạo thường rộng. QA/QC cần:

- Cắt bớt item không liên quan.
- Ưu tiên risk cao.
- Thêm case dựa trên bug history.
- Đánh dấu owner và deadline nếu dùng cho release thật.

## 6. Checklist release nên có

- [ ] Smoke test pass.
- [ ] Critical path pass.
- [ ] Bug fix verification done.
- [ ] Regression focus areas covered.
- [ ] Known issues documented.
- [ ] Rollback/monitoring notes ready nếu release có risk.

## 7. Lỗi thường gặp

- Dùng checklist AI quá rộng làm tốn thời gian.
- Không ưu tiên critical path.
- Không kiểm tra lại bug cũ quanh module bị ảnh hưởng.
- Không ghi rõ sign-off criteria.
