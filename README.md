# 🔌 AI Tools: Cẩm nang Thiết lập Bàn làm việc & Đôi tay thực thi (TOOL)

> **Dự án đồng hành cùng Video 3 thuộc chuỗi bài giảng của Nghiên AI về hệ sinh thái AI Tools & Workspaces.**
> Mọi tài nguyên, cấu hình mẫu và cơ sở dữ liệu thực hành được lưu trữ độc lập tại đây nhằm phục vụ học tập và ứng dụng thực tế.

---

## 💡 Triết lý Cốt Lõi: File-Over-App (Local-First)

Hầu hết mọi người hiện nay đang dùng AI theo kiểu "trò chuyện vu vơ" qua một tab Chat App trên trình duyệt. Bạn có một bộ óc AI thông minh bậc nhất thế giới, nhưng bạn lại nhốt nó vào một căn phòng kính trống rỗng. 

Tại Nghiên AI, chúng tôi vận hành theo triết lý **File-Over-App**:
1. **Dữ liệu phẳng cục bộ là vĩnh viễn và do bạn làm chủ 100%**: Tài liệu SOPs (quy trình vận hành tiêu chuẩn), tài sản tri thức của bạn phải được lưu trữ dưới dạng các file phẳng Markdown (`.md`) hoặc SQLite (`.db`) trên ổ cứng máy tính và đồng bộ qua iCloud/Google Drive.
2. **Model AI chỉ là luồng xử lý tạm thời (như một thực tập sinh đến rồi đi)**: Hôm nay bạn dùng Claude 3.5 Sonnet làm bộ não để đọc file cục bộ, ngày mai bạn hoàn toàn có thể hoán đổi sang Gemini 1.5 Pro hay DeepSeek V4 mà không sợ mất bối cảnh làm việc hay lịch sử dự án.

---

## 📂 1. Thiết lập Không gian tự giải trình (Self-documenting Workspace)

Để trợ lý AI khi nhảy vào thư mục của bạn có thể tự đọc hiểu dự án và làm việc ngay lập tức mà không cần con người onboarding lại, hãy tạo sẵn 2 file tĩnh ở thư mục gốc:

*   **`AGENTS.md`**: Giới thiệu tổng quan dự án, vai trò các thành viên, quy tắc viết code, quy trình test và các ranh giới bảo mật.
*   **`CURRENT_CONTEXT.md`**: Trạng thái hiện tại của dự án, các đầu việc đã hoàn thành, việc đang làm dở, lỗi dự án đang gặp và các bước tiếp theo.

Mỗi khi kết thúc phiên làm việc hoặc cập nhật trạng thái hệ thống, bạn chỉ cần cập nhật file `CURRENT_CONTEXT.md`. AI sẽ tự động đọc file này trước khi thực hiện các yêu cầu tiếp theo để đảm bảo tính liên tục của dự án.

---

## 🔌 2. Kết nối Ngoại vi qua Giao thức MCP (Model Context Protocol)

**Model Context Protocol (MCP)** là một tiêu chuẩn mã nguồn mở kết nối bảo mật các mô hình AI với các nguồn dữ liệu bên ngoài. Bất kỳ giao diện AI hoặc Agent tự trị nào (như OpenClaw, Hermes Agent, Codex App, hay Claude Desktop) đều có thể cắm qua MCP để đọc/ghi tệp, gửi tin nhắn, hay truy vấn database cục bộ.

Trong dự án này, chúng ta sẽ thực hành kết nối Client/Agent tới cơ sở dữ liệu SQLite cục bộ (`demo_content_engine.db`).

### Bước 1: Cài đặt công cụ UV
`uv` là trình quản lý gói Python siêu nhanh được phát triển bởi Astral, cho phép chạy các MCP server tức thì mà không cần cài đặt môi trường phức tạp.

*   **macOS / Linux**:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
*   **Windows (PowerShell)**:
    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```

### Bước 2: Cấu hình tệp kết nối
Dưới đây là ví dụ cấu hình kết nối SQLite MCP Server. Bạn cần điền cấu hình này vào tệp cài đặt của Client/Agent của bạn (ví dụ tệp `claude_desktop_config.json` của Claude Desktop hoặc phần cấu hình MCP của OpenClaw/Hermes):

```json
{
  "mcpServers": {
    "sqlite": {
      "command": "uvx",
      "args": [
        "mcp-server-sqlite",
        "--db-path",
        "/Users/ĐƯỜNG_DẪN_TUYỆT_ĐỐI_ĐẾN_FILE/demo_content_engine.db"
      ]
    }
  }
}
```

*Đường dẫn tệp cấu hình của Claude Desktop mặc định:*
*   **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
*   **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

---

## 🛠️ 3. Thực hành Demo truy vấn SQLite bằng Ngôn ngữ Tự nhiên

Sau khi kết nối MCP Server, bạn hoàn toàn có thể gõ các câu lệnh bằng tiếng Việt để AI/Agent tự động truy vấn dữ liệu dưới nền mà bạn không cần mở phần mềm DB Browser hay gõ code SQL thủ công:

1.  **Câu lệnh 1**: *"Liệt kê tất cả các nguồn dữ liệu đang có trong database."*
    *   *Hành động của Agent:* Tự động gọi MCP Server chạy câu lệnh `SELECT * FROM sources;` và trả về danh sách TechCrunch, Anthropic Blog.
2.  **Câu lệnh 2**: *"Kiểm tra xem hôm nay có bài viết (item) nào mới chưa đọc không?"*
    *   *Hành động của Agent:* Chạy lệnh SQL lọc các items có `status = 'unread'` và báo cáo lại chi tiết bài viết.
3.  **Câu lệnh 3**: *"Tìm bài viết nháp (draft) đã được duyệt và cho biết nội dung bài đăng (post) đã được lên lịch tương ứng."*

---

## 🛡️ 4. 3 Nguyên lý Vàng để Vận hành Workspace Trơn Tru

Khi thiết lập bàn làm việc và cấp quyền cho AI tương tác trên máy tính cục bộ hoặc máy chủ VPS, bạn cần tuân thủ 3 nguyên lý sau:

1.  **Workspace độc lập với Tool (Multi-tool Co-existence)**: Hãy lưu trữ dữ liệu dưới dạng file phẳng cục bộ. Điều này cho phép nhiều công cụ (như Claude Code để sửa nhanh trên terminal, OpenClaw chạy nền VPS nhận lệnh từ Telegram, và Hermes Agent chạy cron-job sao lưu hằng đêm) cùng làm việc chung trên một thư mục mà không bị khóa dữ liệu hay xung đột hệ thống.
2.  **Xác định rõ mục tiêu & Không phát minh lại bánh xe**: Trước khi tự viết code cào web hay đồng bộ, hãy tìm kiếm các MCP server sẵn có trên MCP Registry, ClawHub hay các Nous tools. Hãy tận dụng hệ sinh thái mở của cộng đồng để tiết kiệm thời gian, chỉ tự build tool khi gặp nghiệp vụ đặc thù riêng biệt.
3.  **Điều khiển gián tiếp qua Agent (Unified MCP Gateway)**: Kết nối các MCP Server với các Agent tự trị (như OpenClaw qua Telegram, hoặc qua Codex App). Bạn chỉ cần nhắn tin lệnh qua Telegram, Agent sẽ tự động chạy SQL hoặc ghi Notion dưới nền qua cổng MCP mà bạn không cần mở trình duyệt hay đăng nhập ứng dụng thủ công.

### Quy tắc Bảo mật nâng cao:
*   **Phân quyền thư mục ghi (Write-Permission Sandboxing)**: Giới hạn quyền ghi của AI chỉ nằm trong thư mục dự án cụ thể. Tuyệt đối không cho phép AI tự chạy terminal có quyền root (`sudo`) hoặc ghi vào thư mục hệ thống.
*   **Vệ sinh Ngữ cảnh (Context Hygiene)**: Cấu hình loại trừ hoặc dùng `.gitignore` ngăn AI quét các file build tạm thời, file log quá lớn để tiết kiệm token và tránh AI bị ảo giác (hallucination).

---

## 📞 Liên hệ & Cộng đồng

*   **Facebook Group**: [Cộng đồng Nghiên AI (640,000+ thành viên)](https://www.facebook.com/groups/aianhlam)
*   **Slides Hub**: [jackvi810.github.io/nghienai-slides](https://jackvi810.github.io/nghienai-slides/)
*   **Kênh YouTube**: [Nghiên AI Official Channel](https://www.youtube.com/@nghienai)
