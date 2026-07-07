# Token trong AI là gì?

> Tài liệu thuộc nhóm **AI Foundations**  
> Chủ đề: **Token**  
> Mục tiêu: Giải thích dễ hiểu token là gì, token khác gì với từ vựng, và vì sao token quan trọng khi làm việc với AI, LLM, RAG và AI Agent.

---

## 1. Hiểu ngắn gọn

**Token** là đơn vị nhỏ mà mô hình AI dùng để đọc, hiểu và tạo nội dung.

Có thể hiểu đơn giản:

```text
Token = mảnh nhỏ của ngôn ngữ mà AI dùng để xử lý
```

Token có thể là:

- Một từ
- Một phần của từ
- Một dấu câu
- Một khoảng trắng
- Một ký tự đặc biệt
- Một phần của code
- Một đoạn ký hiệu trong JSON, Markdown, XML, HTML...

Ví dụ:

```text
Tôi muốn học AI
```

Có thể được chia thành các token như:

```text
Tôi | muốn | học | AI
```

Nhưng không phải lúc nào **1 từ = 1 token**.

---

## 2. Có thể hiểu token là “từ vựng” không?

Có thể hiểu **gần giống từ vựng**, nhưng không hoàn toàn chính xác.

Cách hiểu đúng hơn:

```text
Từ vựng = cách con người nhìn ngôn ngữ
Token = cách AI bẻ nhỏ ngôn ngữ để tính toán
```

Ví dụ với con người:

```text
unbelievable
```

Ta xem đây là một từ.

Nhưng AI có thể tách thành:

```text
un | believable
```

Lúc này, **một từ có thể thành nhiều token**.

Ví dụ khác:

```text
AI-powered
```

Có thể được tách thành:

```text
AI | - | powered
```

Vì vậy, token không nên hiểu cứng là “một từ”.  
Nên hiểu là **mảnh dữ liệu ngôn ngữ**.

---

## 3. Ví dụ token trong tiếng Việt

Với câu:

```text
Tôi thích học trí tuệ nhân tạo.
```

Con người có thể nhìn thành các từ:

```text
Tôi | thích | học | trí tuệ nhân tạo
```

Nhưng AI có thể tách khác:

```text
Tôi | thích | học | trí | tuệ | nhân | tạo | .
```

Hoặc với một số tokenizer khác, tiếng Việt có dấu có thể bị chia nhỏ hơn nữa.

Điều quan trọng là:

```text
Token phụ thuộc vào tokenizer của từng model
```

Mỗi nhà cung cấp hoặc mỗi dòng model có thể có cách tách token khác nhau.

---

## 4. Token trong code

Token không chỉ dùng cho văn bản tự nhiên.  
Khi AI đọc code, code cũng được chia thành token.

Ví dụ:

```ts
const userName = "OVTeleport";
```

AI có thể chia thành nhiều token như:

```text
const | user | Name | = | " | OV | Teleport | " | ;
```

Thực tế cách tách có thể khác, nhưng ý chính là:

```text
AI không đọc nguyên file code như con người.
AI đọc code dưới dạng chuỗi token.
```

Vì vậy, khi gửi nhiều file code vào AI, số token có thể tăng rất nhanh.

---

## 5. Input token và output token

Khi làm việc với AI, thường có hai loại token chính:

```text
Input token  = nội dung gửi vào AI
Output token = nội dung AI sinh ra
```

### Input token gồm những gì?

Input token có thể bao gồm:

- Câu hỏi của người dùng
- System prompt
- Lịch sử hội thoại
- Nội dung file
- Log
- Kết quả tool call
- Tài liệu RAG truy xuất được
- Code context
- Metadata
- Instruction cho agent

Ví dụ:

```text
User prompt + system prompt + file code + log + tool results = input token
```

### Output token gồm những gì?

Output token là phần AI trả lời lại, ví dụ:

- Câu trả lời
- Đoạn code được sinh ra
- Kế hoạch sửa lỗi
- Summary
- Markdown document
- JSON response
- Tool call argument

![Token flow](./assets/01-token-flow.svg)

---

## 6. Token ảnh hưởng đến chi phí

Phần lớn nhà cung cấp AI tính phí dựa trên số lượng token.

Công thức dễ hiểu:

```text
Chi phí AI ≈ input token + output token
```

Nếu bạn gửi prompt ngắn, chi phí thấp.  
Nếu bạn gửi toàn bộ source code, log dài, lịch sử chat dài, chi phí tăng.

Ví dụ ước lượng:

```text
Một đoạn log 100.000 ký tự có thể khoảng 20.000 - 30.000 token
```

Đây chỉ là ước lượng.  
Số token thực tế phụ thuộc vào ngôn ngữ, nội dung và tokenizer.

---

## 7. Token ảnh hưởng đến Context Window

**Context Window** là giới hạn số token mà AI có thể nhìn thấy trong một lần xử lý.

Ví dụ một model có context window 128k token nghĩa là tổng các phần sau không nên vượt quá giới hạn đó:

```text
System prompt
+ Developer instruction
+ User prompt
+ Chat history
+ File context
+ Tool results
+ RAG documents
+ Output dự kiến
```

Nếu vượt quá context window, có thể xảy ra các vấn đề:

- Không gửi được request
- AI mất bớt ngữ cảnh cũ
- AI bỏ sót thông tin quan trọng
- AI trả lời kém chính xác
- Chi phí tăng cao
- Tốc độ xử lý chậm

---

## 8. Không phải cứ nhiều token là tốt

Một hiểu nhầm phổ biến:

```text
Gửi càng nhiều context thì AI càng thông minh
```

Thực tế không hẳn vậy.

Nếu gửi quá nhiều thông tin không liên quan, AI có thể bị “loãng context”.

Ví dụ khi audit một module code, nếu gửi toàn bộ project:

```text
src/
docs/
logs/
node_modules/
test-output/
dist/
cache/
```

AI có thể bị nhiễu bởi nhiều dữ liệu không cần thiết.

Cách tốt hơn:

```text
Gửi đúng file liên quan
Gửi đúng log liên quan
Gửi đúng stack trace
Gửi đúng yêu cầu
Gửi summary thay vì raw output quá dài
```

Mục tiêu là:

```text
Không phải gửi nhiều nhất.
Mà là gửi đúng nhất.
```

---

## 9. Token và AI Agent

Với AI Agent như coding agent, token càng quan trọng hơn.

Một agent thường không chỉ nhận câu hỏi của người dùng.  
Nó còn nhận thêm:

- System prompt
- Memory
- Project structure
- File content
- Tool call history
- Terminal output
- Search result
- Git diff
- Test result
- Error log
- Previous reasoning summary

Nếu không kiểm soát tốt, agent có thể tốn rất nhiều token.

Ví dụ một agent coding có thể gửi:

```text
User request
+ system prompt
+ project map
+ 5 file source code
+ terminal output
+ test result
+ previous tool results
```

Mỗi vòng như vậy đều tốn input token.

Nếu agent chạy 10 vòng, chi phí có thể tăng rất nhanh.

---

## 10. Token trong OVTeleport Agent

Với OVTeleport Agent, có thể hiểu:

```text
Token = tài nguyên xử lý của AI
```

Nếu OVTeleport gửi quá nhiều dữ liệu vào model, hệ quả là:

- Chạy chậm
- Tốn tiền
- Dễ vượt context
- Dễ loãng thông tin
- AI khó tập trung vào task chính
- Renderer có thể bị dài dòng
- Tool result chiếm quá nhiều context

Vì vậy OVTeleport nên có chiến lược quản lý token.

---

## 11. Các kỹ thuật giảm token cho AI Agent

### 11.1 Context Filtering

Chỉ chọn phần context thật sự liên quan.

Ví dụ user yêu cầu:

```text
Audit module pick2light
```

Agent không nên đọc toàn bộ project ngay từ đầu.  
Nên ưu tiên:

```text
- File liên quan đến pick2light
- Route liên quan
- Service liên quan
- Test liên quan
- Log lỗi liên quan
- Git diff gần nhất nếu có
```

---

### 11.2 Tool Output Summarization

Không nên đưa toàn bộ output dài vào model.

Ví dụ terminal output dài 50.000 dòng.  
Agent nên tóm tắt:

```text
Command: pnpm test
Result: failed
Main error: Cannot find module pick2light/service
Affected files:
- src/modules/pick2light/index.ts
- src/modules/pick2light/service.ts
```

Sau đó chỉ giữ phần lỗi quan trọng.

---

### 11.3 File Selection

Không gửi toàn bộ file nếu chỉ cần một đoạn.

Ví dụ lỗi nằm ở function `createPickTask`, agent chỉ cần:

```text
- Function createPickTask
- Type liên quan
- Test fail liên quan
- Import/export liên quan
```

Không nhất thiết gửi cả file 2.000 dòng.

---

### 11.4 Evidence Map

Agent nên lưu bản đồ bằng chứng:

```text
Issue A:
- Evidence: test failed ở file X
- Evidence: function Y thiếu validate
- Evidence: log báo null pointer
- Candidate fix: thêm guard condition
```

Cách này giúp agent không phải đọc lại toàn bộ context nhiều lần.

---

### 11.5 Working Memory

Agent nên có bộ nhớ làm việc ngắn hạn:

```text
Current goal
Files inspected
Findings
Decisions made
Next step
```

Nhờ đó mỗi vòng xử lý không cần nhét lại toàn bộ lịch sử thô.

---

### 11.6 Semantic Cache

Nếu cùng một đoạn code, tài liệu hoặc log đã được phân tích trước đó, agent có thể tái sử dụng summary hoặc embedding.

Ví dụ:

```text
File A chưa đổi → dùng lại summary cũ
File B đã đổi → phân tích lại
```

Điều này giúp giảm input token.

---

## 12. Token và RAG

Trong RAG, hệ thống thường làm như sau:

```text
User hỏi
→ hệ thống tìm tài liệu liên quan
→ lấy vài đoạn phù hợp
→ gửi các đoạn đó vào AI
→ AI trả lời dựa trên tài liệu
```

Các đoạn tài liệu được gửi vào model cũng tính là input token.

Vì vậy RAG tốt không phải là lấy thật nhiều tài liệu.  
RAG tốt là lấy đúng đoạn cần thiết.

Ví dụ không tốt:

```text
Gửi 30 trang tài liệu vào model
```

Ví dụ tốt hơn:

```text
Tìm đúng 3-5 đoạn liên quan nhất
Gửi kèm nguồn
Yêu cầu AI trả lời dựa trên bằng chứng
```

---

## 13. Token và Prompt Design

Prompt càng dài thì càng tốn token.  
Nhưng prompt quá ngắn lại có thể thiếu chỉ dẫn.

Cần cân bằng:

```text
Đủ rõ để AI hiểu việc cần làm
Đủ ngắn để không lãng phí token
Đủ cấu trúc để AI làm đúng
```

Ví dụ prompt chưa tốt:

```text
Fix all
```

Prompt tốt hơn:

```text
Audit module pick2light, xác định lỗi chính, đưa evidence theo file/dòng, sau đó sửa các lỗi có bằng chứng rõ ràng. Không rewrite toàn bộ nếu không cần.
```

Prompt tốt giúp tiết kiệm token vì agent ít phải hỏi lại, ít đi sai hướng.

---

## 14. Công thức tư duy về token

Có thể nhớ bằng công thức:

```text
Token Cost = Context đưa vào + Câu trả lời sinh ra + Số vòng lặp agent
```

Với agent coding:

```text
Tổng chi phí ≈ mỗi vòng gọi model × số token mỗi vòng
```

Muốn giảm chi phí:

```text
Giảm token mỗi vòng
Giảm số vòng lặp sai
Giảm tool output thô
Tăng khả năng chọn đúng context
Tăng cache
Tăng summary
```

---

## 15. Checklist quản lý token cho AI Agent

Khi thiết kế AI Agent, nên kiểm tra:

- Agent có gửi quá nhiều file không?
- Tool output có được tóm tắt không?
- Log dài có bị nhét nguyên vào prompt không?
- Agent có đọc lại cùng một file nhiều lần không?
- Có cache summary cho file chưa đổi không?
- Có giới hạn token cho mỗi tool result không?
- Có ranking file/context trước khi gửi không?
- Có phân biệt context quan trọng và context phụ không?
- Có summary sau mỗi phase không?
- Có loại bỏ thông tin cũ không còn liên quan không?

---

## 16. Ví dụ dễ nhớ

Hãy tưởng tượng AI là một người đang đọc tài liệu, nhưng mỗi lần đọc đều tốn tiền theo số chữ.

Nếu bạn đưa cho người đó:

```text
1 trang đúng trọng tâm
```

Họ sẽ hiểu nhanh, rẻ và chính xác hơn.

Nếu bạn đưa:

```text
500 trang lẫn lộn
```

Họ có thể vẫn đọc được, nhưng:

- Mất thời gian hơn
- Tốn tiền hơn
- Dễ bỏ sót điểm quan trọng hơn
- Dễ trả lời lan man hơn

Token chính là cách đo lượng tài liệu mà AI phải đọc và viết.

---

## 17. Kết luận

Token là một khái niệm nền tảng khi học AI.

Có thể nhớ ngắn gọn:

```text
Token là mảnh nhỏ của ngôn ngữ mà AI dùng để xử lý.
Token không nhất thiết là một từ.
Token ảnh hưởng đến chi phí, tốc độ, context window và chất lượng trả lời.
```

Với hệ thống AI Agent như OVTeleport, quản lý token tốt là yếu tố rất quan trọng để:

- Giảm chi phí
- Tăng tốc độ
- Tăng chất lượng suy luận
- Tránh loãng context
- Xử lý project lớn tốt hơn
- Làm nền tảng cho Knowledge OS sau này

---

## 18. Câu hỏi ôn tập

1. Token có phải luôn luôn là một từ không?
2. Input token và output token khác nhau như thế nào?
3. Vì sao gửi quá nhiều context có thể làm AI trả lời kém hơn?
4. Context window là gì?
5. Với coding agent, vì sao tool output cần được tóm tắt?
6. Semantic cache giúp giảm token như thế nào?
7. RAG tốt nên lấy nhiều tài liệu hay lấy đúng tài liệu?

---

## 19. Ghi nhớ cuối cùng

```text
Token không phải là “từ” theo nghĩa con người.
Token là đơn vị tính toán của AI.
```

Với người mới học, có thể hiểu:

```text
Token ≈ mảnh từ vựng
```

Với người thiết kế hệ thống AI, nên hiểu sâu hơn:

```text
Token = tài nguyên context + tài nguyên chi phí + tài nguyên suy luận
```
