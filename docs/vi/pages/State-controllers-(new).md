> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/State-controllers-(new).md).

Trang này mô tả các state controller do Ikemen GO bổ sung.

Dùng thanh bên để tìm nhanh một mục.

# <a name="changed_all">Tính năng dùng chung của state controller</a>

Các tính năng dưới đây áp dụng cho cả state controller mới và các state controller kế thừa.

## <a name="changed_all_fightfx">fightfx actions</a>

Các tham số CNS chỉ định hoạt ảnh nhân vật trong *[Statedef]*, *ChangeState*, *SelfState*, *ChangeAnim*, *ChangeAnim2* và *Projectile* nay hỗ trợ tiền tố `F` để nạp hoạt ảnh từ `fightfx.air`. Cách dùng giống tham số `anim` của *Explod*.

**Nightly build only:**
Có thể dùng biểu thức chuỗi làm tiền tố. Ví dụ, engine chấp nhận `anim = ifelse(random < 500, "F", ""), 40`.

**Ví dụ:**
```ini
[Statedef 1000]
anim = F 300
```

## <a name="changed_all_redirectid">RedirectID</a>

`RedirectID` là tham số tùy chọn dùng chung cho state controller, kể cả controller kế thừa. Engine chạy controller trên nhân vật mang PlayerID đã chỉ định. Nhờ đó có thể tác động đến nhân vật đích mà không phải đưa họ vào state tùy chỉnh của nhân vật khác.

Các controller như `ChangeState` và `SelfState` thường dừng đoạn mã state đang chạy. Khi chuyển chúng sang một ID khác với chủ thể chạy state, đoạn mã hiện tại tiếp tục chạy.

**Ví dụ:**
Ví dụ áp dụng hiệu ứng độc làm giảm máu mà không cần chạm đối thủ:

```ini
[State -2, Poison]
type = LifeAdd
trigger1 = <Is the enemy poisoned?> trigger
value = -1
kill = 0
RedirectID = <Enemy id here>
```

Ví dụ tăng một mục map của đội trưởng từ bất kỳ chủ thể nào, với điều kiện mục đó nhỏ hơn `10`:

```ini
[State Test]
type = MapAdd
trigger1 = Player(TeamLeader), Map(SomeLeaderMap) < 10
Map = "SomeLeaderMap"
value = 1
RedirectID = Player(TeamLeader), ID
```

Một số controller có thể không hoạt động với `RedirectID` do cách engine phải xử lý logic, thường liên quan đến thứ tự xử lý nhân vật.
Tài liệu gốc để ngỏ danh sách controller chưa hỗ trợ chuyển đối tượng.

# <a name="new">State controller mới</a>

## <a name="new_assertanalogvector">AssertAnalogVector</a>

Controller này cho phép bật hoặc tắt các vector analog của người chơi bằng mã. Giá trị được giới hạn trong `[-1,1]`. Riêng các cò analog dùng thang `[0,1]`.

**Tham số tùy chọn:**

**leftx = *vector* (float)**
Thiết lập vector tương tự `LeftX`.

**lefty = *vector* (float)**
Thiết lập vector tương tự `LeftY`.

**rightx = *vector* (float)**
Thiết lập vector tương tự `RightX`.

**righty = *vector* (float)**
Thiết lập vector tương tự `RightY`.

**lefttrigger = *vector* (float)**
Thiết lập vector tương tự `LeftTrigger`.

**righttrigger = *vector* (float)**
Thiết lập vector tương tự `RightTrigger`.

**Ví dụ:**
```ini
[State -1, AssertAnalogVector]
type = AssertAnalogVector
leftx = 0.125
lefty = -0.5
rightx = 0
righty = 0
lefttrigger = 0.75
righttrigger = 0
```

## <a name="new_assertcommand">AssertCommand</a>

Bộ điều khiển này cho phép vô hiệu hóa các lệnh của người chơi mà không cần nhấn nút. Nếu người chơi có nhiều lệnh cùng tên, bộ điều khiển sẽ ảnh hưởng đến tất cả chúng.

**Tham số bắt buộc:**

**name = *command_name* (string)**

Chỉ huy để khẳng định.

**Tham số tùy chọn:**

**buffer.time = *time* (int)**

Số ticks để bơm lệnh.

**Ví dụ:**
```ini
[State Test]
type = AssertCommand
trigger1 = time = 10
name = "QCF_x"
buffer.time = 5
```

Khi tham số tên được đặt vào "" (không), một lệnh ngẫu nhiên từ tất cả các lệnh mà nhân vật có sẽ được kích hoạt.

**Ví dụ:**
```ini
[State Test]
type = AssertCommand
trigger1 = time = 10
name = ""
```

## <a name="new_assertinput">AssertInput</a>

Bộ điều khiển này cho phép bạn khẳng định lên đến ba cờ nhập cùng một lúc thông qua sctrl đơn. Tương tự như AssertSpecial, không có giới hạn số lần kiểm soát này được gọi. Mỗi cờ sẽ tự động "không khẳng định" tại mỗi đánh dấu trò chơi, vì vậy bạn phải khẳng định một cờ cho mỗi đánh dấu mà bạn muốn nó hoạt động. Ikemen giải thích cờ nhập giống như nếu các phím nhập tương ứng đã được nhấn.

**Tham số bắt buộc:**

**flag = *flag_name* (string)**
Sợi dây xác định cờ để khẳng định.

**Tham số tùy chọn:**

**flag2 = *flag_name* (string)**
Một lá cờ tùy chọn để khẳng định.

**flag3 = *flag_name* (string)**
Một lá cờ tùy chọn khác để khẳng định.

**flag4 = *flag_name* (string)**
Một lá cờ tùy chọn khác để khẳng định.

**flag5 = *flag_name* (string)**
Một lá cờ tùy chọn khác để khẳng định.

**flag6 = *flag_name* (string)**
Một lá cờ tùy chọn khác để khẳng định.

**flag7 = *flag_name* (string)**
Một lá cờ tùy chọn khác để khẳng định.

**flag8 = *flag_name* (string)**
Một lá cờ tùy chọn khác để khẳng định.

**enabled = *bool* (int)** (nightly build only)
Đặt tham số này lên 0, sẽ vô hiệu hóa các cờ được chỉ định thay vào đó.
Lưu ý: `enabled = 0` vô hiệu hóa các cờ đầu vào, không phải đầu vào nguyên liệu.

**Chi tiết:**
Tên cờ có thể là một trong các phím nhập sau đây (các trường hợp nhạy cảm):
U, D, L, R, a, b, c, x, y, z, s, d, w, m
B, F

**Ví dụ:**
```go
assertInput{
    flag: U;
    flag2: D;
    flag3: L;
    flag4: R;
}

```

## <a name="new_bindtoplayer">BindToPlayer</a> (nightly build only)

Kết nối người chơi với một vị trí cụ thể liên quan đến người chơi với ID.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**ID = *player_id* (int)**

Định nghĩa ID của người chơi để liên kết với.
Giao diện mặc định đến -1, kết thúc liên kết dòng.

**time = *bind_time* (int)**

Chỉ định số tics mà liên kết này nên hiệu quả.
Lỗi mặc định là 1.

**facing = *facing_flag* (int)**

Nếu *facing_flag* là -1, làm cho người chơi luôn đối mặt với hướng ngược lại từ người chơi liên kết trong thời gian liên kết.
Nếu *facing_flag* là 1, làm cho người chơi luôn đối mặt với cùng một hướng như người chơi liên kết trong thời gian liên kết.
Nếu *facing_flag* là 0, người chơi sẽ không quay trở lại bất kể người chơi liên kết làm gì.
Tầm định là 0.

**pos = *pos_x* (float), *pos_y* (float), *pos_z* (float)**

*pos_x*, *pos_y* và *pos_z* xác định các sự trục xuất (từ trục của người chơi liên kết) để liên kết.
Theo mặc định là `0, 0, 0`.

**Lưu ý:**

Một người chơi chỉ có thể bị ràng buộc với một người chơi khác tại một thời điểm.
Nếu người chơi liên kết không còn tồn tại, liên kết sẽ chấm dứt.
Một người chơi không thể liên kết với chính mình, và liên kết với một người chơi đã liên kết với người này hủy bỏ liên kết của người chơi đó.

**Ví dụ:**
```go
bindToPlayer{
    id: p2, ID;
    pos: 30, 0;
    facing: 1;
}
```

## <a name="new_camera">Camera</a> [EXPERIMENTAL]

**SCTRL này vẫn đang thử nghiệm và có thể thay đổi, không có đảm bảo rằng nó sẽ được hỗ trợ như trong các phiên bản IKEMEN Go trong tương lai.**

Thay đổi vị trí camera và cách người chơi tương tác với màn hình và cạnh sân đấu.

**Tham số bắt buộc:**

**view = "*view_type*" (string)**
Định nghĩa loại hình xem để thực hiện.
Các giá trị hợp lệ là "Fighting", "Follow" hoặc "Free" MUGEN theo dõi các neo camera đến một điểm cụ thể player/helper free không bị ràng buộc bởi bất cứ điều gì ngoài những hạn chế của camera.

**Tham số tùy chọn:**

**pos = *x*, *y* (float, float)**
Điều này nên được sử dụng trong Free view, vì nó cho phép một nhân vật trực tiếp kiểm soát các giá trị vị trí camera.
**followid = *id* (int)**
Khi trong View Follow và một player/helper ID được chỉ định trong tham số này, camera sẽ bắt đầu theo dõi player/helper.

**Chi tiết:**
Khi trong Free view, Screenbound và Movecamera sẽ không ảnh hưởng đến vị trí camera hoặc char. Follow view sẽ chỉ bị ảnh hưởng bởi Screenbound/Movecamera từ người chơi đang theo dõi (điều này có thể thay đổi trong tương lai).

**Ví dụ:**
```go
camera{
    view: "Free";
    pos.x: 0;
    pos.y: 0;
}

```

## <a name="new_changemovelist">ChangeMovelist</a>

Chọn danh sách chuyển động được gán trong tệp DEF của nhân vật nên được hiển thị trong danh sách lệnh menu Pause.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**value = *movelist_index* (int)**
Định chỉ mục của danh sách di động để sử dụng.

Các tệp danh sách chuyển động được chỉ định trong tệp DEF của nhân vật, dưới nhóm `[Files]`. `movelist` và `movelist0` đều tham khảo chỉ số 0.

**Ví dụ:**
```ini
[State 5900, Evil Ryu movelist]
type = ChangeMovelist
trigger1 = PalNo > 6
value = 1
```

## <a name="new_customboundset">CustomBoundSet</a> (nightly build only)

Đặt ranh giới chuyển động cho một người chơi riêng lẻ trên các trục X, Z hoặc cả hai.

Biên giới tùy chỉnh ảnh hưởng đến hạn chế chuyển động, kích hoạt liên quan đến cạnh, đẩy góc.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**left = *left_bound* (float)**

Định nghĩa ranh giới bên trái.
Nếu bị bỏ qua, ranh giới bên trái tùy chỉnh hiện tại được giữ lại hoặc ranh giới bên trái trạng thái mặc định được sử dụng nếu không có ranh giới tùy chỉnh hoạt động.

**right = *right_bound* (float)**

Định nghĩa ranh giới đúng.
Nếu bị bỏ qua, ranh giới phải tùy chỉnh hiện tại được giữ lại hoặc ranh giới phải giai đoạn mặc định được sử dụng nếu không có ranh giới tùy chỉnh hoạt động.

**ztop = *z_top_bound* (float)**

**zbottom = *z_bottom_bound* (float)**

Đặt các giới hạn phía sau và phía trước của chuyển động của người chơi trên trục Z trong các tọa độ thế giới. Một cạnh bị bỏ qua giữ lại giá trị tùy chỉnh hiện tại của nó, hoặc mặc định đến cạnh sân đấu vật lý tương ứng (`topbound` hoặc `botbound`) [Độ sâu](#new_depthbound) được kích hoạt.

**time = *time* (int)**

Số ticks các ranh giới tùy chỉnh vẫn hoạt động. mặc định là 1. Sử dụng -1 trong thời gian không xác định. Mỗi trục giữ được bộ hẹn giờ riêng của mình. Chỉ cập nhật Z duy trì cài đặt X và ngược lại. Với `time = 0`, cung cấp một cạnh xóa trục đó. Với `time = 0` và không có cạnh, cả hai trục được xóa.

**camerabound = *bound_flag* (bool)**

Nếu được đặt lên 1, cả biên giới camera và biên giới tùy chỉnh đều được áp dụng. Nếu được đặt lên 0, chỉ có biên giới tùy chỉnh được áp dụng, cho phép người chơi di chuyển ra ngoài màn hình hiển thị.
Lỗi mặc định là 1.

**postype = *position_type* (string)**

Chỉ định vị trí tham chiếu cho các cạnh được cung cấp.

- `None`: Các định vị giai đoạn tuyệt đối.
- `Stage`: Tương đối với các cạnh sân đấu gốc tương ứng. ví dụ, một `ztop` tích cực và một `zbottom` âm hạn chế độ sâu được chơi.

Theo mặc định là `None`.

**Chi tiết:**

Tất cả bốn cạnh đều sử dụng các phối hợp thế giới và không được quy mô bởi localcoord của người chơi hoặc bị ảnh hưởng bởi đối mặt.

Những người giúp đỡ thừa hưởng giới hạn của bố mẹ khi được tạo ra.

Sử dụng `CustomBoundLeft`, `CustomBoundRight`, `CustomBoundZTop` và `CustomBoundZBottom` để lấy lại các cạnh được cấu hình.

Trong khi người chơi có giới hạn Z tùy chỉnh, `TopBoundDist`, `BotBoundDist` và các biến thể khoảng cách cơ thể của họ đo khoảng cách với những giới hạn đó. Các viên đạn của người chơi cũng sử dụng chúng khi kiểm tra `projdepthbound`. Chỉ có giới hạn X tùy chỉnh, hoặc một khi giới hạn Z tùy chỉnh hết hạn hoặc được xóa, các kiểm tra này sử dụng `topbound` và `botbound` của sân đấu.

Trên Z, `camerabound = 1` cũng áp dụng biên màn hình Z của nhân vật khi [ScreenBound](State-controllers-(changed).md#changed_screenbound_value) với `camerabound = 0`, nhân vật có thể đi ra ngoài màn hình đến giới hạn độ sâu tùy chỉnh.

**Ví dụ:**

Keep this player between Z = -80 and Z = 120:

```ini
[State 0, Limit depth]
type = CustomBoundSet
trigger1 = Time = 0
ztop = -80
zbottom = 120
time = -1
```

Giới hạn người chơi cho một khu vực cụ thể cho 120 ticks:
```ini
    [State Test]
    type = CustomBoundSet
    trigger1 = Time = 0
    left = -200
    right = 200
    time = 120
```

Cho phép người chơi di chuyển bên ngoài ranh giới camera trong khi vẫn nằm trong ranh giới sân đấu bình thường:
```ini
    [State Test]
    type = CustomBoundSet
    trigger1 = 1
    postype = Stage
    left = 0
    right = 0
    camerabound = 0
```

Khôi phục các ranh giới bình thường:
```ini
    [State Test]
    type = CustomBoundSet
    trigger1 = Time = 120
    time = 0
```

## <a name="new_depth">Depth</a>

Thay đổi tạm thời kích thước độ sâu của người chơi cho 1 khung hình. tương tự như chiều rộng trong chức năng.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**edge = *edgedepth_front*, *edgedepth_back* (int, int)**
Đặt độ sâu cạnh của người chơi ở phía trước và phía sau. Độ sâu cạnh xác định người chơi có thể đến gần như thế nào với phía trên và botbound của màn hình. Các tham số này mặc định là 0,0 nếu bỏ qua.

**player = *playdepth_front*, *playdepth_back* (int, int)**
Đặt độ sâu của người chơi phía trước và phía sau. Độ sâu của người chơi xác định mức độ gần người chơi có thể đi đến độ sâu của người chơi khác và cũng xác định khu vực độ sâu có thể được tìm thấy của một người chơi. Các tham số này mặc định là 0,0 nếu bỏ qua

**Hình ngữ pháp thay thế:**
**giá trị = giá trị = depth_front, *depth_back* (int, int)**
Đây là một cú pháp viết tắt để đặt cả độ sâu cạnh và độ sâu người chơi cùng một lúc.

**Ví dụ:**
```ini
[State Test]
type = Depth
trigger1 = P2StateType = A
value = 0, 0
player = 40, 0
edge = 0, 0
```

## <a name="new_depthbound">DepthBound</a> (nightly build only)

Kiểm soát liệu giới hạn Z vật lý của sân đấu (`topbound` và `botbound`) có áp dụng cho nhân vật hay không. Sử dụng [ScreenBound](State-controllers-(changed).md#changed_screenbound_value) để kiểm soát giới hạn màn hình Z.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**value = *bound_flag* (boolean)**
Nếu bound_flag là 0, người chơi sẽ được phép di chuyển ra khỏi ranh giới z. Nếu 1, người chơi bị hạn chế trong các ranh giới.
Các mặc định đến 0 nếu bỏ qua.

**movecamera = *move_z_flag* (boolean)**
Nếu 1, chỉ định rằng camera nên quay để theo người chơi theo hướng z.
Các mặc định đến 0 nếu bỏ qua.

**Ví dụ:**
```ini
[State Test]
type = DepthBound
trigger1 = StateType = H
value = 1
movecamera = 0
```

## <a name="new_dialogue">Dialogue</a>

Đề xuất dữ liệu đối thoại được hiển thị ngay trước khi lifebar gọi trận đấu trong vòng đầu tiên (phần cuối cùng của RoundState = 1) hoặc tại khung hoạt động cuối cùng của vòng cuối cùng (RoundState = 4, ngay trước khi màn hình bắt đầu sụp đổ). Nếu nhiều hơn 1 người chơi gọi sctrl này, người sẽ kết thúc khởi động đối thoại được chọn ngẫu nhiên.

**Tham số bắt buộc:**

**textX = "*dialogue_info*" (string)**
Dòng chứa thông tin cần thiết để hiển thị đối thoại. Có thể có nhiều tham số * văn bản* được gán, mỗi tham số được kết hợp với các con số theo thứ tự tăng lên. Các tham số lưu trữ cả văn bản, cũng như các mã thông báo tùy chọn (được bao gồm trong cặp <>) để kiểm soát các khía cạnh khác của đối thoại (được liệt kê dưới đây).

**Tham số tùy chọn:**

**hidebars = *bars_flag* (int)**
Đặt nonzero để ẩn các thanh cứu hộ ngay khi sctrl được gọi (tầm định lifebar chỉ được ẩn khi cuộc đối thoại thực tế bắt đầu).

**force = *force_flag* (int)**
Đặt không bằng 0 để bắt đầu cuộc đối thoại ngay lập tức, phớt lờ các quy tắc bình thường.

Cách đối thoại được hiển thị sẽ trông như thế nào (m vị trí, kiểu khuôn mặt mặc định, định nghĩa nền, thời gian mặc định giữa văn bản, vv) được kiểm soát bởi các tham số `[Dialogue Info]` screenpack (xem system.def phân phối với engine cho một ví dụ làm việc). Theo mặc định người chơi gọi bộ điều khiển trạng thái sẽ sử dụng các tham số screenpack kèm theo *p1* và *enemy(0) * của anh ta sẽ được gán để sử dụng các tham số *p2* (điều này có thể điều chỉnh thông qua mã thông báo văn bản).

Với các tham số screenpack thích hợp, bạn có thể bỏ qua tham số *text* tiếp theo trong cuộc đối thoại thông qua nhấn nút, mà không kết thúc tất cả cùng nhau. Nếu nhóm screenpack này bị thiếu, đối thoại sẽ không được khởi động (chỉ số mặc định `enabled` là 0).

**Các mã thông báo văn bản tùy chọn**

Các token được đặt trước với *pX* (nơi X là 1 hoặc 2) đề cập đến các tham số screenpack `[Dialogue Info]` được đặt trước theo cùng một cách. Một số token chấp nhận lập luận * chuyển hướng* chỉ ra tài sản người chơi nào (sprite, âm thanh, anim, trạng thái) nên được sử dụng.

Sau việc chuyển hướng được hỗ trợ:
- `self`: chuyển hướng sang người chơi đã gọi sctrl
- `playerno(X)`: chuyển hướng đến [playerno](Triggers-(new).md#new_playerno) X
- `enemy(X)`: chuyển hướng sang kẻ thù X của người chơi đã gọi sctrl (được mặc định là 0, kẻ thù đầu tiên, nếu ngăn cản bị bỏ qua)
- `partner(X)`: chuyển hướng sang đối tác X của người chơi đã gọi sctrl (được mặc định là 0, đối tác đầu tiên, nếu không có dấu phím)
- `enemyname(name)`: chuyển hướng sang kẻ thù với tên phù hợp (chỉ số nội bộ `name` được chỉ định trong tệp DEF)
- `partnername(name)`: chuyển hướng đến đối tác với tên phù hợp (pharameter `name` nội bộ được chỉ định trong tệp DEF)

**Danh sách token:**
- `<pX>`: thay đổi bên hộp thoại nào (giao dịch X bằng 1 hoặc 2) nên được sử dụng để hiển thị văn bản.
- `<pXname=name>`: thay đổi tên bên của pX hiển thị trong cuộc đối thoại vào chuỗi trong các dấu chỉ trích
- `<pXname=redirection>`: thay đổi tên bên của pX hiển thị trong cuộc đối thoại cho tên màn hình người chơi được chuyển hướng (như được xác định trong tham số tên màn hình trong tệp .DEF)
- `<pXface=redirection,group_or_anim,sprite_no>`: thay đổi pX nhóm sprite bên và chỉ số được sử dụng để hiển thị chân dung khuôn mặt. Nếu chỉ có một giá trị được gán, nó được coi như một hoạt hình để chơi trong khi chân dung đang hoạt động screenpack (và rơi trở lại với những nếu các loại rượu được chỉ định bị thiếu), trừ khi *group_or_anim* được thiết lập là -1, trong trường hợp này rendering mặt hoàn toàn vô hiệu.
- `<sound=redirection,group_no,sound_no,volumescale>`: chơi lại một âm thanh. Đối số *volumescale* là tùy chọn (được mặc định đến 100).
- `<anim=redirection,anim_no>`: thay đổi số hành động của hoạt hình của người chơi
- `<state=redirection,state_no>`: thay đổi số trạng thái của người chơi
- `<map=redirection,map_name,value,map_type>`: sửa đổi bản đồ của người chơi. *map_type* kiểm soát loại hoạt động trên bản đồ nên được thực hiện (`set`: tương đương với [MapSet](State-controllers-(new).md#new_mapset), `add`: tương đương với [Thêm Map](State-controllers-(new).md#new_mapadd)),
- `<displayname=redirection>`: một phần văn bản đối thoại được thay thế tự động bằng tên hiển thị người chơi được chuyển hướng (như được chỉ định trong tham số tên hiển thị trong tệp .DEF)
- `<wait=ticks>`: số lượng ticks trì hoãn trước khi sctrl tiếp tục phân tích các tham số văn bản

Ví dụ, mã dưới đây hiển thị Symphony of the Night (trong) cảnh cắt nổi tiếng được tái tạo với Dialogue sctrl, sử dụng các token tiên tiến khác nhau (để nhớ rằng trong hầu hết các trường hợp, khi bạn không cần phải chuyển đổi face sprites, chơi voiceover hoặc điều chỉnh thời gian, token *text* duy nhất thường được sử dụng là `<pX>`)

Nhấp vào hình ảnh để xem video tương ứng với mã dưới đây.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/BbUnJT9KnnU/0.jpg)http://www.youtube.com/watch?v=BbUnJT9KnnU "Ikemen GO SotN cutscene")

**Ví dụ:**
```ini
[State 191, Dialogue]
type = Dialogue
trigger1 = enemy,Name="Demitri Maximoff"
hidebars = 1
text1 = "<p1><p1face=self,9100,0><p2face=enemy,9100,4><sound=self,9100,0>Die monster.<wait=60> You don't belong in this world!"
text2 = "<p2><sound=enemy,9100,0>It was not by my hand that I am once again given flesh.<wait=120> I was called here by humans, who wish to pay me tribute.<wait=170>"
text3 = "<p1><p1face=self,9100,1><sound=self,9100,1>Tribute!?!<wait=30> You steal men's souls, and make them your slaves!<wait=90>"
text4 = "<p2><p2face=enemy,9100,2><sound=enemy,9100,1>Perhaps the same could be said of all religions...<wait=30>"
text5 = "<p1><p1face=self,9100,7><sound=self,9100,2>Your words are as empty as your soul!<wait=80><p1face=self,9100,4> Mankind ill needs a savior such as you!<wait=70>"
text6 = "<p2><p2face=enemy,9100,5><sound=enemy,9100,2>What is a man?<wait=75><p1face=self,9100,2> A miserable little pile of secrets!<wait=75> But enough talk...<wait=30> Have at you!"

[State 180, Dialogue]
type = Dialogue
trigger1 = Win && enemy,Name="Demitri Maximoff"
text1 = "<p2><p1face=self,9100,6><p2face=enemy,9100,3><sound=enemy,9200,0><anim=self,0><state=enemy,5500>How?<wait=120> How is that I have been so defeated?<wait=120>"
text2 = "<p1><p1face=self,9100,3><sound=self,9200,0><displayname=enemy>, you have been doomed ever since you lost the ability to love.<wait=20>"
text3 = "<p2><p2face=enemy,9100,0><sound=enemy,9200,1>Ah...<wait=90> sarcasm.<p1face=self,9100,5><wait=40><state=self,186>"
```

## <a name="new_dizzyset">DizzySet</a>

Đặt cờ Dizzy của người chơi. Trong thời gian cờ này được thiết lập, con số cúm không được đặt lại và văn bản cúm count lifebar sẽ ở trên màn hình.

**Tham số bắt buộc:**

**value = *dizzy_flag* (int)**
Đặt không bằng 0 để thêm cờ Dizzy, hoặc 0 để loại bỏ nó.

**Ví dụ:**
```go
dizzySet{value: 1}
```

## <a name="new_dizzypointsadd">DizzyPointsAdd</a>

Thêm số tiền được chỉ định vào các điểm chóng mặt của người chơi.

**Tham số bắt buộc:**

**value = *add_amt* (int)**
*add_amt* là số để thêm vào điểm chóng mặt của người chơi.

**absolute = *abs_flag* (bool)**
Nếu được đặt lên 1, giá trị không được chia bằng nhân viên phòng thủ của người chơi.

**Ví dụ:**
```go
dizzyPointsAdd{value: 10}
```

## <a name="new_dizzypointsset">DizzyPointsSet</a>

Đặt số điểm chóng mặt mà người chơi có.

**Tham số bắt buộc:**

**value = *set_amt* (int)**
*set_amt* là giá trị mới để đặt điểm chóng mặt của người chơi.

**Ví dụ:**
```go
dizzyPointsSet{value: 100}
```

## <a name="new_grthitvarset">GetHitVarSet</a>

Thay đổi `GetHitVar` của một người chơi trực tiếp, mà không cần một cú đánh.

**Các tham số được hỗ trợ:**
ID, air.animtype, air.velocity.x, air.velocity.y, air.velocity.z, airguard.velocity.x, airguard.velocity.y, airguard.velocity.z, loại không khí, loại anim, attr, chainid, crouch.friction, thời gian ctrl, thiệt hại, điểm chóng mặt, down.recover, down.recovertime, down.velocity.x, down.velocity.y, down.velocity.z, đối mặt, ngã, fall.animtype, fall.damage, fall.envshake.ampl, fall.envshake.decay, fall.envshake.dir, fall.envshake.diradd, fall.envshake.freq, fall.envshake.mul, fall.envshake.phase, fall.envshake.time, fall.kill, fall.recover, fall.recovertime, fall.time, fall.xvel, fall.yvel, fall.zvel, con số rơi, ground.animtype, ground.velocity.x, ground.velocity.y, ground.velocity.z, loại đất, guard.velocity.x, guard.velocity.y, guard.velocity.z, đếm, bảo vệ, bảo vệ, bảo vệ, chèn cờ, guardko, guardpoints, guardpower, hit, hitcount, hitdamage, hitpower, hitshakettime, hittime, keepstate, kill, playerid, playerno, power, priority, projid, redlife, reversed, score, slidetime, sparkx, sparky, stand.friction, nhóm bên, xaccel, xoff, xvel, xveladd, yaccel, yoff, yvel, yveladd, zaccel, zoff, zvel

**Ví dụ:**
```ini
[State Test]
type = GetHitVarSet
trigger1 = time = 10
fall.recovertime= 0
```

## <a name="new_groundleveloffset">GroundLevelOffset</a>

Điều này làm cho người chơi đối xử với một vị trí khác như `pos y = 0`, và do đó cho phép tính năng mã hóa như nền tảng.

**Tham số bắt buộc:**

**value = *offset* (float)**

**Ví dụ:**
```ini
[State Test]
type = GroundLevelOffset
trigger1 = Pos X + CameraPos X = [-160, 0]
trigger1 = Pos Y + GroundLevel <= -60
value = -60
```

## <a name="new_guardbreakset">GuardBreakSet</a>

Đặt cờ Guard Break của người chơi.

**Tham số bắt buộc:**

**value = *break_flag* (int)**
Đặt nonzero để thêm cờ Guard Break, hoặc 0 để loại bỏ nó.

**Ví dụ:**
```go
guardBreakSet{value: 1}
```

## <a name="new_guarddef">GuardDef</a> (nightly build only)

Định nghĩa cách một người chơi nên bảo vệ các cuộc tấn công đang đến.
Khi hoạt động, nó thay thế cơ chế bảo vệ mặc định cho một khung.

Lưu ý: giữ lại vẫn có thể bắt đầu trạng thái 120 như thường lệ. Sử dụng cờ AssertSpecial như `NoStandGuard` để đảo ngược đầy đủ.

**Tham số bắt buộc:**
không có

**Tham số tùy chọn:**

**guardflag = *hit_flags* (string)**
Người chơi bảo vệ các cuộc tấn công mà HitDef `guardflag` chứa bất kỳ cờ này (H, L hoặc A).
Nếu bỏ qua, người chơi không thể bảo vệ.

**stateno = *state_no* (int)**
Tình trạng mà người chơi đi sau khi bảo vệ một cú đánh.
Nếu bỏ qua, người chơi bảo vệ mà không thay đổi trạng thái.

**Ví dụ:**
```ini
# Guard any attack level
guardDef{guardflag: HLA; stateno: 150}
```

## <a name="new_guardpointsadd">GuardPointsAdd</a>

Thêm số tiền được chỉ định vào điểm bảo vệ của người chơi.

**Tham số bắt buộc:**

**value = *add_amt* (int)**
*add_amt* là số để thêm vào điểm bảo vệ của người chơi.

**absolute = *abs_flag* (bool)**
Nếu được đặt lên 1, giá trị không được chia bằng nhân viên phòng thủ của người chơi.

**Ví dụ:**
```go
guardPointsAdd{value: 10}
```

## <a name="new_guardpointsset">GuardPointsSet</a>

Đặt số điểm bảo vệ mà người chơi có.

**Tham số bắt buộc:**

**value = *set_amt* (int)**
*set_amt* là giá trị mới để đặt điểm bảo vệ của người chơi.

**Ví dụ:**
```go
guardPointsSet{value: 100}
```

## <a name="new_height">Height</a>

Thay đổi tạm thời kích thước dọc của "thùng đẩy" của người chơi cho 1 khung. Tương tự như chiều rộng trong chức năng: các giá trị được thêm vào độ cao, như được xác định trong tệp liên tục của người chơi.

**Tham số bắt buộc:**

**value = *top_extra_size*, *bottom_extra_size* (int)**

**Ví dụ:**
```ini
[State Test]
type = Height
trigger1 = P2StateType = L
value = 0, -30
```

## <a name="new_lifebaraction">LifebarAction</a>

hiển thị text/sprites/anims đồng bộ với nhau, sử dụng [dữ liệu lifebar](Lifebar-features.md#new_action) Các trường hợp sử dụng dự định là thực hiện các thông điệp, thường được tìm thấy trong các trò chơi chiến đấu thương mại.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**top = *top_flag* (int)**
Đặt không bằng 0 để di chuyển tin nhắn lên phía trên hàng tin nhắn (bằng mặc định tin nhắn mới được thêm vào cuối).

**time = *time_set* (int)**
Chỉ định thời gian trong ticks thông điệp nên được hiển thị lifebar DEF hồ sơ.

**timemul = *time_mul* (float)**
Chỉ định nhân thời gian mong muốn. Ví dụ, *time_mul* của 0,5 làm giảm một nửa thời gian trong đó tin nhắn được hiển thị.

**anim = *anim_no* (int)**
Cụ thể số hình ảnh hoạt hình nên được sử dụng như một tin nhắn (được tuyên bố trong tệp lifebar DEF).

**spr = *group_no*, *sprite_no* (int, int)**
Các giá trị tương ứng với cặp xác định được gán cho sprite trong tệp lifebar sff.

**snd = *group_no*, *sound_no* (int, int)**
Các giá trị tương ứng với cặp xác định được gán cho âm thanh trong tệp lifebar snd.

**text = "*message*" (string)**
Văn bản được chuyển thành thông điệp.

**font.no = *font_no* (int)**
*font_no* chỉ ra số các lifebar font để sử dụng cho việc hiển thị văn bản lifebar DEF hồ sơ.

**font.bank = *bank_no* (int)**
Ngân hàng màu của phông chữ để sử dụng. Hãy tham khảo phông chữ cho các ngân hàng màu nào nó có lifebar DEF hồ sơ.

**font.align = *alignment* (int)**
*alignment* là một số đại diện cho sự sắp xếp văn bản. 1 là bên trái, 0 có nghĩa là trung tâm, và -1 là đối với sự sắp xếp phải lifebar DEF hồ sơ.

**font.color = *r*, *g*, *b*, *a* (int, int, int, int)**
Giá trị điều chỉnh màu sắc cho phông chữ mặc định cho các giá trị được gán bởi file lifebar DEF. Alpha là tùy chọn.

chấp nhận [PalFX](State-controllers-(changed).md#changed_palfx) các tham số với `palfx.` ví dụ: `palfx.hue`Chúng áp dụng cho tin nhắn. <!-- inherit: palfx prefix=palfx. -->

**refreshtype = *type* (int)**
Xác định cách xử lý các tin nhắn trùng lặp:

- 0 cho phép các bản sao xếp chồng lên
- 1 refresh timer của một tin nhắn giống nhau thay vì thêm một tin nhắn mới
- 2 (đặc định) giống như 1, ngoại trừ thông điệp hiện có cũng xuất hiện lại từ bên ngoài màn hình

Hãy tham khảo tệp * data/action.zss* và mặc định lifebar phân phối với engine cho một ví dụ làm việc.

**Ví dụ:**
```go
lifebarAction{
    top: 1;
    time: 60;
    timemul: 1.0;
    text: "Ready";
    font.no: 0;
    font.bank: 0;
    font.align: 0;
    font.color: 256, 256, 256, 256;
    refreshtype: 2;
}
```

## <a name="new_loadstate">LoadState</a>

Khôi phục trạng thái trò chơi được lưu bởi cuối cùng [SaveState](State-controllers-(new).md#new_savestate) Nếu không có trạng thái nào được lưu lại, một thông điệp sẽ được in lên console debug thay vào đó.
Bộ điều khiển này được thiết kế cho debugging và các công cụ đào tạo.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

không có

**Ví dụ:**
```ini
[State Test]
type = LoadState
trigger1 = Command = "load"
```

## <a name="new_loadfile">LoadFile</a>

Load các dữ liệu được chỉ định và bỏ qua dữ liệu của ký tự thực hiện. Lưu ý rằng tất cả dữ liệu trước khi đọc sẽ biến mất.

**Tham số bắt buộc:**

**savedata = *var_type* (string)**
Chỉ định loại dữ liệu cần được đọc. Các giá trị hợp lệ cho var_type là "var", "fvar" và "map".

**path = "*save_path*" (string)**
Chỉ định đường dẫn của tệp để đọc (xét đối với thư mục ký tự). Một lỗi xảy ra nếu bạn phạm sai lầm trong đường dẫn.

**Tham số tùy chọn:**

**maps = *map_1*, *map_2*, *map_3*... (string)**
Một danh sách các bản đồ để tải.

**maps.include = *filter* (string)**
Tất cả các bản đồ có chuỗi này trong tên của họ sẽ được tải.

**Ví dụ:**
```ini
[State Test]
type = LoadFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## <a name="new_mapadd">MapAdd</a>

Thêm giá trị vào bản đồ của người chơi.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta thêm giá trị vào.

**value = *expr* (int or float)**
*expr* là giá trị để thêm vào bản đồ.

**Tham số tùy chọn:**

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để gán. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
mapAdd{map: "example"; value: 1}
```

## <a name="new_mapreset">MapReset</a>

Xóa tất cả các bản đồ của người chơi, ngoại trừ những bản đồ có chuỗi được chỉ định.
Bản đồ được định nghĩa trong tệp DEF của nhân vật sẽ được đặt lại vào giá trị được chỉ định ở đó.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**exclude = "*exception_string*" (string)**
Nếu tên của một bản đồ chứa chuỗi này, nó sẽ không được xóa.

**exclude2 = "*exception_string*" (string)**
Các thông số lọc bổ sung `exclude8`.

**Ví dụ:**
```
mapReset{
    exclude: "level_";
    exclude2: "experience_";
    exclude3: "score_";
}
```

## <a name="new_mapset">MapSet</a>

Đặt giá trị cho bản đồ của người chơi. Bộ điều khiển trạng thái này có thể được sử dụng để thay đổi một số đã được thiết lập qua tệp DEF của nhân vật hoặc để thiết lập một bản đồ mới.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta gán giá trị.

**value = *expr* (int or float) (or string in nightly build)**
*expr* là giá trị để gán cho bản đồ.

**Tham số tùy chọn:**

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để gán. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
mapSet{map: "example"; value: 1}

# Reset first 10 indexes (nightly build only)
for i = 0; 9; 1:
    mapSet{map: "indexed_map"; index: $i; value: 0}
}
```

## <a name="new_matchrestart">MatchRestart</a>

Đặt lại vòng hoặc phù hợp và tiếp tục. Theo mặc định (khi không có tham số tùy chọn được thiết lập) có tác dụng tương tự như F4 debug key (round restart). Tùy chọn cho phép các ký tự và giai đoạn tải lại, cũng thay đổi chức năng điều khiển trạng thái để hoạt động như shift + F4 debug key (match restart).

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**pXdef = "*char_path*" (string)**

Path của file def để đọc khi tải lại player 1-8 (giao dịch X bằng số player). *char_path* có thể tương đối với thư mục nhân vật kích hoạt MatchRestart hoặc thư mục ikemen đầu.

**stagedef = "*stage_path*" (string)**

Hướng dẫn của tập tin stage def để đọc khi tải lại. *stage_path* có thể tương đối với thư mục nhân vật đã kích hoạt MatchRestart hoặc thư mục ikemen đầu.

**reload = *p1*, *p2*, *p3*, *p4*, *p5*, *p6*, *p7*, *p8* (int)**

Các tham số này chỉ định liệu phải tải lại một ký tự cụ thể hay không.

Lưu ý: Việc tải lại các tệp không hoạt động trong netplay do hạn chế đồng bộ hóa.

**resetmatch = "*flag*" (int)**

Nếu đặt lên 1, trận đấu sẽ khởi động lại từ vòng 1 thay vì vòng hiện tại. Không giống như tải lại tiêu chuẩn, điều này cho phép khởi động lại trận đấu mà không cần tải lại tài sản (reload=0), làm cho nó tương thích với netplay.

Lưu ý: Parameter này sẽ bị bỏ qua trong chế độ Chuyển nếu các ký tự hoạt động đã được chuyển đổi và không được bật lại, vì các ký tự gốc không còn trong bộ nhớ.

**preservevars = *p1*, *p2*, *p3*, *p4*, *p5*, *p6*, *p7*, *p8* (int)**

Định nghĩa này chỉ định liệu có nên lưu biến (var, fvar, bản đồ) cho một ký tự cụ thể sau khi khởi động lại không.

Lưu ý: Trong vòng đầu tiên, trạng thái chung mặc định sẽ có tất cả var và fvar được đặt lại bởi varRangeSet trong StateDef 5900. Nếu bạn muốn chuyển các biến sang vòng đầu tiên, bạn sẽ cần phải viết lại StateDef 5900.

**pXpalette = *pal_no* (int)**

Định nghĩa số bảng màu (1-12) được sử dụng cho người chơi X (giao dịch X bằng số người chơi) khi khởi động lại. Nếu không được chỉ định, nhân vật sẽ giữ lại bảng màu được chọn hiện tại.

**Ví dụ:**
```ini
[State Test]
type = MatchRestart
trigger1 = time = 10
p1def = "kfm.def"
p2def = "../suavedude/suavedude.def"
stagedef = "stages/stage0.def"
reload = 1, 1
```

## <a name="new_modifybgctrl">ModifyBGCtrl</a>

Thay đổi các tham số của một giai đoạn hiện có [bộ điều khiển nền](Background-features.md#changed_bgctrl).

**Tham số bắt buộc:**

**id = *sctrlid* (int)**
Định nghĩa các bộ điều khiển cần được sửa đổi (tất cả BGCtrl được đánh dấu bằng [sctrlid](Background-features.md#new_bgctrl_sctrlid) sẽ bị ảnh hưởng)

**Tham số tùy chọn:**

**time = *start_time*, *end_time*, *looptime* (int)**
giá trị thời gian nên thay đổi tham số thời gian của bộ điều khiển nền.

**value = *value_1*, *value_2*, *value_3* (int)**
các giá trị nên thay đổi tham số giá trị điều khiển nền (được sử dụng bởi các loại BGCtrl sau: *Visible*, *Enabled*, *Anim*, *SinX*, *SinY*; chỉ có SinX và SinY sử dụng nhiều hơn 1 giá trị).

**x = *value_x* (float)**
giá trị x nên thay đổi tham số điều khiển nền *x* (được sử dụng bởi các loại BGCtrl sau: *VelSet*, *VelAdd*, *PosSet*, *PosAdd*).

**y = *value_y* (float)**
y giá trị nên thay đổi điều khiển nền parameter *y* (được sử dụng bởi các kiểu BGCtrl sau: *VelSet*, *VelAdd*, *PosSet*, *PosAdd*).

**shader.name = *shader_name* (string)** (nightly build only)
tên shader nên sửa đổi bộ điều khiển nền *shader.name* tham số (được sử dụng bởi BGCtrl kiểu sau: *ShaderSet*)

**shader.paramX = *value* (float)** (nightly build only)
parameter shader nên sửa đổi bộ điều khiển nền *shader.paramX* parameter (được sử dụng bởi kiểu BGCtrl sau: *ShaderSet*)

**shader.texX.spr = *group*, *image* (int)** (nightly build only)
nhóm và hình ảnh nên thay đổi bộ điều khiển nền *shader.texN.spr* tham số (được sử dụng bằng kiểu BGCtrl sau: *ShaderSet*)

**shader.texX.anim = *anim_no* (int)** (nightly build only)
anim không nên thay đổi bộ điều khiển nền *shader.texN.anim* tham số (được sử dụng bởi kiểu BGCtrl sau: *ShaderSet*)

**source = *pal_group*, *pal_item* (int, int)**
**dest = *pal_group*, *pal_item* (int, int)**
Các giá trị nên thay đổi các tham số điều khiển nền * nguồn * và * nhất * (được sử dụng bằng kiểu BGCtrl sau: *RemapPal*).

Tự chấp nhận tất cả [PalFX](State-controllers-(changed).md#changed_palfx) các tham số, thay đổi các tham số của bộ điều khiển nền PalFX. <!-- inherit: palfx -->

**Lưu ý:**
Bộ điều khiển trạng thái này ảnh hưởng đến các bộ điều khiển nền được đánh dấu bằng: [sctrlid](Background-features.md#new_bgctrl_sctrlid), thường không được biết bởi các ký tự cá nhân. vì lý do này cách tốt nhất để sử dụng sctrl này là thông qua [Thêm Char](Stage-features.md#new_info_attachedchar) liên quan đến giai đoạn cụ thể.

**Ví dụ:**
```ini
[State Test]
trigger1 = 1
type = ModifyBGCtrl
sctrlID = 1
value = 0
```

## <a name="new_modifybgctrl3d">ModifyBGCtrl3D</a>

Thay đổi các tham số của một [Máy điều khiển nền 3D](3D-Model-features.md).

**Tham số bắt buộc:**

**id = *sctrlid* (int)**
Định nghĩa các bộ điều khiển cần được sửa đổi (tất cả BGCtrl được đánh dấu bằng [sctrlid](Background-features.md#new_bgctrl_sctrlid) sẽ bị ảnh hưởng)

**Tham số tùy chọn:**

**time = *start_time*, *end_time*, *looptime* (int)**
giá trị thời gian nên thay đổi tham số thời gian của bộ điều khiển nền.

**value = *value_1*, *value_2*, *value_3* (int)**
các giá trị nên thay đổi tham số giá trị bộ điều khiển nền (được sử dụng bởi các loại BGCtrl sau: *Visible*, *Enabled*, *Anim*).

**Lưu ý:**
Bộ điều khiển trạng thái này ảnh hưởng đến các bộ điều khiển nền được đánh dấu bằng: [sctrlid](Background-features.md#new_bgctrl_sctrlid), thường không được biết bởi các ký tự cá nhân. vì lý do này cách tốt nhất để sử dụng sctrl này là thông qua [Thêm Char](Stage-features.md#new_info_attachedchar) liên quan đến giai đoạn cụ thể.

**Ví dụ:**
```ini
[State -2, Test]
type = ModifyBGCtrl3d
trigger1 = MoveType = A && Time = 1
id = 17
time = 0
value = 1
```

## <a name="new_modifybgm">ModifyBgm</a>

Chuyển đổi âm nhạc hiện đang chơi.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**volume = *volume_scale* (int)**
*volume_scale* thay đổi âm thanh cho hiện đang chơi BGM.

**loopstart = *start_sample* (int)**
Thay đổi số mẫu của vị trí bắt đầu vòng lặp.

**loopend = *end_sample* (int)**
Thay đổi số mẫu vị trí cuối vòng.

**position = *sample_point* (int)**
Ví dụ về điểm mà âm nhạc nên tìm kiếm.

**freqmul = *freqmul* (float)**
Tần số nhân của BGM Một giá trị của 0 tạm dừng BGM.

**loopcount = *loop_count* (int)**
Thay đổi số lần BGM này phải vòng. một giá trị âm làm cho nó vòng vô hạn.

**Ví dụ:**
```go
modifyBgm{
    volume: 80;
    loopstart: 0;
    loopend: 100000;
    position: 0;
    freqmul: 1.0;
    loopcount: 0;
}
```

## <a name="new_modifyhitdef">ModifyHitDef</a>

Sử dụng bộ điều khiển trạng thái này sẽ cập nhật các tham số được chỉ định của người chơi hiện đang hoạt động `HitDef`Không có hiệu quả nếu không `HitDef` đang hoạt động.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

Tự chấp nhận tất cả [HitDef](State-controllers-(changed).md#changed_hitdef) các tham số. <!-- inherit: hitdef -->

**Ví dụ:**
```ini
[State Test]
type = ModifyHitdef
trigger1 = AnimElem = 5
hitFlag = MA
damage = 100, 25
```

## <a name="new_modifyplayer">ModifyPlayer</a>

Cho phép thay đổi một số tham số của người chơi mà không thể tiếp cận được hoặc không biện minh cho việc có bộ điều khiển trạng thái riêng.

Lưu ý: Người kiểm soát nhà nước này được đặt tên ngắn gọn `ModifyChar` một người kiểm soát nhà nước ban đêm trước đó được gọi là `MoveHitSet` cũng được tích hợp vào nó.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**ailevel = *ailevel* (int)**
Đặt cho nhân vật của nó một tầm quan trọng.

**alive = *flag* (bool)**
Đưa cờ sống của nhân vật vào hoặc tắt.

**attack = *attack_value* (int)**
Thay đổi giá trị tấn công của người chơi.

**defence = *defence_value* (int)**
Thay đổi giá trị phòng thủ của người chơi.

**displayname = *name* (string)**
Thay đổi tên của nhân vật.

**lifebarname = *name* (string)**
Thay đổi tên sống của nhân vật.

**lifemax = *points* (int)**
Thay đổi điểm sống tối đa của nhân vật.

**powermax = *points* (int)**
Thay đổi điểm sống tối đa của nhân vật.

**dizzypointsmax = *points* (int)**
Thay đổi điểm chóng mặt tối đa của nhân vật

**guardpointsmax = *points* (int)**
Thay đổi điểm bảo vệ tối đa của nhân vật.

**teamside = *side* (int)**
Thay đổi đội ngũ nhân vật.

**helpervar.ID = *id* (int)**
Thay đổi người giúp đỡ người giúp đỡ ID.

**helpername = *name* (string)**
Thay đổi tên của một người trợ giúp.

**movehit = *time* (int)**
Đặt bộ hẹn giờ MoveHit của người chơi đến giá trị được chỉ định.

**moveguarded = *time* (int)**
Đặt bộ hẹn giờ MoveGuarded của người chơi đến giá trị được chỉ định.

**movereversed = *time* (int)**
Thiết lập bộ hẹn giờ MoveReversed của người chơi đến giá trị được chỉ định.

**movecountered = *flag* (bool)**
Đưa cờ MoveCountered của người chơi vào hoặc tắt.

**hitpausetime = *time* (int)**
Đặt thời gian đập của người chơi đến giá trị được chỉ định.

**pausemovetime = *time* (int)**
Đặt thời gian nghỉ của người chơi đến giá trị được chỉ định.

**supermovetime = *time* (int)**
Đặt thời gian siêu chuyển động của người chơi đến giá trị được chỉ định.

**unhittabletime = *time* (int)**
Đặt bộ hẹn giờ "không thể đánh" của người chơi đến giá trị được chỉ định.

**Ví dụ:**
```ini
[State Test]
type = ModifyPlayer
trigger1 = time = 0
displayname = "Suave Dude"
lifemax = 2000
teamside = 2
```

## <a name="new_modifyprojectile">ModifyProjectile</a>

Sử dụng bộ điều khiển trạng thái này sẽ cập nhật các tham số được chỉ định cho các viên đạn với các thông số được chỉ định `ID`. Hình ngữ pháp về cơ bản là giống như cho `Projectile`.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

Tự chấp nhận tất cả [Vũ khí](State-controllers-(changed).md#changed_projectile) các tham số. <!-- inherit: projectile -->

**ID = *projectile_ID* (int)**
ID của các tên lửa để sửa đổi. mặc định đến -1 (tất cả tên lửa của người chơi)

**index = *projectile_index* (int)**
Chỉ số tên lửa để sửa đổi. Nền định đến -1 (tất cả tên lửa của người chơi)

**Ví dụ:**
```ini
[State Test]
type = ModifyProjectile
trigger1 = AnimElem = 4
ID = 1005     ; Modify the projectile with this ID
index = 0     ; Modify the first instance of this projectile
projID = 1010 ; Replace their ID with this one
accel = -0.1, -0.1
teamside = 2
```

## <a name="new_modifyReflection">ModifyReflection</a>

Bộ điều khiển trạng thái này cho phép sửa đổi các tham số của phản xạ của char

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**anim = *anim_no* (int)**
**animelem = *elem_no* (int)**
**animplayerno = *anim_player_no* (int)**
**spriteplayerno = *sprite_player_no* (int)**
**color = *r*, *g*, *b* (int, int, int)**
**intensity = *intensity* (int)**
**offset = *x*, *y* (float, float)**
**window = *x1*, *y1*, *x2*, *y2* (float, float, float, float)**
**xshear = *xshear* (float)**
**xscale = *xscale* (float)**
**yscale = *yscale* (float)**
**projection = *projection* (string)**
**focallength = *focallength* (float)**
**shader.name = "*shader_name*" (string)** (nightly build only)
**shader.paramX = *value* (float)** (nightly build only)
**shader.texX.spr = *group*, *image* (int)** (nightly build only)
**shader.texX.anim = *anim_no* (int)** (nightly build only)
**shader.playerno = *player_number* (int)** (nightly build only)

**angle = *angle* (float)**
**xangle = *xangle* (float)**
**yangle = *yangle* (float)**
Chuyển chuyển, như trong các thông số Explod cùng tên.

**keeptransform = *flag* (bool)**
Nếu được đặt lên 1, phản xạ giữ lại những biến đổi của sự thay đổi của người chơi, chẳng hạn như `xshear`, và các giá trị được đặt ở đây được thêm vào chúng.

chấp nhận [ShaderSet](State-controllers-(new).md#new_shaderset) các thông số với tiền tố `shader.`, ví dụ `shader.time`. (nightly build only) <!-- inherit: shaderset prefix=shader. -->

**Ví dụ:**
```go
modifyReflection{
    anim: 0;
    animelem: 1;
    animplayerno: 0;
    spriteplayerno: 0;
    color: 128, 160, 255;
    intensity: 128;
    offset: 0, 0;
    window: -100, -100, 100, 100;
    xshear: 0.1;
    xscale: 1.0;
    yscale: 1.0;
    focallength: 1.0;
}
```

## <a name="new_modifyreversaldef">ModifyReversalDef</a>

Sử dụng bộ điều khiển trạng thái này sẽ cập nhật các tham số được chỉ định của người chơi hiện đang hoạt động `ReversalDef`Không có hiệu quả nếu không `ReversalDef` đang hoạt động.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

Tự chấp nhận tất cả [ReversalDef](State-controllers-(changed).md#changed_reversaldef) các tham số. <!-- inherit: reversaldef -->

**Ví dụ:**
```ini
[State Test]
type = ModifyReversalDef
trigger1 = AnimElem = 4
reversal.attr = S, AA
fall = 0
```

## <a name="new_modifyShadow">ModifyShadow</a>

Bộ điều khiển trạng thái này cho phép sửa đổi các tham số của bóng của char

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**anim = *anim_no* (int)**
**animelem = *elem_no* (int)**
**animplayerno = *anim_player_no* (int)**
**spriteplayerno = *sprite_player_no* (int)**
**color = *r*, *g*, *b* (int, int, int)**
**intensity = *intensity* (int)**
**offset = *x*, *y* (float, float)**
**window = *x1*, *y1*, *x2*, *y2* (float, float, float, float)**
**xshear = *xshear* (float)**
**xscale = *xscale* (float)**
**yscale = *yscale* (float)**
**projection = *projection* (string)**
**focallength = *focallength* (float)**
**shader.name = "*shader_name*" (string)** (nightly build only)
**shader.paramX = *value* (float)** (nightly build only)
**shader.texX.spr = *group*, *image* (int)** (nightly build only)
**shader.texX.anim = *anim_no* (int)** (nightly build only)
**shader.playerno = *player_number* (int)** (nightly build only)

**angle = *angle* (float)**
**xangle = *xangle* (float)**
**yangle = *yangle* (float)**
Chuyển chuyển, như trong các thông số Explod cùng tên.

**keeptransform = *flag* (bool)**
Nếu được đặt lên 1, bóng giữ lại các biến đổi của sự thay đổi của người chơi, chẳng hạn như `xshear`, và các giá trị được đặt ở đây được thêm vào chúng.

chấp nhận [ShaderSet](State-controllers-(new).md#new_shaderset) các thông số với tiền tố `shader.`, ví dụ `shader.time`. (nightly build only) <!-- inherit: shaderset prefix=shader. -->

**Ví dụ:**
```go
modifyShadow{
    anim: 0;
    animelem: 1;
    animplayerno: 0;
    spriteplayerno: 0;
    color: 128, 128, 128;
    intensity: 128;
    offset: 0, 0;
    window: -100, -100, 100, 100;
    xshear: 0.1;
    xscale: 1.0;
    yscale: 1.0;
    focallength: 1.0;
}
```

## <a name="new_modifysnd">ModifySnd</a>

Điều này không thể thay đổi tham số `lowpriority`. Nếu bạn muốn âm thanh của bạn là ưu tiên thấp, hãy gọi PlaySnd với bộ tham số tương ứng.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**channel = *channelNo* (int)**
Tiêu chuẩn âm thanh để sửa đổi. Sử dụng -1 để sửa đổi tất cả các kênh âm thanh trên thực thể.

**volume = *volume* (int)**
Thay đổi âm lượng của kênh âm thanh được chỉ định.

**volumescale = *scale* (int)**
Thay đổi quy mô âm lượng của kênh âm thanh được chỉ định.

**freqmul = *freqmul* (float)**
Thay đổi nhân tần số của kênh âm thanh.

**pan = *pan* (float)**
Thay đổi tấm pin của kênh âm thanh.

**abspan = *abspan* (float)**
Thay đổi bộ phận âm thanh tuyệt đối của kênh.

**priority = *priority* (int)**
Thay đổi ưu tiên của kênh âm thanh.

**loopstart = *loop_start_sample* (int)**
Thay đổi điểm khởi đầu vòng lặp của âm thanh.

**loopend = *loop_end_sample* (int)**
Thay đổi điểm cuối vòng lặp của âm thanh.

**position = *new_position_sample* (int)**
Thay đổi vị trí của âm thanh đang phát hiện. Hành vi không được xác định khi kênh không được xác định (-1).

**loop = *new_loop_value* (bool)**
Thay đổi liệu âm thanh này có nên lặp vĩnh viễn (không bằng 0) hay không bao giờ (0) `loopcount` là không bằng 0.

**loopcount = *new_loop_count* (int)**
Thay đổi số lần âm thanh này nên vòng lặp.

**stopongethit = *stop* (bool)**
Các thông số này làm cho âm thanh bị gián đoạn nếu người chơi bị đánh.

**stoponchangestate = *stop* (bool)**
Các thông số này làm cho âm thanh bị gián đoạn nếu người chơi thay đổi trạng thái.

**Ví dụ:**
```ini
[State Test]
type = ModifySnd
trigger1 = FightTime
channel = 5
volumescale = floor(50*(1 + cos(pi*fightTime/256)))
freqmul = 1 + cos(pi*fightTime/256)
```

## <a name="new_modifystagebg">ModifyStageBG</a>

Bộ điều khiển trạng thái này cho phép thay đổi các yếu tố BG của sân đấu.

**Tham số bắt buộc:**

Ít nhất một sửa đổi tham số

**Tham số tùy chọn:**

**ID = *stagebg_ID* (int)**
ID của BG để sửa đổi

**index = *stagebg_index* (int)**
Chỉ số của BG để sửa đổi

**actionno = *anim* (int)**
Thay đổi hoạt hình cho các yếu tố kiểu anim.

**alpha = *source*, *destination* (int, int)**
Thay đổi các tham số alpha của độ minh bạch.

**angle = *angle* (int)**
Thay đổi các tham số góc.

**Xangle = *Xangle* (int)**
Thay đổi tham số Xangle.

**Yangle = *Yangle* (int)**
Thay đổi các tham số Yangle.

**delta.x = *delta* (float)**
Thay đổi delta X.

**delta.y = *delta* (float)**
Thay đổi delta Y.

**layerno = *layer* (int)**
Thay đổi số lớp.

**palfx.time = *time* (int)** (nightly build only)
Thay đổi thời gian PalFX của BG. Tất cả các tham số PalFX có thể được sửa đổi theo cách này.

**pos.x = *position* (float)**
Thay đổi vị trí X so với vị trí khởi đầu.

**pos.y = *position* (float)**
Thay đổi vị trí Y so với vị trí khởi đầu.

**spriteno = *group*, *image* (int, int)**
Thay đổi số sprite cho các yếu tố kiểu bình thường.

**start.x = *position* (float)**
Thay đổi vị trí khởi đầu của X.

**start.y = *position* (float)**
Thay đổi vị trí khởi đầu Y.

**scalestart = scale x, scale y (float, float)**
Thay đổi các tham số khởi động scale.

**trans = *trans_type* (string)**
Thay đổi kiểu minh bạch.

**velocity.x = *velocity* (float)**
Thay đổi tốc độ X.

**velocity.y = *velocity* (float)**
Thay đổi tốc độ Y.

**xshear = *xshear* (float)**
Thay đổi tham số xshear.

**focallength = *focallength* (float)**
Thay đổi tham số độ dài tập trung.

**projection = *projection* (string)**
Thay đổi tham số chiếu.

**shader.name = *shader* (string)** (nightly build only)
Thay đổi tham số shader.name.

**shader.paramX = *value* (float)** (nightly build only)
Thay đổi các tham số của shader.paramX.

**shader.texX.spr = *group*, *image* (int)** (nightly build only)
Thay đổi tham số shader.tex.sprX.

**shader.texX.anim = *anim_no* (int)** (nightly build only)
Thay đổi tham số shader.texX.anim.

chấp nhận [PalFX](State-controllers-(changed).md#changed_palfx) các thông số với tiền tố `palfx.`, ví dụ `palfx.hue`. (nightly build only) <!-- inherit: palfx prefix=palfx. -->

**Ví dụ:**
```ini
[State Test]
type = ModifyStageBG
trigger1 = time = 0
ID = 3
index = -1
velocity.x = 4
```

## <a name="new_modifystagevar">ModifyStageVar</a>

SCTRL này cho phép một nhân vật sửa đổi các tham số giai đoạn cơ bản hoặc "pháp vars", như được tuyên bố trong tệp .def giai đoạn. Không phải tất cả các tham số đều có thể thay đổi cho bây giờ, nhưng SCTRL có thể được mở rộng trong tương lai để cho phép nó.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**camera.ytension.enable = *enable_flag* (bool)**
**camera.boundleft = *bound_left* (int)**
**camera.boundright = *bound_right* (int)**
**camera.boundhigh = *bound_high* (int)**
**camera.boundlow = *bound_low* (int)**
**camera.zboundtop = *z_bound_top* (int)** (nightly build only)
**camera.zboundbot = *z_bound_bot* (int)** (nightly build only)
**camera.verticalfollow = *vertical_follow* (float)**
**camera.floortension = *floor_tension* (int)**
**camera.tensionhigh = *tension_high* (int)**
**camera.tensionlow = *tension_low* (int)**
**camera.tension = *tension* (int)**
**camera.ztension = *ztension* (int)** (nightly build only)
**camera.startzoom = *start_zoom* (float)**
**camera.zoomout = *zoom_in* (float)**
**camera.zoomin = *zoom_out* (float)**
**camera.zoomindelay = *zoom_in_delay* (float)**
**camera.zoominspeed = *zoom_in_speed* (float)**
**camera.zoomoutspeed = *zoom_out_speed* (float)**
**camera.tensionvel = *tension_vel* (float)**
**camera.ztensionvel = *z_tension_vel* (float)** (nightly build only)
**camera.cuthigh = *cut_high* (float)**
**camera.cutlow = *cut_low* (float)**
**camera.yscrollspeed = *y_scroll_speed* (float)**
**camera.ytension.enable = *enable_flag* (bool)**
**camera.autocenter = *enable_flag* (bool)**
**camera.lowestcap = *enable_flag* (bool)**
**camera.zautocenter = *enable_flag* (bool)** (nightly build only)
**playerinfo.leftbound = *left_bound* (float)**
**playerinfo.rightbound = *right_bound* (float)**
**playerinfo.topbound = *top_bound* (float)**
**playerinfo.botbound = *bot_bound* (float)**
**playerinfo.p1startx = *p1startx_pos* (int)**
**playerinfo.p2startx = *p2startx_pos* (int)**
**playerinfo.p1starty = *p1starty_pos* (int)**
**playerinfo.p2starty = *p2starty_pos* (int)**
**playerinfo.p1startz = *p1startz_pos* (int)**
**playerinfo.p2startz = *p2startz_pos* (int)**
**playerinfo.p1facing = *p1_facing* (int)**
**playerinfo.p2facing = *p2_facing* (int)**
**scaling.topz = *top_z* (float)**
**scaling.botz = *bot_z* (float)**
**scaling.topscale = *top_scale* (float)** (M.U.G.E.N versions before 1.0 only)
**scaling.botscale = *bot_scale* (float)** (M.U.G.E.N versions before 1.0 only)
**bound.screenleft = *screen_left* (int)**
**bound.screenright = *screen_right* (int)**
**bound.zscreentop = *z_screen_top* (float)** (nightly build only)
**bound.zscreenbottom = *z_screen_bottom* (float)** (nightly build only)
**stageinfo.autoturn = *autoturn* (bool)**
**stageinfo.resetbg = *resetbg* (bool)**
**stageinfo.xscale = *xscale* (float)**
**stageinfo.yscale = *yscale* (float)**
**stageinfo.zoffset = *zoffset* (int)**
**stageinfo.zoffsetlink = *zoffset_link* (int)**
**shadow.angle = *angle* (int)**
**shadow.color = *r*, *g*, *b* (int, int, int)**
**shadow.fade.range = *end*, *begin* (int, int)**
**shadow.focallength = *focallength* (float)**
**shadow.intensity = *intensity* (int)**
**shadow.offset = *xoff*, *yoff* (float, float)**
**shadow.projection = *projection* (string)**
**shadow.window = *x1*, *y1*, *x2*, *y2* (float, float, float, float)**
**shadow.xangle = *xangle* (int)**
**shadow.xscale = *scale* (float)**
**shadow.xshear = *xshear* (float)**
**shadow.yangle = *yangle* (int)**
**shadow.ydelta = *delta* (float)**
**shadow.yscale = *scale* (float)**
**shadow.shader.name = *shader_name* (string)** (nightly build only)
**shadow.shader.paramX = *value* (float)** (nightly build only)
**shadow.shader.tex1.spr = *group*, *image* (int, int)** (nightly build only)
**shadow.shader.tex1.anim = *anim_no* (int)** (nightly build only)
**shadow.shader.tex2.spr = *group*, *image* (int, int)** (nightly build only)
**shadow.shader.tex2.anim = *anim_no* (int)** (nightly build only)
**reflection.angle = *angle* (int)**
**reflection.color = *r*, *g*, *b* (int, int, int)**
**reflection.fade.range = *end*, *begin* (int, int)**
**reflection.focallength = *focallength* (float)**
**reflection.intensity = *intensity* (int)**
**reflection.offset = *xoff*, *yoff* (float, float)**
**reflection.projection = *projection* (string)**
**reflection.window = *x1*, *y1*, *x2*, *y2* (float, float, float, float)**
**reflection.xangle = *xangle* (int)**
**reflection.xscale = *scale* (float)**
**reflection.xshear = *xshear* (float)**
**reflection.yangle = *yangle* (int)**
**reflection.ydelta = *delta* (float)**
**reflection.yscale = *scale* (float)**
**reflection.shader.name = *shader_name* (string)** (nightly build only)
**reflection.shader.paramX = *value* (float)** (nightly build only)
**reflection.shader.tex1.spr = *group*, *image* (int, int)** (nightly build only)
**reflection.shader.tex1.anim = *anim_no* (int)** (nightly build only)
**reflection.shader.tex2.spr = *group*, *image* (int, int)** (nightly build only)
**reflection.shader.tex2.anim = *anim_no* (int)** (nightly build only)

**Chi tiết:**
camera.ytension.enable được bật mặc định khi một giai đoạn sử dụng căng thẳng cao và căng thẳng thấp

**Ví dụ:**
```go
modifyStageVar{
    camera.verticalfollow: 0.2;
    camera.tension: 50;
    stageinfo.autoturn: true;
    stageinfo.xscale: 1.0;
    stageinfo.yscale: 1.0;
    shadow.offset: 0, 0;
    reflection.offset: 0, 0;
}
```

## <a name="new_modifystoryboard">ModifyStoryboard</a> (nightly build only)

Sử dụng bộ điều khiển trạng thái này sẽ cập nhật các tham số được chỉ định của hiện đang hoạt động `Storyboard` trường hợp với các quy định `ID`. Hình ngữ pháp về cơ bản là giống như cho `Storyboard`.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

Tự chấp nhận tất cả [Bảng câu chuyện](State-controllers-(new).md#new_storyboard) các tham số. <!-- inherit: storyboard -->

**ID = *storyboard_ID* (int)**
ID của các storyboard để sửa đổi. mặc định đến -1 (tất cả các storyboard hoạt động của người chơi).

**không gian = sân đấu  ⁇  màn hình  ⁇  mô-tô**
`motif` sử dụng hệ thống rendering và phối hợp bình thường của storyboard mà không áp dụng vị trí phù hợp hoặc chuyển đổi camera.
Theo mặc định là `motif`.

**pos = *x*, *y* (float, float)**
Thay đổi vị trí của storyboard.

**scale = *xscale*, *yscale* (float, float)**
Thay đổi quy mô ngang và dọc của storyboard.

**facing = *facing* (int)**
Thay đổi mặt ngang của storyboard. giá trị tiêu cực làm cho nó đối mặt trái; giá trị số 0 hoặc tích cực làm cho nó đối mặt phải.

**bindid = *bind_ID* (int)**
Thay đổi người chơi ID bảng câu chuyện được ràng buộc với. giá trị -1 liên kết nó với người chơi thực hiện điều khiển trạng thái.

**bindtime = *bind_time* (int)**
Thay đổi bao lâu storyboard vẫn được ràng buộc với người chơi được chỉ định bởi `bindid`.

**Lưu ý:**
* Bộ điều khiển trạng thái này thay đổi các tham số thời gian chạy của một `Storyboard` hoạt động. Nó không thay đổi các giá trị được lưu trữ trong tệp storyboard DEF.
* Khi `space` được đặt vào `motif`, các tham số vị trí `pos`, `scale`, `facing`, `bindid` và `bindtime` không ảnh hưởng đến việc hiển thị. Giá trị của chúng được giữ lại và có hiệu lực nếu bảng câu chuyện sau đó được thay đổi thành không gian `stage` hoặc `screen` nếu thích hợp.

**Ví dụ:**
```ini
[State Test]
type = ModifyStoryboard
trigger1 = Time = 30
ID = 100
pos = 20, -10
scale = 0.75, 0.75
facing = -1
bindID = -1
bindTime = -1
```

## <a name="new_modifytext">ModifyText</a>

Sử dụng bộ điều khiển trạng thái này sẽ cập nhật các tham số được chỉ định cho các văn bản với ID được chỉ định.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

Tự chấp nhận tất cả [Văn bản](State-controllers-(new).md#new_textrender) các tham số. <!-- inherit: text -->

**ID = *text_id* (int)**
ID của các văn bản để sửa đổi. mặc định đến -1 (tất cả văn bản của người chơi)
**index = *text_index* (int)**
Chỉ số các văn bản để sửa đổi. Chất định đến -1 (tất cả các văn bản của người chơi)

**Ví dụ:**
```ini
[State Test]
type = ModifyText
trigger = 1
ID = 50   ;Modify text with this ID
index = 0 ;Modify the first instance of this text
velocity = .3, 0
scale = 4, 4
params = animElemNo(0) ;Update params
```

## <a name="new_overrideclsn">OverrideClsn</a>

Bộ điều khiển trạng thái này cho phép bạn trực tiếp sửa đổi các hộp va chạm của người chơi mà không thay đổi hoạt hình của chúng.

**Tham số bắt buộc:**

Không có.

**Tham số tùy chọn:**

**group = *group* (int)**

Loại hộp va chạm để thay thế.
Các giá trị hợp lệ: `All` (nightly build only), `None`, `Clsn1`, `Clsn2`, `Size` và `Dummy` (nightly build only).
Sử dụng `None` loại bỏ tất cả Clsn hoạt động vượt trội.
Theo mặc định là `None`.

**index = *index* (int)**

Chỉ số của hộp để sửa đổi.
Sử dụng `-1` để ảnh hưởng đến tất cả các hộp.
Sử dụng chỉ số ngoài giới hạn sẽ thêm một hộp mới.
Theo mặc định là `0`.

**rect = *x1*, *y1*, *x2*, *y2* (float)**

Phía chữ nhật, hoặc các điều phối cho hộp.
Sử dụng `0, 0, 0, 0` sẽ loại bỏ hộp.

**Ví dụ:**

```ini
[State Test]; Force player to have at least one Clsn1 box
type = OverrideClsn
trigger1 = 1
group = Clsn1
index = 0
rect = 0, -100, 50, -50
```

```
# Remove all Clsn2 boxes from the player
overrideClsn{
    group: Clsn2;
    index: -1;
    rect: 0, 0, 0, 0;
}
```

## <a name="new_parentmapadd">ParentMapAdd</a>

Nếu người chơi là một trợ lý, thêm giá trị vào bản đồ của cha mẹ. Nếu người chơi không phải là một trợ lý, bộ điều khiển này không làm gì. Cha mẹ đề cập đến trường hợp đã sinh ra trợ lý.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta thêm giá trị vào.

**value = *expr* (int or float)**
*expr* là giá trị để thêm vào bản đồ.

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để thêm vào. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
parentMapAdd{
    map: "example";
    value: 1;
}
```

## <a name="new_parentmapset">ParentMapSet</a>

Nếu người chơi là một trợ lý, đặt giá trị cho bản đồ của cha mẹ. Nếu người chơi không phải là một trợ lý, bộ điều khiển này không làm gì. Cha mẹ đề cập đến trường hợp đã sinh ra trợ lý.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta gán giá trị.

**value = *expr* (int or float) (or string in nightly build)**
*expr* là giá trị để gán cho bản đồ.

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để gán. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
parentMapSet{
    map: "example";
    value: 1;
}
```

## <a name="new_playbgm">PlayBgm</a>

Chơi lại âm nhạc. Các định dạng tệp được hỗ trợ: *mp3*, *ogg*, *wav*, *flac*, *mid*, *midi*, *xm*, *mod*, *it*, *s3m*.

Âm nhạc có thể được chỉ định trực tiếp bằng tham số *bgm* hoặc tải từ các định nghĩa âm nhạc trò chơi hiện có bằng tham số *source*.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**source = "*music_source*" (string)**
Loading BGM và các tham số liên quan của nó từ một định nghĩa âm nhạc hiện có.
* `match`: âm nhạc được gán cho trận đấu hiện tại. Đây là danh sách âm nhạc cuối cùng sau khi giai đoạn, nhân vật, lựa chọn giai đoạn và các tham số khởi động đã được hợp nhất theo ưu tiên của họ. Đây thường là nguồn thích hợp khi khôi phục âm nhạc giai đoạn của trận đấu sau khi tạm thời chơi một BGM khác.
* `stagedef`: âm nhạc được tuyên bố trong tập tin DEF giai đoạn hiện tại.
* `charparams`: âm nhạc được phân bổ thông qua các tham số select.def của nhân vật.
* `stageparams`: âm nhạc được phân bổ qua sân đấu select.def các tham số.
* `launchparams`: âm nhạc được gán qua các tham số phóng.
* `motif`: âm nhạc được tuyên bố bởi engine hiện tại / screenpack.

Một phụ đề âm nhạc có thể tùy chọn được thêm vào nguồn sau một chấm, ví dụ `match.round1` hoặc `motif.title`. Phụ đề chọn mục âm nhạc tương ứng từ nguồn đó. Nếu bị bỏ qua, mục âm nhạc mặc định được sử dụng. Các giá trị được tải từ * nguồn*, chẳng hạn như khối lượng, vòng lặp, các điểm vòng lặp, vị trí bắt đầu, nhân tần số và đếm vòng lặp, có thể được bỏ qua bằng cách chỉ ra các tham số PlayBgm tương ứng.

**bgm = "*bgm_path*" (string)**
Path của tệp âm nhạc để chơi. Hãy để nó trống nếu bạn muốn ngừng âm nhạc hiện tại. * bgm_path * tìm kiếm tệp kiểm tra các con đường liên quan đến thư mục của nhân vật, thư mục giai đoạn hiện tại, thư mục Ikemen trên cùng và thư mục * dữ liệu *, với tìm kiếm thư mục âm thanh * cũng được hỗ trợ.

**loop = *loop_flag* (int)**
Đặt * loop_flag * cho một giá trị không bằng 0 để có BGM loop lặp lại và lặp lại, hoặc 0 để vô hiệu hóa looping.

**volume = *volume_scale* (int)**
Nếu không có BGM mới nào được chọn thành công, *volume_scale* sẽ thay đổi âm lượng để chơi BGM.

**loopstart = *start_sample* (int)**
Số mẫu của vị trí bắt đầu vòng lặp.

**loopend = *end_sample* (int)**
Số mẫu vị trí cuối vòng lặp.

**startposition = *sample_point* (int)**
Điểm mẫu nơi âm nhạc nên bắt đầu chơi.

**freqmul = *freqmul* (float)**
Tỷ lệ nhân tần số của BGM (định hành độ cao và tốc độ).

**loopcount = *loop_count* (int)**
Thay đổi số lần BGM này nên vòng. một giá trị âm làm cho nó vòng vô hạn. mặc định đến -1.

**Ví dụ:**

Khôi phục âm nhạc được gán cho trận đấu hiện tại:

```go
playBgm{
    source: "match";
}
```

Chơi âm nhạc tuyên bố trực tiếp trong giai đoạn hiện tại DEF:

```go
playBgm{
    source: "stagedef";
}
```

Chơi một tập tin âm nhạc trực tiếp:

```go
playBgm{
    bgm: "sound/music.ogg";
    loop: 1;
    volume: 100;
    loopstart: 0;
    loopend: 100000;
    startposition: 0;
    freqmul: 1.0;
    loopcount: -1;
}
```

Ngừng chơi nhạc hiện tại:

```go
playBgm{
    bgm: "";
}
```

## <a name="new_printtoconsole">PrintToConsole</a>

Bộ điều khiển này chỉ hữu ích cho debugging. PrintToConsole in một tin nhắn được xác định đến console chế độ debug, cũng như cửa sổ đầu cuối / dòng lệnh, nếu nó mở.

Tự chấp nhận tất cả [DisplayToClipboard](State-controllers-(changed).md#changed_clipboard) các tham số. <!-- inherit: displaytoclipboard -->

**Tham số bắt buộc:**

**text = "*format_string*" (string)**
*format_string* phải được bao gồm trong các đoạn trích đôi. Đây là một chuỗi định dạng printf, vì vậy nếu bạn biết về printf, bạn có thể bỏ qua mô tả này. Dòng định dạng chứa bất kỳ văn bản nào bạn muốn hiển thị. Bạn cũng có thể sử dụng \n để tạo ra một đoạn đường, và \t để tạo ra một ký tự tab (thiều chiều rộng tương đương với 4 ký tự). Để hiển thị giá trị của một biểu thức toán học, bạn có thể đặt một %d (đối với ints) hoặc một %f (đối với floats) vào chuỗi định dạng, sau đó chỉ định biểu thức trong danh sách các param. Để hiển thị một ký tự %, bạn phải đặt %% trong chuỗi định dạng.

Các định dạng quy định sau đây được chấp nhận: %v (bất kỳ loại nào), %d, %i, %f, %F, %e, %E, %g, hoặc %G. Hình thức quy định cấu trúc như %0.2f cũng được hỗ trợ.

**Tham số tùy chọn:**

**params = *exp_1*, *exp_2*, ... (int, float or string)**

Số lượng không giới hạn của các lập luận số có thể được chỉ định trong chuỗi định dạng. Chúng nên được liệt kê dưới mục Params, theo thứ tự.

Nếu có sự không phù hợp giữa mô tả định dạng và tham số thực sự được cung cấp, thì giá trị thực tế của tham số sẽ được hiển thị trong một hình thức thích hợp cho loại đó, sử dụng các tùy chọn định dạng mặc định.

**Ví dụ:**
```ini
[State Test]
type = PrintToConsole
text = "The value of var(17) is %d, which is %f%% of 23.\n\t--Kiwi."
params = var(17):=1,var(17)/.230

; prints the following to console:
;The value of var(17) is 1, which is 4.347826% of 23.
;	--Kiwi.
```

## <a name="new_redlifeadd">RedLifeAdd</a>

Thêm số lượng được chỉ định vào cuộc sống đỏ của người chơi, được quy mô bằng nhân viên phòng thủ của người chơi nếu cần thiết.

**Tham số bắt buộc:**

**value = *add_amt* (int)**
*add_amt* là con số để thêm vào cuộc sống đỏ của người chơi.

**Tham số tùy chọn:**

**absolute = *abs_flag* (int)**
Nếu *abs_flag* là 1, thì *add_amt* sẽ không được quy mô (i.e. tấn công và phòng thủ nhân sẽ bị bỏ qua).

**Ví dụ:**
```go
redLifeAdd{value: 10; absolute: 1}
```

## <a name="new_redlifeset">RedLifeSet</a>

Đặt số lượng cuộc sống đỏ mà người chơi có.

**Tham số bắt buộc:**

**value = *set_amt* (int)**
*set_amt* là giá trị mới để thiết lập cuộc sống đỏ của người chơi.

**Ví dụ:**
```go
redLifeSet{value: 100}
```

## <a name="new_remapsprite">RemapSprite</a>

Remaps một sprite với một khác (hoặc làm điều này cho nhiều sprites cùng một lúc, dựa trên CNS của nhân vật [Pre-set](Character-features.md#cns_remappreset) dữ liệu)

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**reset = *reset_flag* (int)**
Đặt lên 1 để đặt lại tất cả các bản đồ sprite hiện có.

**preset = "*preset_name*" (string)**
Tên của nhân vật CNS `RemapPreset` dữ liệu.

**source = *src_spr_grp*, *src_spr_item* (int, int)**
Xem dưới đây.

**dest = *dst_spr_grp*, *dst_spr_item* (int, int)**
Bất kỳ hoạt hình nào tham khảo nguồn sprite sẽ được vẽ bằng dest sprite thay vào đó. lưu ý rằng số nhóm và mục dest sprite đề cập đến một số sprite không được lập bản đồ.

**Ví dụ:**
```ini
[State Test]
type = RemapSprite
trigger1 = var(10)=1
preset = "MyTransformation"
reset = 1
```

## <a name="new_removestoryboard">RemoveStoryboard</a> (nightly build only)

Xóa tất cả các storyboard của một người chơi, hoặc chỉ là các storyboard với số ID được xác định.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**ID = *remove_id* (int)**
remove_id là số ID của storyboard để loại bỏ nếu bị bỏ đi, loại bỏ tất cả các storyboard thuộc sở hữu của người chơi.

**Ví dụ:**
```ini
[State Test]
type = RemoveStoryboard
trigger1 = time = 30
ID = 10
```

## <a name="new_removetext">RemoveText</a>

Xóa tất cả các tin nhắn của một người chơi, hoặc chỉ những tin nhắn với số ID được chỉ định.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**ID = *remove_id* (int)**
remove_id là số ID của các văn bản để xóa. Nếu bỏ qua, nó sẽ xóa tất cả các văn bản thuộc sở hữu của người chơi.

**index = *text_index* (int)**
Chỉ mục của các văn bản để loại bỏ. mặc định đến -1 (tất cả các văn bản với ID).

**Ví dụ:**
```ini
[State Test]
type = RemoveText
trigger1 = time = 30
ID = 10
```

## <a name="new_rootmapadd">RootMapAdd</a>

Nếu người chơi là một trợ lý, thêm giá trị vào bản đồ của root. Nếu người chơi không phải là một trợ lý, điều khiển này không làm gì. Root đề cập đến người chơi chính.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta thêm giá trị vào.

**value = *expr* (int or float)**
*expr* là giá trị để thêm vào bản đồ.

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để thêm vào. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
rootMapAdd{map: "example"; value: 1}
```

## <a name="new_rootmapset">RootMapSet</a>

Nếu người chơi là một trợ lý, đặt giá trị root của bản đồ. Nếu người chơi không phải là một trợ lý, điều khiển này không làm gì. Root đề cập đến người chơi chính.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta gán giá trị.

**value = *expr* (int or float) (or string in nightly build)**
*expr* là giá trị để gán cho bản đồ.

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để gán. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
rootMapSet{map: "example"; value: 1}
```

## <a name="new_rootvaradd">RootVarAdd</a>

Nếu người chơi là một trợ lý, thêm giá trị vào các biến làm việc của root. Hoặc một biến nổi hoặc một biến int có thể được thêm bởi bộ điều khiển này. Nếu người chơi không phải là một trợ lý, bộ điều khiển này không làm gì. Root đề cập đến người chơi chính.

**Các tham số cần thiết (tiền phiên bản):**

**v = *var_no* (int)**
*var_no* nên đánh giá cho một số nguyên từ 0 đến 59.

**value = *int_expr* (int)**
*int_expr* là giá trị để thêm vào biến int được chỉ ra bởi var_no.

**Các tham số cần thiết (khả năng nổi):**

**fv = *var_no* (int)**
*var_no* nên đánh giá cho một số nguyên từ 0 đến 39.

**value = *float_expr* (float)**
*float_expr* là giá trị để thêm vào biến nổi được chỉ ra bởi var_no.

**Hình ngữ pháp thay thế:**
**var(var_no) = *int_expr* (tài bản)**
**fvar(var_no) = *float_expr* (tạm dịch float)**

Tự chấp nhận tất cả [VarAdd](State-controllers-(changed).md#changed_varset) các tham số. <!-- inherit: varadd -->

**Ví dụ:**
```go
rootVarAdd{v: 0; value: 1}
```

## <a name="new_rootvarset">RootVarSet</a>

Nếu người chơi là một trợ lý, thiết lập các biến hoạt động của giá trị root. Một biến nổi hoặc một biến int có thể được thiết lập bởi bộ điều khiển này. Nếu người chơi không phải là một trợ lý, bộ điều khiển này không làm gì. Root đề cập đến người chơi chính.

**Các tham số cần thiết (tiền phiên bản):**

**v = *var_no* (int)**
*var_no* nên đánh giá cho một số nguyên từ 0 đến 59.

**value = *int_expr* (int)**
*int_expr* là giá trị để gán cho biến int được chỉ định bởi var_no.

**Các tham số cần thiết (khả năng nổi):**

**fv = *var_no* (int)**
*var_no* nên đánh giá cho một số nguyên từ 0 đến 39.

**value = *float_expr* (float)**
*float_expr* là giá trị để gán cho biến nổi được chỉ định bởi var_no.

**Hình ngữ pháp thay thế:**
**var(var_no) = *int_expr* (tài bản)**
**fvar(var_no) = *float_expr* (tạm dịch float)**

Tự chấp nhận tất cả [VarSet](State-controllers-(changed).md#changed_varset) các tham số. <!-- inherit: varset -->

**Ví dụ:**
```go
rootVarSet{v: 0; value: 1}
```

## <a name="new_roundtimeadd">RoundTimeAdd</a>

Thêm số lượng ticks được xác định vào thời gian vòng.

**Tham số bắt buộc:**

**value = *add_ticks* (int)**
add_ticks xác định số lượng ticks nên được thêm vào vòng thời gian.

**Ví dụ:**
```go
roundTimeAdd{value: 60}
```

## <a name="new_roundtimeset">RoundTimeSet</a>

Đặt thời gian vòng tròn cho số lượng vỏ được chỉ định.

**Tham số bắt buộc:**

**value = *set_ticks* (int)**
set_ticks xác định số ticks nên được thiết lập như một thời gian vòng hiện tại.

**Ví dụ:**
```go
roundTimeSet{value: 60}
```

## <a name="new_runstate">RunState</a> (nightly build only)

Cho phép thực hiện mã trạng thái mà không thay đổi trạng thái hiện tại của người chơi.

**Tham số bắt buộc:**

**value = *state_number* (int)**

Số trạng thái để chạy.

**Tham số tùy chọn:**

**playerno = *player_number* (int)**

Người chơi của ai nói phải sử dụng, mặc định sở hữu số người chơi.

**Ví dụ:**
```ini
if ctrl && prevMoveType = H {
	runState{value: -1}
}
```

## <a name="new_savefile">SaveFile</a>

Đặt dữ liệu được chỉ định lại với nhau và lưu nó như là nhị phân. Nó sử dụng gob, một định dạng theo chuỗi cho ngôn ngữ Go, như là định dạng lưu trữ. Tất cả các nhân vật được chỉ định bởi nhân vật hoặc trợ lý đã thực hiện chức năng được lưu trữ tại thời điểm đó.

**Tham số bắt buộc:**

**savedata = *var_type* (string)**
Chỉ định loại dữ liệu cần lưu. Các giá trị hợp lệ cho var_type là "var", "fvar" và "map".

**path = "*save_path*" (string)**
Chỉ định đường dẫn tập tin mục đích lưu (xét đối với thư mục ký tự). Có thể sử dụng bất kỳ mở rộng nào (.gob được khuyến cáo)

**Tham số tùy chọn:**

**maps = *map_1*, *map_2*, *map_3*... (string)**
Một danh sách các bản đồ để tải.

**maps.include = *filter* (string)**
Tất cả các bản đồ có chuỗi này trong tên của họ sẽ được lưu.

**Ví dụ:**
```ini
[State Test]
type = SaveFile
trigger1 = time = 10
savedata = var
path = "kfm.gob"
```

## <a name="new_shaderset">ShaderSet</a>

Đặt tùy chỉnh shader được chỉ định cho nhân vật.

**Tham số bắt buộc:**

**shader = "*shader_name*" (string)**
Cài đặt tên từ các tùy chỉnh shader hiện đang tải.

**name = "*shader_name*" (string)** (nightly build only)
Thay thế `shader` trong công trình ban đêm.

**Tham số tùy chọn:**

**time = *time* (int)**
Shader tùy chỉnh được hiển thị cho số lượng ticks được chỉ định trước khi được loại bỏ.
Chỉ định -1 sẽ ngăn chặn nó được loại bỏ cho đến khi ShaderSet được áp dụng lại.

**shaderparam.pX = *value* (float)**
Chỉ định giá trị để gửi đến shader tùy chỉnh. Giá trị được chỉ định ở đây có thể được sử dụng như một biến trong shader tùy chỉnh.
X được giới hạn từ 0 đến 15, và tối đa 16 giá trị có thể được gửi.

Các biến shaderparam được định nghĩa trong các shader tùy chỉnh, ví dụ:

**OpenGL:**
```
	uniform float p0, p1, p2, p3, p4, p5, p6, p7;
	uniform float p8, p9, p10, p11, p12, p13, p14, p15;
```

**Vulkan:**
```
layout(push_constant, std430) uniform u {
	vec4 palUV;
	float p0, p1, p2, p3, p4, p5, p6, p7;
	float p8, p9, p10, p11, p12, p13, p14, p15;
};
```

**paramX = *value* (float)** (nightly build only)
Thay thế `shaderparam.pX` trong cấu trúc đêm. Ngoài ra, ngôn ngữ shader sử dụng một mảng thay vì:

**OpenGL:**
```
	uniform float param[16];
```

**Vulkan:**
```
layout(push_constant, std430) uniform u {
	vec4 palUV;
	float param[16];
};
```

**shadertexX.spr = *group*, *image* (int, int)**
**shadertexX.anim = *anim_no* (int)**
Chỉ định kết cấu để gửi đến shader tùy chỉnh. các sprite được chỉ định ở đây có thể được sử dụng như kết cấu trong shader tùy chỉnh.
Bạn có thể xác định 1 hoặc 2 cho X, và gửi lên đến hai sprite.
Mỗi text có thể được gán một số sprite (spr) hoặc một số anim.
Lưu ý rằng vì các kết cấu được tải như dữ liệu thô, hình ảnh với bảng màu có thể không hiển thị chính xác như hiện tại.

Các kết cấu Shadertex được xác định trong các shader tùy chỉnh, ví dụ:

**texX.spr = *group*, *image* (int, int)** (nightly build only)
**texX.anim = *anim_no* (int)** (nightly build only)
Thay thế `shadertexX.spr` và `shadertexX.anim` trong việc xây dựng ban đêm.

**OpenGL:**
```
	uniform sampler2D tex1;
	uniform sampler2D tex2;
```

**Vulkan:**
```
	layout(binding = 5) uniform sampler2D tex1;
	layout(binding = 6) uniform sampler2D tex2;
```

**Ví dụ:**
```go
shaderSet{
    shader: "myShader";
    time: -1;
    shaderparam.p0: 1.0;
    shaderparam.p1: 0.5;
    shadertex1.spr: 0, 0;
    shadertex2.anim: 0;
}
```

**Chỉ có trong bản nightly:**
```go
shaderSet{
    name: "myShader";
    time: -1;
    param0: 1.0;
    param1: 0.5;
    tex1.spr: 0, 0;
    tex2.anim: 0;
}
```

### <a name="new_shader_playerno">playerno</a> (nightly build only)

**playerno = *player_number* (int)**

Chỉ định số người chơi sở hữu shader được sử dụng.

### <a name="new_shader_shadow">shadow</a> (nightly build only)

**shadow = *shadow_flag* (boolean)**

Định nghĩa nếu shader cũng ảnh hưởng đến char shadow.

### <a name="new_shader_reflection">reflection</a> (nightly build only)
**reflection = *reflection_flag* (boolean)**

Chỉ định nếu shader cũng ảnh hưởng đến phản xạ char.

### <a name="new_shader_afterimage">afteriamge</a> (nightly build only)
**afterimage = *afterimage_flag* (boolean)**

Định nghĩa nếu shader cũng ảnh hưởng đến char afterimage.

## <a name="new_shiftinput">ShiftInput</a>

Cho phép thay đổi tạm thời chức năng của các phím của người chơi.

**Tham số bắt buộc:**

**input = *key* (string)**
Chìa khóa phải được thay đổi

**output = *key* (string)**
Chức năng mới cho khóa đó

Chìa khóa hợp lệ là:
U, D, L, R, a, b, c, x, y, z, s, d, w, m, không có

Đặt `input` và `output` lên `none`, đặt lại tất cả các nút vào trạng thái bình thường ngay lập tức.

**Ví dụ:**
```
# Invert all directions
shiftInput{input: U; output: D}
shiftInput{input: D; output: U}
shiftInput{input: L; output: R}
shiftInput{input: R; output: L}

# Disable button a
shiftInput{input: a; output: none}

```

## <a name="new_savestate">SaveState</a>

Cứu trạng thái trò chơi hiện tại, để [LoadState](State-controllers-(new).md#new_loadstate) trạng thái được lưu trước khung tiếp theo. Chỉ có một trạng thái được giữ lại; lưu lại thay thế nó.
Bộ điều khiển này được thiết kế cho debugging và các công cụ đào tạo.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

không có

**Ví dụ:**
```ini
[State Test]
type = SaveState
trigger1 = Command = "save"
```

## <a name="new_scoreadd">ScoreAdd</a>

Thêm số điểm được chỉ định vào số điểm hiện tại của P1.

**Tham số bắt buộc:**

**value = *expr* (float)**
*expr* là số điểm điểm để thêm vào số điểm hiện tại của P1.

**Ví dụ:**
```ini
[State Test]
type = ScoreAdd
trigger1 = AnimElem = 21
value = 100
```

## <a name="new_storyboard">Storyboard</a>

Trò chơi storyboard được chỉ định trong một trận đấu. Mỗi lần thực hiện tạo ra một trường hợp riêng biệt, cho phép nhiều storyboard được chơi cùng một lúc.

**Tham số bắt buộc:**

**path = *storyboard_path* (string)**
Chỉ định đường dẫn đến tệp storyboard. Các đường dẫn tương đối được tìm kiếm trước tiên từ thư mục của nhân vật, sau đó từ thư mục cấp cao Ikemen.

**Tham số tùy chọn:**

**id = *storyboard_id* (int)** (nightly build only)
Đề xuất một ID được sử dụng bởi ModifyStoryboard và RemoveStoryboard. Tầm định đến 0. ID là địa phương cho nhân vật hoặc trợ lý sở hữu bản thể hiện; storyboard của người chơi khác với cùng ID không bị ảnh hưởng.

**space = *coordinate_space* (string)** (nightly build only)
Định nghĩa không gian phối hợp trong đó storyboard sẽ được tạo ra `space` là:
* *không có*
Sử dụng hệ thống rendering và phối hợp bình thường của storyboard, mà không áp dụng vị trí phù hợp hoặc chuyển đổi camera. Các tham số `pos`, `scale`, `facing`, `bindID` và `bindtime` không ảnh hưởng đến rendering trong không gian này. Đây là mặc định.
* *màn hình*
Điều này phối hợp các bản đồ không gian đến màn hình. góc trên bên trái là 0,0 và góc dưới bên phải là ScreenWidth,ScreenHeight (xem các kích hoạt với những tên này).
* *giai đoạn*
Nó phối hợp các bản đồ không gian với không gian sân đấu nơi người chơi cư trú. 0,0 là trung tâm của sân đấu ở cấp độ mặt đất.

**pos = *off_x*, *off_y* (float, float)** (nightly build only)
Nếu storyboard không bị ràng buộc, `off_x` và `off_y` chỉ định vị trí để tạo storyboard. Nếu storyboard bị ràng buộc, `off_x` và `off_y` chỉ định sự thay đổi từ đối tượng mà storyboard bị ràng buộc `none` không gian.

**scale = *x_scale*, *y_scale* (float, float)** (nightly build only)
`x_scale` và `y_scale` xác định các yếu tố quy mô để áp dụng cho storyboard ở hướng ngang và thẳng đứng. Cả hai đều mặc định là 1 (không quy mô) nếu bị bỏ qua. Không có hiệu ứng trong không gian `none`.

**facing = *facing* (int)** (nightly build only)
Đặt đối diện với 1 để có mặt storyboard theo cùng hướng như tích cực `off_x`, và -1 để có mặt storyboard theo hướng ngược lại `none` không gian.

**bindID = *bind_id* (int)** (nightly build only)
ID số người chơi hoặc trợ lý để liên kết. Vị trí của một storyboard bị ràng buộc là tương đối với đối tượng mà nó bị ràng buộc. Các giá trị đặc biệt là -1 (bind to the player executing the state controller) và -2 (don't bind) `bindID` không -2. Chỉ có `stage` các storyboard không gian có thể bị ràng buộc.

**bindtime = *bind_time* (int)** (nightly build only)
Định nghĩa số ticks trò chơi để giữ cho storyboard bị ràng buộc. Sau khi thời gian kết nối đã hết hạn, storyboard sẽ không còn bị ràng buộc với điểm kết nối, và sẽ duy trì vị trí của nó. Nếu `bind_time` là -1, thì storyboard sẽ bị ràng buộc cho đến khi storyboard được loại bỏ hoặc một bộ điều khiển khác ảnh hưởng đến thời gian kết nối.

**Lưu ý:**
* Bắt đầu một storyboard với một ID đã được sử dụng không thay thế phiên bản hiện có.
* Đặt áp dụng cho nền 2D, video, các lớp hoạt hình và văn bản. Sự chuyển đổi hiện tại không đặt nền mô hình 3D trong không gian sân đấu.
* Việc phát lại video không được quay lại bằng cách tải trạng thái lưu. Đừng dựa vào khung video vẫn đồng bộ với một bộ hẹn giờ cảnh được phục hồi bởi rollback.
* Những điều sau đây: [cài đặt storyboard](Storyboard-features.md#scenedef) giữ âm nhạc phù hợp và vô hiệu hóa bỏ qua và hủy bỏ bàn phím:
```ini
[SceneDef]
stopmusic = 0
key.skip =
key.cancel =
```

**Ví dụ:**
* Đưa ra trong không gian phối hợp storyboard:
```ini
type = Storyboard
trigger1 = Time = 0
path = "data/ikemen1/logo.def"
space = none
```

* Giữ một hiệu ứng cho người chơi trong suốt cuộc đời:
```ini
[State 1000, Cinematic effect]
type = Storyboard
trigger1 = Time = 0
path = "data/ikemen1/logo.def"
ID = 10
space = stage
pos = 0, -60
facing = Facing
bindID = -1
bindtime = -1
```

* Chơi một màn hình phủ lên:
```ini
[State 1000, Screen overlay]
type = Storyboard
trigger1 = Time = 0
path = "data/ikemen1/logo.def"
ID = 20
space = screen
pos = 0, 0
```

* Đặt một hiệu ứng không bị ràng buộc ở vị trí hiện tại của người chơi:
```ini
[State 1000, Stationary effect]
type = Storyboard
trigger1 = Time = 0
path = "data/ikemen1/logo.def"
ID = 30
space = stage
pos = Pos X + CameraPos X, Pos Y
facing = Facing
```

## <a name="new_tagin">TagIn</a>

Làm cho P1 and/or được xác định đối tác thoát `Standby` trạng thái. nếu không có tham số được cung cấp nó ảnh hưởng đến người chơi đã gọi nó

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

Tự chấp nhận tất cả [TagOut](State-controllers-(new).md#new_tagout) các thông số, cộng với những điều sau đây. <!-- inherit: tagout -->
**ctrl = "*ctrl_flag*" (int)**
Đặt cờ điều khiển của P1.

**leader = *leader_playerno* (int)**
Đặt người chơi được coi là một [lãnh đạo nhóm](Triggers-(new).md#new_teamleader) cho các quy định [playerno](Triggers-(new).md#new_playerno).

**partnerctrl = *partnerctrl_flag* (int)**
Đặt cờ điều khiển partner_no.

**memberno = *player_memberno* (int)**
Thay đổi vị trí của người chơi trong đội.

**Ví dụ:**
```ini
[State]
type = TagIn
trigger1 = Time = 0
leader = PlayerNo
stateno = 5600
```

## <a name="new_tagout">TagOut</a>

Làm cho người chơi and/or đối tác được chỉ định vào trạng thái `Standby`. Nếu không có tham số được cung cấp nó ảnh hưởng đến người chơi đã gọi nó.
Mục đích chính của lá cờ `Standby` là để đưa một người chơi ra ngoài để nó không can thiệp vào trận đấu Tag.
* Người chơi trở nên không thể đánh được
* Người chơi không thể đánh hoặc đẩy người chơi khác
* Camera sẽ không theo dõi người chơi
* `Enemy` và `P2` gia đình kích hoạt sẽ không nhận được người chơi

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**self = *self_flag* (int)**
Đặt 0 để không ảnh hưởng đến P1.

**partner = *partner_no* (int)**
Định rõ đồng đội nào bị ảnh hưởng.

**stateno = *state_no* (int)**
Số trạng thái để thay đổi P1.

**partnerstateno = *partnerstate_no* (int)**
Số trạng thái để đổi *partner_no* thành.

**memberno = *player_memberno* (int)**
Thay đổi vị trí của người chơi trong đội.

**Ví dụ:**
```ini
[State]
type = TagOut
trigger1 = Time = 0
memberNo = 3
```

## <a name="new_targetadd">TargetAdd</a>

Thêm người chơi với tên ID được chỉ định vào danh sách mục tiêu của người chơi ban đầu.
Đừng nhầm lẫn người chơi này ID với mục tiêu ID. mục tiêu ID có thể được gán với `chainID` tham số của [GetHitVarSet](State-controllers-(new).md#new_grthitvarset).

**Tham số bắt buộc:**

**PlayerID = *ID* (int)**
ID của người chơi để được thêm vào.

**Ví dụ:**
```go
targetAdd{playerID: 60}
```

## <a name="new_targetdizzypointsadd">TargetDizzyPointsAdd</a>

Thêm số lượng được chỉ định vào tất cả các điểm chóng mặt của mục tiêu.

**Tham số bắt buộc:**

**value = *add_amt* (int)**
*add_amt* được thêm vào các điểm chóng mặt của mỗi mục tiêu.

**Tham số tùy chọn:**

**ID = *target_id* (int)**
Định mục tiêu mong muốn ID chỉ có mục tiêu với mục tiêu này ID các mặc định đến -1 (chấn động tất cả các mục tiêu.)

Tự chấp nhận tất cả [DizzyPointsAdd](State-controllers-(new).md#new_dizzypointsadd) các tham số. <!-- inherit: dizzypointsadd -->

**Ví dụ:**
```go
targetDizzyPointsAdd{value: 10; ID: -1}
```

## <a name="new_targetguardpointsadd">TargetGuardPointsAdd</a>

Thêm số tiền được chỉ định vào tất cả các điểm bảo vệ của mục tiêu.

**Tham số bắt buộc:**

**value = *add_amt* (int)**
*add_amt* được thêm vào các điểm bảo vệ của mỗi mục tiêu.

**Tham số tùy chọn:**

**ID = *target_id* (int)**
Định mục tiêu mong muốn ID chỉ có mục tiêu với mục tiêu này ID các mặc định đến -1 (chấn động tất cả các mục tiêu.)

Tự chấp nhận tất cả [GuardPointsAdd](State-controllers-(new).md#new_guardpointsadd) các tham số. <!-- inherit: guardpointsadd -->

**Ví dụ:**
```go
targetGuardPointsAdd{value: 10; ID: -1}
```

## <a name="new_targetredlifeadd">TargetRedLifeAdd</a>

Thêm số lượng được chỉ định vào thời gian sống đỏ của tất cả các mục tiêu, được quy mô bằng nhân số phòng thủ của các mục tiêu nếu cần thiết.

**Tham số bắt buộc:**

**value = *add_amt* (int)**
*add_amt* được thêm vào cuộc sống đỏ của mỗi mục tiêu.

**Tham số tùy chọn:**

**ID = *target_id* (int)**
Định mục tiêu mong muốn ID chỉ có mục tiêu với mục tiêu này ID các mặc định đến -1 (chấn động tất cả các mục tiêu.)

**absolute = *abs_flag* (int)**
Nếu *abs_flag* là 1, thì *add_amt* sẽ không được quy mô (i.e. tấn công và phòng thủ nhân sẽ bị bỏ qua).

**Ví dụ:**
```go
targetRedLifeAdd{value: 10; ID: -1; absolute: 1}
```

## <a name="new_targetscoreadd">TargetScoreAdd</a>

Thêm số điểm được chỉ định vào đếm điểm hiện tại của mục tiêu.

**Tham số bắt buộc:**

**value = *expr* (float)**
*expr* là số điểm điểm để thêm vào con số điểm hiện tại của mục tiêu.

**Tham số tùy chọn:**

**ID = *target_id* (int)**
Định mục tiêu mong muốn ID chỉ có mục tiêu với mục tiêu này ID các mặc định đến -1 (chấn động tất cả các mục tiêu.)

**Ví dụ:**
```go
targetScoreAdd{value: 100; ID: -1}
```

## <a name="new_teammapadd">TeamMapAdd</a>

Thêm giá trị cho tất cả các bản đồ thành viên nhóm.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta thêm giá trị vào.

**value = *expr* (int or float)**
*expr* là giá trị để thêm vào bản đồ.

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để thêm vào. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
teamMapAdd{map: "example"; value: 1}
```

## <a name="new_teammapset">TeamMapSet</a>

Đặt giá trị cho tất cả các thành viên nhóm bản đồ.

**Tham số bắt buộc:**

**map = "*map_name*" (string)**
Chỉ định tên của bản đồ mà chúng ta gán giá trị.

**value = *expr* (int or float) (or string in nightly build)**
*expr* là giá trị để gán cho bản đồ.

**index = *index* (int)** (nightly build only)
Chỉ số mục nhập bản đồ để gán. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index.

**Ví dụ:**
```go
teamMapSet{map: "example"; value: 2}
```

## <a name="new_textrender">Text</a>

Bộ điều khiển văn bản được sử dụng để hiển thị văn bản trên màn hình.

**Tham số bắt buộc:**

không có

**Tham số tùy chọn:**

**removetime = *rem_time* (int)**
Các văn bản sẽ được xóa sau khi được hiển thị cho số ticks trò chơi rem_time.

**layerno = *layer_no* (int)**
Đặt lớp mà văn bản sẽ được vẽ lên. 0 là phía trước nền, nhưng phía sau người chơi. 1 là phía trước người chơi, nhưng phía sau khung cảnh đầu tiên. 2 là phía trước khung cảnh đầu tiên.

**localcoord = *coord_x*, *coord_y* (int, int)**
Đặt tùy chỉnh localcoord. Nếu bỏ qua, lifebar font mặc định cho lifebar localcoord, font nhân vật và debug font mặc định cho màn hình localcoord.

**text = "*format_string*" (string)**
Văn bản để hiển thị. Các mặc định cho "%v" (đưa ra lập luận *params* đầu tiên của bất kỳ loại nào). *format_string* phải được bao gồm trong các chỉ số hai lần. Đó là một chuỗi định dạng *printf*. Bạn có thể sử dụng \t để tạo một ký tự tab (thiều chiều rộng tab tương đương với 4 ký tự) và \n để phá vỡ các đường. Để hiển thị giá trị của một biểu thức toán học, bạn có thể đặt một %d (cho ints) hoặc một %f (cho floats) trong chuỗi định dạng, sau đó chỉ định biểu thức trong danh sách param. Để hiển thị một ký tự %f, bạn phải đặt %% trong chuỗi định dạng. Các đặc điểm định dạng được chấp nhận: %v (bất kỳ loại), %d, %i, %f, F, %e, %E, g hoặc G.

**params = *exp_1*, *exp_2*, ... (int, float or string)**

Số lượng không giới hạn của các lập luận số có thể được chỉ định trong chuỗi định dạng.

**font = [F]*font_no* (int)**
*font_no* chỉ định số phông chữ để sử dụng cho việc hiển thị văn bản. Phụ tiền 'F' là tùy chọn: nếu được bao gồm, thì văn bản sẽ được hiển thị bằng cách sử dụng phông chữ lifebar (fight.def). Nếu không thì phông chữ [được tuyên bố](Character-features.md#def_files_font) trong nhân vật DEF file được sử dụng. Nếu font được chỉ định không tồn tại debug font được sử dụng debug chữ.

**bank = *bank_no* (int)**
Ban màu của phông chữ để sử dụng. Hãy tham khảo phông chữ cho các ngân hàng màu nào nó có.

**align = *alignment* (int)**
*alignment* là một số đại diện cho sự sắp xếp văn bản. 1 là bên trái, 0 nghĩa là trung tâm, và -1 là cho sự sắp xếp phải.

**angle = *angle* (int)**
Chỉ định xoay, điểm xoay dựa trên sự sắp xếp của văn bản.

**pos = *off_x*, *off_y* (int, int)**
Định nghĩa vị trí thay thế để tạo văn bản.

**scale = *x_scale*, *y_scale* (float, float)**
Định nghĩa các yếu tố quy mô để áp dụng cho văn bản theo hướng ngang và dọc.

**color = *r*, *g*, *b*, *a* (int, int, int, int)**
Giá trị điều chỉnh màu sắc cho phông chữ. Tầm định là 256,256,256,256 (không có điều chỉnh màu sắc).

**id = *id_no* (int)**
Chỉ định số ID cho văn bản này được sử dụng để xác định văn bản cụ thể trong numText trigger và removeText sctrl.

**textspacing = *x_spacing*, *y_spacing* (float, float)**
Định nghĩa khoảng cách bổ sung giữa các chữ cái (*x_spacing*) và khoảng cách thêm giữa các đường khi `\n` được sử dụng để phá vỡ các đường (*y_spacing*). Các giá trị này được thêm vào phía trên của font ⁇ s DEF Giá trị khoảng cách.

**textdelay = *time* (float)**
Điều chỉnh thời gian gõ văn bản, càng dài thời gian càng dài sự chậm trễ giữa mỗi chữ cái được gõ.

**velocity = *vel_x*, *vel_y* (float, float)**
Lấy tốc độ cho văn bản trên trục được xác định.

**accel = *accel_x*, *accel_y* (float, float)**
Sử dụng tăng tốc cho văn bản trên trục được xác định.

**friction = *friction_x*, *friction_y* (float, float)**
Sử dụng độ chi phối cho văn bản trên trục được xác định (ví dụ giá trị chi phối: 0,95).

**xshear = *xshear* (float)**
Chỉ định số lượng cắt ngang để áp dụng cho văn bản.

**maxdist = *maxdist* (float)**
Định nghĩa tốc độ tối đa vượt quá đó tốc độ bổ sung sẽ không còn được áp dụng nữa.

chấp nhận [PalFX](State-controllers-(changed).md#changed_palfx) các tham số với `palfx.` ví dụ: `palfx.hue`. <!-- inherit: palfx prefix=palfx. -->

**hidewithbars = *bvalue* (bool)**
Khả năng tham số này sẽ ẩn văn bản tự động khi màn hình chiến đấu bị ẩn.

**xangle = *xangle* (float)**
**yangle = *yangle* (float)**
Chuyển xung quanh trục X và Y, như trong các tham số Explod cùng tên.

**projection = *projection* (string)**
**focallength = *focallength* (float)**
Như trong vụ nổ [dự án](State-controllers-(changed).md#changed_explod_projection) và [độ dài của ngọn lửa](State-controllers-(changed).md#changed_explod_focallength) các tham số.

chấp nhận [ShaderSet](State-controllers-(new).md#new_shaderset) các thông số với tiền tố `shader.`, ví dụ `shader.name`. (nightly build only) <!-- inherit: shaderset prefix=shader. -->

**Ví dụ:**
```go
text{
    text: "Value %d";
    params: 42;
    removetime: 60;
    layerno: 1;
    localcoord: 320, 240;
    font: 0;
    bank: 0;
    align: 1;
    angle: 0;
    pos: 10, 20;
    scale: 1.0, 1.0;
    color: 256, 256, 256, 256;
    id: 1;
    textspacing: 0, 0;
    textdelay: 0;
    velocity: 0, 0;
    accel: 0, 0;
    friction: 0.95, 0.95;
    xshear: 0;
    maxdist: 0;
    hidewithbars: true;
}
```

## <a name="new_transformclsn">TransformClsn</a>

Thay đổi hình học hoặc một số tính chất của các hộp va chạm của người chơi.

**Tham số bắt buộc:**

Không có.

**Tham số tùy chọn:**

**group = *group* (int)** (nightly build only)

Loại hộp va chạm để biến đổi.
Các giá trị hợp lệ: `All`, `None`, `Clsn1`, `Clsn2`, `Size` và `Dummy`.
Sử dụng `None` sẽ loại bỏ tất cả các bộ sửa đổi hoạt động.
Theo mặc định là `None`.

**index = *index* (int)** (nightly build only)

Xác định chỉ số của hộp va chạm để biến đổi `-1` cho tất cả họ.

**scale = *x_scale*, *y_scale* (float, float)**

Máy nhân quy mô để áp dụng cho các hộp.

**angle = *angle* (float)**

Thay đổi góc của các hộp bằng độ.

**pivot = *pivot_x*, *pivot_y* (float, float)**

Xác định trung tâm quay của góc.

**Ví dụ:**
```go
transformClsn{
    group: clsn1;
    scale: 1.1, 1.1;
    angle: 15;
    pivot: 0, -50;
}
```

## <a name="new_transformsprite">TransformSprite</a>

Lấy một số biến dạng vào chất xăng của Char.

**Tham số bắt buộc:**

Ít nhất một trong các tham số tùy chọn.

**Tham số tùy chọn:**

**window = *x1*, *y1*, *x2*, *y2* (float, float, float, float)**

Các tham số cửa sổ hình thành một hình chữ nhật (tương tự như clsn) so với char, bên ngoài mà các pixel sẽ không được vẽ.

**xshear = *xshear* (float)**

Định nghĩa số lượng cắt ngang để áp dụng cho char.

**projection = *projection_type* (string)**

Giá trị hợp lệ:
- `orthographic` (tầm)
- `perspective` (sự biến dạng liên quan đến trung tâm màn hình)
- `perspective2` (sự biến dạng so với sprite)

Ảnh hưởng đến cách thức rút ra tinh thần Char khi `xangle` hoặc `yangle` không bằng 0.

**focallength = *focallength* (float)**

Độ dài trọng tâm của chiếu. Không làm gì khi chiếu không phải là quan điểm hoặc quan điểm2.

**Ví dụ:**
```go
transformSprite{
    window: -100, -100, 100, 100;
    xshear: 0.1;
    projection: "perspective";
    focallength: 1.0;
}
```
