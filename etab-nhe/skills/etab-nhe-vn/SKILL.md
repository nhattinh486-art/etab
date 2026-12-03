---
name: etab-nhe-vn
description: Bộ kỹ năng tiếng Việt siêu nhẹ tự động hóa CSI ETABS (v19–v22+) cho máy cấu hình yếu/tầm trung (RAM 8GB). Kết nối trực tiếp ETABS qua COM API (mdvaleed7/ETABS-mcp), đọc ảnh/video/Excel, chuẩn hóa theo TCVN và điều phối đội ngũ 1 Đội trưởng + 4 AI Agent chạy tuần tự.
---

# Bộ Kỹ Năng Tự Động Hóa CSI ETABS Nhẹ (Tiếng Việt — Chuẩn TCVN)

## 1. Nguyên Tắc Cốt Lõi Cho Máy Yếu
1. **Kết nối trực tiếp qua COM API (OAPI):** Luôn dùng MCP `ETABS-mcp` (`comtypes`), tuyệt đối không dùng thao tác click chuột UI.
2. **Tự động nhận diện ETABS:** Trước mọi thao tác, kiểm tra tiến trình ETABS đang mở (`CSI.ETABS.API.ETABSObject`). Nếu chưa mở, tự khởi chạy hoặc thông báo rõ cho người dùng.
3. **Chạy tuần tự từng bước (Sequential Execution):** Không chạy nhiều tác vụ COM song song cùng lúc để tránh nghẽn RAM/CPU trên máy 8GB.
4. **Chuẩn hóa đơn vị ngay từ đầu:** Luôn đặt đơn vị chuẩn **kN, m, °C (`kN_m_C`)** hoặc **kN, mm, °C (`kN_mm_C`)** ngay sau khi kết nối mô hình.
5. **Tắt cập nhật đồ họa khi vẽ hàng loạt:** Ưu tiên tạo dữ liệu theo lô (lưới -> vật liệu -> tiết diện -> cột -> dầm -> sàn/vách) rồi mới làm mới hiển thị (`RefreshView`).

## 2. Quy Trình 5 Bước Chuẩn
1. **Bước 1 — Tiếp nhận & Phân tích đầu vào:**
   - Nhận **hình ảnh bản vẽ, PDF, video hướng dẫn** hoặc **file Excel/CSV** số liệu.
   - Trích xuất: hệ trục lưới (X, Y), số tầng & chiều cao tầng, vật liệu (B20/B25/B30, CB300-V/CB400-V theo TCVN 5574:2018), tiết diện cột/dầm/sàn/vách, tải trọng & tổ hợp tải (TCVN 2737:2023).
2. **Bước 2 — AI Đội trưởng tổng hợp & xin duyệt phương án:**
   - Tổng hợp toàn bộ thông số vào 1 bảng tóm tắt rõ ràng bằng tiếng Việt.
   - Đề xuất phương án dựng mô hình tối ưu nhất -> **Chờ người dùng xác nhận** trước khi vẽ vào ETABS.
3. **Bước 3 — Dựng hình học trong ETABS:**
   - Kết nối ETABS -> khởi tạo mô hình/hệ lưới -> khai báo vật liệu & tiết diện -> dựng cột, dầm, sàn, vách -> gán gối tựa chân cột (ngàm/khớp) & giải phóng liên kết (releases) nếu có.
4. **Bước 4 — Gán tải trọng & Chạy phân tích:**
   - Khai báo Load Patterns (`DEAD`, `SDL`, `LIVE`, `WINDX`, `WINDY`...), gán tải lên sàn/dầm/nút -> lập tổ hợp tải trọng (`COMB1`..`COMB_ENV`) -> lưu file `.edb` -> chạy `Run Analysis`.
5. **Bước 5 — Thẩm tra nhanh (QA):**
   - Kiểm tra cân bằng lực: Tổng tải trọng đứng vs Tổng phản lực chân cột (`Base Reactions`, sai số < 1%).
   - Kiểm tra chuyển vị đỉnh, độ lệch tầng (`Story Drift`) và cảnh báo lỗi mô hình (nút rời, phần tử trùng).

## 3. Bảng Tham Chiếu Nhanh Vật Liệu TCVN 5574:2018
| Cấp độ bền bê tông | $E_b$ (MPa) | $R_b$ (MPa) | $R_{bt}$ (MPa) | Trọng lượng riêng ($\text{kN/m}^3$) |
| :--- | :---: | :---: | :---: | :---: |
| **B20** | 27,500 | 11.5 | 0.90 | 25.0 |
| **B25** | 30,000 | 14.5 | 1.05 | 25.0 |
| **B30** | 32,500 | 17.0 | 1.15 | 25.0 |
| **B35** | 34,500 | 19.5 | 1.30 | 25.0 |

| Mác cốt thép | $E_s$ (MPa) | $R_s$ (MPa) | $R_{sw}$ (MPa) |
| :--- | :---: | :---: | :---: |
| **CB240-T** | 200,000 | 210 | 170 |
| **CB300-V** | 200,000 | 260 | 210 |
| **CB400-V** | 200,000 | 350 | 280 |
| **CB500-V** | 200,000 | 435 | 300 |
