---
name: etab-nang-vn
description: Bộ kỹ năng tiếng Việt chuyên sâu tự động hóa CSI ETABS (v21+) cho máy mạnh/tầm trung (RAM 16GB+). Kết nối ETABS qua MCP nâng cao (david-mamani/etabs-mcp với tìm kiếm BM25 hàng nghìn hàm OAPI, sandbox thực thi Python và 48 workflow skills), điều phối đội ngũ 1 Đội trưởng + 6 AI Agent phân tích song song, kiểm tra gió/động đất/xoắn/P-Delta theo TCVN và xuất báo cáo Excel đầy đủ.
---

# Bộ Kỹ Năng Tự Động Hóa CSI ETABS Nặng / Chuyên Sâu (Tiếng Việt — Chuẩn TCVN)

## 1. Nguyên Tắc Cốt Lõi Cho Máy Mạnh & Tầm Trung
1. **Tra cứu API trước khi chạy (Search-First OAPI):** Luôn sử dụng công cụ tìm kiếm BM25 của `etabs-mcp-pro` để tra cứu chính xác chữ ký hàm `SapModel` và 48 workflow skills tích hợp sẵn trước khi gọi hoặc chạy code trong sandbox.
2. **Tự động nhận diện ETABS:** Tự động gắn vào phiên ETABS đang mở (`CSI.ETABS.API.ETABSObject`) hoặc khởi chạy mới, chuẩn hóa ngay đơn vị về **`kN_m_C`** (hoặc `kN_mm_C`).
3. **Phân tích song song — Dựng hình tuần tự:**
   - Giai đoạn phân tích đầu vào: Chạy **song song** Agent Hình ảnh/Video và Agent Số liệu TCVN để rút ngắn thời gian và đối chiếu chéo.
   - Giai đoạn ghi vào ETABS COM: Chạy **tuần tự** có kiểm soát dưới sự điều phối của AI Đội trưởng để tránh xung đột COM lock.
4. **Kiểm tra sâu bài toán nhà cao tầng:** Tích hợp tư duy kỹ sư kết cấu (`structural-engineer` skill) để rà soát độ lệch tầng (`Story Drift`), kiểm tra xoắn (`Torsional Irregularity`), tầng mềm (`Soft Story`), hiệu ứng `P-Delta` và tỷ lệ tham gia khối lượng dao động (`Modal Mass Participation >= 90%`).

## 2. Quy Trình 6 Bước Chuyên Sâu
1. **Bước 1 — Phân tích đa phương thức song song:**
   - **Agent 01** đọc bản vẽ (ảnh/PDF) hoặc video hướng dẫn -> xuất sơ đồ kết cấu, hệ lưới, cao độ tầng, vị trí lõi vách/cột.
   - **Agent 02** đọc bảng tính Excel/Word -> chuẩn hóa vật liệu (TCVN 5574:2018), tiết diện, tải trọng tĩnh/hoạt tải/gió (TCVN 2737:2023), động đất (TCVN 9386:2012).
2. **Bước 2 — AI Đội trưởng đối chiếu chéo & Xin duyệt phương án:**
   - So sánh dữ liệu từ Agent 01 và Agent 02, phát hiện mâu thuẫn (nếu có), đề xuất **phương án kết cấu tối ưu nhất** -> Chờ người dùng duyệt.
3. **Bước 3 — Dựng hình học nâng cao (Agent 03):**
   - Khởi tạo hệ lưới, tầng, vật liệu, tiết diện thanh/tấm, chia lưới phần tử hữu hạn (Auto Mesh sàn/vách), gán Diaphragm (sàn cứng), gối tựa, releases, hệ số giảm độ cứng (`Property Modifiers`) khi phân tích động đất.
4. **Bước 4 — Hệ thống tải trọng & Tổ hợp đầy đủ (Agent 04):**
   - Gán `DEAD`, `SDL`, `LIVE`, tải tường, gió động/tĩnh (`WINDX`, `WINDY`), phổ phản ứng động đất (`RSX`, `RSY`), nguồn khối lượng (`Mass Source`), phân tích `P-Delta` và toàn bộ tổ hợp tải trọng TTGH1 + TTGH2.
5. **Bước 5 — Phân tích, Thiết kế & Xuất Excel (Agent 05):**
   - Chạy `Run Analysis` -> chạy kiểm tra thiết kế thép/BTCT (`Concrete/Steel Frame Design`) -> xuất bảng nội lực, chuyển vị, phản lực, dao động và hàm lượng thép ra file Excel `.xlsx`.
6. **Bước 6 — Thẩm tra độc lập chuyên sâu (Agent 06):**
   - Kiểm tra cân bằng lực (`Base Reactions` vs tổng tải, sai số < 1%).
   - Kiểm tra dao động (`Modal Participation >= 90%`, chu kỳ cơ bản $T_1$ hợp lý).
   - Kiểm tra `Story Drift`, xoắn tầng, tầng mềm, tỷ số thiết kế (`D/C Ratio`) và xuất biên bản thẩm tra QA tiếng Việt.
