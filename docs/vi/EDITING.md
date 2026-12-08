# Chỉnh sửa tài liệu

Khi thay đổi được gộp vào `develop`, `docs/pages/<Page>.md` được xuất bản thành trang Wiki `<Page>` và thay nội dung hiện có. `docs/README.md` trở thành trang chủ Wiki.

Cập nhật các trang tài liệu trong cùng pull request với thay đổi mã nguồn. Hướng dẫn này mô tả các tệp tiếng Anh mà quy trình xuất bản đọc.

## Các hàm Lua

Mỗi hàm Lua đăng ký trong `systemScriptInit()` ở `src/script.go` có một mục dưới phần “Embedded functions” của `pages/Lua.md`. Dùng tiêu đề `` ### `name` `` và sắp xếp theo thứ tự bảng chữ cái.

Mỗi trigger cần có hàm Lua trong `triggerFunctions()` hoặc `triggerRedirection()`. Nếu dùng một hàm khác thay thế, hãy ghi chú theo dạng `// name (use ...)`. Hàm Lua được liệt kê trong phần “Trigger functions” của `pages/Lua.md`. Các trường hợp còn lại nằm trong bảng “CNS triggers without a Lua function”.

## Kiểm tra pull request

Khi PR sửa compiler (`src/compiler*.go`), `src/script.go`, `docs/pages/` hoặc `.github/docs/`, workflow `Wiki documentation` chạy `docs_coverage.py` để kiểm tra các điều sau.

- Tất cả state controller, tham số và trigger được engine chấp nhận đều có tài liệu.
- Mỗi hàm Lua đăng ký trong `systemScriptInit()` ở `src/script.go` đều có mục trong `pages/Lua.md`.
- `triggerMap` trong `src/compiler.go` liệt kê đúng và đủ các trigger mà compiler xử lý.
- Mỗi trigger có hàm Lua hoặc chú thích về trường hợp bỏ qua trong `src/script.go`, và có mục tương ứng trong `pages/Lua.md`.

Nếu thiếu tài liệu, kiểm tra gắn nhãn `docs-needed`, đăng danh sách mục thiếu và báo lỗi. Nhãn và bình luận tự được gỡ khi sửa đủ. Các tính năng kế thừa nguyên vẹn từ M.U.G.E.N 1.1 được miễn kiểm tra. Ghi ngoại lệ có chủ đích và lý do trong `.github/docs/coverage-ignore.txt`.

Maintainer có thể gắn `docs-needed` thủ công cho thay đổi ngoài phạm vi kiểm tra, chẳng hạn screenpack, lifebar hoặc Lua. Khi đó PR vượt qua kiểm tra sau khi cập nhật tệp trong `docs/`.

Workflow `Docs` chạy khi PR thay đổi `docs/`.

- `docs_wiki.py check` kiểm tra liên kết, điểm neo, nhãn nightly và các dòng khai báo tham số.
- Tóm tắt của workflow liệt kê các trang Wiki sẽ thay đổi.

Chạy các lệnh sau từ thư mục gốc của repo.

```bash
python3 .github/scripts/docs_wiki.py check --docs docs
python3 .github/scripts/docs_coverage.py report
```

Giữ nguyên tên tệp trang. Tên tệp là một phần của URL trên Wiki và các công cụ như [ikemen-merged-docs](https://github.com/potsmugen/ikemen-merged-docs) dựa vào chúng để tìm trang.

## Xuống dòng

Viết một dòng cho mỗi dòng bạn muốn hiển thị. Khi xuất bản, quy trình chèn ký hiệu xuống dòng cứng của Markdown vào các dòng nối tiếp trong cùng đoạn.

## Mục tham chiếu state controller và trigger

Bốn trang `State-controllers-(new)`, `State-controllers-(changed)`, `Triggers-(new)` và `Triggers-(changed)` theo bố cục tài liệu M.U.G.E.N. Trình kiểm tra và các công cụ bên ngoài dựa vào bố cục này.

````markdown
## <a name="new_examplectrl">ExampleCtrl</a> (nightly build only)

One or two sentences on what the controller does.

**Required parameters:**

**value = *value_name* (int)**
What the parameter does.

**Optional parameters:**

**time = *duration* (int)**
What the parameter does. Defaults to 1.

**Example:**
```ini
[State Example]
type = ExampleCtrl
trigger1 = Time = 0
value = 1
```
````

- Dùng một tiêu đề `##` cho mỗi state controller hoặc trigger, có điểm neo `<a name="...">` rõ ràng. Trang mục mới dùng `new_<name>`. Điểm neo phải duy nhất trong trang. Giữ nguyên điểm neo đã có để liên kết và công cụ tiếp tục hoạt động.
- Trên các trang mục đã thay đổi, dùng `##` cho controller (`## <a name="changed_explod">Explod parameters</a>`) và `###` cho mỗi tham số mới hoặc thay đổi. Dùng điểm neo `changed_<controller>_<parameter>`.
- Khai báo mỗi tham số theo dạng `**name = *value* (type)**`. Giá trị chuỗi dùng `"*value*"`. Nếu không có tham số bắt buộc, viết `none` dưới mục **Required parameters:**.
- Gắn nhãn `ini` cho khối mã CNS, `go` cho ZSS và `lua` cho Lua.

## Tham số được mô tả ở nơi khác

Nếu một controller dùng chung tham số với controller khác, ghi rõ bằng câu mẫu kèm chú thích đánh dấu kế thừa.

```markdown
Accepts all [HitDef](State-controllers-(changed).md#changed_hitdef) parameters. <!-- inherit: hitdef -->

Accepts the [PalFX](State-controllers-(changed).md#changed_palfx) parameters with the `palfx.` prefix, for example `palfx.hue`. <!-- inherit: palfx prefix=palfx. -->
```

Wiki ẩn chú thích này. Trình kiểm tra dựa vào đó để tìm tài liệu của các tham số kế thừa. Sau `inherit:` là tên controller viết thường như trong CNS.

## Tính năng mới

Gắn nhãn `(nightly build only)` cho các tính năng chỉ có ở bản nightly.

- Cuối tiêu đề, sau điểm neo, ví dụ `## <a name="new_bindid">BindID</a> (nightly build only)`.
- Sau dòng khai báo tham số, ví dụ `**index = *index* (int)** (nightly build only)`.
- Dùng nhãn `**Nightly build only:**` cho đoạn văn nằm trong một mục hiện có.

## Liên kết

Dùng liên kết tương đối có đuôi `.md` khi trỏ đến trang khác, ví dụ `[HitDef](State-controllers-(changed).md#changed_hitdef)`. Quy trình đồng bộ sẽ chuyển chúng thành liên kết Wiki.
