# 🔌 AI Tools: Cẩm nang Thiết lập Bàn làm việc & Đôi tay thực thi (TOOL)

> **Dự án đồng hành cùng Video 3 thuộc chuỗi bài giảng "The Claude Playbook" của Nghiên AI.**
> Mọi tài nguyên, cấu hình mẫu và cơ sở dữ liệu thực hành được lưu trữ độc lập tại đây nhằm phục vụ học tập và ứng dụng thực tế.

---

## 💡 Triết lý Cốt Lõi: File-Over-App (Local-First)

Hầu hết mọi người hiện nay đang dùng AI theo kiểu "trò chuyện vu vơ" qua một tab Chat App trên trình duyệt. Bạn có một bộ óc AI thông minh bậc nhất thế giới, nhưng bạn lại nhốt nó vào một căn phòng kính trống rỗng. 

Tại Nghiên AI, chúng tôi vận hành theo triết lý **File-Over-App**:
1. **Dữ liệu phẳng cục bộ là vĩnh viễn và do bạn làm chủ 100%**: Tài liệu SOPs (quy trình vận hành tiêu chuẩn), tài sản tri thức của bạn phải được lưu trữ dưới dạng các file phẳng Markdown (`.md`) trên ổ cứng máy tính và đồng bộ qua iCloud/Google Drive.
2. **Model AI chỉ là luồng xử lý tạm thời (như một thực tập sinh đến rồi đi)**: Hôm nay bạn dùng Claude 3.5 Sonnet làm bộ não để đọc file cục bộ và viết code, ngày mai bạn hoàn toàn có thể hoán đổi sang Gemini 1.5 Pro hay DeepSeek V4 mà không sợ mất bối cảnh làm việc hay lịch sử dự án.

---

## 📂 1. Thiết lập Không gian tự giải trình (Self-documenting Workspace)

Để trợ lý AI khi nhảy vào thư mục của bạn có thể tự đọc hiểu dự án và làm việc ngay lập tức mà không cần con người onboarding lại, hãy tạo sẵn 2 file tĩnh ở thư mục gốc:

*   **`AGENTS.md`**: Giới thiệu tổng quan dự án, vai trò các thành viên, quy tắc viết code, quy trình test và các ranh giới bảo mật.
*   **`CURRENT_CONTEXT.md`**: Trạng thái hiện tại của dự án, các đầu việc đã hoàn thành, việc đang làm dở, lỗi runtime đang gặp và các bước tiếp theo.

Mỗi khi kết thúc phiên làm việc hoặc cập nhật trạng thái hệ thống, bạn chỉ cần cập nhật file `CURRENT_CONTEXT.md`. AI sẽ tự động đọc file này trước khi thực hiện các yêu cầu tiếp theo để đảm bảo tính liên tục của dự án.

---

## 🔌 2. Kết nối Ngoại vi qua Giao thức MCP (Model Context Protocol)

**Model Context Protocol (MCP)** là một tiêu chuẩn mã nguồn mở do Anthropic phát triển, hoạt động giống như cổng sạc USB-C chung cho toàn bộ thế giới AI. AI chỉ cần cắm vào cổng MCP Server chạy ngầm là tự động đọc hiểu dữ liệu ngoại vi (Notion, SQLite, Google Drive, Brave Search...).

Trong dự án này, chúng ta sẽ thực hành kết nối Claude Desktop tới cơ sở dữ liệu SQLite cục bộ (`demo_content_engine.db`).

### Bước 1: Cài đặt công cụ UV
`uv` là trình quản lý gói Python siêu nhanh được phát triển bởi Astral, cho phép chạy các MCP server tức thì mà không cần cài đặt môi trường Python phức tạp.

*   **macOS / Linux**:
    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
*   **Windows (PowerShell)**:
    ```powershell
    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    ```

### Bước 2: Cấu hình tệp `claude_desktop_config.json`
Tệp cấu hình của Claude Desktop nằm tại các đường dẫn mặc định sau:
*   **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
*   **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

Sao chép nội dung cấu hình dưới đây và dán vào tệp cấu hình trên (nhớ sửa đường dẫn `--db-path` trỏ chính xác đến tệp `demo_content_engine.db` trên máy của bạn):

```json
{
  "mcpServers": {
    "sqlite": {
      "command": "uvx",
      "args": [
        "mcp-server-sqlite",
        "--db-path",
        "/Users/TÊN_USER_CỦA_BẠN/Documents/Nghien-AI/brand-identity/projects/ai-tools/demo_content_engine.db"
      ]
    }
  }
}
```

### Bước 3: Khởi động lại Claude Desktop
Sau khi lưu cấu hình, khởi động lại ứng dụng Claude Desktop trên máy tính. Bạn sẽ thấy biểu tượng chiếc phích cắm điện 🔌 (MCP) xuất hiện ở góc dưới bên phải giao diện chat, báo hiệu Claude đã được trang bị đôi tay kết nối dữ liệu thành công.

---

## 🛠️ 3. Thực hành Demo truy vấn SQLite bằng Ngôn ngữ Tự nhiên

Trong Claude Desktop, bạn hoàn toàn có thể gõ các câu lệnh bằng tiếng Việt để AI tự động truy vấn dữ liệu dưới nền mà bạn không cần mở phần mềm DB Browser hay gõ code SQL thủ công:

1.  **Câu lệnh 1**: *"Liệt kê tất cả các nguồn dữ liệu đang có trong database."*
    *   *Hành động của Claude:* Tự động gọi MCP Server chạy câu lệnh `SELECT * FROM sources;` và trả về danh sách TechCrunch, Anthropic Blog.
2.  **Câu lệnh 2**: *"Kiểm tra xem hôm nay có bài viết (item) nào mới chưa đọc không?"*
    *   *Hành động của Claude:* Chạy lệnh SQL lọc các items có `status = 'unread'` và báo cáo lại chi tiết bài viết về MCP.
3.  **Câu lệnh 3**: *"Tìm bài viết nháp (draft) đã được duyệt và cho biết nội dung bài đăng (post) đã được lên lịch tương ứng."*

---

## 🛡️ 4. Hàng rào Bảo mật & Tài chính (3 Nguyên lý Vàng)

Khi cấp quyền cho AI tương tác trực tiếp trên máy tính local, hãy luôn nhớ kỹ **3 nguyên lý vàng** sau để tránh thảm họa hệ thống:

1.  **Tránh quá tải công cụ (Tool Overload)**: Chỉ cài đặt các MCP Server bạn thực sự sử dụng hàng ngày (tối đa 5-7 tools). Cài quá nhiều tool sẽ làm phình to Context Window (gây lãng phí chi phí API) và làm AI bị loạn, dẫn đến gọi sai công cụ hoặc gọi các hàm không tồn tại.
2.  **Thiết lập hàng rào tài chính (Financial Caps)**: Trong các vòng lặp tự sửa lỗi (Self-correction Loop), AI có thể chạy API sửa đi sửa lại hàng trăm lần. Hãy luôn cài đặt giới hạn ngân sách chi tiêu hàng ngày (Daily Spend Limit) trên bảng điều khiển API của Anthropic/OpenAI để tránh việc tài khoản bay mất hàng trăm USD sau một đêm ngủ quên.
3.  **Không bao giờ cấp quyền root (`sudo`) vô điều kiện**: Khi AI chạy dòng lệnh trên Terminal local của bạn (như thông qua Cursor Terminal hay Claude Code), tuyệt đối không bao giờ cho phép AI tự động chạy các lệnh nguy hiểm mà không có con người phê duyệt (Human-in-the-loop). Bạn luôn là người chốt chặn cuối cùng.

---

## 📞 Liên hệ & Cộng đồng

*   **Facebook Group**: [Cộng đồng Nghiên AI (640,000+ thành viên)](https://www.facebook.com/groups/aianhlam)
*   **Slides Hub**: [jackvi810.github.io/nghienai-slides](https://jackvi810.github.io/nghienai-slides/)
*   **Kênh Youtube**: [Nghiên AI Official Channel](https://www.youtube.com/@nghienai)
