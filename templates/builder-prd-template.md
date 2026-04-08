# Builder PRD: [Tên Feature/Project]

- **Version**: 1.0
- **Created**: [YYYY-MM-DD]
- **Author**: [Tên PM / AI Orchestrator]
- **Builder**: [Claude Code / Cursor / Team member]
- **Status**: Draft → Review → Approved → In Progress → Complete
- **Project**: `[path/to/project]`

---

<!-- ═══════════════════════════════════════════════ -->
<!-- TẦNG 1: CONTEXT — Bối cảnh                    -->
<!-- Ai đọc cũng hiểu TẠI SAO phải build cái này   -->
<!-- ═══════════════════════════════════════════════ -->

## 1. PROBLEM STATEMENT — Bài Toán

**Vấn đề:** [Mô tả cụ thể vấn đề đang tồn tại — 2-3 câu. Dùng số liệu nếu có.]

**Ai gặp vấn đề này:** [Ai bị ảnh hưởng? Bao nhiêu người/lần?]

**Hiện trạng (workaround):** [Người dùng đang giải quyết vấn đề này bằng cách nào? Tại sao cách đó không tốt?]

**Tại sao giải quyết BÂY GIỜ:** [Urgency — tại sao không thể trì hoãn? Cơ hội bị mất nếu chậm?]

---

## 2. TARGET USERS — Người Dùng Mục Tiêu

> Mỗi persona giúp AI hiểu context sử dụng thực tế → code phù hợp hơn.

### Persona 1: [Tên vai trò]
- **Vai trò**: [Job title, mô tả ngắn]
- **Hành vi**: [Hành vi hiện tại — dùng tool gì, quy trình ra sao]
- **Pain point**: [Điểm đau cụ thể mà feature này giải quyết]
- **Kỳ vọng**: [Khi feature xong, họ muốn trải nghiệm thế nào?]

### Persona 2: [Tên vai trò] (nếu có)
- **Vai trò**: [...]
- **Hành vi**: [...]
- **Pain point**: [...]
- **Kỳ vọng**: [...]

---

## 3. GOALS & SUCCESS METRICS — Mục Tiêu & Đo Lường

### Business Goal
[1-2 câu: Feature này đóng góp gì cho business?]

### Success Metrics

| Chỉ số | Loại | Hiện tại | Mục tiêu 30 ngày | Mục tiêu 90 ngày |
|--------|------|----------|-------------------|-------------------|
| [Metric 1] | Primary | [X] | [Y] | [Z] |
| [Metric 2] | Primary | [X] | [Y] | [Z] |
| [Metric 3] | Secondary | [N/A] | [X] | [Y] |
| [Metric 4 — KHÔNG được giảm] | Guardrail | [X] | [≥ X] | [≥ X] |

> **Guardrail metrics** = những chỉ số KHÔNG ĐƯỢC xấu đi khi ship feature mới.

### Definition of Done
- [ ] Tất cả Acceptance Criteria pass
- [ ] Tests viết và pass (unit + integration)
- [ ] Documentation updated
- [ ] Performance đạt target
- [ ] Deployed và verified trên staging/production

---

<!-- ═══════════════════════════════════════════════ -->
<!-- TẦNG 2: SCOPE — Phạm vi                       -->
<!-- Ranh giới rõ ràng, tránh scope creep           -->
<!-- ═══════════════════════════════════════════════ -->

## 4. USER STORIES — Câu Chuyện Người Dùng

> Format: "Là [persona], tôi muốn [hành động], để [lợi ích]."

```
US-01: Là [persona 1], tôi muốn [hành động cụ thể],
       để [lợi ích/kết quả mong đợi].
       Priority: P0

US-02: Là [persona 1], tôi muốn [hành động cụ thể],
       để [lợi ích/kết quả mong đợi].
       Priority: P0

US-03: Là [persona 2], tôi muốn [hành động cụ thể],
       để [lợi ích/kết quả mong đợi].
       Priority: P1

US-04: Là [persona 1], tôi muốn [hành động cụ thể],
       để [lợi ích/kết quả mong đợi].
       Priority: P2
```

---

## 5. FUNCTIONAL REQUIREMENTS — Yêu Cầu Chức Năng (P0/P1/P2)

> P0 = Must-have (MVP). P1 = Should-have (v1). P2 = Nice-to-have (v1.x).

### P0 — Must-Have (build TRƯỚC)

- **FR-01**: [Mô tả chức năng — map với US nào]
- **FR-02**: [Mô tả chức năng]
- **FR-03**: [Mô tả chức năng]

### P1 — Should-Have (build SAU khi P0 xong)

- **FR-04**: [Mô tả chức năng]
- **FR-05**: [Mô tả chức năng]

### P2 — Nice-to-Have (nếu còn thời gian)

- **FR-06**: [Mô tả chức năng]

---

## 6. NON-FUNCTIONAL REQUIREMENTS — Yêu Cầu Phi Chức Năng

> Ghi cụ thể bằng CON SỐ — không dùng từ mơ hồ như "nhanh", "an toàn".

| Hạng mục | Yêu cầu cụ thể |
|----------|-----------------|
| **Performance** | [vd: Page load < 2s trên 4G. API response < 200ms p95.] |
| **Security** | [vd: Auth bằng JWT. Input sanitization. HTTPS bắt buộc.] |
| **Scalability** | [vd: Hỗ trợ 1000 concurrent users.] |
| **Accessibility** | [vd: WCAG 2.1 AA. Keyboard navigation.] |
| **Availability** | [vd: 99.9% uptime. Auto-restart on crash.] |
| **Compatibility** | [vd: Chrome/Safari/Firefox latest 2 versions.] |
| **Data** | [vd: Data retention 90 ngày. Backup daily.] |

---

## 7. BOUNDARY — Ranh Giới

### ✅ Trong scope (ĐƯỢC LÀM):
- [Feature/behavior A]
- [Feature/behavior B]

### ❌ Ngoài scope (KHÔNG ĐƯỢC LÀM):
- [Thứ dễ bị nhầm — giải thích tại sao]
- [Thứ để phase sau — ghi rõ "defer to vX"]

### ⚠️ Constraints (Ràng buộc cứng):
- [Giới hạn kỹ thuật]
- [Business rules]
- [Infrastructure constraints]

---

<!-- ═══════════════════════════════════════════════ -->
<!-- TẦNG 3: BLUEPRINT — Bản thiết kế              -->
<!-- AI agent đọc section này là code được ngay     -->
<!-- ═══════════════════════════════════════════════ -->

## 8. SYSTEM DESIGN — Kiến Trúc Kỹ Thuật

### Tech Stack
- **Framework**: [Next.js 15 / Vite / Python FastAPI / vanilla HTML...]
- **Language**: [TypeScript / JavaScript / Python]
- **Styling**: [CSS / Tailwind / Styled-components]
- **Database**: [PostgreSQL (Supabase) / SQLite / Firebase...]
- **Auth**: [NextAuth / Supabase Auth / Custom JWT...]
- **Hosting**: [Vercel / Cloudflare Pages / VPS...]
- **External APIs**: [List services + versions]

### File Map
```
[NEW]    src/components/Feature.tsx      — Component chính
[NEW]    src/lib/feature-utils.ts        — Utility functions
[MODIFY] src/app/page.tsx                — Import + render Feature
[DELETE] src/old-feature.tsx             — Thay thế bởi Feature mới
```

### Architecture Diagram
```
[User] → [Frontend] → [API Routes] → [Database]
                           ↓
                   [External Service]
```

### Data Model
```sql
CREATE TABLE features (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  status TEXT DEFAULT 'draft',
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### Dependencies
| Dependency | Type | Status | Owned by |
|------------|------|--------|----------|
| [Service X] | External API | ✅ Available | [Provider] |
| [Database Y] | Infrastructure | ✅ Available | Self |

---

## 9. DESIGN SPEC — Chi Tiết Thiết Kế (UI/UX)

> Bỏ qua nếu không có UI. Ghi "N/A — [loại project]".

### Colors
```css
--primary: hsl(xxx, xx%, xx%);
--secondary: hsl(xxx, xx%, xx%);
--background: hsl(xxx, xx%, xx%);
--text-primary: hsl(xxx, xx%, xx%);
```

### Typography
- **Font stack**: [Google Fonts — vd: Inter, Outfit]
- **Heading**: [Font, sizes, weight]
- **Body**: [Font, sizes, line-height]

### Layout
- **Desktop**: [max-width, sidebar layout...]
- **Mobile**: [breakpoint, stack layout...]

### Animations
- [Hover effects, transitions, loading states]

---

## 10. API CONTRACTS — Giao Kèo API

> Bỏ qua nếu không có API. Ghi "N/A".

### Endpoint 1: [Tên]
```typescript
// POST /api/feature
// Auth: Required (JWT)

// Request
interface CreateFeatureRequest {
  title: string        // Required — 1-200 chars
  description?: string // Optional — max 2000 chars
}

// Response 201
interface CreateFeatureResponse {
  id: string
  title: string
  created_at: string
}

// Error 400
interface ErrorResponse {
  error: string
  details?: Record<string, string>
}
```

---

## 11. PATTERNS & CONVENTIONS — Quy Ước Code

### Code Style
```typescript
// Components: PascalCase — FeatureCard.tsx
// Utilities: camelCase — formatDate.ts
// Constants: UPPER_SNAKE_CASE — MAX_RETRY_COUNT
// CSS classes: kebab-case — .feature-card
// Database: snake_case — user_profiles
```

### Error Handling Pattern
```typescript
try {
  const data = await fetchData()
  return { success: true, data }
} catch (error) {
  console.error('[Feature] Operation failed:', error)
  return { success: false, error: 'Có lỗi xảy ra' }
}
```

### Existing Patterns
- [Pattern A — tham khảo `src/components/ExistingComponent.tsx`]

---

<!-- ═══════════════════════════════════════════════ -->
<!-- TẦNG 4: EXECUTION — Thực thi                  -->
<!-- Quản lý rủi ro, thứ tự build, tiến độ          -->
<!-- ═══════════════════════════════════════════════ -->

## 12. TIMELINE & BUILD PHASES — Lộ Trình Thực Thi

| Phase | Deliverables | Effort | Dependencies |
|-------|-------------|--------|-------------|
| **Phase 1: Foundation** | [Database, auth, config] | Small | None |
| **Phase 2: Core** | [P0 features] | Medium | Phase 1 |
| **Phase 3: Integration** | [External APIs] | Medium | Phase 2 |
| **Phase 4: Polish** | [UI, error handling] | Medium | Phase 3 |
| **Phase 5: Test & Ship** | [Testing, deploy] | Medium | Phase 4 |

---

## 13. RISKS & MITIGATIONS — Rủi Ro & Đối Phó

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|-----------|
| R1 | [API rate limit] | Medium | High | [Queue + backoff] |
| R2 | [Service downtime] | Low | High | [Fallback to cache] |
| R3 | [Performance miss] | Medium | Medium | [Lazy loading, caching] |

---

## 14. EDGE CASES & OPEN QUESTIONS

### Edge Cases
- **EC-1**: [User mất kết nối giữa chừng?]
- **EC-2**: [Input data rỗng/malformed?]
- **EC-3**: [Concurrent edit cùng resource?]
- **EC-4**: [External API timeout?]
- **EC-5**: [Data exceed limits?]

### Open Questions
1. **OQ-1**: [Câu hỏi] → **Chưa chốt**
2. **OQ-2**: [Câu hỏi] → **Chờ input**

---

## 15. ACCEPTANCE CRITERIA — Tiêu Chí Hoàn Thành

> Mỗi AC phải VERIFIABLE bằng lệnh hoặc thao tác cụ thể.

### Functional
- [ ] **AC-1**: [Test case]. Verify: `[lệnh]`. Expected: `[kết quả]`.
- [ ] **AC-2**: [Test case]. Verify: `[lệnh]`. Expected: `[kết quả]`.

### Non-Functional
- [ ] **AC-NF-1**: Performance. Verify: `lighthouse`. Expected: `> 90`.
- [ ] **AC-NF-2**: Responsive. Verify: `resize browser`. Expected: `adapts`.

### Edge Cases
- [ ] **AC-EC-1**: [Edge case]. Verify: `[thao tác]`. Expected: `[kết quả]`.

---

## 16. EXECUTION LOG — Nhật Ký Thực Thi

> Điền SAU KHI execute. Mỗi lần → thêm 1 entry ở ĐẦU bảng.

| Lần | Ngày | Builder | Kết quả | AC Pass | Ghi chú |
|-----|------|---------|---------|---------|---------|
| 1   |      |         |         |         |         |

### Issues Found
- [Gap phát hiện → section nào cần bổ sung]

### Lessons Learned
- [Insight kỹ thuật mới]
