# 📋 Sổ Bàn Giao — [Project Name]

> File này là kênh giao tiếp 2 chiều giữa PM/Orchestrator và AI Builder (Claude Code).
> ⚠️ File này là NGUỒN SỰ THẬT DUY NHẤT sau khi /clear — đọc kỹ trước khi làm.

---

## 🗺️ TRẠNG THÁI HIỆN TẠI

**Cập nhật lần cuối:** [YYYY-MM-DD HH:MM]
**Phiên bản hiện tại:** v[x.y]
**Tình trạng chung:** [Đang phát triển / Đang fix bug / Stable / Blocked]

### Đang ở đâu:
- [Mô tả ngắn gọn tiến độ tổng thể]
- Files đã sửa gần nhất: [list files]
- Gì đã XONG: [list]
- Gì đang DỞ: [list]

### Hướng tiếp cận hiện tại:
- [Chiến lược/phương án đang theo]
- [Lý do chọn hướng này]

---

## 📚 SKILLS & KNOWLEDGE

### Skills đã cài (auto-load khi cần):
- `~/.claude/skills/` — Global skills (nếu có)
- `.claude/skills/` — [list project skills nếu có]

### Spec files (ĐỌC TRƯỚC khi bắt đầu):
- `.claude/spec/[tên].md` — [mô tả]

### Conventions bắt buộc:
- [Convention 1 — inline hoặc trỏ file]
- [Convention 2]

---

## 📐 PRD REFERENCE (Nếu có)

> Khi task có PRD → đọc PRD TRƯỚC handoff. PRD = source of truth cho:
> Problem Statement, User Stories, System Design, AC, Patterns.
> Handoff chỉ chứa thông tin PHIÊN — trạng thái, tiến độ, ghi chú.

**PRD file:** `.claude/prd/PRD_[feature-name].md`
**PRD Status:** [Draft / Approved / In Progress]
**Key sections cần đọc TRƯỚC:**
- Section 8: System Design → File Map, Tech Stack
- Section 11: Patterns → Code conventions
- Section 15: Acceptance Criteria → Tiêu chí hoàn thành
- Section 12: Timeline → Build order

> Nếu KHÔNG có PRD (task nhỏ, fix bug, hotfix) → dùng section TASK bên dưới đầy đủ.

---

## ⚡ TASK HIỆN TẠI

### 🔲 [Tên task]
**Giao bởi:** [PM name / AI name] | **Ngày:** [YYYY-MM-DD]
**Loại:** [New Feature (có PRD) / Bug Fix / Hotfix / Refactor]

#### Nếu CÓ PRD:
**PRD:** `.claude/prd/PRD_[feature-name].md` — ĐỌC TRƯỚC
**Focus hiện tại:** [Phase nào? Task cụ thể nào?]
**Bổ sung:** [Context mới SAU khi PRD approve — gotchas, bài học phiên trước]

#### Nếu KHÔNG có PRD (bug fix, hotfix, task nhỏ):
**Mô tả:**
[Mô tả chi tiết — AI đọc là hiểu cần làm gì]

**Vấn đề gốc (Root Cause):**
[Mô tả rõ vấn đề đang giải quyết, bằng chứng cụ thể]

**Files liên quan:**
- `path/to/file` — vai trò, trạng thái (đã sửa / cần sửa)

**Build Order (thứ tự thực hiện — PHẢI có test/verify):**
1. [Bước 1 — file nào, sửa gì]
2. [Bước 2 — file nào, sửa gì]
3. **TEST**: [Cách kiểm thử — lệnh gì, expect gì]
4. **FIX**: [Nếu test fail → sửa gì, retry]
5. **VERIFY**: [Lệnh cuối cùng để confirm thành công]

**Context & Constraints:**
- [Constraint 1]

**Acceptance Criteria:**
- [ ] AC-1: [tiêu chí 1]
- [ ] AC-2: [tiêu chí 2]

**Ghi chú từ PM:**
[Context quan trọng, gotchas, bài học từ phiên trước]

---

## 📌 QUYẾT ĐỊNH ĐÃ CHỐT

| Quyết định | Giá trị | Lý do |
|-----------|---------|-------|

---

## 📝 KẾT QUẢ PHIÊN

<!-- AI Builder: ghi kết quả ở ĐẦU mục này -->
<!-- BẮT BUỘC ghi: files đã sửa, gì đã xong, gì còn dở, vấn đề phát sinh -->

---
