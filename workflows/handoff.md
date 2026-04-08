---
description: 🤝 Giao task cho AI coding agent qua per-project handoff
---

# /handoff — Giao Task cho AI Coding Agent (v4.1)

> **Mục đích:** Tạo sổ bàn giao TRONG THƯ MỤC PROJECT để AI agent đọc và thực thi.
> **Template:** `templates/handoff-template.md`
> **Output:** File `.claude/handoff.md` trong project

---

## Nguyên Tắc Core

1. **Self-Contained** — Handoff trả lời 4 câu: Đang làm gì? Đến đâu? Vấn đề gì? Hướng nào?
2. **Full Lifecycle** — Build Order phải có: Code → Test → Fix → Verify
3. **Knowledge** — Spec files cung cấp conventions, brand standards, patterns
4. **Single File** — 1 project = 1 handoff.md DUY NHẤT

---

## Quy Trình

### Bước 1: Xác định project
### Bước 2: Thu thập context (codebase, existing handoff, knowledge)
### Bước 3: Tạo/Update `.claude/handoff.md` theo template
### Bước 4: Tạo spec files nếu cần (`.claude/spec/`)
### Bước 5: Đảm bảo CLAUDE.md có instruction đọc handoff
### Bước 6: Giao AI agent với prompt chuẩn:

```
Xác nhận em đang ở dự án [FULL_ABSOLUTE_PROJECT_PATH] rồi đọc .claude/handoff.md và thực thi toàn bộ task được giao.
```

### Bước 7: Đọc kết quả trong "KẾT QUẢ PHIÊN"

---

## QA Checklist

- [ ] Handoff tự chứa đủ? (AI sau /clear đọc vẫn hiểu?)
- [ ] Build order có đủ: code → test → fix → verify?
- [ ] AC cụ thể (verify được bằng lệnh)?
- [ ] CLAUDE.md gọn ≤ 200 dòng?
- [ ] 1 project = 1 handoff.md?
