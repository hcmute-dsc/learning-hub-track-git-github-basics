---
uid: 01a23675-7fa3-74fb-b21c-0707cde83306
slug: clone-pull-readme
title: "Clone, pull và viết README bằng Markdown"
estimatedMinutes: 35
objectives:
  - "Tải một repo về máy bằng git clone"
  - "Lấy thay đổi mới bằng git pull, và biết fetch khác pull ở đâu"
  - "Viết README bằng Markdown và sửa file ngay trên GitHub"
prerequisites:
  - git-github-basics/github/push
authors: [github:TienNHM]
terms: [clone, pull, fetch, README, Markdown]
---

# Clone, pull và viết README bằng Markdown

Bài trước đẩy code **lên**. Bài này lấy code **về**: repo của người khác, hoặc thay đổi mới trên repo của chính bạn.

## 1. Tải một repo về: `git clone`

Thử với repo chứa chính track này:

```bash
cd ..
git clone https://github.com/hcmute-dsc/learning-hub-track-git-github-basics.git
cd learning-hub-track-git-github-basics
git log --oneline -3
```

**Đọc hiểu:**

- `cd ..`: ra khỏi `portfolio` để không clone repo này vào **bên trong** repo kia.
- **Clone** (*nhân bản*): tải nguyên repo **kèm toàn bộ lịch sử** về thư mục mới cùng tên, và tự đặt remote `origin` trỏ về địa chỉ vừa clone. Không cần `git init` hay `git remote add`.
- `git log --oneline -3`: chỉ hiện 3 commit mới nhất.

Địa chỉ để clone nằm ở nút xanh **Code** trên trang repo GitHub. Repo công khai thì ai cũng clone được; push thì chỉ người có quyền.

## 2. Lấy thay đổi mới: `git pull`

Để thấy pull hoạt động, ta tạo một thay đổi **trên GitHub** rồi kéo về máy. Vào trang repo `portfolio` của bạn trên GitHub, bấm **Add file → Create new file**, đặt tên `README.md`, gõ một dòng `# Portfolio của An`, rồi bấm **Commit changes**. GitHub vừa tạo một commit trên `main` ở GitHub; máy bạn chưa có.

Quay lại terminal:

```bash
cd ../portfolio
git pull
```

```text
Updating c498001..e5f6a7b
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

**Đọc hiểu:**

- **Pull** (*kéo*) = tải commit mới từ `origin` **và** gộp vào nhánh đang đứng. Thực chất là hai bước: `fetch` rồi `merge`.
- `Fast-forward`: giống [chương 3](../../03-branches/lessons/02-merge-conflict.md#1-gộp-nhánh-git-merge), máy không có commit mới nên Git chỉ tua nhãn `main` lên.
- Nếu cả máy và GitHub đều có commit mới, pull sẽ tạo commit gộp, và có thể gặp conflict. Sửa giống hệt [chương 3](../../03-branches/lessons/02-merge-conflict.md#5-sửa-conflict).

| Lệnh | Tải commit mới về | Gộp vào nhánh của bạn | Dùng khi |
| --- | --- | --- | --- |
| `git fetch` | Có | Không | Muốn xem trước GitHub có gì mới (`git log origin/main`) |
| `git pull` | Có | Có | Muốn cập nhật nhánh của mình ngay |

**Fetch** (*đi lấy về*) an toàn vì không đụng vào file của bạn. **Thói quen: `git pull` trước khi bắt đầu làm**, nhất là khi làm nhóm.

## 3. README và Markdown

**README** (*read me*, *hãy đọc tôi*) là file giới thiệu repo. GitHub hiện nó ngay dưới danh sách file. README viết bằng **Markdown**: văn bản thường, thêm vài ký hiệu để định dạng.

Mở `README.md` trên máy và viết:

````markdown
# Portfolio của An

Trang web cá nhân đơn giản, làm trong track **Git và GitHub cơ bản** của HCMUTE DSC.

## Có gì

- Trang chủ (`index.html`)
- Trang giới thiệu và trang liên hệ

## Xem thử

Mở file `index.html` bằng trình duyệt.

Xem thêm: [GitHub của mình](https://github.com/an-nguyen)
````

**Đọc hiểu:**

| Viết | Hiện thành |
| --- | --- |
| `# Tiêu đề`, `## Tiêu đề nhỏ` | Tiêu đề lớn, tiêu đề nhỏ |
| `**chữ đậm**`, `*chữ nghiêng*` | **chữ đậm**, *chữ nghiêng* |
| `- mục` | Danh sách gạch đầu dòng |
| `` `code` `` | `code` trong khung |
| `[chữ](https://…)` | Link |
| `![mô tả](anh.png)` | Ảnh |

Commit và push:

```bash
git add README.md
git commit -m "Viết README giới thiệu portfolio"
git push
```

Tải lại trang GitHub để thấy README hiện đẹp. Muốn xem trước trên máy, trong VS Code bấm **Ctrl+Shift+V** (macOS: **Cmd+Shift+V**).

## 4. Sửa file ngay trên GitHub

Với lỗi chính tả nhỏ, bạn có thể bấm biểu tượng bút chì trên trang một file ở GitHub, sửa, và **Commit changes**. Mỗi lần như vậy là một commit trên GitHub, nên **nhớ `git pull`** trên máy trước khi làm tiếp, nếu không lần push sau sẽ bị từ chối.

## 5. Sai lầm thường gặp

| Hiểu sai | Thật ra |
| --- | --- |
| "Clone là tải file zip" | Nút **Download ZIP** chỉ có file, không có lịch sử và không push được. Clone có cả hai |
| "Clone lại mỗi lần muốn cập nhật" | Clone một lần; sau đó `git pull` |
| "Clone vào bên trong một repo khác" | Ra thư mục cha (`cd ..`) rồi mới clone |
| "Sửa trên GitHub xong push từ máy là được" | Phải `git pull` trước, nếu không bị từ chối `fetch first` |

## 6. Ngoài thực tế

Ngày đầu vào dự án, bạn clone repo của nhóm. Mỗi sáng, `git pull` để có code mới nhất của mọi người, rồi mới tạo nhánh làm việc. README là thứ đầu tiên người mới đọc: dự án làm gì, cài thế nào, chạy thế nào. Repo không có README hay bị bỏ qua, kể cả khi nhà tuyển dụng xem GitHub của bạn.

## 7. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| `fatal: destination path '…' already exists` | Đã có thư mục cùng tên. Clone ở chỗ khác, hoặc `cd` vào thư mục đó và `git pull` |
| `! [rejected] main -> main (fetch first)` khi push | GitHub có commit máy chưa có. `git pull` trước, rồi `git push` |
| Pull báo conflict | Sửa như [chương 3, bài 2](../../03-branches/lessons/02-merge-conflict.md#5-sửa-conflict): sửa file, `git add`, `git commit`, rồi `git push` |
| `There is no tracking information for the current branch` | Nhánh chưa nối với GitHub. Push lần đầu bằng `git push -u origin <tên-nhánh>` |
| Lỗi khác, hoặc chưa hiểu | Nhắn mentor, công khai hay **nhắn riêng** đều được (tab **Chuẩn bị máy** → [Hỏi ở đâu](../../../docs/setup.md#7-hỏi-ở-đâu)) |

## Tóm tắt

- `git clone <địa chỉ>` tải repo kèm lịch sử, tự đặt `origin`.
- `git pull` = `fetch` + `merge`; pull trước khi làm, push sau khi commit.
- README viết bằng Markdown: `#` tiêu đề, `**đậm**`, `-` danh sách, `[chữ](link)`.
