## Yêu cầu

Làm Profile README trên GitHub, **theo quy trình nhóm** của [chương 5](../../../05-pull-requests/lessons/01-issue-pr.md).

1. Tạo repo **public** tên **trùng tên tài khoản GitHub** của bạn (có thể tick "Add a README file"), rồi `git clone` về máy.
2. Thêm `.gitignore` (commit trên nhánh riêng qua PR, hoặc commit đầu tiên trên `main` đều được).
3. Tạo **ít nhất 2 issue**, mỗi issue là một phần của README (giới thiệu, đang học, dự án, liên hệ…).
4. Với mỗi issue: `git pull` trên `main` → nhánh mới → commit → `git push -u` → PR có `Closes #n` → merge.
5. README cuối cùng có: giới thiệu, đang học gì, link ít nhất một dự án (ví dụ repo `portfolio`), cách liên hệ.
6. Tổng cộng **ít nhất 5 commit** có lời nhắn rõ ràng.

**Không** ghi số điện thoại, mã số sinh viên, địa chỉ nhà hay email cá nhân.

## Nộp bài

Dán link repo, dạng `https://github.com/<tên>/<tên>`. Mentor sẽ xem trang cá nhân, tab **Commits**, tab **Issues** (kể cả đã đóng) và tab **Pull requests** (kể cả đã merge).

Bạn nào muốn được góp ý trước khi nộp: mở thêm một PR, nhờ một bạn trong track review, và giữ lại các bình luận.

## Tiêu chí chấm

| Tiêu chí | Đạt khi |
| --- | --- |
| Profile README | Mở `github.com/<tên>` thấy README trên đầu trang; đủ 4 phần; tiêu đề, danh sách, link hiện đúng |
| Commit | Từ 5 commit, mỗi commit một việc, không có `update`, `sửa`, `final` |
| Issue và PR | Từ 2 issue đã đóng; mỗi issue có PR từ nhánh riêng, mô tả có `Closes #n`, đã merge |
| An toàn | Có `.gitignore`; không thấy thông tin cá nhân nhạy cảm |
