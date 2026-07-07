---
title: "Quy trình áp dụng trong team"
section: "QA/QC AI Guide"
level: "Beginner"
estimatedTime: "20 minutes"
skills:
  - "Team Process"
  - "AI Governance"
  - "Quality Review"
prerequisites:
  - "AI cho automation QA"
next: []
---

# Quy trình áp dụng trong team

## Mục tiêu bài học

Bài này giúp team biến việc dùng AI từ hành động cá nhân thành quy trình có kiểm soát: có rule bảo mật, có review, có template dùng chung và có cách đo hiệu quả.

![Team rollout flow](./assets/10-team-rollout-flow.svg)

## 1. Mục tiêu

Team dùng AI để tăng tốc công việc QA/QC nhưng vẫn giữ chuẩn chất lượng, bảo mật và khả năng kiểm chứng.

## 2. Quy trình đề xuất

1. QA/QC đọc requirement và xác định phần cần AI hỗ trợ.
2. Mask dữ liệu nhạy cảm trước khi đưa vào AI.
3. Dùng prompt template phù hợp.
4. Review output AI theo checklist.
5. Chỉnh sửa thành artifact cuối cùng: test case, checklist, bug report hoặc script.
6. Nếu output ảnh hưởng release, cần QA lead review.

Quy tắc quan trọng:

```text
Không commit hoặc publish artifact do AI tạo nếu chưa có người review.
```

## 3. Artifact nên lưu lại

- Prompt tốt đã dùng.
- Output AI đã được chỉnh sửa.
- Test case/checklist cuối cùng.
- Câu hỏi đã gửi PO/BA.
- Lesson learned nếu AI bỏ sót case quan trọng.

## 4. Khi nào cần QA lead review?

- Test plan cho feature lớn.
- Test case cho payment, permission, security, data deletion.
- Bug severity cao.
- Automation code chạy trong CI.
- Prompt dùng dữ liệu gần production.

## 5. Cách tổ chức prompt library

Nên lưu prompt theo nhóm:

- Requirement review.
- Test case design.
- Edge case.
- Bug report.
- Log analysis.
- Automation review.
- Release checklist.

Mỗi prompt nên có owner, ngày cập nhật và ví dụ output tốt.

## 6. Đo hiệu quả

Có thể theo dõi:

- Thời gian viết test case trước/sau.
- Số bug missed.
- Số test case bị reject khi review.
- Thời gian viết bug report.
- Số prompt template được tái sử dụng.

## 7. Definition of Done cho AI-assisted QA artifact

- Không chứa dữ liệu nhạy cảm.
- Không có rule AI tự bịa mà chưa xác nhận.
- Expected result rõ ràng.
- Priority/risk hợp lý.
- Được QA/QC review.
- Với automation: code đã chạy pass hoặc có ghi chú rõ vì sao chưa chạy.

## 8. Gợi ý rollout

1. Tuần 1: training 60-90 phút, dùng example thật đã mask.
2. Tuần 2: áp dụng cho requirement review và test scenario.
3. Tuần 3: áp dụng cho bug report/log summary.
4. Tuần 4: review hiệu quả và chuẩn hóa prompt library.
