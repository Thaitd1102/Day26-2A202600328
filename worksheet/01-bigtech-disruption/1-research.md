# Lab 1 — Phase 1: Chọn case + tự nghiên cứu số liệu

## 1. Case được chọn

- Sản phẩm / công ty bị ảnh hưởng: Stack Overflow.
- Big tech AI / tính năng AI tương tự: ChatGPT của OpenAI và GitHub Copilot của GitHub/Microsoft.
- Thời điểm AI shock: từ tháng 11/2022 khi ChatGPT ra mắt công khai; trước đó GitHub Copilot đã thương mại hóa từ tháng 6/2022.
- Lý do chọn case: Stack Overflow từng là nơi mặc định để developer tìm lời giải khi gặp lỗi code. Sau ChatGPT/Copilot, cùng một nhu cầu đó được giải quyết ngay trong chat hoặc IDE. Case này đủ thú vị vì Stack Overflow không chết ngay, nhưng phải đổi từ mô hình "website hỏi đáp có traffic" sang "nguồn dữ liệu kỹ thuật đáng tin cho AI".

## 2. Tóm tắt bối cảnh trước và sau AI shock

Trước AI, Stack Overflow dựa trên một thói quen rất quen của lập trình viên: gặp lỗi, search Google, mở Stack Overflow, đọc câu trả lời đã được cộng đồng vote, rồi tự sửa code. Mô hình này có lợi thế vì cộng đồng lớn, kho hỏi đáp lâu năm, và tín hiệu chất lượng như vote, accepted answer, comment, edit.

Sau ChatGPT và Copilot, người dùng không còn nhất thiết phải vào một trang Q&A. Họ có thể hỏi bằng ngôn ngữ tự nhiên, dán lỗi cụ thể, yêu cầu giải thích, yêu cầu sửa code theo context của mình. Đây là thay đổi rất lớn: Stack Overflow vẫn có dữ liệu tốt, nhưng trải nghiệm "tôi phải tự tìm và tự nối các mảnh thông tin" bắt đầu yếu hơn so với "AI trả lời trực tiếp vào đúng vấn đề của tôi".

Tôi không xem đây là case Stack Overflow bị AI "giết" hoàn toàn. Traffic và câu hỏi của Stack Overflow đã có xu hướng giảm trước ChatGPT. Nhưng ChatGPT/Copilot làm vấn đề lộ rõ hơn: người dùng không chỉ muốn kho kiến thức, họ muốn một trợ lý xử lý việc tìm, tổng hợp và giải thích.

## 3. Timeline chính

| Mốc thời gian | Sự kiện | Ý nghĩa với case | Nguồn |
|---|---|---|---|
| 2021-06-02 | Prosus công bố ý định mua Stack Overflow với giá 1,8 tỷ USD. | Trước AI shock, Stack Overflow vẫn được định giá như một tài sản cộng đồng/developer knowledge rất lớn. | S-01 |
| 2022-06-21 | GitHub Copilot chính thức mở bán cho developer cá nhân với giá 10 USD/tháng hoặc 100 USD/năm. | AI bắt đầu đi thẳng vào IDE, cạnh tranh với hành vi tra cứu ngoài luồng. | S-04 |
| 2022-11-30 | OpenAI ra mắt ChatGPT. | Cú shock chính: developer có thể hỏi và debug qua chat thay vì tìm câu trả lời cũ. | S-03 |
| 2022-12 | Stack Overflow tạm cấm nội dung tạo bởi ChatGPT vì lo câu trả lời sai nhưng trông thuyết phục. | Phản ứng phòng thủ đầu tiên: bảo vệ chất lượng cộng đồng trước làn sóng AI-generated answers. | S-12 |
| 2023-01 | Similarweb ghi nhận traffic Stack Overflow giảm từ gần 279 triệu lượt truy cập tháng 11/2022 xuống 247 triệu tháng 12/2022. | Dấu hiệu sớm cho thấy hành vi tìm kiếm của developer đang đổi ngay sau ChatGPT. | S-05 |
| 2023-03 | Prosus báo cáo Stack Overflow có hơn 950 paying teams, ARR 55 triệu USD, doanh thu FY23 94 triệu USD. | Mảng Teams/SaaS vẫn có giá trị; vấn đề không phải là không có business, mà là growth/traffic bị ép. | S-08 |
| 2023-05 | DevClass ghi nhận Stack Overflow báo cáo 5,6 triệu visitor/ngày và 3,5 nghìn câu hỏi/ngày, thấp hơn 7,4 triệu visitor và 5,5 nghìn câu hỏi/ngày vào tháng 6/2022. | Không chỉ traffic giảm, lượng câu hỏi mới cũng giảm, tức data flywheel yếu đi. | S-06 |
| 2023-07-27 | Stack Overflow công bố OverflowAI. | Công ty chuyển từ chống AI sang tích hợp AI có attribution và nguồn cộng đồng. | S-10 |
| 2023-10-16 | Stack Overflow giảm khoảng 28% nhân sự. | Tín hiệu tổ chức phải cắt chi phí và tìm đường lợi nhuận trong bối cảnh mới. | S-11 |
| 2024-03 đến 2024-05 | Stack Overflow công bố partnership/API với Google Cloud và OpenAI. | Chuyển moat từ traffic website sang data licensing/API cho AI. | S-13, S-14 |
| FY2024 | Prosus báo cáo Stack Overflow tăng doanh thu 4% lên 98 triệu USD, nhưng GenAI ảnh hưởng hành vi người dùng và business. | Business chưa sụp, nhưng tăng trưởng yếu hơn kỳ vọng và cần cost cutting. | S-09 |

## 4. Bảng bằng chứng số liệu

Yêu cầu: mỗi số liệu phải có nguồn cụ thể gồm URL, tên báo/tổ chức, ngày tháng. Không có số liệu = không có nhận định.

| ID | Nhóm số liệu | Số liệu / trích yếu | Trước / sau AI shock | URL nguồn | Báo / tổ chức | Ngày công bố | Ghi chú kiểm chứng |
|---|---|---:|---|---|---|---|---|
| S-01 | Valuation | Prosus công bố mua Stack Overflow với giá 1,8 tỷ USD. | Trước | https://stackoverflow.blog/2021/06/02/prosus-acquires-stack-overflow/ | Stack Overflow Blog | 2021-06-02 | Nguồn chính thức từ Stack Overflow. |
| S-02 | Quy mô / reach | Stack Overflow cho biết public platform đã giúp developer và technologist hơn 50 tỷ lần từ 2008. | Trước | https://stackoverflow.blog/2021/06/02/prosus-acquires-stack-overflow/ | Stack Overflow Blog | 2021-06-02 | Dùng như chỉ báo quy mô lịch sử, không phải MAU. |
| S-03 | Mốc AI shock | ChatGPT được OpenAI giới thiệu công khai ngày 2022-11-30. | Sau | https://openai.com/index/chatgpt/ | OpenAI | 2022-11-30 | Nguồn chính thức. |
| S-04 | Đối thủ AI thay thế | GitHub Copilot mở bán chính thức, giá 10 USD/tháng hoặc 100 USD/năm. | Trước/sau | https://github.blog/changelog/2022-06-21-github-copilot-is-now-available-to-individual-developers/ | GitHub Blog | 2022-06-21 | Copilot là cú shock sớm hơn ChatGPT trong workflow code. |
| S-05 | Traffic | Traffic Stack Overflow giảm từ gần 279 triệu lượt tháng 11/2022 xuống 247 triệu lượt tháng 12/2022, giảm gần 12%. | Sau | https://techcabal.com/2023/01/31/stack-overflow-chat-gpt/ | TechCabal, dùng dữ liệu Similarweb | 2023-01-31 | Nguồn thứ cấp, số liệu từ Similarweb. |
| S-06 | Traffic + questions | Stack Overflow báo cáo 5,6 triệu visitor/ngày và 3,5 nghìn câu hỏi/ngày; tháng 6/2022 là 7,4 triệu visitor và 5,5 nghìn câu hỏi/ngày. | Sau | https://www.devclass.com/2023/05/15/stack-overflow-traffic-drops-as-developers-turn-to-ai-coding-assistants/ | DevClass | 2023-05-15 | Có nhắc traffic giảm trung bình 6%/tháng từ 2022 và giảm 13,9% YoY tháng 3/2023 theo Similarweb. |
| S-07 | User base / survey | Developer Survey 2023 có hơn 90.000 developer trả lời; 66,15% nói họ ghé developer communities như Stack Overflow để học/lên trình. | Sau | https://survey.stackoverflow.co/2023 | Stack Overflow Developer Survey | 2023 | Cho thấy Stack Overflow vẫn có vai trò học tập, không biến mất. |
| S-08 | Doanh thu / ARR | FY23: Stack Overflow revenue 94 triệu USD; hơn 950 paying teams; ARR Teams 55 triệu USD, tăng 31% YoY; thêm trung bình 200.000 registration/tháng. | Sau | https://prosus-ir.com/results/2023/Prosus-annual-results-2023/commentary.php | Prosus FY2023 results | 2023-06-26 | Nguồn chủ sở hữu Prosus. |
| S-09 | Doanh thu / GenAI impact | FY24: Stack Overflow revenue tăng 4% lên 98 triệu USD; Prosus nói GenAI adoption ảnh hưởng hành vi người dùng; trading loss giảm 28 triệu USD xuống 57 triệu USD. | Sau | https://live.euronext.com/sites/default/files/company_press_releases/attachments/2024/06/24/Connect_2-prosus-financial-results-fy24-booklet.pdf | Prosus FY2024 summary | 2024-06-24 | Cho thấy có growth nhưng yếu và phải cắt chi phí. |
| S-10 | Product response | OverflowAI tận dụng hơn 58 triệu câu hỏi/câu trả lời, có semantic search, Teams search, Slack integration, VS Code extension. | Sau | https://stackoverflow.blog/2023/07/27/announcing-overflowai/ | Stack Overflow Blog | 2023-07-27 | Phản ứng sản phẩm trực tiếp với AI. |
| S-11 | Layoffs | Stack Overflow giảm khoảng 28% headcount. | Sau | https://stackoverflow.blog/2023/10/16/stack-overflow-company-announcement-october-2023/ | Stack Overflow Blog | 2023-10-16 | Nguồn chính thức, lý do công bố là profitability và macro pressure. |
| S-12 | Policy response | Stack Overflow tạm cấm câu trả lời tạo bởi ChatGPT vì tỷ lệ đúng thấp và dễ làm quá tải kiểm duyệt. | Sau | https://www.theregister.com/2022/12/05/stack_overflow_bans_chatgpt/ | The Register | 2022-12-05 | Nguồn báo dẫn chính sách Stack Overflow. |
| S-13 | Data/API response | Stack Overflow và OpenAI công bố API partnership để OpenAI dùng dữ liệu kỹ thuật đã kiểm chứng. | Sau | https://stackoverflow.co/company/press/archive/openai-partnership | Stack Overflow Press Release | 2024-05-06 | Nguồn chính thức, link có lúc khó mở nhưng được index. |
| S-14 | OpenAI partnership | OpenAI xác nhận hợp tác với Stack Overflow qua OverflowAPI; các tích hợp đầu tiên dự kiến trong nửa đầu 2024. | Sau | https://openai.com/es-419/index/api-partnership-with-stack-overflow/ | OpenAI | 2024-05-06 | Nguồn OpenAI bản tiếng Tây Ban Nha, nội dung là partnership chính thức. |
| S-15 | AI adoption / replacement | Prosus FY24 ghi rõ OverflowAPI cho phép AI/LLM providers tận dụng public data asset của Stack Overflow vào AI capabilities. | Sau | https://live.euronext.com/sites/default/files/company_press_releases/attachments/2024/06/24/Connect_2-prosus-financial-results-fy24-booklet.pdf | Prosus FY2024 summary | 2024-06-24 | Đây là bằng chứng chuyển moat sang data licensing. |

## 5. Mốc big tech AI ra tính năng tương tự

- Tên sản phẩm/tính năng: ChatGPT; GitHub Copilot.
- Công ty big tech: OpenAI, GitHub/Microsoft.
- Ngày ra mắt:
  - GitHub Copilot GA: 2022-06-21.
  - ChatGPT public research release: 2022-11-30.
- Tính năng nào trùng với case:
  - Trả lời câu hỏi lập trình bằng ngôn ngữ tự nhiên.
  - Gợi ý/sửa code theo context.
  - Giải thích lỗi, API, syntax mà không cần đọc nhiều thread.
  - Tích hợp ngay trong IDE hoặc chat, gần hơn với workflow thật của developer.
- Nguồn: S-03, S-04.

## 6. Phản ứng của case sau AI shock

- Sản phẩm AI mới: OverflowAI, công bố 2023-07-27, gồm semantic/conversational search, Teams search, enterprise knowledge ingestion, Slack integration, VS Code extension.
- Thay đổi mô hình kinh doanh: đẩy mạnh Stack Overflow for Teams, OverflowAPI, Stack Data Licensing, partnership với Google Cloud/OpenAI.
- Sa thải / tái cấu trúc: giảm khoảng 28% nhân sự tháng 10/2023, tập trung vào profitability và product innovation.
- M&A / gọi vốn / pivot: không có M&A mới nổi bật trong giai đoạn này; thay đổi chính là pivot từ traffic/Q&A sang AI-assisted knowledge và data licensing.
- Nguồn: S-09, S-10, S-11, S-13, S-14, S-15.

## 7. Đối thủ AI thay thế

| Đối thủ | Sản phẩm / tính năng AI | Vì sao thay thế được case? | Nguồn |
|---|---|---|---|
| OpenAI | ChatGPT | Trả lời câu hỏi code bằng hội thoại, cho phép hỏi tiếp, dán lỗi cụ thể, yêu cầu sửa và giải thích. | S-03, S-05, S-12 |
| GitHub/Microsoft | GitHub Copilot | Gợi ý code ngay trong IDE, giảm nhu cầu rời editor để search Stack Overflow. | S-04, S-06 |
| Google Cloud / Gemini ecosystem | AI coding/search integrations | Stack Overflow phải hợp tác API với Google Cloud, cho thấy các nền tảng AI lớn đang đi vào lớp developer workflow. | S-09, S-15 |

## 8. Ghi chú kiểm chứng nguồn

- URL đã mở và nội dung khớp: Stack Overflow Blog 2021 acquisition, OpenAI ChatGPT launch, GitHub Copilot GA, TechCabal/DevClass traffic, Prosus FY23/FY24, OverflowAI announcement, Stack Overflow layoff announcement.
- URL chưa kiểm chứng trực tiếp được hoàn toàn: Stack Overflow press release OpenAI partnership có lúc trả 404 khi mở trực tiếp, nhưng search index vẫn có nội dung; tôi đối chiếu thêm bằng OpenAI official page và TechCrunch.
- Số liệu mâu thuẫn giữa các nguồn: traffic Stack Overflow có nhiều cách đo. Tôi dùng Similarweb/DevClass như chỉ báo xu hướng, không coi là số liệu nội bộ tuyệt đối.
- Số liệu không có nguồn công khai: số paid users cá nhân của Stack Overflow public site không được công bố rõ; chỉ có paying teams/ARR/revenue ở báo cáo Prosus.
