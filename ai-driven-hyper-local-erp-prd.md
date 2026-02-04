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

---

## 15) User Stories/Backlog & Acceptance Criteria chi tiết

### Epic A: Tiếp nhận chứng từ & AI Extraction
- **US-01 (P0) - Tiếp nhận chứng từ đa kênh**
  - *Với vai trò* nhân viên kế toán, *tôi muốn* tải lên hóa đơn từ ảnh/PDF/email/e-invoice API *để* gom chứng từ về một nơi xử lý.
  - **Acceptance Criteria:**
    - Given người dùng tải lên ảnh/PDF hợp lệ, when upload thành công, then chứng từ xuất hiện trong "Hộp thư chứng từ" trong ≤ 60 giây.
    - Given chứng từ đến từ email hoặc API, when hệ thống đồng bộ, then tự động gắn nguồn và thời gian tiếp nhận.
    - Given file không hợp lệ (quá dung lượng/định dạng), when upload, then hiển thị lỗi rõ ràng và không tạo chứng từ.

- **US-02 (P0) - Phân loại trạng thái chứng từ**
  - *Với vai trò* kế toán trưởng, *tôi muốn* chứng từ có trạng thái rõ ràng *để* theo dõi tiến độ xử lý.
  - **Acceptance Criteria:**
    - Given chứng từ mới, when chưa xử lý, then trạng thái hiển thị "Chưa xử lý".
    - Given AI xử lý xong, when đủ dữ liệu, then trạng thái là "Sẵn sàng xác nhận".
    - Given chứng từ bị từ chối hoặc lỗi, then trạng thái hiển thị rõ lý do.

- **US-03 (P0) - OCR & bóc tách dữ liệu**
  - *Với vai trò* kế toán, *tôi muốn* AI bóc tách thông tin chính từ hóa đơn *để* giảm nhập liệu thủ công.
  - **Acceptance Criteria:**
    - Given hóa đơn hợp lệ, when AI xử lý, then bóc tách tối thiểu MST, nhà cung cấp, ngày, thuế, tổng tiền.
    - Given độ tin cậy thấp, when AI trả kết quả, then trường dữ liệu được đánh dấu cần kiểm tra.
    - Given thiếu trường bắt buộc, then hệ thống yêu cầu bổ sung trước khi ghi sổ.

- **US-04 (P1) - Sửa dữ liệu bóc tách**
  - *Với vai trò* kế toán, *tôi muốn* chỉnh sửa thông tin AI bóc tách *để* đảm bảo đúng dữ liệu.
  - **Acceptance Criteria:**
    - Given người dùng sửa trường dữ liệu, when lưu, then thay đổi được ghi vào audit log.
    - Given chỉnh sửa định khoản, when xác nhận, then AI ghi nhận để học cho lần sau.
    - Given nhập sai định dạng (ngày, số tiền), then hệ thống cảnh báo và không cho lưu.

### Epic B: Validation, Risk & Control Points
- **US-05 (P0) - Xác thực hóa đơn với cơ quan thuế**
  - *Với vai trò* kế toán trưởng, *tôi muốn* kiểm tra tính hợp lệ của hóa đơn *để* tránh rủi ro pháp lý.
  - **Acceptance Criteria:**
    - Given hóa đơn từ e-invoice API, when kiểm tra, then trả về trạng thái "Hợp lệ/Không hợp lệ".
    - Given hóa đơn không hợp lệ, then hệ thống chặn ghi sổ và yêu cầu xử lý.
    - Given lỗi kết nối, then hiển thị trạng thái "Chờ xác thực" và cho phép thử lại.

- **US-06 (P0) - Chống trùng lặp**
  - *Với vai trò* kế toán, *tôi muốn* hệ thống phát hiện hóa đơn trùng *để* tránh hạch toán khống.
  - **Acceptance Criteria:**
    - Given hệ thống phát hiện trùng theo số hóa đơn + MST + ngày, then gắn cờ "Trùng lặp".
    - Given chứng từ trùng, then chặn ghi sổ cho đến khi xử lý.
    - Given người dùng xác nhận chứng từ không trùng, then cần ghi rõ lý do và lưu audit log.

- **US-07 (P1) - Cảnh báo rủi ro nhà cung cấp**
  - *Với vai trò* kế toán trưởng, *tôi muốn* cảnh báo NCC trong danh sách đen *để* giảm rủi ro thuế.
  - **Acceptance Criteria:**
    - Given NCC thuộc danh sách đen, then chứng từ hiển thị cảnh báo màu đỏ.
    - Given chứng từ có cảnh báo, then yêu cầu phê duyệt của giám đốc trước khi ghi sổ.
    - Given NCC được gỡ khỏi danh sách, then cảnh báo không còn hiển thị.

### Epic C: Định khoản, phê duyệt & ghi sổ
- **US-08 (P0) - Gợi ý định khoản tự động**
  - *Với vai trò* kế toán, *tôi muốn* hệ thống gợi ý định khoản *để* xử lý nhanh hơn.
  - **Acceptance Criteria:**
    - Given chứng từ hợp lệ, when AI gợi ý, then hiển thị Nợ/Có kèm mức độ tin cậy.
    - Given người dùng sửa định khoản, then hệ thống lưu lịch sử và cải thiện đề xuất.
    - Given không có lịch sử phù hợp, then hệ thống dùng định khoản mặc định do admin cấu hình.

- **US-09 (P0) - Phê duyệt qua Zalo Mini App**
  - *Với vai trò* giám đốc, *tôi muốn* phê duyệt chi phí trên Zalo *để* không bị chậm trễ.
  - **Acceptance Criteria:**
    - Given chứng từ cần phê duyệt, when gửi, then giám đốc nhận thông báo trên Zalo.
    - Given giám đốc duyệt/từ chối, then trạng thái cập nhật trong ERP thời gian thực.
    - Given từ chối, then yêu cầu lý do và thông báo lại cho kế toán.

- **US-10 (P0) - Ghi sổ kép (double-entry)**
  - *Với vai trò* kế toán trưởng, *tôi muốn* ghi sổ theo bút toán kép *để* đảm bảo cân đối.
  - **Acceptance Criteria:**
    - Given chứng từ đã xác nhận/duyệt, when ghi sổ, then tổng Nợ = tổng Có.
    - Given lỗi cân đối, then hệ thống chặn và hiển thị thông báo.
    - Given ghi sổ thành công, then cập nhật sổ cái, sổ quỹ và kho liên quan.

### Epic D: Báo cáo & tuân thủ
- **US-11 (P0) - Báo cáo tài chính theo TT200**
  - *Với vai trò* kế toán trưởng, *tôi muốn* kết xuất BCTC chuẩn TT200 *để* nộp đúng hạn.
  - **Acceptance Criteria:**
    - Given dữ liệu đã ghi sổ, when kết xuất, then tạo được Bảng cân đối kế toán và KQKD.
    - Given người dùng chọn kỳ báo cáo, then báo cáo phản ánh đúng kỳ.
    - Given báo cáo xuất PDF/Excel, then định dạng chuẩn và dễ in ấn.

- **US-12 (P1) - Tờ khai thuế GTGT**
  - *Với vai trò* kế toán, *tôi muốn* tạo tờ khai GTGT tự động *để* giảm sai sót.
  - **Acceptance Criteria:**
    - Given hóa đơn đầu vào/ra hợp lệ, when tạo tờ khai, then tổng thuế đúng với dữ liệu sổ.
    - Given có hóa đơn bị loại, then hệ thống tự loại khỏi tờ khai và nêu lý do.
    - Given xuất tờ khai, then hỗ trợ XML/PDF theo chuẩn.

### Epic E: Ngân hàng & đối soát
- **US-13 (P1) - Đồng bộ sao kê ngân hàng**
  - *Với vai trò* kế toán, *tôi muốn* đồng bộ sao kê tự động *để* đối soát nhanh.
  - **Acceptance Criteria:**
    - Given cấu hình Open Banking, when đồng bộ, then sao kê mới được tải về theo lịch.
    - Given lỗi kết nối, then ghi log và thông báo cho admin.
    - Given sao kê đã nhập, then không tạo bản ghi trùng.

- **US-14 (P1) - Đối soát tự động (AI Reconciliation)**
  - *Với vai trò* kế toán, *tôi muốn* hệ thống tự match sao kê với bút toán *để* tiết kiệm thời gian.
  - **Acceptance Criteria:**
    - Given sao kê và bút toán, when đối soát, then hiển thị danh sách match và unmatched.
    - Given match tự động, then tỷ lệ match hiển thị và cho phép xác nhận nhanh.
    - Given không match, then cho phép match thủ công và ghi audit log.

### Epic F: Dự báo dòng tiền & cảnh báo
- **US-15 (P2) - Dự báo dòng tiền 30-60 ngày**
  - *Với vai trò* chủ doanh nghiệp, *tôi muốn* dự báo dòng tiền *để* ra quyết định sớm.
  - **Acceptance Criteria:**
    - Given dữ liệu thu/chi lịch sử, when dự báo, then hiển thị đồ thị 30-60 ngày.
    - Given thiếu dữ liệu, then hiển thị cảnh báo về độ tin cậy.
    - Given dòng tiền âm trong tương lai, then hiển thị cảnh báo rủi ro.

### Epic G: Kho & CRM tích hợp
- **US-16 (P1) - Cảnh báo tồn kho thấp**
  - *Với vai trò* quản lý kho, *tôi muốn* cảnh báo khi tồn kho thấp *để* chủ động nhập hàng.
  - **Acceptance Criteria:**
    - Given tồn kho dưới ngưỡng, then cảnh báo xuất hiện trên dashboard.
    - Given cảnh báo tồn kho, then có thể tạo yêu cầu mua hàng.
    - Given thay đổi ngưỡng, then cảnh báo cập nhật theo cấu hình mới.

- **US-17 (P2) - Liên kết CRM -> hóa đơn -> kế toán**
  - *Với vai trò* nhân viên bán hàng, *tôi muốn* đơn hàng CRM tạo hóa đơn và bút toán tự động *để* giảm thao tác.
  - **Acceptance Criteria:**
    - Given đơn hàng được xác nhận, then hệ thống tạo hóa đơn bán hàng.
    - Given hóa đơn tạo, then tự sinh bút toán doanh thu.
    - Given đơn hàng bị hủy, then bút toán liên quan được đảo ngược.

### Epic H: Quản trị, phân quyền & audit
- **US-18 (P0) - Phân quyền theo vai trò (RBAC)**
  - *Với vai trò* admin, *tôi muốn* phân quyền theo vai trò *để* đảm bảo đúng trách nhiệm.
  - **Acceptance Criteria:**
    - Given role "Kế toán", then chỉ có quyền xem/sửa chứng từ kế toán.
    - Given role "Giám đốc", then chỉ phê duyệt và xem báo cáo tổng quan.
    - Given thay đổi quyền, then áp dụng ngay không cần đăng nhập lại.

- **US-19 (P0) - Audit log đầy đủ**
  - *Với vai trò* kiểm toán nội bộ, *tôi muốn* xem audit log *để* truy vết thao tác.
  - **Acceptance Criteria:**
    - Given thao tác chỉnh sửa/duyệt, then audit log ghi người dùng, thời gian, thay đổi.
    - Given truy vấn audit log, then lọc được theo người dùng, module, thời gian.
    - Given xuất audit log, then hỗ trợ CSV/Excel.

### Epic I: Dashboard & xuất dữ liệu
- **US-20 (P1) - Dashboard KPI và cảnh báo**
  - *Với vai trò* chủ doanh nghiệp, *tôi muốn* dashboard tổng quan *để* theo dõi nhanh.
  - **Acceptance Criteria:**
    - Given dữ liệu mới, then KPI tự cập nhật theo thời gian thực hoặc ≤ 5 phút.
    - Given có cảnh báo, then hiển thị vị trí ưu tiên và có link đến chứng từ.
    - Given role khác nhau, then dashboard hiển thị KPI phù hợp quyền.

- **US-21 (P1) - Xuất dữ liệu báo cáo**
  - *Với vai trò* kế toán, *tôi muốn* xuất dữ liệu ra Excel/PDF *để* chia sẻ và lưu trữ.
  - **Acceptance Criteria:**
    - Given bộ lọc báo cáo, when xuất, then file phản ánh đúng bộ lọc.
    - Given xuất PDF, then định dạng chuẩn in ấn, có logo công ty.
    - Given xuất dữ liệu nhạy cảm, then ghi audit log thao tác xuất.

