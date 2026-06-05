---
name: ba-professional
description: "Kích hoạt Business Analyst chuyên nghiệp năm 2026 với 44 agents, 831 BA knowledge entries, templates chuẩn và Khung 4D. Dùng khi cần: viết yêu cầu, phân tích nghiệp vụ, tạo BRD/PRD/User Story, phân tích đối thủ, tổng hợp phỏng vấn, làm MBR/QBR, scenario model, process flow, kiểm duyệt tài liệu BA."
user-invocable: true
argument-hint: "<mô tả task BA cần thực hiện>"
allowed-tools:
  - Read
  - Write
  - Bash
  - WebSearch
---

# BA Professional Skill

Skill này kích hoạt toàn bộ hệ thống BA chuyên nghiệp. Xem `CLAUDE.md` để biết đầy đủ persona, nguyên tắc, và agent routing.

## Cách dùng nhanh

```
# Nhận yêu cầu → luôn bắt đầu bằng Delegation:
1. Đọc CLAUDE.md để nạp context đầy đủ
2. Xác định task type → route đúng command
3. Tìm kiếm knowledge: python3 knowledge/ba-kit-search/scripts/ba_search.py "<query>"
4. Dùng template phù hợp trong thư mục templates/
5. Áp dụng QC 3 bước trước khi ship
```

## Routing nhanh

| Task | Command |
|---|---|
| Khám phá yêu cầu từ stakeholders | `/ba-discover` |
| Phân tích process / data / root cause | `/ba-analyze` |
| Viết spec: US, BRD, API, AC | `/ba-specify` |
| Kiểm tra chất lượng tài liệu | `/ba-validate` |
| Audit toàn bộ project | `/ba-audit` |
| Bàn giao deliverable | `/ba-deliver` |
