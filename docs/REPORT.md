# Báo cáo dự án Git · CT Image Board

## Tổng quan dự án

CT Image Board là website tĩnh của Nhóm 4 môn Computational Thinking. Trang chính tập hợp sáu bài đăng cá nhân. Bốn trang bổ sung giải thích cách nhóm vận dụng tư duy máy tính, giới thiệu các bài đăng, trình bày quy trình Git và hướng dẫn kiểm thử.

Nhóm có sáu thành viên theo phương án đã được giảng viên chấp thuận. Mã nguồn dùng HTML và CSS. Jekyll ghép mẫu điều hướng và bài đăng, còn GitHub Pages triển khai website từ nhánh `main`.

- [Repository GitHub](https://github.com/schizocatto/CT-Image-board)
- [Website GitHub Pages](https://schizocatto.github.io/CT-Image-board/)
- [Nhật ký thay đổi](../CHANGELOG.md)

## Đóng góp của thành viên

Bảng ghi các thay đổi đã xác minh trong lịch sử GitHub. Công việc đang chờ thực hiện được ghi riêng để thành viên có thể bổ sung minh chứng của mình.

| Thành viên | Nhiệm vụ | Đóng góp đã có | Minh chứng |
| --- | --- | --- | --- |
| Trung Dũng · `BinT3010` | 1–3, 4–5, 7 | Thêm nội dung giới thiệu, ảnh cá nhân và sở thích trên nhánh `dung`. Phối hợp với Nhật Minh cho nhiệm vụ 4–5. | [PR #2](https://github.com/schizocatto/CT-Image-board/pull/2), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/2/commits) |
| Duy · `giaosuyud` | 1–3, 6–7 | Thêm tên, ảnh Portgas D. Ace và chú thích trên nhánh `duy`. Chuẩn bị bản website năm trang và báo cáo. | [PR #3](https://github.com/schizocatto/CT-Image-board/pull/3), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/3/commits), [PR #8](https://github.com/schizocatto/CT-Image-board/pull/8) |
| Nhật Minh · `schizocatto` | 1–3, 4–6, 7 | Khởi tạo bảng ảnh, thêm ảnh, chú thích và liên kết cá nhân trên nhánh `minh`. Phối hợp với Trung Dũng cho nhiệm vụ 4–5. | [PR #1](https://github.com/schizocatto/CT-Image-board/pull/1), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/1/commits), [lịch sử main](https://github.com/schizocatto/CT-Image-board/commits/main/) |
| Mạnh Cường · `nguyenmanhcuong748745-beep` | 1–3, 7 | Thêm tên, ảnh, nội dung bài và chú thích, sửa đuôi ảnh trên nhánh `cuong`. | [PR #4](https://github.com/schizocatto/CT-Image-board/pull/4), [4 commit](https://github.com/schizocatto/CT-Image-board/pull/4/commits) |
| Nguyên · `Nguyen090607` | 1–3, 7 | Viết ô cá nhân, minh họa tay cầm và thêm tương tác cho các sở thích trên nhánh `nguyen`. | [PR #6](https://github.com/schizocatto/CT-Image-board/pull/6), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/6/commits) |
| Phúc · `PhucPhan-npi` | 1–3, 7 | Thêm tên, ảnh, nội dung cá nhân và chú thích trên nhánh `phuc`. | [PR #5](https://github.com/schizocatto/CT-Image-board/pull/5), [PR #7](https://github.com/schizocatto/CT-Image-board/pull/7), [3 commit trong PR #7](https://github.com/schizocatto/CT-Image-board/pull/7/commits) |

## Thực hiện và minh chứng

### 1. Thiết lập repository và quản lý commit

- **Công việc** — Khởi tạo kho GitHub và website HTML. Thêm hướng dẫn dự án trong README, quy tắc bỏ qua tệp sinh bởi Jekyll trong `.gitignore` và nhật ký phát hành trong `CHANGELOG.md`.
- **Minh chứng** — [Lịch sử nhánh main](https://github.com/schizocatto/CT-Image-board/commits/main/), [README](../README.md), [gitignore](../.gitignore), [CHANGELOG](../CHANGELOG.md) và các tab *Commits* trong bảng đóng góp.
- **Kết quả** — Lịch sử GitHub ghi nhận từ ba commit có thay đổi nội dung cho từng thành viên. Ví dụ, PR #3 của Duy tách việc thêm tên, ảnh và chú thích thành ba commit.

### 2. Làm việc trên các nhánh

- **Công việc** — Sáu thành viên phát triển từng ô trên các nhánh `dung`, `duy`, `minh`, `cuong`, `nguyen` và `phuc`. Phần mở rộng website dùng nhánh `feature/complete-project`.
- **Minh chứng** — [Danh sách nhánh GitHub](https://github.com/schizocatto/CT-Image-board/branches/all) và các pull request trong bảng đóng góp.
- **Kết quả** — Có sáu nhánh thành viên đã đẩy thay đổi lên GitHub, vượt yêu cầu tối thiểu năm nhánh.

### 3. Cộng tác qua pull request

- **Công việc** — Các thành viên tạo pull request từ nhánh riêng vào `main` bằng tài khoản GitHub của mình. Các lần gộp dùng merge commit để giữ lại commit đóng góp.
- **Minh chứng** — [Các pull request đã gộp](https://github.com/schizocatto/CT-Image-board/pulls?q=is%3Apr+is%3Amerged), [ảnh chụp danh sách PR](images/github-merged-prs.jpg) và [lịch sử main](https://github.com/schizocatto/CT-Image-board/commits/main/).
- **Kết quả** — Bảy pull request đầu tiên đã được gộp. GitHub ghi nhận một bình luận thông thường ở [PR #6](https://github.com/schizocatto/CT-Image-board/pull/6#issuecomment-7256880274). Nhóm vẫn cần ít nhất ba PR có nhận xét cụ thể của thành viên khác trước khi gộp. Có thể ghi nhận review ở [PR #8](https://github.com/schizocatto/CT-Image-board/pull/8) và hai PR của nhiệm vụ 4. Khi hoàn tất, bổ sung liên kết trực tiếp đến từng lượt review tại mục này.

### 4. Giải quyết merge conflict

- **Công việc** — Nhật Minh và Trung Dũng phụ trách. Hai bạn ghi cùng một mã commit gốc rồi tạo hai nhánh `feature/update-title-a` và `feature/update-title-b` từ mốc đó. Mỗi người sửa dòng `<h1>` trong `index.html` theo một cách khác. Gộp PR A vào `main` sau khi được duyệt. Trên nhánh B, lấy `origin/main` mới và chạy merge để Git báo xung đột. Thống nhất tiêu đề cuối, lưu tệp đã sửa, commit phần giải quyết, đẩy B lên và hoàn tất PR B sau khi được duyệt.
- **Minh chứng cần ghi** — Mã commit chung, link hai PR, đầu ra hoặc ảnh thông báo `CONFLICT` ở `index.html`, commit giải quyết và tiêu đề xuất hiện sau lần gộp thứ hai.
- **Kết quả** — Đã phân công. Chờ Nhật Minh và Trung Dũng thực hiện và bổ sung lịch sử hoặc ảnh chụp dưới `docs/images/`.

### 5. Hoàn tác bằng git revert

- **Công việc** — Nhật Minh và Trung Dũng chọn một người tạo commit đổi đường dẫn menu Thành viên thành `thanh-vien-sai.html` trên nhánh thực hành. Người kia xác nhận đường dẫn lỗi, tìm đúng mã commit và chạy `git revert <mã-commit>` bằng tài khoản và danh tính Git của mình. Đẩy cả hai commit trên cùng nhánh rồi kiểm tra menu dẫn lại đến `thanh-vien.html`.
- **Minh chứng cần ghi** — Link commit làm sai đường dẫn, link commit do `git revert` tạo và kết quả thử menu sau khi hoàn tác. Nhánh thực hành cho phép lưu cả hai commit trong lịch sử GitHub.
- **Kết quả** — Đã phân công. Chờ hai người thực hiện và ghi kết quả kiểm tra sau khi khôi phục.

### 6. Chuẩn bị bản phát hành và triển khai website

- **Công việc** — Bản cập nhật gồm `index.html`, `gioi-thieu.html`, `thanh-vien.html`, `quy-trinh.html` và `kiem-thu.html`. Tất cả dùng menu từ `_layouts/default.html`. Trang chủ giữ sáu ô bài đăng. [Nhật ký thay đổi](../CHANGELOG.md) ghi nội dung dự kiến của `v1.0.0`.
- **Minh chứng** — [Mã nguồn trong PR #8](https://github.com/schizocatto/CT-Image-board/pull/8/files), [lần triển khai của bản bảng ảnh](https://github.com/schizocatto/CT-Image-board/actions/runs/46280006257) và [ảnh chụp Pages trước khi cập nhật](images/pages-before-update.jpg).
- **Kết quả** — Bản dựng cục bộ bằng Jekyll 3.10.0 trả HTTP 200 cho cả năm trang. Chrome kiểm tra 20 lượt chuyển giữa các trang từ menu, mục đang xem, thao tác Tab, sáu ô, năm ảnh và bố cục ở độ rộng 1365 px và 375 px. Xem [bảng bài đăng](images/01-bang-anh-local.png), [quy trình Git](images/02-quy-trinh-local.png) và [kiểm thử trên màn hình hẹp](images/03-kiem-thu-mobile-local.png).
- **Kiểm tra bản phát hành** — Sau khi gộp bản cập nhật, mở từng trang trên [GitHub Pages](https://schizocatto.github.io/CT-Image-board/) để xác nhận menu và ảnh. Khi bản nộp hoàn tất, bỏ chữ “dự kiến” trong CHANGELOG, commit trên nhánh làm việc rồi gộp. Tạo tag `v1.0.0` ở commit phát hành trên `main`, đẩy tag và bổ sung link đến tag và lượt triển khai.

### 7. Viết báo cáo dự án

- **Công việc** — Báo cáo nằm ở `docs/REPORT.md`, có đường dẫn từ [README](../README.md). Mỗi thành viên tự bổ sung mục dưới đây bằng các việc đã làm, kết quả quan sát và link commit, PR hoặc ảnh minh chứng tương ứng.
- **Minh chứng** — [Các commit của PR #8](https://github.com/schizocatto/CT-Image-board/pull/8/commits) và [ảnh minh chứng](images/).
- **Kết quả** — Báo cáo tổng hợp công việc theo bảy nhiệm vụ. Lịch sử nhánh bản nộp có ít nhất ba commit liên quan đến báo cáo và minh chứng. Mục tự ghi của từng thành viên giữ riêng với bảng tổng hợp từ lịch sử GitHub.

## Ghi nhận của từng thành viên

### Duy · `giaosuyud`

Duy phụ trách ô số 02, chọn ảnh Portgas D. Ace và chốt nội dung mô tả cùng chú thích. Ba commit trong [PR #3](https://github.com/schizocatto/CT-Image-board/pull/3/commits) lần lượt thêm tên, ảnh và chú thích. Duy có thể bổ sung ở đây kết quả tự kiểm tra của mình.

### Trung Dũng · `BinT3010`

Chờ Trung Dũng bổ sung phần tự ghi và minh chứng nhiệm vụ 4–5.

### Nhật Minh · `schizocatto`

Chờ Nhật Minh bổ sung phần tự ghi và minh chứng nhiệm vụ 4–5.

### Mạnh Cường · `nguyenmanhcuong748745-beep`

Chờ Mạnh Cường bổ sung phần tự ghi và minh chứng.

### Nguyên · `Nguyen090607`

Chờ Nguyên bổ sung phần tự ghi và minh chứng.

### Phúc · `PhucPhan-npi`

Chờ Phúc bổ sung phần tự ghi và minh chứng.
