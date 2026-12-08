> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Lua.md).

<a name="general-information"></a>
# <a name="lua_general">Thông tin chung</a>

Ikemen GO viết bằng [Go](https://golang.org/) và tích hợp [Lua](https://www.lua.org/) làm ngôn ngữ kịch bản. Sau khi [biên dịch](https://en.wikipedia.org/wiki/Software_build) engine, bạn có thể dùng Lua để điều chỉnh một số phần mà không cần biên dịch lại.

Lua được dùng cho các phần như:

* Logic của các màn hình bên ngoài trận đấu, bao gồm luồng menu và screenpack.
* Luồng từng chế độ chơi, ví dụ chọn ai vào trận và xử lý kết quả trận.
* Các màn hình đi kèm trận, như tiếp tục sau khi thua, menu tạm dừng và màn kết quả.
* Cấu hình trò chơi và các hàm hỗ trợ cho screenpack, mô-đun và script chế độ riêng.

Các script Lua mặc định nằm trong `external/script` và được cập nhật giữa các phiên bản. Khi dùng engine thông thường, ưu tiên các điểm mở rộng bên dưới để tránh xung đột với bản cập nhật. Chỉnh trực tiếp phù hợp với tác giả game hoàn chỉnh có nhánh script riêng.

Với hầu hết tính năng mở rộng, hãy dùng một trong các điểm vào Lua sau.

* [Tuyến Arcade và nhánh Story Mode](#arcs) để thiết kế tiến trình riêng.
* [Mở khóa nội dung](#lua_unlock) để đặt điều kiện Lua trong `select.def` và menu screenpack.
* [Mô-đun bên ngoài](#modules) để nạp tệp Lua độc lập mà không sửa script mặc định.
* [Hook](#modules_hook) để nối mã của mô-đun vào một số điểm trong script mặc định.

Để học cú pháp và cách lập trình Lua, xem [tài liệu Lua 5.1](http://www.lua.org/manual/5.1/), [hướng dẫn Lua cơ bản](https://somedudesays.com/2019/07/lua-tutorial-basics/) hoặc [Tutorialspoint Lua](https://www.tutorialspoint.com/lua/).

# <a name="arcs">Tuyến Arcade và nhánh Story Mode</a>

M.U.G.E.N và Ikemen GO mặc định có chế độ Arcade cổ điển với tiến trình tương đối đơn giản, như đấu với một số đối thủ ngẫu nhiên rồi gặp trùm. Thiết lập chuẩn chủ yếu dựa vào tham số nhân vật trong `select.def`, thứ tự đối thủ, các tùy chọn dạng `maxmatches` và quy tắc đội cố định.

Với tuyến Arcade và nhánh Story Mode viết bằng Lua, bạn có thể thiết kế các nội dung sau.

* Tuyến Arcade riêng theo nhân vật.
* Trận đối đầu với đối thủ truyền kiếp.
* Trùm ẩn.
* Tuyến phân nhánh.
* Các trận bắt buộc theo thể thức Single, Simul, Tag hoặc Turns trong cùng một lượt chơi.
* Storyboard riêng trước, giữa hoặc sau các trận.
* Nhánh Story Mode cho phép tác giả xác định chính xác ai do người chơi điều khiển và ai là đối thủ.

Lua có thể đảm nhiệm phần tiến trình này trực tiếp trong engine, thay cho công cụ bên ngoài như [Mugen Story Mode](https://mugen.fandom.com/wiki/Mugen_Story_Mode).

## <a name="arcs_arcade_vs_story">Cách bắt đầu Arcade và Story Mode</a>

Hai loại tuyến dùng chung các hàm hỗ trợ Lua. Chúng khác nhau ở bước khởi động.

Với Arcade, người chơi thường chọn nhân vật, thể thức đội và số người trong đội ở màn chọn. Vì vậy `launchFight{}` thường dùng được các giá trị mặc định của phe người chơi.

Story Mode bỏ qua màn chọn mặc định. Script cần khai báo phe người chơi bằng các đối số của `launchFight` như `p1char`, `p1teammode` và `p1numchars`, tương tự cách khai báo phe đối thủ. Chế độ này cũng không tự chuyển nhân vật sau khi người chơi chọn tiếp tục.

<a name="assigning-a-path"></a>
## <a name="arcs_basics">Khai báo một tuyến</a>

Để gán tuyến Arcade tùy chỉnh, chọn một trong hai cách.

* Trong mục `[Arcade]` của tệp DEF nhân vật, dùng đường dẫn tương đối từ thư mục nhân vật.
* Trong `select.def`, dùng tham số của nhân vật với đường dẫn tương đối từ thư mục game.

Cú pháp:

```ini
arcadepath = path_to_lua_file
```

Khai báo nhánh Story Mode trong mục `[StoryMode]` của `select.def`. Xem tệp `select.def` đi kèm engine để biết ví dụ và các tham số hỗ trợ.

## <a name="arcs_simple_example">Ví dụ tuyến Arcade đơn giản</a>

Ví dụ dưới đây tạo một tuyến kiểu M.U.G.E.N. Tuyến bắt đầu bằng storyboard mở màn, tiếp theo là sáu trận ngẫu nhiên ở nhóm thứ tự 1, một trận ở nhóm 2, một trận ở nhóm 3 và storyboard kết thúc.

```lua
launchStoryboard('chars/kfm/intro.def')

for i = 1, 6 do
	if not launchFight{} then return end
end

if not launchFight{order = 2} then return end
if not launchFight{order = 3, winscreen = true} then return end

launchStoryboard('chars/kfm/ending.def')
setMatchNo(-1)
```

`launchStoryboard` chạy storyboard. `launchFight` bắt đầu trận và trả về `false` khi script nên dừng, ví dụ sau khi thua và bỏ qua lượt tiếp tục hoặc khi luồng chế độ bị ngắt.

`winscreen = true` bật màn thắng hoặc kết quả sau trận. Trong tuyến Arcade riêng, đặt tùy chọn này ở trận cuối nếu muốn hiện kết quả trước storyboard kết thúc.

`setMatchNo(-1)` đánh dấu lượt chơi đã hoàn tất. Gọi hàm này trước khi kết thúc tuyến để engine chạy các bước như chiếu danh đề và thêm điểm cao.

<a name="conditional-fights-and-branching"></a>
## <a name="arcs_conditions">Congruent Fighting và Branching</a>

Lua có thể quyết định những gì xảy ra tiếp theo dựa trên kết quả trận đấu hoặc dữ liệu có sẵn khác. Ví dụ, mã này chỉ gửi người chơi đến một sếp bí mật nếu họ đạt được bảy chiến thắng liên tiếp. Nếu không, nó sử dụng một đối thủ thứ tự 3 bình thường.

```lua
if getConsecutiveWins(1) == 7 then
	if not launchFight{p2char = {"SuaveDude"}} then return end
else
	if not launchFight{order = 3} then return end
end
```

Đối với kiểm tra sau trận đấu đơn giản, các chức năng trợ lý và chức năng Lua trigger thường là đủ. Đối với các điều kiện phức tạp hơn, chẳng hạn như đếm vòng hoàn hảo hoặc cờ câu chuyện tùy chỉnh, lưu trữ dữ liệu cần thiết trong trận đấu. Điều này có thể được thực hiện bằng các biến nhân vật, fvars, bản đồ hoặc mã Lua được thực hiện trong trận đấu thông qua lập luận `lua` của `launchFight`.

Các chức năng Lua trigger như `var`, `fvar` và `map` được liệt kê trong [Lua kích hoạt](#functions_triggers) phần.

<a name="writing-reliable-paths"></a>
## <a name="arcs_reliable_paths">Viết các con đường đáng tin cậy</a>

Một con đường cơ bản có thể hoạt động chỉ với một vài cuộc gọi `launchFight`, nhưng các con đường arcade thực sự nên giải thích các trường hợp cạnh phổ biến.

Đầu tiên, loại trừ đối thủ đặc biệt khỏi các nhóm ngẫu nhiên khi cần thiết. Ví dụ, nếu một đối thủ hoặc sếp có thứ tự tương tự như các nhân vật thông thường, chúng có thể xuất hiện ngẫu nhiên trừ khi loại trừ:

```lua
launchFight{exclude = {"Blanka", "Sakura", "Final Bison"}}
```

Thứ hai, sử dụng `matchNo()` khi kịch bản phải tiếp tục từ điểm chính xác. Điều này quan trọng khi tiếp tục chạy, hoặc khi nhân vật được chọn có thể thay đổi sau khi tiếp tục và nhân vật mới có một con đường arcade khác nhau. Vì tệp Lua được đọc từ đầu, mỗi phần nên kiểm tra xem nó vẫn áp dụng cho số phù hợp hiện tại hay không.

Thứ ba, luôn dừng kịch bản khi `launchFight` trả lại `false`:

```lua
if not launchFight{} then return end
```

Thứ tư, hãy gọi cho `setMatchNo(-1)` khi tuyến đường hoàn toàn được dọn dẹp.

Thứ năm, sử dụng `winscreen = true` về trận chung kết `launchFight` nếu tuyến đường sẽ hiển thị màn hình Win / Results Screen sau trận đấu Lua kịch bản, không phải bởi `arcade.maxmatches`.

## <a name="arcs_example">Example</a>

Ví dụ sau đây tái tạo một tuyến đường kiểu Street Fighter Alpha 3 cho Karin. Nó bao gồm các đối thủ ngẫu nhiên, các trận đấu đối thủ, một cuộc chiến giả mạo buộc và một sếp cuối cùng.

```lua
if matchNo() == 1 and not continued() then
	launchStoryboard('chars/Karin/intro.def')
end

for i = matchNo(), 4 do
	if not launchFight{exclude = {"Blanka", "Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchNo() == 5 then
	if not launchFight{p2char = {"Blanka"}} then return end
end

for i = matchNo(), 8 do
	if not launchFight{exclude = {"Sakura", "Juni", "Juli", "Final Bison"}} then return end
end

if matchNo() == 9 then
	local ok = launchFight{
		p2char = {"Sakura"},
		exclude = {"Juni", "Juli", "Final Bison"}, -- since single mode is not forced
	}
	if not ok then return end
end

if matchNo() == 10 then
	local ok = launchFight{
		p2char = {"Juni", "Juli"},
		p2numchars = 2, -- prevents extra characters being appended by default team size
		p2teammode = "simul",
	}
	if not ok then return end
end

local ok = launchFight{
	p2char = {"Final Bison"},
	p2teammode = "single",
	winscreen = true,
}
if not ok then return end

launchStoryboard('chars/Karin/ending.def')
setMatchNo(-1)
```

Mặc dù điều này có vẻ phức tạp lúc đầu, hầu hết các kịch bản đường dẫn có thể được sử dụng lại giữa các nhân vật chỉ với những thay đổi nhỏ, chẳng hạn như thay thế tên đối thủ hoặc sếp trung.

## <a name="arcs_tips">Tips</a>

* Bắt đầu với một tuyến đường đơn giản, sau đó thêm các nhánh khi các cơ bản hoạt động.
* Giữ tên đối thủ và sếp trong bảng địa phương nếu nhiều nhân vật chia sẻ cấu trúc đường dẫn tương tự.
* Sử dụng `matchNo()` xung quanh storyboards và chiến đấu cố định để một cuộc chạy tiếp tục không lặp lại các sự kiện đã xóa.
* Sử dụng `exclude` để giữ cho các sếp, đối thủ hoặc nhân vật có thể mở khóa khỏi các hồ ngẫu nhiên bình thường.
* Sử dụng `winscreen = true` trong trận đấu cuối cùng nếu tuyến đường sẽ hiển thị màn hình chiến thắng / kết quả.
* Đối với các vòm Chế độ Câu chuyện, rõ ràng chỉ định `p1char` và các tùy chọn p1 liên quan thay vì dựa vào các mặc định màn hình chọn.
* Sử dụng [Các kịch bản khắc phục sự cố](#lua_troubleshooting) khi kiểm tra các điều kiện hoặc dữ liệu phù hợp.

# <a name="lua_unlock"> Content Unlocking</a>

Lua có thể được sử dụng để mở khóa các nhân vật, giai đoạn và chế độ chơi thông qua các tham số `select.def` và screenpack tùy chọn.

<a name="character-unlocking"></a>
## <a name="lua_unlock_characters">Character mở khóa</a>

Các nhân vật ẩn với tham số `hidden` select.def có thể được mở khóa bằng một tham số `unlock` trên cùng một đường.

Mọi thứ sau `unlock =` được coi là mã Lua. Do đó, `unlock` phải là tham số cuối cùng trong dòng. Mã được thực hiện mỗi khi chế độ được khởi động và khi quay trở lại menu chính. Nó nên trả lại một giá trị boolean.

Nếu mã trả lại `true`, nhân vật ẩn trở nên có thể chọn. Nếu nhân vật trước đó đã được mở khóa nhưng điều kiện sau đó trả lại `false`, nhân vật trở nên khóa lại.

<a name="example-unlock-after-clearing-arcade-once"></a>
### Ví dụ: mở khóa sau khi xóa arcade một lần

Khi trò chơi bắt đầu, dữ liệu từ `saves/stats.json` được tải vào một bảng Lua có tên `stats`. Điều kiện sau này mở khóa một nhân vật sau khi chế độ arcade đã được xóa ít nhất một lần:

```lua
stats.modes ~= nil and stats.modes.arcade ~= nil and stats.modes.arcade.clear >= 1
```

Các kiểm tra bảng là cần thiết bởi vì đọc một bảng phụ thiếu sẽ tạo ra lỗi Lua.

<a name="example-hide-from-one-mode"></a>
### Ví dụ: ẩn khỏi một chế độ

Điều kiện này làm cho một nhân vật có sẵn trong tất cả các chế độ ngoại trừ `bossrush`:

```lua
gameMode() ~= "bossrush"
```

<a name="example-allow-unlocks-during-netplay"></a>
### Ví dụ: cho phép mở khóa trong netplay

Trò chơi trực tuyến chỉ gửi đầu vào, vì vậy cả hai người chơi thường nên có cùng một màn hình chọn netplay:

```lua
(--[[ normal unlock condition here ]]) or netPlay()
```

<a name="example-move-complex-logic-to-a-function"></a>
### Ví dụ: chuyển logic phức tạp sang một hàm

Vì các tham số nhân vật được viết trên một dòng trong `select.def`, điều kiện phức tạp dễ duy trì hơn trong một mô-đun bên ngoài:

```lua
-- function declared in an external module
function myUnlockCondition(myArgument)
	-- Any Lua code goes here.
	-- Return true to unlock or false to keep locked.
end
```

Sau đó gọi hàm từ tham số `unlock`.

<a name="stage-unlocking"></a>
## <a name="lua_unlock_stages">Stage mở khóa</a>

Việc mở khóa giai đoạn hoạt động giống như việc mở khóa nhân vật. Đưa ra một tham số `unlock` như là một tham số giai đoạn trong `select.def`. Điều kiện sẽ trả lại `true` khi giai đoạn nên có sẵn.

<a name="game-mode-unlocking"></a>
## <a name="lua_unlock_modes">Game chế độ mở khóa</a>

Các chế độ trò chơi có thể được khóa trong tệp screenpack DEF dưới `[Title Info]` bằng cách sử dụng:

```ini
menu.unlock.<itemname> = lua_condition_here
```

Thay thế `<itemname>` bằng tên mục menu liên quan đến chế độ.

Giá trị được đọc như mã Lua. Nếu tham số bị thiếu hoặc trả về `true`, chế độ là hiển thị. Nếu nó trả lại `false`, chế độ là ẩn.

Không giống như mở khóa nhân vật và sân đấu, mở khóa chế độ trò chơi là thời gian chạy vĩnh viễn.

<a name="external-modules"></a>
# <a name="modules">Các mô-đun bên ngoài</a>

Các kịch bản Lua bên ngoài, được gọi ở đây là các mô-đun, được sử dụng để thêm các tính năng có mã Lua mà không cần sửa đổi trực tiếp các kịch bản được phân phối với engine.

Có ba cách để tải các mô-đun bên ngoài. Các mô-đun được tải sau các kịch bản mặc định, theo thứ tự sau:

1. Bất kỳ tập tin `.lua` nào được đặt trong `external/mods` sẽ được tải tự động, theo thứ tự bảng chữ cái.
2. Lua file paths có thể được thêm qua `Common.Modules` trong config.
3. Một screenpack có thể tải tệp Lua của riêng mình từ `[Files]` bằng cách sử dụng `module = path_to_lua_file`.

Các tệp Lua với tiền tố `-` được bỏ qua trong quá trình tải tự động. Ví dụ, `-module.lua` sẽ không được tải tại khởi động engine. Điều này có thể được sử dụng để giữ một tệp Lua trong `external/mods` mà không cần tải nó tự động khi tệp được dự định để tải thông qua phương pháp khác.

Một thư mục mô-đun cũng có thể chứa một tệp `+system.def`. Nếu có, nó được gắn vào `system.def` chính, cho phép thêm các định nghĩa screenpack từ chính mô-đun.

Sử dụng `+system.def` chỉ cho các tham số engine chính thức được công nhận bởi engine. Đối với các tham số tùy chỉnh mới, hãy ưu tiên một tệp `.def` hoặc `.json` chuyên dụng và tải nó với các chức năng trợ lý Lua nhúng. Điều này giúp các mô-đun tự duy trì và có thể sử dụng lại.

Vì các mô-đun bên ngoài được tải sau khi các kịch bản mặc định, chúng có thể truy cập dữ liệu được khởi tạo bởi các kịch bản công cụ trong khi tránh chỉnh sửa trực tiếp cho các kịch bản đó. Điều này làm cho các mô-đun dễ dàng chia sẻ hơn và ít có khả năng bị ghi lại bởi các bản cập nhật công cụ.

Các mô-đun không được đảm bảo để tiếp tục tương thích giữa các bản phát hành ổn định. Các chức năng, bảng và luồng kịch bản có thể thay đổi theo thời gian. Một mô-đun càng xâm lấn, càng có nhiều khả năng nó bị phá vỡ sau khi cập nhật. Các mô-đun phức tạp thường nên nhắm mục tiêu cho các bản phát hành ổn định thay vì xây dựng hàng đêm.

Bất cứ khi nào có thể, thích [cày](#modules_hook) các phần mở rộng dựa trên hook thường dễ duy trì hơn là thay thế nhiều phần logic mặc định.

Các mô-đun tham chiếu có sẵn ở đây:

[https://github.com/ikemen-engine/modules](https://github.com/ikemen-engine/modules)

Kho lưu trữ này chứa các mô-đun ví dụ, bao gồm cả các mô-đun bổ sung các chế độ trò chơi mới và tính năng chế độ nhóm.

<a name="hook-system"></a>
# <a name="modules_hook">Hook hệ thống</a>

Hệ thống hook cho phép các mô-đun bên ngoài gắn mã vào các điểm được chọn trong các kịch bản Lua mặc định mà không cần chỉnh sửa trực tiếp các kịch bản đó.

Hooks là cách được ưa thích để mở rộng các kịch bản tích hợp. Chúng không đảm bảo tương thích về phía trước, nhưng chúng thường an toàn và dễ duy trì hơn so với chức năng trực tiếp hoặc bảng ghi lại.

Các danh sách móng được xác định bằng tên chuỗi. Một số danh sách được cung cấp theo mặc định bởi engine. Các mô-đun cũng có thể xác định và chạy các danh sách móng tùy chỉnh của riêng họ.

<a name="general-notes"></a>
## <a name="hook_notes">General ghi chú</a>

Chỉ thị hành quyết của Hook nên được coi là không xác định.

Các móng được lưu trữ trong một bảng Lua và lặp lại với `pairs()`, vì vậy các mô-đun không nên dựa vào một móng chạy trước một cái khác trừ khi họ xử lý rõ ràng.

`hook.runFirst()` chỉ được sử dụng với các cái nát được thiết kế để hoạt động như một sự thay thế `nil` nghĩa là "không được xử lý"`nil` giá trị ngừng xử lý và được trả lại cho người gọi.

Nếu một mô-đun cần truy cập vào một vị trí mà hiện không có khả năng kết nối, thường tốt hơn là yêu cầu một hook mới hơn là cố định sửa kịch bản trực tiếp.

<a name="hook-functions"></a>
## <a name="hook_functions">Hook chức năng</a>

### `hook.add`

> Phương thức: `hook.add(list, name, func)`
> Các lập luận cần thiết:
> `list` = tên danh sách dây hook.
> `name` = chuỗi tên mục nhập độc đáo trong danh sách này.
> `func` = chức năng đăng ký.
> Phục hồi: không có

Thêm một chức năng vào danh sách nát.

Nếu một chức năng khác có cùng tên đã tồn tại trong cùng danh sách, nó sẽ được thay thế.

```lua
hook.add("main.f_default", "mymodule_defaults", function()
	main.myflag = true
end)
```

### `hook.run`

> Phương thức: `hook.run(list, ...)`
> Các lập luận cần thiết:
> `list` = tên danh sách dây hook.
> `...` = các lập luận bổ sung được chuyển tiếp cho mỗi hàm trong danh sách.
> Phục hồi: không có

Dạy tất cả các chức năng được đăng ký trong danh sách móng.

Nếu danh sách không tồn tại hoặc trống rỗng, không có gì xảy ra.

```lua
hook.add("main.f_default", "mod_a", function()
	print("A")
end)

hook.add("main.f_default", "mod_b", function()
	print("B")
end)
```

Khi cái móng `main.f_default` được thực hiện, cả hai chức năng đều được gọi.

### `hook.runFirst`

> Phương thức: `hook.runFirst(list, ...)`
> Các lập luận cần thiết:
> `list` = tên danh sách dây hook.
> `...` = các lập luận bổ sung được chuyển đến các hàm trong danh sách.
> Trả lại: giá trị đầu tiên không phải của `nil`, hoặc `nil` nếu không có gì xử lý cuộc gọi.

Runs các chức năng từ một danh sách hook cho đến khi một người trả lại một giá trị không phải `nil`.

Đây là dành cho các điểm nhập cảnh kiểu override.

```lua
hook.add("start.f_selectMode.luaPath", "my_path", function(path)
	if gameMode() == "arcade" then
		return "external/mods/my_module/arcade.lua"
	end
end)
```

Nếu hàm này trả lại một con đường, các cái móng sau trong cùng danh sách sẽ không được gọi.

### `hook.stop`

> Phương thức: `hook.stop(list, name)`
> Các lập luận cần thiết:
> `list` = tên danh sách dây hook.
> `name` = tên cá được đăng ký.
> Phục hồi: không có

Tháo một cái móc khỏi danh sách.

```lua
hook.stop("main.f_default", "mymodule_defaults")
```

Dưới đây là danh sách các điểm nhập hook hiện đang bị lộ bởi các kịch bản mặc định.

## <a name="hook_list_general">General Hooks</a>

### `launchFight`

> Phương thức: `hook.add("launchFight", name, func)`
> Các lập luận quay lại:
> `common` = bảng tạm thời Danh sách chung cho trận đấu này.
> `t` = bảng giải quyết dữ liệu `launchFight()`.
> `data` = bảng tranh luận gốc bàn chuyển cho `launchFight()`.

Được gọi ngay trước `start.f_selectLoading()`/`loadStart()`.

Cái cái nón này có thể thay đổi `common` đó là nơi thích hợp để thêm mỗi trận đấu `Common.*` các mục từ Lua.

```lua
hook.add("launchFight", "my_common_lua", function(common)
	common.lua = common.lua or {}
	table.insert(common.lua, "external/mods/my_module/common.lua")
end)
```

### `launchFight.data`

> Phương thức: `hook.add("launchFight.data", name, func)`
> Các lập luận quay lại:
> `data` = bảng tranh luận gốc bàn chuyển cho `launchFight()`.

Được gọi vào đầu `launchFight()`, trước khi bất kỳ lý lẽ nào của nó được đọc`continued()`), bởi vì các cài đặt phù hợp trước đó được khôi phục thay vào đó.

Cái nát này có thể sửa đổi `data` ở chỗ, ví dụ để đặt các lập luận mà kịch bản gọi bỏ qua.

```lua
hook.add("launchFight.data", "my_team_size", function(data)
    if data.p2numchars == nil and #(data.p2char or {}) == 0 then
        data.p2numchars = math.random(1, 3)
    end
end)
```

### `loop`

> Phương thức: `hook.add("loop", name, func)`
> Nguyên lý quay lại: không có

Được gọi là `global.lua` `loop()`.

### `loop#[gamemode]`

> Phương thức: `hook.add("loop#[gamemode]", name, func)`
> Nguyên lý quay lại: không có

Được gọi là `global.lua` `loop()`, nhưng giới hạn trong chế độ trò chơi hiện tại.

Thay thế `[gamemode]` bằng tên thực tế.

```lua
hook.add("loop#arcade", "my_arcade_logic", function()
	-- code executed only in arcade mode
end)
```

<a name="main-script-hooks"></a>
## <a name="hook_list_main">Màn kịch bản chính </a>

### `main.f_commandLine`

> Phương thức: `hook.add("main.f_commandLine", name, func)`
> Các lập luận quay lại:
> `t` = bảng phân tích nhanh v player.
> `flags` = bảng chỉ huy hàng lệnh raw.
> `t_teamMode` = giá trị chế độ nhóm bảng cho cả hai bên.
> `t_numChars` = kích thước bàn đội cho cả hai bên.
> `t_matchWins` = bảng kết quả thắng.
> `t_params` = bàn thêm `loadStart()` Params sẽ được thêm vào sau.

Gọi trong lệnh nhanh v. thiết lập, trước khi tải bắt đầu.

### `main.f_commandLine.player`

> Phương thức: `hook.add("main.f_commandLine.player", name, func)`
> Các lập luận quay lại:
> `entry` = bảng hiện tại được phân tích vào player.
> `flags` = bảng chỉ huy hàng lệnh raw.
> `num` = số người chơi int từ `-pN`.
> `player` = bên nhóm, `1` hoặc `2`.

Gọi một lần cho mỗi lần phân tích `-pN` Quick-vs nhập.

hữu ích cho các tham số dòng lệnh tùy chỉnh.

### `main.f_default`

> Phương thức: `hook.add("main.f_default", name, func)`
> Nguyên lý quay lại: không có

Được gọi sau khi các mặc định chế độ cơ sở được khởi tạo.

### `main.t_itemname`

> Phương thức: `hook.add("main.t_itemname", name, func)`
> Các lập luận quay lại:
> `t` = bảng menu hiện tại.
> `item` = int chỉ số mục được chọn.

Được gọi từ bộ xử lý chế độ sau khi cài đặt chế độ mặc định.

Sử dụng để kích hoạt hoặc vô hiệu hóa hành vi cụ thể về chế độ thêm từ một module bên ngoài.

### `main.menu.loop`

> Phương thức: `hook.add("main.menu.loop", name, func)`
> Nguyên lý quay lại: không có

Được gọi ở đầu vòng menu chính chia sẻ.

### `menu.menu.loop`

> Phương thức: `hook.add("menu.menu.loop", name, func)`
> Nguyên lý quay lại: không có

Được gọi là lúc bắt đầu các vòng phụ menu ở `menu.lua`.

### `options.menu.loop`

> Phương thức: `hook.add("options.menu.loop", name, func)`
> Nguyên lý quay lại: không có

Được gọi là lúc bắt đầu các vòng phụ menu ở `options.lua`.

### `options.default`

> Phương thức: `hook.add("options.default", name, func)`
> Nguyên lý quay lại: không có

Được gọi sau khi khôi phục các giá trị tùy chọn mặc định.

hữu ích để thiết lập lại các giá trị cấu hình thuộc sở hữu của mô-đun.

### `options.save`

> Phương thức: `hook.add("options.save", name, func)`
> Các lập luận quay lại:
> `reload` = bool liệu lưu thay đổi tùy chọn này sẽ tải lại engine.

Được gọi từ `options.f_saveCfg()` sau khi tập tin cấu hình chính được lưu và trước khi khởi động tải lại.

hữu ích cho các mô-đun lưu trữ các tệp cấu hình riêng của họ và chỉ nên lưu chúng khi người dùng chọn để lưu cài đặt từ menu Tùy chọn.

## <a name="hook_list_select_def">Character / select.def Hooks</a>

### `main.f_addChar.files`

> Phương thức: `hook.add("main.f_addChar.files", name, func)`
> Các lập luận quay lại:
> `char` = bảng dữ liệu nhân vật được thêm vào `main.t_selChars`.

Được gọi sau độ phân giải đường dẫn tập tin mặc định cho một nhân vật mới được thêm vào.

hữu ích để giải quyết các trường tập tin tùy chỉnh.

### `main.selectDef.options`

> Phương thức: `hook.add("main.selectDef.options", name, func)`
> Các lập luận quay lại:
> `t_selOptions` = bàn phân tích select.def bảng lựa chọn.
> `lineCase` = string lowercased phiên bản của đường phân tích.

Gọi cho mỗi dòng `[Options]` trong `select.def`.

hữu ích cho phân tích các tham số module tùy chỉnh.

### `main.selectDef.defaults`

> Phương thức: `hook.add("main.selectDef.defaults", name, func)`
> Các lập luận quay lại:
> `t_selOptions` = bàn phân tích select.def bảng lựa chọn.

Được gọi sau khi các giá trị tùy chọn select.def mặc định được gán.

hữu ích để tiêm các giá trị fallback khi không có tùy chọn tùy chỉnh.

<a name="select-screen--team-menu-hooks"></a>
## <a name="hook_list_select_screen">Select màn hình / nhóm menu hooks</a>

### `start.f_selectScreen`

> Phương thức: `hook.add("start.f_selectScreen", name, func)`
> Nguyên lý quay lại: không có

Được gọi trong vòng lặp màn hình chọn.

### `start.f_selectVersus`

> Phương thức: `hook.add("start.f_selectVersus", name, func)`
> Nguyên lý quay lại: không có

Được gọi trong vòng quay màn hình.

### `start.f_selectReset`

> Phương thức: `hook.add("start.f_selectReset", name, func)`
> Nguyên lý quay lại: không có

Gọi gần cuối `start.f_selectReset()`.

### `start.f_selectReset.side`

> Phương thức: `hook.add("start.f_selectReset.side", name, func)`
> Các lập luận quay lại:
> `side` = bên nhóm, `1` hoặc `2`.
> `hardReset` = bool nếu đây là một cài đặt lại đầy đủ.
> `preserveProgress` = bool liệu tiến độ chế độ có được bảo tồn hay không.
> `state` = bàn `start.p[side]` bàn bên này.

Được gọi một lần cho mỗi bên trong thời gian `start.f_selectReset()`.

Sử dụng điều này để thiết lập lại trạng thái phụ thuộc vào module.

### `start.f_selectChallenger.resume`

> Phương thức: `hook.add("start.f_selectChallenger.resume", name, func)`
> Các lập luận quay lại:
> `resume` = ảnh chụp lại lịch trình sẽ được khôi phục.
> `winnerSide` = Int đội thắng trận đấu đối thủ.
> `challengerState` = Table Challenger chọn snapshot trạng thái.

Cho phép các mô-đun duy trì trạng thái bên chiến thắng bổ sung khi một đối thủ thách thức gián đoạn dòng chảy arcade và điều khiển trở lại chạy tiếp tục.

### `start.f_selectMode.luaPath`

> Phương thức: `hook.add("start.f_selectMode.luaPath", name, func)`
> Các lập luận quay lại:
> `path` = chuỗi hiện tại Lua Path.
> Phục hồi: string hoặc `nil`

Gọi qua `hook.runFirst()`.

Trả lại một chuỗi không phải `nil` để đảo ngược chế độ Lua.

### `start.selectScreen.teamMenu`

> Phương thức: `hook.add("start.selectScreen.teamMenu", name, func)`
> Các lập luận quay lại:
> `side` = bên nhóm, `1` hoặc `2`.
> `list` = menu bảng nhóm đối với mặt này.
> `params` = tên các mục menu nhóm được giải quyết.
> `itemname_order` = bảng giải quyết mục render thứ tự.

Gọi khi xây dựng menu nhóm.

Sử dụng điều này để thêm các mục chế độ nhóm tùy chỉnh.

### `start.f_teamMenu.input`

> Phương thức: `hook.add("start.f_teamMenu.input", name, func)`
> Các lập luận quay lại:
> `side` = bên nhóm, `1` hoặc `2`.
> `t` = menu nhóm bàn.
> `t_cmd` = chủ lệnh bàn cho menu này.
> Phục hồi: bất kỳ giá trị không phải `nil` nếu đầu vào đã được xử lý.

Gọi qua `hook.runFirst()`.

Sử dụng nó để xử lý giá trị left/right tùy chỉnh trên menu nhóm mới.

### `start.f_teamMenu.drawItemValue`

> Phương thức: `hook.add("start.f_teamMenu.drawItemValue", name, func)`
> Các lập luận quay lại:
> `side` = bên nhóm, `1` hoặc `2`.
> `t` = menu nhóm bàn.
> `i` = int chỉ số mục hiện tại.
> `x` = mục số vẽ X offset.
> `y` = mục số vẽ Y bù đắp.
> `valueCfg` = cấu hình giá trị menu bảng nhóm.
> Phục hồi: bất kỳ giá trị nào không phải `nil` nếu vẽ được xử lý.

Gọi qua `hook.runFirst()`.

Sử dụng nó để vẽ biểu tượng hoặc giá trị tùy chỉnh cho mục menu nhóm được xác định theo mô-đun.

### `start.f_teamMenu.confirm`

> Phương thức: `hook.add("start.f_teamMenu.confirm", name, func)`
> Các lập luận quay lại:
> `side` = bên nhóm, `1` hoặc `2`.
> `t` = menu nhóm bàn.
> `t_cmd` = chủ lệnh bàn cho menu này.
> Trở lại: bàn hoặc `nil`.

Gọi qua `hook.runFirst()`.

Trả lại một bảng để bỏ qua logic xác nhận mặc định.

Các trường được công nhận được sao chép vào `start.p[side]`. Trong thực tế, nó thường được sử dụng cho các giá trị như `teamMode`, `numChars` hoặc cờ cụ thể cho mô-đun.

```lua
hook.add("start.f_teamMenu.confirm", "my_mode", function(side, t, t_cmd)
	local cur = t[start.p[side].teamMenu]
	if cur == nil or cur.itemname ~= "mymode" then
		return nil
	end
	return {
		teamMode = cur.mode,
		numChars = 2,
		mymode = true,
	}
end)
```

## <a name="hook_list_loading">Selection / loading hooks</a>

### `start.f_selectMenu.selected`

> Phương thức: `hook.add("start.f_selectMenu.selected", name, func)`
> Các lập luận quay lại:
> `side` = bên nhóm, `1` hoặc `2`.
> `member` = điểm nhượng bộ thành viên nhóm.
> `entry` = bảng mục thành viên mới được chọn.
> `state` = bàn `start.p[side]`.
> `player` = int kiểm soát số người chơi.

Được gọi sau khi một nhân vật được xác nhận trên màn hình chọn.

### `start.launchFight.selected`

> Phương thức: `hook.add("start.launchFight.selected", name, func)`
> Các lập luận quay lại:
> `side` = bên nhóm, `1` hoặc `2`.
> `member` = điểm nhượng bộ thành viên nhóm.
> `entry` = bảng nhập thành viên mới.
> `state` = bàn `start.p[side]`.
> `t` = bảng giải quyết dữ liệu `launchFight()`.

Được gọi sau khi một nhân vật được đưa trực tiếp qua `launchFight()`.

### `start.f_selectLoading.member`

> Phương thức: `hook.add("start.f_selectLoading.member", name, func)`
> Các lập luận quay lại:
> `v` = bàn tải mỗi thành viên.

Được gọi cho mỗi chiến binh được chọn trước khi các căn cứ `loadStart()` được xây dựng.

Đây là cái móc chính cho thiết lập thành viên trước trận đấu. Nó có thể được sử dụng để gán bản đồ, tính năng vượt trội, dữ liệu tấn công, cờ mô-đun và các giá trị khởi động khác.

```lua
hook.add("start.f_selectLoading.member", "my_maps", function(v)
	v.maps = v.maps or {}
	v.maps.myflag = 1
	v.maps.bonuslife = 250
end)
```

Điều này tạo ra `loadStart()` Params như `p1.1.map.myflag=1`.

### `start.f_lifeRecovery`

> Phương thức: `hook.add("start.f_lifeRecovery", name, func)`
> Các lập luận quay lại:
> `lifeMax` = số chiến đấu tối đa cuộc sống.
> `fighter` = Table fighter stats/state Table từ kết quả trận đấu.
> Trở lại: số hoặc `nil`.

Gọi qua `hook.runFirst()`.

Trả lại một giá trị để thay thế công thức phục hồi thời gian giữa các trận đấu mặc định `nil` để duy trì hành vi mặc định.

<a name="post-match-screen-hooks"></a>
## <a name="hook_list_post_match"> Post-chúng màn hình phù hợp</a>

### `game.result_init`

> Phương thức: `hook.add("game.result_init", name, func)`
> Nguyên lý quay lại: không có

Được gọi trên khung đầu tiên của màn hình thắng / kết quả.

### `game.result`

> Phương thức: `hook.add("game.result", name, func)`
> Nguyên lý quay lại: không có

Được gọi từ khung thứ hai trở đi trên màn hình thắng / kết quả.

### `game.victory_init`

> Phương thức: `hook.add("game.victory_init", name, func)`
> Nguyên lý quay lại: không có

Được gọi trên khung hình đầu tiên của màn hình chiến thắng.

### `game.victory`

> Phương thức: `hook.add("game.victory", name, func)`
> Nguyên lý quay lại: không có

Được gọi từ khung hình thứ hai và tiếp theo trên màn hình chiến thắng.

### `game.continue_init`

> Phương thức: `hook.add("game.continue_init", name, func)`
> Nguyên lý quay lại: không có

Được gọi trên khung hình đầu tiên của màn hình tiếp tục.

### `game.continue`

> Phương thức: `hook.add("game.continue", name, func)`
> Nguyên lý quay lại: không có

Được gọi từ khung thứ hai và tiếp theo trên màn hình tiếp tục.

### `game.hiscore_init`

> Phương thức: `hook.add("game.hiscore_init", name, func)`
> Nguyên lý quay lại: không có

Được gọi trên khung hình đầu tiên của màn hình của anh ấy.

### `game.hiscore`

> Phương thức: `hook.add("game.hiscore", name, func)`
> Nguyên lý quay lại: không có

Được gọi từ khung hình thứ hai và tiếp theo trên màn hình lõi của nó.

### `game.challenger_init`

> Phương thức: `hook.add("game.challenger_init", name, func)`
> Nguyên lý quay lại: không có

Được gọi trên khung hình đầu tiên của màn hình thử thách.

### `game.challenger`

> Phương thức: `hook.add("game.challenger", name, func)`
> Nguyên lý quay lại: không có

Được gọi từ khung hình thứ hai và tiếp theo trên màn hình thử thách.

# <a name="functions">Hàm</a>

Phần này ghi lại các chức năng trợ lý Lua có sẵn cho kịch bản, mô-đun và các tệp chế độ tùy chỉnh.

<a name="arcade--story-helper-functions"></a>
## <a name="arcs_functions">Arcade / Story Assistant chức năng</a>

Những trợ lý được làm sẵn này là dành cho Arcade Paths và Story Mode.

### <a name="functions_launchfight"></a><a name="arcs_functions_launchfight">`launchFight`</a>

> Phương thức: `launchFight{args}`
> Các lập luận cần thiết: không có
> Trả về: bool. Trả lại `false` nếu việc thực hiện kịch bản Lua tiếp tục dừng lại, dựa trên các tham số chức năng và kết quả phù hợp. Nếu không trả lại `true`.

Các lập luận tùy chọn:

**continue** = bool
Quyết định liệu nhân vật có thể tiếp tục và đánh lại sau một trận đấu bị mất hoặc rút ra. Nếu `false`, màn hình tiếp tục được bỏ qua và Lua tiếp tục thực hiện kịch bản. Điều này có thể hữu ích cho việc phân nhánh các câu chuyện về thất bại.

* path arcade mặc định: `true`
* chế độ câu chuyện mặc định: `true`

**quickcontinue** = bool
Quyết định liệu người chơi có thể chọn một nhân vật mới sau màn hình tiếp tục. Nếu `false`, trận trả lại sử dụng cùng một nhân vật.

* path arcade mặc định: thừa kế từ các tùy chọn
* chế độ câu chuyện mặc định: `true`, bất kể các tùy chọn, bởi vì màn hình chọn bị vô hiệu trong chế độ Câu chuyện

** trật tự** = int
Giới hạn sự lựa chọn đối thủ ngẫu nhiên cho các ký tự với thứ tự này.

* path arcade mặc định: `1`
* chế độ câu chuyện mặc định: `1`

**p1char** = bảng
Danh sách các ký tự để gán cho p1 bên nhóm. Tên hoặc con đường của ký tự nên là chuỗi.

* path arcade mặc định: các nhân vật được chọn trên màn hình chọn
* chế độ câu chuyện mặc định: các nhân vật được gán trước đây

**p1pal** = int hoặc bảng
* Nếu nó là một int, nó buộc một bảng màu cụ thể cho toàn bộ đội bên 1.
* Nếu đó là một bàn, nó buộc một bảng cho mỗi thành viên theo thứ tự, i.e.

**p1numchars** = int
Đội p1 lực lượng.

* path arcade mặc định: kích thước nhóm được chọn trên màn hình chọn, nhưng không dưới số `p1char`
* chế độ câu chuyện mặc định: ít nhất `1`, nhưng không ít hơn `p1char` đếm

**p1numratio** = bảng
Danh sách các cài đặt tỷ lệ, từ 1 đến 4, để gán cho các ký tự bên nhóm p1 khi chế độ nhóm quay được chọn.

Ví dụ cho ba cầu thủ:

```lua
p1numratio = {1, 1, 2}
```

* path arcade mặc định: giống như tỷ lệ được chọn trên màn hình chọn, không được gán khác
* mode câu chuyện mặc định: không được gán

**p1teammode** = chuỗi
Đưa chế độ nhóm p1: `single`, `simul`, `tag` hoặc `turns`.

* path arcade mặc định: chế độ nhóm được chọn trên màn hình chọn
* chế độ câu chuyện mặc định: `single`

**p1rounds** = int
Số vòng p1 phải thua để được coi là bị đánh bại.

* path arcade mặc định: thừa kế từ các tùy chọn
* chế độ truyện mặc định: thừa hưởng từ các tùy chọn

**p1orderselect** = bool
Quyết định liệu p1 có thể chuyển đổi [trình tự nhóm](Miscellaneous-info.md#orderselect).

* path arcade mặc định: `true`
* chế độ câu chuyện mặc định: `false`

**p2char** = bảng
Danh sách các nhân vật để gán cho p2 bên nhóm. Tên nhân vật hoặc con đường phải là chuỗi.

* path arcade mặc định: các ký tự ngẫu nhiên với `order` được chọn, lên đến kích thước nhóm được chọn trên màn hình chọn
* chế độ câu chuyện mặc định: một ký tự ngẫu nhiên với `order` được chọn

**p2pal** = int hoặc bảng
* Nếu nó là một int, nó buộc một bảng màu cụ thể cho toàn bộ đội bên 2.
* Nếu đó là một bàn, nó buộc một bảng cho mỗi thành viên theo thứ tự, i.e.

**p2numchars** = int
Đội P2 lực lượng.

* path arcade mặc định: kích thước nhóm được chọn trên màn hình chọn, nhưng không dưới số `p2char`
* chế độ câu chuyện mặc định: ít nhất `1`, nhưng không ít hơn `p2char` đếm

**p2numratio** = bảng
Danh sách các cài đặt tỷ lệ, từ 1 đến 4, để gán cho các ký tự bên nhóm p2 khi chế độ nhóm quay được chọn.

* path arcade mặc định: theo cài đặt `arcade.ratiomatches` select.def trong arcade, nếu được chọn; không được gán khác
* mode câu chuyện mặc định: không được gán

**p2teammode** = chuỗi
Đưa chế độ nhóm p2: `single`, `simul`, `tag` hoặc `turns`.

* path arcade mặc định: chế độ nhóm được chọn trên màn hình chọn
* chế độ câu chuyện mặc định: `single`

**p2round** = int
Số đạn p2 phải thua để được coi là bị đánh bại.

* path arcade mặc định: vòng được gán như parameter select.def, hoặc thừa kế từ các tùy chọn
* chế độ truyện mặc định: thừa hưởng từ các tùy chọn

**p2orderselect** = bool
Quyết định liệu p2 có thể chuyển đổi [trình tự nhóm](Miscellaneous-info.md#orderselect).

* path arcade mặc định: `true`
* chế độ câu chuyện mặc định: `false`

** loại trừ** = bảng
Danh sách các nhân vật để loại trừ từ sự lựa chọn ngẫu nhiên cho trận đấu này. Các nhân vật vẫn có sẵn trong cuộc gọi `launchFight` tiếp theo.

* path arcade mặc định: danh sách trống
* chế độ câu chuyện mặc định: danh sách trống

** âm nhạc** = bàn
Âm nhạc được sử dụng vào đầu vòng. Dòng đường dẫn có thể tùy chọn được theo sau bởi khối lượng, loopstart và các giá trị loopend.

```lua
music = {"sound/theme.mp3", 100, 0, 0}
```

* path arcade mặc định: âm nhạc được gán như parameter select.def, hoặc âm nhạc giai đoạn mặc định
* chế độ câu chuyện mặc định: âm nhạc giai đoạn mặc định

**round<roundno>.music** = bàn
Âm nhạc được sử dụng ở đầu một vòng cụ thể `<roundno>` một phần của chìa khóa quyết định vòng.

```lua
["round2.music"] = {"sound/round2.mp3", 100, 0, 0}
```

* path arcade mặc định: âm nhạc được gán như parameter select.def, hoặc âm nhạc giai đoạn mặc định
* chế độ câu chuyện mặc định: âm nhạc giai đoạn mặc định

*final.music* = bàn
Âm nhạc được sử dụng vào đầu vòng cuối cùng.

* path arcade mặc định: âm nhạc được gán như parameter select.def, hoặc âm nhạc giai đoạn mặc định
* chế độ câu chuyện mặc định: âm nhạc giai đoạn mặc định

*life.music* = bàn
Âm nhạc được sử dụng khi nhân vật kiểm soát của người chơi có tuổi thọ thấp trong vòng quyết định DEF hồ sơ.

* path arcade mặc định: âm nhạc được gán như parameter select.def, hoặc âm nhạc giai đoạn mặc định
* chế độ câu chuyện mặc định: âm nhạc giai đoạn mặc định

*victory.music* = bàn
Âm nhạc bắt đầu sau khi nhân vật ghi điểm vòng cuối cùng của K.O và tiếp tục qua màn hình chiến thắng.

* path arcade mặc định: âm nhạc được gán như parameter select.def, hoặc âm nhạc giai đoạn mặc định
* chế độ câu chuyện mặc định: âm nhạc giai đoạn mặc định

** giai đoạn** = chuỗi
Đường đến sân đấu được sử dụng trong trận đấu này.

* path arcade mặc định: giai đoạn được gán như parameter select.def, hoặc ngẫu nhiên
* chế độ câu chuyện mặc định: ngẫu nhiên

**ai** = nổi
Cung cấp AI từ 1 đến 8, bất kể khó khăn và cài đặt của AI.

* path arcade mặc định: AI được gán như là tham số select.def, hoặc giá trị sau cài đặt ramping AI
* chế độ truyện mặc định: thừa hưởng từ các tùy chọn

** thời gian** = int
Thổi lại vòng thời gian, trong vài giây, cho trận đấu này.

* path arcade mặc định: thừa kế từ các tùy chọn, điều chỉnh theo kích thước nhóm thẻ
* chế độ câu chuyện mặc định: thừa kế từ các tùy chọn, điều chỉnh theo kích thước nhóm thẻ

**vsscreen** = bool
Quyết định xem màn hình chống lại sẽ được hiển thị trước trận đấu hay không.

* path arcade mặc định: `true`
* chế độ câu chuyện mặc định: `false`

** màn hình chiến thắng** = bool
Quyết định liệu màn hình chiến thắng sẽ được hiển thị sau trận đấu hay không.

* path arcade mặc định: `true`
* chế độ câu chuyện mặc định: `false`

**lua** = dây
Lua code thực hiện mỗi khung trong khi kết hợp. ví dụ, điều này có thể gọi một chức năng tùy chỉnh mà lưu trữ phù hợp dữ liệu thu thập thông qua các chức năng Lua trigger.

Ví dụ:

```lua
launchFight{
	p2char = {"Juni", "Juli"},
	p2numchars = 2,
	p2teammode = "simul",
	p2rounds = 1,
	time = 60,
	stage = "stages/dolls.def",
	["victory.music"] = {"sound/kfm.mp3", 100, 0, 0}
}
```

### <a name="arcs_functions_launchstoryboard">`launchStoryboard`</a>

> Phương thức: `launchStoryboard(path)`
> Các lập luận cần thiết: con đường của storyboard để thực hiện.
> Trở lại: bool. Trở lại `false` nếu storyboard không tồn tại, nếu không `true`.

Ví dụ:

```lua
launchStoryboard('chars/kfm/intro.def')
```

<a name="embedded-functions"></a>
## <a name="functions_embedded">Công cụ được nhúng vào </a>

Dưới đây là các chức năng Lua nhúng được công cụ phơi bày.

`*` đánh dấu một tham số tùy chọn.

### `addChar`

```lua
addChar(defpath, params)
```

Thêm một định nghĩa ký tự vào màn hình chọn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `defpath` | `string` | Path to the character `.def` file (bản đối với `chars/` hoặc tuyệt đối). |
| 2 | `params`* | `string` | Tùy chọn. Dòng tham số phân chia dấu ngoặc tùy chọn (từ select.def) |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` nếu nhân vật được thêm thành công, `false` nếu không. |

### `addHotkey`

```lua
addHotkey(key, ctrl, alt, shift, allowDuringPause, debugOnly, script)
```

Đăng ký một đường tắt phím toàn cầu chạy mã Lua.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `key` | `string` | Tên khóa được sử dụng bởi engine (ví dụ `"F1"`, `"C"`, vv). |
| 2 | `ctrl`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, Ctrl phải được giữ. |
| 3 | `alt`* | `boolean` | - `false`, nếu là `true`, phải giữ chìa khóa Alt. |
| 4 | `shift`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, chìa khóa Shift phải được giữ. |
| 5 | `allowDuringPause`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, chìa khóa nóng cũng hoạt động trong khi trò chơi dừng lại. |
| 6 | `debugOnly`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, chìa khóa nóng được coi là một debug khóa và chỉ hoạt động khi debug nhập được phép. |
| 7 | `script` | `string` | Lua mã để thực hiện khi tắt đường. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` nếu đường tắt đã được đăng ký, `false` nếu tên khóa không hợp lệ. |

### `addStage`

```lua
addStage(defpath, params)
```

Thêm một định nghĩa giai đoạn vào màn hình chọn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `defpath` | `string` | Path to the stage `.def` file (bản đối với `stages/` hoặc tuyệt đối). |
| 2 | `params`* | `string` | Tùy chọn. Dòng tham số phân chia dấu ngoặc tùy chọn (từ select.def) |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` nếu sân đấu được thêm thành công, `false` nếu không. |

### `animAddPos`

```lua
animAddPos(anim, dx, dy)
```

Thêm một ofset vào vị trí hiện tại của một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `dx` | `float32` | Tháo dỡ để thêm trên trục X. |
| 3 | `dy` | `float32` | Tháo dỡ để thêm trên trục Y. |

### `animApplyVel`

```lua
animApplyVel(target, source)
```

Sao chép các thông số tốc độ từ một hoạt hình sang một khác.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `target` | `Anim` | Mục tiêu hoạt hình dữ liệu người dùng để sửa đổi. |
| 2 | `source` | `Anim` | Nguồn hoạt hình dữ liệu người dùng có cài đặt velocity/accel được sao chép. |

### `animCopy`

```lua
animCopy(anim)
```

Tạo một bản sao với trạng thái hoạt hình độc lập, bản đồ bảng màu và PalFX. Các kết cấu hình ảnh và màu sắc bảng màu vẫn được chia sẻ; sử dụng `animPaletteCopy` để làm cho các màu sắc bảng màu độc lập cũng như.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `copy` | `Anim\|nil` | Dữ liệu người dùng mới của `Anim` chứa bản sao của `anim`, hoặc `nil` nếu `anim` là `nil`. |

### `animDebug`

```lua
animDebug(anim, prefix)
```

Bác in thông tin debug về một hoạt hình lên máy.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `prefix`* | `string` | Tự chọn, tự chọn chữ trước được in trước thông tin debug. |

### `animDraw`

```lua
animDraw(anim, layer)
```

Hình vẽ xếp hàng của một hoạt hình trên một lớp render.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `layer`* | `int16` | Tùy chọn. Chỉ số lớp render; nếu bỏ qua, `layerno` của hoạt hình được sử dụng. |

### `animGetLength`

```lua
animGetLength(anim)
```

Nhận thông tin về thời gian cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `length` | `int32` | Độ dài hoạt hình hiệu quả trong kẹp (như `Anim.GetLength()` trả lại). |
| `totaltime` | `int32` | Vùng `totaltime` thô từ `Animation` bên dưới. |

### `animGetPreloadedCharData`

```lua
animGetPreloadedCharData(charRef, group, number, keepLoop)
```

Nhận được một hoạt hình nhân vật trước tải bởi group/number. Sprite

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |
| 2 | `group` | `int32` | Số nhóm Sprite. |
| 3 | `number` | `int32` | Số nước hoa. |
| 4 | `keepLoop`* | `boolean` | Tùy chọn. `true`Nếu.. `true`, giữ thời gian vòng lặp ban đầu `false` và hoạt hình của `totaltime` bằng nhau `looptime`, chuyển đổi nó thành một vòng lặp vô hạn (`totaltime = -1`, `looptime = 0`). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `anim` | `Anim\|nil` | Một `Anim` mới sử dụng dữ liệu bao bì hoạt hình được tải trước, hoặc `nil` nếu không có hoạt hình phù hợp tồn tại. |

### `animGetPreloadedStageData`

```lua
animGetPreloadedStageData(stageRef, group, number, keepLoop)
```

Nhận một hoạt hình sân đấu được tải trước bởi group/number. Sprite

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stageRef` | `int` | Các giá trị tích cực là các khe sân 1 dựa trên. `0` là vị trí ngẫu nhiên. |
| 2 | `group` | `int32` | Số nhóm Sprite. |
| 3 | `number` | `int32` | Số nước hoa. |
| 4 | `keepLoop`* | `boolean` | Tùy chọn. `true`Nếu.. `true`, giữ thời gian vòng lặp ban đầu `false` và hoạt hình của `totaltime` bằng nhau `looptime`, chuyển đổi nó thành một vòng lặp vô hạn (`totaltime = -1`, `looptime = 0`). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `anim` | `Anim\|nil` | Một `Anim` mới sử dụng dữ liệu bao bì hoạt hình được tải trước, hoặc `nil` nếu không có hoạt hình phù hợp tồn tại. |

### `animGetSpriteInfo`

```lua
animGetSpriteInfo(anim, group, number)
```

Nhận thông tin về một sprite được sử dụng bởi một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `group`* | `uint16` | Tự chọn, số nhóm sprite rõ ràng. |
| 3 | `number`* | `uint16` | Số sprite rõ ràng. Chúng chỉ được sử dụng khi cả `group` và `number` đều được cung cấp; nếu không, số sprite hiện tại của hoạt hình được sử dụng. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `info` | `table\|nil` | Bảng với: <br>- `Group` (uint16) số nhóm sprite<br>- `Number` (uint16) số sprite<br>- `Size` (uint16[2]) `{width, height}`<br>- `Offset` (int16[2]) `{x, y}`<br>- `palidx` (int) chỉ số bảng màu được sử dụng cho sprite này, <br> `nil` nếu không có sprite. |

### `animLoadPalettes`

```lua
animLoadPalettes(anim, param)
```

Load palette cho tập tin sprite cơ bản của một hoạt hình, nếu sử dụng palette được bật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `param` | `int` | Các tham số bảng được chuyển đến `loadActPalettes` (tầm nghĩa cụ thể cho engine). |

### `animNew`

```lua
animNew(sff, actOrAnim)
```

Tạo một hoạt hình mới từ một tập tin sprite và định nghĩa hành động.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `sff`* | `Sff` | Nếu bỏ qua hoặc không hợp lệ, một SFF trống mới được tạo ra bên trong. |
| 2 | `actOrAnim` | `string\|Animation` | Hoặc:<br>- một string định nghĩa của hoạt hình để tải, hoặc<br>- một `Animation` dữ liệu người dùng (ví dụ từ `motif.AnimTable[...]`). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `anim` | `Anim` | Dữ liệu người dùng hoạt hình mới tạo. |

### `animPaletteCopy` (nightly build only)

```lua
animPaletteCopy(anim)
```

Làm cho các dữ liệu palette của một hoạt hình độc lập với các trường hợp khác.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `anim` | `Anim\|nil` | cùng dữ liệu người dùng, hoặc `nil` nếu không có hoạt hình hợp lệ tồn tại. sao chép bảng màu, bản đồ và bộ nhớ cache mà không thay đổi phát hoặc PalFX. Các cuộc gọi `animPaletteSet` tiếp theo chỉ ảnh hưởng đến dữ liệu bảng màu của ví dụ này. |

### `animPaletteGet`

```lua
animPaletteGet(anim, paletteId)
```

Hãy lấy một palette từ một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `paletteId` | `int` | Chỉ số palette dựa trên 1. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `palette` | `table` | Bảng giống như hàng với mỗi mục là `{r, g, b, a}`. |

### `animPaletteSet`

```lua
animPaletteSet(anim, paletteId, palette)
```

Đặt màu sắc trong một bảng hình ảnh hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `paletteId` | `int` | Chỉ số palette dựa trên 1. |
| 3 | `palette` | `table` | Bảng giống như hàng với mỗi mục là `{r, g, b, a}`. |

### `animPrepare`

```lua
animPrepare(anim)
```

Chuẩn bị một hoạt hình để mỗi nhân vật có thể áp dụng bảng màu riêng của mình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng nguồn hoạt hình. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `preparedAnim` | `Anim` | Hoặc là một bản sao với dữ liệu palette được điều chỉnh (khi sử dụng palette được bật) hoặc `anim` gốc khi xử lý palette bị vô hiệu hóa. |

### `animReset`

```lua
animReset(anim, parts)
```

Đặt lại một hoạt hình vào trạng thái ban đầu, hoàn toàn hoặc một phần.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `parts`* | `table` | Tùy chọn.<br> Nếu bị bỏ qua hoặc `nil`, đặt lại tất cả mọi thứ. Nếu được cung cấp, phải là một bảng chuỗi giống như mảng, mỗi một trong số: <br>- `"anim"`: đặt lại vị trí `Animation`<br>- `"pos"`: đặt lại vị trí ban đầu Offset<br>- `"scale"`: đặt lại quy mô đến các giá trị ban đầu<br>- `"window"`: đặt lại cửa sổ cắt lên giá trị ban đầu<br>- `"velocity"`: đặt lại tốc độ đến giá trị ban đầu<br>- `"palfx"`: clear PalFX |

### `animSetAccel`

```lua
animSetAccel(anim, ax, ay)
```

Set gravity/acceleration áp dụng cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `ax` | `float32` | Tăng tốc ngang. |
| 3 | `ay` | `float32` | Tốc độ tăng tốc. |

### `animSetAlpha`

```lua
animSetAlpha(anim, src, dst)
```

Đặt sự pha trộn alpha cho một hoạt hình. Một yếu tố nguồn 0 hoặc nhiều hơn sử dụng sự pha trộn phụ gia; -1 khôi phục sự pha trộn của hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `src` | `int16` | Nguyên nhân alpha nguồn (0 ⁇ 256), hoặc -1 để sử dụng sự pha trộn của hoạt hình. |
| 3 | `dst` | `int16` | Hàm alpha điểm đến (0 ⁇ 256), bị bỏ qua khi src là -1. |

### `animSetAngle`

```lua
animSetAngle(anim, angle)
```

Đặt góc quay cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `angle` | `float32` | góc quay. |

### `animSetAnimation`

```lua
animSetAnimation(anim, actOrAnim)
```

Thay thế dữ liệu `Animation` của một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Animation dữ liệu người dùng để sửa đổi. |
| 2 | `actOrAnim` | `string\|Animation` | Hoặc:<br>- một string định nghĩa của hoạt hình để tải, hoặc<br>- một `Animation` dữ liệu người dùng (ví dụ từ `motif.AnimTable[...]`). |

### `animSetColorKey`

```lua
animSetColorKey(anim, index)
```

Thiết lập phím màu sắc (tín chỉ minh bạch) được sử dụng bởi một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `index` | `int16` | Chỉ số bảng được sử dụng như là khóa minh bạch. |

### `animSetColorPalette`

```lua
animSetColorPalette(anim, paletteId)
```

Thay đổi bản đồ bảng màu hoạt động cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `paletteId` | `int` | Định dạng bảng dựa trên 1 để lập bản đồ. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `anim` | `Anim` | cùng dữ liệu sử dụng hoạt hình (đối với chuỗi). |

### `animSetFacing`

```lua
animSetFacing(anim, facing)
```

Đặt mặt (vượt ngang) của một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `facing` | `float32` | Đối mặt với nhân nhân, thường là `1` hoặc `-1`. |

### `animSetFocalLength`

```lua
animSetFocalLength(anim, fLength)
```

Thiết lập độ dài trọng tâm được sử dụng cho chiếu góc nhìn trên một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `fLength` | `float32` | Giá trị độ dài trọng tâm. |

### `animSetFriction`

```lua
animSetFriction(anim, fx, fy)
```

Thiết lập sự soá áp dụng cho tốc độ của một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `fx` | `float32` | Trật thẳng ngang. |
| 3 | `fy` | `float32` | Tránh thẳng đứng. |

### `animSetLayerno`

```lua
animSetLayerno(anim, layer)
```

Thiết lập lớp hiển thị được sử dụng bởi một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `layer` | `int16` | Layer index để vẽ hình ảnh này trên. |

### `animSetLocalcoord`

```lua
animSetLocalcoord(anim, width, height)
```

Thiết lập hệ thống phối hợp địa phương cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `width` | `float32` | Độ rộng các phối hợp địa phương. |
| 3 | `height` | `float32` | Độ cao phối hợp địa phương. |

### `animSetMaxDist`

```lua
animSetMaxDist(anim, maxX, maxY)
```

Đặt khoảng cách vẽ tối đa (các giới cắt) cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `maxX` | `float32` | Khoảng cách ngang tối đa. |
| 3 | `maxY` | `float32` | Khoảng cách dọc tối đa. |

### `animSetPalFX`

```lua
animSetPalFX(anim, palfx)
```

Thiết lập các hiệu ứng bảng màu cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `palfx` | `table` | Bảng các trường hiệu ứng palette:<br>- `time` (int32): thời gian ở côn trùng<br>- `add` (bảng int32[3]): chất phụ gia RGB các thành phần<br>- `mul` (bảng int32[3]): nhân RGB các thành phần<br>- `sinadd` (bảng int32[4]): cộng hình âm đạo `{r, g, b, period}`; dấu hiệu chuyển đổi thời gian âm<br>- `sinmul` (bảng int32[4]): mô hình chân lưng `{r, g, b, period}`; dấu hiệu chuyển đổi thời gian âm<br>- `sincolor` (bảng int32 [2]): thay đổi màu sắc hình âm đạo `{amount, period}`<br>- `sinhue` (bảng int32 [2]): thay đổi màu sắc hình âm đạo `{amount, period}`<br>- `sinscroll` (bảng int32[2]): cuộn độ sáng hình âm đạo `{amount, period}`<br>- `waveform` (string): hình dạng sóng của các trường lỗi: `"sine"` (được mặc định), `"saw"`, `"triangle"` hoặc `"square"`<br>- `invertall` (int32): được đặt vào `1` để đảo ngược tất cả màu sắc<br>- `invertblend` (int32): chỉ số chế độ hỗn hợp đảo ngược<br>- `color` (float32): yếu tố bão hòa màu sắc (`0–256` được quy mô đến `0.0–1.0`)<br>- `hue` (float32): yếu tố điều chỉnh màu sắc (`0–256` được quy mô đến `0.0–0.5`)<br>- `scroll` (float32): sự thay đổi độ sáng từ ánh sáng đến bóng tối (`256` là một vòng hoàn toàn) |

### `animSetPos`

```lua
animSetPos(anim, x, y)
```

Đặt vị trí hoạt hình, tùy chọn chỉ vượt qua một trục.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `x`* | `float32` | Tùy chọn. vị trí X mới; nếu bỏ qua, X đầu tiên được sử dụng. |
| 3 | `y`* | `float32` | Tùy chọn. vị trí Y mới; nếu bỏ qua, thay thế Y ban đầu được sử dụng. |

### `animSetProjection`

```lua
animSetProjection(anim, projection)
```

Đặt chế độ chiếu cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `projection` | `int32\|string` | Chế độ chiếu. Có thể là một liên tục engine số, hoặc một trong: <br>- `"orthographic"`<br>- `"perspective"`<br>- `"perspective2"` |

### `animSetScale`

```lua
animSetScale(anim, sx, sy)
```

Đặt quy mô của một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `sx` | `float32` | Nhân tố quy mô ngang. |
| 3 | `sy` | `float32` | Nhân tố quy mô dọc. |

### `animSetTile`

```lua
animSetTile(anim, tileX, tileY, spacingX, spacingY)
```

Thiết lập các tấm cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `tileX` | `boolean` | Nếu là `true`, làm gạch ngang. |
| 3 | `tileY` | `boolean` | Nếu là `true`, tay thẳng đứng. |
| 4 | `spacingX`* | `int32` | Tùy chọn, cách nhau ngang bằng pixel. |
| 5 | `spacingY`* | `int32` | Tùy chọn. Khoảng cách gạch dọc theo pixel (được mặc định với `spacingX` nếu bị bỏ qua). |

### `animSetTrans` (nightly build only)

```lua
animSetTrans(anim, trans, src, dst)
```

Thiết lập hỗn hợp cho một hoạt hình, như với trans và alpha trong nền sân đấu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `trans` | `string` | `default`, `none`, `add`, `add1`, `addalpha`, `sub` hay `subadd`. |
| 3 | `src`* | `int32` | Tùy chọn. Source alpha factor (0 ⁇ 255). Tránh sử dụng mặc định trans. |
| 4 | `dst`* | `int32` | Tùy chọn. Tỷ số alpha điểm đến (0 ⁇ 255). |

### `animSetVelocity`

```lua
animSetVelocity(anim, vx, vy)
```

Đặt tốc độ cơ sở của một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `vx` | `float32` | Tốc độ ngang. |
| 3 | `vy` | `float32` | Tốc độ dọc. |

### `animSetWindow`

```lua
animSetWindow(anim, x1, y1, x2, y2)
```

Đặt cửa sổ cắt cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `x1` | `float32` | Khối hợp bên trái của cửa sổ cắt. |
| 3 | `y1` | `float32` | Điểm liên kết trên cùng của cửa sổ cắt. |
| 4 | `x2` | `float32` | Xích hợp phải của cửa sổ cắt. |
| 5 | `y2` | `float32` | Điểm liên kết dưới cùng của cửa sổ cắt. |

### `animSetXAngle`

```lua
animSetXAngle(anim, xangle)
```

Đặt góc quay xung quanh trục X cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `xangle` | `float32` | góc xoay của trục X (đơn vị cụ thể cho engine, thường là độ). |

### `animSetXShear`

```lua
animSetXShear(anim, shear)
```

Đặt yếu tố cắt X được áp dụng khi vẽ một hình ảnh hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `shear` | `float32` | Tỷ lệ cắt x. |

### `animSetYAngle`

```lua
animSetYAngle(anim, yangle)
```

Đặt góc quay xung quanh trục Y cho một hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `yangle` | `float32` | Vòng quay trục Y. |

### `animUpdate`

```lua
animUpdate(anim, force)
```

Tiến bộ hoạt hình một lần. Theo mặc định, chỉ có cuộc gọi đầu tiên mỗi khung tiến bộ hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `anim` | `Anim` | Dữ liệu người dùng hoạt hình. |
| 2 | `force`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, tiến bộ hoạt hình ngay cả khi nó đã được cập nhật khung hình này. |

### `batchDraw`

```lua
batchDraw(batch)
```

Đặt hàng vẽ nhiều hoạt hình trong một cuộc gọi.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `batch` | `table` | Bảng giống như hàng của các mục vẽ. Mỗi mục là một bảng:<br>- `anim` (Anim) dữ liệu người dùng hoạt hình<br>- `x` (float32) X<br>- `y` (float32) Vị trí Y<br>- `facing` (float32) đối mặt với nhân số (thường là `1` hoặc `-1`)<br>- `scale` (bảng float32[2], tùy chọn) `{sx, sy}` tỷ lệ vượt trục<br>- `xshear` (float32, tùy chọn) X cắt bỏ<br>- `angle` (float32, tùy chọn) góc quay vượt trội<br>- `xangle` (float32, tùy chọn) Đường quay trục X<br>- `yangle` (float32, tùy chọn) Vị trí xoay trục Y<br>- `projection` (int32\ tải, tùy chọn) dự đoán vượt trội; chấp nhận một số<br>liên tục engine hoặc `"orthographic"`, `"perspective"`, `"perspective2"`<br>- `focallength` (float32, tùy chọn) độ dài trọng tâm<br>- `layerno` (int16, tùy chọn) layer override; mặc định để `anim.layerno` |

### `bgDebug`

```lua
bgDebug(bg, prefix)
```

In thông tin debug về một định nghĩa nền.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `bg` | `BGDef` | Dữ liệu người dùng định nghĩa nền. |
| 2 | `prefix`* | `string` | Tự chọn, tự chọn chữ trước được in trước thông tin debug. |

### `bgDraw`

```lua
bgDraw(bg, layer, x, y, scale)
```

Quay vẽ một định nghĩa nền.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `bg` | `BGDef` | Dữ liệu người dùng định nghĩa nền. |
| 2 | `layer`* | `int32` | Cấp: `0`, `0` là lớp sau, `1` là lớp trước. |
| 3 | `x`* | `float32` | Tự chọn. Theo mặc định: `0`. Global X offset được áp dụng khi vẽ. |
| 4 | `y`* | `float32` | Tùy chọn. Tầm: `0`. Global Y offset được áp dụng khi vẽ. |
| 5 | `scale`* | `float32` | Tự chọn: mặc định: `1.0`, nhân số toàn cầu đồng nhất. |

### `bgNew`

```lua
bgNew(sff, defPath, section, model, defaultLayer)
```

Lắp đặt một định nghĩa nền từ tệp sprite và cấu hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `sff` | `Sff` | Sprite tập tin dữ liệu người dùng được sử dụng bởi nền. |
| 2 | `defPath` | `string` | Chặng đường được sử dụng để giải quyết các tài nguyên nền. |
| 3 | `section` | `string` | Tên hoặc nhận dạng của định nghĩa nền để tải. |
| 4 | `model`* | `Model` | Stage/model có dữ liệu người dùng liên quan đến nền này. |
| 5 | `defaultLayer`* | `int32` | Tầm: `0`, chỉ số lớp mặc định được gán cho các yếu tố nền. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `bg` | `BGDef` | Định nghĩa sử dụng nền tải. |

### `bgReset`

```lua
bgReset(bg)
```

Đặt lại định nghĩa nền cho trạng thái ban đầu của nó.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `bg` | `BGDef` | Dữ liệu người dùng định nghĩa nền. |

### `changeAnim`

```lua
changeAnim(animNo, elem, ffx)
```

*[Chuyển hướng](#functions_redirection)*
Thay đổi hoạt hình hiện tại của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `animNo` | `int32` | Số hoạt hình để chuyển sang. |
| 2 | `elem`* | `int32` | Tùy chọn. Chỉ số phần tử hoạt hình tùy chọn để bắt đầu từ. |
| 3 | `ffx`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, sử dụng `"f"` prefix hoạt hình (FFX hoạt hình). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` nếu hoạt hình tồn tại và đã được thay đổi, `false` nếu không. |

### `changeState`

```lua
changeState(stateNo)
```

*[Chuyển hướng](#functions_redirection)*
Thay đổi trạng thái hiện tại của nhân vật hoặc tắt nó.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stateNo` | `int32` | Số trạng thái để chuyển sang, hoặc `-1` để vô hiệu hóa nhân vật. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` nếu một trạng thái hiện có đã được nhập cảnh, `false` nếu không `-1` vô hiệu hóa nhân vật và trả về `false`. |

### `clear`

```lua
clear()
```

Tẩy sạch các bộ đệm văn bản clipboard của tất cả các nhân vật.

### `clearAllSound`

```lua
clearAllSound()
```

Ngừng nghe những âm thanh hiện tại.

### `clearColor`

```lua
clearColor(r, g, b, alpha)
```

Đấp màn hình bằng một màu sắc rắn (với alpha tùy chọn).

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `r` | `int32` | Thành phần đỏ (0 ⁇ 255). |
| 2 | `g` | `int32` | Thành phần xanh (0 ⁇ 255). |
| 3 | `b` | `int32` | Thành phần màu xanh (0 ⁇ 255). |
| 4 | `alpha`* | `int32` | Tùy chọn. Tầm: `255`. giá trị alpha (0 ⁇ 255); `255` hoàn toàn không minh bạch. |

### `clearConsole`

```lua
clearConsole()
```

Các văn bản rõ ràng được in vào máy điều khiển trong engine.

### `clearSelected`

```lua
clearSelected()
```

Xóa tất cả các tùy chọn màn hình chọn hiện tại (charakter, giai đoạn, âm nhạc, các param trò chơi).

### `commandAdd`

```lua
commandAdd(name, command, time, bufferTime, bufferHitpause, bufferPauseend, stepTime)
```

Đăng ký một định nghĩa lệnh UI.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `name` | `string` | Tên lệnh (được sử dụng trong các kích hoạt). |
| 2 | `command` | `string` | Dòng lệnh trong ghi chú đầu vào engine. |
| 3 | `time`* | `int32` | Tùy chọn. Chỉ thị cửa sổ thời gian nhập vào ticks. |
| 4 | `bufferTime`* | `int32` | Tự lựa chọn. |
| 5 | `bufferHitpause`* | `boolean` | Chọn lựa chọn, liệu các đầu vào có được bơm trong thời gian hitpause hay không. |
| 6 | `bufferPauseend`* | `boolean` | Tùy chọn. Nếu đầu vào được bơm trong thời gian dừng cuối. |
| 7 | `stepTime`* | `int32` | Tự lựa chọn, độ phân tử của các con ruồi. |

### `commandBufReset`

```lua
commandBufReset(playerNo)
```

Tái đặt lại bộ đệm nhập lệnh.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo`* | `int` | Tùy chọn, chỉ số player/controller dựa trên 1, nếu bỏ qua, tất cả các bộ đệm lệnh sẽ được đặt lại. |

### `commandDebug`

```lua
commandDebug(playerNo, prefix)
```

Bác in thông tin cho debug về danh sách lệnh.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo` | `int` | Chỉ số player/controller dựa trên 1. |
| 2 | `prefix`* | `string` | Tự chọn, tự chọn chữ trước được in trước thông tin debug. |

### `commandGetState`

```lua
commandGetState(playerNo, name)
```

Hỏi về tình trạng hiện tại của một chỉ huy được đặt tên.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo` | `int` | Chỉ số player/controller dựa trên 1. |
| 2 | `name` | `string` | Tên lệnh để truy vấn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `active` | `boolean` | `true` nếu chỉ huy đang hoạt động, `false` thì không. |

### `computeRanking`

```lua
computeRanking(mode)
```

Xét và lưu trữ dữ liệu xếp hạng cho một chế độ, trả lại xem nó đã được xóa hay không.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `mode` | `string` | Định dạng chế độ xếp hạng. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `cleared` | `boolean` | `true` nếu chạy giải quyết các yêu cầu của chế độ. |
| `place` | `int32` | Tỷ vị trí xếp hạng (1 dựa trên), hoặc `0` nếu không xếp hạng / bỏ qua / không hiển thị. |
| `nameEntry` | `boolean` | `true` nếu màn hình của anh ta nên hỏi cho một tên. trong netplay đây cũng là `true` khi chỉ người chơi khác đặt, do đó cả hai người chơi thấy cùng một màn hình. |

### `connected`

```lua
connected()
```

Kiểm tra xem kết nối mạng menu chính đã được thiết lập không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `connected` | `boolean` | `true` nếu liên kết với một người đồng nghiệp netplay, `false` nếu không. |

### `continued`

```lua
continued()
```

Kiểm tra xem chạy hiện tại có sử dụng tiếp tục không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `continued` | `boolean` | `true` nếu cờ tiếp tục được đặt. |

### `endMatch`

```lua
endMatch()
```

Đ signal rằng trận đấu hiện tại nên kết thúc ( Sử dụng cài đặt màn hình chiến đấu fade out).

### `enterNetPlay`

```lua
enterNetPlay(host)
```

Nhập netplay làm khách hàng hoặc chủ nhà.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `host` | `string` | Địa chỉ máy chủ (IP hoặc tên máy chủ). Nếu một chuỗi trống, hãy nghe cho một kết nối nhập; nếu không kết nối với máy chủ được cung cấp. |

### `enterReplay`

```lua
enterReplay(path)
```

Nhập chế độ phát lại từ tệp phát lại.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path` | `string` | Đường dẫn đến tập tin tái phát. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` nếu tập tin tái phát được mở và phát lại bắt đầu, `false` nếu không. |

### `esc`

```lua
esc(value)
```

Nhận hoặc đặt cờ trốn thoát toàn cầu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `value`* | `boolean` | Nếu được cung cấp, hãy đặt cờ trốn thoát. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `esc` | `boolean` | Giá trị hiện tại của cờ thoát. |

### `exitNetPlay`

```lua
exitNetPlay()
```

Tháo chế độ netplay và tắt bất kỳ kết nối netplay hoạt động nào.

### `exitReplay`

```lua
exitReplay()
```

Tới chế độ chơi lại và khôi phục cài đặt video bình thường.

### `fadeActive`

```lua
fadeActive()
```

Kiểm tra xem có bất kỳ engine biến mất toàn cầu nào hoạt động không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `active` | `boolean` | `true` nếu fade-in hoặc fade-out hiện đang chạy. |

### `fadeInInit`

```lua
fadeInInit(fade)
```

Tạo ra một đối tượng `Fade` bằng cách sử dụng thiết lập fade-in motif.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `fade` | `Fade` | Mất dữ liệu người dùng để khởi tạo. |

### `fadeNew`

```lua
fadeNew(params)
```

Hình dung dữ liệu người dùng Fade để sử dụng với fadeInInit và fadeOutInit

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `params`* | `table` | Bảng tùy chọn.<br>Parameter bảng (cách khóa là không nhạy cảm với trường hợp) :<br>- `time` (int, opt) Thời gian trong ticks<br>- `color` (int[3], opt) RGB giá trị (0 ⁇ 255)<br>- `anim` (*Anim, opt) Animation để chơi trong fade. Nếu không hoặc vô hiệu, sẽ không chơi bất kỳ animation<br>- `sound` (int[2], opt) Sound để chơi trong fade. Sử dụng engine SND. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `fade` | `Fade` | Mất dữ liệu người dùng. |

### `fadeOutInit`

```lua
fadeOutInit(fade)
```

Tạo ra một đối tượng `Fade` bằng cách sử dụng cài đặt biến mất engine.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `fade` | `Fade` | Mất dữ liệu người dùng để khởi tạo. |

### `fadeSkip`

```lua
fadeSkip()
```

Ngay lập tức dừng bất kỳ engine toàn cầu đang biến mất.

### `fileExists`

```lua
fileExists(path)
```

Kiểm tra xem có một tập tin tồn tại hay không, sau khi giải quyết đường bộ engine.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path` | `string` | Hướng dẫn tập tin để thử nghiệm (sự tương đối hoặc tuyệt đối). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `exists` | `boolean` | `true` nếu hồ sơ tồn tại, `false` nếu không. |

### `findEntityByName`

```lua
findEntityByName(text)
```

Tìm ra thực thể tiếp theo có tên chứa văn bản được đưa ra.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `text` | `string` | Substring không nhạy cảm với trường hợp để tìm kiếm trong tên thực thể. |

### `findEntityByPlayerId`

```lua
findEntityByPlayerId(playerId)
```

Tìm ra thực thể tiếp theo với người chơi ID.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerId` | `int32` | Nhóm mục tiêu `id` phải tìm kiếm. |

### `findHelperById`

```lua
findHelperById(helperId)
```

Tìm người giúp đỡ tiếp theo với người giúp đỡ được cho là ID.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `helperId` | `int32` | Trợ lý mục tiêu `helperId` để tìm kiếm. |

### `fontGetDef`

```lua
fontGetDef(font)
```

Nhận thông tin định nghĩa phông chữ cơ bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `font` | `Fnt` | Dữ liệu người dùng phông chữ. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `def` | `table` | Một bảng:<br>- `Type` (những dây) định dạng kiểu phông chữ<br>- `Size` (uint16[2]) `{width, height}` trong pixel<br>- `Spacing` (int32[2]) `{x, y}` khoảng cách trong pixel<br>- `offset` (int32[2]) `{x, y}` bản vẽ cơ sở |

### `fontNew`

```lua
fontNew(filename, height)
```

Lái một phông chữ từ tệp.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename` | `string` | Tên tập tin phông chữ (để tìm kiếm trong `font/`, thư mục chủ đề, dir hiện tại, `data/`). |
| 2 | `height`* | `int32` | Tùy chọn. Tầm: `-1`. Tháo chiều cao phông chữ; `-1` sử dụng chiều cao được xác định trong tệp phông chữ. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `font` | `Fnt` | Dữ liệu người dùng phông chữ được tải. Nếu tải thất bại, một phông chữ trở lại sẽ được trả về. |

### `frameStep`

```lua
frameStep()
```

Khả năng chế độ bước một khung hình.

### `game`

```lua
game()
```

Thực hiện một trận đấu đầy đủ bằng cách sử dụng cấu hình hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `winSide` | `int32` | Chỉ số chiến thắng bên (`1` hoặc `2`), `0` để hòa, `-1` nếu trò chơi kết thúc bên ngoài. |
| `controllerNo` | `int` | Chỉ số điều khiển dựa trên 1 của người chơi thách thức gián đoạn chế độ `arcade`. |

### `gameRunning`

```lua
gameRunning()
```

Kiểm tra xem có trận đấu đang diễn ra hay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `running` | `boolean` | `true` nếu gameplay hiện đang hoạt động. |

### `getAnimElemCount`

```lua
getAnimElemCount()
```

*[Chuyển hướng](#functions_redirection)*
Nhận số lượng các yếu tố của nhân vật trong hoạt hình.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `count` | `int` | Số phần tử hoạt hình. |

### `getAnimTimeSum`

```lua
getAnimTimeSum()
```

*[Chuyển hướng](#functions_redirection)*
Nhận được thời gian tích lũy của nhân vật hiện tại của hoạt hình.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `timeSum` | `int32` | Giá trị thời gian hoạt hình hiện tại. |

### `getCharAttachedInfo`

```lua
getCharAttachedInfo(def)
```

Giải quyết và đọc thông tin cơ bản từ tệp định định nghĩa ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `def` | `string` | Chứng chỉ nhân vật hoặc `.def` nếu không được mở rộng, `"chars/<def>/<def>.def"` được giả định. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `info` | `table\|nil` | Một bảng:<br>- `name` (string) tên hiển thị nhân vật (hoặc tên nội bộ như fallback) <br>- `def` (string) giải quyết `.def` path<br>- `sound` (string) đường dẫn tệp âm thanh từ phần `[Files]`, <br> `nil` nếu tệp `.def` không thể giải quyết. |

### `getCharFileName`

```lua
getCharFileName(charRef)
```

Nhận con đường tập tin định nghĩa cho một khe ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `defPath` | `string` | Giải quyết đường `.def` cho khe cắm này. |

### `getCharInfo`

```lua
getCharInfo(charRef)
```

Nhận thông tin chi tiết về một vị trí nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `info` | `table` | Một bảng:<br>-`name` (string) nhân vật hiển thị tên <br>- `author` (string) tác giả string<br>- `def` (string) định nghĩa file path<br>- `sound` (string) định nghĩa file path<br>- `intro` (string) intro def path<br>- `ending` (string) kết thúc def path<br>- `arcadepath` (string) arcade path override<br>- `localcoord` (float32) base localcoord width<br>- `portraitscale` (float32) quy mô áp dụng cho các bức chân dung<br>- `cns_scale` (float32[]) quy mô từ cấu hình CNS<br>- ` ` (int32[]) có sẵn số bảng xếp hạng (ít nhất `{1} `)<br>- `_pallet (ít nhất ` {1}<br />- `_pallet) theo chỉ số phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím phím ph |

### `getCharName`

```lua
getCharName(charRef)
```

Nhận tên màn hình của một khe ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `name` | `string` | Tên hiển thị nhân vật. |

### `getCharPreloadStatus`

```lua
getCharPreloadStatus(charRef)
```

Hỏi tình trạng tiền tải nền của một khe ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `state` | `string` | Tình trạng trước khi tải: `"idle"`, `"queued"`, `"loading"`, hoặc `"ready"`. |

### `getCharRandomPalette`

```lua
getCharRandomPalette(charRef)
```

Nhận được một số bảng hợp lệ ngẫu nhiên cho một khe ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `palNo` | `int32` | Số bảng màu; mặc định cho `1` nếu nhân vật không có danh sách bảng màu. |

### `getCharSelectParams`

```lua
getCharSelectParams(charRef)
```

Nhận được phân tích các tham số chọn cho một mục ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `params` | `table` | Bảng Lua được tạo ra từ chuỗi `params` bị phân tách bằng dấu ngoặc chuyển cho `addChar()`. |

### `getClipboardString`

```lua
getClipboardString()
```

Nhận dây clipboard hệ thống hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `text` | `string` | Nội dung bảng ghi âm, hoặc một chuỗi trống nếu không có. |

### `getCommandLineFlags`

```lua
getCommandLineFlags()
```

Đưa tất cả các lá cờ lệnh tới engine.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `flags` | `table` | Một bảng lập bản đồ các khóa cờ thô cho các giá trị của chúng (dòng). |

### `getCommandLineValue`

```lua
getCommandLineValue(flagName)
```

Nhận giá trị của một lá cờ lệnh cụ thể.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `flagName` | `string` | Chìa khóa cờ chính xác như được lưu trữ trong `sys.cmdFlags` |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `value` | `string\|nil` | Giá trị liên quan đến cờ, hoặc `nil` nếu cờ không có. |

### `getConsecutiveWins`

```lua
getConsecutiveWins(teamSide)
```

Nhận số chiến thắng liên tiếp cho một đội.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `wins` | `int32` | Số lần thắng liên tiếp cho một bên. |

### `getCredits`

```lua
getCredits()
```

Nhận số tín dụng hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `credits` | `int32` | Số tín dụng hiện tại. |

### `getDirectoryFiles`

```lua
getDirectoryFiles(rootPath)
```

Lập danh sách tất cả các con đường dưới một thư mục.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rootPath` | `string` | Bắt đầu hướng dẫn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `paths` | `table` | Bảng giống như dãy của các con đường được truy cập (tệp và thư mục). |

### `getFrameCount`

```lua
getFrameCount()
```

Nhận giá trị đồng tiền khung toàn cầu.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `frameCount` | `int32` | Số khung đã trôi qua kể từ khi engine khởi động. |

### `getGameFPS`

```lua
getGameFPS()
```

Nhận gameplay hiện tại được đo FPS.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `fps` | `float32` | Các khung gameplay hiện tại mỗi giây. |

### `getGameParams`

```lua
getGameParams()
```

Nhận bảng thông số trò chơi hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `params` | `table` | Các tham số trò chơi hiện tại như một bảng Lua. |

### `getGameSpeed`

```lua
getGameSpeed()
```

Nhận tốc độ logic trò chơi hiện tại như một phần trăm.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `speedPercent` | `int32` | Tốc độ logic trò chơi toàn số tương đối với `60 FPS` (`100` = tốc độ bình thường). |

### `getGameStats`

```lua
getGameStats()
```

Đọc thống kê game tích lũy.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `stats` | `table` | Thuật vật log thống kê như một bảng Lua. |

### `getGameStatsJson`

```lua
getGameStatsJson()
```

Nhận ảnh chụp của JSON về số liệu thống kê trò chơi.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `json` | `string` | Hình ảnh mã hóa bởi JSON chứa số liệu thống kê và cờ liên quan. |

### `getInput`

```lua
getInput(players, ...)
```

Kiểm tra đầu vào UI thô cho một hoặc nhiều người chơi.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `players` | `number\|table` | 1 dựa trên player/controller index, hoặc một bảng giống như array của các chỉ số `-1` kiểm tra tất cả các cầu thủ. |
| 2 | `...` | `string\|table` | Một hoặc nhiều token key/button, hoặc bảng biểu tượng giống array. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `pressed` | `boolean` | `true` nếu bất kỳ bộ token nào được cung cấp đang hoạt động cho bất kỳ người chơi nào được chọn. |

### `getInputTime`

```lua
getInputTime(players, ...)
```

Nhận thời gian chờ của token đầu vào nguyên liệu cho một hoặc nhiều người chơi.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `players` | `number\|table` | 1 dựa trên player/controller index, hoặc một bảng giống như array của các chỉ số `-1` kiểm tra tất cả các cầu thủ. |
| 2 | `...` | `string\|table` | Một hoặc nhiều token key/button, hoặc bảng biểu tượng giống array. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `time` | `int32` | Giữ thời gian trong ticks cho token hoạt động đầu tiên được tìm thấy, hoặc `0` nếu không có hoạt động. |

### `getJoystickGUID`

```lua
getJoystickGUID(index)
```

Hãy lấy dây GUID của một bộ đệm.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `index` | `int` | Chỉ số joystick (0 dựa trên). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `guid` | `string` | GUID string cho joystick, hoặc một chuỗi trống nếu không hợp lệ. |

### `getJoystickKey`

```lua
getJoystickKey(controllerIdx)
```

Tham khảo đầu vào của joystick và trả lại chuỗi khóa tương ứng.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `controllerIdx`* | `int` | Tùy chọn. Chỉ số joystick (0 dựa trên). Nếu bị bỏ qua, nghe trên bất kỳ joystick nào. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `keyName` | `string` | Dòng chìa khóa engine cho bộ điều khiển được nhấn (dòng trống nếu không có). |
| `joystickIndex` | `int` | Chỉ số joystick dựa trên 1 tạo ra đầu vào; `-1` nếu không có đầu vào. |

### `getJoystickName`

```lua
getJoystickName(index)
```

Nhận tên màn hình của một bộ đệm.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `index` | `int` | Chỉ số joystick (0 dựa trên). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `name` | `string` | Tên joystick có thể đọc được bởi con người, hoặc một chuỗi trống nếu không hợp lệ. |

### `getJoystickPresent`

```lua
getJoystickPresent(index)
```

Kiểm tra xem có phải có một bộ đệm không.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `index` | `int` | Chỉ số joystick (0 dựa trên). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `present` | `boolean` | `true`, nếu cái đao được kết nối, `false` thì không. |

### `getKey`

```lua
getKey(key)
```

Hỏi hoặc so sánh khóa nhấn cuối cùng.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `key`* | `string` | Tùy chọn. Nếu bỏ qua, tên khóa cuối cùng được trả về. Nếu một chuỗi không trống được đưa ra, trả về liệu nó phù hợp với khóa cuối cùng hay không. Nếu một chuỗi trống được đưa ra, luôn luôn trả lại `false`. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `result` | `string\|boolean` | Tên khóa cuối cùng khi được gọi mà không có lập luận, hoặc kết quả phù hợp boolean khi `key` được cung cấp. |

### `getKeyText`

```lua
getKeyText()
```

Nhận văn bản đầu vào cuối cùng liên quan đến sự kiện chính hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `text` | `string` | Nếu khóa cuối cùng là Nhập, trả lại nội dung bảng clipboard, nếu không trả lại bản đại diện văn bản của nút nhấn cuối cùng. Dòng trống nếu không có. |

### `getLastInputController`

```lua
getLastInputController()
```

Hãy lấy bộ điều khiển cuối cùng tạo ra thông tin vào của UI.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `playerNo` | `int` | Chỉ số player/controller dựa trên 1, hoặc `-1` nếu không có sẵn. |

### `getMatchTime`

```lua
getMatchTime()
```

Nhận được thời gian trận đấu tích lũy từ các vòng hoàn thành.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `time` | `int32` | Tổng thời gian vòng tròn tích lũy trong côn trùng. |

### `getMovelist`

```lua
getMovelist()
```

*[Chuyển hướng](#functions_redirection)*
Nhận thư của nhân vật trong phim.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `movelist` | `string` | Thư từ động viên. |

### `getRandom`

```lua
getRandom()
```

Trả lại một số ngẫu nhiên 32 bit, cập nhật hạt giống toàn cầu.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `value` | `int32` | Giá trị ngẫu nhiên (từ 1 đến 2147483646 bao gồm). |

### `getRemapInput`

```lua
getRemapInput(playerNo)
```

Nhận mục tiêu chuyển đổi đầu vào cho một người chơi.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo` | `int` | Chỉ số player/controller dựa trên 1. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `mappedPlayerNo` | `int` | Chỉ số player/controller được lập lại dựa trên 1. |

### `getRoundTime`

```lua
getRoundTime()
```

Nhận được giới hạn thời gian vòng tròn.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `time` | `int32` | Giới hạn thời gian vòng trong ticks (hoặc các giá trị đặc biệt theo cấu hình). |

### `getRuntimeOS`

```lua
getRuntimeOS()
```

Nhận nhận dạng hệ điều hành thời gian chạy hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `os` | `string` | Tên OS trong thời gian chạy như được báo cáo bởi Go (ví dụ `"windows"`, `"linux"`). |

### `getSelectNo`

```lua
getSelectNo()
```

*[Chuyển hướng](#functions_redirection)*
Nhận chỉ số khe cắm của nhân vật.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `selectNo` | `int` | Chỉ số khe chọn hiện tại. |

### `getSessionWarning`

```lua
getSessionWarning()
```

Nhấp vào thông báo cảnh báo phiên hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `warning` | `string` | Thông báo cảnh báo phiên hiện tại, hoặc một chuỗi trống nếu không có. |

### `getStageInfo`

```lua
getStageInfo(stageRef)
```

Nhận thông tin về một khe sân đấu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stageRef` | `int` | Các giá trị tích cực là các khe sân 1 dựa trên. `0` là vị trí ngẫu nhiên. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `info` | `table\|nil` | Một bảng:<br>- `name` (string) tên màn hình sân đấu<br>- `def` (string) định nghĩa file path<br>- `localcoord` (float32) base localcoord width<br>- `portraitscale` (float32) quy mô áp dụng cho các bức chân dung sân đấu<br>- `attachedchardef` (string[]) danh sách các con đường của nhân vật liên kết `.def` |

### `getStageNo`

```lua
getStageNo()
```

Nhận chỉ số khe sân đấu được chọn hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `stageRef` | `int` | Hiện đã chọn tham chiếu giai đoạn được lưu trữ bởi hệ thống chọn: `0` có nghĩa là giai đoạn ngẫu nhiên, `-1` có nghĩa là không có giai đoạn được chọn, các giá trị tích cực là khe sân 1 dựa trên. |

### `getStagePreloadStatus`

```lua
getStagePreloadStatus(stageRef)
```

Hỏi tình trạng tiền tải nền của một khe sân đấu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stageRef` | `int` | Chỉ số giai đoạn được sử dụng bởi hệ thống chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `state` | `string` | Tình trạng trước khi tải: `"idle"`, `"queued"`, `"loading"`, hoặc `"ready"`. |

### `getStageSelectParams`

```lua
getStageSelectParams(stageRef)
```

Nhận được phân tích các tham số chọn cho một bước nhập.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stageRef` | `int` | Chỉ số giai đoạn được sử dụng bởi hệ thống chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `params` | `table` | Bảng Lua được tạo ra từ chuỗi `params` bị phân tách bằng dấu ngoặc chuyển cho `addStage()`. |

### `getStateOwnerId`

```lua
getStateOwnerId()
```

*[Chuyển hướng](#functions_redirection)*
Nhận nhân vật ID.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `playerId` | `int32` | Người chơi ID của nhà nước hiện tại. |

### `getStateOwnerName`

```lua
getStateOwnerName()
```

*[Chuyển hướng](#functions_redirection)*
Nhận tên của nhân vật của chủ nhà hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `name` | `string` | Tên của chủ sở hữu nhà nước hiện tại. |

### `getStateOwnerPlayerNo`

```lua
getStateOwnerPlayerNo()
```

*[Chuyển hướng](#functions_redirection)*
Nhận số người chơi của nhân vật của chủ nhà hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `playerNo` | `int` | Số người chơi dựa trên 1 của nhà nước hiện tại. |

### `getStoryboardScene`

```lua
getStoryboardScene()
```

Nhận chỉ số cảnh hiện tại của storyboard.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `sceneIndex` | `int\|nil` | Chỉ số cảnh hiện tại của storyboard, hoặc `nil` nếu không có storyboard hoạt động. |

### `getTimestamp`

```lua
getTimestamp(format)
```

Nhận một chuỗi dấu thời gian được định dạng.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `format`* | `string` | tùy chọn, mặc định: `"2006-01-02 15:04:05.000"`, định dạng thời gian theo phong cách Go. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `timestamp` | `string` | Thời gian hiện tại được định dạng theo `format`. |

### `getWinnerTeam`

```lua
getWinnerTeam()
```

Nhận đội chiến thắng của trận đấu hiện tại hoặc trận đấu trước.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `teamSide` | `int32` | Nhóm thắng (`1` hoặc `2`), `0` cho draw/undecided, hoặc `-1` khi không có sẵn. |

### `isUIKeyAction`

```lua
isUIKeyAction(action)
```

Kiểm tra xem có tên hành động UI đang hoạt động hay không.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `action` | `string` | Tên hành động UI. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `active` | `boolean` | `true` nếu hành động hiện đang hoạt động. |

### `jsonDecode`

```lua
jsonDecode(path)
```

Đánh mã một tập tin JSON thành giá trị Lua.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path` | `string` | Đường dẫn đến hồ sơ JSON. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `value` | `any` | Giải mã giá trị gốc JSON (Lua `string`, `number`, `boolean`, `table` hoặc `nil`). |

### `jsonEncode`

```lua
jsonEncode(value, path)
```

Mã hóa giá trị Lua cho JSON và lưu nó vào một tập tin.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `value` | `any` | Giá trị Lua để mã hóa (bảng, số, chuỗi, boolean, hoặc `nil`). |
| 2 | `path` | `string` | Output JSON file path (như mục cha mẹ được tạo theo yêu cầu). |

### `loadAnimTable`

```lua
loadAnimTable(path, sff)
```

tải một tệp định định nghĩa AIR / hoạt hình và trả lại bảng hoạt hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path` | `string` | Hướng dẫn tập tin hoạt hình (thường là tập tin .air). |
| 2 | `sff`* | `Sff` | Tùy chọn. Dữ liệu người dùng của tập tin Sprite được sử dụng để giải quyết sprites trong khi phân tích. Nếu bỏ qua, một SFF trống được tạo ra bên trong. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `animTable` | `table` | Bảng lập bản đồ số hành động (int32) cho dữ liệu người dùng `Animation`. Mỗi giá trị là một `*Animation` phân tích (có thể sử dụng với `animNew` và `animSetAnimation`). |

### `loadCancel`

```lua
loadCancel()
```

Tháo lại tải về nền đang diễn ra, dọn dẹp tài sản bị tải một phần, và thiết lập lại cú tay tải netplay.

### `loadDebugFont`

```lua
loadDebugFont(filename, scale)
```

Load và đặt font được sử dụng bởi lớp phủ debug.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename` | `string` | Tên tập tin font. |
| 2 | `scale`* | `float32` | Tùy chọn. Tầm: `1.0`. Skala đồng nhất được áp dụng cho văn bản debug (cả X và Y). |

### `loadDebugInfo`

```lua
loadDebugInfo(funcs)
```

Đăng ký các chức năng Lua được gọi cho hiển thị thông tin debug.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `funcs` | `table` | Bảng giống như dãy của các tên hàm toàn cầu (dòng). |

### `loadDebugStatus`

```lua
loadDebugStatus(funcName)
```

Đăng ký hàm Lua được sử dụng để vẽ trạng thái debug.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `funcName` | `string` | Tên chức năng Lua toàn cầu được sử dụng cho trạng thái debug. |

### `loadFightScreen`

```lua
loadFightScreen(defPath)
```

Lắp đặt định nghĩa màn hình chiến đấu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `defPath`* | `string` | Tùy chọn. FightScreen def file path. Nếu trống hoặc bỏ qua, sử dụng mặc định. |

### `loadFile`

```lua
loadFile(filename)
```

Lắp đặt và biên soạn một tập tin Lua thông qua hệ thống tập tin engine.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename` | `string` | Lua là con đường tập tin, hỗ trợ các tệp thông thường và các tệp trong hồ sơ `.zip`. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `chunk` | `function\|nil` | Compile Lua phần trên thành công, hoặc `nil` nếu tải thất bại. |
| `error` | `string` | Thông báo lỗi khi tải thất bại. |

### `loadGameOption`

```lua
loadGameOption(filename)
```

tải các tùy chọn trò chơi từ tệp cấu hình và trả lại cấu hình hiện tại như một bảng.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename`* | `string` | Tùy chọn. Định hướng tập tin. Nếu bỏ qua, định dạng hiện tại sẽ được lưu giữ. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `cfg` | `table` | Bảng đại diện của cấu hình trò chơi hiện tại. |

### `loading`

```lua
loading()
```

Kiểm tra xem tài nguyên đang được tải hiện tại.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `loading` | `boolean` | `true` nếu máy tải ở bang `LS_Loading`. |

### `loadIni`

```lua
loadIni(filename, normalizeSections, keepMeta)
```

Lái một tập tin INI và chuyển đổi nó thành một bàn Lua tổ.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename` | `string` | INI file path. |
| 2 | `normalizeSections`* | `boolean` | Tùy chọn. `true`Nếu.. `true`, tên các phần được bình thường hóa: leading/trailing không gian trắng được loại bỏ, các chữ cái được hạ tầng, không gian trắng bên trong đã sụp đổ đến `_`. |
| 3 | `keepMeta`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, mỗi bàn được tổ chức nhận được một `__order` bảo quản hàng INI thứ tự chính, và các giá trị quy mô được quảng bá cho bảng chủ được bảo quản như `__value`. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `ini` | `table` | Bảng các phần; mỗi phần là một bảng các phím của chuỗi. Phím chấm được chuyển đổi thành các bảng phụ lồng. |

### `loadMotif`

```lua
loadMotif(defPath)
```

Lái một nguyên nhân và trả lại cấu hình của nó như một bảng.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `defPath`* | `string` | Tùy chọn. Đường dẫn tập tin Motif def. Nếu trống hoặc bị bỏ qua, sử dụng mặc định. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `motif` | `table` | Bảng cấu hình engine (bao gồm các menu, phông chữ, âm thanh, v.v.). |

### `loadStart`

```lua
loadStart(params)
```

Thiết lập chọn và bắt đầu tải không đồng bộ các ký tự và giai đoạn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `params`* | `string` | Tùy chọn. Dòng tham số phân chia dấu ngoặc tùy chọn (từ launchFight và các tùy chọn quickvs) |

### `loadState`

```lua
loadState()
```

yêu cầu tải một trạng thái đã lưu trước đó trên khung tiếp theo.

### `loadStoryboard`

```lua
loadStoryboard(defPath)
```

Lắp lên một storyboard và đặt nó như là storyboard hiện tại.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `defPath` | `string` | Hướng dẫn tập tin storyboard def. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `storyboard` | `table\|nil` | Bảng cấu hình storyboard về thành công, hoặc `nil` nếu không có đường dẫn được đưa ra hoặc tải thất bại (một cảnh báo được in). |

### `loadText`

```lua
loadText(path)
```

Lái một tệp văn bản và trả lại nội dung của nó.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path` | `string` | Hướng dẫn tập tin văn bản. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `content` | `string\|nil` | Nội dung tập tin về thành công, hoặc `nil` nếu tập tin không thể đọc được. |

### `localRandom` (nightly build only)

```lua
localRandom(min, max)
```

Trả lại một số ngẫu nhiên mà chỉ có phiên bản trò chơi này nhìn thấy, như `math.random`. Nó không đồng bộ trong netplay hoặc tái phát, vì vậy chỉ sử dụng nó để xem.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `min`* | `number` | Tùy chọn, giá trị thấp nhất, hoặc cao nhất khi đó là lập luận duy nhất. |
| 2 | `max`* | `number` | Tự chọn, giá trị cao nhất. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `value` | `number` | Một số trong [0, 1) mà không có lập luận, nếu không là một số nguyên trong [1, min] hoặc [min, tối đa). |

### `mapSet`

```lua
mapSet(name, value, mapType)
```

*[Chuyển hướng](#functions_redirection)*
Đặt giá trị bản đồ của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `name` | `string` | Tên bản đồ để sửa đổi. |
| 2 | `value` | `number\|string` | Giá trị bản đồ để thiết lập. |
| 3 | `mapType`* | `string` | Tùy chọn, kiểu hoạt động bản đồ, `"add"` thêm vào giá trị hiện có, bất cứ thứ gì thay thế nó. |

### `modelNew`

```lua
modelNew(filename)
```

Load một mô hình 3D (glTF) như một đối tượng Model.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename` | `string` | glTF Model File Path. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `model` | `Model` | Mô hình dữ liệu người dùng. |

### `modifyGameOption`

```lua
modifyGameOption(query, value)
```

Thay đổi tùy chọn trò chơi bằng cách sử dụng con đường chuỗi truy vấn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `query` | `string` | Path tùy chọn trong config (ví dụ `"GameSpeed.Value"`). |
| 2 | `value` | `any` | Giá trị mới:<br>- `boolean`: được lưu trữ như boolean<br>- `nil`: remove/clear giá trị tùy thuộc vào bối cảnh<br>- `table`: được xử lý như mảng chuỗi<br>- khác: chuyển đổi thành chuỗi |

### `modifyMotif`

```lua
modifyMotif(query, value)
```

Thay đổi một nguyên nhân bằng cách sử dụng con đường chuỗi truy vấn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `query` | `string` | Chặng đường tham số trong engine (ví dụ `"attract_mode.credits.snd"`). |
| 2 | `value` | `any` | Giá trị mới:<br>- `boolean`: được lưu trữ như boolean<br>- `nil`: remove/clear giá trị tùy thuộc vào bối cảnh<br>- `table`: được xử lý như mảng chuỗi<br>- khác: chuyển đổi thành chuỗi |

### `modifyStoryboard`

```lua
modifyStoryboard(query, value)
```

Thay đổi một storyboard hiện đang tải bằng cách sử dụng đường dẫn chuỗi truy vấn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `query` | `string` | Path tham số trong storyboard (ví dụ `"scenedef.stopmusic"`). |
| 2 | `value` | `any` | Giá trị mới:<br>- `boolean`: được lưu trữ như boolean<br>- `nil`: remove/clear giá trị tùy thuộc vào bối cảnh<br>- `table`: được xử lý như mảng chuỗi<br>- khác: chuyển đổi thành chuỗi |

### `motifIsInherited`

```lua
motifIsInherited(key)
```

Trả lại liệu giá trị engine có được thừa hưởng từ một tham số engine khác hay không.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `key` | `string` | Đường dẫn chính là engine. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
|  | `boolean` |  |

### `netLoadingReady`

```lua
netLoadingReady()
```

Nhận được cuộc trao tay không ngăn chặn của netplay, trả lại `true` khi cả hai đồng nghiệp hoàn thành tải, hoặc ngay lập tức nếu không phải ở netplay.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `ready` | `boolean` | `true` nếu cả hai bên đều sẵn sàng (hoặc không có kết nối mạng tồn tại). |

### `netPlay`

```lua
netPlay()
```

Kiểm tra xem phiên hiện tại có chạy trong chế độ netplay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `active` | `boolean` | `true` nếu netplay đang hoạt động. |

### `panicError`

```lua
panicError(message)
```

Đưa ra một lỗi Lua ngay lập tức với thông điệp tùy chỉnh.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `message` | `string` | Thông báo lỗi. |

### `paused`

```lua
paused()
```

Kiểm tra xem gameplay hiện đang bị tạm dừng hay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `paused` | `boolean` | `true` nếu trò chơi dừng lại và không hiện tại khung bước. |

### `playBgm`

```lua
playBgm(params)
```

*[Chuyển hướng](#functions_redirection)*
Kiểm soát phát âm nhạc nền.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `params` | `table` | Bảng tham số (t chìa khóa là không nhạy cảm với trường hợp):<br>- `source` (thống, chọn) được cài đặt sẵn để sử dụng, định dạng như `"<origin>.<key>"`<br>- `origin` = `"stagedef"`, `"stageparams"`, `"launchparams"`, `"motif"`, `"match"`, `"charparams"`<br>- `key` cụ thể về nguồn gốc (ví dụ `"bgm"`, `"win"` vv.)<br>- `bgm` (thống, chọn) tên tệp BGM; tìm kiếm liên quan đến chủ đề hiện tại, thư mục hiện tại, và `sound/`<br>- `loop` (int, chọn) Loop flag/mode (xem engine BGM ngữ nghĩa)<br>- `volume` (int, chọn) BGM khối lượng (0 ⁇ 100, nén để cấu hình MaxBGM khối lượng)<br>- `looploop (int, chọn) lặp lại vị trí bắt đầu (sloopes/frames, chọn-specific) <br> nếu định định vị định vị định vị định vị định vị định vị định vị định vị trí ∞php (falch, chọn) ∞php ∞php ∞p ∞p ∞p ∞p ∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p∞p |

### `playerBufReset`

```lua
playerBufReset(playerNo)
```

Đặt lại bộ đệm đầu vào của người chơi và vô hiệu hóa các phím cứng.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo`* | `int` | Tùy chọn. Chỉ số người chơi (1 dựa trên). Nếu bị bỏ qua, đặt lại tất cả người chơi. |

### `playerVariables` (nightly build only)

```lua
playerVariables(playerID)
```

Trả lại các biến hiện được lưu trữ bởi một ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerID` | `int32` | ID của một người chơi hoặc trợ lý hiện có (như `id()` trả về). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `variables` | `table\|nil` | Bảng chứa `cnsvar`, `cnsfvar`, `sysvar`, `sysfvar`, và `map`Mỗi trường là một mảng `{key = ..., value = ...}` ghi. Các khóa biến số là số nguyên, các khóa bản đồ là chuỗi. trả lại `nil` đối với một người chơi vô hiệu hoặc không tồn tại ID. |

### `playSnd`

```lua
playSnd(group, sound, volumescale, commonSnd, channel, lowpriority, freqmul, loop, pan, priority, loopstart, loopend, startposition, loopcount, stopOnGetHit, stopOnChangeState)
```

*[Chuyển hướng](#functions_redirection)*
Chơi âm thanh của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `group`* | `int32` | Tầm: `-1`, số nhóm âm âm. |
| 2 | `sound`* | `int32` | Tự chọn, mặc định: `0`, số âm thanh trong nhóm. |
| 3 | `volumescale`* | `int32` | Tùy chọn. Tầm: `100`. Skala khối lượng (phần trăm). |
| 4 | `commonSnd`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, sử dụng `"f"` fight/common FX âm thanh tiền tố. |
| 5 | `channel`* | `int32` | tùy chọn. mặc định: `-1`. kênh âm thanh (`-1` = tự động). |
| 6 | `lowpriority`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, âm thanh có thể bị vượt qua bởi các âm thanh ưu tiên cao hơn. |
| 7 | `freqmul`* | `float32` | Tự chọn: mặc định: `1.0`, nhân tần số (pitch). |
| 8 | `loop`* | `boolean` | Tự chọn: mặc định: `false`. Nếu `true`, âm thanh vòng lặp (được bỏ qua nếu `loopcount` không phải là 0). |
| 9 | `pan`* | `float32` | Tự chọn: mặc định: `0.0`. Tháo ngược từ nhân vật; tiêu cực là ngược, tích cực là về phía trước. |
| 10 | `priority`* | `int32` | Tầm: `0`, cấp độ ưu tiên (trò chơi cao hơn trên thấp hơn). |
| 11 | `loopstart`* | `int` | Tầm: `0`, vị trí khởi động vòng lặp. |
| 12 | `loopend`* | `int` | Tự chọn, mặc định: `0`, vị trí cuối vòng lặp. |
| 13 | `startposition`* | `int` | Tự chọn, mặc định: `0`, vị trí phát âm ban đầu. |
| 14 | `loopcount`* | `int32` | Tầm: `0`. Số vòng: `0` sử dụng cờ `loop`, tích cực = vòng chính xác, âm = vô hạn. |
| 15 | `stopOnGetHit`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, dừng âm thanh này khi nhân vật bị tấn công. |
| 16 | `stopOnChangeState`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, dừng âm thanh này khi nhân vật thay đổi trạng thái. |

### `postMatch`

```lua
postMatch()
```

Kiểm tra xem việc xử lý sau trận đấu có hoạt động hay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `active` | `boolean` | `true` nếu engine đang ở trạng thái sau trận đấu. |

### `preloading`

```lua
preloading()
```

Kiểm tra xem tài nguyên đang được tải trước hay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
|  | `boolean` | `true` nếu tài sản vẫn đang được tải trước. |

### `preloadListChar`

```lua
preloadListChar(id, number)
```

Đánh dấu một character sprite hoặc hoạt hình để tải trước. gọi nó ở cấp độ cao nhất của một module. Các cuộc gọi sau đó không ảnh hưởng đến các character đã tải.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `id` | `int32\|uint16` | Số hành động, hoặc số nhóm sprite khi `number` được cung cấp. |
| 2 | `number`* | `uint16` | Nếu được cung cấp, `id` và `number` được sử dụng như chìa khóa group/number; nếu không `id` được coi là số animation/action (`int32`). |

### `preloadListStage`

```lua
preloadListStage(id, number)
```

Đánh dấu một đoạn phát hoặc hoạt hình để tải trước. gọi nó ở cấp độ trên cùng của mô-đun. Các cuộc gọi sau đó không ảnh hưởng đến các giai đoạn đã tải.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `id` | `int32\|uint16` | Số hành động, hoặc số nhóm sprite khi `number` được cung cấp. |
| 2 | `number`* | `uint16` | Nếu được cung cấp, `id` và `number` được sử dụng như chìa khóa group/number; nếu không `id` được coi là số animation/action (`int32`). |

### `printConsole`

```lua
printConsole(text, appendLast)
```

In print text to the in-game console and standard output.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `text` | `string` | Thư để in. |
| 2 | `appendLast`* | `boolean` | Cấp: `false`. Nếu `true`, thêm vào dòng cuối cùng của máy điều khiển; nếu không bắt đầu một dòng mới. |

### `puts`

```lua
puts(text)
```

In văn bản chỉ cho đầu ra tiêu chuẩn (stdout).

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `text` | `string` | Thư để in. |

### `queueCharPreload`

```lua
queueCharPreload(charRef, priority)
```

Đặt hàng một ký tự để tải trước hình ảnh và bảng màu nền.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |
| 2 | `priority`* | `int` | Tầm: `1`, cấp độ ưu tiên (`1` = thấp, `2` = cao). |

### `queueStagePreload`

```lua
queueStagePreload(stageRef, priority)
```

Đặt hàng một sân đấu để tải trước các bức chân dung.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stageRef` | `int` | Chỉ số giai đoạn được sử dụng bởi hệ thống chọn. |
| 2 | `priority`* | `int` | Tầm: `1`, cấp độ ưu tiên (`1` = thấp, `2` = cao). |

### `rectDebug`

```lua
rectDebug(rect, prefix)
```

In thông tin debug của hình chữ nhật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `prefix`* | `string` | Tùy chọn, văn bản tùy chọn được in trước hình chữ nhật. |

### `rectDraw`

```lua
rectDraw(rect, layer)
```

Hình vẽ hàng của hình chữ nhật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `layer`* | `int16` | Tùy chọn. Số lớp để rút ra (được mặc định là `rect.layerno`). |

### `rectNew`

```lua
rectNew()
```

Tạo ra một đối tượng hình chữ nhật mới.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `rect` | `Rect` | Dữ liệu người dùng hình chữ nhật mới được tạo ra. |

### `rectReset`

```lua
rectReset(rect)
```

Đặt lại các tham số hình chữ nhật cho mặc định.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |

### `rectSetAlpha`

```lua
rectSetAlpha(rect, src, dst)
```

Đặt giá trị pha trộn chữ nhật alpha.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `src` | `int32` | Nguồn alpha. |
| 3 | `dst` | `int32` | Định mệnh alpha. |

### `rectSetAlphaPulse`

```lua
rectSetAlphaPulse(rect, min, max, time)
```

Khả năng hiệu ứng alpha xung cho một hình chữ nhật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `min` | `int32` | Tối thiểu là alpha. |
| 3 | `max` | `int32` | Tối đa alpha. |
| 4 | `time` | `int32` | Thời gian nhịp tim (phần khung). |

### `rectSetColor`

```lua
rectSetColor(rect, r, g, b)
```

Đặt hình chữ nhật màu RGB.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `r` | `int32` | Thành phần đỏ (0 ⁇ 255). |
| 3 | `g` | `int32` | Thành phần xanh (0 ⁇ 255). |
| 4 | `b` | `int32` | Thành phần màu xanh (0 ⁇ 255). |

### `rectSetLayerno`

```lua
rectSetLayerno(rect, layer)
```

Đặt lớp vẽ của hình chữ nhật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `layer` | `int16` | Số lớp. |

### `rectSetLocalcoord`

```lua
rectSetLocalcoord(rect, x, y)
```

Đặt hệ thống phối hợp địa phương của hình chữ nhật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `x` | `float32` | Độ rộng các phối hợp địa phương. |
| 3 | `y` | `float32` | Độ cao phối hợp địa phương. |

### `rectSetTrans` (nightly build only)

```lua
rectSetTrans(rect, trans, src, dst)
```

Thiết lập sự pha trộn cho một hình chữ nhật, như với các nền sân đấu trans và alpha. `default` giữ sự pha trộn alpha thường xuyên.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `trans` | `string` | `default`, `none`, `add`, `add1`, `addalpha`, `sub` hay `subadd`. |
| 3 | `src`* | `int32` | Tùy chọn. Source alpha factor (0 ⁇ 255). |
| 4 | `dst`* | `int32` | Tùy chọn. Tỷ số alpha điểm đến (0 ⁇ 255). |

### `rectSetWindow`

```lua
rectSetWindow(rect, x1, y1, x2, y2)
```

Đặt cửa sổ cắt chân hình chữ nhật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |
| 2 | `x1` | `float32` | Xích số bên trái. |
| 3 | `y1` | `float32` | Điểm phối hợp cao nhất. |
| 4 | `x2` | `float32` | Điểm phối hợp đúng. |
| 5 | `y2` | `float32` | Điểm liên kết dưới. |

### `rectUpdate`

```lua
rectUpdate(rect)
```

Cập nhật hoạt hình hình chữ nhật (phấn động alpha, vv).

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `rect` | `Rect` | Dữ liệu người dùng chữ nhật. |

### `refresh`

```lua
refresh()
```

Tiến bộ một khung: logic quá trình, vẽ và mờ.

### `reload`

```lua
reload()
```

Lập kế hoạch tải lại các nhân vật, sân đấu và màn hình chiến đấu.

### `remapInput`

```lua
remapInput(srcPlayer, dstPlayer)
```

Chuyển đầu vào logic player sang slot khác.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `srcPlayer` | `int32` | Số người chơi nguồn (1 dựa trên). |
| 2 | `dstPlayer` | `int32` | Số người chơi điểm đến (dựa trên 1). |

### `removeDizzy`

```lua
removeDizzy()
```

*[Chuyển hướng](#functions_redirection)*
Xóa ra tình trạng chóng mặt của nhân vật.

### `replayRecord`

```lua
replayRecord(path)
```

Bắt đầu ghi lại rollback/netplay vào lúc đồng bộ hóa tiếp theo.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path` | `string` | Chặng đường tệp đầu ra. |

### `replayStop`

```lua
replayStop()
```

Ngừng ghi lại sao nhập.

### `resetAILevel`

```lua
resetAILevel()
```

Tái đặt cấp độ AI cho tất cả người chơi lên 0 (điểm soát của con người).

### `resetGameParams`

```lua
resetGameParams()
```

Đặt lại các tham số mỗi trận đấu cho các nguyên tắc mặc định. Được gọi trước `loadStart` khi tải nền cấp dữ liệu các tham số theo `selectChar`.

### `resetGameStats`

```lua
resetGameStats()
```

Xóa tất cả các thống kê game tích lũy.

### `resetKey`

```lua
resetKey()
```

Xóa khóa và văn bản nhập cuối cùng được chụp.

### `resetMatchData`

```lua
resetMatchData(fullReset)
```

Đặt lại dữ liệu thời gian chạy liên quan đến trận đấu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `fullReset` | `boolean` | Nếu là `true`, hãy thực hiện một cài đặt lại dữ liệu phù hợp đầy đủ. |

### `resetRemapInput`

```lua
resetRemapInput()
```

Cài đặt lại tất cả các đầu vào chuyển đổi sang mặc định.

### `resetRound`

```lua
resetRound()
```

Yêu cầu đặt lại vòng.

### `resetScore`

```lua
resetScore(teamSide)
```

Đặt lại điểm số của một đội xuống 0.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |

### `resetTokenGuard`

```lua
resetTokenGuard()
```

Đặt lại bộ bảo vệ mã thông báo đầu vào UI.

### `resolveCharDef` (nightly build only)

```lua
resolveCharDef(defpath)
```

Giải quyết một tuyên bố nhân vật cho `.def` của nó con đường mà không thêm nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `defpath` | `string` | Tuyên bố được sử dụng trong select.def hoặc trên dòng lệnh (tên thư mục, đường đi với hoặc không `.def`, hoặc `.zip`). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `path` | `string\|nil` | Giải quyết `.def` đường đi, hoặc `nil` nếu không tìm thấy. |

### `resolveStageDef` (nightly build only)

```lua
resolveStageDef(defpath)
```

Giải quyết một tuyên bố giai đoạn cho `.def` của nó con đường mà không thêm giai đoạn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `defpath` | `string` | Tuyên bố được sử dụng trong select.def hoặc trên dòng lệnh (tên thư mục, đường đi với hoặc không `.def`, hoặc `.zip`). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `path` | `string\|nil` | Giải quyết `.def` đường đi, hoặc `nil` nếu không tìm thấy. |

### `roundOver`

```lua
roundOver()
```

Kiểm tra xem vòng hiện tại đã kết thúc hay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `over` | `boolean` | `true` nếu vòng hiện tại đã kết thúc. |

### `roundStart`

```lua
roundStart()
```

Kiểm tra xem khung hiện tại là khởi đầu của vòng.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `start` | `boolean` | `true` trên tick đầu tiên của vòng. |

### `runHiscore`

```lua
runHiscore(mode, place, endtime, nofade, nobgs, nooverlay)
```

Lên màn hình điểm cao cho một khung hình.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `mode`* | `string` | Chọn tùy chọn. |
| 2 | `place`* | `int32` | Trong netplay, `0` chạy mục tên mà không có hàng, cho một người chơi không đặt trong khi người khác đã làm. |
| 3 | `endtime`* | `int32` | Chọn lựa chọn, bỏ qua tùy chọn cho thời gian màn hình của nó. |
| 4 | `nofade`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, vô hiệu hóa các hiệu ứng fade-in và fade-out. |
| 5 | `nobgs`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, vô hiệu hóa trình chiếu nền. |
| 6 | `nooverlay`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, vô hiệu hóa việc hiển thị lớp phủ. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `active` | `boolean` | `true` trong khi màn hình của nó đang hoạt động. |

### `runStateController` (nightly build only)

```lua
runStateController(playerID, source)
```

Thu thập và thực hiện ngay lập tức ZSS kiểm soát trạng thái cho một nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerID` | `int32` | ID của một người chơi hoặc trợ lý hiện có (như `id()` trả về). |
| 2 | `source` | `string` | ZSS nguồn kiểm soát trạng thái (ví dụ, `PosSet{x: 100; y: 0}`). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` khi biên tập và thực hiện hoàn thành, `false` nếu người chơi ID không hiệu quả hoặc biên tập thất bại. |
| `err` | `string\|nil` | Thông báo lỗi về thất bại, hoặc `nil` về thành công. |

### `runStoryboard`

```lua
runStoryboard()
```

Cứ chạy storyboard hiện đang tải cho một khung hình.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `active` | `boolean` | `true` trong khi storyboard hoạt động. |

### `saveGameOption`

```lua
saveGameOption(path)
```

Cung cấp các tùy chọn trò chơi hiện tại để lưu trữ.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path`* | `string` | Tùy chọn, định hướng file path, mặc định cho đường `Def` của config hiện tại. |

### `saveIni`

```lua
saveIni(iniTable, filename)
```

Hãy lưu một cái bàn của Lua vào hồ sơ của INI.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `iniTable` | `table` | Bảng các phần để lưu. Mỗi phím cấp trên là tên của phần và mỗi giá trị phải là một bảng. |
| 2 | `filename` | `string` | Khóa ra INI file path. |

### `saveState`

```lua
saveState()
```

Yêu cầu lưu trạng thái hiện tại trên khung tiếp theo.

### `screenshot`

```lua
screenshot()
```

Hãy chụp ảnh màn hình trên khung hình tiếp theo.

### `searchFile`

```lua
searchFile(filename, dirs)
```

Tìm kiếm một tập tin trong danh sách thư mục.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename` | `string` | Tên tập tin để tìm kiếm. |
| 2 | `dirs` | `table` | Bảng giống như hàng của đường dẫn thư mục (trường dây). |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `path` | `string` | Hướng dẫn tập tin được giải quyết, hoặc chuỗi trống nếu không tìm thấy. |

### `selectChar`

```lua
selectChar(teamSide, charRef, palette, overrideParams)
```

Thêm một nhân vật vào sự lựa chọn của đội.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |
| 2 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |
| 3 | `palette` | `int` | Số bảng. |
| 4 | `overrideParams`* | `string` | Tùy chọn, tùy chọn các thông số bỏ qua phân chia dấu ngoặc. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `status` | `int` | Tình trạng lựa chọn:<br>- `0`  ⁇  nhân vật không được thêm<br>- `1`  ⁇  được thêm vào, đội chưa đầy<br>- `2`  ⁇  được thêm vào, đội bây giờ đã đầy |

### `selectStage`

```lua
selectStage(stageRef)
```

Chọn một giai đoạn theo chỉ mục.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stageRef` | `int` | Tiêu chuẩn giai đoạn được sử dụng bởi hệ thống chọn. `0` chọn vị trí ngẫu nhiên; các giá trị tích cực là khe sân 1 dựa trên. |

### `selectStart`

```lua
selectStart()
```

Xóa chọn dòng và bắt đầu tải kết hợp.

### `selfState`

```lua
selfState(stateNo)
```

*[Chuyển hướng](#functions_redirection)*
Bắt nhân vật vào một trạng thái cụ thể.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `stateNo` | `int32` | Số mục tiêu. |

### `setAccel`

```lua
setAccel(accel)
```

Đặt debug tăng tốc thời gian.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `accel` | `float32` | Tỷ lệ tăng tốc thời gian. |

### `setAILevel`

```lua
setAILevel(level)
```

*[Chuyển hướng](#functions_redirection)*
Đặt cấp độ AI của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `level` | `float32` | Cấp độ AI (`0` = kiểm soát con người, >0 = AI). |

### `setCom`

```lua
setCom(playerNo, level)
```

Đặt cấp độ AI cho một người chơi cụ thể.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo` | `int` | Số người chơi (1 dựa trên). |
| 2 | `level` | `float32` | Cấp AI (`0` = Off, >0 = AI). |

### `setConsecutiveWins`

```lua
setConsecutiveWins(teamSide, wins)
```

Đặt số lần thắng liên tiếp cho một đội.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |
| 2 | `wins` | `int32` | Số lần thắng liên tiếp. |

### `setCredits`

```lua
setCredits(credits)
```

Đặt số điểm.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `credits` | `int32` | Số tín dụng. |

### `setDefaultConfig`

```lua
setDefaultConfig(configType, playerNo, enabled)
```

Sử dụng khóa mặc định hoặc liên kết joystick cho một người chơi.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `configType` | `string` | Loại cấu hình: `"Keys"` hoặc `"Joystick"`. |
| 2 | `playerNo` | `int` | Số người chơi (1 dựa trên). |
| 3 | `enabled`* | `table` | Optional.<br>Optional table limiting which bindings are set. có thể là:<br>- một bảng giống như array của các tên liên kết, hoặc <br>- một bảng giống như bản đồ `{bindingName = true, ...}`. |

### `setDizzyPoints`

```lua
setDizzyPoints(value)
```

*[Chuyển hướng](#functions_redirection)*
Đặt điểm chóng mặt của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `value` | `int32` | Điểm đánh giá của Dizzy. |

### `setFightScreenElements`

```lua
setFightScreenElements(elements)
```

Force enable/disable của các yếu tố màn hình chiến đấu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `elements` | `table` | Bảng cờ Boolean (t chìa khóa không nhạy cảm với trường hợp):<br>- `active` (boolean) cho phép lifebar vẽ<br>- `bars` (boolean) Main Life Bar<br>- `guardbar` (boolean) guard bar<br>- `hidebars` (boolean) hide bars during dialogue<br>- `match` (boolean) match info<br>- `mode` (boolean) mode display<br>- `p1ailevel`, `p2ailevel` (boolean) AI level displays<br>- `p1score`, `p2score` (boolean) score displays<br>- `p1wincount`, `p2wincount` (boolean) win count displays<br>- `redlifebar` (boolean) life bar<br>- ` redstunbar` (boolean) stun bar<br>- `timer` (boolean) round timer |

### `setFightScreenScore`

```lua
setFightScreenScore(p1Score, p2Score)
```

Đặt điểm trận đấu đầu tiên cho cả hai đội.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `p1Score` | `float32` | Điểm khởi điểm cho đội 1. |
| 2 | `p2Score`* | `float32` | Điểm khởi điểm cho đội 2 (được mặc định là 0 nếu bị bỏ qua). |

### `setFightScreenTimer`

```lua
setFightScreenTimer(time)
```

Thiết lập giá trị đồng hồ vòng đầu tiên hiển thị trên màn hình chiến đấu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `time` | `int32` | Giá trị đồng hồ ban đầu. |

### `setGameMode`

```lua
setGameMode(mode)
```

Thiết lập định dạng chế độ trò chơi hiện tại.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `mode` | `string` | Tên chế độ trò chơi (ví dụ `"arcade"`, `"versus"`, `"training"`). |

### `setGameSpeed`

```lua
setGameSpeed(speed)
```

Đặt tùy chọn game speed toàn cầu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `speed` | `int` | Giá trị tốc độ trò chơi (dải cụ thể cho engine). |

### `setGameStatsJson`

```lua
setGameStatsJson(json)
```

Khôi phục lại số liệu thống kê game tích lũy từ một ảnh chụp JSON.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `json` | `string` | JSON dây trước đây được sản xuất bởi `getGameStatsJson()`. |

### `setGuardPoints`

```lua
setGuardPoints(value)
```

*[Chuyển hướng](#functions_redirection)*
Đặt các điểm bảo vệ của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `value` | `int32` | Giá trị điểm bảo vệ. |

### `setHomeTeam`

```lua
setHomeTeam(teamSide)
```

Đặt đội nào là đội nhà.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |

### `setKeyConfig`

```lua
setKeyConfig(playerNo, controllerId, mapping)
```

Thiết lập các kết nối bàn phím hoặc joystick cho một người chơi.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo` | `int` | Số người chơi (1 dựa trên). |
| 2 | `controllerId` | `int` | Bộ chọn mục tiêu cài đặt đầu vào: `-1` cập nhật các liên kết bàn phím, bất kỳ giá trị nào `>= 0` cập nhật các liên kết joystick. |
| 3 | `mapping` | `table` | Chỉ số nút lập bản đồ bảng (`1` ⁇ `14`) đến tên key/button (trường). |

### `setLastInputController`

```lua
setLastInputController(playerNo)
```

Đặt bộ điều khiển đầu vào UI cuối cùng.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo` | `int` | Chỉ số player/controller dựa trên 1, giá trị thấp hơn `1`. |

### `setLife`

```lua
setLife(life)
```

*[Chuyển hướng](#functions_redirection)*
Đặt cuộc sống của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `life` | `int32` | Giá trị sống mới (chỉ áp dụng nếu nhân vật còn sống). |

### `setMatchMaxDrawGames`

```lua
setMatchMaxDrawGames(teamSide, count)
```

Đặt số lượng tối đa các trận hòa được cho phép cho một đội.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |
| 2 | `count` | `int32` | Trò chơi rút thăm tối đa. |

### `setMatchNo`

```lua
setMatchNo(matchNo)
```

Đặt số phù hợp hiện tại.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `matchNo` | `int32` | Đáp ứng với index/number. |

### `setMatchWins`

```lua
setMatchWins(teamSide, wins)
```

Đặt số lượt thắng cần thiết để giành chiến thắng cho một đội.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |
| 2 | `wins` | `int32` | Cần phải thắng. |

### `setMotifElements`

```lua
setMotifElements(elements)
```

Enable/disable các yếu tố chủ động chính.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `elements` | `table` | Bảng cờ Boolean (t chìa khóa không nhạy cảm với trường hợp):<br>- `challenger` (boolean) màn hình thách thức<br>- `continuescreen` (boolean) màn hình tiếp tục<br>- `demo` (boolean) demo/attract mode<br>- `dialogue` (boolean) hệ thống đối thoại<br>- `hiscore` (boolean) màn hình lõi<br>- `losescreen` (boolean) mất màn hình<br>- `vsscreen` (boolean) so với màn hình<br>- `vsmatchno` (boolean) so với màn hình số trận đấu<br>- `victoryscreen` (boolean) màn hình chiến thắng<br>- `winscreen` (boolean) màn hình chiến thắng<br>- `menu` (boolean) menu chính |

### `setPlayers`

```lua
setPlayers()
```

Tái kích thước dữ liệu cấu hình đầu vào người chơi để phù hợp với `config.Players`.

### `setPower`

```lua
setPower(power)
```

*[Chuyển hướng](#functions_redirection)*
Đặt sức mạnh của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `power` | `int32` | Giá trị năng lượng. |

### `setRedLife`

```lua
setRedLife(value)
```

*[Chuyển hướng](#functions_redirection)*
Đặt cuộc sống đỏ của nhân vật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `value` | `int32` | Giá trị sống đỏ. |

### `setRoundTime`

```lua
setRoundTime(time)
```

Đặt thời gian vòng tối đa (trong ticks/counts).

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `time` | `int32` | Thời gian quay tối đa. |

### `setTeamMode`

```lua
setTeamMode(teamSide, mode, teamSize)
```

Thiết lập chế độ của một đội và kích thước nhóm.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |
| 2 | `mode` | `int32` | Chế độ nhóm (ví dụ `TM_Single`, `TM_Simul`, `TM_Turns`, `TM_Tag`). |
| 3 | `teamSize` | `int32` | Số lượng thành viên (đối với những người không quay: `1..MaxSimul`, cho các lượt: `>=1`). |

### `setTime`

```lua
setTime(time)
```

Đặt giá trị vòng thời gian hiện tại.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `time` | `int32` | Giá trị đồng hồ hiện tại. |

### `setTimeFramesPerCount`

```lua
setTimeFramesPerCount(frames)
```

Đặt bao nhiêu khung tương ứng với một số lượng đồng hồ.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `frames` | `int32` | Các khung hình cho mỗi đồng hồ đếm. |

### `setWinCount`

```lua
setWinCount(teamSide, wins)
```

Đặt số chiến thắng cho một đội.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `teamSide` | `int` | Nhóm đội (`1` hoặc `2`). |
| 2 | `wins` | `int32` | Số người thắng. |

### `sffNew`

```lua
sffNew(filename, isActPal)
```

Lái một tệp SFF hoặc tạo ra một SFF trống.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename`* | `string` | - Không được. SFF con đường tập tin. Nếu bỏ qua, một SFF được tạo ra. |
| 2 | `isActPal`* | `boolean` | Tùy chọn. `false`Nếu.. `true`, chuẩn bị SFFv1 để nhận ACT dải. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `sff` | `Sff` | SFF sử dụng dữ liệu. |

### `shutdown`

```lua
shutdown()
```

Kiểm tra xem việc đóng cửa đã được yêu cầu hay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `shutdown` | `boolean` | `true` nếu cờ đóng cửa toàn cầu được thiết lập. |

### `sleep`

```lua
sleep(seconds)
```

Blok script hiện tại trong một số giây.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `seconds` | `number` | Thời gian ngủ, trong vài giây nữa. |

### `sndNew`

```lua
sndNew(filename)
```

Lắp file của SND.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `filename` | `string` | SND file path. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `snd` | `Snd` | SND sử dụng dữ liệu. |

### `sndPlay`

```lua
sndPlay(snd, group, number, volumescale, pan, loopstart, loopend, startposition, keepOnMatchEnd)
```

Chơi một âm thanh từ vật thể SND.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `snd` | `Snd` | SND sử dụng dữ liệu. |
| 2 | `group` | `int32` | Số nhóm âm thanh. |
| 3 | `number` | `int32` | Số âm thanh trong nhóm. |
| 4 | `volumescale`* | `int32` | Tùy chọn. Tầm: `100`. Skala khối lượng (phần trăm). |
| 5 | `pan`* | `float32` | tùy chọn. mặc định: `0.0`. Offset từ trung tâm màn hình; âm trái, tích cực phải. |
| 6 | `loopstart`* | `int` | Tầm: `0`, vị trí khởi động vòng lặp. |
| 7 | `loopend`* | `int` | Tự chọn, mặc định: `0`, vị trí cuối vòng lặp. |
| 8 | `startposition`* | `int` | Tự chọn, mặc định: `0`, vị trí khởi động. |
| 9 | `keepOnMatchEnd`* | `boolean` | `false`, hãy để phát lại này kết thúc qua việc dọn dẹp trận đấu tiếp theo. |

### `sndPlaying`

```lua
sndPlaying(snd, group, number)
```

Kiểm tra xem âm thanh nhất định đang được phát hiện.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `snd` | `Snd` | SND sử dụng dữ liệu. |
| 2 | `group` | `int32` | Số nhóm âm thanh. |
| 3 | `number` | `int32` | Số âm thanh trong nhóm. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `playing` | `boolean` | `true` nếu âm thanh đang chơi. |

### `sndStop`

```lua
sndStop(snd, group, number)
```

Ngừng âm thanh từ vật thể SND.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `snd` | `Snd` | SND sử dụng dữ liệu. |
| 2 | `group` | `int32` | Số nhóm âm thanh. |
| 3 | `number` | `int32` | Số âm thanh trong nhóm. |

### `startPreloads` (nightly build only)

```lua
startPreloads()
```

main.lua gọi khi các mô-đun được tải.

### `stopAllCharSounds`

```lua
stopAllCharSounds()
```

Ngừng âm thanh của nhân vật.

### `stopBgm`

```lua
stopBgm()
```

Ngừng nghe nhạc nền.

### `stopSnd`

```lua
stopSnd()
```

*[Chuyển hướng](#functions_redirection)*
Ngừng âm thanh của nhân vật.

### `storyboardCanceled`

```lua
storyboardCanceled()
```

Kiểm tra xem người chơi đã hủy bản storyboard mới nhất hay không.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `canceled` | `boolean` | `true` nếu storyboard bị hủy qua Esc hoặc khóa hủy. |

### `synchronize`

```lua
synchronize()
```

Đồng bộ với các hệ thống bên ngoài (e.g. netplay).

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `success` | `boolean` | `true` nếu sự đồng bộ hóa thành công, `false` nếu một cảnh báo không chết xảy ra. |

### `textImgAddPos`

```lua
textImgAddPos(ts, dx, dy)
```

Tháo lại vị trí của một text sprite bằng số lượng được đưa ra.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `dx` | `float32` | X offset để thêm. |
| 3 | `dy` | `float32` | Y so sánh để thêm. |

### `textImgAddText`

```lua
textImgAddText(ts, text)
```

Thêm văn bản vào một đoạn văn bản hiện có.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `text` | `string` | Văn bản để thêm (không có dòng mới tự động). |

### `textImgApplyVel`

```lua
textImgApplyVel(ts, source)
```

Sao chép cài đặt tốc độ từ một bản văn khác.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Text sprite dữ liệu người dùng để sửa đổi. |
| 2 | `source` | `TextSprite` | Nguồn văn bản sprite có tốc độ được sao chép. |

### `textImgDebug`

```lua
textImgDebug(ts, prefix)
```

Bác in thông tin về debug về một người viết thư.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `prefix`* | `string` | Tờ văn bản tùy chọn được in trước thông tin debug. |

### `textImgDraw`

```lua
textImgDraw(ts, layer)
```

Quay vẽ một dòng chữ.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `layer`* | `int16` | Tầng để vẽ (đặc định là `ts.layerno`). |

### `textImgGetTextWidth`

```lua
textImgGetTextWidth(ts, text)
```

Đo chiều rộng của chuỗi văn bản cho một phông chữ.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `text` | `string` | Thư để đo. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `width` | `number` | Độ rộng của văn bản được hiển thị bằng pixel. |

### `textImgNew`

```lua
textImgNew()
```

Tạo một đoạn văn trống mới.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `ts` | `TextSprite` | Dữ liệu người dùng được tạo ra mới. |

### `textImgReset`

```lua
textImgReset(ts, parts)
```

Đặt lại một text sprite đến các giá trị ban đầu của nó.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `parts`* | `table` | Tùy chọn.<br>Nếu bỏ qua hoặc `nil`, đặt lại tất cả mọi thứ. Nếu được cung cấp, phải là một bảng chuỗi giống như mảng, mỗi một trong số: <br>- `"pos"`  ⁇  đặt lại vị trí để ban đầu<br>- `"scale"`  ⁇  đặt lại quy mô để ban đầu<br>- `"window"`  ⁇  đặt lại cửa sổ để ban đầu<br>- `"velocity"`  ⁇  đặt lại tốc độ để ban đầu<br>- `"text"`  ⁇  đặt lại văn bản để ban đầu<br>- `"palfx"`  ⁇  xóa PalFX<br>- `"delay"`  ⁇  đặt lại thời gian trễ văn bản |

### `textImgSetAccel`

```lua
textImgSetAccel(ts, ax, ay)
```

Thiết lập tốc độ mỗi khung cho một text sprite.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `ax` | `float32` | X tăng tốc. |
| 3 | `ay` | `float32` | Y tăng tốc. |

### `textImgSetAlign`

```lua
textImgSetAlign(ts, align)
```

Thiết lập sự sắp xếp văn bản cho một sprite văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `align` | `int32` | Giá trị sắp xếp (thường xuyên cụ thể cho engine, e.g. left/center/right). |

### `textImgSetAngle`

```lua
textImgSetAngle(ts, angle)
```

Đặt góc quay cho một text sprite.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `angle` | `float32` | góc quay bằng độ. |

### `textImgSetBank`

```lua
textImgSetBank(ts, bank)
```

Thiết lập chỉ số ngân hàng phông chữ cho một dòng văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `bank` | `int32` | Chỉ số ngân hàng chữ. |

### `textImgSetColor`

```lua
textImgSetColor(ts, r, g, b, a)
```

Đặt màu RGBA cho một bản văn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `r` | `int32` | Thành phần đỏ (0 ⁇ 255). |
| 3 | `g` | `int32` | Thành phần xanh (0 ⁇ 255). |
| 4 | `b` | `int32` | Thành phần màu xanh (0 ⁇ 255). |
| 5 | `a`* | `int32` | Tùy chọn: mặc định: `255`, thành phần Alpha (0 ⁇ 255). |

### `textImgSetFocalLength`

```lua
textImgSetFocalLength(ts, fLength)
```

Thiết lập độ dài trọng tâm được sử dụng để chiếu góc nhìn trên một đoạn văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `fLength` | `float32` | Giá trị độ dài trọng tâm. |

### `textImgSetFont`

```lua
textImgSetFont(ts, fnt)
```

Đưa một đối tượng phông chữ đến một bản văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `fnt` | `Fnt` | Font dữ liệu người dùng để sử dụng. |

### `textImgSetFriction`

```lua
textImgSetFriction(ts, fx, fy)
```

Thiết lập sự soá áp dụng cho tốc độ của một bản văn sprite mỗi cập nhật.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `fx` | `float32` | Tỷ lệ x. |
| 3 | `fy` | `float32` | Y yếu tố soá. |

### `textImgSetLayerno`

```lua
textImgSetLayerno(ts, layer)
```

Thiết lập lớp vẽ cho một văn bản sprite.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `layer` | `int16` | Số lớp. |

### `textImgSetLocalcoord`

```lua
textImgSetLocalcoord(ts, width, height)
```

Cài đặt không gian phối hợp địa phương cho một text sprite.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `width` | `float32` | Độ rộng các phối hợp địa phương. |
| 3 | `height` | `float32` | Độ cao phối hợp địa phương. |

### `textImgSetMaxDist`

```lua
textImgSetMaxDist(ts, xDist, yDist)
```

Đặt khoảng cách hiển thị tối đa cho một đoạn văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `xDist` | `float32` | Khoảng cách X tối đa. |
| 3 | `yDist` | `float32` | Khoảng cách Y tối đa. |

### `textImgSetPos`

```lua
textImgSetPos(ts, x, y)
```

Đặt vị trí của một text sprite.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `x`* | `float32` | Tùy chọn. X vị trí; nếu bỏ qua, sử dụng đầu X bù đắp. |
| 3 | `y`* | `float32` | Tùy chọn. vị trí Y; nếu bị bỏ qua, sử dụng sự thay thế Y ban đầu. |

### `textImgSetProjection`

```lua
textImgSetProjection(ts, projection)
```

Thiết lập chế độ chiếu cho một text sprite.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `projection` | `int32\|string` | Chế độ chiếu. Có thể là một liên tục engine số, hoặc một trong: <br>- `"orthographic"`<br>- `"perspective"`<br>- `"perspective2"` |

### `textImgSetScale`

```lua
textImgSetScale(ts, sx, sy)
```

Đặt quy mô của một dòng văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `sx` | `float32` | Skala X. |
| 3 | `sy` | `float32` | Tỷ lệ Y. |

### `textImgSetText`

```lua
textImgSetText(ts, text)
```

Đặt nội dung văn bản của một sprite văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `text` | `string` | Văn bản để hiển thị. |

### `textImgSetTextDelay`

```lua
textImgSetTextDelay(ts, delay)
```

Thiết lập độ trì hoãn văn bản mỗi ký tự cho một dòng văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `delay` | `float32` | Sự chậm trễ giữa các ký tự (phần khung, cụ thể cho engine). |

### `textImgSetTextSpacing`

```lua
textImgSetTextSpacing(ts, xSpacing, ySpacing)
```

Đặt khoảng cách văn bản cho một sprite văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `xSpacing` | `float32` | Khoảng cách văn bản ngang. |
| 3 | `ySpacing` | `float32` | Khoảng cách văn bản thẳng đứng. |

### `textImgSetTextWrap`

```lua
textImgSetTextWrap(ts, wrap)
```

Đặt gói văn bản cho một nước hoa văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `wrap` | `boolean\|string\|number` | `true`/`false`, hoặc một giá trị bao bì như `w`, `c` hoặc `n`. |

### `textImgSetTrans` (nightly build only)

```lua
textImgSetTrans(ts, trans, src, dst)
```

Set mixing for a text sprite, như với trans và alpha trong nền sân đấu. `default` giữ alpha của màu phông chữ.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `trans` | `string` | `default`, `none`, `add`, `add1`, `addalpha`, `sub` hay `subadd`. |
| 3 | `src`* | `int32` | Tùy chọn. Source alpha factor (0 ⁇ 255). Tránh sử dụng mặc định trans. |
| 4 | `dst`* | `int32` | Tùy chọn. Tỷ số alpha điểm đến (0 ⁇ 255). |

### `textImgSetVelocity`

```lua
textImgSetVelocity(ts, vx, vy)
```

Đặt tốc độ cho một đoạn văn.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `vx` | `float32` | Tốc độ X. |
| 3 | `vy` | `float32` | Tốc độ Y. |

### `textImgSetWindow`

```lua
textImgSetWindow(ts, x1, y1, x2, y2)
```

Đặt cửa sổ cắt cho một text sprite.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `x1` | `float32` | Xích số bên trái. |
| 3 | `y1` | `float32` | Điểm phối hợp cao nhất. |
| 4 | `x2` | `float32` | Điểm phối hợp đúng. |
| 5 | `y2` | `float32` | Điểm liên kết dưới. |

### `textImgSetXAngle`

```lua
textImgSetXAngle(ts, xangle)
```

Thiết lập góc quay xung quanh trục X cho một đoạn văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `xangle` | `float32` | góc quay trục X. |

### `textImgSetXShear`

```lua
textImgSetXShear(ts, xshear)
```

Đặt X shear (nghĩa theo kiểu chữ viết tắt) cho một đoạn văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `xshear` | `float32` | Giá trị cắt dọc theo X. |

### `textImgSetYAngle`

```lua
textImgSetYAngle(ts, yangle)
```

Thiết lập góc quay xung quanh trục Y cho một đoạn văn bản.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |
| 2 | `yangle` | `float32` | Vòng quay trục Y. |

### `textImgUpdate`

```lua
textImgUpdate(ts)
```

Cập nhật trạng thái nội bộ của một bản văn (nơi, chậm trễ, v.v.).

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `ts` | `TextSprite` | Dữ liệu người dùng văn bản. |

### `toggleClsnDisplay`

```lua
toggleClsnDisplay(state)
```

Đổi bật hiển thị các hộp va chạm.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `state`* | `boolean` | Nếu được cung cấp, thiết lập hộp sập hiển thị on/off; nếu không chuyển đổi nó. |

### `toggleDebugDisplay`

```lua
toggleDebugDisplay(mode)
```

Chuyển đổi hoặc vòng quay debug hiển thị.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `mode`* | `any` | Nếu được cung cấp, chỉ cần bật màn hình debug. Nếu bị bỏ qua, chuyển trình debug qua các ký tự và cuối cùng vô hiệu hóa nó. |

### `toggleFullscreen`

```lua
toggleFullscreen(state)
```

Nhập chế độ màn hình toàn bộ.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `state`* | `boolean` | Nếu được cung cấp, đặt màn hình đầy đủ on/off; nếu không chuyển đổi nó. |

### `toggleLifebarDisplay`

```lua
toggleLifebarDisplay(hide)
```

Nhấp vào tầm nhìn của lifebar.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `hide`* | `boolean` | Nếu được cung cấp, ẩn (`true`) hoặc cho (`false`) lifebar; nếu không chuyển đổi. |

### `toggleMaxPowerMode`

```lua
toggleMaxPowerMode(state)
```

Nhập chế độ gian lận "capacity max".

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `state`* | `boolean` | Nếu được cung cấp, đặt chế độ năng lượng tối đa on/off; nếu không chuyển đổi nó. Khi được bật, tất cả các người chơi gốc sẽ được đặt lên mức tối đa của họ. |

### `toggleNoSound`

```lua
toggleNoSound(state)
```

Đổi lại phát âm toàn cầu.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `state`* | `boolean` | Nếu được cung cấp, đặt on/off câm; nếu không chuyển đổi nó. |

### `togglePause`

```lua
togglePause(state)
```

Đổi lại game pause.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `state`* | `boolean` | Nếu được cung cấp, đặt pause on/off; nếu không chuyển đổi nó. |

### `togglePlayer`

```lua
togglePlayer(playerNo)
```

Khả năng hoặc vô hiệu hóa tất cả các trường hợp của một người chơi nhất định.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `playerNo` | `int32` | Số người chơi (1 dựa trên). |

### `toggleVSync`

```lua
toggleVSync(mode)
```

Đổi lại đồng bộ chiều dọc (VSync).

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `mode`* | `int` | Nếu được cung cấp, đặt khoảng thời gian trao đổi trực tiếp; nếu không chuyển đổi giữa `0` và `1`. |

### `toggleWireframeDisplay`

```lua
toggleWireframeDisplay(state)
```

Nhập vào chế độ hiển thị khung dây (chỉ có debug).

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `state`* | `boolean` | Nếu được cung cấp, thiết lập màn hình hiển thị wireframe on/off; nếu không chuyển đổi nó. |

### `updateVolume`

```lua
updateVolume()
```

Cập nhật âm nhạc nền để phù hợp với cài đặt hiện tại.

### `validatePal`

```lua
validatePal(palReq, charRef)
```

Thiết lập chỉ số bảng màu yêu cầu cho một ký tự.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `palReq` | `int` | Số bảng yêu cầu (1 dựa trên). |
| 2 | `charRef` | `int` | Chỉ số ký tự dựa trên 0 trong danh sách chọn. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `validPal` | `int` | Số palette được xác nhận bởi engine (có thể khác với `palReq` tùy thuộc vào cấu hình ký tự). |

### `version`

```lua
version()
```

Nhận chuỗi phiên bản engine.

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `ver` | `string` | Phiên bản engine và thời gian xây dựng. |

### `waveNew`

```lua
waveNew(path, group, sound, max)
```

Lắp lên âm thanh từ một tập tin SND bằng cách sử dụng một cặp group/sound.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `path` | `string` | Đường đến container SND. |
| 2 | `group` | `int32` | Số nhóm trong SND. |
| 3 | `sound` | `int32` | Số âm thanh trong SND. |
| 4 | `max`* | `uint32` | Tùy chọn. Tầm: `0`. giới hạn quét tối đa được chuyển sang tải SND. Nếu không bằng 0, tải dừng lại sau khi nhập phù hợp đầu tiên và cũng từ bỏ sau khi quét nhiều mục mà không phù hợp. |

**Giá trị trả về**

| Tên | Kiểu | Mô tả |
| --- | --- | --- |
| `sound` | `Sound` | Dữ liệu âm thanh của người dùng chứa dữ liệu âm thanh tải. |

### `wavePlay`

```lua
wavePlay(s, group, number)
```

Chơi một âm thanh từ vật thể `Sound` trên hồ bơi kênh âm thanh chung.

**Tham số**

| # | Tên | Kiểu | Mô tả |
| --- | --- | --- | --- |
| 1 | `s` | `Sound` | Dữ liệu người dùng hợp lý. |
| 2 | `group`* | `int32` | Tầm: `0`, số nhóm tùy chọn. |
| 3 | `number`* | `int32` | - `0`, số âm thanh tùy chọn trong nhóm |

<a name="lua-triggers"></a>
## <a name="functions_triggers">Lua kích hoạt </a>

Các chức năng kích hoạt do engine bên ngoài vào Lua không được ghi lại chi tiết tại thời điểm này. Dưới đây là danh sách chúng theo thứ tự bảng chữ cái.

Họ hoặc hoạt động tương tự như CNS/ZSS trigger trigger trả về một int boolean trong CNS trở lại `true` hoặc `false` trong Lua thay vì `1` hoặc `0`Tất cả các chức năng đều nhạy cảm với trường hợp Lua cả trong trận đấu và sau trận đấu.

<a name="trigger-redirection"></a>
### <a name="functions_redirection">Trigger chuyển hướng </a>

Redirection trả lại `true` nếu nó tìm thấy player/helper, hoặc `false` yêu cầu thành công nếu không. Mã chức năng Lua trigger được sử dụng sau khi chuyển hướng được thực hiện thông qua player/helper phù hợp cho đến khi chuyển hướng khác được sử dụng.
Các chức năng nhúng có dấu hiệu * Đổi hướng* hoạt động giống nhau: chúng hoạt động trên player/helper. phù hợp

```lua
if player(2) then
	print(name()) -- name of player 2
end
```

- `enemy`
- `enemyNear`
- `helper`
- `helperIndex`
- `p2`
- `parent`
- `partner`
- `player`
- `playerId`
- `playerIndex`
- `root`
- `stateOwner`
- `target`

<a name="trigger-functions"></a>
### Hàm Lua tương ứng với trigger

- `aiLevel`
- `airJumpCount`
- `alive`
- `alpha`
- `analog` (nightly build only)
- `angle`
- `anim`
- `animElemNo`
- `animElemTime`
- `animElemVar`
- `animExist`
- `animLength`
- `animLoopCount` (nightly build only)
- `animPlayerNo`
- `animPrefix` (nightly build only)
- `animTime`
- `attack`
- `attackMul`
- `authorName`
- `backEdge`
- `backEdgeBodyDist`
- `backEdgeDist`
- `bgmVar`
- `bindID` (nightly build only)
- `botBoundBodyDist`
- `botBoundDist`
- `bottomEdge`
- `cameraPosX`
- `cameraPosY`
- `cameraZoom`
- `canRecover`
- `clamp`
- `clsnOverlap`
- `clsnVar`
- `comboCount`
- `command`
- `consecutiveWins`
- `const`
- `const1080p`
- `const240p`
- `const480p`
- `const720p`
- `ctrl`
- `customBoundLeft` (nightly build only)
- `customBoundRight` (nightly build only)
- `customBoundZTop` (nightly build only)
- `customBoundZBottom` (nightly build only)
- `debugMode`
- `decisiveRound`
- `defence`
- `defenceMul`
- `displayName`
- `dizzy`
- `dizzyPoints`
- `dizzyPointsMax`
- `drawGame`
- `drawPal`
- `envShakeVar`
- `explodVar`
- `facing`
- `fightScreenState`
- `fightScreenVar`
- `fightTime`
- `firstAttack`
- `frontEdge`
- `frontEdgeBodyDist`
- `frontEdgeDist`
- `fvar`
- `gameHeight`
- `gameMode`
- `gameOption`
- `gameTime`
- `gameVar`
- `gameWidth`
- `getHitVar`
- `groundAngle` (nightly build only)
- `groundLevel`
- `guardBreak`
- `guardCount`
- `guardPoints`
- `guardPointsMax`
- `helperIndexExist`
- `helperVar`
- `hitByAttr`
- `hitCount`
- `hitDefAttr`
- `hitDefVar`
- `hitFall`
- `hitOver`
- `hitOverridden`
- `hitPauseTime`
- `hitShakeOver`
- `hitVelX`
- `hitVelY`
- `hitVelZ`
- `id`
- `ikemenVersion`
- `inCustomAnim`
- `inCustomState`
- `index`
- `inGuardDist`
- `inputTime`
- `inRunState` (nightly build only)
- `introState`
- `isAsserted`
- `isHelper`
- `isHomeTeam`
- `isHost`
- `jugglePoints`
- `lastPlayerId`
- `layerNo`
- `leftEdge`
- `lerp`
- `life`
- `lifeMax`
- `localCoordX`
- `localCoordY`
- `lose`
- `loseKO`
- `loseTime`
- `map`
- `matchNo`
- `matchOver`
- `memberNo`
- `motifState`
- `motifVar`
- `moveContact`
- `moveCountered`
- `moveGuarded`
- `moveHit`
- `moveHitVar`
- `moveReversed`
- `moveType`
- `mugenVersion`
- `name`
- `numEnemy`
- `numExplod`
- `numHelper`
- `numPartner`
- `numPlayer`
- `numProj`
- `numProjId`
- `numStageBg`
- `numTarget`
- `numText`
- `offsetX`
- `offsetY`
- `outroState`
- `p2BodyDistX`
- `p2BodyDistY`
- `p2BodyDistZ`
- `p2DistX`
- `p2DistY`
- `p2DistZ`
- `p2Life`
- `p2MoveType`
- `p2StateNo`
- `p2StateType`
- `palFxVar`
- `palNo`
- `parentDistX`
- `parentDistY`
- `parentDistZ`
- `parentExist`
- `pauseTime`
- `physics`
- `playerIdExist`
- `playerIndexExist`
- `playerNo`
- `playerNoExist`
- `posX`
- `posY`
- `posZ`
- `power`
- `powerMax`
- `prevAnim`
- `prevMoveType`
- `prevStateNo`
- `prevStateType`
- `projCancelTime`
- `projClsnOverlap`
- `projContactTime`
- `projGuardedTime`
- `projHitTime`
- `projVar`
- `receivedDamage`
- `receivedHits`
- `redLife`
- `reversalDefAttr`
- `rightEdge`
- `rootDistX`
- `rootDistY`
- `rootDistZ`
- `roundNo`
- `roundsExisted`
- `roundState`
- `roundsWon`
- `roundTime`
- `runOrder`
- `scaleX`
- `scaleY`
- `scaleZ`
- `score`
- `scoreTotal`
- `screenHeight`
- `screenPosX`
- `screenPosY`
- `screenWidth`
- `selfAnimExist`
- `selfStateNoExist`
- `shader`
- `sign`
- `soundVar`
- `spritePlayerNo` (nightly build only)
- `spriteVar`
- `sprPriority`
- `stageBackEdgeDist`
- `stageBgVar`
- `stageConst`
- `stageFrontEdgeDist`
- `stageTime`
- `stageVar`
- `standby`
- `stateNo`
- `stateType`
- `sysFvar`
- `sysVar`
- `teamLeader`
- `teamMode`
- `teamSide`
- `teamSize`
- `ticksPerSecond`
- `time`
- `timeElapsed`
- `timeMod`
- `timeRemaining`
- `timeTotal`
- `topBoundBodyDist`
- `topBoundDist`
- `topEdge`
- `uniqHitCount`
- `var`
- `velX`
- `velY`
- `velZ`
- `win`
- `winClutch`
- `winHyper`
- `winKO`
- `winPerfect`
- `winSpecial`
- `winTime`
- `xAngle`
- `xShear`
- `yAngle`
- `zoomVar`

<a name="cns-triggers-without-a-lua-function"></a>
### CNS kích hoạt mà không có chức năng Lua

Các kích hoạt này không có hàm Lua cùng tên.

| Trigger | Ở Lua |
|---|---|
| `abs` | `math.abs(x)` |
| `acos` | `math.acos(x)` |
| `aiLevelF` | `aiLevel()`, người đã trả lại một float |
| `animElem` | `animElemTime(n) == 0` đúng khi yếu tố `n` bắt đầu |
| `asin` | `math.asin(x)` |
| `atan` | `math.atan(x)` |
| `atan2` | `math.atan2(y, x)` |
| `ceil` | `math.ceil(x)` |
| `cond` | một tuyên bố của `if`, hoặc `a and b or c` |
| `cos` | `math.cos(x)` |
| `deg` | `math.deg(x)` |
| `e` | `math.exp(1)` |
| `exp` | `math.exp(x)` |
| `float` | không cần thiết: số Lua đã nổi |
| `floor` | `math.floor(x)` |
| `helperName` | `name()` sau khi chuyển hướng với `helper(id)` |
| `ifElse` | một tuyên bố của `if`, hoặc `a and b or c` |
| `ln` | `math.log(x)` |
| `log` | `math.log(x) / math.log(base)` |
| `max` | `math.max(a, b)` |
| `min` | `math.min(a, b)` |
| `p1Name`, `p2Name`, `p3Name`, `p4Name`, `p5Name`, `p6Name`, `p7Name`, `p8Name` | `name(n)` |
| `pi` | `math.pi` |
| `projContact` | `projContactTime(id)` |
| `projGuarded` | `projGuardedTime(id)` |
| `projHit` | `projHitTime(id)` |
| `rad` | `math.rad(x)` |
| `random` | `math.random(0, 999)`, sử dụng máy phát điện ngẫu nhiên đồng bộ của engine |
| `randomRange` | `math.random(min, max)` |
| `round` | `math.floor(x * 10^n + 0.5) / 10^n` cho số `n` |
| `selfCommand` | `command(name)` sau khi chuyển hướng sang người chơi |
| `sin` | `math.sin(x)` |
| `tan` | `math.tan(x)` |

<a name="troubleshooting-scripts"></a>
# <a name="lua_troubleshooting">Sự khắc phục các kịch bản </a>

Khi làm việc với mã Lua, nó hữu ích để in các giá trị trong khi thử nghiệm.

Bắt đầu Ikemen GO từ một phiên dịch dòng lệnh, chẳng hạn như Command Prompt trên Windows hoặc một thiết bị kết thúc trên các hệ thống giống Unix [tập tin hàng loạt](https://en.wikipedia.org/wiki/Batch_file) đó là khởi động engine.

Sử dụng Lua `print()` để đưa ra các giá trị hoặc tính toán vào cửa sổ dòng lệnh:

```lua
print(matchNo())
print(gameMode())
print(getConsecutiveWins(1))
```

Nếu một kịch bản thất bại, hãy kiểm tra các vấn đề phổ biến:

* các dấu ngoặc bị thiếu trong các bảng Lua;
* sử dụng `=` thay vì `==` trong các điều kiện;
* đọc một trường bảng bị thiếu mà không kiểm tra liệu bảng chủ có tồn tại hay không;
* sử dụng hộp tên hàm sai;
* quên `return` sau khi `launchFight` trả lại `false`;
* quên `setMatchNo(-1)` ở cuối một Arcade Path hoặc Story Mode arc.

Đối với tổng hợp Lua, xem tài nguyên học tập Lua liên kết trong [Thông tin chung](#lua_general).
