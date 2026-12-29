# Môi trường làm việc và công cụ Backend

## 1. Công cụ trên máy thực hành

| Công cụ | Kết quả kiểm tra |
| --- | --- |
| Git CLI | Git `2.56.0.windows.2` |
| Git client GUI | Visual Studio Code `1.151.1`, có chức năng Source Control tích hợp |
| SSH client | OpenSSH for Windows `9.5p2` |
| Tài khoản GitHub | `ulascutiee-builds` |
| Repository | `ulascutiee-builds/git-practice` |
| CLI thực hành | PowerShell và Git CLI |

Những công cụ trên đã có sẵn; không cần cài lại. Phần thực hành tạo nhánh, commit, push và merge được thực hiện qua CLI. VS Code là công cụ GUI có thể dùng để mở thư mục và xem Source Control.

```powershell
git --version
code --version
ssh -V
```

## 2. SSH

SSH xác thực bằng cặp khóa: private key giữ trên máy, public key đăng ký với GitHub. Không đưa private key vào repository, bài báo cáo hoặc ảnh minh chứng.

Cặp khóa dành cho bài tập dùng thuật toán Ed25519, nhãn `git-practice-buoi-1`. Fingerprint public key:

```text
SHA256:1WzwZAMpA/jO6iY5w2AbwAkUEdbxhYDGtrjpcAHXbms
```

Public key đã được thêm vào tài khoản GitHub với tên `git-practice-buoi-1`. Kết nối SSH cổng 22 đã xác thực thành công với tài khoản `ulascutiee-builds`. Sau khi đổi remote sang `git@github.com:ulascutiee-builds/git-practice.git`, các lệnh fetch, pull và push qua SSH đều thành công.

Log kết nối được ghi tại `evidence/03-environment.log`. Các lần push ban đầu dùng HTTPS với thông tin xác thực đã có trên máy; các thao tác sau khi cấu hình SSH sử dụng khóa riêng dành cho bài tập. Giao thức của từng lần thực thi được thể hiện trong log.

Host key Ed25519 của GitHub đã được đối chiếu với [fingerprint do GitHub công bố](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). Cấu hình riêng của repository bật kiểm tra host key nghiêm ngặt và chỉ sử dụng khóa đã chọn.

Để sử dụng từ một máy khác, cần cấu hình khóa SSH của chính máy đó hoặc clone qua HTTPS. Khóa riêng và cấu hình chứa đường dẫn cục bộ không được đóng gói trong bài nộp.

Ví dụ tạo khóa trên một máy mới, sau khi chọn đường dẫn lưu phù hợp và kiểm tra không ghi đè khóa cũ:

```powershell
ssh-keygen -t ed25519 -C "git-practice-buoi-1"
```

Chỉ sao chép nội dung tệp `.pub` vào phần SSH keys trên GitHub. Khi kết nối lần đầu, cần kiểm tra host fingerprint từ nguồn chính thức trước khi tin cậy máy chủ. Kiểm tra thông thường:

```powershell
ssh -T git@github.com
```

Khi xác thực thành công, GitHub trả thông báo đã xác thực và không cung cấp shell. `ssh -T` có thể trả mã thoát `1` dù xác thực thành công; cần đọc thông báo, không kết luận chỉ từ exit code.

## 3. Nhóm lệnh Linux cơ bản

Máy thực hành dùng Windows; bảng dưới là phần giải thích cú pháp Linux/Bash. Không coi các ví dụ này là lệnh Linux đã chạy trong môi trường thực hành.

| Lệnh | Công dụng |
| --- | --- |
| `pwd` | Hiển thị thư mục hiện tại |
| `ls -la` | Liệt kê tệp, kể cả tệp ẩn, cùng thông tin chi tiết |
| `cd project` | Chuyển thư mục |
| `mkdir -p logs/archive` | Tạo thư mục và thư mục cha còn thiếu |
| `cat app.log` | Đọc nội dung tệp |
| `tail -n 100 -f app.log` | Xem 100 dòng cuối và theo dõi nội dung mới |
| `grep -rn "ERROR" logs` | Tìm đệ quy chuỗi trong thư mục log |
| `chmod 755 script.sh` | Chủ sở hữu đọc/ghi/thực thi; nhóm và người khác đọc/thực thi |
| `chown user:group app.log` | Thay đổi chủ sở hữu và nhóm; thường cần quyền phù hợp |
| `rm -rf temp` | Xóa đệ quy không hỏi lại; phải kiểm tra chính xác đường dẫn trước khi dùng |

## 4. Quản lý thư viện phụ thuộc

| Nền tảng | Tệp mô tả | Cách sử dụng thường gặp |
| --- | --- | --- |
| Node.js/npm | `package.json`, `package-lock.json` | `npm install` khi phát triển; `npm ci` khi đã có lockfile và cần cài theo lockfile |
| Python/pip | `requirements.txt` | Tạo virtual environment, kích hoạt rồi cài bằng `python -m pip install -r requirements.txt` |
| Python/Poetry | `pyproject.toml`, `poetry.lock` | Khai báo dependency và dùng môi trường ảo của dự án |
| Java/Maven | `pom.xml` | `mvn verify`; artifact tải về thường nằm trong cache `.m2` |
| Java/Gradle | `build.gradle` hoặc `build.gradle.kts` | Dùng Gradle Wrapper của dự án; cache thường nằm trong `.gradle` |

Commit tệp mô tả và lockfile phù hợp, không commit thư mục thư viện tải về hoặc thông tin bí mật. Bài thực hành này chỉ có HTML/CSS, không sử dụng package manager.

## 5. Kiểm thử API với Postman

Một collection gom các request theo chức năng. Environment lưu `base_url` để chuyển giữa local và staging; token chỉ nên lưu ở phạm vi phù hợp và không xuất kèm bí mật khi chia sẻ collection.

Ví dụ luồng kiểm tra API đăng nhập:

1. Gửi request đăng nhập và kiểm tra mã HTTP, định dạng JSON cùng trường token.
2. Sau khi xác nhận response hợp lệ, lưu token vào biến môi trường.
3. Các request tiếp theo dùng `Authorization: Bearer {{access_token}}`.
4. Kiểm thử cả trường hợp thiếu token, token sai, thiếu trường bắt buộc và không đủ quyền.
5. Kiểm tra response theo hợp đồng API, thời gian phản hồi và các tác động lên dữ liệu.

Phần Postman là giải thích công cụ trong nội dung Buổi 1; bài tập không yêu cầu xây dựng API hoặc nộp collection.
