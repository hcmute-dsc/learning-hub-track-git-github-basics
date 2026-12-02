## Yêu cầu

Đi đủ một vòng làm việc nhóm trên repo `portfolio` của bạn:

1. Tạo **issue** cho một việc mới (khác "Thêm trang dự án" trong bài), ví dụ: thêm trang sở thích, thêm CSS cho menu.
2. Trên máy: `git switch main`, `git pull`, tạo nhánh mới, làm việc đó, commit, `git push -u origin <nhánh>`.
3. Mở **pull request**, mô tả có `Closes #<số issue>` và 1–2 câu đã kiểm tra thế nào.
4. **Review:** nhờ một bạn trong track (hoặc tự làm nếu chưa có ai) để lại ít nhất **một bình luận trên đúng dòng** ở tab **Files changed**. Trên máy, sửa theo bình luận đó, commit, push. Trả lời bình luận và bấm **Resolve conversation**.
5. **Merge** PR, kiểm tra issue đã tự đóng, rồi `git pull` trên máy và xóa nhánh.

Muốn thử vai người review? Review PR của một bạn khác trong track: nhận xét cụ thể theo [bài 2](../../lessons/02-review-fork.md).

## Nộp bài

Dán link **pull request** đã merge, dạng `https://github.com/<tên-của-bạn>/portfolio/pull/2`. Repo private thì mời mentor (@TienNHM) làm collaborator trước.

## Tiêu chí chấm

| Tiêu chí | Đạt khi |
| --- | --- |
| Issue và liên kết | Issue nói rõ việc gì; PR có `Closes #n` và issue hiện "closed … in #…" |
| Nhánh và mô tả PR | PR gộp từ nhánh riêng vào `main`; mô tả nói làm gì và kiểm tra thế nào |
| Review và sửa | Có bình luận trên một dòng cụ thể, và sau đó có commit sửa theo bình luận đó |
| Hoàn tất | PR đã merge; các lời nhắn commit bắt đầu bằng động từ |
