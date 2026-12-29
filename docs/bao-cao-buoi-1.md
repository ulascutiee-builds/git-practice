# Báo cáo Buổi 1

**Họ và tên:** Phạm Văn Khoa

## 1. Quy trình SDLC

SDLC là vòng đời phát triển phần mềm có tổ chức, từ khi xác định nhu cầu đến khi vận hành và cải tiến sản phẩm. Quy trình giúp thống nhất yêu cầu, kiểm soát chất lượng và theo dõi tiến độ.

```mermaid
flowchart LR
    A[Yêu cầu] --> B[Phân tích]
    B --> C[Thiết kế]
    C --> D[Phát triển]
    D --> E[Kiểm thử]
    E --> F[Triển khai]
    F --> G[Vận hành và bảo trì]
    G --> A
```

| Giai đoạn | Công việc chính | Kết quả đầu ra |
| --- | --- | --- |
| Thu thập yêu cầu | Xác định người sử dụng, mục tiêu, phạm vi và ràng buộc | Danh sách yêu cầu, phạm vi dự án |
| Phân tích | Làm rõ quy tắc nghiệp vụ, dữ liệu và các trường hợp ngoại lệ | SRS hoặc User Story có tiêu chí chấp nhận |
| Thiết kế | Chọn kiến trúc; thiết kế dữ liệu, API, phân quyền và xử lý lỗi | Sơ đồ hệ thống, thiết kế DB, hợp đồng API |
| Phát triển | Viết mã, kiểm thử đơn vị và thực hiện code review | Mã nguồn, migration, kiểm thử |
| Kiểm thử | Kiểm thử tích hợp, nghiệp vụ, hồi quy và các yêu cầu chất lượng | Báo cáo kiểm thử, lỗi và kết quả sửa lỗi |
| Triển khai | Kiểm tra cấu hình, đưa bản phát hành lên môi trường đích | Phiên bản triển khai được xác nhận, phương án rollback |
| Vận hành và bảo trì | Theo dõi log, hiệu năng, sự cố và nhu cầu mới | Bản sửa lỗi, cải tiến và yêu cầu cho vòng tiếp theo |

Ví dụ với chức năng đăng ký tài khoản: BA làm rõ điều kiện email hợp lệ và trùng email; Backend thiết kế API và ràng buộc dữ liệu; Frontend xây dựng biểu mẫu; QA kiểm thử dữ liệu đúng, sai và gửi đồng thời; DevOps hỗ trợ triển khai và theo dõi lỗi.

## 2. Waterfall và Agile/Scrum

| Khía cạnh | Waterfall | Agile áp dụng Scrum |
| --- | --- | --- |
| Tổ chức công việc | Các giai đoạn được lập kế hoạch nối tiếp; có thể quay lại điều chỉnh khi cần | Phát triển theo Sprint, liên tục kiểm tra và thích nghi |
| Yêu cầu | Cần làm rõ và kiểm soát thay đổi từ sớm | Product Backlog được cập nhật theo nhu cầu và phản hồi |
| Bàn giao | Thường tập trung ở các mốc của kế hoạch | Tạo Increment sử dụng được, đáp ứng Definition of Done trong Sprint |
| Phản hồi | Thường tập trung ở các mốc kiểm tra | Thu nhận thường xuyên, đặc biệt tại Sprint Review |
| Điểm mạnh | Dễ theo dõi giai đoạn, trách nhiệm và tài liệu | Phát hiện sai lệch sớm, điều chỉnh ưu tiên nhanh |
| Hạn chế | Chi phí thay đổi có thể cao khi phát hiện muộn | Cần phối hợp thường xuyên, quản lý ưu tiên và kỷ luật chất lượng |
| Hoàn cảnh phù hợp | Phạm vi và yêu cầu ổn định, các mốc nghiệm thu rõ ràng | Sản phẩm có nhiều phản hồi và yêu cầu có thể thay đổi |

Agile là cách tiếp cận dựa trên các giá trị và nguyên lý; Scrum là một framework có thể dùng để hiện thực cách làm đó. Scrum không thay thế các hoạt động thiết kế, lập trình và kiểm thử; những hoạt động này vẫn cần được thực hiện để tạo sản phẩm đạt chất lượng.

## 3. Cách làm việc trong Scrum

Sprint có thời lượng cố định, tối đa một tháng; nhóm có thể chọn chu kỳ một hoặc hai tuần tùy hoàn cảnh. Các Sprint nối tiếp nhau nhằm đạt Product Goal.

1. **Product Backlog:** Product Owner chịu trách nhiệm quản lý hiệu quả danh sách công việc sản phẩm và sắp xếp thứ tự ưu tiên.
2. **Sprint Planning:** Scrum Team thống nhất lý do Sprint có giá trị và Sprint Goal; Developers lựa chọn công việc, xác định kế hoạch triển khai thành Sprint Backlog.
3. **Thực hiện Sprint:** Developers thiết kế, lập trình, kiểm thử và tích hợp công việc. Nhóm tiếp tục làm rõ backlog khi cần.
4. **Daily Scrum:** Sự kiện 15 phút của Developers để kiểm tra tiến độ hướng tới Sprint Goal và điều chỉnh kế hoạch. Trọng tâm là phối hợp công việc và xử lý trở ngại.
5. **Sprint Review:** Scrum Team cùng các bên liên quan kiểm tra kết quả và thay đổi bối cảnh sản phẩm để xác định hướng thích nghi tiếp theo.
6. **Sprint Retrospective:** Nhóm xem lại cách phối hợp, công cụ và chất lượng; chọn các cải tiến cụ thể cho Sprint sau.

**Ba trách nhiệm trong Scrum:**

| Trách nhiệm | Nội dung |
| --- | --- |
| Product Owner | Tối đa hóa giá trị sản phẩm; làm rõ Product Goal; quản lý hiệu quả Product Backlog |
| Scrum Master | Giúp nhóm hiểu và áp dụng Scrum; hỗ trợ gỡ trở ngại; cải thiện hiệu quả của Scrum Team |
| Developers | Lập và điều chỉnh Sprint Backlog; tạo Increment sử dụng được; tuân thủ Definition of Done |

Backend, Frontend, QA và Designer có thể cùng thuộc nhóm Developers khi họ tham gia trực tiếp tạo Increment. BA và PM là các vai trò tổ chức dự án, không phải trách nhiệm riêng được Scrum quy định.

Ví dụ Sprint hai tuần cho API quản lý công việc: mục tiêu là cho phép người dùng tạo và xem công việc của mình. Nhóm chia nhỏ phần dữ liệu, API, giao diện và kiểm thử; thống nhất hợp đồng API ngay đầu Sprint. Khi phát hiện API cho phép xem công việc của người khác, Backend cùng QA xử lý lỗi phân quyền và bổ sung kiểm thử trước khi xác nhận hoàn thành.

**Definition of Done đề xuất:** mã đã được review, kiểm thử cần thiết đạt, API có tài liệu, không còn lỗi nghiêm trọng đã biết, cấu hình triển khai được kiểm tra và Increment có thể sử dụng. Công việc chưa đạt Definition of Done không được coi là một phần của Increment hoàn thành.

## 4. Vai trò Backend Developer và cách phối hợp

Backend chịu trách nhiệm triển khai nghiệp vụ phía máy chủ, quản lý dữ liệu và cung cấp API. Ngoài việc xử lý đúng luồng thành công, cần quan tâm xác thực, phân quyền, tính nhất quán dữ liệu, lỗi đầu vào, hiệu năng và khả năng quan sát hệ thống.

| Thành viên | Trách nhiệm thường gặp | Backend cần phối hợp |
| --- | --- | --- |
| BA | Làm rõ quy tắc nghiệp vụ và tiêu chí chấp nhận | Hỏi rõ dữ liệu bắt buộc, trạng thái hợp lệ, trùng dữ liệu và các ngoại lệ trước khi triển khai |
| PM | Điều phối tiến độ, phạm vi, nguồn lực và rủi ro | Cập nhật tiến độ thực tế, nêu sớm blocker và tác động tới thời hạn |
| Frontend | Xây dựng giao diện và tương tác người dùng | Thống nhất endpoint, JSON, phân trang, mã HTTP, xác thực và cấu trúc lỗi |
| QA/QC | Xây dựng và thực hiện kiểm thử, xác nhận lỗi | Cung cấp dữ liệu kiểm thử; phân tích cách tái hiện; sửa lỗi và bổ sung kiểm thử hồi quy |
| DevOps/SysAdmin | Vận hành hạ tầng, tự động hóa build và triển khai | Chuẩn bị cấu hình môi trường, health check, log, migration và phương án rollback |
| Tech Lead/Reviewer | Định hướng kỹ thuật và review giải pháp | Thảo luận thiết kế, thay đổi dữ liệu và các quyết định ảnh hưởng nhiều thành phần |

Khi nhận một User Story, Backend nên đọc tiêu chí chấp nhận, trao đổi điểm chưa rõ với BA/PO, thống nhất API với Frontend, viết mã cùng kiểm thử, tạo Pull Request, xử lý góp ý và bàn giao cho QA. Khi có rủi ro không đạt Sprint Goal, cần thông báo sớm để nhóm điều chỉnh kế hoạch.

## 5. Kết luận thực hành

Hai nhánh tính năng được tạo từ cùng commit và thay đổi cùng một dòng trong `index.html`. Sau khi nhánh thứ nhất được merge vào `develop`, nhánh thứ hai tạo xung đột nội dung. Việc đọc khác biệt, kết hợp hai tiêu đề và tạo merge commit giúp bảo toàn ý nghĩa của cả hai thay đổi và lịch sử làm việc.

Lệnh thực thi và mã commit cụ thể được trình bày trong [bài thực hành Git Flow](thuc-hanh-git-flow.md).
