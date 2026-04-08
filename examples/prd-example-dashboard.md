# Ví Dụ PRD: Analytics Dashboard

> Đây là ví dụ PRD thực tế cho một feature Dashboard analytics. Bạn có thể dùng làm tham khảo khi viết PRD cho project của mình.

---

# Builder PRD: Analytics Dashboard

- **Version**: 1.0
- **Created**: 2026-04-01
- **Author**: Antigravity + PM
- **Builder**: Claude Code
- **Status**: Approved → In Progress
- **Project**: `/Users/dev/projects/my-saas-app`

---

## 1. PROBLEM STATEMENT — Bài Toán

**Vấn đề:** Team marketing không có dashboard real-time để theo dõi KPIs. Hiện tại phải export CSV từ database → mở Google Sheets → tạo chart thủ công. Mỗi lần mất 30-45 phút.

**Ai gặp vấn đề này:** Marketing team (5 người) — mỗi người làm report 2 lần/tuần = 50 giờ/tháng lãng phí.

**Hiện trạng (workaround):** Export CSV → Google Sheets → tạo chart → share link. Dữ liệu trễ 24h, dễ sai khi copy-paste.

**Tại sao giải quyết BÂY GIỜ:** Đang scale từ 1000 → 5000 users/tháng. Cần real-time data để ra quyết định nhanh. Nếu chậm 1 tháng → mất competitive advantage.

---

## 2. TARGET USERS — Người Dùng Mục Tiêu

### Persona 1: Marketing Manager
- **Vai trò**: Quản lý chiến dịch marketing, báo cáo cho CEO
- **Hành vi**: Check số liệu mỗi sáng, tạo weekly report thứ Sáu
- **Pain point**: Mất 45 phút/lần để tạo report thủ công
- **Kỳ vọng**: Mở dashboard → thấy KPIs ngay, export PDF 1 click

### Persona 2: CEO
- **Vai trò**: Ra quyết định chiến lược dựa trên data
- **Hành vi**: Xem overview 1 lần/tuần, deep dive khi cần
- **Pain point**: Phải đợi marketing gửi report, data luôn trễ
- **Kỳ vọng**: Dashboard đẹp, dễ hiểu, real-time

---

## 3. GOALS & SUCCESS METRICS

### Business Goal
Dashboard giúp team ra quyết định nhanh hơn, giảm 90% thời gian tạo report thủ công.

### Success Metrics

| Chỉ số | Loại | Hiện tại | Mục tiêu 30 ngày | Mục tiêu 90 ngày |
|--------|------|----------|-------------------|-------------------|
| Thời gian tạo report | Primary | 45 phút | 5 phút | 1 phút (auto) |
| Data freshness | Primary | 24h trễ | < 5 phút | Real-time |
| User adoption | Secondary | 0% | 80% team dùng | 100% team dùng |
| Manual CSV exports | Guardrail | 10/tuần | ≤ 2/tuần | 0/tuần |

### Definition of Done
- [ ] Tất cả AC pass
- [ ] Unit tests > 80% coverage cho business logic
- [ ] Lighthouse Performance > 85
- [ ] Deployed và verified trên staging

---

## 4. USER STORIES

```
US-01: Là Marketing Manager, tôi muốn xem overview KPIs trên 1 trang,
       để không cần mở nhiều tool để tổng hợp data.
       Priority: P0

US-02: Là Marketing Manager, tôi muốn filter data theo date range,
       để xem performance theo tuần/tháng/quý.
       Priority: P0

US-03: Là CEO, tôi muốn xem trend charts cho revenue và users,
       để phát hiện xu hướng tăng/giảm sớm.
       Priority: P0

US-04: Là Marketing Manager, tôi muốn export dashboard thành PDF,
       để gửi report cho stakeholders không có tài khoản.
       Priority: P1

US-05: Là CEO, tôi muốn nhận alert khi KPI giảm > 10%,
       để react nhanh.
       Priority: P2
```

---

## 5. FUNCTIONAL REQUIREMENTS

### P0 — Must-Have
- **FR-01**: Dashboard overview page hiển thị 6 KPI cards (Revenue, Users, Conversion Rate, MRR, Churn, Sessions)
- **FR-02**: Date range picker (7 ngày, 30 ngày, 90 ngày, custom)
- **FR-03**: Line chart cho Revenue trend + User growth
- **FR-04**: Data refresh mỗi 5 phút (auto-polling)

### P1 — Should-Have
- **FR-05**: Export dashboard thành PDF
- **FR-06**: Comparison view (so sánh với period trước)

### P2 — Nice-to-Have
- **FR-07**: Email alert khi KPI giảm > 10%
- **FR-08**: Dark mode

---

## 6. NON-FUNCTIONAL REQUIREMENTS

| Hạng mục | Yêu cầu cụ thể |
|----------|-----------------|
| **Performance** | Page load < 2s. Chart render < 500ms. API response < 300ms p95 |
| **Security** | Auth bằng JWT. Dashboard chỉ truy cập được khi đăng nhập. HTTPS bắt buộc |
| **Scalability** | Hỗ trợ 50 concurrent users xem dashboard |
| **Compatibility** | Chrome, Safari, Firefox latest 2 versions. Mobile responsive |
| **Availability** | 99.5% uptime |

---

## 7. BOUNDARY

### ✅ Trong scope:
- Dashboard read-only (chỉ xem, không sửa data)
- 6 KPI cards + 2 charts
- Date range filter
- Auto-refresh mỗi 5 phút

### ❌ Ngoài scope:
- Admin settings (quản lý KPIs, thêm/xóa metrics) — defer to v2
- Real-time websocket (dùng polling 5 phút thay thế) — defer to v2
- Multi-tenant (hiện tại chỉ 1 organization)
- Mobile app — chỉ responsive web

### ⚠️ Constraints:
- Database: PostgreSQL (Supabase) đã có sẵn với data hiện tại
- Budget: Không thêm service trả phí mới
- Timeline: Phase 1 (P0) xong trong 1 tuần

---

## 8. SYSTEM DESIGN

### Tech Stack
- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: CSS Modules
- **Database**: PostgreSQL (Supabase)
- **Charts**: Recharts
- **Auth**: Supabase Auth (JWT)
- **Hosting**: Vercel

### File Map
```
[NEW]    src/app/dashboard/page.tsx           — Dashboard page
[NEW]    src/app/dashboard/layout.tsx         — Dashboard layout
[NEW]    src/components/dashboard/KPICard.tsx  — KPI metric card
[NEW]    src/components/dashboard/TrendChart.tsx — Line chart component
[NEW]    src/components/dashboard/DatePicker.tsx — Date range picker
[NEW]    src/lib/dashboard-queries.ts         — Database queries
[NEW]    src/app/api/dashboard/route.ts       — API endpoint
[MODIFY] src/app/layout.tsx                    — Add dashboard nav link
[MODIFY] src/middleware.ts                     — Protect /dashboard route
```

### Architecture Diagram
```
[Browser] → [Next.js Dashboard Page] → [API Route /api/dashboard]
                                              ↓
                                     [Supabase PostgreSQL]
                                     (existing tables: users, transactions, sessions)
```

### Data Model
```sql
-- Sử dụng tables hiện có, KHÔNG tạo table mới
-- Query aggregation:
SELECT
  COUNT(*) as total_users,
  SUM(amount) as revenue,
  COUNT(CASE WHEN status = 'converted' THEN 1 END)::float / COUNT(*) as conversion_rate
FROM transactions
WHERE created_at BETWEEN $1 AND $2;
```

---

## 9. DESIGN SPEC

### Colors
```css
--primary: hsl(220, 90%, 56%);    /* Blue */
--success: hsl(142, 71%, 45%);    /* Green - positive KPIs */
--danger: hsl(0, 84%, 60%);       /* Red - negative KPIs */
--background: hsl(0, 0%, 98%);    /* Light gray */
--surface: hsl(0, 0%, 100%);      /* White cards */
--text-primary: hsl(0, 0%, 13%);  /* Near black */
--text-secondary: hsl(0, 0%, 46%);/* Gray */
```

### Typography
- **Font**: Inter (Google Fonts)
- **KPI number**: 32px, font-weight 700
- **KPI label**: 14px, font-weight 500, text-secondary
- **Body**: 16px, font-weight 400

### Layout
- **Desktop**: 3-column grid cho KPI cards, full-width charts bên dưới
- **Tablet**: 2-column grid
- **Mobile**: 1-column stack

---

## 10. API CONTRACTS

### GET /api/dashboard
```typescript
// GET /api/dashboard?start=2026-01-01&end=2026-03-31
// Auth: Required (JWT in Authorization header)

// Response 200
interface DashboardResponse {
  kpis: {
    revenue: number          // Tổng revenue (VND)
    totalUsers: number       // Tổng users
    conversionRate: number   // 0-1
    mrr: number             // Monthly Recurring Revenue
    churnRate: number       // 0-1
    totalSessions: number
  }
  trends: {
    date: string            // "2026-01-01"
    revenue: number
    users: number
  }[]
  period: {
    start: string
    end: string
  }
}

// Error 401
{ "error": "Unauthorized" }

// Error 400
{ "error": "Invalid date range", "details": { "start": "Must be ISO date" } }
```

---

## 11. PATTERNS & CONVENTIONS

### Code Style
```typescript
// Components: PascalCase — KPICard.tsx
// Hooks: useCamelCase — useDashboardData.ts
// Queries: camelCase — getDashboardKPIs.ts
// CSS Modules: styles.camelCase — styles.kpiCard
```

### Error Handling
```typescript
// API routes:
try {
  const data = await getDashboardData(params)
  return NextResponse.json(data)
} catch (error) {
  console.error('[Dashboard] Query failed:', error)
  return NextResponse.json({ error: 'Internal error' }, { status: 500 })
}
```

---

## 12. TIMELINE & BUILD PHASES

| Phase | Deliverables | Effort | Dependencies |
|-------|-------------|--------|-------------|
| **Phase 1** | Database queries + API endpoint | Small | None |
| **Phase 2** | KPI Cards + Layout | Medium | Phase 1 |
| **Phase 3** | Trend Charts + Date Picker | Medium | Phase 1 |
| **Phase 4** | Auth middleware + Polish | Small | Phase 2, 3 |
| **Phase 5** | Testing + Deploy | Medium | Phase 4 |

---

## 13. RISKS & MITIGATIONS

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|-----------|
| R1 | Query chậm trên data lớn | Medium | High | Index trên created_at, limit date range 365 ngày |
| R2 | Supabase rate limit | Low | Medium | Cache response 5 phút client-side |
| R3 | Chart render chậm trên mobile | Medium | Low | Lazy load charts, giảm data points trên mobile |

---

## 14. EDGE CASES & OPEN QUESTIONS

### Edge Cases
- **EC-1**: Không có data trong date range → show "No data" + suggestion chọn range khác
- **EC-2**: API timeout → show cached data + "Data may be stale" warning
- **EC-3**: User chưa auth → redirect to login, quay lại dashboard sau login
- **EC-4**: Date range > 365 ngày → show error + limit
- **EC-5**: Revenue = 0 → show 0, không show "N/A"

### Open Questions
- Tất cả đã chốt cho v1.

---

## 15. ACCEPTANCE CRITERIA

### Functional
- [ ] **AC-1**: Dashboard load 6 KPI cards với data đúng. Verify: `curl /api/dashboard`. Expected: JSON với 6 KPIs.
- [ ] **AC-2**: Date picker thay đổi → data refresh. Verify: Chọn "Last 7 days" → KPIs thay đổi.
- [ ] **AC-3**: Trend chart hiển thị đúng data points. Verify: So sánh chart với raw SQL query.

### Non-Functional
- [ ] **AC-NF-1**: Page load < 2s. Verify: Lighthouse audit. Expected: Performance > 85.
- [ ] **AC-NF-2**: Responsive trên mobile. Verify: Resize 375px. Expected: 1-column layout.
- [ ] **AC-NF-3**: Protected route. Verify: `curl /dashboard` without token. Expected: Redirect to login.

### Edge Cases
- [ ] **AC-EC-1**: Không có data → "No data available" message. Verify: Filter date range trống.

---

## 16. EXECUTION LOG

| Lần | Ngày | Builder | Kết quả | AC Pass | Ghi chú |
|-----|------|---------|---------|---------|---------|
| 1   |      |         |         |         |         |
