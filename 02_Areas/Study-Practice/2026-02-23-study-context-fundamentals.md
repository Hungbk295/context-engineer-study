---
type: study-note
skill: context-fundamentals
session_date: 2026-02-23
status: reviewed
confidence: 4
tags: [context-engineering, context-fundamentals, study]
---

# Study: Context Fundamentals

## Pre-Study (What I Think I Know)

- Context window = ngữ cảnh hội thoại để agent nhớ
- LLM xem context rồi reason xem phải làm gì tiếp
- Có kinh nghiệm coding với agent

## Key Concepts

### Concept 1: Anatomy of Context (5 thành phần)

- **Definition**: Context gồm 5 thành phần riêng biệt: System Prompts, Tool Definitions, Retrieved Documents, Message History, Tool Outputs
- **Why it matters**: Hiểu rõ từng thành phần giúp tối ưu đúng chỗ. Tool Outputs chiếm tới 83.9% context — nếu không biết thì sẽ tối ưu sai phần
- **Example**: Claude Code load `CLAUDE.md` (system prompt) lúc khởi động, tool definitions luôn ở đầu context, file contents chỉ load khi đọc (retrieved docs)

### Concept 2: Attention Budget

- **Definition**: Cơ chế attention tạo n² relationships giữa n tokens. Càng nhiều token, attention càng "dàn mỏng" — tạo ra giới hạn thực tế nhỏ hơn token limit lý thuyết
- **Why it matters**: Context window 200K không có nghĩa 200K tokens đều hiệu quả. Hiệu suất giảm trước khi đầy
- **Example**: Như bàn học — bày 3 cuốn sách thì dễ tập trung, bày 20 cuốn thì khó tìm đúng trang cần đọc

### Concept 3: Progressive Disclosure

- **Definition**: Load thông tin theo tầng khi cần, không nhồi hết từ đầu. Startup chỉ load tên + mô tả ngắn, khi cần mới load nội dung đầy đủ
- **Why it matters**: Giữ context gọn nhẹ, agent phản hồi nhanh, giảm chi phí token
- **Example**: Khi gọi `/study-session`, agent mới đọc Roadmap → SKILL.md → Reference docs theo thứ tự cần thiết

### Concept 4: Lost-in-the-Middle

- **Definition**: Thông tin ở giữa context bị attention thấp nhất. Đầu và cuối context được "chú ý" nhiều hơn
- **Why it matters**: Phải đặt thông tin quan trọng ở đầu hoặc cuối context, không phải ở giữa
- **Example**: Attention distribution hình chữ U — ████░░░░░░████

### Concept 5: Quality > Quantity

- **Definition**: Context engineering = tìm smallest possible set of high-signal tokens. Informativity over exhaustiveness
- **Why it matters**: Chi phí tăng không tuyến tính, hiệu suất giảm sau ngưỡng. Context lớn ≠ context tốt
- **Example**: Đưa vào 3 file liên quan trực tiếp tốt hơn paste cả codebase

## Notes & Highlights

> "Context engineering means finding the smallest possible set of high-signal tokens that maximize the likelihood of desired outcomes."

> "Tool outputs comprise the majority of tokens in typical agent trajectories, with research showing observations (tool outputs) can reach 83.9% of total context usage."

> "The right altitude balances two failure modes: too specific (brittle) vs too vague (insufficient guidance)."

- System Prompt nên chia section rõ ràng bằng XML tags hoặc Markdown headers
- Context Budgeting: compaction triggers ở 70-80% utilization
- Design cho degradation — giả sử context sẽ suy giảm, đừng hy vọng nó không

## Feynman Explanation

Context Engineering là kỹ thuật quản lý "mặt bàn làm việc" của LLM. Mặt bàn này (context window) chứa 5 thứ: lời dặn dò (system prompt), danh sách công cụ (tool definitions), tài liệu tham khảo (retrieved docs), lịch sử chat (message history), và kết quả thực thi (tool outputs — chiếm phần lớn nhất).

Bàn có giới hạn — không chỉ về kích thước mà còn về khả năng tập trung (attention budget). Càng bày nhiều thứ lên bàn, agent càng khó tập trung, đặc biệt hay quên thứ ở giữa bàn (lost-in-the-middle).

Nên thay vì bày hết, ta chỉ đặt lên bàn cái cần nhất cho việc đang làm (quality > quantity), biết lấy thêm ở đâu khi cần (progressive disclosure), và luôn đặt thứ quan trọng ở đầu hoặc cuối bàn.

## Connections

### Builds On
- Đây là skill nền tảng đầu tiên, không có prerequisite

### Enables
- [[Context Degradation]] — Hiểu cụ thể context hỏng như thế nào
- [[Context Optimization]] — Kỹ thuật tối ưu context
- [[Multi-Agent Patterns]] — Context isolation giữa nhiều agents
- [[Tool Design]] — Tool definitions tương tác với context

### Similar To
- Working memory trong tâm lý học nhận thức
- RAM trong máy tính — giới hạn, cần quản lý, khác với storage (memory systems)

## Open Questions

- [ ] Tool Outputs chiếm 83.9% context — các kỹ thuật cụ thể nào giảm được? → xem [[Context Compression]]
- [ ] Lost-in-the-Middle: ngưỡng cụ thể theo từng model? → xem [[Context Degradation]]
- [ ] Progressive disclosure vs pre-loading: decision boundary chính xác? → xem [[Context Optimization]]
- [ ] Context vs Memory: ranh giới chính xác ở đâu? → xem [[Memory Systems]]

## Review Prompts

1. Kể tên 5 thành phần của context — thành phần nào chiếm nhiều nhất?
2. Attention budget là gì? Tại sao 200K token window không có nghĩa 200K đều hiệu quả?
3. Progressive disclosure hoạt động thế nào? Cho ví dụ thực tế
4. Tại sao thông tin ở giữa context bị "quên"? Nên đặt thông tin quan trọng ở đâu?
5. "Informativity over exhaustiveness" nghĩa là gì trong thực tế?

## Confidence Self-Assessment

- [x] Can explain the core concept (2)
- [x] Can apply with reference (3)
- [x] Can apply from memory (4)
- [ ] Can teach to others (5)
