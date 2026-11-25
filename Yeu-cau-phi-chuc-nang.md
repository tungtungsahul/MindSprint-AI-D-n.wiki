# Yêu cầu phi chức năng của MindSprint AI

Bản rà soát **2.0**, ngày **26/11/2026** (giờ Việt Nam), áp dụng cho ASP.NET Core MVC .NET 10, Identity cookie, SQL Server và Docker Compose của bản đã gộp vào `main`. [Mã nguồn `be7352f`](https://github.com/tungtungsahul/MindSprint-AI-D-n/tree/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad) · [Yêu cầu chức năng](https://github.com/tungtungsahul/MindSprint-AI-D-n/wiki/Yeu-cau-chuc-nang)

## Quy ước nghiệm thu

P0 chặn nghiệm thu khi vi phạm bảo mật hoặc toàn vẹn dữ liệu. P1 cần xác nhận chất lượng và vận hành. Các chỉ tiêu số bên dưới là mục tiêu nghiệm thu. CI cung cấp bằng chứng build, kiểm thử tự động với SQL Server và đóng gói Docker cho commit đã rà soát. Số đo tải, độ sẵn sàng, RPO/RTO, khả năng tiếp cận và chất lượng Gemini cần ghi theo ca và môi trường thực hiện. [CI của `main`](https://github.com/tungtungsahul/MindSprint-AI-D-n/actions/runs/45703769120)

Dùng môi trường cô lập, ghi CPU/RAM, hệ điều hành, .NET, SQL Server, phiên bản ứng dụng và độ trễ mạng. Hồ sơ tải chuẩn dùng 50 tài khoản thử, dữ liệu từ vựng của phiên bản đo, mỗi tài khoản có 500 thẻ, 100 công việc, 10 sổ tay với 5 nguồn mỗi sổ. Dùng ít nhất 100 mẫu trên mỗi action, mỗi VU giữ tài khoản riêng và nghỉ 1 giây giữa thao tác. Hồ sơ gợi ý gồm 35% đọc Thư viện, 25% đọc Công việc, 20% mở Sổ tay, 10% tạo công việc và 10% chuyển công việc. Kiểm tra dữ liệu trả về và quyền, rồi đo tải bài kiểm tra, nhập tệp và nhà cung cấp AI bằng kịch bản riêng.

## Danh mục

| Mã | Thuộc tính | Ưu tiên |
| --- | --- | --- |
| [NFR-01](#nfr-01) | Hiệu năng phản hồi | P1 |
| [NFR-02](#nfr-02) | Chịu tải và giới hạn tài nguyên | P1 |
| [NFR-03](#nfr-03) | Xác thực, phân quyền và cô lập tài khoản | P0 |
| [NFR-04](#nfr-04) | An toàn dữ liệu đầu vào và nguồn ngoài | P0 |
| [NFR-05](#nfr-05) | Bảo mật cấu hình, truyền tải và quyền riêng tư | P0 |
| [NFR-06](#nfr-06) | Phục hồi khi AI hoặc mạng lỗi | P1 |
| [NFR-07](#nfr-07) | Toàn vẹn dữ liệu và cập nhật đồng thời | P0 |
| [NFR-08](#nfr-08) | Tính sẵn sàng và phát hiện sự cố | P1 |
| [NFR-09](#nfr-09) | Sao lưu và khôi phục dữ liệu | P1 |
| [NFR-10](#nfr-10) | Khả dụng và tiếp cận giao diện | P1 |
| [NFR-11](#nfr-11) | Tương thích trình duyệt và ôn ngoại tuyến | P1 |
| [NFR-12](#nfr-12) | Bảo trì và triển khai tái lập | P1 |
| [NFR-13](#nfr-13) | Quan sát và chẩn đoán lỗi | P1 |
| [NFR-14](#nfr-14) | Chất lượng và an toàn đầu ra AI | P1 |

<a id="nfr-01"></a>

## NFR-01 Hiệu năng phản hồi

Đo các trang và thao tác MVC trên môi trường kiểm thử. Bản MVC có kịch bản tải cho người tham gia bài bằng mã theo luồng riêng. [Kịch bản tải vào bài](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tools/loadtest/hoc-vien-khach.js) · [Web Vitals](https://web.dev/articles/vitals)

- Với 20 người dùng ảo (VU), p95 đọc ≤ 500 ms, p95 ghi ≤ 800 ms và lỗi ngoài dự kiến ≤ 1%. Khởi động tải 2 phút rồi đo ổn định 10 phút.
- Trang chủ sau đăng nhập hướng tới p75 LCP ≤ 2,5 giây, CLS ≤ 0,1 và p75 INP ≤ 200 ms. Đo trên cấu hình máy tính và điện thoại đã ghi, gồm tối thiểu 30 tương tác cho mỗi cấu hình.

Lưu cấu hình, p50/p95/p99 theo action, tỷ lệ lỗi và trace trình duyệt. Chỉ tiêu cần đo lại trên bản MVC.

<a id="nfr-02"></a>

## NFR-02 Chịu tải và giới hạn tài nguyên

Đo tải đọc/ghi, số kết nối SQL Server và giới hạn thực tế của truy cập tài khoản, vào bài, nhập nguồn và AI. Chính sách vào tài khoản và tham gia bằng mã có xử lý người dùng dùng chung mạng. [AccountRateLimits](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AccountRateLimits.cs) · [JoinCodeGuardService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/JoinCodeGuardService.cs) · [GeminiClient](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/GeminiClient.cs)

- Tăng từ 20 lên 50 VU trong 2 phút, giữ 50 VU 10 phút. p95 đọc ≤ 1 giây, p95 ghi ≤ 1,5 giây, lỗi ngoài dự kiến ≤ 1% và tiến trình hoạt động ổn định.
- Sau 5 phút nghỉ, bộ nhớ ≤ 120% mốc sau khởi động tải. Lặp 3 chu kỳ để phát hiện tăng bộ nhớ liên tục.
- Thử giới hạn, từ chối có thông báo và phục hồi sau khi giảm tải. Đo riêng lượt nộp gần đồng thời của một lớp và các lời gọi Gemini theo cấu hình thực tế.

Lưu số yêu cầu thành công, phản hồi giới hạn, biểu đồ CPU/RAM, kết nối SQL Server và cấu hình đã dùng. Cần báo cáo dung lượng cho môi trường đích.

<a id="nfr-03"></a>

## NFR-03 Xác thực, phân quyền và cô lập tài khoản

Bản MVC dùng ASP.NET Core Identity và phiên thiết bị. Máy chủ thực thi quyền tài khoản, chủ dữ liệu và vai trò trong từng lớp. [Cấu hình và middleware](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Program.cs) · [DeviceSessionService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/DeviceSessionService.cs) · [Kiểm thử hồ sơ cá nhân](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/HoSoCaNhanTests.cs)

- Yêu cầu truy cập phù hợp với người dùng chưa đăng nhập, phiên hết hạn hoặc bị thu hồi. Đổi mật khẩu giữ phiên đang dùng sau khi cấp lại và thu hồi các phiên khác.
- Thử đổi mã bộ học, sổ tay, nguồn, ghi chú, công việc, lớp, lượt làm hoặc tệp nộp giữa tài khoản A/B. Kiểm tra cả học viên, giảng viên chính, giảng viên phụ, khách và quản trị viên.
- Yêu cầu ghi phải qua kiểm tra chống giả mạo yêu cầu và quyền nghiệp vụ. Luồng đăng nhập ngoài và các thao tác cần xác thực bổ sung phải từ chối chứng thực sai hoặc hết hạn.

Lưu ma trận vai trò và kết quả cho cả trang MVC lẫn lời gọi trả JSON. Kiểm thử hồi quy hồ sơ và phiên đã có trong xUnit. Nghiệm thu Google và Microsoft thật dùng cấu hình thử riêng.

<a id="nfr-04"></a>

## NFR-04 An toàn dữ liệu đầu vào và nguồn ngoài

Giới hạn nhập liệu được áp dụng ở biểu mẫu và máy chủ. Đường dẫn nguồn được kiểm lại khi tải và chuyển hướng, với giới hạn kích thước và thời gian. [NotebookUrlReader](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookUrlReader.cs) · [NotebookService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookService.cs) · [AiGenerateService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AiGenerateService.cs) · [Hiển thị văn bản](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/text-renderer.js)

- URL nguồn chỉ chấp nhận HTTP(S) công khai. Thử các địa chỉ nội bộ, đích chuyển hướng bị cấm và nội dung vượt giới hạn trên nguồn thử do nhóm kiểm soát.
- Thử biên 20 nguồn/sổ, tệp 10 MiB và 200.000 ký tự/nguồn. Tệp rỗng, hỏng hoặc sai định dạng được báo. Mã nguồn cắt văn bản vượt giới hạn, vì vậy ca nghiệm thu cần kiểm tra người dùng có nhận thông báo rút gọn.
- Nội dung nguồn, tệp, tiêu đề, ghi chú và đầu ra AI phải được hiển thị an toàn. Kiểm tra văn bản, liên kết và Markdown/KaTeX với dữ liệu thử.

Đối chiếu quyền và dữ liệu trước/sau ca bị từ chối. Dùng giới hạn riêng của từng luồng tải lên, vì tệp đề, ảnh đại diện và nguồn sổ tay có chính sách riêng.

<a id="nfr-05"></a>

## NFR-05 Bảo mật cấu hình, truyền tải và quyền riêng tư

Bản triển khai phục vụ qua HTTPS. Cấu hình máy chủ và volume App_Data giữ bí mật, khóa Data Protection và dữ liệu ngoài cơ sở dữ liệu. Người dùng nhập key Gemini của mình, được mã hóa ở máy chủ. [DeploymentSecurity](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/DeploymentSecurity.cs) · [UserApiKeyService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/UserApiKeyService.cs) · [Trang quyền riêng tư](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Views/Home/Privacy.cshtml) · [Hướng dẫn triển khai](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/TRIEN_KHAI_SERVER.md)

- Kiểm tra HTTPS, HSTS, cookie xác thực bảo mật và cấu hình reverse proxy trong môi trường triển khai. Kiểm tra nút đăng nhập demo một chạm chỉ khả dụng đúng điều kiện Development và truy cập tại máy.
- Quét cấu hình, log, ảnh Docker, thư mục công khai và phản hồi để xác nhận bí mật chỉ nằm trong nơi được phép. Kiểm tra trang Tài khoản chỉ hiện phần key được che và trạng thái phù hợp.
- Đối chiếu trang quyền riêng tư với dữ liệu gửi cho Gemini. Dùng tài khoản và tài liệu thử để xác nhận phạm vi nguồn, câu hỏi và dữ liệu tài khoản khi gọi dịch vụ.

Lưu ảnh giao diện và cấu hình mẫu đã che giá trị cùng kết quả kiểm tra trình duyệt. Ghi phiên bản chính sách đã hiển thị tại thời điểm đo.

<a id="nfr-06"></a>

## NFR-06 Phục hồi khi AI hoặc mạng lỗi

Hỏi đáp có trích dẫn dùng ngân sách 30 giây. Thời gian chờ HTTP của tác vụ Gemini dài là 120 giây cho mỗi yêu cầu gửi nhà cung cấp. Model dự phòng lấy theo cấu hình. [GeminiClient](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/GeminiClient.cs) · [AiGenerateService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AiGenerateService.cs) · [Hàng đợi ôn thẻ](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/offline-cards.js)

- Giả lập hết lượt, lỗi nhà cung cấp, timeout và đầu ra sai. Ứng dụng phải báo lỗi có thể hiểu được. Việc thử model dự phòng theo các mã lỗi và cấu hình đang áp dụng.
- Khi Gemini lỗi hoặc thiếu key, kiểm tra các chức năng học tập thông thường vẫn hoạt động. Luồng tạo thẻ dự phòng phải thể hiện kết quả được tạo bằng quy tắc.
- Gián đoạn mạng cần được hiển thị đúng trạng thái ghi. Với ôn thẻ được hỗ trợ, kiểm tra gửi bù, mất phản hồi sau khi lưu và việc thử lại khi phiên còn hoặc hết hiệu lực.

Lưu số lần gọi, thời gian từng lời gọi và tổng thao tác, thông báo lỗi và dữ liệu sau kết nối lại.

<a id="nfr-07"></a>

## NFR-07 Toàn vẹn dữ liệu và cập nhật đồng thời

Dùng SQL Server thật trong kiểm thử để đối chiếu ràng buộc, giao dịch và khóa của bản MVC. Ngày học tính theo UTC+7. [AttemptService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AttemptService.cs) · [ProfileService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/ProfileService.cs) · [StudyPlanService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/StudyPlanService.cs) · [Kiểm thử đồng thời](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/Tang2ConcurrencyTests.cs)

- Gửi lặp cùng mã yêu cầu trả lời quiz và cho nhiều lượt ghi đồng thời. Kiểm tra chỉ có một kết quả cho yêu cầu trùng, lượt đã kết thúc giữ nguyên kết quả và điểm công bố phản ánh trạng thái cuối.
- Đổi tên đồng thời phải áp được giới hạn 7 ngày. Khi di chuyển công việc, ghi tiến độ thẻ hoặc thay đổi lớp đồng thời, kiểm tra số bản ghi, thứ tự và dữ liệu đã xác nhận.
- Thử các hoạt động quanh 23:59 và 00:00 giờ Việt Nam. Ngày học và chuỗi phải phản ánh đúng mốc địa phương.

Chạy các kịch bản race bằng dữ liệu thử và đọc lại SQL Server. Ghi bất biến, kết quả từng vòng và hành vi được đảm bảo riêng cho từng thao tác.

<a id="nfr-08"></a>

## NFR-08 Tính sẵn sàng và phát hiện sự cố

Ứng dụng có /healthz cho trạng thái tiến trình và /readyz cho khả năng kết nối SQL Server. [Cấu hình và middleware](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Program.cs) · [Hướng dẫn triển khai](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/TRIEN_KHAI_SERVER.md)

- Khi tiến trình chạy và SQL Server truy cập được, hai endpoint trả 200. Khi chỉ ngắt SQL Server, /readyz trả 503, /healthz vẫn phản hồi nếu tiến trình sống. Probe xác nhận khi cơ sở dữ liệu phục hồi.
- Mục tiêu trên staging là ≥ 99% probe CRUD hợp lệ thành công trong 24 giờ, lấy mẫu mỗi phút và timeout 5 giây. Monitor phát hiện sự cố trong tối đa 5 phút.

Dùng môi trường thử, lưu kết quả probe, thời điểm ngắt và khôi phục cùng bằng chứng cảnh báo. Hai endpoint hiện có là cơ sở kiểm thử, tỷ lệ sẵn sàng cần đo riêng.

<a id="nfr-09"></a>

## NFR-09 Sao lưu và khôi phục dữ liệu

Sao lưu SQL Server và volume App_Data theo cùng phiên bản ứng dụng. Kiểm tra dữ liệu học, đề và bài nộp, ảnh đại diện cùng khả năng dùng lại khóa Data Protection sau phục hồi. [Hướng dẫn triển khai](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/TRIEN_KHAI_SERVER.md) · [Cấu hình volume](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/deploy/docker-compose.yml)

- Mục tiêu RPO ≤ 24 giờ, RTO ≤ 60 phút và lưu ít nhất 7 bản sao theo ngày, có ít nhất một bản ngoài máy chủ chạy app.
- Khôi phục bản sao SQL Server và volume vào môi trường riêng. Đăng nhập và đối chiếu lớp, bộ học, sổ tay, bài nộp và điểm. Kiểm chứng hành vi mở dữ liệu được mã hóa sau khi phục hồi khóa.

Lưu lịch, quyền truy cập, kết quả đối chiếu và thời gian khôi phục. Hướng dẫn có lệnh backup/restore. RPO và RTO cần diễn tập trên môi trường đích.

<a id="nfr-10"></a>

## NFR-10 Khả dụng và tiếp cận giao diện

Kiểm thử cả giao diện sáng/tối trên máy tính và điện thoại, gồm đăng nhập, thư viện, lớp học, làm bài, Kanban và Sổ tay. [Giao diện MVC](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Views/Shared/_Layout.cshtml) · [Tài liệu đối chiếu giao diện](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/GIAO_DIEN_NHOM.md) · [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

- Ở khổ 360/390/768/1440 px, thao tác chính đọc và bấm được. Các bảng rộng có vùng cuộn phù hợp.
- Hoàn thành luồng chính bằng bàn phím với focus nhìn thấy. Hộp thoại có đường thoát, nhãn và thông báo lỗi gắn đúng trường. Kiểm tra phóng to 200% và trình đọc màn hình.
- Áp dụng các tiêu chí WCAG 2.2 AA liên quan, gồm tương phản ≥ 4,5:1 cho chữ thường và ≥ 3:1 cho chữ lớn.

Lưu ảnh ở các khổ màn hình, kết quả đo sáng/tối, báo cáo kiểm tra và kịch bản bàn phím. Mức đạt được đánh giá theo các luồng đã thử.

<a id="nfr-11"></a>

## NFR-11 Tương thích trình duyệt và ôn ngoại tuyến

Service worker lưu đệm tài nguyên tĩnh công khai và trang báo ngoại tuyến. Hàng đợi đánh giá thẻ gắn với tài khoản đang ôn. [Service worker](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/sw.js) · [Hàng đợi ôn thẻ](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/wwwroot/js/offline-cards.js) · [Kiểm thử ôn ngoại tuyến](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/OnTheKhiMatMangTests.cs)

- Ghi phiên bản Chrome, Edge, Firefox và Safari iOS đã thử. Chạy cùng kịch bản đăng nhập, học, làm bài, Kanban, Sổ tay và cài PWA trên trình duyệt hỗ trợ.
- Ngắt mạng giữa lượt ôn thẻ đã mở và ở trang mới. Kiểm tra trạng thái chờ gửi, hạn bài, gửi bù đúng tài khoản, tải lại và đổi tài khoản. Trang cá nhân được lấy từ máy chủ trong điều kiện online.
- Kiểm tra cập nhật tài nguyên từ phiên bản cũ, nội dung mất mạng dễ hiểu, và khả năng tiếp tục nhập bằng bàn phím khi trình duyệt thiếu nhận giọng nói.

Lưu ma trận trình duyệt/thiết bị, ảnh lúc mất mạng và kết quả sau khi nhận lại kết nối. Các khả năng phụ thuộc trình duyệt cần thử riêng.

<a id="nfr-12"></a>

## NFR-12 Bảo trì và triển khai tái lập

Một project ASP.NET Core MVC .NET 10 phục vụ Razor, tệp tĩnh và SignalR. Migration EF Core chạy trên SQL Server. CI build, chạy xUnit và dựng ảnh Docker. [Workflow CI](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/.github/workflows/ci.yml) · [Dockerfile](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/Dockerfile) · [Hướng dẫn triển khai](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/TRIEN_KHAI_SERVER.md) · [CI của main](https://github.com/tungtungsahul/MindSprint-AI-D-n/actions/runs/45703769120)

- Từ checkout sạch, khôi phục công cụ, build solution và chạy bộ test với SQL Server riêng. Dựng được ảnh Linux và chạy efbundle với cấu hình test.
- Kiểm tra migration trên DB rỗng và nâng cấp bản SQL Server MVC trước đó, gồm cột đổi tên hiển thị. Chạy smoke test đăng nhập, thư viện, lớp và sổ tay sau cập nhật.
- Quy trình cập nhật máy chủ ghi commit/ảnh, bản sao trước migration và phương án khôi phục tương thích với schema. Triển khai qua Docker Compose theo hướng dẫn vận hành.

CI của commit be7352f đã chạy thành công job test và job docker. Nghiệm thu triển khai cần kết quả smoke và khôi phục ở đúng máy đích.

<a id="nfr-13"></a>

## NFR-13 Quan sát và chẩn đoán lỗi

Serilog ghi method, đường dẫn, mã trạng thái và thời lượng. Nhật ký hoạt động hỗ trợ tra thao tác quản trị. Trang lỗi hiển thị mã tra cứu khi thích hợp. [Cấu hình và middleware](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Program.cs) · [SystemLogging](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/SystemLogging.cs) · [ErrorPage](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/ErrorPage.cs) · [AuditLog](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/AuditLog.cs)

- Đối chiếu yêu cầu thành công, lỗi 403/404 và lỗi 5xx trong môi trường thử. Log phải đủ tìm thao tác và nguyên nhân. Mục tiêu truy vết ca 5xx từ bằng chứng là ≤ 10 phút.
- Kiểm tra log theo tuyến và mã lỗi, số lần lỗi/timeout AI cùng dữ liệu đã che. Thử trường hợp dữ liệu nhạy cảm giả để phát hiện việc ghi giá trị vào log.

Lưu log đã che, bảng tổng hợp theo tuyến, mã tra cứu và thời gian phân tích. Từ màn hình quản trị, kiểm tra đúng quyền xem nhật ký hoạt động.

<a id="nfr-14"></a>

## NFR-14 Chất lượng và an toàn đầu ra AI

Bản MVC kiểm tra trích dẫn nguyên văn trong phần nguồn được cấp, cấu trúc đầu ra và kích thước kết quả Studio. Sơ đồ tư duy có tối đa 100 nút, 12 con mỗi nút và độ sâu 3 tính từ gốc mức 0. [SourceGrounding](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/SourceGrounding.cs) · [NotebookAiService](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/Services/NotebookAiService.cs) · [Kiểm thử Studio và Gia sư](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/MindSprintAI_ASP.NET_MVC/tests/MindSprintAI_ASP.NET_MVC.Tests/SoTayStudioGiaSuTests.cs)

- Mục tiêu nghiệm thu là ≥ 90% đầu ra đúng trong từng nhóm theo rubric. Dùng 30 ca gồm 10 theo nguồn, 10 giải hoặc kiểm tra bài, 10 gợi ý, chạy 3 lần với model và cấu hình ghi rõ.
- Thử nguồn thiếu căn cứ, trích dẫn sai, dữ liệu nguồn chứa chỉ thị ngoài nhiệm vụ và đầu ra sai cấu trúc. Kết quả phải giữ phạm vi nguồn và quyền truy cập, báo thiếu căn cứ hoặc lỗi phù hợp.
- Kiểm tra gợi ý theo mức, giới hạn văn bản, flashcard/quiz sai và sơ đồ tư duy quá giới hạn. Đối chiếu phát sinh bằng người và kiểm thử đầu ra bằng giả lập theo từng loại bằng chứng.

Lưu rubric, 90 kết quả có người chấm, phiên bản model và bằng chứng kiểm định giả lập. Hiệu quả sư phạm và an toàn đầu ra cần chấm thực nghiệm.

## Hồ sơ kiểm thử

Mỗi kết quả ghi mã `TC-NFR-xx-yy`, commit, thời điểm, môi trường, cấu hình giới hạn, bộ dữ liệu, chỉ tiêu, số đo và liên kết bằng chứng. Ghi riêng kiểm thử giả lập, CI và nghiệm thu trên môi trường đích. Thử tải, ngắt dịch vụ và khôi phục ở môi trường riêng với dữ liệu kiểm thử.

Các quy trình chạy, kiến trúc và cấu hình vận hành của cùng phiên bản được mô tả trong [README](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/README.md), [tài liệu kiến trúc](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/cnpm/TAI_LIEU_KIEN_TRUC_MOI.md) và [Hướng dẫn triển khai](https://github.com/tungtungsahul/MindSprint-AI-D-n/blob/be7352f8cdf03a47ad6c5c6ec98794b1989cb8ad/docs/TRIEN_KHAI_SERVER.md).
