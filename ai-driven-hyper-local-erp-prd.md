# AI-Driven Hyper-Local ERP (Vietnam) - PRD v1.0

## 0) Tổng quan nhanh (One-pager)
**Tầm nhìn:** Xây dựng hệ thống ERP "Hyper-Local" cho Việt Nam, tự động hóa nghiệp vụ kế toán - kho - CRM bằng AI, đảm bảo tuân thủ Thông tư 200/2014/TT-BTC và kết nối hệ sinh thái địa phương (hóa đơn điện tử, ngân hàng, Zalo Mini App).

**Giá trị khác biệt:**
- **Verify-Only**: kế toán chỉ cần xác nhận, AI tự động bóc tách và định khoản.
- **Modular Microservices**: mua theo mô-đun, phù hợp doanh nghiệp nhỏ/SME.
- **Headless ERP**: API-first, tích hợp nhanh Mobile/Zalo/Website.

**Mục tiêu kinh doanh:** Giảm 80% thời gian nhập liệu, giảm 90% sai sót, tăng tốc độ đóng sổ dòng tiền, đạt 10-20 khách hàng Early Adopters trong 12 tháng.

**Đối tượng chính:** Chủ doanh nghiệp, kế toán trưởng, nhân viên kế toán, quản lý kho, giám đốc.

---

## 1) Vấn đề cần giải quyết
1. Kế toán nhập liệu thủ công, dễ sai sót và tốn nhiều thời gian.
2. Doanh nghiệp nhỏ/SME khó tiếp cận ERP do chi phí và độ phức tạp.
3. Hiện tại thiếu giải pháp tuân thủ chuẩn Việt Nam (Thông tư 200, hóa đơn điện tử, chữ ký số).
4. Thị trường cần giải pháp kết nối hệ sinh thái địa phương (Zalo, ngân hàng, nhà cung cấp hóa đơn).

---

## 2) Phạm vi và nguyên tắc thiết kế
**Phạm vi (In-scope):**
- Kế toán tổng hợp + kế toán AI (OCR, NLP, auto-posting).
- Quản lý kho và mua bán cơ bản.
- CRM cơ bản, phân quyền, audit log.
- Tích hợp hóa đơn điện tử, ngân hàng (open banking), Zalo Mini App.
- Báo cáo tài chính tự động theo TT200.

**Ngoài phạm vi (Out-of-scope) giai đoạn 1-2:**
- HRM đầy đủ, quản lý dự án phức tạp, BI nâng cao, ERP cho tập đoàn lớn.

**Nguyên tắc thiết kế:**
- **Verification-first** (người dùng xác nhận thay vì nhập).
- **Compliance by default** (tuân thủ TT200, truy vết đầy đủ).
- **API-first** (headless, kết nối nhanh).
- **Simple by default** (UI tối thiểu bước, giảm thời gian on-boarding).

---

## 3) Persona & Job-to-be-done
1. **Chủ doanh nghiệp (Owner)**: cần biết dòng tiền, lợi nhuận, nợ phải thu/phải trả theo thời gian thực.
2. **Kế toán trưởng**: muốn giảm nhập liệu, đảm bảo đúng luật, dễ đối soát.
3. **Nhân viên kế toán**: xử lý hóa đơn nhanh, AI gợi ý định khoản chính xác.
4. **Quản lý kho**: theo dõi tồn kho và cảnh báo thiếu hàng.
5. **Giám đốc**: phê duyệt chi phí/hóa đơn nhanh trên Zalo/di động.

---

## 4) Logic tổng thể (end-to-end)
### 4.1 Luồng dữ liệu chính (Verify-Only)
1. **Input**: hóa đơn giấy (ảnh), PDF (email), e-invoice (API).
2. **AI Extraction**: OCR + NLP bóc tách MST, tên Nhà cung cấp, danh mục, thuế, tổng.
3. **Validation**: kiểm tra tính hợp lệ với cơ quan thuế, chống trùng lặp.
4. **Auto-Categorization**: gợi ý định khoản theo lịch sử giao dịch và chính sách kế toán.
5. **Review & Approval**: kế toán xác nhận; cấp quản lý phê duyệt (Zalo).
6. **Posting**: ghi sổ cái (double-entry), cập nhật kho, sổ quỹ.
7. **Reporting**: tự động cập nhật BCTC, thuế GTGT, cashflow.
8. **Feedback Loop**: AI học từ các sửa đổi của kế toán.

### 4.1.1 Sơ đồ luồng tổng thể (Mermaid)
```mermaid
flowchart TD
    A[Input: Ảnh hóa đơn / PDF / E-Invoice API] --> A1[Hộp thư chứng từ]
    A1 --> B[AI Extraction: OCR + NLP]
    B --> C[Validation: kiểm tra thuế + chống trùng lặp]
    C --> D[Auto-Categorization: gợi ý định khoản]
    C --> K[Risk Alert: NCC trong danh sách đen]
    K --> E[Review: Kế toán xác nhận]
    D --> E
    E --> F{Cần phê duyệt?}
    F -- Có --> G[Zalo Mini App: Giám đốc phê duyệt]
    F -- Không --> H[Posting: Ghi sổ kép]
    G --> H
    H --> I[Reporting: BCTC / Thuế GTGT / Cashflow]
    E --> J[Feedback Loop: AI học từ sửa đổi]
    J --> B
    H -.-> L[Audit Log: truy vết 100% thao tác]
```

### 4.2 Kiến trúc tổng thể
- **Microservices**: Accounting, Inventory, CRM, Auth/RBAC, Document Ingestion, AI Engine, Reporting, Integration Hub.
- **Data Layer**: Database theo double-entry bookkeeping, audit trail bắt buộc.
- **Headless**: Frontend web + mobile + Zalo Mini App qua API Gateway.
- **Integration Hub**: E-invoice providers (Misa/VNPT/Viettel), Open Banking.

---

## 5) Mô-đun và chức năng cốt lõi
### 5.1 Kế toán AI (AI-Powered Accounting)
**Tính năng:**
- Smart Ledger: tự động cập nhật sổ cái theo thời gian thực.
- AI Reconciliation: đối soát sao kê ngân hàng tự động.
- Tax Compliance: kết xuất BCTC và tờ khai thuế theo TT200.
- Cashflow Forecast: dự báo dòng tiền 30-60 ngày.

**Control Points bắt buộc:**
- De-duplication (chống trùng lặp).
- Risk Alert (cảnh báo nhà cung cấp nằm trong danh sách đen).
- Audit Log (ai phê duyệt, AI gợi ý gì, ai sửa đổi).

### 5.2 Quản lý kho
- Nhập/xuất, chuyển kho, cảnh báo tồn kho thấp.
- Liên kết định khoản tự động khi phát sinh nghiệp vụ mua/bán.

### 5.3 CRM cơ bản
- Quản lý khách hàng, báo giá, đơn hàng.
- Kết nối với kế toán để tạo bút toán tự động.

### 5.4 Tích hợp
- Hóa đơn điện tử, chữ ký số.
- Open Banking (bank statement, payment).
- Zalo Mini App (phê duyệt nhanh).

---

## 6) Yêu cầu phi chức năng
- **Bảo mật**: ISO/IEC 27001 (giai đoạn 3), mã hóa dữ liệu nhạy cảm.
- **Hiệu năng**: OCR xử lý trong 30-60s/hóa đơn.
- **Availability**: 99.5% cho giai đoạn 1-2.
- **Auditability**: truy vết 100% thao tác.

---

## 7) Roadmap 24 tháng (đồng bộ với logic tổng thể)
**Giai đoạn 1 (Th1-6) - Core Foundation**
- Xây dựng Microservices + Cloud infra.
- Mô-đun Kế toán tổng hợp + Quản lý kho.
- Tích hợp e-invoice, chữ ký số.
- CRM cơ bản + phân quyền, alpha test.

**Giai đoạn 2 (Th7-12) - AI & MVP**
- OCR + NLP cho hóa đơn.
- Zalo Mini App phê duyệt.
- MVP cho 10-20 Early Adopters.

**Giai đoạn 3 (Th13-18) - Optimization & Vertical Expansion**
- Cashflow Forecast + cảnh báo tồn kho.
- MES đơn giản cho xưởng nhỏ.
- Tăng cường bảo mật (ISO 27001).

**Giai đoạn 4 (Th19-24) - Ecosystem & Fintech**
- Open API cho bên thứ 3 (sàn, vận chuyển).
- Embedded Finance (hợp tác ngân hàng).

---

## 8) Chỉ số thành công (KPI)
- Giảm 80% thời gian nhập liệu.
- Giảm 90% sai sót kế toán.
- 95% hóa đơn được AI định khoản đúng ngay lần đầu sau 6 tháng.
- 10-20 khách hàng Early Adopters (MVP).
- NPS > 40 cho nhóm SME.

---

## 9) UI/UX - Thiết kế thông tin và wireframe (ASCII)
### 9.1 Nguyên tắc UI/UX
- Số bước tối thiểu, ưu tiên **Một thao tác = Một kết quả**.
- Trực quan thông tin tài chính: biểu đồ, cảnh báo, tình trạng dòng tiền.
- Workflows rõ ràng: **Hộp thư chứng từ -> AI xử lý -> Xác nhận -> Phê duyệt -> Ghi sổ**.

### 9.2 Thông tin kiến trúc (Information Architecture)
1. Dashboard (Bảng điều khiển)
2. Hộp thư chứng từ (Document Inbox)
3. Hóa đơn & Định khoản
4. Sổ cái (Ledger)
5. Báo cáo (BCTC/Thuế)
6. Dòng tiền (Cashflow)
7. Kho
8. CRM
9. Tích hợp & Cài đặt

### 9.3 Wireframe: Web Dashboard
```
+--------------------------------------------------------------------------------+
| LOGO | Bảng điều khiển | Hóa đơn | Sổ cái | Báo cáo | Kho | CRM | Cài đặt       |
+--------------------------------------------------------------------------------+
| KPI Cards: Doanh thu | Chi phí | Dòng tiền | Tồn kho | Công nợ               |
|--------------------------------------------------------------------------------|
| [Pie Chart: Cơ cấu chi phí]      | [Line Chart: Dòng tiền 30 ngày]             |
|--------------------------------------------------------------------------------|
| Alerts: (1) Hóa đơn trùng lặp  (2) Nhà cung cấp cảnh báo                       |
|--------------------------------------------------------------------------------|
| Tasks: 5 Hóa đơn chờ xác nhận  | 2 Phê duyệt cho giám đốc                      |
+--------------------------------------------------------------------------------+
```

### 9.4 Wireframe: Hộp thư chứng từ (Document Inbox)
```
+--------------------------------------------------------------------------------+
| Bộ lọc: [Tất cả] [Chưa xử lý] [Cần phê duyệt] [Đã ghi sổ]                     |
| Tìm kiếm: [__________]  Tải lên: [Scan] [PDF] [Email]                         |
|--------------------------------------------------------------------------------|
| Doc ID | Nhà cung cấp | Tổng tiền | Trạng thái AI | Thao tác                   |
|--------------------------------------------------------------------------------|
| #INV01 | Công ty A    | 12,000,000| Sẵn sàng      | [Review]                   |
| #INV02 | Công ty B    |  5,500,000| Rủi ro        | [Review]                   |
+--------------------------------------------------------------------------------+
```

### 9.5 Wireframe: Màn hình Review & Định khoản
```
+------------------------------+-----------------------------------------------+
| Xem trước Hóa đơn (image/PDF)| Trích xuất AI (có thể sửa)                    |
|------------------------------|-----------------------------------------------|
|                              | MST: __________                               |
|                              | Nhà cung cấp: ________                        |
|                              | Tổng tiền: ________                           |
|                              | Thuế: ________                                |
|------------------------------|-----------------------------------------------|
| Gợi ý định khoản             | Thao tác                                      |
| Nợ 642 / Có 111              | [Xác nhận] [Sửa] [Từ chối]                    |
| Kho: VĂN_PHÒNG_PHẨM          | [Gửi phê duyệt]                               |
+------------------------------+-----------------------------------------------+
```

### 9.6 Wireframe: Sổ cái & Báo cáo
```
+--------------------------------------------------------------------------------+
| Bộ lọc Sổ cái: [Tháng] [Loại tài khoản] [Trạng thái]                          |
|--------------------------------------------------------------------------------|
| Ngày | Diễn giải | Tài khoản Nợ | Tài khoản Có | Số tiền                       |
|--------------------------------------------------------------------------------|
| 05/02| Hóa đơn A | 642          | 111          | 12,000,000                    |
|--------------------------------------------------------------------------------|
| [Xuất: Excel] [Xuất: PDF] [Nộp báo cáo thuế]                                   |
+--------------------------------------------------------------------------------+
```

### 9.7 Wireframe: Mobile/Zalo Mini App (Phê duyệt nhanh)
```
+---------------------------+
| Chờ phê duyệt (2)         |
|---------------------------|
| Hóa đơn #INV02            |
| 5,500,000 VND             |
| [Duyệt] [Từ chối]         |
|---------------------------|
| Hóa đơn #INV03            |
| 3,200,000 VND             |
| [Duyệt] [Từ chối]         |
+---------------------------+
```

---

## 10) Luồng UI/UX chính (User Flows)
1. **Scan-to-Post (Nhân viên -> AI -> Kế toán -> Giám đốc)**
   - Quét hóa đơn -> AI bóc tách -> Kế toán xác nhận -> Zalo phê duyệt -> ghi sổ.
2. **Bank Reconciliation**
   - Đồng bộ sao kê -> AI đối soát bút toán -> kế toán xác nhận -> cập nhật ledger.
3. **Cashflow Forecast**
   - Thu/chi quá khứ -> AI dự báo -> cảnh báo thiếu hụt -> gợi ý hành động.

---

## 11) Yêu cầu kỹ thuật (Tech Spec tóm tắt)
- **Cơ sở dữ liệu**: Double-entry bookkeeping, bảng audit bắt buộc.
- **AI Stack**: OCR + NLP + auto-categorization + feedback loop.
- **API**: REST/GraphQL, webhook, Open API.
- **Tích hợp**: Misa/VNPT/Viettel, bank open API.

---

## 12) Rủi ro & Giải pháp
1. **OCR sai** -> phân vùng bắt buộc + xác minh bởi người.
2. **Sai sổ kế toán** -> audit log + auto-reconcile.
3. **Tuân thủ thuế** -> kiểm tra định kỳ theo TT200.
4. **Tỷ lệ sử dụng thấp** -> onboarding đơn giản, pricing theo mô-đun.

---

## 13) Tiêu chí nghiệm thu (Acceptance Criteria)
- 80% hóa đơn được AI bóc tách đúng ngay lần đầu.
- 95% giao dịch được ghi sổ không cần chỉnh sửa.
- Thời gian xử lý hóa đơn < 2 phút/hóa đơn.
- Báo cáo TT200 tạo tự động 1 lần bấm.

---

## 14) Kế hoạch quản lý thực thi
- Jira/ClickUp cho backlog, roadmap.
- Demo 2 tuần/lần, vòng phản hồi từ Early Adopters.
- QA automation cho workflow kế toán.

