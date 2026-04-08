# PRD-First Execution Model — Nguyên Tắc Làm Việc Với AI Builder

## Nguyên Tắc Cốt Lõi

> **"Sản phẩm không tốt = PRD có vấn đề, không phải Builder có vấn đề."**

Khi làm việc với AI coding agent (Claude Code, Cursor, Copilot Workspace...), **chất lượng output phụ thuộc 90% vào chất lượng spec (PRD)**, không phải vào AI model.

---

## 5 Nguyên Tắc Nền Tảng

### 1. PRD-First, Code-Second
Không có PRD → không code. Mọi feature/upgrade bắt đầu bằng PRD.

**Tại sao?** AI agent không biết "ý bạn là gì" nếu bạn không viết ra. Nó sẽ ĐOÁN — bịa tính năng, tự chọn tech stack, và build sai với sự tự tin tuyệt đối.

### 2. Single-Pass Target
PRD phải đủ chi tiết để Builder execute được trong **1 lần** (single pass).

**Tại sao?** Mỗi lần iteration với AI agent tốn token (tiền). PRD tốt = 1 lần chạy đúng (~$0.004). PRD tệ = 5 lần chạy sai (~$0.02+).

### 3. Blame the Spec
Output không đạt? **Check PRD trước.** 90% lỗi nằm ở spec, không phải execution.

**Flow khi output sai:**
```
Output sai?
├── Spec thiếu detail? → Bổ sung section vào PRD
├── Spec sai logic? → Fix spec, re-execute
└── Technical blocker? → Ghi "Known Issues"
```

### 4. PRD is an Asset
PRD lưu lại, version control, tái sử dụng. Mỗi PRD tốt = đầu tư cho tương lai.

**Ví dụ:** PRD cho "Dashboard feature" hôm nay → template cho "Admin panel" ngày mai.

### 5. Zero Context for Builder
Builder chỉ đọc `CLAUDE.md` + `handoff.md` + `spec/`. Không search thêm, không hỏi, không đoán.

**Hệ quả:** Mọi knowledge cần thiết PHẢI có sẵn trong brief. Nếu thiếu → AI sẽ bịa.

---

## Mô Hình Phân Vai

```
CEO / PM (con người)
    │ Ý tưởng / Yêu cầu
    ▼
Orchestrator (AI PM — vd: Antigravity)     ← $0
    │ PRD + System Design
    │ CLAUDE.md + Handoff
    ▼
Builder (AI Coder — vd: Claude Code)       ← ~$0.004/request
    │ Execute code
    │ Báo cáo kết quả
    ▼
Orchestrator (QA Monitor)                  ← $0
    │ Kiểm tra output vs PRD
    │ Báo cáo cho CEO
    ▼
CEO / PM
    │ Approve / Request changes
    └── Nếu thay đổi → quay lại Orchestrator update PRD
```

**CEO chỉ làm 2 việc:**
1. Cung cấp ý tưởng / yêu cầu ban đầu
2. Review + approve/reject sản phẩm cuối cùng

**Tất cả phần còn lại → AI xử lý.**

---

## Phân Loại PRD

PRD KHÔNG phải một template duy nhất cho mọi thứ:

| Loại PRD | Mục đích | Builder |
|----------|---------|---------|
| **Builder PRD** (Code) | Phát triển phần mềm | Claude Code / Cursor |
| Content PRD | Sản xuất nội dung | Content pipeline |
| Campaign PRD | Chiến dịch marketing | Marketing agent |
| Education PRD | Thiết kế khóa học | Education team |

> **Repo này focus vào Builder PRD** — dành cho phát triển phần mềm.

---

## Feedback Loop — Cải Thiện Liên Tục

```
PRD v1 → Execute → Output
                      │
              Output đạt?
              ├── YES → Ship + Lưu PRD thành template tái dùng
              └── NO  → Phân tích:
                   ├── Spec thiếu detail? → Bổ sung section vào template
                   ├── Spec sai logic? → Fix spec, re-execute
                   └── Technical blocker? → Ghi "Known Issues" vào CLAUDE.md

Mỗi iteration: Template PRD TỐT HƠN
→ Lần sau: ít iteration hơn
→ Hội tụ: Single-pass success rate tăng dần
```

---

## Tại Sao Đây Là Cách Tối Ưu Nhất?

| # | Lợi ích | Chi tiết |
|---|---------|---------|
| 1 | **Chi phí thấp** | PRD ($0 qua AI PM) → Builder chạy 1 lần (~$0.004) |
| 2 | **Chất lượng cao** | Builder tập trung "làm thế nào" thay vì đoán "làm gì" |
| 3 | **Mở rộng được** | PRD platform-agnostic — hôm nay Claude Code, ngày mai tool khác |
| 4 | **Debug nhanh** | Fix spec (miễn phí) thay vì fix code (tốn token) |
| 5 | **Tái sử dụng** | Mỗi PRD = tài sản cho project tương tự trong tương lai |

---

## Khi Nào Chiến Lược Này Hết Cần?

- Khi AI Builder tự viết spec tốt bằng human PM → không cần PRD riêng
- Khi token cost ≈ $0 → không cần tối ưu, cho Builder tự khám phá
- Khi AI có persistent memory xuyên session → không cần brief mỗi lần

**Cho đến lúc đó:** PRD-First vẫn là cách tiết kiệm nhất, chất lượng nhất.
