# PRD 4-Layer Architecture — Context → Scope → Blueprint → Execution

## Core Insight

Một PRD tốt không phải danh sách phẳng các sections — nó có **cấu trúc phân tầng** (layered architecture) giống chính phần mềm nó mô tả. Mỗi tầng phục vụ một đối tượng ưu tiên và trả lời một câu hỏi cốt lõi khác nhau.

---

## 4 Tầng

```
┌──────────────────────────────────────┐
│  TẦNG 1: CONTEXT (Bối cảnh)         │  → Trả lời: TẠI SAO?
│  Ai đọc cũng hiểu bối cảnh          │  → Đối tượng: PM, Stakeholder, AI
│  Problem · Users · Goals             │
├──────────────────────────────────────┤
│  TẦNG 2: SCOPE (Phạm vi)            │  → Trả lời: CÁI GÌ?
│  Ranh giới rõ ràng, tránh phình      │  → Đối tượng: PM, Dev, AI
│  Stories · Functional · Non-Func     │
│  · Boundary                          │
├──────────────────────────────────────┤
│  TẦNG 3: BLUEPRINT (Bản thiết kế)   │  → Trả lời: NHƯ THẾ NÀO?
│  AI đọc là code được ngay            │  → Đối tượng: Dev, AI Agent
│  System Design · UI · API · Patterns │
├──────────────────────────────────────┤
│  TẦNG 4: EXECUTION (Thực thi)       │  → Trả lời: THEO THỨ TỰ NÀO?
│  Quản lý rủi ro + tiến độ           │  → Đối tượng: PM, Dev, AI Agent
│  Timeline · Risks · Edge Cases · AC  │
│  · Execution Log                     │
└──────────────────────────────────────┘
```

---

## Tại Sao Cần Phân Tầng?

### 1. Đọc Progressive (tiến triển dần)
- **Stakeholder** chỉ cần đọc Tầng 1 + 2 → approve
- **Developer** đọc thêm Tầng 3 → bắt đầu code
- **AI Agent** đọc toàn bộ 4 tầng → execute tự động

### 2. Mỗi tầng có "đối tượng phục vụ chính" khác nhau
| Tầng | Đối tượng chính | Mục đích |
|------|----------------|---------|
| Context | Người ra quyết định | Hiểu TẠI SAO |
| Scope | Người đánh giá phạm vi | Biết CÁI GÌ |
| Blueprint | Người/AI viết code | Biết NHƯ THẾ NÀO |
| Execution | Người quản lý tiến độ | Biết THỨ TỰ NÀO |

### 3. Tách biệt concerns (mối quan tâm)
| Thay đổi | Sửa tầng nào | Ảnh hưởng |
|----------|-------------|----------|
| Đổi business goal | Tầng 1 | Ripple check Tầng 2 |
| Thêm feature | Tầng 2 | Ripple check Tầng 3-4 |
| Đổi tech stack | Tầng 3 | Tầng 1-2 không đổi |
| Phát hiện risk mới | Tầng 4 | Các tầng khác không đổi |

---

## Chi Tiết Từng Tầng

### TẦNG 1: CONTEXT — "TẠI SAO?"

| # | Section | Nội dung |
|---|---------|---------|
| 1 | **Problem Statement** | Vấn đề cốt lõi, số liệu, workaround, urgency |
| 2 | **Target Users** | Personas: vai trò, hành vi, pain point, kỳ vọng |
| 3 | **Goals & Metrics** | KPIs (Primary/Secondary/Guardrail), Definition of Done |

**AI đọc tầng này để:** Hiểu "build cho ai" → quyết định UX phù hợp.

### TẦNG 2: SCOPE — "CÁI GÌ?"

| # | Section | Nội dung |
|---|---------|---------|
| 4 | **User Stories** | "Là [ai], tôi muốn [gì], để [lợi ích]" + Priority |
| 5 | **Functional Req** | P0 (Must) / P1 (Should) / P2 (Nice-to-have) |
| 6 | **Non-Functional Req** | Performance, Security, Scalability — bằng CON SỐ |
| 7 | **Boundary** | Trong scope / Ngoài scope / Ràng buộc cứng |

**AI đọc tầng này để:** Biết ranh giới — build gì, KHÔNG build gì.

### TẦNG 3: BLUEPRINT — "NHƯ THẾ NÀO?"

| # | Section | Nội dung |
|---|---------|---------|
| 8 | **System Design** | Tech stack, File Map [NEW/MODIFY/DELETE], Data Flow |
| 9 | **Design Spec** | Colors, typography, layout, animations (nếu có UI) |
| 10 | **API Contracts** | Endpoints: request/response types, status codes |
| 11 | **Patterns & Conventions** | Code style, error handling, naming conventions |

**AI đọc tầng này để:** Biết chính xác "code gì, ở đâu, theo pattern nào".

### TẦNG 4: EXECUTION — "THEO THỨ TỰ NÀO?"

| # | Section | Nội dung |
|---|---------|---------|
| 12 | **Timeline & Phases** | Build order: Foundation → Core → Polish → Ship |
| 13 | **Risks & Mitigations** | Risk table: Likelihood × Impact → Mitigation |
| 14 | **Edge Cases & Open Questions** | Trường hợp biên + câu hỏi chưa resolve |
| 15 | **Acceptance Criteria** | AC tập trung: Functional + Non-Func + Edge Case |
| 16 | **Execution Log** | Nhật ký chạy (điền sau khi execute) |

**AI đọc tầng này để:** Biết "build gì trước, cái gì có thể fail".

---

## Áp Dụng

### Với AI coding agent (Claude Code, Cursor...)
- AI đọc **toàn bộ 4 tầng** → auto-extract info cần thiết
- Context (Tầng 1) → quyết định UX
- Blueprint (Tầng 3) → code chính xác
- Execution (Tầng 4) → build order + risk mitigation

### Với team người thật
- PM viết Tầng 1+2 → stakeholder approve
- Tech Lead viết Tầng 3 → team review
- PM + Dev viết Tầng 4 → lên roadmap
- Tầng 16 (Execution Log) → tracking tiến độ

### Với Orchestrator (AI PM)
- Tầng 1+2: Viết từ yêu cầu CEO + knowledge base
- Tầng 3: Viết dựa trên codebase hiện tại
- Tầng 4: Lên kế hoạch + monitor execution
