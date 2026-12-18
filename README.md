# NCS VAA k1 · Xưởng tổng quan tài liệu

**Truy cập:** https://phd-vaa-cohort-1.github.io/

Công cụ trên web giúp nghiên cứu sinh chuẩn bị dữ liệu cho một tổng quan tài liệu có hệ thống. Bạn đi từ các tệp xuất từ cơ sở dữ liệu thư mục tới bản đồ biến nghiên cứu và sơ đồ PRISMA 2020. Mọi xử lý dữ liệu đều chạy ngay trong trình duyệt, không cần cài đặt hay đăng nhập.

## Chức năng

| Bước | Công cụ làm gì |
|---|---|
| **Nhập và gộp** | Đọc tệp Web of Science (.txt thường hoặc tab), Scopus (.csv), Biblioshiny/RStudio bibliometrix (.xlsx, .csv, .json), Dimensions, Lens, OpenAlex, PubMed (.nbib), RIS và BibTeX; tự nhận định dạng và hàng tiêu đề. Loại bản ghi trùng theo DOI, theo tiêu đề và theo tiêu đề gần giống (ngưỡng tự chỉnh). Bản ghi giữ lại được bổ sung thông tin còn thiếu từ bản trùng. |
| **Sàng lọc** | Lọc theo năm, loại tài liệu, ngôn ngữ, bài bị rút, truy vấn chủ đề (AND/OR/\*) và danh sách tạp chí cần loại (nhập được từ .xlsx). Mỗi bản ghi bị loại có ghi lý do. Có thể giữ hoặc loại thủ công. |
| **Trắc lượng (Biblioshiny)** | Nguồn dữ liệu, chuỗi tìm kiếm và tiêu chí lựa chọn; số công bố theo năm, nguồn, tác giả, bài trích dẫn nhiều; mạng đồng xuất hiện từ khoá (phân cụm Louvain); xu hướng chủ đề (Trend Topics), bản đồ chủ đề (Thematic Map) và tiến hoá chủ đề (Thematic Evolution) tính theo cách của Biblioshiny; bản nháp phần tổng quan trắc lượng xuất được ra Word; hướng dẫn chạy Biblioshiny với tệp đã sàng lọc. |
| **Bản đồ biến** | Trích quan hệ giữa các biến (chiều tác động, biến trung gian, biến điều tiết, lý thuyết nền) bằng quy tắc ngôn ngữ hoặc AI. Hiển thị thành mạng tương tác, kèm câu bằng chứng và gợi ý khoảng trống nghiên cứu. |
| **Toàn văn AI** | Tách chữ từ PDF ngay trong trình duyệt. AI điền phiếu trích xuất theo các trường bạn định nghĩa, kèm câu trích có số trang. |
| **Lược khảo bài báo** | AI đọc toàn văn một bài báo thực nghiệm và phân tích lý thuyết được sử dụng (tác giả đề xuất, công trình nền tảng, khái niệm, luận điểm, quá trình phát triển) và cách vận dụng lý thuyết để xây dựng từng giả thuyết, mô hình và vai trò của từng lý thuyết. Mỗi ý có trích dẫn nguyên văn được đối chiếu với PDF; sơ đồ mô hình vẽ từ các giả thuyết; xuất Word. |
| **Bài tập 1: Đề cương** | Vấn đề, đối tượng, bối cảnh và câu hỏi nghiên cứu; mô hình khái niệm có vai trò biến, cấp độ phân tích và lý thuyết nền, sơ đồ tự vẽ theo cấp độ; đề cương tổng quan 6 phần dựng từ dữ liệu hoặc viết bằng AI; xuất cả 3 sản phẩm ra một tệp Word. |
| **Bài tập 2: Ma trận** | Chọn 6–8 bài có phản biện 2022–2026; ma trận tổng quan 10 cột (điền từ phiếu toàn văn hoặc AI); định nghĩa khái niệm kèm trích dẫn nguyên văn; danh mục tài liệu tham khảo APA 7; phát hiện chính, vấn đề cần làm rõ và dàn ý slide để trình bày. |
| **Bằng chứng ở mọi chỗ** | Bản nháp trắc lượng viết theo Phát hiện → Bằng chứng → Ý nghĩa, kèm trích dẫn APA các bài tiêu biểu và danh mục tài liệu. Đề cương, khoảng trống, phát hiện của ma trận ghi rõ bài ủng hộ, bài trái chiều và một câu trích nguyên văn. Mỗi ô ma trận do AI điền có câu trích được đối chiếu với tóm tắt hoặc PDF. |
| **Bảng kết quả Biblioshiny** | Tải các bảng xuất từ Biblioshiny (Annual Production, Sources, Authors, Trend Topics, Thematic Map…); trang vẽ lại, viết câu diễn giải và đưa vào bản nháp. Tệp .RData được hướng dẫn chuyển sang Excel. |
| **Prompt AI có sẵn, sửa được** | Mỗi thẻ có các prompt soạn sẵn (trích quan hệ, phiếu toàn văn, lược khảo, đề cương, ma trận, định nghĩa, slide, diễn giải trắc lượng, khoảng trống, phản biện mô hình, đoạn phương pháp PRISMA). Kết nối khoá API là chạy được; sửa lời dặn rồi bấm chạy hoặc Ctrl+Enter. Toàn bộ dữ liệu gốc (bản ghi sau sàng lọc, số liệu trắc lượng, bảng Biblioshiny/VOSviewer, phiếu toàn văn) được gửi kèm tự động. Chưa có khoá vẫn chép được prompt kèm dữ liệu để dán vào Gemini hoặc ChatGPT. |
| **Làm bằng AI khác, dán kết quả lại** | Ô prompt nào cũng có nút “Làm bằng AI khác”: chép hoặc tải prompt đầy đủ (kèm dữ liệu), tải dữ liệu thô (.csv) hoặc gói đầy đủ (.md), rồi dán câu trả lời của ChatGPT, Claude, Copilot… vào trang để trang xử lý tiếp như khi AI trả lời trực tiếp, kể cả đối chiếu trích dẫn. Khi AI đang dùng báo quá tải (high demand, 503, hết lượt), cửa sổ này tự mở. |
| **Bài tập 1: bản nháp tổng hợp, bỏ qua từng bước** | Mỗi bước làm xong được gom ngay vào bản nháp bên phải (dữ liệu, khái niệm kèm trích dẫn, Sản phẩm 1, mô hình và giả thuyết, đề cương). Bước nào chưa cần làm thì bấm “Bỏ qua bước này”; bản nháp ghi rõ bước đã bỏ qua. |
| **Tìm bài trên OpenAlex, PDF miễn phí** | Chưa có tệp WoS/Scopus vẫn tìm được bài trực tiếp trên OpenAlex (miễn phí, không cần khoá), chọn rồi thêm vào dữ liệu. Ở Bài tập 2 tìm nhanh bài 2022–2026. Nút “Bổ sung” tra DOI để điền tóm tắt còn thiếu, cập nhật số trích dẫn và liệt kê bài có bản PDF truy cập mở hợp pháp. Chỉ gửi chuỗi tìm kiếm hoặc DOI tới api.openalex.org. |
| **Xuất BibTeX** | Tệp .bib cho LaTeX, Overleaf, JabRef, Zotero (khoá trích dẫn chuẩn ASCII, kể cả tên tiếng Việt). |
| **Xoá dữ liệu thô, nhập lại** | Thẻ Nhập và gộp có khung Quản lý dữ liệu đầu vào: xoá dữ liệu thô rồi nhập lại ngay, chỉ xoá dữ liệu thô, xoá kết quả Biblioshiny/VOSviewer, xoá bài báo PDF. Bài làm Bài tập 1, 2 và prompt được giữ; có nút Hoàn tác. |
| **Gemini ổn định** | Tự giãn nhịp gửi theo hạn mức; thử lại theo từng loại lỗi (quá tải 503, giới hạn mỗi phút 429 theo thời gian chờ Google báo, mất mạng, quá thời gian, trả lời trống); tự nhắc lại khi trả lời sai JSON; hết lượt trong ngày hoặc quá tải kéo dài thì tự chuyển sang mô hình Flash/Flash-Lite dự phòng (mỗi mô hình có hạn mức riêng). Chỉ khi mọi mô hình đều lỗi mới mở cửa sổ Làm bằng AI khác. |
| **Tiến độ từng bước, việc còn thiếu** | Mỗi thẻ có khung Tiến độ: bước nào xong (tự nhận hoặc bạn tick “đã làm xong”) có dấu ✓, bước chưa làm có nút làm tay và nút nhờ AI, kèm gợi ý bước nên làm tiếp và thẻ tiếp theo. Thanh thẻ trên cùng ghi số bước đã xong. Văn bản do trang hay AI tạo không còn chỗ trống dạng [cần bổ sung]: phần chưa có căn cứ được liệt kê ở khung Việc còn thiếu, có liên kết quay lại đúng bước. |
| **Ba nút tải riêng** | Ở đầu trang: Tải dữ liệu thư mục; Tải kết quả Biblioshiny / VOSviewer (bảng Excel/CSV, tệp map và network .txt/.json, mạng Pajek .net); Tải bài báo PDF. Các thẻ sau ghi rõ dữ liệu đang dùng và có đường dẫn về thẻ đã tải để tải dữ liệu mới. |
| **Hướng dẫn từng thẻ** | Mỗi thẻ có khung “cách dùng” với các bước, nút tải tệp và cách thẻ đó trình bày bằng chứng; ẩn được khi đã quen. |
| **PRISMA và xuất** | Nút **Xuất Excel** và **Xuất PowerPoint** luôn có ở đầu trang. Excel mở đầu bằng trang “Tổng hợp” đối chiếu từng yêu cầu của đề bài; PowerPoint là bài trình bày đủ 4 phần (trắc lượng, lược khảo, Bài tập 1, Bài tập 2) kèm biểu đồ, sơ đồ mô hình, ma trận và APA 7. Sơ đồ PRISMA 2020 tự cập nhật. Xuất WoS .txt (dùng cho VOSviewer, Bibliometrix), Scopus .csv, RIS (Zotero, EndNote), Excel tổng hợp và tệp dự án .json. |
| **Word trọn bộ Chương 2** | Nút **Xuất Word trọn bộ** ở đầu trang và trong khung tiến độ mỗi thẻ: một tệp Word có trang bìa, mục lục, rồi lần lượt PRISMA, tổng quan trắc lượng, Bài tập 1 (kèm hình mô hình), Bài tập 2 và lược khảo. Chỉ gồm các phần đã làm, không có ô trống hay dấu ngoặc vuông. Word của từng thẻ cũng chỉ xuất phần đã làm. |
| **Dễ dùng cho mọi người** | Đủ 9 thẻ luôn hiện, có đánh số thứ tự và số bước đã xong; nút “Bỏ qua, tới nội dung chính” cho người dùng bàn phím; mọi ô nhập có nhãn cho trình đọc màn hình; độ tương phản đạt chuẩn WCAG AA; nút đủ lớn để bấm trên điện thoại. |

## AI: dùng Google Gemini miễn phí

1. Vào [Google AI Studio](https://aistudio.google.com/apikey), đăng nhập bằng tài khoản Google và bấm **Create API key**. Không cần thẻ thanh toán.
2. Trên trang, bấm **Nguồn AI** ở góc trên, chọn **Google Gemini** rồi dán khoá vào.
3. Bấm **Kiểm tra kết nối**. Các nút **Tải bài báo lên và phân tích** (Lược khảo), **Tải bài báo lên và điền phiếu** (Toàn văn) và **Tải PDF lên và điền ma trận** (Bài tập 2) mở hộp chọn tệp, đọc PDF rồi chạy AI ngay.

Trang cũng hỗ trợ Groq, OpenRouter (có mô hình miễn phí), DeepSeek (trả phí, rất rẻ, ngữ cảnh 1 triệu token), OpenAI và Anthropic Claude API. Mỗi người tự dùng khoá của mình.

## Điều kiện sử dụng và quyền riêng tư

- **Trang không lưu khoá API của bất kỳ ai.** Khoá chỉ nằm trong bộ nhớ của tab trình duyệt đang mở. Khoá không được ghi vào localStorage, IndexedDB hay cookie, không có trong tệp dự án hay tệp xuất, và không được gửi tới bất kỳ máy chủ nào của trang. Tải lại hoặc đóng trang là khoá bị xoá.
- Khoá chỉ được gửi thẳng từ trình duyệt của bạn tới nhà cung cấp bạn chọn, kèm nội dung bạn yêu cầu phân tích.
- Ở gói miễn phí, Google có thể dùng dữ liệu gửi lên để cải thiện sản phẩm. Đừng gửi bản thảo chưa công bố hoặc dữ liệu nhạy cảm qua gói miễn phí.
- Tệp thư mục và kết quả dự án chỉ được lưu trong trình duyệt của bạn. Hãy dùng **Lưu tệp dự án** để sao lưu.
- Kết quả trích xuất tự động cần được người nghiên cứu kiểm tra trước khi dùng.

## Kỹ thuật

Toàn bộ ứng dụng nằm trong một tệp `index.html`, không cần backend hay bước build. Thư viện tải từ cdnjs: SheetJS để đọc và ghi Excel, pdf.js để tách chữ PDF. Dữ liệu mẫu đi kèm là các bài báo hư cấu, chỉ để minh hoạ.
