---
description: 📐 Tạo PRD v2.0 chuẩn 16 sections — Gọi /prd [project] [mô tả feature]
---

# /prd — Tạo Builder PRD v2.0

> **Mục đích:** Tạo PRD đầy đủ 16 sections (4 layers) cho software/system/app/web.
> **Template:** `templates/builder-prd-template.md`
> **Output:** File PRD tại `[project]/.claude/prd/PRD_[feature-name].md`

---

## Khi Nào Dùng

- Trước khi build feature mới, refactor lớn, hoặc tạo sản phẩm mới
- Khi cần tài liệu hóa yêu cầu để nhiều người/agent đọc được

## Khi Nào KHÔNG Dùng

- Task nhỏ (fix bug, hotfix, tweak UI) → dùng `/handoff` trực tiếp
- Thảo luận ý tưởng chưa rõ → brainstorming trước, PRD sau

---

## Phase 1: PRD Elicitation — Khai Thác Yêu Cầu (3 vòng hỏi)

> KHÔNG dump tất cả câu hỏi cùng lúc. Hỏi theo 3 vòng, mỗi vòng 3-4 câu.

### 🔵 VÒNG 1: CONTEXT & SCOPE (Câu 1-4)

1. **BÀI TOÁN** → Section 1: Problem Statement
2. **NGƯỜI DÙNG** → Section 2: Target Users
3. **MỤC TIÊU ĐO ĐƯỢC** → Section 3: Goals & Metrics
4. **RANH GIỚI** → Section 7: Boundary

### 🟡 VÒNG 2: FEATURES & ARCHITECTURE (Câu 5-7)

5. **TÍNH NĂNG CHÍNH** → Section 5: Functional Requirements (P0/P1/P2)
6. **KIẾN TRÚC & TECH** → Section 8: System Design
7. **GIAO DIỆN** → Section 9: Design Spec

### 🔴 VÒNG 3: EXECUTION & RISKS (Câu 8-10)

8. **YÊU CẦU PHI CHỨC NĂNG** → Section 6: Non-Functional Requirements
9. **TIMELINE & ƯU TIÊN** → Section 12: Timeline & Phases
10. **RỦI RO & CÂU HỎI MỞ** → Sections 13-14

---

## Phase 2: Viết PRD (16 Sections, 4 Layers)

1. Đọc template: `templates/builder-prd-template.md`
2. Tạo thư mục: `mkdir -p [project-dir]/.claude/prd`
3. Viết PRD đầy đủ 16 sections theo 4 tầng
4. Lưu: `[project-dir]/.claude/prd/PRD_[feature-name].md`

---

## Phase 3: Review & Approve

- Trình bày PRD → highlight Open Questions → chờ approve

---

## Phase 4: Post-Approval → Handoff

- Tạo handoff tham chiếu PRD → giao AI agent thực thi
