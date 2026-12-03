# ETABS Nhẹ (`etab-nhe/`) — Dành Cho Máy Yếu & Phổ Thông

Gói tự động hóa **CSI ETABS** tối ưu dung lượng và tài nguyên tối đa cho **máy RAM 8 GB, laptop văn phòng**, hỗ trợ rộng từ **ETABS v19 đến v22+**.

## Thành Phần Có Sẵn Trong Thư Mục Này

```text
etab-nhe/
├── README.md                          # Hướng dẫn cài đặt & sử dụng (file này)
├── mcp/
│   └── ETABS-mcp/                     # Mã nguồn MCP nhẹ (mdvaleed7/ETABS-mcp — chỉ 3 thư viện Python)
├── skills/
│   ├── etab-nhe-vn/                   # Skill Tiếng Việt chuẩn TCVN tối ưu cho máy yếu
│   ├── etabs-router/                  # Quy tắc an toàn COM API (từ parleychou/Civill_AI_Skills)
│   └── excel-agent-skills/            # Đọc/xuất Excel bằng openpyxl không cần mở app Excel
└── agents/                            # Đội hình 5 AI Agent Tiếng Việt (chạy tuần tự)
    ├── 00-doi-truong-etab.md          # AI Đội trưởng tổng hợp & điều phối
    ├── 01-chuyen-vien-dau-vao-so-lieu.md
    ├── 02-chuyen-vien-dung-hinh.md
    ├── 03-chuyen-vien-tai-trong-phan-tich.md
    └── 04-chuyen-vien-tham-tra-qa.md
```

---

## Yêu Cầu Hệ Thống
* **Hệ điều hành:** Windows 10 / 11 (64-bit).
* **Cấu hình tối thiểu:** RAM **8 GB** (chỉ cần máy mở được ETABS là chạy mượt).
* **Phần mềm ETABS:** CSI ETABS **v19, v20, v21 hoặc v22+**.
* **Python:** Python **3.10 trở lên** (khi cài nhớ tích chọn *Add Python to PATH*).

---

## Hướng Dẫn Cài Đặt Nhanh (3 Bước)

### Bước 1: Cài đặt MCP `ETABS-mcp` (siêu nhẹ, chỉ 3 thư viện)
Mở PowerShell tại thư mục `etab-nhe/mcp/ETABS-mcp` và chạy:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
pip install openpyxl
```

*(Thư viện cài thêm chỉ gồm `mcp[cli]`, `comtypes`, `pydantic` và `openpyxl` — tổng dung lượng rất nhẹ).*

### Bước 2: Khai báo MCP vào Antigravity / Claude Desktop / Cursor
Thêm đoạn cấu hình sau vào file cấu hình MCP (`mcp_config.json` hoặc `claude_desktop_config.json`), thay đường dẫn phù hợp với máy bạn:

```json
{
  "mcpServers": {
    "etabs": {
      "command": "C:\\duong-dan-toi\\etab-nhe\\mcp\\ETABS-mcp\\.venv\\Scripts\\python.exe",
      "args": ["-m", "etabs_mcp.server"]
    }
  }
}
```

### Bước 3: Nạp bộ Skill Tiếng Việt & AI Agent
1. Copy 3 thư mục trong `etab-nhe/skills/` (`etab-nhe-vn`, `etabs-router`, `excel-agent-skills`) vào thư mục skills của AI client bạn dùng (ví dụ `.agents/skills/` hoặc `.claude/skills/`).
2. Copy thư mục `etab-nhe/agents/` vào workspace dự án để **AI Đội trưởng** đọc và phân công tuần tự cho 4 Chuyên viên.

---

## Cách Sử Dụng Thực Tế
1. **Mở phần mềm CSI ETABS** trên máy (có thể mở sẵn mô hình trống hoặc để AI tự khởi tạo).
2. Gửi cho AI **hình ảnh bản vẽ / PDF / video hướng dẫn / file Excel số liệu** kèm câu lệnh tiếng Việt:
   > *"Dùng đội ngũ ETABS Nhẹ: phân tích bản vẽ và bảng số liệu này, đề xuất phương án dựng mô hình chuẩn TCVN cho tôi duyệt trước, sau đó triển khai vẽ từng bước vào ETABS."*
3. **AI Đội trưởng** sẽ gọi Chuyên viên Đầu vào phân tích -> trình bày bảng thông số để bạn duyệt -> lần lượt triển khai Dựng hình -> Gán tải & Chạy phân tích -> Thẩm tra QA.
