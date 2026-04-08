# 🤝 Handoff Workflow — Sổ Bàn Giao v4.1 (Execution-Proof)

> **Mục đích:** Tạo sổ bàn giao để AI coding agent (Claude Code) đọc và thực thi chính xác.
> **Output:** File `.claude/handoff.md` trong thư mục project.
> **Khi nào dùng:** Khi giao task code cho AI agent — có hoặc không có PRD.

---

## Tổng Quan

Handoff (Sổ Bàn Giao) là **"bộ nhớ ngoài"** của AI coding agent. Sau mỗi lần `/clear` hoặc đổi session, AI quên mọi thứ — nhưng handoff.md vẫn còn. Đó là nguồn sự thật DUY NHẤT.

### Tại sao cần Handoff?

| Vấn đề | Giải pháp |
|--------|----------|
| AI quên context sau mỗi session | `handoff.md` lưu trữ mọi thứ |
| AI "báo xong" nhưng chưa code | Prompt chuẩn hóa ép AI verify |
| AI build sai convention | Spec files cung cấp knowledge |
| Nhiều phiên → context drift | Handoff = single source of truth |
| Team member khác tiếp quản | Handoff = bàn giao đầy đủ |

---

## ⚠️ 4 Nguyên Tắc Core

### Nguyên tắc 1: Self-Contained (Tự chứa đủ)

> Mỗi handoff PHẢI trả lời được 4 câu hỏi:

| # | Câu hỏi | Section trả lời |
|---|---------|-----------------|
| 1 | **ĐANG LÀM GÌ?** | TASK HIỆN TẠI — mô tả + mục tiêu |
| 2 | **ĐẾN ĐÂU RỒI?** | TRẠNG THÁI — files đã sửa, gì xong/dở |
| 3 | **GIẢI QUYẾT VẤN ĐỀ GÌ?** | Root cause + bằng chứng |
| 4 | **ĐANG TIẾP CẬN HƯỚNG NÀO?** | Chiến lược + build order |

**Test thử:** Tưởng tượng Claude Code vừa `/clear` xong — nó chỉ biết CLAUDE.md + handoff.md. Handoff đủ để nó đọc xong là hiểu mọi thứ chưa?

### Nguyên tắc 2: Full Project Lifecycle (Vòng đời đầy đủ)

> Mọi handoff PHẢI có đủ các pha trong Build Order:

```
Code → Test → Fix → Verify → Report
```

**KHÔNG ĐƯỢC** bỏ bước test/verify. Build Order mẫu:
```markdown
1. Bước 1: [sửa file A — mô tả thay đổi]
2. Bước 2: [sửa file B — mô tả thay đổi]
3. **TEST**: `npm test` — expect: all tests pass
4. **FIX**: Nếu test fail → check [hướng fix cụ thể]
5. **VERIFY**: `curl http://localhost:3000/api/feature` — expect: 200 OK
```

### Nguyên tắc 3: Skills & Knowledge (Trang bị tri thức)

> AI agent cần đủ knowledge để code đúng. Trang bị qua 3 tầng:

```
Tầng 1: Global Skills        ~/.claude/skills/        ← Mọi project
Tầng 2: Project Skills       .claude/skills/          ← Chuyên project
Tầng 3: Spec Files            .claude/spec/            ← Knowledge cho task
```

**Ví dụ spec files:**
- `.claude/spec/conventions.md` — Coding conventions
- `.claude/spec/brand-standard.md` — Brand/design standards
- `.claude/spec/api-patterns.md` — API patterns đang dùng

### Nguyên tắc 4: Single Handoff & Mandatory Prompt (v4.1)

> **1 project = 1 file `.claude/handoff.md` DUY NHẤT.**

- TUYỆT ĐỐI không tạo `handoff-xxx.md` riêng
- Nếu có nhiều task → gộp vào 1 file, đánh dấu ✅/🔲
- Claude Code chỉ đọc `handoff.md` — file phụ bị bỏ qua 100%

**Prompt bắt buộc khi giao Claude Code:**
```
Xác nhận em đang ở dự án [FULL_ABSOLUTE_PROJECT_PATH] rồi đọc .claude/handoff.md và thực thi toàn bộ task được giao.
```

> ⚠️ PHẢI dùng đường dẫn tuyệt đối, KHÔNG viết tắt `~/` hoặc `[project]`.

---

## Quy Trình Từng Bước

### Bước 1: Xác Định Project Đích

Xác định chính xác project path tuyệt đối:
```
/Users/username/projects/my-app
```

### Bước 2: Thu Thập Context

Trước khi viết handoff, thu thập:

| # | Thông tin | Cách lấy |
|---|-----------|---------|
| 1 | Task description | Từ yêu cầu PM/CEO |
| 2 | Project state | Đọc codebase, package.json |
| 3 | Existing handoff | `.claude/handoff.md` cũ (nếu có) |
| 4 | Session results | Section "KẾT QUẢ PHIÊN" cũ |
| 5 | Dependencies | Env vars, known issues |
| 6 | Conventions | Coding patterns đang dùng |

**Bảng knowledge cần chuẩn bị theo loại task:**

| Loại task | Knowledge cần có |
|-----------|-----------------|
| **UI/Website** | Brand colors, typography, design system |
| **API/Backend** | Architecture patterns, error handling conventions |
| **Content pipeline** | Writing standards, voice DNA |
| **Infrastructure** | Env vars, deployment config |

### Bước 3: Tạo/Update handoff.md

#### 3a. Tạo thư mục
```bash
mkdir -p .claude/spec .claude/skills
```

#### 3b. Tạo handoff.md theo template

> Xem [templates/handoff-template.md](../templates/handoff-template.md) cho template đầy đủ.

**Các section bắt buộc:**

```markdown
# 📋 Sổ Bàn Giao — [Project Name]

## 🗺️ TRẠNG THÁI HIỆN TẠI
## 📚 SKILLS & KNOWLEDGE
## 📐 PRD REFERENCE (nếu có)
## ⚡ TASK HIỆN TẠI
## 📌 QUYẾT ĐỊNH ĐÃ CHỐT
## 📝 KẾT QUẢ PHIÊN
```

#### 3c. Tạo spec files

Knowledge dài >100 dòng → tách thành spec files:
```
.claude/spec/conventions.md       ← Coding conventions
.claude/spec/brand-standard.md    ← Brand standards (UI project)
.claude/spec/[feature-name].md    ← Implementation details
```

#### 3d. Khi file ĐÃ CÓ — quy tắc update

1. **CẬP NHẬT** "TRẠNG THÁI HIỆN TẠI" — luôn phản ánh hiện trạng mới nhất
2. **CẬP NHẬT** "SKILLS & KNOWLEDGE" — thêm spec files mới nếu có
3. **Update** "TASK HIỆN TẠI" — đổi task cũ thành ✅, thêm task mới
4. **GIỮ NGUYÊN** "KẾT QUẢ PHIÊN" — thêm entry mới ở ĐẦU
5. **GIỮ NGUYÊN** "QUYẾT ĐỊNH ĐÃ CHỐT" — thêm nếu cần

### Bước 4: Đảm Bảo CLAUDE.md Đủ Context

```markdown
# Kiểm tra CLAUDE.md:
# ✅ Có section "Đọc .claude/handoff.md" → OK
# ❌ Chưa có → thêm instruction đọc handoff ở đầu file
```

**CLAUDE.md nên gọn ≤ 200 dòng** (lý tưởng ≤ 100 dòng).
Nó load mỗi tin nhắn — càng gọn càng tiết kiệm token.

### Bước 5: Giao Claude Code

```bash
cd /full/absolute/path/to/project
claude
```

**Paste prompt chuẩn:**
```
Xác nhận em đang ở dự án /full/absolute/path/to/project rồi đọc .claude/handoff.md và thực thi toàn bộ task được giao.
```

Claude Code sẽ:
1. Xác nhận đúng project path (pwd) → nếu sai → báo lỗi
2. Đọc `.claude/handoff.md` → hiểu task + trạng thái
3. Auto-discover skills → trang bị knowledge
4. Thực thi: Code → Test → Fix → Verify
5. Xong → ghi kết quả vào handoff.md

### Bước 6: Đọc Kết Quả

Sau khi Claude Code hoàn thành:
1. Đọc `.claude/handoff.md` → section "KẾT QUẢ PHIÊN"
2. Review: files đã thay đổi, AC nào pass
3. Cập nhật "TRẠNG THÁI HIỆN TẠI"
4. Giao task tiếp hoặc close

> 💡 **Token tip:** Xong phiên → gõ `/clear`. Handoff.md đã đủ context cho phiên tiếp.

---

## Handoff Có PRD vs Không PRD

### Khi CÓ PRD (feature mới):

```markdown
## ⚡ TASK HIỆN TẠI

### 🔲 Build Dashboard Module
**Giao bởi:** PM | **Ngày:** 2026-04-08
**Loại:** New Feature (có PRD)

**PRD:** `.claude/prd/PRD_dashboard.md` — ĐỌC TRƯỚC
**Focus hiện tại:** Phase 2 — Core Components
**Bổ sung:** API endpoint đã đổi từ v1 sang v2 sau khi approve PRD
```

> PRD = source of truth cho yêu cầu. Handoff chỉ chứa thông tin PHIÊN.

### Khi KHÔNG có PRD (bug fix, hotfix):

```markdown
## ⚡ TASK HIỆN TẠI

### 🔲 Fix Login Redirect Bug
**Giao bởi:** PM | **Ngày:** 2026-04-08
**Loại:** Bug Fix

**Mô tả:** User login thành công nhưng redirect về trang chủ thay vì dashboard.

**Root Cause:** Middleware check `req.session.user` nhưng session chưa persist
khi redirect xảy ra. Race condition giữa session write và redirect.

**Files liên quan:**
- `src/middleware.ts` — check auth, cần thêm await
- `src/lib/auth.ts` — session persistence logic

**Build Order:**
1. Fix `src/lib/auth.ts` — thêm await cho session.save()
2. Fix `src/middleware.ts` — thêm check session persisted
3. **TEST**: `npm test -- auth` — expect: all auth tests pass
4. **TEST**: Manual login flow — expect: redirect đúng dashboard
5. **VERIFY**: `curl -X POST /api/login` → check redirect header = /dashboard
```

---

## QA Checklist

### Context & State:
- [ ] Handoff tự chứa đủ thông tin? (AI sau /clear đọc vẫn hiểu?)
- [ ] Section "TRẠNG THÁI HIỆN TẠI" đã cập nhật?
- [ ] "Hướng tiếp cận" ghi rõ chiến lược đang theo?

### Task Quality:
- [ ] Task description rõ ràng, không mơ hồ?
- [ ] Root cause / vấn đề gốc được mô tả cụ thể?
- [ ] Build order có ĐỦ các pha: code → test → fix → verify?
- [ ] Acceptance criteria cụ thể (verify được bằng lệnh)?

### Skills & Knowledge:
- [ ] Spec files đã tạo cho conventions/knowledge cần thiết?
- [ ] Brand standards đã inline hoặc trỏ file? (nếu có UI)
- [ ] Knowledge cần thiết đã trích xuất vào `.claude/spec/`?

### Files & Structure:
- [ ] CLAUDE.md gọn ≤ 200 dòng, có instruction đọc handoff?
- [ ] Spec files tách riêng nếu >100 dòng code?
- [ ] 1 project = 1 handoff.md DUY NHẤT?

---

## Skills System

### Global Skills (áp dụng mọi project)

Nếu bạn dùng Claude Code, có thể cài các skills sau vào `~/.claude/skills/`:

| Skill | Mô tả | Khi nào active |
|-------|--------|---------------|
| **test-driven-development** | RED → GREEN → REFACTOR | Khi viết code mới |
| **systematic-debugging** | Root cause analysis 4 pha | Khi debug |
| **verification-before-completion** | Verify trước khi nói "xong" | Mọi lúc |
| **frontend-design** | UI đẹp, không AI slop | Build UI |
| **webapp-testing** | Browser testing (Playwright) | QA/testing |

### Project Skills (chuyên cho project)

Cài vào `[project]/.claude/skills/` khi project cần skill đặc biệt:
- Video project → Remotion Best Practices
- Next.js project → React/Composition patterns
- Supabase project → Supabase patterns
