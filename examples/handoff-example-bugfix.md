# Ví Dụ Handoff: Bug Fix — Login Redirect

> Đây là ví dụ handoff thực tế cho một bug fix task. Bạn có thể dùng làm tham khảo khi viết handoff cho project của mình.

---

# 📋 Sổ Bàn Giao — My SaaS App

> File này là kênh giao tiếp 2 chiều giữa PM và Claude Code.
> ⚠️ File này là NGUỒN SỰ THẬT DUY NHẤT sau khi /clear — đọc kỹ trước khi làm.

---

## 🗺️ TRẠNG THÁI HIỆN TẠI

**Cập nhật lần cuối:** 2026-04-08 09:00
**Phiên bản hiện tại:** v2.3.1
**Tình trạng chung:** Đang fix bug — Login redirect sai

### Đang ở đâu:
- Dashboard feature (PRD_dashboard.md) đã ship xong tuần trước
- Phát hiện bug: user login thành công nhưng redirect về homepage thay vì dashboard
- Đã reproduce: xảy ra 100% ở Chrome, Firefox. Safari OK.
- Gì đã XONG: Root cause đã xác định (race condition)
- Gì đang DỞ: Fix chưa implement

### Hướng tiếp cận hiện tại:
- Fix race condition trong session persistence
- Thêm await cho session.save() trước khi redirect
- Lý do: Session chưa persist lên server khi redirect diễn ra do thiếu await

---

## 📚 SKILLS & KNOWLEDGE

### Skills đã cài:
- `~/.claude/skills/` — 16 global skills (Superpowers, TDD, Debugging...)

### Spec files:
- `.claude/spec/conventions.md` — Coding conventions cho project

### Conventions bắt buộc:
- Error handling: try/catch với console.error('[Module] message:', error)
- Test file naming: `[module].test.ts` cùng thư mục
- Auth pattern: JWT via Supabase Auth, check middleware.ts

---

## 📐 PRD REFERENCE

Không áp dụng — bug fix, không cần PRD.

---

## ⚡ TASK HIỆN TẠI

### ✅ Build Dashboard Feature
Đã ship v2.3.0 — xem KẾT QUẢ PHIÊN bên dưới.

### 🔲 Fix Login Redirect Bug
**Giao bởi:** PM | **Ngày:** 2026-04-08
**Loại:** Bug Fix

**Mô tả:**
User login thành công (credentials đúng, session được tạo) nhưng bị redirect về `/` (homepage) thay vì `/dashboard`. Bug xảy ra ở Chrome và Firefox, Safari không bị.

**Vấn đề gốc (Root Cause):**
Race condition trong `src/lib/auth.ts`. Function `loginUser()` gọi `session.save()` KHÔNG có `await` → redirect diễn ra TRƯỚC khi session persist xong → middleware check session → thấy empty → redirect về `/`.

Safari không bị vì browser nội bộ handle session write synchronous (implementation detail).

**Bằng chứng:**
```
// Hiện tại (BUG):
session.save()           // Không await — fire & forget
redirect('/dashboard')   // Chạy ngay — session chưa persist!

// Fix:
await session.save()     // Đợi persist xong
redirect('/dashboard')   // OK — session đã có
```

**Files liên quan:**
- `src/lib/auth.ts` — line 45: thiếu await session.save() → CẦN SỬA
- `src/middleware.ts` — line 12: check session logic → OK, không sửa
- `src/app/login/page.tsx` — login form → OK, không sửa

**Build Order:**
1. Fix `src/lib/auth.ts` line 45 — thêm `await` trước `session.save()`
2. Fix `src/lib/auth.ts` — wrap trong try/catch cho error handling
3. **TEST**: `npm test -- auth` — expect: all auth tests pass
4. **TEST**: Manual login flow trên Chrome → expect: redirect đúng `/dashboard`
5. **FIX**: Nếu test fail → check middleware.ts session validation logic
6. **VERIFY**: `npm run dev` → login → confirm redirect = `/dashboard`

**Context & Constraints:**
- KHÔNG sửa middleware.ts trừ khi bắt buộc
- KHÔNG thay đổi session schema
- Test phải pass TRƯỚC KHI commit

**Acceptance Criteria:**
- [ ] AC-1: Login → redirect đúng `/dashboard` trên Chrome
- [ ] AC-2: Login → redirect đúng `/dashboard` trên Firefox
- [ ] AC-3: Existing auth tests vẫn pass
- [ ] AC-4: Error handling: nếu session.save() fail → show error message, không crash

**Ghi chú từ PM:**
- Bug này ảnh hưởng 100% new users đăng nhập lần đầu
- Priority: P0 — cần fix hôm nay
- Sau khi fix → deploy staging → verify → deploy production

---

## 📌 QUYẾT ĐỊNH ĐÃ CHỐT

| Quyết định | Giá trị | Lý do |
|-----------|---------|-------|
| Session storage | Supabase Auth built-in | Đã dùng từ đầu, không đổi |
| Auth pattern | JWT via middleware | Team quen, phù hợp Next.js |
| Fix approach | Thêm await, không refactor | Minimal change, risk thấp |

---

## 📝 KẾT QUẢ PHIÊN

### Phiên 2026-04-07 — Dashboard Feature
**Status:** ✅ Hoàn thành
**Builder:** Claude Code
**Files đã sửa:**
- `src/app/dashboard/page.tsx` — NEW
- `src/components/dashboard/KPICard.tsx` — NEW
- `src/components/dashboard/TrendChart.tsx` — NEW
- `src/lib/dashboard-queries.ts` — NEW
- `src/app/api/dashboard/route.ts` — NEW
- `src/middleware.ts` — MODIFIED (thêm protect /dashboard)

**AC Results:**
- [x] AC-1: 6 KPI cards render đúng data ✅
- [x] AC-2: Date picker filter hoạt động ✅
- [x] AC-3: Trend chart hiển thị đúng ✅
- [x] AC-NF-1: Lighthouse Performance 89 ✅
- [x] AC-NF-2: Responsive mobile OK ✅
- [x] AC-NF-3: Protected route OK ✅

**Vấn đề phát sinh:** Chưa phát hiện vào lúc test, nhưng login redirect bug xuất hiện sau khi deploy staging.

---
