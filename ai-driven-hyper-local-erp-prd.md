# AI-Driven Hyper-Local ERP (Vietnam) - PRD v1.0

## 0) Tong quan nhanh (One-pager)
**Tam nhin:** Xay dung he thong ERP "Hyper-Local" cho Viet Nam, tu dong hoa nghiep vu ke toan - kho - CRM bang AI, dam bao tuan thu Thong tu 200/2014/TT-BTC va ket noi he sinh thai dia phuong (hoa don dien tu, ngan hang, Zalo Mini App).

**Gia tri khac biet:**
- **Verify-Only**: ke toan chi can xac nhan, AI tu dong boc tach va dinh khoan.
- **Modular Microservices**: mua theo module, phu hop doanh nghiep nho/SME.
- **Headless ERP**: API-first, tich hop nhanh Mobile/Zalo/Website.

**Muc tieu kinh doanh:** Giam 80% thoi gian nhap lieu, giam 90% sai sot, tang toc do dong so dong tien, dat 10-20 khach hang Early Adopters trong 12 thang.

**Doi tuong chinh:** Chu doanh nghiep, ke toan truong, nhan vien ke toan, quan ly kho, giam doc.

---

## 1) Van de can giai quyet
1. Ke toan nhap lieu thu cong, de sai sot va ton nhieu thoi gian.
2. Doanh nghiep nho/SME kho tiep can ERP do chi phi va do phuc tap.
3. Hien tai thieu giai phap tuan thu chuan Viet Nam (Thong tu 200, hoa don dien tu, chu ky so).
4. Thi truong can giai phap ket noi he sinh thai dia phuong (Zalo, ngan hang, nha cung cap hoa don).

---

## 2) Pham vi va nguyen tac thiet ke
**Pham vi (In-scope):**
- Ke toan tong hop + ke toan AI (OCR, NLP, auto-posting).
- Quan ly kho va mua ban co ban.
- CRM co ban, phan quyen, audit log.
- Tich hop hoa don dien tu, ngan hang (open banking), Zalo Mini App.
- Bao cao tai chinh tu dong theo TT200.

**Ngoai pham vi (Out-of-scope) giai doan 1-2:**
- HRM day du, quan ly du an phuc tap, BI nang cao, ERP cho tap doan lon.

**Nguyen tac thiet ke:**
- **Verification-first** (nguoi dung xac nhan thay vi nhap).
- **Compliance by default** (tuan thu TT200, truy vet day du).
- **API-first** (headless, ket noi nhanh).
- **Simple by default** (UI toi thieu buoc, giam toc do on-boarding).

---

## 3) Persona & Job-to-be-done
1. **Chu doanh nghiep (Owner)**: can biet dong tien, loi nhuan, no phai thu/phai tra theo thoi gian thuc.
2. **Ke toan truong**: muon giam nhap lieu, dam bao dung luat, de doi soat.
3. **Nhan vien ke toan**: xu ly hoa don nhanh, AI goi y dinh khoan chinh xac.
4. **Quan ly kho**: theo doi ton kho va canh bao thieu hang.
5. **Giam doc**: phe duyet chi phi/hoa don nhanh tren Zalo/di dong.

---

## 4) Logic tong the (end-to-end)
### 4.1 Luong du lieu chinh (Verify-Only)
1. **Input**: hoa don giay (anh), PDF (email), e-invoice (API).
2. **AI Extraction**: OCR + NLP boc tach MST, ten Nha cung cap, danh muc, thue, tong.
3. **Validation**: kiem tra tinh hop le voi co quan thue, chong trung lap.
4. **Auto-Categorization**: goi y dinh khoan theo lich su giao dich va chinh sach ke toan.
5. **Review & Approval**: ke toan xac nhan; cap quan ly phe duyet (Zalo).
6. **Posting**: ghi so cai (double-entry), cap nhat kho, so quy.
7. **Reporting**: tu dong cap nhat BCTC, thue GTGT, cashflow.
8. **Feedback Loop**: AI hoc tu cac sua doi cua ke toan.

### 4.2 Kien truc tong the
- **Microservices**: Accounting, Inventory, CRM, Auth/RBAC, Document Ingestion, AI Engine, Reporting, Integration Hub.
- **Data Layer**: Database theo double-entry bookkeeping, audit trail bat buoc.
- **Headless**: Frontend web + mobile + Zalo Mini App qua API Gateway.
- **Integration Hub**: E-invoice providers (Misa/VNPT/Viettel), Open Banking.

---

## 5) Module va chuc nang cot loi
### 5.1 Ke toan AI (AI-Powered Accounting)
**Tinh nang:**
- Smart Ledger: tu dong cap nhat so cai theo thoi gian thuc.
- AI Reconciliation: doi soat sao ke ngan hang tu dong.
- Tax Compliance: ket xuat BCTC va to khai thue theo TT200.
- Cashflow Forecast: du bao dong tien 30-60 ngay.

**Control Points bat buoc:**
- De-duplication (chong trung lap).
- Risk Alert (canh bao nha cung cap nam trong danh sach den).
- Audit Log (ai phe duyet, AI goi y gi, ai sua doi).

### 5.2 Quan ly kho
- Nhap/xuat, chuyen kho, canh bao ton kho thap.
- Lien ket dinh khoan tu dong khi phat sinh nghiep vu mua/ban.

### 5.3 CRM co ban
- Quan ly khach hang, bao gia, don hang.
- Ket noi voi ke toan de tao but toan tu dong.

### 5.4 Tich hop
- Hoa don dien tu, chu ky so.
- Open Banking (bank statement, payment).
- Zalo Mini App (phe duyet nhanh).

---

## 6) Yeu cau phi chuc nang
- **Bao mat**: ISO/IEC 27001 (giai doan 3), ma hoa du lieu nhay cam.
- **Hieu nang**: OCR xu ly trong 30-60s/hoa don.
- **Availability**: 99.5% cho giai doan 1-2.
- **Auditability**: truy vet 100% thao tac.

---

## 7) Roadmap 24 thang (dong bo voi logic tong the)
**Giai doan 1 (Th1-6) - Core Foundation**
- Xay dung Microservices + Cloud infra.
- Module Ke toan tong hop + Quan ly kho.
- Tich hop e-invoice, chu ky so.
- CRM co ban + phan quyen, alpha test.

**Giai doan 2 (Th7-12) - AI & MVP**
- OCR + NLP cho hoa don.
- Zalo Mini App phe duyet.
- MVP cho 10-20 Early Adopters.

**Giai doan 3 (Th13-18) - Optimization & Vertical Expansion**
- Cashflow Forecast + canh bao ton kho.
- MES don gian cho xuong nho.
- Tang cuong bao mat (ISO 27001).

**Giai doan 4 (Th19-24) - Ecosystem & Fintech**
- Open API cho ben thu 3 (sàn, van chuyen).
- Embedded Finance (hop tac ngan hang).

---

## 8) Chi so thanh cong (KPI)
- Giam 80% thoi gian nhap lieu.
- Giam 90% sai sot ke toan.
- 95% hoa don duoc AI dinh khoan dung ngay lan dau sau 6 thang.
- 10-20 khach hang Early Adopters (MVP).
- NPS > 40 cho nhom SME.

---

## 9) UI/UX - Thiet ke thong tin va wireframe (ASCII)
### 9.1 Nguyen tac UI/UX
- So buoc toi thieu, uu tien **Mot thao tac = Mot ket qua**.
- Truc quan thong tin tai chinh: bieu do, canh bao, tinh trang dong tien.
- Workflows ro rang: **Hop thu chung tu -> AI xu ly -> Xac nhan -> Phe duyet -> Ghi so**.

### 9.2 Thong tin kien truc (Information Architecture)
1. Dashboard
2. Hop thu chung tu (Document Inbox)
3. Hoa don & Dinh khoan
4. So cai (Ledger)
5. Bao cao (BCTC/Thue)
6. Dong tien (Cashflow)
7. Kho
8. CRM
9. Tich hop & Cai dat

### 9.3 Wireframe: Web Dashboard
```
+--------------------------------------------------------------------------------+
| LOGO | Dashboard | Invoices | Ledger | Reports | Inventory | CRM | Settings   |
+--------------------------------------------------------------------------------+
| KPI Cards: Doanh thu | Chi phi | Dong tien | Ton kho | Cong no             |
|--------------------------------------------------------------------------------|
| [Pie Chart: Co cau chi phi]     | [Line Chart: Dong tien 30 ngay]             |
|--------------------------------------------------------------------------------|
| Alerts: (1) Hoa don trung lap  (2) Nha cung cap canh bao                       |
|--------------------------------------------------------------------------------|
| Tasks: 5 Hoa don cho xac nhan  | 2 Phe duyet cho giam doc                     |
+--------------------------------------------------------------------------------+
```

### 9.4 Wireframe: Hop thu chung tu (Document Inbox)
```
+--------------------------------------------------------------------------------+
| Filters: [All] [Chua xu ly] [Can phe duyet] [Da ghi so]                       |
| Search: [__________]  Upload: [Scan] [PDF] [Email]                            |
|--------------------------------------------------------------------------------|
| Doc ID | Nha cung cap | Tong tien | AI Status | Action                        |
|--------------------------------------------------------------------------------|
| #INV01 | Cong ty A    | 12,000,000| Ready     | [Review]                      |
| #INV02 | Cong ty B    |  5,500,000| Risk      | [Review]                      |
+--------------------------------------------------------------------------------+
```

### 9.5 Wireframe: Man hinh Review & Dinh khoan
```
+------------------------------+-----------------------------------------------+
| Preview Hoa Don (image/PDF) | AI Extraction (editable)                       |
|------------------------------|-----------------------------------------------|
|                              | MST: __________                               |
|                              | Nha cung cap: ________                        |
|                              | Tong tien: ________                            |
|                              | Thue: ________                                 |
|------------------------------|-----------------------------------------------|
| AI Suggested Posting         | Action                                        |
| No 642 / Co 111              | [Confirm] [Edit] [Reject]                     |
| Kho: VAN_PHONG_PHAM          | [Send for Approval]                           |
+------------------------------+-----------------------------------------------+
```

### 9.6 Wireframe: Ledger & Reporting
```
+--------------------------------------------------------------------------------+
| Ledger Filter: [Thang] [Loai tai khoan] [Trang thai]                          |
|--------------------------------------------------------------------------------|
| Ngay | Dien giai | Tai khoan No | Tai khoan Co | So tien                       |
|--------------------------------------------------------------------------------|
| 05/02| Hoa don A | 642          | 111          | 12,000,000                    |
|--------------------------------------------------------------------------------|
| [Export: Excel] [Export: PDF] [Submit Tax Report]                              |
+--------------------------------------------------------------------------------+
```

### 9.7 Wireframe: Mobile/Zalo Mini App (Phe duyet nhanh)
```
+---------------------------+
| Pending Approval (2)      |
|---------------------------|
| Hoa don #INV02            |
| 5,500,000 VND             |
| [Approve] [Reject]        |
|---------------------------|
| Hoa don #INV03            |
| 3,200,000 VND             |
| [Approve] [Reject]        |
+---------------------------+
```

---

## 10) Luong UI/UX chinh (User Flows)
1. **Scan-to-Post (Nhan vien -> AI -> Ke toan -> Giam doc)**
   - Scan hoa don -> AI boc tach -> Ke toan confirm -> Zalo phe duyet -> ghi so.
2. **Bank Reconciliation**
   - Dong bo sao ke -> AI match but toan -> ke toan xac nhan -> cap nhat ledger.
3. **Cashflow Forecast**
   - Thu/chi qua khu -> AI du bao -> canh bao thieu hut -> goi y hanh dong.

---

## 11) Yeu cau ky thuat (Tech Spec tom tat)
- **Database**: Double-entry bookkeeping, audit table bat buoc.
- **AI Stack**: OCR + NLP + auto-categorization + feedback loop.
- **API**: REST/GraphQL, webhook, Open API.
- **Integrations**: Misa/VNPT/Viettel, bank open API.

---

## 12) RUI RO & GIAI PHAP
1. **OCR sai** -> phan vung bat buoc + human verify.
2. **Sai so ke toan** -> audit log + auto-reconcile.
3. **Tuan thu thue** -> kiem tra dinh ky theo TT200.
4. **Khong du adoption** -> onboarding don gian, pricing theo module.

---

## 13) Tieu chi nghiem thu (Acceptance Criteria)
- 80% hoa don duoc AI boc tach dung ngay lan dau.
- 95% giao dich duoc ghi so khong can chinh sua.
- Thoi gian xu ly hoa don < 2 phut/hoa don.
- Report TT200 tao tu dong 1 click.

---

## 14) Ke hoach quan ly thuc thi
- Jira/ClickUp cho backlog, roadmap.
- Demo 2 tuan/lan, feedback loop tu Early Adopters.
- QA automation cho workflow ke toan.

