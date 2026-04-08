# [Project Name] — Claude Code Instructions

> **Mục tiêu**: [Mô tả ngắn mục tiêu project]
> **Tech Stack**: [vd: Next.js 15, TypeScript, Supabase, Vercel]
> **Working Directory**: `[/full/absolute/path/to/project]`

## ⚠️ BẮT BUỘC — ĐỌC TRƯỚC KHI LÀM BẤT CỨ GÌ

### 1. Đọc Sổ Bàn Giao
```
Đọc file: .claude/handoff.md
```
File này chứa:
- **TASK HIỆN TẠI** — task cụ thể được giao
- **QUYẾT ĐỊNH ĐÃ CHỐT** — design decisions đã approve, KHÔNG thay đổi
- **KẾT QUẢ PHIÊN** — context từ các phiên trước

**Quy tắc:**
- Nếu có task trong "TASK HIỆN TẠI" → hỏi: "Em thấy task [tên] trong sổ bàn giao. Bắt đầu không?"
- Nếu không có task → hỏi cần gì
- KHÔNG tự ý thay đổi design decisions đã chốt

### 2. Khi kết thúc session — BẮT BUỘC
```
→ CẬP NHẬT kết quả vào .claude/handoff.md:
  - Thêm entry mới ở ĐẦU mục "KẾT QUẢ PHIÊN"
  - Ghi: Status, files đã thay đổi, test results, đang dở gì
  - Đánh dấu Acceptance Criteria nào đã đạt
  - Ghi chú cho PM nếu cần
```

### 3. Implementation Specs
```
Nếu cần đọc chi tiết kỹ thuật → xem thư mục .claude/spec/
Chỉ đọc khi cần, KHÔNG đọc tất cả từ đầu.
```

---

## PROJECT OVERVIEW

[Mô tả ngắn gọn project — 2-3 câu]

## FILE STRUCTURE

```
src/
├── components/     — UI components
├── lib/           — Utilities, helpers
├── api/           — API routes
├── styles/        — CSS files
└── ...
```

## CRITICAL RULES

- [Rule 1 — vd: Không tự ý thêm dependency mới]
- [Rule 2 — vd: Mọi API call phải có error handling]
- [Rule 3 — vd: Commit message format: type(scope): description]

## ENVIRONMENT

### Credentials
```
[Env vars cần thiết — KHÔNG ghi giá trị thật vào đây]
DATABASE_URL=...
API_KEY=...
```

### Setup
```bash
npm install
npm run dev
```

## CONVENTIONS

- [Convention 1 — vd: Components dùng PascalCase]
- [Convention 2 — vd: CSS dùng BEM hoặc kebab-case]
- [Convention 3 — vd: Tests ở cùng thư mục với source]

---

*File này load tự động ở đầu mỗi session Claude Code.*
*Sau khi đọc → đọc tiếp `.claude/handoff.md` để nắm task hiện tại.*
