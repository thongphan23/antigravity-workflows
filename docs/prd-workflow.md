# 📐 PRD Workflow — Tạo Product Requirements Document v2.0

> **Mục đích:** Tạo PRD đầy đủ 16 sections (4 layers) cho software/system/app/web.
> **Output:** File PRD tại `[project]/.claude/prd/PRD_[feature-name].md`
> **Khi nào dùng:** Trước khi build feature mới, refactor lớn, hoặc tạo sản phẩm mới.

---

## Tổng Quan

PRD (Product Requirements Document) là tài liệu mô tả **CÁI GÌ** cần build và **TẠI SAO**. Trong thời đại AI coding agent, PRD không chỉ phục vụ team người thật mà còn là **"bộ não"** giúp AI hiểu chính xác yêu cầu.

### Tại sao cần PRD?

| Không có PRD | Có PRD |
|-------------|--------|
| AI tự bịa tính năng | AI build đúng yêu cầu |
| AI tự chọn tech stack | Tech stack do bạn quyết |
| Build 5 lần mới đúng (~$0.02) | Build 1 lần đúng (~$0.004) |
| Debug vòng vòng | Fix spec (miễn phí) thay vì fix code |
| Spec trong đầu → mất khi đổi session | Spec trong file → tái sử dụng mãi |

### Khi nào dùng / không dùng?

**✅ DÙng PRD khi:**
- Build feature mới (vừa trở lên)
- Refactor lớn, đổi kiến trúc
- Tạo sản phẩm mới từ đầu
- Nhiều người/agent cần đọc cùng yêu cầu

**❌ KHÔNG dùng PRD khi:**
- Fix bug, hotfix → dùng `/handoff` trực tiếp
- Task nhỏ < 10 phút → nói trực tiếp với AI
- Thảo luận ý tưởng chưa rõ → brainstorming trước

---

## Phase 1: PRD Elicitation — Khai Thác Yêu Cầu

> **Nguyên tắc:** Hỏi ngắn → trả lời thô → AI làm giàu thành PRD chuẩn.
> **Quy trình:** 3 vòng hỏi, mỗi vòng 3-4 câu. KHÔNG dump tất cả câu hỏi cùng lúc.

### Bước 0: Xác định project đích

Nếu bạn dùng AI assistant (như Antigravity) để tạo PRD, nó sẽ hỏi project nào. Nếu tự viết, xác định rõ:
- Project path: `/path/to/your-project`
- Feature name: `[tên-feature]`
- File output: `[project]/.claude/prd/PRD_[feature-name].md`

---

### 🔵 VÒNG 1: CONTEXT & SCOPE (Câu 1-4)

> **Map tới PRD sections:** 1 (Problem), 2 (Users), 3 (Goals), 7 (Boundary)
> **Mục đích:** Hiểu **TẠI SAO** build.

#### Câu 1 — BÀI TOÁN (→ Section 1: Problem Statement)
> "Vấn đề cốt lõi cần giải quyết là gì? Hiện tại đang xử lý bằng cách nào và tại sao cách đó chưa tốt?"

**Cách trả lời:**
- Mô tả vấn đề 2-3 câu, dùng số liệu nếu có
- Nêu workaround hiện tại và pain point
- Giải thích urgency — tại sao cần giải quyết BÂY GIỜ

**Ví dụ trả lời (thô):**
> "Đội content phải copy-paste thủ công 50 bài/tuần từ Google Doc sang website. Mỗi bài mất 15 phút. Cần pipeline tự động."

**AI sẽ làm giàu thành:**
```markdown
## 1. PROBLEM STATEMENT
**Vấn đề:** Đội content phải xử lý thủ công 50 bài viết/tuần, mỗi bài mất 15 phút copy-paste + format.
**Ai gặp:** Content team (3 người) — 12.5 giờ/tuần lãng phí.
**Workaround:** Copy từ Google Doc → paste vào CMS → format lại → publish. Dễ sai format, mất thời gian.
**Urgency:** Đang scale lên 100 bài/tuần → team không thể xử lý thủ công.
```

#### Câu 2 — NGƯỜI DÙNG (→ Section 2: Target Users)
> "Ai sẽ dùng feature này? Mô tả 1-2 vai trò chính và kỳ vọng của họ."

#### Câu 3 — MỤC TIÊU ĐO ĐƯỢC (→ Section 3: Goals & Metrics)
> "Thành công trông như thế nào? Có chỉ số nào cụ thể không?"

**Ví dụ KPI table:**
| Chỉ số | Loại | Hiện tại | Mục tiêu 30 ngày | Mục tiêu 90 ngày |
|--------|------|----------|-------------------|-------------------|
| Thời gian xử lý/bài | Primary | 15 phút | 2 phút | 30 giây (tự động) |
| Tỷ lệ lỗi format | Primary | 20% | < 5% | < 1% |
| Content output/tuần | Secondary | 50 bài | 80 bài | 150 bài |
| Uptime hệ thống | Guardrail | N/A | ≥ 99% | ≥ 99.5% |

> **Guardrail metrics** = những chỉ số KHÔNG ĐƯỢC xấu đi khi ship feature mới.

#### Câu 4 — RANH GIỚI (→ Section 7: Boundary)
> "Đâu là thứ KHÔNG ĐƯỢC LÀM? Có constraints cứng nào không?"

📩 **Xong Vòng 1 → confirm hiểu đúng → sang Vòng 2.**

---

### 🟡 VÒNG 2: FEATURES & ARCHITECTURE (Câu 5-7)

> **Map tới PRD sections:** 4 (User Stories), 5 (Functional Req), 8 (System Design), 10 (API)
> **Mục đích:** Hiểu **CÁI GÌ** cần build và **NHƯ THẾ NÀO**.

#### Câu 5 — TÍNH NĂNG CHÍNH (→ Section 5: Functional Requirements)
> "Liệt kê các tính năng chính cần có. P0 (phải có), P1 (nên có), P2 (có thì tốt)?"

**Phân tầng ưu tiên:**
- **P0 — Must-Have (MVP):** Build TRƯỚC. Không có thì product vô giá trị.
- **P1 — Should-Have (v1):** Build SAU khi P0 xong. Tăng giá trị đáng kể.
- **P2 — Nice-to-Have (v1.x):** Nếu còn thời gian. Bonus feature.

#### Câu 6 — KIẾN TRÚC & TECH (→ Section 8: System Design)
> "Tech stack nào? Có hệ thống nào đã có cần tích hợp không?"

**File Map illustration:**
```
[NEW]    src/components/Feature.tsx      — Component chính
[NEW]    src/lib/feature-utils.ts        — Utility functions
[NEW]    src/api/feature/route.ts        — API endpoint
[MODIFY] src/app/page.tsx                — Import + render Feature
[MODIFY] src/styles/globals.css          — Thêm styles mới
[DELETE] src/old-feature.tsx             — Thay thế bởi Feature mới
```

#### Câu 7 — GIAO DIỆN & TRẢI NGHIỆM (→ Section 9: Design Spec)
> "Có UI không? Dark/light mode? Phong cách design? Brand standard nào?"

📩 **Xong Vòng 2 → confirm hiểu đúng → sang Vòng 3.**

---

### 🔴 VÒNG 3: EXECUTION & RISKS (Câu 8-10)

> **Map tới PRD sections:** 6 (Non-Func), 12 (Timeline), 13 (Risks), 14 (Open Questions)
> **Mục đích:** Quản lý rủi ro, thứ tự build.

#### Câu 8 — YÊU CẦU PHI CHỨC NĂNG (→ Section 6: NFR)
> "Có yêu cầu đặc biệt về performance, security, hoặc scale?"

**⚠️ Quan trọng:** Dùng CON SỐ, không dùng từ mơ hồ.

| ❌ Mơ hồ | ✅ Cụ thể |
|----------|----------|
| "Nhanh" | "Page load < 2s trên 4G" |
| "An toàn" | "JWT + HTTPS + Rate limiting 100 req/min" |
| "Scale được" | "Hỗ trợ 1000 concurrent users" |

#### Câu 9 — TIMELINE & ƯU TIÊN (→ Section 12: Timeline)
> "Deadline? Chia thành bao nhiêu giai đoạn?"

#### Câu 10 — RỦI RO & CÂU HỎI MỞ (→ Sections 13-14)
> "Có điều gì CHƯA CHẮC CHẮN hoặc lo ngại nhất?"

📩 **Xong Vòng 3 → tổng hợp → viết PRD đầy đủ.**

---

## Phase 2: Viết PRD — 16 Sections, 4 Layers

Sau khi có đủ thông tin, viết PRD theo template. PRD tổ chức theo **4 tầng**:

```
┌──────────────────────────────────────┐
│  TẦNG 1: CONTEXT (Bối cảnh)         │  → TẠI SAO?
│  Problem · Users · Goals             │  → Cho: PM, Stakeholder, AI
├──────────────────────────────────────┤
│  TẦNG 2: SCOPE (Phạm vi)            │  → CÁI GÌ?
│  Stories · Func · Non-Func · Bound   │  → Cho: PM, Dev, AI
├──────────────────────────────────────┤
│  TẦNG 3: BLUEPRINT (Bản thiết kế)   │  → NHƯ THẾ NÀO?
│  System Design · UI · API · Patterns │  → Cho: Dev, AI Agent
├──────────────────────────────────────┤
│  TẦNG 4: EXECUTION (Thực thi)       │  → THEO THỨ TỰ NÀO?
│  Timeline · Risks · Edge · AC · Log  │  → Cho: PM, Dev, AI Agent
└──────────────────────────────────────┘
```

### Tại sao phân tầng?
1. **Đọc progressive:** Stakeholder chỉ cần Tầng 1+2. Developer cần thêm Tầng 3. AI đọc toàn bộ.
2. **Tách biệt concerns:** Đổi business goal? Sửa Tầng 1. Thêm feature? Sửa Tầng 2. Đổi tech? Sửa Tầng 3.
3. **AI-optimized:** AI agent đọc **tuần tự 4 tầng** → extract info cần thiết cho từng giai đoạn.

### Bảng 16 Sections

| # | Section | Tầng | Mục đích |
|---|---------|------|----------|
| 1 | Problem Statement | Context | Bài toán cần giải quyết |
| 2 | Target Users | Context | Persona — ai dùng sản phẩm |
| 3 | Goals & Metrics | Context | KPIs + Guardrail Metrics |
| 4 | User Stories | Scope | AS-A/I-WANT/SO-THAT + Priority |
| 5 | Functional Req (P0/P1/P2) | Scope | Phân tầng ưu tiên chức năng |
| 6 | Non-Functional Req | Scope | Performance, Security, Scalability |
| 7 | Boundary | Scope | In/Out scope + Constraints |
| 8 | System Design | Blueprint | Tech stack, File Map, Data Flow |
| 9 | Design Spec | Blueprint | UI/UX — colors, typography, layout |
| 10 | API Contracts | Blueprint | Endpoint definitions + types |
| 11 | Patterns & Conventions | Blueprint | Code style, error handling |
| 12 | Timeline & Phases | Execution | Build order + phases |
| 13 | Risks & Mitigations | Execution | Rủi ro + giải pháp |
| 14 | Edge Cases & Open Questions | Execution | Trường hợp biên + câu hỏi mở |
| 15 | Acceptance Criteria | Execution | Functional + Non-Functional + Edge |
| 16 | Execution Log | Execution | Nhật ký chạy (điền sau) |

> **Quy tắc:** Không section nào được bỏ. Nếu không áp dụng → ghi "N/A — [lý do]".

---

## Phase 3: Review & Approve

### Checklist trước khi approve

#### Completeness (Đầy đủ):
- [ ] Tất cả 16 sections đã điền?
- [ ] Problem Statement rõ ràng, có số liệu?
- [ ] Target Users có ít nhất 1 persona chi tiết?
- [ ] Goals & Metrics có KPIs đo được + Guardrail metrics?

#### Precision (Chính xác):
- [ ] Functional Req phân đúng P0/P1/P2?
- [ ] Non-Functional Req dùng CON SỐ cụ thể?
- [ ] Acceptance Criteria có lệnh/thao tác verify + expected result?
- [ ] API Contracts ghi đủ request/response types?

#### Actionability (Khả thi):
- [ ] System Design File Map đầy đủ [NEW]/[MODIFY]/[DELETE]?
- [ ] Timeline & Phases có thứ tự rõ ràng?
- [ ] Open Questions liệt kê ĐẦY ĐỦ chỗ chưa quyết?
- [ ] Edge Cases cover ít nhất 5 trường hợp biên?

---

## Phase 4: Post-Approval — Chuyển Sang Thực Thi

Sau khi PRD được approve:

### Option A: Tạo Handoff → Claude Code thực thi
```
/handoff — Tạo sổ bàn giao tham chiếu PRD → giao Claude Code
```

### Option B: Tự mở Claude Code
```bash
cd /path/to/project
claude
# Paste: "Đọc .claude/prd/PRD_[feature].md rồi thực thi theo timeline"
```

### Option C: Giao cho team member
- Chia sẻ PRD file
- Team member đọc 4 tầng → hiểu yêu cầu → bắt đầu code

---

## Nguyên Tắc PRD-First

### "Sản phẩm không tốt = PRD có vấn đề, không phải Builder có vấn đề."

| # | Nguyên tắc | Giải thích |
|---|-----------|-----------|
| 1 | **PRD-First, Code-Second** | Không có PRD → không code. Mọi feature bắt đầu bằng PRD |
| 2 | **Single-Pass Target** | PRD đủ chi tiết để AI execute được trong 1 lần |
| 3 | **Blame the Spec** | Output sai? Check PRD trước. 90% lỗi nằm ở spec |
| 4 | **PRD is an Asset** | PRD lưu lại, version control, tái sử dụng |
| 5 | **Zero Context** | Builder chỉ đọc CLAUDE.md + Directive. Không đoán |

### Feedback Loop
```
PRD v1 → Execute → Output
                      │
              Output đạt?
              ├── YES → Ship + Lưu PRD thành template tái dùng
              └── NO  → Phân tích:
                   ├── Spec thiếu detail? → Bổ sung section
                   ├── Spec sai logic? → Fix spec, re-execute
                   └── Technical blocker? → Ghi Known Issues

Mỗi iteration: Template PRD TỐT HƠN → ít iteration hơn → hội tụ
```

---

## So Sánh PRD v1 → v2

| Khía cạnh | v1 (9 sections) | v2 (16 sections) |
|-----------|-----------------|-------------------|
| Context cho người đọc | Yếu — chỉ WHAT + WHY sơ sài | Mạnh — Problem + Personas + Metrics |
| Phân tầng ưu tiên | Không có | P0/P1/P2 rõ ràng |
| Non-functional | Không có | Bảng chi tiết với con số |
| Quản lý rủi ro | Không có | Risk table + Edge Cases + Open Questions |
| Build order | Ngầm hiểu | Timeline & Phases rõ ràng |
| Acceptance Criteria | Flat list | Phân 3 nhóm: Functional / Non-Functional / Edge Case |
