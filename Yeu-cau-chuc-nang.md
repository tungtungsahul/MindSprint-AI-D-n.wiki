# Yêu cầu chức năng — MindSprintAI

Ngày lập: **19/10/2026** (Asia/Saigon). Phiên bản tài liệu: **1.0**. Mốc mã nguồn đối chiếu: checkout `1a9fecb`.

## 1. Mục tiêu và phạm vi

MindSprintAI hỗ trợ người học quản lý tài liệu, ôn tập bằng flashcard và trắc nghiệm, hỏi đáp với AI, tổ chức công việc và theo dõi tiến độ. Tài liệu này tập hợp riêng các yêu cầu về **những việc hệ thống phải thực hiện**, dựa trên README, báo cáo dự án, hướng dẫn tính năng và mã nguồn hiện có.

Phạm vi là giao diện HTML/CSS/JavaScript chính và API ASP.NET Core/PostgreSQL. Bản FastAPI/SQLite chạy độc lập không thuộc phạm vi này. Các chức năng AI cần kết nối mạng và dịch vụ AI được cấu hình; đăng nhập Google và giọng nói có điều kiện riêng nêu dưới đây.

**Trạng thái:** bản tổng hợp yêu cầu để rà soát và nghiệm thu, chưa phải xác nhận tất cả tiêu chí đã đạt. Liên kết mã nguồn cho biết nơi đối chiếu, không thay thế bằng chứng kiểm thử. Tiêu chí về hiệu năng, bảo mật, chịu tải và chất lượng AI được quy định trong [yêu cầu phi chức năng](https://github.com/tungtungsahul/MindSprint-AI-D-n/wiki/Yeu-cau-phi-chuc-nang).

## 2. Tác nhân và quy ước

| Tác nhân | Vai trò |
| --- | --- |
| Khách/người học cục bộ | Sử dụng dữ liệu học đã có trên thiết bị; đăng ký hoặc đăng nhập để dùng dữ liệu tài khoản |
| Người học đã đăng nhập | Quản lý dữ liệu cá nhân trên server, dùng sổ tay/Gia sư AI và các chức năng học tập |
| Google Identity | Cung cấp thông tin xác thực cho luồng đăng nhập Google |
| Dịch vụ AI | Sinh câu trả lời, nội dung ôn tập và phản hồi Gia sư |
| Nguồn URL công khai | Cung cấp nội dung được nhập vào sổ tay theo yêu cầu của người học |

- Mã `FR-01`…`FR-22` là định danh ổn định để liên kết test case, lỗi và thay đổi.
- “Dữ liệu cá nhân” là dữ liệu của tài khoản đang hoạt động; chế độ cục bộ chỉ lưu trên thiết bị đang dùng.
- Mỗi mục nêu điều kiện, hành vi và tiêu chí nghiệm thu. Các bước ghi dữ liệu server phải được kiểm tra lại sau tải trang hoặc đăng nhập lại.
- Luồng lỗi phải báo được nguyên nhân hoặc hướng xử lý; không báo lưu thành công khi server chưa xác nhận. Thao tác được hỗ trợ ngoại tuyến phải được phân biệt với thao tác đã đồng bộ.

## 3. Danh mục yêu cầu

| ID | Chức năng | Nhóm |
| --- | --- | --- |
| [FR-01](#fr-01) | Đăng ký tài khoản | Tài khoản |
| [FR-02](#fr-02) | Đăng nhập, duy trì phiên và đăng xuất | Tài khoản |
| [FR-03](#fr-03) | Đăng nhập và liên kết Google | Tài khoản |
| [FR-04](#fr-04) | Xem và lọc thư viện thẻ | Flashcard |
| [FR-05](#fr-05) | Tạo, sửa và xóa thẻ cá nhân | Flashcard |
| [FR-06](#fr-06) | Ôn tập theo lịch SRS | Học tập |
| [FR-07](#fr-07) | Luyện tập trắc nghiệm và nhập đáp án | Học tập |
| [FR-08](#fr-08) | Tạo nội dung học bằng AI từ văn bản/tệp | Học tập |
| [FR-09](#fr-09) | Quản lý sổ tay | Sổ tay AI |
| [FR-10](#fr-10) | Quản lý nguồn tài liệu | Sổ tay AI |
| [FR-11](#fr-11) | Hỏi đáp theo nguồn và gợi ý câu hỏi | Sổ tay AI |
| [FR-12](#fr-12) | Tạo tài liệu ôn tập trong Studio | Sổ tay AI |
| [FR-13](#fr-13) | Lưu và quản lý ghi chú | Sổ tay AI |
| [FR-14](#fr-14) | Gia sư giải bài, kiểm tra và gợi ý | Gia sư AI |
| [FR-15](#fr-15) | Trợ giảng lập trình | Gia sư AI |
| [FR-16](#fr-16) | Nhập câu hỏi và đọc trả lời bằng giọng nói | Tương tác |
| [FR-17](#fr-17) | Quản lý công việc Kanban | Kế hoạch học |
| [FR-18](#fr-18) | Quản lý lịch học định kỳ | Kế hoạch học |
| [FR-19](#fr-19) | Thống kê hoạt động và chuỗi ngày học | Theo dõi tiến độ |
| [FR-20](#fr-20) | Phân tích điểm yếu và chuyển sang luyện tập | Theo dõi tiến độ |
| [FR-21](#fr-21) | Học cục bộ và sử dụng ngoại tuyến | Dữ liệu |
| [FR-22](#fr-22) | Đồng bộ và xử lý xung đột thẻ | Dữ liệu |

## 4. Đặc tả chức năng

<a id="fr-01"></a>

### FR-01: Đăng ký tài khoản

**Tác nhân/điều kiện:** khách có kết nối tới API.

**Yêu cầu:** cho phép tạo tài khoản bằng tên hiển thị, email và mật khẩu, sau đó sử dụng phiên đăng nhập được cấp.

**Tiêu chí nghiệm thu:**
1. Thông tin hợp lệ và email chưa tồn tại tạo được tài khoản; giao diện hiển thị người dùng vừa đăng ký.
2. Thiếu trường bắt buộc, email sai định dạng hoặc mật khẩu không hợp lệ hiển thị lỗi; không báo đăng ký thành công.
3. Đăng ký bằng email đã tồn tại bị từ chối và hướng người dùng tới đăng nhập.

**Đối chiếu:** [AuthController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/AuthController.cs), [validation phía client](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/SPEC-issue11.md). Giới hạn mật khẩu phía client và API cần kiểm tra riêng như đặc tả validation đã ghi nhận.

<a id="fr-02"></a>

### FR-02: Đăng nhập, duy trì phiên và đăng xuất

**Tác nhân/điều kiện:** người học có tài khoản; API truy cập được.

**Yêu cầu:** đăng nhập bằng email/mật khẩu, tải dữ liệu đúng tài khoản, làm mới phiên khi còn hợp lệ và cho phép đăng xuất.

**Tiêu chí nghiệm thu:**
1. Đăng nhập đúng mở được chức năng dành cho tài khoản; sai thông tin hiển thị lỗi và không tạo phiên.
2. Khi access token hết hạn nhưng phiên làm mới còn hợp lệ, thao tác được tiếp tục sau làm mới; khi phiên không còn hợp lệ, giao diện yêu cầu đăng nhập lại.
3. Đăng xuất xóa trạng thái đăng nhập phía trình duyệt và yêu cầu thu hồi phiên phía server; chuyển tài khoản không hiển thị dữ liệu cá nhân của phiên trước.

**Đối chiếu:** [AuthController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/AuthController.cs), [auth.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/auth.js), [api.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/api.js). Hiệu lực thu hồi và cô lập tài khoản thuộc NFR-03.

<a id="fr-03"></a>

### FR-03: Đăng nhập và liên kết Google

**Tác nhân/điều kiện:** khách, Google Identity; server đã cấu hình Google và origin hợp lệ.

**Yêu cầu:** người học đăng nhập bằng Google; khi email trùng tài khoản email/mật khẩu hiện có, phải chứng minh quyền sở hữu tài khoản trước khi liên kết.

**Tiêu chí nghiệm thu:**
1. Google xác thực hợp lệ tạo hoặc mở đúng tài khoản MindSprintAI.
2. Liên kết với tài khoản đã có yêu cầu mật khẩu MindSprintAI hiện tại và giữ nguyên dữ liệu của tài khoản đó.
3. Hủy đăng nhập, xác thực thất bại hoặc chưa cấu hình Google không tạo phiên giả; đăng nhập email vẫn sử dụng được.

**Đối chiếu:** [hướng dẫn Google Sign-In](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/GOOGLE_SIGN_IN.md).

<a id="fr-04"></a>

### FR-04: Xem và lọc thư viện thẻ

**Tác nhân/điều kiện:** người học có dữ liệu thẻ cục bộ hoặc đã đăng nhập để tải thư viện server.

**Yêu cầu:** hiển thị thẻ hệ thống và thẻ cá nhân được phép truy cập, lọc theo danh mục/chủ đề và chuyển từ bộ thẻ sang học hoặc luyện tập.

**Tiêu chí nghiệm thu:**
1. Danh sách hiển thị nội dung thẻ và trạng thái học tương ứng với người dùng.
2. Chọn danh mục/chủ đề chỉ hiển thị các thẻ phù hợp; bộ lọc không có kết quả có trạng thái trống.
3. Chọn học/luyện tập từ bộ thẻ sử dụng đúng tập thẻ đã chọn.

**Đối chiếu:** [FlashcardsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/FlashcardsController.cs), [script.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/script.js).

<a id="fr-05"></a>

### FR-05: Tạo, sửa và xóa thẻ cá nhân

**Tác nhân/điều kiện:** người học; lưu server cần đăng nhập.

**Yêu cầu:** quản lý thẻ với câu hỏi, đáp án, danh mục, chủ đề và ví dụ tùy chọn.

**Tiêu chí nghiệm thu:**
1. Tạo thẻ hợp lệ đưa thẻ vào thư viện; sửa thẻ cập nhật đúng nội dung; xóa thẻ loại thẻ khỏi thư viện.
2. Biểu mẫu báo lỗi khi thiếu câu hỏi hoặc đáp án, giữ nội dung để người học sửa.
3. Người dùng chỉ sửa/xóa thẻ cá nhân của mình; thẻ hệ thống và thẻ người khác không trở thành dữ liệu có thể sửa bằng tài khoản này.

**Đối chiếu:** [FlashcardsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/FlashcardsController.cs), [validation phía client](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/SPEC-issue11.md). Đồng bộ/xung đột theo FR-22.

<a id="fr-06"></a>

### FR-06: Ôn tập theo lịch SRS

**Tác nhân/điều kiện:** người học đã có thẻ; lưu tiến độ server cần đăng nhập.

**Yêu cầu:** lấy thẻ đến hạn và thẻ mới, cho xem câu hỏi/đáp án, ghi nhận nhớ/chưa nhớ để cập nhật lịch ôn.

**Tiêu chí nghiệm thu:**
1. Phiên học trình bày được thẻ và cho người học mở đáp án trước khi tự đánh giá.
2. Ghi nhận nhớ/chưa nhớ cập nhật trạng thái, số lần lặp, khoảng ôn và ngày ôn tiếp theo cho đúng thẻ/người học.
3. Tải lại dữ liệu server giữ kết quả đã lưu; khi không có thẻ phù hợp, hệ thống thông báo thay vì mở phiên rỗng.

**Đối chiếu:** [ReviewController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/ReviewController.cs). API hiện nhận giá trị `Remembered` đúng/sai, không nhận điểm 0–5 trực tiếp từ người dùng.

<a id="fr-07"></a>

### FR-07: Luyện tập trắc nghiệm và nhập đáp án

**Tác nhân/điều kiện:** người học có bộ thẻ phù hợp.

**Yêu cầu:** chọn danh mục/chủ đề, số câu và chế độ luyện tập; trả lời, xem phản hồi và kết quả cuối phiên.

**Tiêu chí nghiệm thu:**
1. Tạo phiên theo lựa chọn; thiếu dữ liệu phù hợp được thông báo trước khi bắt đầu.
2. Chọn đáp án hoặc nhập câu trả lời nhận phản hồi đúng/sai và đáp án đối chiếu.
3. Kết thúc hiển thị điểm/số câu đúng, cho xem câu sai và luyện lại; mỗi câu chỉ tính điểm một lần.

**Đối chiếu:** [script.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/script.js). Trắc nghiệm sinh trong Studio được mô tả thêm ở FR-12.

<a id="fr-08"></a>

### FR-08: Tạo nội dung học bằng AI từ văn bản/tệp

**Tác nhân/điều kiện:** người học đã đăng nhập; API và dịch vụ AI sẵn sàng.

**Yêu cầu:** nhận văn bản hoặc nội dung trích xuất từ tệp được hỗ trợ để sinh flashcard/câu hỏi trắc nghiệm; cho xem kết quả trước khi lưu thẻ.

**Tiêu chí nghiệm thu:**
1. Nội dung hợp lệ tạo được kết quả có câu hỏi và đáp án theo loại đã yêu cầu.
2. Người học chọn các thẻ cần lưu; các thẻ đã lưu xuất hiện trong thư viện cá nhân và có thể ôn tập.
3. Nội dung trống, tệp không được hỗ trợ hoặc AI lỗi hiển thị thông báo; không tạo thẻ rỗng hay báo đã lưu kết quả lỗi.

**Đối chiếu:** [AiController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/AiController.cs), [script.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/script.js). Bộ nhập tệp độc lập có hợp đồng riêng; không mặc định hỗ trợ mọi định dạng của nguồn sổ tay tại FR-10.

<a id="fr-09"></a>

### FR-09: Quản lý sổ tay

**Tác nhân/điều kiện:** người học đã đăng nhập.

**Yêu cầu:** tạo sổ tay theo tiêu đề, xem danh sách, mở sổ tay và xóa sổ tay của mình.

**Tiêu chí nghiệm thu:**
1. Tạo thành công làm xuất hiện sổ tay mới trong danh sách; mở sổ tay tải đúng nguồn và ghi chú.
2. Xóa thành công loại sổ tay cùng nguồn/ghi chú thuộc sổ tay đó khỏi dữ liệu truy cập được.
3. Đổi sổ tay không mang nguồn hoặc phản hồi đang chờ của sổ tay cũ sang sổ tay mới.

**Đối chiếu:** [NotebooksController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/NotebooksController.cs), [notebook.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/notebook.js).

<a id="fr-10"></a>

### FR-10: Quản lý nguồn tài liệu

**Tác nhân/điều kiện:** người học đã đăng nhập và mở sổ tay của mình.

**Yêu cầu:** thêm nguồn bằng văn bản, URL công khai hoặc tệp; xem danh sách và xóa nguồn. Ảnh/PDF được dùng chung cho hỏi đáp, Studio và Gia sư.

**Tiêu chí nghiệm thu:**
1. Nguồn hợp lệ xuất hiện trong đúng sổ tay và còn sau tải lại trang; tải tệp chỉ lưu nguồn, không tự giải bài.
2. Bộ nhập nguồn hỗ trợ JPG/JPEG, PNG, WebP, PDF, TXT, MD và CSV theo [giới hạn nguồn ảnh/tài liệu](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/TutorChecks/OCR.md); vượt giới hạn hoặc URL không đọc được phải báo lỗi.
3. Xóa nguồn loại nội dung đó khỏi các yêu cầu AI tiếp theo và xóa ngữ cảnh hội thoại/gợi ý đang hiển thị có thể tham chiếu nguồn cũ; ghi chú đã lưu vẫn còn.

**Đối chiếu:** [NotebooksController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/NotebooksController.cs), [nhập URL](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/URL_IMPORT.md), [nguồn ảnh/tài liệu](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/TutorChecks/OCR.md).

<a id="fr-11"></a>

### FR-11: Hỏi đáp theo nguồn và gợi ý câu hỏi

**Tác nhân/điều kiện:** người học đã đăng nhập; sổ tay có ít nhất một nguồn; AI sẵn sàng.

**Yêu cầu:** hỏi bằng văn bản dựa trên nguồn của sổ tay, đọc trả lời có trích dẫn và chọn câu hỏi gợi ý.

**Tiêu chí nghiệm thu:**
1. Gửi câu hỏi hợp lệ hiển thị câu trả lời và trích dẫn đối chiếu được với nguồn đang dùng.
2. Câu hỏi trống hoặc sổ tay chưa có nguồn được thông báo; dữ liệu nguồn không đủ phải được nêu rõ trong trả lời.
3. Câu hỏi tiếp theo sử dụng ngữ cảnh hội thoại hiện tại; đổi tài khoản/sổ tay không hiển thị phản hồi trễ của ngữ cảnh cũ.

**Đối chiếu:** [NotebooksController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/NotebooksController.cs), [NotebookAi](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Services/NotebookAi.cs). Độ đúng và an toàn câu trả lời đánh giá theo NFR-14.

<a id="fr-12"></a>

### FR-12: Tạo tài liệu ôn tập trong Studio

**Tác nhân/điều kiện:** người học đã đăng nhập; sổ tay có nguồn; AI sẵn sàng.

**Yêu cầu:** sinh tóm tắt, hướng dẫn ôn tập, FAQ, dòng thời gian, sơ đồ tư duy, flashcard, trắc nghiệm hoặc bản tổng quan để nghe; cho nhập trọng tâm tùy chọn.

**Tiêu chí nghiệm thu:**
1. Chọn loại nội dung trả kết quả được hiển thị theo đúng loại; lỗi sinh/định dạng được thông báo.
2. Flashcard sinh ra có thể lưu vào thư viện cá nhân; trắc nghiệm cho chọn đáp án, xem giải thích và điểm cuối bài.
3. Nội dung văn bản có thể lưu thành ghi chú; đọc bản tổng quan bằng âm thanh phụ thuộc khả năng tổng hợp giọng nói của trình duyệt và có thao tác dừng.

**Đối chiếu:** [notebook.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/notebook.js), [NotebookAi](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Services/NotebookAi.cs).

<a id="fr-13"></a>

### FR-13: Lưu và quản lý ghi chú

**Tác nhân/điều kiện:** người học đã đăng nhập và mở sổ tay của mình.

**Yêu cầu:** lưu ghi chú với tiêu đề/nội dung, lưu kết quả học tập vào ghi chú, xem lại và xóa ghi chú.

**Tiêu chí nghiệm thu:**
1. Lưu thành công tạo ghi chú trong đúng sổ tay, còn sau tải trang/đăng nhập lại.
2. Mở ghi chú hiển thị nội dung đã lưu; ghi chú chứa code giữ được dòng và thụt dòng.
3. Xóa ghi chú không xóa nguồn hoặc các ghi chú khác của sổ tay.

**Đối chiếu:** [NotebooksController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/NotebooksController.cs), [hướng dẫn lưu phân tích code](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/TutorChecks/PROGRAMMING.md).

<a id="fr-14"></a>

### FR-14: Gia sư giải bài, kiểm tra và gợi ý

**Tác nhân/điều kiện:** người học đã đăng nhập, có sổ tay; AI sẵn sàng. Có thể nhập đề trực tiếp hoặc tham chiếu nguồn đã thêm.

**Yêu cầu:** hỗ trợ giải bài, kiểm tra bài làm, tự luyện với gợi ý theo mức và xem lời giải khi người học yêu cầu.

**Tiêu chí nghiệm thu:**
1. Đề hợp lệ nhận hướng dẫn phù hợp chế độ đã chọn; thiếu dữ kiện nhận câu hỏi làm rõ.
2. Chế độ kiểm tra yêu cầu bài làm; chế độ gợi ý hỗ trợ mức 1–3 và phải tránh lộ đáp án cuối trước khi yêu cầu lời giải.
3. Chuyển giữa Theo nguồn và Gia sư dùng được cùng nguồn ảnh/PDF đã lưu; thao tác Bài mới xóa nháp/hội thoại nhưng giữ nguồn và ghi chú đã lưu.

**Đối chiếu:** [TutorService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Services/TutorService.cs), [hướng dẫn nguồn dùng chung](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/TutorChecks/OCR.md). Chất lượng gợi ý/giải bài cần kiểm thử NFR-14.

<a id="fr-15"></a>

### FR-15: Trợ giảng lập trình

**Tác nhân/điều kiện:** người học đã đăng nhập, mở Gia sư → Lập trình; AI sẵn sàng.

**Yêu cầu:** phân tích code Python/JavaScript cùng đề bài và lỗi tùy chọn; hỗ trợ hỏi tiếp và lưu phân tích.

**Tiêu chí nghiệm thu:**
1. Kết quả đủ dữ kiện trình bày chẩn đoán, vị trí liên quan, bản sửa, giải thích và ca kiểm thử dự kiến; thiếu dữ kiện phải hỏi bổ sung.
2. Luôn thể hiện **Chưa chạy code**; ứng dụng không thực thi code do người dùng hoặc AI cung cấp.
3. Thay code/ngôn ngữ/đề/lỗi bỏ ngữ cảnh phân tích cũ; lỗi AI giữ đầu vào để thử lại; ghi chú lưu được code gốc và phân tích.

**Đối chiếu:** [đặc tả trợ giảng lập trình](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/TutorChecks/PROGRAMMING.md).

<a id="fr-16"></a>

### FR-16: Nhập câu hỏi và đọc trả lời bằng giọng nói

**Tác nhân/điều kiện:** người học dùng sổ tay; trình duyệt hỗ trợ tính năng tương ứng; nhận giọng nói cần quyền micro.

**Yêu cầu:** bắt đầu/dừng nhập tiếng Việt bằng giọng nói, sửa văn bản trước khi gửi và đọc/dừng câu trả lời.

**Tiêu chí nghiệm thu:**
1. Văn bản nhận diện được đưa vào ô nhập để chỉnh sửa, không tự gửi câu hỏi chỉ vì đã nhận diện xong.
2. Người học chủ động đọc và dừng câu trả lời; đổi ngữ cảnh không tiếp tục phát nội dung của tài khoản/sổ tay trước.
3. Không hỗ trợ, từ chối quyền hoặc nhận diện lỗi có thông báo; nhập bàn phím và đọc văn bản vẫn dùng được.

**Đối chiếu:** [voice.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/voice.js), [báo cáo kiểm tra giọng nói](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/docs/HUNG-ISSUES-REPORT.md). Cần thử micro/loa thật trước nghiệm thu; kết quả giả lập không thay thế thử thiết bị.

<a id="fr-17"></a>

### FR-17: Quản lý công việc Kanban

**Tác nhân/điều kiện:** người học; lưu công việc server cần đăng nhập.

**Yêu cầu:** tạo, xem chi tiết, sửa, xóa công việc; quản lý tiêu đề, mô tả, hạn hoàn thành, ưu tiên; chuyển và sắp xếp công việc trong ba cột Todo, Doing, Done; tìm kiếm/lọc ưu tiên.

**Tiêu chí nghiệm thu:**
1. Tạo/sửa hợp lệ hiển thị đúng thông tin; tiêu đề trống hoặc quá 200 ký tự, mô tả quá 5.000 ký tự và ưu tiên không hợp lệ bị từ chối.
2. Chuyển cột/sắp xếp cập nhật trạng thái và vị trí; sau lưu server thành công và tải lại, thứ tự được giữ.
3. Tìm kiếm/lọc chỉ thay đổi tập công việc hiển thị; xóa đúng công việc đã chọn. Lưu thất bại phải báo lỗi, không thể hiện là đã đồng bộ.

**Đối chiếu:** [TasksController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/TasksController.cs), [kanban.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/kanban.js).

<a id="fr-18"></a>

### FR-18: Quản lý lịch học định kỳ

**Tác nhân/điều kiện:** người học đã đăng nhập.

**Yêu cầu:** tạo/xem/sửa/xóa lịch học theo ngày trong tuần, giờ bắt đầu, thời lượng, nhãn; bật/tắt lịch.

**Tiêu chí nghiệm thu:**
1. Lịch hợp lệ được lưu cho tài khoản hiện tại và hiển thị theo ngày/giờ; giờ sai định dạng được báo lỗi.
2. Sửa/xóa chỉ tác động lịch đã chọn; thay đổi còn sau tải lại dữ liệu.
3. Lịch tắt không xuất hiện trong danh sách lịch hoạt động; bật lại bằng ID hợp lệ đưa lịch trở lại danh sách đó.

**Đối chiếu:** [StudyStatsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/StudyStatsController.cs). API danh sách hiện chỉ trả lịch hoạt động; cần kiểm thử riêng khả năng chọn lại lịch đã tắt trên UI. Gửi email/push nhắc lịch không nằm trong yêu cầu này.

<a id="fr-19"></a>

### FR-19: Thống kê hoạt động và chuỗi ngày học

**Tác nhân/điều kiện:** người học có dữ liệu học; xem dữ liệu server cần đăng nhập.

**Yêu cầu:** ghi nhận số thẻ đã ôn và phút học theo ngày, xem thống kê và chuỗi ngày học hiện tại/dài nhất.

**Tiêu chí nghiệm thu:**
1. Ngày học đã lưu hiển thị đúng số thẻ/phút; truy vấn khoảng ngày chỉ trả dữ liệu trong khoảng.
2. Ngày có số thẻ đã ôn lớn hơn 0 được tính là ngày học; các ngày liên tiếp tạo chuỗi, ngày bị ngắt tách chuỗi.
3. Ngày hiện tại được xác định theo UTC+7. Theo quy tắc API hiện có, chuỗi hiện tại bắt đầu từ hôm nay: hôm nay chưa học thì bằng 0; ngày học gần nhất và chuỗi dài nhất vẫn được trả riêng.

**Đối chiếu:** [StudyStatsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/StudyStatsController.cs), [script.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/script.js). Cần đối chiếu thống kê cục bộ với server trong cùng bộ dữ liệu nghiệm thu.

<a id="fr-20"></a>

### FR-20: Phân tích điểm yếu và chuyển sang luyện tập

**Tác nhân/điều kiện:** người học đã đăng nhập và có tiến độ học thẻ.

**Yêu cầu:** phân tích tiến độ theo danh mục/chủ đề, hiển thị điểm yếu cùng lý do/gợi ý và cho chuyển sang luyện tập liên quan.

**Tiêu chí nghiệm thu:**
1. Chưa có dữ liệu học trả trạng thái thiếu dữ liệu và hướng dẫn học thêm.
2. Với fixture đủ dữ liệu, nhóm có ít nhất 3 bản ghi tiến độ và tỷ lệ tính theo quy tắc hiện có dưới 70% được nhận diện; hiển thị chủ đề, chỉ số và hành động gợi ý.
3. Chọn luyện tập chuyển tới bộ câu hỏi phù hợp; kết quả phân tích chỉ thuộc tài khoản hiện tại.

**Đối chiếu:** [WeakAreaService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Services/WeakAreaService.cs), [script.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/script.js). Chỉ số hiện suy ra từ trạng thái tiến độ thẻ (`known`, `review`, số lần lặp), không phải tỷ lệ đúng từ một lịch sử đầy đủ mọi lần làm bài.

<a id="fr-21"></a>

### FR-21: Học cục bộ và sử dụng ngoại tuyến

**Tác nhân/điều kiện:** người học trên thiết bị có dữ liệu cục bộ; mở lại ứng dụng ngoại tuyến cần tài nguyên đã được cache.

**Yêu cầu:** tiếp tục xem/học thẻ đã có và giữ dữ liệu cục bộ trong phạm vi được hỗ trợ khi không có mạng.

**Tiêu chí nghiệm thu:**
1. Sau khi tải ứng dụng và chuẩn bị dữ liệu, ngắt mạng vẫn mở được phần giao diện đã cache và học thẻ có trên thiết bị.
2. Tải lại trang trong cùng ngữ cảnh lưu trữ giữ dữ liệu cục bộ đã ghi; không hiển thị dữ liệu cá nhân của tài khoản trước sau khi chuyển tài khoản.
3. Các thao tác cần AI, Google hoặc dữ liệu server chưa tải có thông báo phù hợp; không hứa hẹn hỏi đáp AI ngoại tuyến.

**Đối chiếu:** [script.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/script.js), [NFR-11](https://github.com/tungtungsahul/MindSprint-AI-D-n/wiki/Yeu-cau-phi-chuc-nang#nfr-11). Cài PWA và khả năng cache phụ thuộc trình duyệt, cần kiểm thử theo ma trận NFR-11.

<a id="fr-22"></a>

### FR-22: Đồng bộ và xử lý xung đột thẻ

**Tác nhân/điều kiện:** người học đăng nhập; thao tác cục bộ thuộc đúng tài khoản; server truy cập được khi đồng bộ.

**Yêu cầu:** tải dữ liệu cá nhân từ server, gửi các thao tác đang chờ được hỗ trợ và xử lý khi thẻ đã thay đổi trên server.

**Tiêu chí nghiệm thu:**
1. Hàng đợi thẻ hỗ trợ tạo/sửa/xóa và ghi ngày học; thao tác chỉ được bỏ khỏi hàng đợi sau khi gửi thành công.
2. Khi cập nhật/xóa gửi phiên bản thẻ cũ và server báo xung đột, không tự báo thành công; người học có thể tải bản server hoặc chọn cách xử lý được UI hỗ trợ.
3. Mất mạng giữ thao tác chưa gửi để thử lại; đổi tài khoản không gửi hàng đợi hay áp dụng phản hồi của tài khoản cũ vào tài khoản mới.

**Đối chiếu:** [hàng đợi trong script.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/script.js), [FlashcardsController](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/backend/MindSprint.Api/Controllers/FlashcardsController.cs), [api.js](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/frontend/api.js). Không suy rộng hàng đợi thẻ thành bảo đảm mọi chức năng, bao gồm sổ tay/AI/Kanban, đều đồng bộ ngoại tuyến. Toàn vẹn khi cập nhật đồng thời kiểm thử theo NFR-07.

## 5. Truy vết và nghiệm thu

| Nhóm yêu cầu | NFR liên quan | Kịch bản tối thiểu |
| --- | --- | --- |
| FR-01–03 | NFR-03, 05, 10 | Đăng ký → đăng nhập → hết hạn phiên → đăng xuất; Google mới và liên kết email cũ |
| FR-04–08 | NFR-01, 03, 04, 07, 14 | Tạo thẻ → học → luyện tập → tải lại; AI thành công và lỗi |
| FR-09–13 | NFR-03, 04, 06, 14 | Tạo sổ tay → thêm nguồn → hỏi đáp/Studio → lưu ghi chú → xóa nguồn |
| FR-14–16 | NFR-04, 06, 10, 14 | Giải/kiểm tra/gợi ý, phân tích code, micro/đọc tiếng thật và fallback |
| FR-17–20 | NFR-03, 07, 10 | Sửa/chuyển task, lịch học, thống kê UTC+7, phân tích fixture điểm yếu |
| FR-21–22 | NFR-03, 06, 07, 11 | Ngắt/kết nối mạng, tải lại, xung đột phiên bản, chuyển tài khoản |

Mỗi test case dùng định danh `TC-FR-xx-yy`, ghi điều kiện/dữ liệu đầu vào, bước thực hiện, kết quả mong đợi theo tiêu chí của FR, kết quả thực tế, commit, môi trường và bằng chứng. Với chức năng lưu dữ liệu, kiểm tra cả UI và dữ liệu đọc lại từ API. Với AI/Google/giọng nói, ghi rõ dùng giả lập hay dịch vụ/thiết bị thật.

Chỉ đánh dấu một FR đạt khi các tiêu chí đã được kiểm tra và có bằng chứng. Nếu UI và API khác nhau, ghi lỗi hoặc khoảng trống cụ thể; không sửa yêu cầu xuống chỉ để khớp kết quả. Các ghi chú ở FR-01, FR-18, FR-19 và FR-20 là điểm cần đối chiếu khi nghiệm thu.

## 6. Tài liệu liên quan và cập nhật

- [Tổng quan dự án](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/README.md) và [báo cáo tính năng](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/docs/report/BAO_CAO_MINDSPRINT.md).
- [Sơ đồ use case](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/docs/architecture/usecase.mmd): đối chiếu luồng nghiệp vụ; các FR tách chi tiết hơn một use case.
- [Kiến trúc phần mềm](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/docs/architecture/software-architecture.md), [ERD](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/docs/architecture/erd.md) và [yêu cầu phi chức năng](https://github.com/tungtungsahul/MindSprint-AI-D-n/wiki/Yeu-cau-phi-chuc-nang).
- [Kế hoạch kiểm thử Sprint 4](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/1a9fecb807e7232a898a27c826615aac657fd798/docs/architecture/sprint-4-test-plan.md): hiện quản lý các issue NFR; tài liệu FR này không tự tạo hoặc phân công thêm issue.

Khi thêm hoặc thay đổi chức năng, cập nhật FR tương ứng, ngày sửa và test case liên quan; giữ nguyên ID đã sử dụng. Yêu cầu mới nhận ID tiếp theo. Không dùng tài liệu này để khẳng định kết quả production khi chưa có bằng chứng.
