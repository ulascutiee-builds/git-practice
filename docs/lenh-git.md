# Ghi chú lệnh Git và Git Flow

## 1. Bốn vùng làm việc

| Vùng | Ý nghĩa | Lệnh liên quan |
| --- | --- | --- |
| Working directory | Các tệp đang chỉnh sửa | Sửa tệp, `git diff`, `git status` |
| Staging area / index | Nội dung đã chọn cho commit tiếp theo | `git add`, `git diff --staged` |
| Local repository | Các commit và nhánh lưu cục bộ | `git commit`, `git log`, `git branch` |
| Remote repository | Repository dùng để chia sẻ qua máy chủ | `git fetch`, `git pull`, `git push` |

`git fetch` cập nhật thông tin nhánh remote về máy nhưng không tự tích hợp vào nhánh hiện tại. `git pull` thực hiện fetch rồi tích hợp theo cách đã chọn, có thể là merge hoặc rebase. `git pull --ff-only` chỉ cho phép fast-forward, tránh tự tạo merge commit ngoài dự kiến.

## 2. Các lệnh cơ bản

| Lệnh | Công dụng |
| --- | --- |
| `git status` | Xem nhánh hiện tại, nội dung đã stage và chưa stage |
| `git add index.html` | Đưa nội dung hiện tại của tệp vào staging area |
| `git diff` | So sánh working directory với index |
| `git diff --staged` | Kiểm tra nội dung sẽ được commit |
| `git commit -m "feat: add title"` | Tạo commit từ nội dung đã stage |
| `git branch -a` | Xem nhánh local và remote-tracking |
| `git checkout develop` | Chuyển sang nhánh đã tồn tại |
| `git checkout -b feature/task-add-title` | Tạo nhánh và chuyển sang nhánh đó |
| `git push -u origin develop` | Đẩy nhánh và thiết lập upstream |
| `git fetch origin` | Tải commit và cập nhật remote-tracking refs |
| `git pull --ff-only` | Đồng bộ nhánh hiện tại nếu có thể fast-forward |
| `git log --graph --oneline --decorate --all` | Xem lịch sử và quan hệ giữa các nhánh |

Sau khi sửa một tệp đã stage, cần chạy lại `git add` nếu muốn đưa nội dung mới nhất vào commit.

## 3. Merge và rebase

| Nội dung | Merge | Rebase |
| --- | --- | --- |
| Cách hoạt động | Kết hợp lịch sử của các nhánh | Phát lại các commit trên một base mới |
| Commit hiện có | Giữ nguyên các commit cũ | Thông thường tạo các commit thay thế với hash mới |
| Hình dạng lịch sử | Có thể có nhánh và merge commit | Thường thẳng hơn đối với chuỗi commit được phát lại |
| Fast-forward | Có thể chỉ dịch chuyển con trỏ nhánh, không tạo commit mới | Có thể không thay đổi gì nếu không cần phát lại |
| Khi có conflict | Sửa, `git add`, rồi hoàn tất merge bằng `git commit` hoặc `git merge --continue` | Sửa, `git add`, rồi `git rebase --continue`; có thể lặp lại ở nhiều commit |
| Hủy thao tác đang dở | `git merge --abort` | `git rebase --abort` |
| Cách dùng phù hợp | Tích hợp nhánh chia sẻ, giữ lại mốc tích hợp | Cập nhật nhánh cá nhân khi nhóm đã thống nhất cách làm |

Trong bài dùng `git merge --no-ff` để giữ mốc tích hợp ngay cả khi có thể fast-forward. `git merge` thông thường không phải lúc nào cũng tạo merge commit.

Không tự ý rebase các commit đã được người khác dùng làm nền phát triển. Việc thay hash có thể buộc cả nhóm phải xử lý lại lịch sử. Nếu thật sự cần cập nhật lại một nhánh cá nhân đã push, cần thống nhất với nhóm và chỉ cân nhắc `--force-with-lease` sau khi kiểm tra remote; không dùng trên nhánh chung trong bài này.

## 4. Stash

```bash
git stash push -u -m "wip: unfinished title"
git checkout develop
# Sau khi xử lý công việc khác, quay lại nhánh đang làm:
git checkout feature/task-add-title
git stash pop
```

Mặc định stash lưu thay đổi của các tệp đã được theo dõi; `-u` thêm cả tệp chưa được theo dõi, nhưng không bao gồm tệp bị ignore. `stash pop` có thể gây conflict; nếu áp dụng thất bại vì conflict, entry stash thường vẫn được giữ để xử lý tiếp.

## 5. Cherry-pick

`git cherry-pick <commit>` lấy thay đổi của một commit cụ thể và áp dụng lên nhánh hiện tại, thường tạo một commit mới. Phù hợp khi cần đưa riêng một bản sửa lỗi sang nhánh khác mà không tích hợp toàn bộ nhánh nguồn. Cần kiểm tra các phụ thuộc của thay đổi và tránh đưa trùng một bản sửa theo nhiều đường.

## 6. Reset và revert

| Lệnh | Tác động | Cách sử dụng |
| --- | --- | --- |
| `git reset --soft <commit>` | Di chuyển HEAD, giữ thay đổi trong index và working directory | Sắp xếp lại commit cục bộ chưa chia sẻ |
| `git reset --mixed <commit>` | Di chuyển HEAD và index, giữ thay đổi ở working directory | Bỏ stage hoặc tổ chức lại thay đổi cục bộ |
| `git reset --hard <commit>` | Di chuyển HEAD, đồng thời đưa index và working directory về commit đích | Chỉ dùng khi đã kiểm tra dữ liệu cần giữ; có thể mất thay đổi chưa commit |
| `git revert <commit>` | Tạo commit đảo ngược tác động của commit được chọn | Hoàn tác thay đổi trên nhánh đã chia sẻ và giữ lịch sử |

Reset không lập tức xóa vật lý mọi commit cũ khỏi cơ sở dữ liệu Git; reflog có thể còn giữ tham chiếu trong một thời gian. Điều đó không bảo đảm khôi phục được các chỉnh sửa chưa commit đã bị ghi đè.

Các ví dụ stash, cherry-pick và reset/revert trong tài liệu này là phần giải thích cách dùng; chúng không được ghi nhận là các thao tác đã thực hiện trong log bài thực hành.
