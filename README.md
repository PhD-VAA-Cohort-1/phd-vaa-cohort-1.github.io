# NCS VAA k1 · Xưởng tổng quan tài liệu

**Truy cập:** https://n2trang.github.io/ncs-vaa-k1/

Công cụ trên web giúp nghiên cứu sinh chuẩn bị dữ liệu cho một tổng quan tài liệu có hệ thống. Bạn đi từ các tệp xuất từ cơ sở dữ liệu thư mục tới bản đồ biến nghiên cứu và sơ đồ PRISMA 2020. Mọi xử lý dữ liệu đều chạy ngay trong trình duyệt, không cần cài đặt hay đăng nhập.

## Chức năng

| Bước | Công cụ làm gì |
|---|---|
| **Nhập và gộp** | Đọc tệp Web of Science (.txt), Scopus (.csv), RIS và BibTeX. Loại bản ghi trùng theo DOI, theo tiêu đề và theo tiêu đề gần giống (ngưỡng tự chỉnh). Bản ghi giữ lại được bổ sung thông tin còn thiếu từ bản trùng. |
| **Sàng lọc** | Lọc theo năm, loại tài liệu, ngôn ngữ, bài bị rút, truy vấn chủ đề (AND/OR/\*) và danh sách tạp chí cần loại (nhập được từ .xlsx). Mỗi bản ghi bị loại có ghi lý do. Có thể giữ hoặc loại thủ công. |
| **Tổng quan** | Số công bố theo năm, nguồn công bố, tác giả, từ khoá, mạng đồng xuất hiện từ khoá, các bài được trích dẫn nhiều nhất. |
| **Bản đồ biến** | Trích quan hệ giữa các biến (chiều tác động, biến trung gian, biến điều tiết, lý thuyết nền) bằng quy tắc ngôn ngữ hoặc AI. Hiển thị thành mạng tương tác, kèm câu bằng chứng và gợi ý khoảng trống nghiên cứu. |
| **Toàn văn AI** | Tách chữ từ PDF ngay trong trình duyệt. AI điền phiếu trích xuất theo các trường bạn định nghĩa, kèm câu trích có số trang. |
| **PRISMA và xuất** | Sơ đồ PRISMA 2020 tự cập nhật. Xuất WoS .txt (dùng cho VOSviewer, Bibliometrix), Scopus .csv, RIS (Zotero, EndNote), Excel tổng hợp và tệp dự án .json. |

## AI: dùng Google Gemini miễn phí

1. Vào [Google AI Studio](https://aistudio.google.com/apikey), đăng nhập bằng tài khoản Google và bấm **Create API key**. Không cần thẻ thanh toán.
2. Trên trang, bấm **Nguồn AI** ở góc trên, chọn **Google Gemini** rồi dán khoá vào.
3. Bấm **Kiểm tra kết nối**, sau đó dùng **Trích bằng AI** (bản đồ biến) hoặc **Điền phiếu bằng AI** (toàn văn).

Trang cũng hỗ trợ Groq, OpenRouter (có mô hình miễn phí), OpenAI và Anthropic Claude API. Mỗi người tự dùng khoá của mình.

## Điều kiện sử dụng và quyền riêng tư

- **Trang không lưu khoá API của bất kỳ ai.** Khoá chỉ nằm trong bộ nhớ của tab trình duyệt đang mở. Khoá không được ghi vào localStorage, IndexedDB hay cookie, không có trong tệp dự án hay tệp xuất, và không được gửi tới bất kỳ máy chủ nào của trang. Tải lại hoặc đóng trang là khoá bị xoá.
- Khoá chỉ được gửi thẳng từ trình duyệt của bạn tới nhà cung cấp bạn chọn, kèm nội dung bạn yêu cầu phân tích.
- Ở gói miễn phí, Google có thể dùng dữ liệu gửi lên để cải thiện sản phẩm. Đừng gửi bản thảo chưa công bố hoặc dữ liệu nhạy cảm qua gói miễn phí.
- Tệp thư mục và kết quả dự án chỉ được lưu trong trình duyệt của bạn. Hãy dùng **Lưu tệp dự án** để sao lưu.
- Kết quả trích xuất tự động cần được người nghiên cứu kiểm tra trước khi dùng.

## Kỹ thuật

Toàn bộ ứng dụng nằm trong một tệp `index.html`, không cần backend hay bước build. Thư viện tải từ cdnjs: SheetJS để đọc và ghi Excel, pdf.js để tách chữ PDF. Dữ liệu mẫu đi kèm là các bài báo hư cấu, chỉ để minh hoạ.
