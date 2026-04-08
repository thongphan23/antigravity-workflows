# 🚀 Hướng Dẫn Bắt Đầu Nhanh

> **Thời gian setup:** ~10 phút
> **Yêu cầu:** Đã cài [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (hoặc AI coding agent tương đương)

---

## Bước 1: Chuẩn Bị Cấu Trúc Project

Mỗi project cần có cấu trúc thư mục sau:

```
your-project/
├── CLAUDE.md                    ← Instructions cho AI agent (load mỗi tin nhắn)
├── .claude/
│   ├── handoff.md               ← Sổ bàn giao (nguồn sự thật duy nhất)
│   ├── prd/
│   │   └── PRD_feature-name.md  ← PRD cho feature đang build
│   ├── spec/
│   │   ├── conventions.md       ← Coding conventions
│   │   └── brand-standard.md    ← Brand/design standards (nếu có UI)
│   └── skills/
│       └── [project-skills]/    ← Skills chuyên cho project này
├── src/
│   └── ...                      ← Source code
└── ...
```

### Tạo thư mục:
```bash
cd your-project
mkdir -p .claude/prd .claude/spec .claude/skills
```

---

## Bước 2: Copy Templates

### 2a. CLAUDE.md (bắt buộc)
```bash
cp templates/claude-md-template.md your-project/CLAUDE.md
```

Mở `CLAUDE.md` và điền các placeholder:
- `{{PROJECT_NAME}}` → tên project
- `{{PROJECT_GOAL}}` → mục tiêu chính
- `{{TECH_STACK}}` → tech stack đang dùng
- `{{WORKING_DIR}}` → đường dẫn tuyệt đối

> **Lưu ý:** CLAUDE.md nên **gọn ≤ 200 dòng** (lý tưởng ≤ 100 dòng). Nó load ở MỌI tin nhắn — càng gọn càng tiết kiệm token. Chi tiết dài → chuyển vào `.claude/spec/`.

### 2b. Handoff Template
```bash
cp templates/handoff-template.md your-project/.claude/handoff.md
```

### 2c. PRD Template (khi cần build feature mới)
```bash
cp templates/builder-prd-template.md your-project/.claude/prd/PRD_[feature-name].md
```

---

## Bước 3: Chọn Workflow Phù Hợp

### Khi nào dùng PRD?
| Tình huống | Dùng PRD? | Workflow |
|-----------|----------|---------|
| Build feature mới (vừa/lớn) | ✅ Có | `/prd` → `/handoff` |
| Refactor lớn, đổi kiến trúc | ✅ Có | `/prd` → `/handoff` |
| Tạo sản phẩm mới từ đầu | ✅ Có | `/prd` → `/handoff` |
| Fix bug | ❌ Không | `/handoff` trực tiếp |
| Hotfix nhỏ, tweak UI | ❌ Không | `/handoff` trực tiếp |
| Task < 10 phút | ❌ Không | Nói trực tiếp với Claude Code |

### Luồng có PRD:
```
1. Điền PRD (16 sections) → Review → Approve
2. Tạo Handoff (tham chiếu PRD) → Ghi task + build order
3. Giao Claude Code → Execute → Ghi kết quả
```

### Luồng không PRD:
```
1. Tạo/Update Handoff → Ghi task + root cause + build order
2. Giao Claude Code → Execute → Ghi kết quả
```

---

## Bước 4: Viết PRD (Nếu Cần)

Mở file PRD template và điền 16 sections theo 4 tầng:

### Tầng 1: CONTEXT — "TẠI SAO?" (ai đọc cũng hiểu)
- **Section 1:** Problem Statement — Vấn đề cốt lõi
- **Section 2:** Target Users — Ai sẽ dùng
- **Section 3:** Goals & Metrics — Mục tiêu đo được

### Tầng 2: SCOPE — "CÁI GÌ?" (ranh giới rõ ràng)
- **Section 4:** User Stories — Là [ai], tôi muốn [gì], để [lợi ích]
- **Section 5:** Functional Requirements — P0/P1/P2
- **Section 6:** Non-Functional Requirements — Performance, Security...
- **Section 7:** Boundary — Trong scope / Ngoài scope / Ràng buộc

### Tầng 3: BLUEPRINT — "NHƯ THẾ NÀO?" (AI đọc là code được)
- **Section 8:** System Design — Tech stack, File Map, Data Flow
- **Section 9:** Design Spec — UI/UX (nếu có)
- **Section 10:** API Contracts — Endpoint definitions
- **Section 11:** Patterns & Conventions — Code style

### Tầng 4: EXECUTION — "THEO THỨ TỰ NÀO?" (quản lý rủi ro)
- **Section 12:** Timeline & Phases — Build order
- **Section 13:** Risks & Mitigations — Rủi ro + giải pháp
- **Section 14:** Edge Cases & Open Questions — Trường hợp biên
- **Section 15:** Acceptance Criteria — Tiêu chí hoàn thành
- **Section 16:** Execution Log — Nhật ký (điền sau)

> **Mẹo:** Không cần viết perfect từ đầu. Viết thô → iterate. Quan trọng nhất là **Section 5** (Functional Req) và **Section 15** (AC).

---

## Bước 5: Tạo Handoff

Mở `.claude/handoff.md` và điền:

### Các section bắt buộc:
1. **TRẠNG THÁI HIỆN TẠI** — project đang ở đâu
2. **TASK HIỆN TẠI** — mô tả chi tiết task cần làm
3. **Build Order** — thứ tự thực hiện (PHẢI có bước TEST + VERIFY)
4. **Acceptance Criteria** — tiêu chí hoàn thành

### 4 câu hỏi mà Handoff PHẢI trả lời được:
1. ❓ **ĐANG LÀM GÌ?** — Task hiện tại, mục tiêu cụ thể
2. ❓ **ĐẾN ĐÂU RỒI?** — Tiến độ, files đã sửa
3. ❓ **GIẢI QUYẾT VẤN ĐỀ GÌ?** — Root cause, bằng chứng
4. ❓ **ĐANG TIẾP CẬN THEO HƯỚNG NÀO?** — Chiến lược, phương án

---

## Bước 6: Giao Claude Code

```bash
# Mở terminal, cd vào project
cd /full/absolute/path/to/your-project
claude
```

**Paste prompt chuẩn (BẮT BUỘC dùng path tuyệt đối):**
```
Xác nhận em đang ở dự án /full/absolute/path/to/your-project rồi đọc .claude/handoff.md và thực thi toàn bộ task được giao.
```

Claude Code sẽ:
1. ✅ Xác nhận đúng project path
2. 📖 Đọc `.claude/handoff.md` → hiểu task
3. 📖 Đọc `.claude/spec/` → conventions nếu cần
4. 🔨 Code → Test → Fix → Verify
5. 📝 Ghi kết quả vào handoff.md

---

## Bước 7: Sau Khi Claude Code Xong

1. **Đọc kết quả** trong `.claude/handoff.md` → section "KẾT QUẢ PHIÊN"
2. **Review** — files đã thay đổi, AC nào pass
3. **Tiếp tục** — giao task mới hoặc close

> **Token tip:** Xong phiên → gõ `/clear` trong Claude Code. Handoff.md đã đủ context cho phiên tiếp theo.

---

## 💡 Tips & Best Practices

### Tiết kiệm token
- CLAUDE.md ≤ 200 dòng — chi tiết dài → `.claude/spec/`
- Handoff.md = 1 file DUY NHẤT per project — không tạo nhiều file
- Dùng `/clear` sau mỗi phiên — handoff.md là bộ nhớ ngoài

### Chất lượng PRD
- Dùng CON SỐ cụ thể: "< 2s" thay vì "nhanh"
- Acceptance Criteria kèm lệnh verify: `curl -X POST ...` → expect `201`
- Ghi rõ Open Questions — AI sẽ KHÔNG tự quyết

### Build Order
- LUÔN có đủ 5 pha: Code → Test → Fix → Verify → Report
- Ghi rõ file nào sửa, sửa gì, thứ tự nào
- Dependencies rõ ràng — file A xong mới tới file B

### Làm việc theo team
- Mỗi người clone repo templates → customize cho project mình
- PRD dùng chung format → ai đọc cũng hiểu
- Handoff chuẩn hóa → bất kỳ AI agent nào cũng execute được
