# Skill Philosophy — Triết Lý Skill & Workflow Trong Antigravity

## Core Insight

Hệ thống Antigravity dùng **"Skills"** thay vì generic persona để tạo output nhất quán, chất lượng cao. Triết lý này dựa trên một insight quan trọng:

> **Chất lượng output của AI phụ thuộc vào độ chính xác của MÔ TẢ SẢN PHẨM CUỐI CÙNG.**

- Skill KHÔNG phải một "vai trò" (ví dụ: "Bạn là copywriter")
- Skill là một **quy trình chuyển đổi cụ thể** (ví dụ: "Chuyển topic thành PRD 16 sections theo template v2.0 với QA checklist 12 điểm")
- Nếu bạn không mô tả được sản phẩm cuối cùng ở mức chi tiết → bạn không thể tạo skill đáng tin cậy

---

## 3 Trụ Cột

### 1. Product-Defined Instruction (Mô tả sản phẩm quyết định chất lượng)

Mỗi skill phải định nghĩa rõ:
- **Structure:** Cấu trúc output — bao nhiêu section, heading nào, format gì
- **Rules:** Quy tắc bắt buộc — cái gì PHẢI có, cái gì KHÔNG ĐƯỢC có
- **Quality Gate:** Tiêu chí kiểm tra — checklist cụ thể để verify

**Ví dụ:**
```
Skill: /prd
├── Structure: 16 sections, 4 layers
├── Rules: Không section nào được bỏ, dùng con số cụ thể
└── Quality Gate: QA checklist 12 điểm (completeness, precision, actionability)
```

### 2. Consistency via Standardization (Nhất quán nhờ chuẩn hóa)

Skills đóng gói instructions lặp đi lặp lại thành workflow vĩnh viễn:

| Lợi ích | Chi tiết |
|---------|---------|
| **Giảm Prompt Fatigue** | Không cần giải thích lại rules mỗi session |
| **Output nhất quán** | Thứ Hai = Thứ Sáu = Tháng sau = cùng chất lượng |
| **Auto-Fail Mechanisms** | Quality gates bắt buộc — AI không thể skip |

### 3. Workflow vs. Persona (Quy trình vs. Nhân vật)

- **Persona** (ví dụ: Antigravity, Po) = có thể nắm giữ nhiều skills
- **Workflow** (ví dụ: `/prd`, `/handoff`) = đường dẫn thực thi của một skill cụ thể
- Workflow cung cấp: cấu trúc, nguồn dữ liệu, quy tắc validation cho từng task

```
Antigravity (Persona)
├── /prd (Workflow) → Skill: tạo PRD 16 sections
├── /handoff (Workflow) → Skill: tạo Sổ Bàn Giao
├── /deep-research (Workflow) → Skill: nghiên cứu sâu
└── /content-factory (Workflow) → Skill: sản xuất content
```

---

## Xây Dựng Skill Mới — 3 Phase

### Phase A: Final Product Definition (Định nghĩa "cái gì ra cuối cùng")

Trước khi viết instruction, định nghĩa chính xác output:

```markdown
## Product Definition
- **Name:** /prd
- **Output:** File .md theo template 16 sections
- **Structure:** 4 tầng (Context → Scope → Blueprint → Execution)
- **Anti-Patterns:** Không được bỏ section, không dùng từ mơ hồ
- **Quality Gate:** QA checklist pass 100%
```

### Phase B: Instruction Encoding (Mã hóa hướng dẫn)

Tạo `SKILL.md` chia process thành phases logic:

```markdown
## Phases
- Phase 0 (Setup): Thu thập context từ project + knowledge base
- Phase 1 (Elicit): Hỏi 10 câu qua 3 vòng
- Phase 2 (Write): Viết 16 sections theo template
- Phase 3 (QA): Chạy QA checklist
- Phase 4 (Review): Trình bày + chờ approve
```

### Phase C: Execution Mapping (Ánh xạ thực thi)

Map skill thành workflow file:

```
.agent/workflows/prd.md          ← Trigger file cho AI agent
├── Force đọc SKILL.md ở đầu session
├── Define input/output format
└── Include QA checklist
```

---

## Áp Dụng Cho PRD & Handoff

### Skill: /prd
| Yếu tố | Chi tiết |
|---------|---------|
| **Product** | File PRD 16 sections, 4 layers |
| **Structure** | Template chuẩn hóa |
| **Process** | 3 vòng hỏi → làm giàu → viết → QA |
| **Quality Gate** | 12-point checklist |

### Skill: /handoff
| Yếu tố | Chi tiết |
|---------|---------|
| **Product** | File handoff.md self-contained |
| **Structure** | 6 sections bắt buộc |
| **Process** | Thu thập context → viết → verify self-contained |
| **Quality Gate** | 4 câu hỏi test + QA checklist |

---

## Tại Sao Approach Này Hiệu Quả?

1. **Reproducible:** Bất kỳ ai (người hoặc AI) đọc workflow → tạo ra output cùng chất lượng
2. **Scalable:** Thêm skill mới = thêm file, không cần thay đổi hệ thống
3. **Debuggable:** Output sai? Check skill definition → tìm rule nào thiếu → bổ sung
4. **Transferable:** Team member mới đọc workflow files → biết cách làm ngay
