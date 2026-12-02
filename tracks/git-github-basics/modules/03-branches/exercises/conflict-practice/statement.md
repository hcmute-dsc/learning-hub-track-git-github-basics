## Yêu cầu

Trong repo `portfolio`, làm hai lần gộp nhánh, **khác với ví dụ trong bài** (đừng chép lời chào):

1. **Fast-forward:** tạo nhánh `them-so-thich`, thêm một đoạn sở thích vào `about.html` (hoặc một file mới), commit, về `main` và merge. Để ý chữ `Fast-forward` trong kết quả.
2. **Conflict:** tạo nhánh `doi-mau`. Trên nhánh này đổi màu chữ trong `style.css` (hoặc một dòng bất kỳ) thành một giá trị; trên `main` đổi **cùng dòng đó** thành giá trị khác. Commit cả hai bên, rồi merge `doi-mau` vào `main`.
3. Sửa conflict: giữ một bản, hoặc kết hợp cả hai. Xóa hết dấu, `git add`, `git commit`.
4. Chạy `git log --oneline --graph` và tìm commit gộp.
5. Xóa hai nhánh đã gộp bằng `git branch -d`.

Bị rối giữa chừng? `git merge --abort` đưa bạn về trước khi merge, làm lại từ bước 3 được.

## Tự kiểm tra

Đánh dấu từng mục khi đã làm xong. Không cần nộp.

Kẹt ở đâu, nhắn mentor kèm kết quả `git status`, công khai hay nhắn riêng đều được.
