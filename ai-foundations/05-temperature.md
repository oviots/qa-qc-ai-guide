---
title: "Temperature"
section: "AI Foundations"
level: "Beginner"
estimatedTime: "15 minutes"
skills:
  - "Generation Control"
  - "Determinism"
  - "Task Configuration"
prerequisites:
  - "Model"
  - "Prompt"
next:
  - "Embedding"
---

# Temperature

## 1. Khái niệm ngắn gọn

Temperature là tham số điều chỉnh mức độ ngẫu nhiên khi model sinh câu trả lời. Temperature thấp làm output ổn định và dễ đoán hơn. Temperature cao làm output đa dạng hơn.

Temperature không làm model thông minh hơn. Nó chỉ thay đổi cách model chọn câu chữ tiếp theo khi có nhiều khả năng hợp lý.

## 2. Vì sao quan trọng?

Nếu bạn đang trích xuất JSON, chấm rubric hoặc trả lời dựa trên tài liệu, bạn thường muốn output ổn định. Nếu bạn đang brainstorm ý tưởng bài tập, bạn có thể muốn nhiều phương án khác nhau.

Temperature giúp bạn chọn sắc thái đó cho từng workflow. Nó cũng giúp debug: nếu cùng một prompt mà mỗi lần trả lời rất khác nhau, temperature có thể là một nguyên nhân.

## 3. Giải thích dễ hiểu

Temperature thấp giống làm theo checklist: chắc, gọn, ít bất ngờ. Temperature cao giống brainstorm: nhiều ý hơn, nhưng dễ lệch hơn.

Không ai muốn brainstorm khi cần trích số hóa đơn ra JSON. Nhưng nếu đang tìm 20 ý tưởng mini project, output quá cứng cũng không tốt.

Minh họa:

    Temperature thấp  -> ổn định, hợp JSON / RAG / review
    Temperature vừa   -> tự nhiên, hợp giải thích bài học
    Temperature cao   -> đa dạng, hợp brainstorm ý tưởng

Trong production, nên cấu hình temperature theo task, không dùng một giá trị cho mọi feature.

![Temperature policy flow](./assets/05-temperature-policy.svg)

## 4. Ví dụ trong sản phẩm thật

Trong OVTeleport, AI Lab Review nên dùng temperature thấp để feedback nhất quán. AI Mentor giải thích bài có thể dùng mức vừa thấp để câu trả lời tự nhiên hơn. Exercise Generator có thể dùng cao hơn khi cần nhiều ý tưởng, rồi dùng một bước review ổn định để chọn lọc.

Coding agent thường nên dùng temperature thấp cho action selection, vì gọi nhầm tool hoặc đổi hướng quá nhiều sẽ tốn thời gian và khó debug.

## 5. Lỗi hiểu nhầm thường gặp

- **Temperature cao làm model giỏi hơn.** Không. Nó chỉ làm output đa dạng hơn.
- **Temperature thấp bảo đảm đúng tuyệt đối.** Không. Prompt/context/model vẫn có thể sai.
- **Mọi task nên dùng cùng một temperature.** Mỗi workflow cần cấu hình riêng.
- **Creative task lúc nào cũng cần rất cao.** Nếu vẫn cần format, quá cao sẽ khó kiểm soát.

## 6. Khi nào cần quan tâm topic này?

- Khi output thay đổi quá nhiều giữa các lần chạy.
- Khi cần JSON hoặc format chặt.
- Khi cần sinh nhiều ý tưởng.
- Khi agent chọn tool không ổn định.

## 7. Liên hệ sang bài tiếp theo

Temperature nói về cách model sinh câu trả lời. **Embedding** nói về cách hệ thống tìm đúng thông tin trước khi trả lời.
