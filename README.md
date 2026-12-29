# Bài thực hành Buổi 1

**Họ và tên:** Phạm Văn Khoa

**Nội dung:** SDLC, môi trường làm việc và Git Flow

**Repository:** [ulascutiee-builds/git-practice](https://github.com/ulascutiee-builds/git-practice)

Bài làm gồm phần lý thuyết, trang HTML thực hành và lịch sử Git có hai nhánh cùng sửa một dòng tiêu đề. Xung đột đã được tạo thật bằng lệnh `git merge`, sau đó giải quyết bằng cách kết hợp nội dung của hai nhánh.

## Nội dung bài nộp

| Tệp / thư mục | Nội dung |
| --- | --- |
| [Báo cáo](docs/bao-cao-buoi-1.md) | SDLC, Waterfall, Scrum, vai trò Backend và quy trình phối hợp |
| [Môi trường làm việc](docs/moi-truong.md) | Git CLI, VS Code, SSH và các công cụ Backend |
| [Thực hành Git Flow](docs/thuc-hanh-git-flow.md) | Các bước thực hiện, nguyên nhân và cách xử lý conflict |
| [Tham chiếu lệnh Git](docs/lenh-git.md) | Nhóm lệnh cơ bản, merge/rebase, stash, cherry-pick, reset/revert |
| [index.html](index.html) | Trang HTML sau khi kết hợp hai tiêu đề |
| [Minh chứng](evidence/) | Kết quả thực thi CLI, bản chụp văn bản khi xảy ra conflict và kết quả kiểm tra |

## Xem kết quả

Mở `index.html` bằng trình duyệt. Trang tĩnh sử dụng HTML/CSS, không cần cài thư viện hoặc chạy máy chủ.

Để lấy đầy đủ các nhánh và kiểm tra lịch sử:

```bash
git clone https://github.com/ulascutiee-builds/git-practice.git
cd git-practice
git fetch origin
git branch -a
git log --graph --oneline --decorate --all
git show 4ec5305 --format=fuller
```

Các nhánh `feature/task-add-title` và `feature/task-add-header` được giữ lại để đối chiếu. Hai nhánh cùng xuất phát từ commit `24834c8`. Commit `4ec5305` hoàn tất việc giải quyết conflict trên `develop`.

## Kết quả xử lý conflict

Hai nội dung ban đầu:

```html
<title>Git Practice - Buổi 1</title>
```

```html
<title>SDLC, Scrum &amp; Git Flow</title>
```

Nội dung sau khi giải quyết:

```html
<title>Git Practice - Buổi 1 | SDLC, Scrum &amp; Git Flow</title>
```

Minh chứng lỗi ban đầu nằm trong `evidence/01-git-flow.log`; bản chụp lúc chưa giải quyết nằm trong `evidence/02-index-conflict.txt`. Các dấu phân cách xung đột trong hai tệp này là dữ liệu minh chứng, không còn trong `index.html` sau cùng.

## Đối chiếu tiêu chí đánh giá

| Tiêu chí | Tài liệu / minh chứng |
| --- | --- |
| Môi trường, SSH và quản lý repository từ xa (10%) | `docs/moi-truong.md`, các log môi trường và SSH trong `evidence/` |
| Scrum và vai trò trong dự án (30%) | `docs/bao-cao-buoi-1.md` |
| Lệnh Git cơ bản và thao tác remote (30%) | `evidence/01-git-flow.log`, `docs/lenh-git.md` |
| Xử lý conflict và phân biệt merge/rebase (30%) | `docs/thuc-hanh-git-flow.md`, `docs/lenh-git.md`, commit `4ec5305` |

Khóa SSH riêng tư và thông tin xác thực không thuộc nội dung bài nộp. Đường dẫn cục bộ trong log được rút gọn thành `git-practice/` để bài làm có thể đọc trên máy khác.

## Kết quả bàn giao

- Đã đăng ký public key và xác thực SSH với GitHub; fetch, pull và push qua SSH thành công.
- [PR #1](https://github.com/ulascutiee-builds/git-practice/pull/1) tích hợp báo cáo và minh chứng vào `develop`.
- [PR #2](https://github.com/ulascutiee-builds/git-practice/pull/2) đưa bản nộp đầu tiên từ `release/v1.0.0` vào `main`.
- Các nhánh tính năng và tag phát hành được giữ lại để kiểm tra lịch sử thực hành.
