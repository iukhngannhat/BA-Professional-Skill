# Scenario Model Guide — Hướng dẫn Xây dựng Excel Scenario Model
> Quy tắc: Luôn dùng WORKING FORMULAS — TUYỆT ĐỐI KHÔNG HARDCODE NUMBERS

---

## Nguyên tắc vàng

> **"Hardcode numbers = Technical debt. Working formulas = Reusable asset."**

Một Scenario Model chuẩn phải:
- ✅ Dùng công thức trỏ về Sheet Input
- ✅ Tô màu VÀNG các ô có thể thay đổi
- ✅ Tự động tính toán khi thay đổi input
- ❌ KHÔNG điền số trực tiếp vào cell tính toán
- ❌ KHÔNG merge cell trong vùng data

---

## Cấu trúc 4 Sheets bắt buộc

### Sheet 1: INPUT PARAMETERS 🟡
> Tô màu vàng tất cả ô input — người dùng chỉ được thay đổi ở đây

**Ví dụ Retail:**
```
| Parameter          | Value    | Unit  | Notes            |
|--------------------|----------|-------|------------------|
| Base Traffic       | 10,000   | visits/day | 8-week average |
| Conversion Rate    | 3.5%     | %     | Adjustable       |
| Average Order Value| 850,000  | VNĐ   | Per transaction  |
| Promotion Discount | 15%      | %     | Current campaign |
| Inventory Level    | 80%      | %     | Stock availability|
```

**Ví dụ DCF:**
```
| Parameter        | Value | Unit | Notes          |
|------------------|-------|------|----------------|
| Revenue Growth   | 25%   | %    | Year 1         |
| Gross Margin     | 65%   | %    |                |
| Discount Rate    | 12%   | %    | WACC           |
| Terminal Growth  | 3%    | %    |                |
```

---

### Sheet 2: SCENARIOS
> Mọi ô trong sheet này PHẢI dùng công thức `=Input!B2` không được gõ số trực tiếp

**3 Kịch bản bắt buộc:**

| Metric | Base Case | Optimistic (Bull) | Pessimistic (Bear) |
|---|---|---|---|
| Revenue | `=Input!B2 * Input!B3` | `=Base*1.2` | `=Base*0.8` |
| Gross Profit | `=Revenue*Input!B5` | | |
| [KPI khác] | | | |

**Cách tạo multiple scenarios:**
1. Đặt biến điều chỉnh trong Sheet Input
2. Dùng `=IF(Scenario="Bull", Input!Bull_Value, Input!Base_Value)` hoặc Data Table
3. Hoặc dùng Excel Scenario Manager (Data → What-If Analysis → Scenario Manager)

---

### Sheet 3: WEEKLY DETAIL
> Phân tích chi tiết theo tuần — dùng công thức tham chiếu từ Sheet Scenarios

```
| Week | Revenue | Traffic | Conversion | Promo Active? |
|------|---------|---------|------------|---------------|
| W1   | =formula| =formula| =formula   | TRUE/FALSE    |
| W2   |         |         |            |               |
| ...  |         |         |            |               |
| W13  |         |         |            |               |
```

**Gợi ý:** Thêm conditional formatting để highlight các tuần có performance dưới baseline.

---

### Sheet 4: SENSITIVITY ANALYSIS
> Ma trận 2 chiều — tự động tính khi thay đổi 2 biến chính

**Dùng Excel Data Table (2-variable):**
1. Tạo bảng: Hàng = Variable A (VD: Traffic rate từ -30% đến +30%)
2. Cột = Variable B (VD: Conversion rate từ 2% đến 5%)
3. Giá trị = Revenue hoặc Profit
4. Data → What-If Analysis → Data Table → Row input: ô Traffic, Column input: ô Conversion

**Ví dụ output:**

| Traffic \ Conversion | 2.0% | 2.5% | 3.0% | 3.5% | 4.0% |
|---|---|---|---|---|---|
| -30% | | | | | |
| -15% | | | | | |
| Base | | | | **$X** | |
| +15% | | | | | |
| +30% | | | | | |

---

## Checklist trước khi gửi

- [ ] Sheet Input: Tất cả ô input đã tô màu vàng?
- [ ] Sheet Scenarios: Không có ô nào hardcode số?
- [ ] Thay đổi 1 giá trị Input → Scenarios và Summary tự cập nhật?
- [ ] Lost sales / variance estimate đã verify với nguồn dữ liệu gốc?
- [ ] File đặt tên đúng chuẩn: `[Project]-scenario-model-v[X].[date].xlsx`

---

## Ví dụ Case Study — Acme Clothing MBR
- **Input**: Traffic rate, Pricing tier, Inventory availability
- **Kết quả**: Lost sales estimate = **$39M** (tính bằng working formula)
- **Sensitivity**: Ma trận Traffic × Inventory → thấy inventory là bottleneck chính

---
*Diligence Statement: Template này được thiết kế theo chuẩn Financial Modeling từ tài liệu Claude Cowork Mastery. Mọi công thức phải được kiểm tra trước khi gửi báo cáo.*
