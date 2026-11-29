# CT Image Board

Website của Nhóm 4 môn Computational Thinking gồm bảng bài đăng của sáu thành viên, phần giới thiệu dự án, trang thành viên, quy trình cộng tác Git và hướng dẫn kiểm thử.

- [Website GitHub Pages](https://schizocatto.github.io/CT-Image-board/)
- [Repository GitHub](https://github.com/schizocatto/CT-Image-board)
- [Báo cáo dự án](docs/REPORT.md)
- [Nhật ký thay đổi](CHANGELOG.md)

Nhóm gồm Trung Dũng, Duy, Nhật Minh, Mạnh Cường, Nguyên và Phúc. Website dùng HTML, CSS và mẫu dùng chung của Jekyll. GitHub Pages dựng website từ thư mục gốc của nhánh `main`.

## Kiểm tra website

Nếu đã cài Jekyll, chạy lệnh sau tại thư mục repository và mở địa chỉ <http://localhost:4000/CT-Image-board/>.

~~~sh
jekyll serve --baseurl /CT-Image-board
~~~

Thử mở đủ năm trang từ menu, kiểm tra sáu ô ở trang chủ, rồi thử trên cửa sổ hẹp và dùng bàn phím để di chuyển qua các liên kết. Xem [hướng dẫn kiểm thử](kiem-thu.html) và phần kết quả trong [báo cáo](docs/REPORT.md).

## Add a board post

Six members share one page. GitHub Pages uses Jekyll to insert the six files in
`_includes/` into `index.html` when it publishes `main`. Each member owns the
file listed beside their branch.

| Branch | File |
| --- | --- |
| `dung` | `_includes/dung.html` |
| `duy` | `_includes/duy.html` |
| `minh` | `_includes/minh.html` |
| `cuong` | `_includes/cuong.html` |
| `nguyen` | `_includes/nguyen.html` |
| `phuc` | `_includes/phuc.html` |

## Make your three commits

The example uses the `dung` branch. Use your own branch and file from the table above.
Clone the repository and switch to your branch:

    git clone https://github.com/schizocatto/CT-Image-board.git
    cd CT-Image-board
    git switch dung

1. Open `_includes/dung.html` in a text editor. Replace “Member 01” inside
   the heading with your display name. Save, then run:

       git add _includes/dung.html
       git commit -m "Add my display name"

2. Write your post inside the paragraph. For an image post, put your picture in
   `assets/images/` with your member number in its filename. Replace the paragraph
   with the example image tag, remove its comment markers, match the filename
   (including its extension), and describe the picture in the alt attribute. Save:

       git add _includes/dung.html assets/images/
       git commit -m "Add my board post"

3. Write a caption inside `<figcaption>` explaining why you chose the image or
   text. Save, commit and push:

       git add _includes/dung.html
       git commit -m "Caption my board post"
       git push -u origin dung

Open a pull request on GitHub from your branch into `main`. Check that its
Commits tab shows at least three of your own commits. Choose **Create a merge
commit** when merging so the individual commits appear in the history of
`main`. Pages rebuilds after each merge.

## Preview and hosting

Open your member HTML file directly in a browser to read your draft text.
For the assembled board and correct image paths, use the published site or
run `jekyll serve` from the repository root if Jekyll is installed.

The owner enables **Settings → Pages → Deploy from a branch → main → / (root)**.
For shared branches, invite teammates under **Settings → Collaborators**.
