# 🚀 Antigravity Workflows — PRD & Handoff Protocol

> **Hệ thống quản lý dự án AI-Native cho team dùng Claude Code (hoặc AI coding agent tương đương)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Vấn Đề Này Giải Quyết Gì?

Khi làm việc với AI coding agent (Claude Code, Cursor, Copilot Workspace...), bạn sẽ gặp 3 vấn đề phổ biến:

1. **AI đoán bừa** — Không có PRD, AI tự bịa tính năng, tự chọn tech stack, build sai với sự tự tin tuyệt đối
2. **Mất context giữa các phiên** — Sau mỗi lần `/clear` hoặc đổi session, AI quên sạch mọi thứ
3. **Prompt Fatigue** — Phải giải thích đi giải thích lại cùng một yêu cầu, dẫn đến nợ kỹ thuật

**Giải pháp:** 2 workflow chuẩn hóa — **PRD** (Product Requirements Document) và **Handoff** (Sổ Bàn Giao) — tạo thành cặp đôi **"bộ nhớ ngoài"** cho AI agent.

```
┌─────────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│  👤 CEO / PM        │     │  🤖 Antigravity (PM) │     │  🔨 Claude Code     │
│  Ý tưởng / Yêu cầu │────▶│  PRD + Handoff       │────▶│  Execute code       │
│  Review + Approve   │◀────│  QA + Monitor        │◀────│  Báo cáo kết quả    │
└─────────────────────┘     └──────────────────────┘     └─────────────────────┘
```

---

## 📁 Cấu Trúc Repo

```
antigravity-workflows/
├── README.md                          ← Bạn đang ở đây
├── LICENSE
│
├── docs/
│   ├── prd-workflow.md                ← Hướng dẫn chi tiết workflow /prd
│   ├── handoff-workflow.md            ← Hướng dẫn chi tiết workflow /handoff
│   ├── concepts/
│   │   ├── prd-first-execution.md     ← Triết lý PRD-First
│   │   ├── 4-layer-architecture.md    ← Kiến trúc 4 tầng PRD
│   │   └── skill-philosophy.md        ← Triết lý Skill & Workflow
│   └── getting-started.md            ← Hướng dẫn bắt đầu nhanh
│
├── templates/
│   ├── builder-prd-template.md        ← Template PRD 16 sections (copy & dùng)
│   ├── handoff-template.md            ← Template Sổ Bàn Giao (copy & dùng)
│   └── claude-md-template.md          ← Template CLAUDE.md cho project
│
├── examples/
│   ├── prd-example-dashboard.md       ← Ví dụ PRD thực tế: Dashboard feature
│   └── handoff-example-bugfix.md      ← Ví dụ Handoff thực tế: Bug fix
│
└── workflows/
    ├── prd.md                         ← Workflow file (cho AI agent đọc)
    └── handoff.md                     ← Workflow file (cho AI agent đọc)
```

---

## ⚡ Bắt Đầu Nhanh (5 phút)

### Bước 1: Clone repo
```bash
git clone https://github.com/thongphan/antigravity-workflows.git
```

### Bước 2: Copy templates vào project
```bash
# Copy template PRD
cp templates/builder-prd-template.md your-project/.claude/prd/PRD_feature-name.md

# Copy template Handoff
cp templates/handoff-template.md your-project/.claude/handoff.md

# Copy CLAUDE.md (nếu chưa có)
cp templates/claude-md-template.md your-project/CLAUDE.md
```

### Bước 3: Điền PRD → Tạo Handoff → Giao Claude Code
```bash
# Mở Claude Code trong project
cd your-project
claude

# Paste prompt chuẩn:
# "Xác nhận em đang ở dự án /full/path/to/your-project rồi đọc .claude/handoff.md và thực thi toàn bộ task được giao."
```

**📖 Đọc chi tiết:** [Hướng dẫn bắt đầu nhanh](docs/getting-started.md)

---

## 🧠 Triết Lý Cốt Lõi

### "Sản phẩm không tốt = PRD có vấn đề, không phải Builder có vấn đề."

| Nguyên tắc | Giải thích |
|------------|-----------|
| **PRD-First, Code-Second** | Không có PRD → không code. Mọi feature bắt đầu bằng PRD |
| **Single-Pass Target** | PRD đủ chi tiết để AI execute được trong 1 lần |
| **Blame the Spec** | Output sai? Check PRD trước. 90% lỗi nằm ở spec |
| **Zero Context for Builder** | Builder chỉ đọc CLAUDE.md + Handoff. Không đoán, không hỏi thêm |
| **Self-Contained Handoff** | Sau `/clear`, handoff.md là nguồn sự thật DUY NHẤT |

---

## 📊 Workflow Overview

### Luồng PRD (Khi build feature mới)
```
Yêu cầu từ PM/CEO
       │
       ▼
┌──────────────────┐
│ /prd Workflow     │
│                   │
│ Vòng 1: Context   │──── Vấn đề? Ai dùng? KPIs? Ranh giới?
│ Vòng 2: Features  │──── Tính năng? Kiến trúc? UI?
│ Vòng 3: Execution │──── NFR? Timeline? Rủi ro?
│                   │
│ ► Output: PRD.md  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ /handoff Workflow │
│                   │
│ ► handoff.md      │──── Task + Context + Build Order
│ ► spec/*.md       │──── Knowledge files
│ ► CLAUDE.md       │──── Project instructions
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Claude Code       │
│                   │
│ Code → Test →     │
│ Fix → Verify      │
│                   │
│ ► Ghi kết quả    │
│   vào handoff.md  │
└──────────────────┘
```

### Luồng Handoff (Khi fix bug / task nhỏ)
```
Task từ PM
    │
    ▼
┌──────────────────┐
│ /handoff Workflow │──── Bỏ qua PRD, viết task trực tiếp
│ ► handoff.md      │
└────────┬─────────┘
         │
         ▼
    Claude Code
```

---

## 📚 Tài Liệu Chi Tiết

| Tài liệu | Mô tả | Link |
|-----------|--------|------|
| **PRD Workflow** | Hướng dẫn đầy đủ tạo PRD 16 sections | [docs/prd-workflow.md](docs/prd-workflow.md) |
| **Handoff Workflow** | Hướng dẫn đầy đủ tạo Sổ Bàn Giao | [docs/handoff-workflow.md](docs/handoff-workflow.md) |
| **PRD-First Execution** | Triết lý PRD-First | [docs/concepts/prd-first-execution.md](docs/concepts/prd-first-execution.md) |
| **4-Layer Architecture** | Kiến trúc 4 tầng PRD | [docs/concepts/4-layer-architecture.md](docs/concepts/4-layer-architecture.md) |
| **Skill Philosophy** | Triết lý Skill & Workflow | [docs/concepts/skill-philosophy.md](docs/concepts/skill-philosophy.md) |
| **Getting Started** | Bắt đầu nhanh | [docs/getting-started.md](docs/getting-started.md) |

---

## 🎯 Ai Nên Dùng?

- **Solo developer** dùng Claude Code / Cursor để build sản phẩm
- **Team nhỏ** muốn chuẩn hóa quy trình làm việc với AI coding agent  
- **PM/Tech Lead** muốn AI agent execute đúng yêu cầu từ lần đầu
- **Bất kỳ ai** đang mệt mỏi với việc phải giải thích lại yêu cầu cho AI mỗi phiên

---

## 🤝 Contributing

Contributions welcome! Nếu bạn có cải tiến cho workflow, template, hoặc muốn chia sẻ ví dụ thực tế — hãy mở PR.

---

## 📜 License

MIT License — Thoải mái fork, sửa đổi, và dùng cho project của bạn.

---

> **Antigravity** — Built by [Thông Phan](https://thongphan.com) team. Hệ thống AI-native workflow đang vận hành thực tế cho 10+ dự án production.
