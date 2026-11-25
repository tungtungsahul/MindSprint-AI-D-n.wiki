# Yêu cầu chức năng của MindSprint AI

Bản rà soát **2.0**, ngày **26/11/2026** (giờ Việt Nam), áp dụng cho ứng dụng ASP.NET Core MVC .NET 10, Razor Views, SQL Server và ASP.NET Core Identity đã gộp vào `main`. [PR #130](https://github.com/tungtungsahul/MindSprint-AI-D-n/pull/130) · [Mã nguồn `be7352f`](https://github.com/tungtungsahul/MindSprint-AI-D-n/tree/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad)

## 1. Mục tiêu và tác nhân

MindSprint AI hỗ trợ tự học, ôn thẻ và quiz, học theo lớp, theo dõi tiến độ và dùng Sổ tay AI. Các tiêu chí ở đây mô tả hành vi cần kiểm tra khi sử dụng bản MVC. Chất lượng và vận hành được đánh giá theo [yêu cầu phi chức năng](https://github.com/tungtungsahul/MindSprint-AI-D-n/wiki/Yeu-cau-phi-chuc-nang).

| Tác nhân | Phạm vi sử dụng |
| --- | --- |
| Khách | Xem nội dung công khai, đăng ký, đăng nhập hoặc tham gia bài theo chính sách cho khách |
| Học viên | Quản lý bộ học và tiến độ cá nhân, tham gia lớp, làm bài, dùng lịch học, Kanban và Sổ tay AI |
| Giảng viên | Tạo và quản lý lớp, giao bài, theo dõi kết quả và công bố điểm theo vai trò trong lớp |
| Quản trị viên | Quản lý tài khoản và vi phạm, tra nhật ký, thực hiện các thao tác quản trị lớp và dữ liệu mẫu |
| Nhà cung cấp bên ngoài | Google hoặc Microsoft cho đăng nhập khi đã cấu hình, Gemini cho tác vụ AI bằng key của người dùng, nguồn công khai cho nhập URL |

Các ca ghi dữ liệu cần đọc lại sau tải trang và thử với tài khoản khác khi có ràng buộc quyền. Tác vụ AI cần mạng, key hợp lệ và điều kiện của nhà cung cấp. Khi một đánh giá ôn thẻ đang chờ gửi, giao diện phải thể hiện trạng thái chờ.

## 2. Danh mục yêu cầu

| Mã | Yêu cầu | Nhóm |
| --- | --- | --- |
| [FR-01](#fr-01) | Đăng ký và xác nhận email | Tài khoản |
| [FR-02](#fr-02) | Đăng nhập, phiên thiết bị và đăng xuất | Tài khoản |
| [FR-03](#fr-03) | Đăng nhập và liên kết tài khoản ngoài | Tài khoản |
| [FR-04](#fr-04) | Tìm kiếm và lọc thư viện | Bộ học |
| [FR-05](#fr-05) | Tạo và quản lý bộ học, thẻ cá nhân | Bộ học |
| [FR-06](#fr-06) | Ôn thẻ theo lịch Leitner | Học tập |
| [FR-07](#fr-07) | Luyện tập trắc nghiệm, tự luận và ghép thẻ | Học tập |
| [FR-08](#fr-08) | Tạo thẻ và câu hỏi từ nội dung | Học tập |
| [FR-09](#fr-09) | Quản lý sổ tay | Sổ tay AI |
| [FR-10](#fr-10) | Quản lý nguồn tài liệu | Sổ tay AI |
| [FR-11](#fr-11) | Hỏi đáp theo nguồn và gợi ý câu hỏi | Sổ tay AI |
| [FR-12](#fr-12) | Tạo tài liệu ôn tập trong Studio | Sổ tay AI |
| [FR-13](#fr-13) | Lưu và quản lý ghi chú | Sổ tay AI |
| [FR-14](#fr-14) | Gia sư giải bài, kiểm tra bài làm và tự luyện | Gia sư AI |
| [FR-15](#fr-15) | Trợ giảng lập trình | Gia sư AI |
| [FR-16](#fr-16) | Nhập và đọc bằng giọng nói | Tương tác |
| [FR-17](#fr-17) | Quản lý công việc Kanban | Kế hoạch học |
| [FR-18](#fr-18) | Quản lý lịch học định kỳ và nhắc giờ | Kế hoạch học |
| [FR-19](#fr-19) | Theo dõi hoạt động và chuỗi ngày học | Tiến độ |
| [FR-20](#fr-20) | Phân tích điểm yếu và tạo bộ ôn | Tiến độ |
| [FR-21](#fr-21) | Ôn thẻ khi mất mạng và cài ứng dụng | Ngoại tuyến |
| [FR-22](#fr-22) | Gửi bù đánh giá thẻ sau khi có mạng | Ngoại tuyến |
| [FR-24](#fr-24) | Tạo lớp và quản lý thành viên | Lớp học |
| [FR-25](#fr-25) | Tạo và cấu hình bài giao | Lớp học |
| [FR-26](#fr-26) | Tham gia, làm và nộp bài | Lớp học |
| [FR-27](#fr-27) | Chấm điểm, báo cáo, làm lại và xếp hạng | Lớp học |
| [FR-28](#fr-28) | Hồ sơ và bảo mật tài khoản | Tài khoản |
| [FR-29](#fr-29) | Thông báo và lời mời | Thông báo |
| [FR-30](#fr-30) | Quản trị hệ thống và dữ liệu mẫu | Quản trị |
| [FR-31](#fr-31) | Soạn quiz, văn bản nguồn và nhập nội dung | Bộ học |

## 3. Đặc tả chức năng

<a id="fr-01"></a>

### FR-01 Đăng ký và xác nhận email

Khách có thể đăng ký bằng tên hiển thị, email và mật khẩu. Đăng nhập bằng mật khẩu yêu cầu email đã xác nhận. [AccountController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/AccountController.cs) · [Biểu mẫu đăng ký](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Views/Account/Register.cshtml)

- Thông tin hợp lệ tạo tài khoản và gửi thư xác nhận. Mở liên kết hợp lệ rồi đăng nhập bằng tài khoản vừa tạo.
- Thiếu trường, email sai hoặc đã dùng, mật khẩu sai quy tắc hoặc liên kết xác nhận hết hạn được xử lý bằng thông báo phù hợp. Phiên được cấp sau khi thông tin đăng nhập và trạng thái tài khoản hợp lệ.

<a id="fr-02"></a>

### FR-02 Đăng nhập, phiên thiết bị và đăng xuất

Hệ thống cấp cookie ASP.NET Core Identity và quản lý phiên theo thiết bị. Tài khoản có thể chọn chế độ Học viên hoặc Giảng viên. [LoginService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/LoginService.cs) · [DeviceSessionService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/DeviceSessionService.cs) · [AccountController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/AccountController.cs)

- Đăng nhập đúng mở chức năng của tài khoản. Đăng nhập sai, tài khoản bị khóa hoặc phiên bị thu hồi yêu cầu xử lý theo thông báo của hệ thống.
- Sau đăng xuất, mở trang cần đăng nhập yêu cầu xác thực lại. Việc chuyển chế độ hiển thị đúng trang chủ và quyền của người dùng trong từng lớp.

<a id="fr-03"></a>

### FR-03 Đăng nhập và liên kết tài khoản ngoài

Người học có thể dùng Google hoặc Microsoft khi máy chủ đã cấu hình nhà cung cấp tương ứng. Tài khoản đã xác nhận liên kết nhà cung cấp trong trang Tài khoản. [ExternalLoginService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/ExternalLoginService.cs) · [Hướng dẫn cấu hình Google](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/HUONG_DAN_DANG_NHAP_GOOGLE.md)

- Tài khoản ngoài hợp lệ mở đúng tài khoản đã liên kết hoặc tạo tài khoản mới theo quy tắc của nhà cung cấp.
- Email trùng tài khoản MindSprint đã xác nhận yêu cầu đăng nhập vào tài khoản đó rồi liên kết. Hủy đăng nhập hoặc xác thực ngoài thất bại hiển thị lỗi và cho phép thử lại.

<a id="fr-04"></a>

### FR-04 Tìm kiếm và lọc thư viện

Thư viện hiển thị các bộ học người dùng được phép xem. Từ vựng hệ thống được tra theo danh mục và chủ đề. [StudySetsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/StudySetsController.cs) · [VocabController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/VocabController.cs)

- Tìm theo tên hoặc lọc theo danh mục trả đúng bộ học hay chủ đề. Khi danh sách rỗng, giao diện hiển thị trạng thái phù hợp.
- Trang bộ học hiển thị riêng quiz, thẻ ghi nhớ và văn bản nguồn cùng thao tác tương ứng với quyền hiện tại.

<a id="fr-05"></a>

### FR-05 Tạo và quản lý bộ học, thẻ cá nhân

Chủ sở hữu có thể tạo bộ học theo tên và danh mục, thêm thẻ lẻ hoặc dán nhiều thẻ, sửa mặt trước, mặt sau, ví dụ và xóa thẻ. [StudySetsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/StudySetsController.cs) · [FlashcardService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/FlashcardService.cs) · [VocabLibraryService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/VocabLibraryService.cs)

- Tạo, sửa và xóa có hiệu lực với đúng bộ học khi đọc lại. Biểu mẫu từ chối mặt thẻ bắt buộc bị bỏ trống.
- Thử thao tác bằng tài khoản khác với cùng mã thẻ để xác nhận quyền sở hữu được kiểm tra. Từ vựng hệ thống có thể được lưu thành nội dung tự học qua luồng hỗ trợ.

<a id="fr-06"></a>

### FR-06 Ôn thẻ theo lịch Leitner

Người học lật thẻ và chọn Đã nhớ hoặc Chưa nhớ. Chế độ ôn ngắt quãng dùng hộp Leitner và ngày địa phương UTC+7. [Leitner](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/Leitner.cs) · [FlashcardService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/FlashcardService.cs)

- Bộ lọc đến hạn đưa thẻ mới và thẻ đã tới ngày ôn vào phiên. Đánh giá thẻ đến hạn cập nhật hộp và ngày ôn tiếp theo theo quy tắc Leitner.
- Thẻ Chưa nhớ trong lượt đến hạn quay về hộp đầu. Ôn sớm vào thẻ chưa đến hạn giữ lịch đang có. Đọc lại tiến độ đúng bộ học và người học.

<a id="fr-07"></a>

### FR-07 Luyện tập trắc nghiệm, tự luận và ghép thẻ

Người học có thể luyện từ vựng theo chủ đề bằng Trắc nghiệm & Tự luận hoặc Game ghép thẻ. [VocabController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/VocabController.cs) · [Các chế độ luyện tập](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Views/Shared/_PracticeTabs.cshtml)

- Chủ đề hợp lệ cung cấp câu hỏi hoặc cặp ghép đúng tập dữ liệu. Khi chủ đề thiếu dữ liệu, giao diện hướng dẫn chọn nội dung phù hợp.
- Người học nhận phản hồi sau khi trả lời và xem kết quả của lượt luyện. Các bài do lớp giao theo FR-25 và FR-26.

<a id="fr-08"></a>

### FR-08 Tạo thẻ và câu hỏi từ nội dung

Người học đưa văn bản hoặc tệp được hỗ trợ vào luồng tạo thẻ hoặc câu hỏi. Hệ thống trình bày bản xem trước để người học xác nhận lưu. [ImportController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/ImportController.cs) · [AiGenerateService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AiGenerateService.cs) · [Kiểm thử tạo câu hỏi](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/AiTaoCauHoiTests.cs)

- Văn bản có nội dung và đầu ra đúng cấu trúc tạo bản xem trước. Sau xác nhận, mục hợp lệ xuất hiện trong bộ học hoặc quiz được chọn.
- Tệp rỗng, sai định dạng hoặc vượt giới hạn nhận thông báo. Khi tạo thẻ bằng quy tắc dự phòng do thiếu key hoặc Gemini lỗi, giao diện nêu cách thẻ đã được tạo.

<a id="fr-09"></a>

### FR-09 Quản lý sổ tay

Người học đã đăng nhập có thể tạo, mở và xóa sổ tay cá nhân. [NotebooksController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/NotebooksController.cs) · [NotebookService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookService.cs) · [Kiểm thử Sổ tay AI](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/SoTayAiTests.cs)

- Mở sổ tay tải đúng nguồn và ghi chú của sổ đó. Xóa sổ tay loại sổ cùng nguồn và ghi chú khỏi dữ liệu truy cập được.
- Tài khoản khác dùng cùng mã sổ tay bị từ chối truy cập. Chuyển sổ tay hiển thị đúng dữ liệu của sổ mới.

<a id="fr-10"></a>

### FR-10 Quản lý nguồn tài liệu

Sổ tay nhận văn bản dán, URL công khai và tệp hỗ trợ. Chức năng đọc ảnh PNG, JPG và WebP dùng Gemini để trích văn bản làm nguồn. [NotebookService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookService.cs) · [AiGenerateService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AiGenerateService.cs) · [NotebookUrlReader](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookUrlReader.cs)

- Thêm nguồn hợp lệ hiển thị nội dung trong đúng sổ tay sau khi tải lại. PDF có lớp chữ, DOCX, PPTX, XLSX và tệp chữ được đọc theo luồng hỗ trợ. PDF scan cần ảnh hoặc văn bản đã trích.
- Vượt giới hạn số nguồn, tệp rỗng, URL bị chặn hoặc tệp lỗi có thông báo. Nguồn đã xóa được loại khỏi các yêu cầu AI tiếp theo.

<a id="fr-11"></a>

### FR-11 Hỏi đáp theo nguồn và gợi ý câu hỏi

Với sổ tay có nguồn và key Gemini hợp lệ, người học có thể hỏi đáp, chọn câu hỏi gợi ý và xem trích dẫn từ tài liệu. [NotebookService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookService.cs) · [SourceGrounding](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/SourceGrounding.cs) · [notebook.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/notebook.js) · [AiController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/AiController.cs)

- Câu trả lời có căn cứ kèm đoạn trích đối chiếu được. Khi nguồn thiếu căn cứ, ứng dụng báo thiếu thông tin. Câu hỏi rỗng hoặc vượt giới hạn được báo lỗi.
- Lịch sử hiển thị trên trình duyệt theo tài khoản và sổ tay. Trợ lý AI trong bộ học áp dụng quyền xem nguồn và quy tắc của bài giao.

<a id="fr-12"></a>

### FR-12 Tạo tài liệu ôn tập trong Studio

Studio hỗ trợ tóm tắt, hướng dẫn ôn tập, FAQ, dòng thời gian, sơ đồ tư duy, flashcard, trắc nghiệm và bản tổng quan để nghe. [NotebookAiService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookAiService.cs) · [notebook.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/notebook.js) · [Kiểm thử Studio và Gia sư](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/SoTayStudioGiaSuTests.cs)

- Chọn loại nội dung và nhập trọng tâm tùy chọn. Kết quả hợp lệ hiển thị đúng loại, đầu ra lỗi được báo rõ.
- Có thể thử lật thẻ hoặc làm quiz trực tiếp và lưu nội dung phù hợp thành bộ học. Bản tổng quan hỗ trợ nghe và dừng nếu trình duyệt có giọng đọc.

<a id="fr-13"></a>

### FR-13 Lưu và quản lý ghi chú

Người học có thể lưu ghi chú văn bản hoặc lưu kết quả phù hợp từ Sổ tay AI vào ghi chú. [NotebookService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookService.cs) · [Kiểm thử Sổ tay AI](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/SoTayAiTests.cs)

- Ghi chú hợp lệ còn sau tải lại và giữ xuống dòng, thụt dòng của nội dung. Ghi chú trống hoặc quá 20.000 ký tự được báo lỗi.
- Xóa ghi chú loại đúng mục được chọn. Các nguồn và ghi chú còn lại vẫn truy cập được trong cùng sổ.

<a id="fr-14"></a>

### FR-14 Gia sư giải bài, kiểm tra bài làm và tự luyện

Gia sư nhận đề người học nhập và văn bản nguồn đã thêm, hỗ trợ Giải bài, Kiểm tra bài làm và Tự luyện theo kiểu Từng bước hoặc Ngắn gọn. [NotebookAiService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookAiService.cs) · [Kiểm thử Gia sư](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/SoTayStudioGiaSuTests.cs)

- Chế độ kiểm tra yêu cầu bài làm. Khi thiếu dữ kiện, người học nhận yêu cầu bổ sung hoặc báo lỗi tương ứng.
- Tự luyện hỗ trợ gợi ý theo mức 1–3. Chất lượng hướng dẫn, việc tránh đưa lời giải quá sớm và khả năng đối chiếu nguồn được nghiệm thu theo NFR-14.

<a id="fr-15"></a>

### FR-15 Trợ giảng lập trình

Chế độ Lập trình nhận mô tả bài, ngôn ngữ và mã người học dán. Kết quả trình bày chẩn đoán và gợi ý sửa dưới dạng văn bản. [NotebookAiService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookAiService.cs) · [Lời nhắc cho Gia sư](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Prompts/NotebookPrompts.cs) · [notebook.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/notebook.js)

- Với đầu vào hợp lệ, đọc được các điểm cần kiểm tra, lời giải thích và gợi ý chạy thử. Người học có thể lưu phân tích thành ghi chú.
- Người học tự thực thi và xác nhận chương trình trong môi trường của mình. Kết quả từ Gia sư được xem như đề xuất để đối chiếu.

<a id="fr-16"></a>

### FR-16 Nhập và đọc bằng giọng nói

Sổ tay cho nhập câu hỏi bằng giọng nói và nghe câu trả lời khi trình duyệt hỗ trợ. Nhận giọng nói cần quyền micro. [notebook.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/notebook.js)

- Văn bản nhận diện xuất hiện trong ô nhập để người học sửa và chủ động gửi.
- Người học có thể nghe hoặc dừng. Khi thiếu quyền hoặc trình duyệt thiếu hỗ trợ, ô nhập và nội dung dạng chữ vẫn sử dụng được.

<a id="fr-17"></a>

### FR-17 Quản lý công việc Kanban

Người học có thể tạo, sửa, xóa, tìm và lọc công việc theo ưu tiên, rồi chuyển hoặc sắp xếp việc giữa Chưa bắt đầu, Đang làm và Hoàn thành. [KanbanService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/KanbanService.cs) · [Kiểm thử Kanban](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/KanbanTests.cs)

- Tiêu đề từ 1 đến 200 ký tự và mô tả tối đa 5.000 ký tự theo quy tắc lưu. Việc hợp lệ xuất hiện với thông tin đã nhập.
- Vị trí và trạng thái sau khi di chuyển còn đúng khi tải lại. Lỗi ghi được phản hồi, quyền cập nhật được kiểm tra theo chủ công việc.

<a id="fr-18"></a>

### FR-18 Quản lý lịch học định kỳ và nhắc giờ

Người học có thể tạo, sửa và xóa lịch theo ngày trong tuần, giờ bắt đầu, giờ kết thúc và chủ đề. Ứng dụng hỗ trợ nhắc lịch và gợi ý học bù. [ScheduleController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/ScheduleController.cs) · [StudyPlanService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/StudyPlanService.cs) · [Kiểm thử lịch học](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/LichHocTests.cs)

- Xếp lịch hợp lệ rồi tải lại lưới tuần. Nhập giờ kết thúc trước hoặc trùng giờ bắt đầu để kiểm tra thông báo.
- Khi trình duyệt cho phép nhắc giờ, thử ca đến giờ học và ca lỡ giờ. Cài đặt cho phép chọn kiểu thông báo hoặc âm thanh được hỗ trợ.

<a id="fr-19"></a>

### FR-19 Theo dõi hoạt động và chuỗi ngày học

Trang chủ và Tổng quan hiển thị hoạt động học theo dữ liệu đã ghi nhận, gồm lượt ôn thẻ, câu đã trả lời và chuỗi ngày học. [StudyPlanService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/StudyPlanService.cs) · [OverviewService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/OverviewService.cs) · [HomeController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/HomeController.cs)

- Ôn thẻ hoặc trả lời quiz làm phát sinh ngày học theo UTC+7. Hôm nay chưa học vẫn tính chuỗi từ hôm qua. Chuỗi đứt khi bỏ trọn một ngày.
- Mục tiêu hôm nay phản ánh hoạt động ôn thẻ, trả lời quiz và ghi chú đã ghi nhận. Tải lại trang hiển thị đúng hoạt động của tài khoản.

<a id="fr-20"></a>

### FR-20 Phân tích điểm yếu và tạo bộ ôn

Trang Điểm yếu phân tích lượt ôn thẻ và đáp án đầu tiên của quiz theo dữ liệu người học được phép xem. [WeakAreaService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/WeakAreaService.cs) · [Kiểm thử Điểm yếu](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/DiemYeuTests.cs)

- Bộ thẻ hoặc bài quiz có ít nhất 3 mẫu hợp lệ và độ chính xác dưới 70% xuất hiện theo mức độ yếu. Bài kiểm tra chỉ góp dữ liệu sau khi đáp án được phép xem.
- Tạo bộ ôn lấy thẻ đang Chưa nhớ hoặc câu đã trả lời sai, sau đó mở được bộ đã lưu trong Thư viện.

<a id="fr-21"></a>

### FR-21 Ôn thẻ khi mất mạng và cài ứng dụng

Người học có thể tiếp tục ôn thẻ trên trang đã mở khi mất mạng. Bài ôn tập lớp giao áp dụng tùy chọn cho ôn thẻ ngoại tuyến của giảng viên. [Ôn thẻ](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Views/Flashcards/Study.cshtml) · [Service worker](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/sw.js) · [Kiểm thử chính sách ôn ngoại tuyến](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/OnTheKhiMatMangTests.cs)

- Tắt mạng giữa phiên tự ôn để kiểm tra lật thẻ, ghi đánh giá tạm và trạng thái chờ gửi. Trong bài giao theo cấu hình mặc định, hệ thống yêu cầu lưu được đánh giá rồi mới chuyển thẻ.
- Mở một trang mới khi mất mạng hiển thị trang báo ngoại tuyến. Trên trình duyệt hỗ trợ, Cài đặt có hướng dẫn hoặc nút cài ứng dụng.

<a id="fr-22"></a>

### FR-22 Gửi bù đánh giá thẻ sau khi có mạng

Trình duyệt giữ hàng đợi đánh giá theo tài khoản và gửi lại theo thứ tự khi mạng và phiên tương ứng sẵn sàng. [offline-cards.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/offline-cards.js) · [FlashcardService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/FlashcardService.cs)

- Đánh giá được xác nhận sẽ rời hàng đợi. Lỗi mạng tạm thời giữ đánh giá để thử tiếp, máy chủ từ chối dứt điểm thì giao diện báo đánh giá bị từ chối.
- Đổi sang tài khoản khác để kiểm tra gửi bù đúng người. Máy chủ kiểm tra lại quyền và hạn bài lúc nhận. Ca mất phản hồi sau khi đã lưu cần theo dõi nguy cơ gửi lặp.

<a id="fr-24"></a>

### FR-24 Tạo lớp và quản lý thành viên

Giảng viên có thể tạo lớp, cấp mã và QR vào lớp, chọn tham gia ngay hoặc chờ duyệt, quản lý học viên và mời giảng viên phụ. [ClassroomsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/ClassroomsController.cs) · [ClassroomService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/ClassroomService.cs) · [ClassTransfersController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/ClassTransfersController.cs)

- Mã hợp lệ dẫn người học vào đúng lớp hoặc trạng thái chờ duyệt. Mã sai hoặc hết hiệu lực có thông báo phù hợp.
- Thử các vai trò học viên, giảng viên chính và giảng viên phụ khi duyệt, quản lý thành viên và gửi hoặc nhận đề nghị chuyển lớp. Thao tác có hiệu lực theo quyền của từng lớp.

<a id="fr-25"></a>

### FR-25 Tạo và cấu hình bài giao

Giảng viên có quyền có thể giao bài ôn tập hoặc kiểm tra. Nội dung hỗ trợ quiz, thẻ, bài kết hợp và bài làm theo đề tài liệu theo chế độ tương ứng. [AssignmentsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/AssignmentsController.cs) · [AssignmentService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AssignmentService.cs) · [PapersController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/PapersController.cs)

- Bài ôn tập nhận hạn nộp, số lượt và phần bắt buộc theo hình thức. Bài kiểm tra nhận thời điểm mở hoặc mở trực tiếp và thời lượng làm.
- Kiểm tra bộ học, quiz, tệp đề và quyền với lớp trước khi giao. Bài hợp lệ xuất hiện ở đúng lớp với thời gian và trạng thái đã cấu hình.

<a id="fr-26"></a>

### FR-26 Tham gia, làm và nộp bài

Học viên mở bài được giao hoặc tham gia bằng mã hợp lệ. Bài có cấu hình cho khách áp dụng điều kiện vào bài tương ứng. [LearnController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/LearnController.cs) · [AttemptService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AttemptService.cs) · [PaperTestService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/PaperTestService.cs) · [Kiểm thử lượt làm](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/Tang3AttemptTests.cs)

- Hệ thống kiểm tra quyền, thời gian và số lượt khi bắt đầu hoặc tiếp tục. Người học có thể trả lời quiz, ôn thẻ hoặc lưu nội dung và đính kèm bài làm theo đề.
- Nộp hoặc hết giờ đưa lượt vào trạng thái kết thúc theo quy tắc của bài. Với kiểm tra có khóa thiết bị hoặc giám sát màn hình, kiểm tra ca đồng ý, đổi thiết bị và tự nộp theo cấu hình.

<a id="fr-27"></a>

### FR-27 Chấm điểm, báo cáo, làm lại và xếp hạng

Hệ thống chấm các câu có đáp án theo quy tắc của bài. Giảng viên chấm và nhận xét bài theo đề, theo dõi điểm và quyết định công bố. [AssignmentService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AssignmentService.cs) · [AssignmentReports](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AssignmentReports.cs) · [RankingService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/RankingService.cs) · [RetakeService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/RetakeService.cs)

- Giảng viên xem kết quả đúng lớp và đúng học viên. Học viên xem điểm và đáp án theo trạng thái công bố, cùng xếp hạng khi tính năng được bật.
- Yêu cầu làm lại và quyết định của giảng viên cập nhật đúng lượt và kết quả. Kiểm tra bảng điểm và xếp hạng sau khi công bố.

<a id="fr-28"></a>

### FR-28 Hồ sơ và bảo mật tài khoản

Người dùng quản lý tên hiển thị, ảnh đại diện, mật khẩu và các phương thức bảo vệ trong Tài khoản. [ProfileService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/ProfileService.cs) · [DeviceSessionService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/DeviceSessionService.cs) · [Kiểm thử hồ sơ cá nhân](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/HoSoCaNhanTests.cs)

- Tên hợp lệ dài tối đa 100 ký tự. Đổi tên lần nữa trước 7 ngày được thông báo thời điểm thử lại. Tên đã lưu xuất hiện trong lớp và bảng điểm.
- Đổi mật khẩu yêu cầu mật khẩu hiện tại và xác nhận mật khẩu mới. Phiên đang dùng tiếp tục hoạt động, các phiên khác bị thu hồi và người dùng nhận thư báo.
- Kiểm tra đăng ký passkey, xác thực hai bước và thu hồi phiên thiết bị theo phương thức tài khoản đang dùng.

<a id="fr-29"></a>

### FR-29 Thông báo và lời mời

Người dùng nhận thông báo và lời mời liên quan đến tài khoản hoặc lớp học, có thể mở mục liên quan và đánh dấu đã đọc. [NotificationsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/NotificationsController.cs) · [NotificationService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotificationService.cs) · [InvitationService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/InvitationService.cs)

- Sự kiện thử nghiệm tạo thông báo cho đúng người nhận. Mở hoặc đánh dấu đã đọc cập nhật số chưa đọc sau tải lại.
- Đồng ý hoặc từ chối lời mời hợp lệ thay đổi đúng trạng thái lời mời và quyền của người dùng. Thông báo trực tiếp cần phiên hợp lệ.

<a id="fr-30"></a>

### FR-30 Quản trị hệ thống và dữ liệu mẫu

Quản trị viên xử lý tài khoản, báo cáo vi phạm, yêu cầu bỏ ẩn, chuyển lớp và tra nhật ký hoạt động. [AdminController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/AdminController.cs) · [ErrorPage](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/ErrorPage.cs) · [Kiểm thử tạo và xóa dữ liệu mẫu](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/DuLieuMauLopTests.cs)

- Tài khoản thường bị từ chối vào trang quản trị và thấy trang 403 phù hợp. Thao tác quản trị hợp lệ cập nhật trạng thái và xuất hiện trong nhật ký khi có quy định ghi.
- Tạo dữ liệu mẫu lớp học từ Quản trị tạo 36 học viên, 2 giảng viên mẫu và 4 lớp. Xóa dữ liệu mẫu loại đúng dữ liệu mẫu, đối chiếu lại bằng tài khoản kiểm thử.

<a id="fr-31"></a>

### FR-31 Soạn quiz, văn bản nguồn và nhập nội dung

Chủ bộ học có thể soạn quiz và thêm văn bản nguồn. Nhập mẫu Excel đi qua trang xem trước và kiểm tra dữ liệu trước khi ghi. [StudyLibraryService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/StudyLibraryService.cs) · [ImportController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/ImportController.cs) · [SourceTextsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Controllers/SourceTextsController.cs)

- Sửa câu hỏi và đáp án rồi tải lại quiz để kiểm tra. Đánh dấu sẵn sàng chỉ thành công khi quiz thỏa các quy tắc nội dung áp dụng.
- Tệp Excel hợp lệ hiển thị dữ liệu xem trước. Dòng sai được chỉ rõ để xử lý trước khi lưu. Văn bản nguồn được gắn vào đúng bộ học.

## 4. Truy vết và nghiệm thu

FR-23 dành cho kế hoạch học bằng AI trong đặc tả lịch sử. Lịch học và Kanban trong bản MVC áp dụng FR-17 và FR-18. [Đặc tả trước khi chuyển sang MVC](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/9c86527291ae1e2ddf538fac804a371ba09e8a86/docs/requirements/software-requirements.md)

| Nhóm | Kịch bản kiểm chứng | NFR liên quan |
| --- | --- | --- |
| FR-01–03, FR-28 | Đăng ký, xác nhận, đăng nhập, liên kết Google/Microsoft, đổi tên/mật khẩu, thử lại trên phiên thiết bị khác | NFR-03, NFR-05, NFR-07 |
| FR-04–08, FR-31 | Tạo bộ học, nhập, soạn thẻ/quiz, lọc và ôn, thử đầu vào AI hợp lệ và lỗi | NFR-01, NFR-04, NFR-06, NFR-14 |
| FR-09–16 | Thêm hoặc xóa nguồn, hỏi đáp, Studio, Gia sư, ghi chú và giọng nói | NFR-03, NFR-04, NFR-06, NFR-10, NFR-14 |
| FR-17–22 | Chuyển việc, sửa lịch, kiểm tra ngày học UTC+7, tạo bộ ôn và gửi bù sau khi mất mạng | NFR-03, NFR-07, NFR-10, NFR-11 |
| FR-24–27, FR-29–30 | Tạo lớp, vào lớp bằng mã, giao và nộp bài, chấm/công bố điểm, thông báo, kiểm tra quyền quản trị | NFR-02, NFR-03, NFR-07, NFR-08, NFR-13 |

Ghi mỗi ca theo mã `TC-FR-xx-yy` cùng commit, môi trường, dữ liệu thử, kết quả quan sát và bằng chứng. Ghi rõ dùng dịch vụ ngoài thật hay giả lập cho Google, Microsoft, Gemini và giọng nói. CI của `be7352f` đã chạy thành công job xUnit với SQL Server tạm và job dựng ảnh Docker. Các ca nghiệm thu thiết bị và dịch vụ ngoài cần ghi kết quả theo môi trường đã thử. [CI của `main`](https://github.com/tungtungsahul/MindSprint-AI-D-n/actions/runs/45703769120)

Tài liệu đi kèm gồm hướng dẫn chạy, kiến trúc và kịch bản demo. [README](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/README.md) · [Kiến trúc MVC](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/cnpm/TAI_LIEU_KIEN_TRUC_MOI.md) · [Kịch bản demo](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/KICH_BAN_DEMO.md)
