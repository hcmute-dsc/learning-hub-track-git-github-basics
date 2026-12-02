---
uid: 01a23670-ff7f-7e08-8966-9ffdfe62ec85
slug: merge-conflict
title: "Gộp nhánh và sửa conflict"
estimatedMinutes: 40
objectives:
  - "Gộp một nhánh vào main bằng git merge"
  - "Phân biệt merge fast-forward và merge tạo commit gộp"
  - "Đọc dấu conflict và tự sửa conflict"
prerequisites:
  - git-github-basics/branches/branches
authors: [github:TienNHM]
terms: [merge, fast-forward, conflict]
---

# Gộp nhánh và sửa conflict

Trang liên hệ ở [bài trước](01-branches.md) đã ổn. Giờ đưa nó vào `main`.

## 1. Gộp nhánh: `git merge`

**Merge** nghĩa là *gộp*: đưa các commit của một nhánh vào **nhánh đang đứng**. Vì vậy phải đứng ở nhánh **nhận** trước:

```bash
git switch main
git merge them-lien-he
```

```text
Updating 32a8c37..c618b1a
Fast-forward
 contact.html | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 contact.html
```

**Đọc hiểu:**

- `git merge them-lien-he`: gộp nhánh `them-lien-he` vào nhánh đang đứng (`main`).
- **Fast-forward** (*tua nhanh*): từ lúc tách nhánh, `main` không có commit mới nào. Git chỉ việc **dời nhãn `main`** lên commit của `them-lien-he`, không tạo commit mới.
- `Updating 32a8c37..c618b1a`: nhãn `main` dời từ commit cũ sang commit mới.

Xong việc thì xóa nhánh cho gọn (commit vẫn còn trong `main`):

```bash
git branch -d them-lien-he
```

**Đọc hiểu:** `-d` (*delete*) xóa nhãn nhánh. Git từ chối xóa nếu nhánh có commit chưa được gộp, nên lệnh này an toàn.

## 2. Khi cả hai nhánh đều có commit mới

Nếu trong lúc bạn làm trên nhánh, `main` cũng có commit mới, Git không tua nhanh được. Nó tạo một **commit gộp** (merge commit) có hai cha:

```mermaid
gitGraph
  commit id: "Thêm trang liên hệ"
  branch doi-loi-chao
  checkout doi-loi-chao
  commit id: "Đổi lời chào"
  checkout main
  commit id: "Lời chào tiếng Anh"
  merge doi-loi-chao id: "Gộp nhánh doi-loi-chao"
```

| | Fast-forward | Commit gộp |
| --- | --- | --- |
| Khi nào | `main` không có commit mới từ lúc tách nhánh | Cả hai nhánh có commit mới |
| Git làm gì | Dời nhãn `main` lên | Tạo commit mới nối hai nhánh |
| Có hỏi lời nhắn không | Không | Có, Git mở editor với lời nhắn sẵn `Merge branch '…'` |

Nếu hai nhánh sửa **các chỗ khác nhau**, Git tự gộp được. Nếu sửa **cùng một dòng** theo hai cách khác nhau, Git không biết chọn bên nào: đó là **conflict**.

## 3. Tạo một conflict để thử

Làm theo từng lệnh. Bước 1: trên nhánh mới, đổi dòng đầu của `index.html`:

```bash
git switch -c doi-loi-chao
```

Sửa dòng 1 của `index.html` thành `<h1>Chào bạn, mình là An</h1>`, rồi:

```bash
git commit -am "Đổi lời chào"
```

**Đọc hiểu:** `-a` (*all*) tự `add` mọi file **đã được theo dõi** mà bạn đã sửa, rồi commit. Không áp dụng cho file mới (untracked).

Bước 2: về `main`, sửa **cùng dòng đó** theo cách khác: `<h1>Hello, I'm An</h1>`.

```bash
git switch main
git commit -am "Lời chào tiếng Anh"
```

Bước 3: gộp.

```bash
git merge doi-loi-chao
```

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

**Đọc hiểu:** Git đã gộp được những gì nó tự gộp được, nhưng dừng lại ở `index.html` và chờ bạn quyết định. Repo đang ở trạng thái "giữa chừng merge".

## 4. Đọc dấu conflict

```bash
git status
```

```text
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   index.html
```

Mở `index.html`, bạn sẽ thấy:

```text
<<<<<<< HEAD
<h1>Hello, I'm An</h1>
=======
<h1>Chào bạn, mình là An</h1>
>>>>>>> doi-loi-chao
<p>Sinh viên năm nhất HCMUTE</p>
```

**Đọc hiểu:**

- Từ `<<<<<<< HEAD` tới `=======`: phiên bản của **nhánh đang đứng** (`main`).
- Từ `=======` tới `>>>>>>> doi-loi-chao`: phiên bản của **nhánh đang gộp vào**.
- Phần ngoài các dấu này đã gộp xong, không cần đụng.

## 5. Sửa conflict

Bạn là người quyết định. Sửa file thành **đúng nội dung bạn muốn giữ** và **xóa cả ba dòng dấu** `<<<<<<<`, `=======`, `>>>>>>>`. Ví dụ giữ bản tiếng Việt:

```html
<h1>Chào bạn, mình là An</h1>
<p>Sinh viên năm nhất HCMUTE</p>
```

Bạn cũng có thể giữ cả hai, hoặc viết một câu mới. VS Code hiện sẵn các nút **Accept Current Change**, **Accept Incoming Change**, **Accept Both Changes** ngay trên đoạn conflict: bấm là xong, nhưng vẫn nên đọc lại kết quả.

Rồi báo cho Git là đã sửa xong, và hoàn tất merge:

```bash
git add index.html
git commit -m "Gộp nhánh doi-loi-chao"
```

**Đọc hiểu:** `git add` lúc này nghĩa là "file này đã hết conflict". `git commit` tạo commit gộp. Xem kết quả bằng:

```bash
git log --oneline --graph
```

```text
*   c498001 Gộp nhánh doi-loi-chao
|\
| * 4d65639 Đổi lời chào
* | 9a0340f Lời chào tiếng Anh
|/
* c618b1a Thêm trang liên hệ
```

**Đọc hiểu:** `--graph` vẽ các nhánh bằng ký tự: hai đường tách ra rồi nhập lại ở commit gộp.

Đổi ý giữa chừng, không muốn gộp nữa? `git merge --abort` đưa mọi thứ về như trước khi gõ `git merge`.

## 6. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Conflict là lỗi, mình làm hỏng gì đó" | Conflict là chuyện **bình thường** khi hai người sửa cùng chỗ. Git chỉ đang hỏi ý bạn |
| "Sửa xong là xong" | Phải `git add` rồi `git commit` thì merge mới hoàn tất |
| "Quên xóa dòng `=======` cũng không sao" | Các dấu đó sẽ nằm trong file thật và làm hỏng trang. Tìm chữ `<<<<<<<` trước khi commit |
| "`git merge doi-loi-chao` gộp main vào doi-loi-chao" | Ngược lại: gộp nhánh được ghi tên **vào nhánh đang đứng** |

## 7. Ngoài thực tế

Trong nhóm, conflict hay xảy ra khi hai người sửa cùng một file lớn, như file CSS chung. Cách giảm conflict: chia việc rõ, mỗi nhánh nhỏ và gộp sớm, thường xuyên lấy `main` mới về nhánh của mình. Khi conflict, người sửa nên hỏi người viết đoạn kia nếu không chắc nên giữ bản nào, thay vì chọn đại.

## 8. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `error: Merging is not possible because you have unmerged files` | Đang giữa một merge chưa xong. Sửa conflict, `add`, `commit`; hoặc `git merge --abort` |
| Lỡ commit file còn dấu `<<<<<<<` | Sửa file cho đúng rồi commit thêm một lần |
| Terminal mở editor Vim khi merge | Lời nhắn đã có sẵn: gõ `:wq` rồi Enter |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- `git merge <nhánh>` gộp nhánh đó vào nhánh đang đứng; đứng ở nhánh nhận trước.
- Fast-forward chỉ dời nhãn; khi hai nhánh đều có commit mới thì Git tạo commit gộp.
- Conflict: sửa file theo ý mình, xóa các dấu `<<<<<<<` `=======` `>>>>>>>`, rồi `git add` và `git commit`. `git merge --abort` để hủy.
