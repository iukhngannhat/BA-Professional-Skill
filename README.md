# BA Professional Skill
> Business Analyst Chuyên Nghiệp Năm 2026
> Tổng hợp: BA-Kit v3.5.0 (44 agents) × NotebookLM "Claude Cowork Mastery"

---

## Skill này làm được gì?

Biến bất kỳ AI nào (Claude, Antigravity, ChatGPT) thành một **BA chuyên nghiệp** với:
- 🧠 **44 agent chuyên biệt** — từ discovery đến delivery
- 📚 **831 BA knowledge entries** — 23 domains có thể tìm kiếm
- 📋 **5 templates sẵn dùng** — Project Brief, Competitive Analysis, MBR/QBR, Scenario Model, User Interview
- 🎯 **Khung 4D** — Delegation, Description, Discernment, Diligence
- 🔍 **6 lệnh workflow** — ba-discover → ba-analyze → ba-specify → ba-validate → ba-audit → ba-deliver

---

## Cấu trúc thư mục

```
skill-for-ba-final/
│
├── 📄 README.md                    ← File này
├── 📄 SKILL.md                     ← Entry point cho Antigravity
├── 📄 CLAUDE.md                    ← Master system prompt (dùng làm CLAUDE.md project)
├── 📄 AI_System_Prompt_Rulebook.md ← Rulebook chi tiết đầy đủ
│
├── templates/                      ← 5 templates sẵn dùng
├── commands/                       ← 6 lệnh BA workflow
└── knowledge/ba-kit-search/        ← BM25+ knowledge engine (831 entries)
```

---

## Hướng dẫn sử dụng

### Cách 1 — Dùng với Antigravity IDE (khuyến nghị)

Skill này đã được đặt trong thư mục đúng. Antigravity sẽ tự nhận diện qua file `SKILL.md`.

Chỉ cần nói với AI:
```
"Hãy giúp tôi [mô tả task BA]"
```
Ví dụ:
- *"Hãy giúp tôi viết BRD cho tính năng đăng nhập SSO"*
- *"Phân tích đối thủ cạnh tranh trong mảng SaaS HR"*
- *"Tổng hợp 20 biên bản phỏng vấn người dùng thành báo cáo"*

---

### Cách 2 — Dùng với Claude Projects

1. Tạo một **Project mới** trong Claude.ai
2. Upload toàn bộ thư mục `skill-for-ba-final/` vào Project
3. Paste nội dung `CLAUDE.md` vào ô **Project Instructions**
4. Bắt đầu chat như bình thường

---

### Cách 3 — Dùng với bất kỳ AI nào (Claude, ChatGPT, Gemini...)

1. Mở file `CLAUDE.md`
2. Copy toàn bộ nội dung
3. Paste vào đầu cuộc chat như **system prompt** hoặc tin nhắn đầu tiên
4. Thêm câu: *"Từ giờ hãy làm việc theo đúng system prompt trên"*

---

### Cách 4 — Dùng với Claude Code / Cursor

1. Sao chép file `CLAUDE.md` vào thư mục gốc của project
2. Claude Code sẽ tự động đọc `CLAUDE.md` trước khi bắt đầu
3. Gõ lệnh `/init` nếu muốn khởi tạo lại

---

## Quy trình làm việc chuẩn (5 bước)

```
[1. NHẬN YÊU CẦU]          [2. THIẾT LẬP]           [3. GIAO VIỆC]
Đọc yêu cầu → D1 Delegation  → Mở đúng template  → Viết prompt I-T-O / C-T-R
Phân loại: A/B/C/D            Cấu hình context      "Tell AI what done looks like"
       ↓
[4. KIỂM DUYỆT]            [5. BÀN GIAO]
D3 Discernment              D4 Diligence
Open → Check 1 → Follow 1   Verify → Diligence Statement → Ship
```

---

## Sử dụng 6 Commands (lệnh nhanh)

Đọc file trong thư mục `commands/` và làm theo hướng dẫn:

| Command | Khi nào dùng | File |
|---|---|---|
| **ba-discover** | Bắt đầu dự án, thu thập yêu cầu từ stakeholders | `commands/ba-discover.md` |
| **ba-analyze** | Phân tích process, data, root cause, business rules | `commands/ba-analyze.md` |
| **ba-specify** | Viết User Story, BRD, API spec, Acceptance Criteria | `commands/ba-specify.md` |
| **ba-validate** | Kiểm tra chất lượng tài liệu đã viết | `commands/ba-validate.md` |
| **ba-audit** | Audit toàn bộ dự án — health dashboard | `commands/ba-audit.md` |
| **ba-deliver** | Bàn giao deliverable cuối cùng | `commands/ba-deliver.md` |

---

## Sử dụng 5 Templates

Copy template phù hợp → Điền vào chỗ trống `[...]` → Dùng ngay:

| Template | Dùng khi nào |
|---|---|
| `template-project-brief.md` | Kickoff dự án mới — Problem statement, Objectives, Success metrics |
| `template-competitive-analysis.md` | Phân tích 5 đối thủ — Comparison matrix, Gap identification |
| `template-user-interview-synthesis.md` | Tổng hợp 15–50 phỏng vấn thành executive report 8–12 trang |
| `template-mbr-qbr-deck.md` | Báo cáo tháng (5 slides) hoặc quý (8 slides) cho leadership |
| `template-scenario-model-guide.md` | Hướng dẫn xây Excel model 4 sheets với working formulas |

---

## Tìm kiếm Knowledge (831 entries)

```bash
# Tìm theo từ khóa
python3 knowledge/ba-kit-search/scripts/ba_search.py "acceptance criteria"

# Tìm trong domain cụ thể
python3 knowledge/ba-kit-search/scripts/ba_search.py "stakeholder power" --domain elicitation

# Tìm nhiều domain
python3 knowledge/ba-kit-search/scripts/ba_search.py "GDPR compliance" --multi-domain

# Xem thống kê
python3 knowledge/ba-kit-search/scripts/ba_search.py --stats

# Danh sách 23 domains
python3 knowledge/ba-kit-search/scripts/ba_search.py --list-domains
```

**23 Domains:** writing · elicitation · validation · nfr · process · prioritization · traceability · conflict · solution · systems · agile · identity · workshop · innovation · metrics · modeling · ux-research · business-rules · integration · compliance · communication · testing · data-analytics

---

## 3 Ví dụ thực tế (Case Studies trong Rulebook)

### Case 1: MBR Monthly Business Review
> Phân tích doanh số Q3, tìm lost sales, xuất PowerPoint 5 slides
```
Input: [dữ liệu bán hàng Q3]
Task: Phân tích, tìm tác nhân chính, tính lost sales estimate
Output: File .pptx 5 slides + Excel scenario model với working formulas
→ Dùng template: template-mbr-qbr-deck.md
```

### Case 2: User Interview Synthesis
> Tổng hợp 20 biên bản phỏng vấn → executive report
```
Input: [20 file transcript]
Task: Cluster themes, tìm contradictions, trích dẫn với [Transcript ID: Name]
Output: Executive report .docx 3000 từ + bibliography
→ Dùng template: template-user-interview-synthesis.md
```

### Case 3: Monthly Financial Reconciliation
> Đối soát sổ sách tháng
```
Input: bank-statements.csv + erp-export.xlsx + reconciliation template
Task: Match theo amount + date (± 2 ngày), flag variance >$5000
Output: Excel 3 sheets (matched / unmatched_bank / unmatched_erp) + memo
→ Thời gian: Từ 1 ngày xuống 45 phút
```

---

## Nguyên tắc vàng không được quên

> **"Ship với tên bạn = own 100% consequences. AI là tool, không phải scapegoat."**

**Trước khi gửi bất kỳ deliverable nào:**
1. ✅ Open the file — mở trực tiếp
2. ✅ Check 1 number — verify với nguồn gốc
3. ✅ Follow 1 thread — theo 1 luồng logic

---

## Nguồn gốc

| Nguồn | Đóng góp |
|---|---|
| [BA-Kit v3.5.0](https://github.com/olbboy/BA-Kit) | 44 agents, 831 knowledge entries, 6 commands, BM25+ search |
| NotebookLM "Claude Couse 2026" | Khung 4D, Work Anatomy, QC Rules, 5 templates thực chiến, 3 case studies |
