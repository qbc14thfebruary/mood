ĐẶC TẢ KỸ THUẬT: NỀN TẢNG NHẮN TIN HỢP NHẤT (OMNICHANNEL CLIENT-SIDE)


0. Kiến trúc hệ thống & Quy tắc đóng gói (Core Constraints)

• Triết lý Local-First & Privacy: Nền tảng hoạt động hoàn toàn phía Client (Client-side). Mọi cấu hình, kết nối API/Socket và dữ liệu tin nhắn đều được xử lý và lưu trữ trực tiếp trên thiết bị của người dùng (IndexedDB / LocalStorage / SQLite qua Rust). Hệ thống không lưu trữ đám mây trung gian, không kiểm soát và không có quyền truy cập dữ liệu người dùng.
• Tech Stack & Đóng gói "1 lần tải" (Single-Bundle / Zero-CDN):
	• Backend / Core System: Sử dụng Rust (Tauri / Webview hoặc WebAssembly) để xử lý lõi hệ thống, quản lý kết nối đa luồng, mã hóa dữ liệu cục bộ và tối ưu hiệu năng.
	• Frontend (Zero-Dependency): Xây dựng giao diện mang trải nghiệm phản hồi tức thì (Reactive) như các framework hiện đại nhưng chỉ sử dụng thuần HTML5 + CSS3 + Vanilla JavaScript (ES6+) theo mô hình Component-based tự quản lý State.
	• Quy tắc Offline-First tuyệt đối: KHÔNG sử dụng CDN, KHÔNG gọi thư viện/framework bên thứ 3 từ internet (không Tailwind CDN, không React/Vue, không Google Fonts online, không FontAwesome online). Toàn bộ CSS, JS, icon SVG đều được nhúng nội tuyến (inline) hoặc đóng gói cục bộ trong 1 lần tải duy nhất để ứng dụng chạy độc lập ngay lập tức.

1. Tổng quan giao diện (App Shell & Layout Rules)

• Phong cách: Hiện đại, tối giản (Minimalist), mật độ thông tin hợp lý, ưu tiên tốc độ xử lý tin nhắn tập trung đa nền tảng và thao tác nhanh với AI.
• Khung chuẩn cố định (100vh):
	• Sử dụng CSS Grid/Flexbox khóa chiều cao toàn màn hình (height: 100vh; overflow: hidden), tuyệt đối không xuất hiện thanh cuộn của trình duyệt. Chỉ cho phép cuộn nội bộ (overflow-y: auto) trong từng vùng danh sách hoặc lịch sử chat.
• Chống Layout Shift (CLS = 0):
	• Định kích thước cố định (width, height, flex-shrink: 0) cho avatar, badge, skeleton và thanh trạng thái.
	• Khi AI stream chữ hoặc cập nhật tin nhắn real-time, chỉ mở rộng nội dung bên trong vùng cuộn của khung tương ứng, không làm xê dịch các cột hay thanh điều hướng xung quanh.

2. Chi tiết các phân vùng giao diện


A. Top Bar (Thanh điều hướng trên cùng)

• Kích thước: Chiều cao cố định 52px (trong khoảng 48px - 56px), có viền mảnh (1px solid) phân tách với vùng nội dung.
• Bên trái: Logo hệ thống (inline SVG) + Tên ứng dụng (click để reset về trạng thái mặc định hoặc làm mới view).
• Ở giữa — Ticker/Marquee tin nhắn mới:
	• Tự động đẩy thông báo chạy ngang khi có tin nhắn mới từ bất kỳ nền tảng nào.
	• Định dạng: [Tên nền tảng] + [Tên User] tin nhắn mới (VD: Zalo + Nguyễn Văn A tin nhắn mới).
	• Tương tác: Tạm dừng chạy (animation-play-state: paused) khi hover chuột. Click vào thông báo sẽ chuyển đúng sang nền tảng nguồn, mở thẳng cuộc trò chuyện của người dùng đó và đẩy hội thoại lên đầu danh sách.
• Bên phải:
	• Chỉ báo trạng thái kết nối Rust Core / Mạng (Online / Reconnecting / Offline).
	• Nút bật/tắt nhanh âm thanh thông báo (sử dụng Web Audio API tạo âm thanh nội bộ, không cần file mp3 ngoài).
	• Nút chuyển đổi giao diện Sáng / Tối (Light / Dark mode thông qua CSS Variables).

B. Left Sidebar (Thanh điều hướng nền tảng bên trái)

• Thay đổi kích thước linh hoạt (Resizable):
	• Cho phép kéo thanh resize ở cạnh phải sidebar bằng chuột (min-width: 70px, max-width: 260px) hoặc bấm nút toggle thu gọn/mở rộng nhanh.
• Hiển thị thích ứng theo chiều rộng (Ngưỡng 120px):
	• Thu gọn (< 120px): Chỉ hiển thị icon/logo từng nền tảng (Zalo, Messenger, Telegram, WhatsApp...) + tooltip tên khi hover.
	• Mở rộng (>= 120px): Hiển thị icon/logo + tên nền tảng gọn gàng trên một dòng (white-space: nowrap; overflow: hidden).
• Badge số lượng chưa đọc: Cập nhật real-time tổng số tin nhắn chưa đọc trên từng mục nền tảng (ẩn badge khi bằng 0).
• User Profile Box (Góc dưới cùng bên trái):
	• Hiển thị Avatar, Tên người dùng cục bộ, và chấm trạng thái hoạt động (Đang hoạt động / Bận / Ngoại tuyến).
	• Click mở Popover/Dropdown menu gồm 3 mục:
		1. Cài đặt tài khoản
		2. Quản lý kết nối nền tảng (Cấu hình token/webhook/bridge với Rust backend)
		3. Đăng xuất / Khóa ứng dụng

C. Main Content (Khu vực nội dung chính — Chia 3 cột độc lập)


Cột 1 (Trái): Danh sách hội thoại (ChatList)

• Thanh tìm kiếm & bộ lọc: Ô tìm kiếm real-time theo tên hoặc nội dung tin nhắn + 2 tab lọc: Tất cả | Chưa đọc.
• Danh sách hội thoại (thuộc nền tảng đang chọn):
	• Hiển thị: Avatar, Tên người gửi, đoạn tin nhắn cuối (cắt gọn 1 dòng text-overflow: ellipsis), thời gian tương đối, và badge/chấm tròn báo chưa đọc.
	• Có trạng thái active nổi bật khi hội thoại đang được mở.

Cột 2 (Giữa): Khung nội dung tin nhắn (ChatWindow)

• Header: Tên người đang chat, nhãn nền tảng kết nối, trạng thái online / lần hoạt động gần nhất.
• Body (Lịch sử tin nhắn):
	• Hỗ trợ hiển thị đa định dạng: Text, Image (click mở modal Lightbox phóng to nội bộ), File (tên file, dung lượng, nút tải xuống qua Rust API), Link (hiển thị thẻ link rõ ràng).
	• Thao tác Quote (Trích dẫn): Hover vào mỗi tin nhắn sẽ hiện nút: "Trả lời (Quote)" và "Hỏi AI".
• Input Area:
	• Ô nhập văn bản đa dòng (textarea tự giãn chiều cao tối đa 4-5 dòng rồi cuộn, nhấn Enter để gửi, Shift + Enter để xuống dòng).
	• Thanh preview tin nhắn đang được Quote (nếu có) kèm nút X để hủy.
	• Nút đính kèm ảnh/file, bảng chọn Emoji thuần Unicode/HTML (không gọi thư viện ngoài), và nút Gửi.

Cột 3 (Phải): Bảng thông tin & Trợ lý AI (RightInspectorPanel — 2 Tab)

• Tab 1 — Thông tin (InfoTab):
	• Phần trên (Hồ sơ): Avatar lớn, Tên hiển thị, nền tảng nguồn, thông tin liên hệ (SĐT, Email, UID) và ô ghi chú khách hàng (tự động lưu vào bộ nhớ cục bộ).
	• Phần dưới (Kho lưu trữ chung): Chia 3 tab con: Ảnh | File | Link trích xuất tự động từ lịch sử hội thoại hiện tại.
• Tab 2 — Chat AI (AICopilotTab — Tách biệt hoàn toàn với Cột 2):
	• Khung chat nội bộ giữa người dùng và AI Agent (giao tiếp với LLM cục bộ hoặc API key do người dùng tự cấu hình). Tuyệt đối không gửi nhầm nội dung này ra ngoài cho khách hàng.
	• Hành động nhanh (Quick Actions):
		• Nút "Tóm tắt hội thoại".
		• Nút "Gợi ý câu trả lời" dựa trên ngữ cảnh tin nhắn gần nhất.
	• Nhận ngữ cảnh từ Quote: Khi người dùng bấm "Hỏi AI" từ một tin nhắn ở Cột 2, nội dung tin nhắn đó tự động được đính kèm làm thẻ ngữ cảnh vào khung nhập của AICopilotTab.
	• Chèn câu trả lời: Mỗi phản hồi của AI có nút "Chèn vào ô nhập tin" để đổ thẳng văn bản vào textarea ở Cột 2 cho người dùng chỉnh sửa trước khi bấm gửi.

D. Footer (Thanh chân trang dưới cùng)

• Kích thước: Chiều cao gọn nhẹ 32px (trong khoảng 28px - 36px).
• Bên trái: Tổng số tin nhắn chưa đọc trên toàn hệ thống + trạng thái đồng bộ dữ liệu với lõi Rust.
• Bên phải: Thông tin phiên bản/bản quyền cục bộ + nút mở modal Nâng cấp gói (Upgrade Plan / Pro License).

3. Yêu cầu kỹ thuật & Kiến trúc Code (Vanilla JS + Rust Bridge)
3.1. Phải có file hướng dẫn cài đặt chi tiết để người không biets gì cũng làm theo từng  bước cài đặt được
3.2. Tổ chức Module hóa trong Vanilla JS:
Chia cấu trúc code rõ ràng thành các Class / Module độc lập (có thể gộp vào 1 file HTML duy nhất khi build):
	• RustBridge: Lớp giao tiếp IPC (window.__TAURI__ hoặc WebSocket/WASM) nhận sự kiện tin nhắn mới và gửi lệnh xuống Rust.
	• Store (State Management): Quản lý State tập trung theo mô hình Pub/Sub (Observer pattern), tách bạch dữ liệu:
		• conversationsByPlatform: Lưu danh sách chat theo từng nền tảng.
		• activeConversationByPlatform: Lưu ID hội thoại đang mở của từng nền tảng.
		• aiThreadsByConversationId: Lưu lịch sử chat riêng với AI tương ứng với từng khách hàng.
	• Các UI Components: AppShell, TopBar, LeftSidebar, UserProfileMenu, ChatList, ChatWindow, RightInspectorPanel (InfoTab & AICopilotTab), Footer.
3.3. Tối ưu hiệu năng DOM (Chống Re-render toàn trang):
	• Tuyệt đối không dùng innerHTML ghi đè lại toàn bộ trang mỗi khi có tin nhắn mới.
	• Sử dụng data-id trên các DOM node của danh sách hội thoại và badge nền tảng để cập nhật trực tiếp đúng phần tử bị thay đổi dữ liệu.
3.4. UX & Hiệu ứng Streaming:
	• Hiển thị Skeleton UI (CSS animation thuần) khi chuyển nền tảng hoặc đang tải lịch sử chat/kho lưu trữ từ bộ nhớ cục bộ.
	• AI Text Streaming: Khi AI trả lời, append từng chunk token vào khung chat AI và tự động cuộn xuống đáy (scrollTop = scrollHeight) nếu người dùng đang ở gần cuối danh sách, đảm bảo mượt mà và không làm giật khung hình.
