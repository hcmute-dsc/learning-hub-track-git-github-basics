## Yêu cầu

Đưa repo `portfolio` ([chương 2–3](../../../02-commits/lessons/01-first-commit.md)) lên GitHub.

1. Tạo repo **trống, công khai** tên `portfolio` trên GitHub, rồi `git remote add origin …` và `git push -u origin main`.
2. Viết `README.md` bằng Markdown: tiêu đề, 1–2 câu giới thiệu, danh sách các trang, và ít nhất một link. Commit và push.
3. Sửa một chỗ nhỏ **ngay trên GitHub** (bút chì → Commit changes), rồi `git pull` về máy.
4. Kiểm tra trên GitHub: lịch sử commit có đủ các commit từ chương 2–3, `.env` không có trên GitHub.

**Không** dùng nút "Upload files" của GitHub: bài này kiểm tra việc push lịch sử từ máy.

## Nộp bài

Dán link repo, dạng `https://github.com/<tên-của-bạn>/portfolio`. Không muốn để repo công khai? Để repo **private**, vào **Settings → Collaborators** mời mentor (@TienNHM), rồi nộp link như trên.

## Tiêu chí chấm

| Tiêu chí | Đạt khi |
| --- | --- |
| Lịch sử từ máy | Trang commit có các commit với lời nhắn của bạn từ chương 2–3, không chỉ một commit "Add files via upload" |
| README | Hiện đúng định dạng trên GitHub: có tiêu đề, danh sách, link bấm được |
| Pull | Có một commit tạo trên GitHub, và commit sau đó từ máy nối tiếp nó (không bị lỗi `fetch first`) |
| .gitignore | Có file `.gitignore`; không thấy `.env`, `node_modules/` trên GitHub |
