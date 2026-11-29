# Báo cáo dự án Git · CT Image Board

## Tổng quan

Nhóm mình làm CT Image Board cho môn Computational Thinking. Ban đầu, cả nhóm làm chung một bảng ảnh, mỗi người phụ trách một ô. Sau đó, nhóm mở rộng website thành năm trang để người xem có thể tìm hiểu dự án, xem phần giới thiệu thành viên và đọc cách nhóm làm việc với Git.

Nhóm có sáu thành viên theo phương án đã được giảng viên đồng ý. Website dùng HTML và CSS. Jekyll ghép các bài đăng và menu chung để GitHub Pages có thể dựng website từ nhánh `main`.

- [Repository GitHub](https://github.com/schizocatto/CT-Image-board)
- [Website GitHub Pages](https://schizocatto.github.io/CT-Image-board/)
- [Nhật ký thay đổi](../CHANGELOG.md)

## Đóng góp của thành viên

Cả sáu thành viên đã hoàn thành bài đăng cá nhân. Bảng dưới đây ghi lại phần việc có thể đối chiếu với lịch sử trên GitHub.

| Thành viên | Nhiệm vụ | Phần đã làm | Minh chứng |
| --- | --- | --- | --- |
| Trung Dũng · `BinT3010` | 1–3 | Viết phần giới thiệu, thêm ảnh chân dung và các sở thích trên nhánh `dung`. | [PR #2](https://github.com/schizocatto/CT-Image-board/pull/2), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/2/commits) |
| Duy · `giaosuyud` | 1–3, 6–7 | Đăng ảnh Portgas D. Ace, ghi mô tả và chú thích trên nhánh `duy`. Gửi bản website năm trang và báo cáo trong PR #8. | [PR #3](https://github.com/schizocatto/CT-Image-board/pull/3), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/3/commits), [PR #8](https://github.com/schizocatto/CT-Image-board/pull/8) |
| Nhật Minh · `schizocatto` | 1–3 | Khởi tạo bảng ảnh. Thêm ảnh nhân vật, chú thích và link Steam trên nhánh `minh`. | [PR #1](https://github.com/schizocatto/CT-Image-board/pull/1), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/1/commits), [lịch sử main](https://github.com/schizocatto/CT-Image-board/commits/main/) |
| Mạnh Cường · `nguyenmanhcuong748745-beep` | 1–3 | Thêm tên, ảnh và nội dung bài. Sửa lại đuôi tệp ảnh trên nhánh `cuong`. | [PR #4](https://github.com/schizocatto/CT-Image-board/pull/4), [4 commit](https://github.com/schizocatto/CT-Image-board/pull/4/commits) |
| Nguyên · `Nguyen090607` | 1–3 | Viết bài giới thiệu, vẽ tay cầm chơi game và thêm tương tác vào ô của mình trên nhánh `nguyen`. | [PR #6](https://github.com/schizocatto/CT-Image-board/pull/6), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/6/commits) |
| Phúc · `PhucPhan-npi` | 1–3 | Thêm tên, ảnh, phần giới thiệu và chú thích trên nhánh `phuc`. | [PR #5](https://github.com/schizocatto/CT-Image-board/pull/5), [PR #7](https://github.com/schizocatto/CT-Image-board/pull/7), [3 commit trong PR #7](https://github.com/schizocatto/CT-Image-board/pull/7/commits) |

## Thực hiện và minh chứng

### 1. Thiết lập repository và ghi commit

Nhóm tạo kho GitHub để lưu mã nguồn và lịch sử thay đổi. [README](../README.md) giới thiệu dự án và cách chạy thử, [gitignore](../.gitignore) bỏ qua các tệp Jekyll sinh ra, còn [CHANGELOG](../CHANGELOG.md) ghi những thay đổi của website.

Mỗi thành viên có ít nhất ba commit gắn với bài đăng của mình. Chẳng hạn, Duy lưu việc đổi tên, thêm ảnh và viết chú thích thành ba commit riêng. [Lịch sử main](https://github.com/schizocatto/CT-Image-board/commits/main/) · [Commit của Duy](https://github.com/schizocatto/CT-Image-board/pull/3/commits)

### 2. Làm việc trên các nhánh

Mỗi người chỉnh ô của mình trên một nhánh riêng. Sáu nhánh đã được đẩy lên GitHub là `dung`, `duy`, `minh`, `cuong`, `nguyen` và `phuc`. Nhóm dùng thêm nhánh `feature/complete-project` cho phần mở rộng năm trang. [Danh sách nhánh](https://github.com/schizocatto/CT-Image-board/branches/all)

### 3. Cộng tác qua pull request

Các thành viên mở pull request từ nhánh riêng vào `main`. GitHub ghi nhận bảy PR đã được gộp và lưu các commit của từng người. PR #8 chứa bản mở rộng website và báo cáo. Các PR trong báo cáo chưa cho thấy đủ ba lượt review có nhận xét cụ thể trước khi gộp. [Danh sách PR đã gộp](https://github.com/schizocatto/CT-Image-board/pulls?q=is%3Apr+is%3Amerged) · [Ảnh chụp danh sách PR](images/github-merged-prs.jpg) · [PR #8](https://github.com/schizocatto/CT-Image-board/pull/8)

### 4. Xử lý xung đột khi gộp nhánh

Bài minh họa chạy trên máy bằng danh tính Git của Duy. Hai nhánh bắt đầu từ cùng một commit và sửa tiêu đề ở cùng dòng trong `index.html`. Khi gộp hai nhánh, Git báo xung đột tại tệp này. Sau khi sửa tiêu đề, Git ghi một commit gộp có hai commit cha. [Nhật ký bài minh họa](minh-hoa-git-mot-tai-khoan.md#xử-lý-xung-đột-khi-gộp-nhánh)

### 5. Hoàn tác thay đổi bằng git revert

Bài thử trên máy bắt đầu bằng một commit đổi sai đường dẫn menu Thành viên. Khi chạy thử, đường dẫn đó trả lỗi 404. Sau khi dùng `git revert` và dựng lại website, menu dẫn đến đúng trang và trả mã HTTP 200. Nhật ký bài minh họa một tài khoản ghi lại cả hai commit. [Nhật ký bài minh họa](minh-hoa-git-mot-tai-khoan.md#hoàn-tác-đường-dẫn-bị-lỗi-bằng-git-revert)

### 6. Chuẩn bị bản phát hành và triển khai website

Bản mở rộng có năm trang gồm Bảng bài đăng, Giới thiệu, Thành viên, Quy trình Git và Kiểm thử. Các trang dùng chung menu. Bản dựng bằng Jekyll 3.10.0 mở được cả năm trang trên Chrome và qua 20 lượt thử chuyển trang bằng menu. Trang chủ hiển thị đủ sáu ô và năm tệp ảnh. Lần kiểm tra cũng thử điều hướng bằng bàn phím ở chiều rộng 1365 px và 375 px. [Ảnh bảng bài đăng](images/01-bang-anh-local.png) · [Ảnh quy trình Git](images/02-quy-trinh-local.png) · [Ảnh trên màn hình hẹp](images/03-kiem-thu-mobile-local.png)

GitHub Pages đang hiển thị bản bảng ảnh một trang. Bản năm trang nằm trong PR #8 và kho chưa có tag `v1.0.0`. [Website công khai](https://schizocatto.github.io/CT-Image-board/) · [Ảnh bản Pages đang chạy](images/pages-before-update.jpg) · [Lịch sử triển khai](https://github.com/schizocatto/CT-Image-board/actions/runs/46280006257) · [Danh sách tag](https://github.com/schizocatto/CT-Image-board/tags)

### 7. Viết báo cáo dự án

Nhóm để báo cáo trong `docs/REPORT.md` và đặt link trong [README](../README.md). Bảng đóng góp dựa trên các commit và PR có trên GitHub. Các ảnh kiểm thử và ảnh chụp lịch sử nằm trong `docs/images/`. PR #8 có ít nhất ba commit liên quan đến báo cáo và minh chứng. [Lịch sử commit trong PR #8](https://github.com/schizocatto/CT-Image-board/pull/8/commits)
