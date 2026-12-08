# N3. Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate` đúng phạm vi yêu cầu. | `git diff src/filters.js`, `git add src/filters.js` |
| `src/tasks.js` | Giữ | Đổi thuộc tính `due` thành `dueDate` trong `tasks` đúng phạm vi yêu cầu. | `git diff src/tasks.js`, `git add src/tasks.js` |
| `src/app.js` | Bỏ | Thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` là thay đổi ngoài phạm vi giao việc. | `git diff src/app.js`, `git restore src/app.js` |
| `package.json` | Bỏ | Thêm `"version": "1.0.1"` là thay đổi ngoài phạm vi giao việc. | `git diff package.json`, `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tự tạo thêm, không thuộc yêu cầu. | `git status --short --ignored`, `rm src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên (ngoài git) | Dữ liệu thật của nhóm đang được `.gitignore` bỏ qua (`data/`), cần giữ nguyên vẹn. | `git status --short --ignored`, `git check-ignore -v data/tasks.json` |

## Trình tự lệnh và kết quả kiểm tra

```bash
# Trong N3/starter
node tao_repo.js

# Trong N3/todo-n3
git status --short --ignored
git check-ignore -v data/tasks.json
git diff
git restore package.json src/app.js
rm src/tasks.backup.js
git add src/filters.js src/tasks.js
git commit -m "Đổi tên trường ngày hạn thành dueDate"
git show --stat HEAD
git status --short --ignored
npm test
```

Kết quả các lệnh kiểm tra cuối:

```text
$ git show --stat HEAD
commit cec9d169ce6c2590d7bb113f428d72e5f2b6c8cb (HEAD -> main)
Author: Vinh Nguyen <nhv16052006@gmail.com>
Date:   Mon Dec 7 09:54:52 2026 +0700

    Đổi tên trường ngày hạn thành dueDate

 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)

$ git status --short --ignored
!! data/

$ npm test
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
```

Trong thư mục `N3`:

```bash
node kiem_tra.js
```

Kết quả tự kiểm trên repo `todo-n3` cục bộ:

```text
Bài N3 - Commit đúng phạm vi - kiểm repo todo-n3
  Đạt      Thư mục là một repo git
  Đạt      Hai commit cũ còn nguyên, có đúng một commit mới
  Đạt      Commit mới có thông điệp "Đổi tên trường ngày hạn thành dueDate"
  Đạt      Commit mới chỉ gồm src/filters.js và src/tasks.js
  Đạt      Trong commit mới, hai tệp đó là đúng bản agent đã đổi tên
  Đạt      src/app.js và package.json đã về bản của commit gốc
  Đạt      Không còn tệp agent tạo thêm (src/tasks.backup.js)
  Đạt      git status --short không in gì
  Đạt      data/tasks.json (dữ liệu thật, ngoài git) còn nguyên
  Đạt      npm test: 4 test, 4 qua
Kết quả: 10/10 mục đạt
```

> Lưu ý khi đưa thư mục bài `N3` lên GitHub: Git không đẩy thư mục `.git` lồng bên trong `N3/todo-n3` (sẽ thành gitlink rỗng), nên khi đẩy thư mục bài `N3` lên GitHub cần gỡ `.git` con để hiện toàn bộ mã nguồn `N3/todo-n3/` (riêng `data/` vẫn được `.gitignore` bỏ qua ngoài Git).
