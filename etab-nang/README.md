# ETABS Nặng (`etab-nang/`) — Dành Cho Máy Mạnh & Tầm Trung

Gói tự động hóa **CSI ETABS chuyên sâu** dành cho **máy RAM 16 GB trở lên**, hỗ trợ **ETABS v21+**, tích hợp tìm kiếm BM25 hàng nghìn hàm OAPI, sandbox thực thi code Python trực tiếp, **48 workflow skills kết cấu** có sẵn và đội ngũ **1 AI Đội trưởng + 6 Chuyên viên AI** chạy phân tích song song.

## Thành Phần Có Sẵn Trong Thư Mục Này

```text
etab-nang/
├── README.md                          # Hướng dẫn cài đặt & sử dụng (file này)
├── mcp/
│   └── etabs-mcp-pro/                 # Mã nguồn MCP nâng cao (david-mamani/etabs-mcp + 48 workflow skills + build.ps1 đóng gói .exe)
├── skills/
│   ├── etab-nang-vn/                  # Skill Tiếng Việt chuyên sâu chuẩn TCVN
│   ├── etabs-mcp-api/                 # Skill điều khiển API gốc của etabs-mcp-pro
│   ├── etabs-router/                  # Quy tắc an toàn COM API (từ parleychou/Civill_AI_Skills)
│   ├── excel-agent-skills/            # Đọc/xuất báo cáo Excel chuyên sâu bằng openpyxl
│   └── structural-engineer/           # Profile tư duy kỹ sư kết cấu cao cấp (từ K-Dense-AI/scientific-agents)
└── agents/                            # Đội hình 7 AI Agent Tiếng Việt (phân tích song song)
    ├── 00-doi-truong-etab.md          # AI Đội trưởng đối chiếu chéo & điều phối
    ├── 01-chuyen-vien-hinh-anh-video.md
    ├── 02-chuyen-vien-so-lieu-tcvn.md
    ├── 03-chuyen-vien-dung-hinh.md
    ├── 04-chuyen-vien-tai-trong.md
    ├── 05-chuyen-vien-phan-tich-thiet-ke.md
    └── 06-chuyen-vien-tham-tra-qa.md
```

---

## Yêu Cầu Hệ Thống
* **Hệ điều hành:** Windows 10 / 11 (64-bit).
* **Cấu hình khuyến nghị:** RAM **16 GB – 32 GB+**, CPU đa nhân.
* **Phần mềm ETABS:** CSI ETABS **v21 hoặc v22+**.
* **Python:** Python **3.11 trở lên** *(hoặc tự đóng gói thành 1 file `.exe` bằng `build.ps1` có sẵn để chép sang máy khác không cần cài Python)*.

---

## Hướng Dẫn Cài Đặt (2 Cách)

### Cách 1: Chạy trực tiếp từ mã nguồn Python (khuyên dùng khi tùy biến)
Mở PowerShell tại thư mục `etab-nang/mcp/etabs-mcp-pro` và chạy:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
```

Khai báo vào file cấu hình MCP (`mcp_config.json` hoặc `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "etabs": {
      "command": "C:\\duong-dan-toi\\etab-nang\\mcp\\etabs-mcp-pro\\.venv\\Scripts\\python.exe",
      "args": ["-m", "etabs_mcp.main"]
    }
  }
}
```

### Cách 2: Đóng gói thành 1 file `etabs-mcp.exe` (tiện chép sang máy khác không cần Python)
Chạy script đóng gói có sẵn trong thư mục `etab-nang/mcp/etabs-mcp-pro`:

```powershell
.\build.ps1
```
Sau đó trỏ `"command"` trong cấu hình MCP thẳng tới file `etabs-mcp.exe` vừa tạo.

### Nạp bộ Skill Tiếng Việt & Đội ngũ 7 AI Agent
1. Copy toàn bộ 5 thư mục trong `etab-nang/skills/` vào thư mục skills của AI client (`.agents/skills/` hoặc `.claude/skills/`).
2. Copy thư mục `etab-nang/agents/` vào workspace dự án để **AI Đội trưởng** điều phối 6 Chuyên viên.

---

## Cách Sử Dụng Thực Tế
1. **Mở phần mềm CSI ETABS (v21+)** trên máy.
2. Gửi cho AI **hình ảnh bản vẽ / PDF / video hướng dẫn + file Excel/Word số liệu** kèm yêu cầu tiếng Việt:
   > *"Dùng đội ngũ ETABS Nặng: cho Chuyên viên Hình ảnh/Video và Chuyên viên Số liệu TCVN phân tích song song, gửi về Đội trưởng đối chiếu và đề xuất phương án tối ưu nhất để tôi duyệt trước khi vẽ, chạy phân tích, thiết kế, thẩm tra QA và xuất Excel."*
3. **AI Đội trưởng** sẽ tổng hợp phương án -> chờ bạn duyệt -> triển khai lần lượt Dựng hình -> Tải trọng -> Phân tích & Thiết kế -> Thẩm tra QA độc lập và xuất file Excel báo cáo.
