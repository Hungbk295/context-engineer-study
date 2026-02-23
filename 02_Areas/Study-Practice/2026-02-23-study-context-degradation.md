---
type: study-note
skill: context-degradation
session_date: 2026-02-23
status: reviewed
confidence: 5
tags: [context-engineering, context-degradation, study]
---

# Study: Context Degradation

## Pre-Study (What I Think I Know)

- Phần context ở giữa sẽ bị nhiễu theo đa số thuật toán
- Model mới đã cải tiến nhưng có vẻ vẫn còn xảy ra lỗi này

## Key Concepts

### Concept 1: 5 Degradation Patterns

- **Definition**: Context hỏng theo 5 cách riêng biệt: Lost-in-Middle, Poisoning, Distraction, Confusion, Clash
- **Why it matters**: Mỗi pattern có nguyên nhân và giải pháp khác nhau — chẩn đoán đúng mới chữa đúng
- **Example**: Agent quên yêu cầu ban đầu (Lost-in-Middle) vs Agent lặp lại sai (Poisoning) — cùng "sai" nhưng cần xử lý khác nhau

### Concept 2: Context Poisoning (Feedback Loop)

- **Definition**: Sai lệch vào context → được dùng để reasoning → tạo output sai mới → lặp lại. Nguy hiểm nhất vì tự nhân lên
- **Why it matters**: Một lần poisoning có thể phá hỏng cả session. Recovery cần truncate hoặc restart
- **Example**: Agent hiểu sai goals section → mọi quyết định sau đều sai → cần rất nhiều effort để undo
- **Cách nhớ**: 🧪 Ăn phải thức ăn hỏng → càng ăn càng bệnh nặng

### Concept 3: Distraction (Step Function)

- **Definition**: Model KHÔNG THỂ skip thông tin irrelevant — phải attend mọi thứ trong context. Chỉ 1 doc không liên quan đã giảm performance
- **Why it matters**: Không phải tỷ lệ thuận mà là step function — có/không distractor tạo khác biệt lớn
- **Example**: 0 distractor = 100%, 1 distractor = 75% ngay lập tức
- **Cách nhớ**: 📡 Đang học mà bật TV → phân tán nhưng kiến thức gốc không sai (khác Poisoning)

### Concept 4: Model-Specific Degradation Thresholds

- **Definition**: Mỗi model có ngưỡng degradation khác nhau: GPT-5.2 (~64K), Claude Opus 4.5 (~100K), Gemini 3 Pro (~500K)
- **Why it matters**: Thiết kế context budget phải dựa trên model cụ thể, không phải token limit quảng cáo
- **Example**: RULER benchmark: chỉ 50% model tuyên bố 32K+ thực sự duy trì hiệu suất ở 32K

### Concept 5: Four-Bucket Approach

- **Definition**: 4 chiến lược xử lý degradation: Write (lưu ra ngoài), Select (lọc đúng thứ cần), Compress (nén giữ signal), Isolate (tách sub-agents)
- **Why it matters**: Framework toàn diện — mỗi bucket giải quyết patterns khác nhau
- **Example**: Isolate = "bật agent lên chạy task rồi tắt" — context không bao giờ quá lớn

## Notes & Highlights

> "Context degradation is not a binary state but a continuum of performance degradation."

> "Even a single irrelevant document in context reduces performance — the effect follows a step function."

> "Shuffled (incoherent) haystacks produce better performance than logically coherent ones."

- Needle-in-haystack test đạt điểm cao ≠ hiểu context dài thật sự
- Claude 4.5 series: ít hallucinate nhất, thường refuse/hỏi lại thay vì bịa
- GPT-5.2 thinking mode: giảm hallucination qua step-by-step verification
- Performance remains stable up to threshold, then degrades rapidly (non-linear)

## Feynman Explanation

Context hỏng theo 5 cách: (1) Lost-in-Middle — quên thông tin ở giữa vì attention hình chữ U, (2) Poisoning — sai lệch tự nhân lên qua feedback loop, nguy hiểm nhất, (3) Distraction — noise cạnh tranh attention, chỉ 1 doc irrelevant đã giảm mạnh, (4) Confusion — áp dụng sai context cho task hiện tại, thường xảy ra khi multi-task, (5) Clash — nhiều thông tin đúng nhưng mâu thuẫn nhau.

Để chống lại, dùng Four-Bucket: Write (lưu context ra file riêng), Select (chỉ inject đúng cái liên quan), Compress (nén thông tin, observation masking), Isolate (mỗi task một sub-agent riêng — bật lên chạy xong rồi tắt).

## Connections

### Builds On
- [[Context Fundamentals]] — Attention budget, progressive disclosure giải thích tại sao degradation xảy ra

### Enables
- [[Context Optimization]] — Kỹ thuật cụ thể để mitigate degradation
- [[Multi-Agent Patterns]] — Isolate bucket → sub-agent architecture
- [[Context Compression]] — Compress bucket → observation masking, compaction
- [[Evaluation]] — Đo lường và phát hiện degradation trong production

### Similar To
- Cognitive overload trong tâm lý học — con người cũng bị "degradation" khi quá tải thông tin
- Signal-to-noise ratio trong truyền thông — distraction = noise, poisoning = corrupted signal

## Open Questions

- [ ] Observation masking cụ thể implement thế nào? → xem [[Context Compression]]
- [ ] Sub-agent isolation patterns chi tiết? → xem [[Multi-Agent Patterns]]
- [ ] Cách đo lường context health trong production? → xem [[Evaluation]]
- [ ] Shuffled context tốt hơn coherent — có ứng dụng thực tế nào không?

## Review Prompts

1. Kể tên 5 degradation patterns — pattern nào tự nhân lên (compounding)?
2. Tại sao chỉ 1 document irrelevant đã giảm performance mạnh?
3. Phân biệt Distraction vs Poisoning — triệu chứng và giải pháp khác nhau thế nào?
4. Four-Bucket approach: mỗi bucket giải quyết patterns nào?
5. Model nào có ngưỡng degradation tốt nhất? Tại sao RULER benchmark quan trọng?

## Confidence Self-Assessment

- [x] Can explain the core concept (2)
- [x] Can apply with reference (3)
- [x] Can apply from memory (4)
- [x] Can teach to others (5)
