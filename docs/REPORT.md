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
| Duy · `giaosuyud` | 1–3, 6–7 | Thêm tên, ảnh Portgas D. Ace và chú thích trên nhánh `duy`. Chuẩn bị bản website năm trang và báo cáo. | [PR #3](https://github.com/schizocatto/CT-Image-board/pull/3), [3 commit](https://github.com/schizocatto/CT-Image-board/pull/3/commits), [nhánh chuẩn bị bản nộp](https://github.com/schizocatto/CT-Image-board/tree/feature/complete-project) |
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
- **Minh chứng** — [Các pull request đã gộp](https://github.com/schizocatto/CT-Image-board/pulls?q=is%3Apr+is%3Amerged) và [lịch sử main](https://github.com/schizocatto/CT-Image-board/commits/main/).
- **Kết quả** — Bảy pull request đầu tiên đã được gộp. GitHub ghi nhận một bình luận thông thường ở [PR #6](https://github.com/schizocatto/CT-Image-board/pull/6#issuecomment-7256880274). Nhóm vẫn cần ít nhất ba PR có nhận xét cụ thể của thành viên khác trước khi gộp. Khi hoàn tất, bổ sung liên kết trực tiếp đến từng lượt review tại mục này.
