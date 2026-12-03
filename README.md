# Tự Động Hóa CSI ETABS Bằng AI (MCP + Skill Tiếng Việt + Multi-Agent)

Kho lưu trữ đóng gói sẵn **toàn bộ mã nguồn MCP, bộ Skill tiếng Việt (TCVN) và cấu hình đội ngũ AI Agent** được chia rõ thành **2 thư mục theo cấu hình máy** — tải về là cài đặt và sử dụng ngay, không chỉ dẫn link rời:

```text
etab/
├── README.md        # So sánh nhanh 2 phiên bản (file này)
├── etab-nhe/        # Hướng 1: Dành cho MÁY YẾU / PHỔ THÔNG (RAM 8 GB, ETABS v19–v22+)
│   ├── README.md    #   ├── Hướng dẫn cài đặt & sử dụng chi tiết
│   ├── mcp/         #   ├── ETABS-mcp (mdvaleed7/ETABS-mcp — chỉ 3 thư viện Python)
│   ├── skills/      #   ├── etab-nhe-vn (Tiếng Việt) + etabs-router + excel-agent-skills
│   └── agents/      #   └── 5 AI Agent (1 Đội trưởng + 4 Chuyên viên chạy tuần tự)
└── etab-nang/       # Hướng 2: Dành cho MÁY MẠNH / TẦM TRUNG (RAM 16 GB+, ETABS v21+)
    ├── README.md    #   ├── Hướng dẫn cài đặt & sử dụng chi tiết
    ├── mcp/         #   ├── etabs-mcp-pro (david-mamani/etabs-mcp — BM25 OAPI + 48 workflow skills + build .exe)
    ├── skills/      #   ├── etab-nang-vn (Tiếng Việt) + etabs-mcp-api + etabs-router + excel-agent-skills + structural-engineer
    └── agents/      #   └── 7 AI Agent chuyên sâu (1 Đội trưởng + 6 Chuyên viên phân tích song song)
```

---

## So Sánh Nhanh 2 Thư Mục

| Tiêu chí | [`etab-nhe/`](./etab-nhe/) *(Máy yếu)* | [`etab-nang/`](./etab-nang/) *(Máy mạnh / tầm trung)* |
| :--- | :--- | :--- |
| **Cấu hình máy** | RAM từ **8 GB** | RAM từ **16 GB** |
| **Phiên bản ETABS** | ETABS **v19 – v22+** | ETABS **v21 – v22+** |
| **Tự động kết nối ETABS** | Có (Windows COM / `comtypes`) | Có (Windows COM / `comtypes` + `pywin32`) |
| **MCP có sẵn trong folder** | `etab-nhe/mcp/ETABS-mcp` (siêu nhẹ, chỉ 3 thư viện) | `etab-nang/mcp/etabs-mcp-pro` (tìm kiếm BM25 OAPI, sandbox Python, có thể build `.exe`) |
| **Skill có sẵn trong folder** | `etab-nhe-vn` (Tiếng Việt) + `etabs-router` + `excel-agent-skills` | `etab-nang-vn` (Tiếng Việt) + `etabs-mcp-api` + `etabs-router` + `excel-agent-skills` + `structural-engineer` |
| **Đội ngũ AI Agent** | 1 Đội trưởng + 4 Chuyên viên (**chạy tuần tự**) | 1 Đội trưởng + 6 Chuyên viên (**phân tích song song**) |
| **Phân tích đầu vào** | Đọc ảnh, PDF, video, bảng Excel -> đề xuất phương án | Đọc ảnh, PDF, video, Excel/Word -> đối chiếu chéo 2 Agent -> chốt phương án |
| **Phân tích & Thẩm tra QA** | Chạy Analysis, kiểm tra cân bằng lực & chuyển vị cơ bản | Chạy Analysis + Design, kiểm tra dao động/xoắn/tầng mềm/P-Delta, xuất báo cáo Excel đầy đủ |

---

## Truy Cập Nhanh

* **[Vào thư mục `etab-nhe/` (Dành cho máy yếu)](./etab-nhe/)**
* **[Vào thư mục `etab-nang/` (Dành cho máy mạnh / tầm trung)](./etab-nang/)**
