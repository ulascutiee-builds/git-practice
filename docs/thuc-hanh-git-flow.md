# Thực hành Git Flow và xử lý conflict

## 1. Khởi tạo và chuẩn bị nhánh

Các thao tác Git trong bài được thực hiện bằng CLI. Git được cấu hình danh tính trong phạm vi repository để không thay đổi cấu hình chung của các dự án khác.

```bash
mkdir git-practice
cd git-practice
git init -b main
git config user.name "PhamVanKhoa"
git config user.email "143948261+ulascutiee-builds@users.noreply.github.com"
git add index.html .gitignore .gitattributes
git commit -m "feat: initial commit"
git remote add origin https://github.com/ulascutiee-builds/git-practice.git
git push -u origin main
git checkout -b develop
git push -u origin develop
```

Commit gốc là `24834c8`. Tiêu đề ban đầu trong `index.html` là `<title>Git Practice</title>`.

## 2. Tính năng thứ nhất

```bash
git checkout -b feature/task-add-title
```

Sửa dòng tiêu đề thành:

```html
<title>Git Practice - Buổi 1</title>
```

```bash
git add index.html
git commit -m "feat: add practice title"
git push -u origin feature/task-add-title
```

Commit kết quả: `5cfe0e8`.

## 3. Tính năng thứ hai

Quay lại `develop` trước khi tạo nhánh để cả hai tính năng cùng xuất phát từ commit gốc:

```bash
git checkout develop
git checkout -b feature/task-add-header
```

Sửa đúng dòng tiêu đề đó bằng nội dung khác:

```html
<title>SDLC, Scrum &amp; Git Flow</title>
```

```bash
git add index.html
git commit -m "feat: add SDLC and Git Flow heading"
git push -u origin feature/task-add-header
```

Commit kết quả: `d90b221`. Nhánh thứ hai chưa chứa thay đổi của nhánh thứ nhất.

## 4. Tạo xung đột thật

```bash
git checkout develop
git merge --no-ff feature/task-add-title -m "merge: integrate practice title"
git merge --no-ff feature/task-add-header -m "merge: integrate SDLC and Git Flow heading"
```

Lệnh merge thứ nhất thành công, tạo commit `0d8c4b6`. Lệnh thứ hai trả mã thoát `1` và thông báo:

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

Lệnh `git status --short` trả về `UU index.html`, nghĩa là file đang có thay đổi xung đột ở cả hai phía. `git diff --cc` hiển thị vùng khác biệt cần giải quyết. `git ls-files -u` hiển thị ba phiên bản chưa được hợp nhất trong index.

```html
<<<<<<< HEAD
  <title>Git Practice - Buổi 1</title>
=======
  <title>SDLC, Scrum &amp; Git Flow</title>
>>>>>>> feature/task-add-header
```

`HEAD` là phía `develop` đang checkout; phần còn lại đến từ `feature/task-add-header`. Git không thể tự chọn vì cả hai đều sửa cùng dòng theo hai cách khác nhau.

## 5. Giải quyết và hoàn tất merge

Giữ lại tên bài của nhánh thứ nhất và nội dung chủ đề của nhánh thứ hai. Thay toàn bộ vùng xung đột bằng:

```html
<title>Git Practice - Buổi 1 | SDLC, Scrum &amp; Git Flow</title>
```

Đồng thời cập nhật `h1` thành `Git Practice - Buổi 1` để nội dung hiển thị thống nhất với tên bài. Sau đó:

```bash
git add index.html
git commit -m "fix: resolve title conflict by combining both features"
git status
git log --graph --oneline --decorate --all
git push origin develop
```

Commit `4ec5305` có hai parent: `0d8c4b6` và `d90b221`. Đây là commit hoàn tất merge sau khi xử lý conflict, không phải một commit sửa nội dung tách rời khỏi quá trình merge.

## 6. Kiểm tra kết quả

```bash
git show 4ec5305:index.html
git show --no-patch --format="%h %p %s" 4ec5305
git merge-base feature/task-add-title feature/task-add-header
git ls-files -u
git status --short
git log --graph --oneline --decorate --all
```

Kết quả mong đợi: tiêu đề chứa nội dung của cả hai nhánh; merge commit có hai parent; merge-base là commit khởi tạo; không còn entry chưa giải quyết; working tree sạch khi không có chỉnh sửa mới.

Minh chứng thực thi được lưu trong [01-git-flow.log](../evidence/01-git-flow.log) và [02-index-conflict.txt](../evidence/02-index-conflict.txt).

## 7. Quy trình khi làm việc nhóm

Trong bài tập, hai nhánh được merge trực tiếp bằng terminal theo yêu cầu. Với dự án có nhiều người tham gia, quy trình nên là:

1. Tạo `feature/*` từ `develop`, triển khai và kiểm tra.
2. Push nhánh và tạo Pull Request vào `develop`, mô tả thay đổi cùng kết quả kiểm thử.
3. Reviewer kiểm tra; người phát triển xử lý góp ý và conflict trước khi merge.
4. Tạo `release/*` từ `develop` khi chuẩn bị phát hành; kiểm thử bản phát hành.
5. Merge release vào `main`, đánh tag phiên bản và đồng bộ thay đổi trở lại `develop`.
6. Nếu phát sinh lỗi khẩn cấp trên bản đang chạy, tạo `hotfix/*` từ `main`, sửa và merge về cả `main` lẫn `develop`.

Không rebase hoặc force-push nhánh chia sẻ chỉ để làm đẹp lịch sử. Nếu chưa chắc cách xử lý conflict đúng nghiệp vụ, cần trao đổi với người thực hiện thay đổi liên quan trước khi chọn kết quả.
