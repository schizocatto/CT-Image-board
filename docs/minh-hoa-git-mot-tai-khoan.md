# Minh họa Git thực tế bằng một tài khoản

Đây là bài thực hành cục bộ sử dụng danh tính Git giaosuyud của Duy. Kết quả ghi lại thao tác kỹ thuật của một người. Đề bài yêu cầu minh chứng riêng từ hai sinh viên cho các bài thực hành nhóm.

## Xử lý xung đột khi gộp nhánh

Hai nhánh minh họa được tách từ cùng mã commit gốc. Cả hai sửa tiêu đề trên cùng một dòng trong index.html.

~~~text
e5ee6466b2f13abfca8be16cd640b9b95003112f
315b2b0 giaosuyud Demo A: identify the image board in the home title
a70a512 giaosuyud Demo B: name the course in the home title
~~~

Git báo xung đột khi gộp nhánh A vào nhánh B.

~~~text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
UU index.html
  <<<<<<< HEAD
  <h1>Nhóm 4 · Thực hành Computational Thinking</h1>
  =======
  <h1>CT Image Board · Nhóm 4</h1>
  >>>>>>> demo/conflict-title-a
~~~

Sau khi thống nhất lại tiêu đề, Git ghi nhận một commit gộp có hai commit cha. Thư mục làm việc sạch.

~~~text
9694596 parents=a70a512 315b2b0 author=giaosuyud Resolve the demo home title merge conflict
<h1>CT Image Board · Nhóm 4 Computational Thinking</h1>
~~~

## Hoàn tác đường dẫn bị lỗi bằng git revert

Đổi đường dẫn menu Thành viên trên nhánh riêng và dựng lại bằng Jekyll 3.10.0. Kiểm tra qua máy chủ HTTP cục bộ.

~~~text
185fb1a giaosuyud Demo: intentionally break the members navigation link
Menu Thành viên trên 5 trang -> thanh-vien-sai.html -> HTTP 404 (máy cục bộ)
~~~

Dùng git revert với đúng mã commit làm lỗi rồi dựng và kiểm tra lại.

~~~text
910fb80 giaosuyud Revert "Demo: intentionally break the members navigation link"
This reverts commit 185fb1af1223e35c9bbd8cb2138cffb74cb21217.

Menu Thành viên trên 5 trang -> thanh-vien.html -> HTTP 200 (máy cục bộ)
~~~

Sau khi hoàn tác, lệnh git diff --exit-code giữa commit gốc và HEAD trả mã 0. Nội dung trên nhánh thực hành đã được khôi phục.
