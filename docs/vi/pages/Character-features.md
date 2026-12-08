> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Character-features.md).

Các tệp định nghĩa nhân vật hỗ trợ những tính năng bổ sung dưới đây.

# <a name="air">Hoạt ảnh</a>

Tệp hoạt ảnh của nhân vật, được khai báo bằng `anim` trong tệp DEF, hỗ trợ các tính năng sau.

## <a name="air_copyaction">Copy Action</a>

Dùng `Copy Action` để tái sử dụng một hoạt ảnh, thay vì chép thủ công nội dung giữa hai mục `[Begin Action]`.

Ví dụ
```ini
; Use Walk Forward animation for running
[Begin Action 100]
Copy Action 20
```

## <a name="air_transparency">Độ trong suốt</a>

### <a name="air_transparency_sub">Sub</a>

Chế độ trong suốt trừ màu `S` hỗ trợ các tham số alpha, bao gồm nội suy.

Ví dụ
```ini
[Begin Action 140]
140,0, 0,0, 59, , SS0D256
Interpolate Blend
140,0, 0,0, 1, , SS256D0
```

### <a name="air_transparency_subadd">SubAdd</a>

Có thể dùng chế độ hòa trộn `subAdd` trong hoạt ảnh.

Ví dụ
```ini
[Begin Action 150]
150,0, 0,0, 60, , SA
150,0, 0,0, 59, , SAS256D256
Interpolate Blend
150,0, 0,0, 1, , SAS0D0
```

<a name="commands"></a>
# <a name="cmd">Lệnh điều khiển</a>

Bộ phân tích lệnh của Ikemen GO khắc phục một số vấn đề lâu đời của M.U.G.E.N, gồm cách giữ hướng để tích lệnh và độ trễ input ổn định hơn.
Cú pháp lệnh cũng hỗ trợ các tổ hợp như `~x+~y`, kích hoạt khi nhả hai nút cùng lúc.
Tệp lệnh, được khai báo bằng `cmd` trong tệp DEF của nhân vật, hỗ trợ thêm các tính năng sau.

## <a name="cmd_defaultparameters">Tham số mặc định</a>

Khai báo giá trị mặc định của các tham số lệnh trong nhóm `[Defaults]`, theo cách tương tự `command.time` và `command.buffer.time`.

* `command.autogreater` đặt giá trị mặc định cho `autogreater`. Mặc định là `1`.
* `command.steptime` đặt giá trị mặc định cho `steptime`. Mặc định là `-1` khi bỏ qua.
* `command.buffer.hitpause` đặt giá trị mặc định cho `buffer.hitpause`. Mặc định là `1` khi bỏ qua.
* `command.buffer.pauseend` đặt giá trị mặc định cho `buffer.pauseend`. Mặc định là `1` khi bỏ qua.
* `command.buffer.shared` đặt giá trị mặc định cho `buffer.shared`. Mặc định là `1` khi bỏ qua.

## <a name="cmd_parameters">Tham số</a>

<a name="autogreater-bool"></a>
### <a name="cmd_parameters_autogreater">autogreater (bool)</a>

Tương tự M.U.G.E.N, Ikemen GO mở rộng hai hướng liên tiếp giống nhau thành chuỗi input có `>`. Ví dụ, `F, F` tự mở rộng thành `F, >~F, >F`.
Đặt `autogreater` bằng `0` để tắt hành vi này. Tham số mặc định lấy từ `command.autogreater`.

<a name="bufferhitpause-bool"></a>
### <a name="cmd_parameters_buffer_hitpause">buffer.hitpause (bool)</a>

Với `buffer.hitpause` b?ng `0`, lệnh sẽ không được giữ trong bộ đệm trong thời gian dừng do va chạm (hitpause).
Giá trị mặc định lấy từ `command.buffer.hitpause`.

Tham số này thay thế hằng số nhân vật `Input.PauseOnHitPause`.

<a name="bufferpauseend-bool"></a>
### <a name="cmd_parameters_buffer_pauseend">buffer.pauseend (bool)</a>

Với `buffer.pauseend` b?ng `0`, lệnh sẽ không được giữ trong bộ đệm trong khoảng `endcmdbuftime` của `Pause` và `SuperPause`.
Giá trị mặc định lấy từ `command.buffer.pauseend`.

<a name="buffershared-bool"></a>
### <a name="cmd_parameters_buffer_shared">buffer.shared (bool)</a>

Với `buffer.shared` b?ng `0`, việc hoàn thành một lệnh cùng tên sẽ không đặt lại lệnh này.
Giá trị mặc định lấy từ `command.buffer.shared`.

<a name="steptime-int"></a>
### <a name="cmd_parameters_steptime">steptime (int)</a>

Quy định số frame một bước vẫn có hiệu lực sau khi hoàn tất, tức khoảng thời gian để người chơi nhập bước tiếp theo trong chuỗi lệnh.
Đặt `steptime` bằng `-1` để dùng chung giá trị `time` của lệnh.
Giá trị mặc định lấy từ `command.steptime`.

Ví dụ:
```ini
[Command]
name = "Super Attack"
command = ~D, DF, F, D, DF, F, y
time = 60     ; 60 frames to complete entire motion no matter what
steptime = 10 ; 10 frames to enter next input in the sequence
```

## <a name="cmd_symbols">Ký hiệu</a>

Kế hoạch định nghĩa lệnh linh hoạt hơn trong Ikemen GO. Mỗi bước lệnh bây giờ có thể chấp nhận nhiều biểu tượng chính xác, cũng như các biểu tượng riêng lẻ cho mỗi khóa trong cùng một bước.

Một vài ví dụ:
`/a + /b`Giữ: `a` và giữ `b`
`~/c`Không giữ: `c`
`/60x + ~30y`: Thanh phạt `x` 60 khung hình mà không thả và thả `y` sau khi thanh toán 30 khung hình

### <a name="cmd_symbols_or">|</a>

Biểu tượng `|` làm cho một bước chỉ huy sử dụng logic OR tương tự như `+` sử dụng logic AND.

Ví dụ: `x | y | z` có nghĩa là "bấm x hoặc y hoặc z".

Lưu ý: `|` và `+` không thể được sử dụng trong cùng một bước lệnh.

### <a name="cmd_symbols_star">*</a> (nightly build only)

Biểu tượng `*` chấp nhận bất kỳ đầu vào hướng nào bao gồm hướng chính được chỉ định. Ví dụ, `*F` cho phép `F`, `DF` hoặc `UF`.
Nó tương tự như biểu tượng `$`, ngoại trừ nó sử dụng bộ đệm đầu vào hướng chính trực tiếp. Ví dụ, nhập `DB, D, DF` chỉ đăng ký là `*D` một lần, nhưng đăng ký là `$D` ba lần.

Ví dụ
```ini
[Command]
name = "high_jump"
command = *D, U
time = 15
```

### <a name="cmd_symbols_slash">/</a>

Biểu tượng `/` bây giờ cũng cho phép xác định thời gian sạc.

Ví dụ:
Nếu bạn buộc tội `B` vì 30 khung hình, `~30B` là đúng khi bạn phát hành nó, trong khi `/30B` là đúng miễn là bạn giữ nó.

<a name="l-and-r-directions"></a>
### <a name="cmd_symbols_lr">Hướng L và R</a>

Ngoài B và F, các nhân vật bây giờ có thể sử dụng L (dưới) và R (đúng) hướng tuyệt đối khi xác định lệnh.

Ví dụ:
```ini
[Command]
name = "QCR_x"
command = ~D, DR, R, x
```

<a name="n-direction"></a>
### <a name="cmd_symbols_n">N hướng</a>

Các ký tự bây giờ cũng có thể sử dụng hướng N (đặc tính) khi xác định lệnh.

Ví dụ:
```ini
[Command]
name = "Test"
command = ~60N, F+a; press forward plus A after not pressing any direction for 60 frames
```

Lưu ý: Đối với các mục đích tương thích ngược và vì nó sẽ thiếu bất kỳ ý nghĩa nào, `$N` là "bất cứ báo chí hoặc phát hành bất kỳ khóa nào".

# <a name="cns">Constants</a>

Tệp Constants của nhân vật (được gọi là `cns` trong tệp DEF của nhân vật) có các tính năng mới sau đây.

## <a name="cns_constants">[Constants]</a>

Định nghĩa một nhóm `[Constants]` trong tệp `cns` của nhân vật cho phép bạn đặt một số lượng không giới hạn của các định kỳ kiểu float tùy chỉnh của riêng bạn [Const](Triggers-(changed).md#changed_const) trigger giống như bất kỳ vĩnh viễn nào khác.
Các liên tục của một ký tự sẽ ghi lại các liên tục mặc định được gán thông qua tệp `data/common.const`.
Các tên liên tục không nên chứa khoảng trống hoặc vòng đệm.

**Lưu ý:**
Tệp `data/common.const` sử dụng các định vị này để thay đổi hành vi mã cứng cụ thể của engine.

**Chỉ có trong bản nightly:**
Trong việc xây dựng ban đêm, các định vị tùy chỉnh được tự động gõ. Chúng có thể mang theo ints, floats hoặc dây.

```ini
[Constants]
age = 20
height = 1.75
nationality = "japan"; nightly build only
```

## <a name="cns_data">[Data]</a>

Nhóm các định vị [Dữ liệu] chấp nhận các định vị mới sau đây.

### <a name="cns_data_dizzypoints">dizzypoints</a>

Số lượng của [Chị bị chóng mặt](Miscellaneous-info.md#dizzy) Điểm bắt đầu với (đặc định giống như `life`)

### <a name="cns_data_guardpoints">guardpoints</a>

Số lượng của [Bảo vệ](Miscellaneous-info.md#guardbreak) Điểm bắt đầu với (đặc định giống như `life`)

### <a name="cns_data_guardsoundchannel">guardsound.channel</a>

Tiêu chuẩn kênh cho âm thanh bảo vệ, mặc định là `-1`, nghĩa là âm thanh sẽ được phát trên bất kỳ kênh nào.

### <a name="cns_data_hitsoundchannel">hitsound.channel</a>

Tiêu chuẩn kênh cho hitsounds, mặc định là `-1`, nghĩa là âm thanh sẽ được phát trên bất kỳ kênh miễn phí nào.

## <a name="cns_size">[Size]</a>

Nhóm các định vị [Size] chấp nhận các định vị mới sau đây.

### <a name="cns_size_air_sizebox">air.sizebox</a>

Định nghĩa chiều rộng và chiều cao của nhân vật khi nhảy `stand.sizebox`.

**Chỉ có trong bản nightly:**
Nếu bỏ qua, nó sử dụng chiều rộng cũ của `air.back` và `air.front` và chiều cao của `stand.sizebox`, tăng 25%.

### <a name="cns_size_attack_dist_width">attack.dist.width</a>

Đặt khoảng cách tấn công mặc định mà có thể trigger vệ binh gần gũi của kẻ thù trong trục x. `front` và `back`.
Khoảng cách phía sau cho phép một người chơi tấn công từ phía sau kẻ thù và vẫn giữ trigger gần gũi.

### <a name="cns_size_attack_dist_height">attack.dist.height</a>

Đặt khoảng cách tấn công mặc định mà có thể trigger vệ binh gần gũi của kẻ thù trong trục y. `top` và `bottom`.

### <a name="cns_size_attack_dist_depth">attack.dist.depth</a>

Đặt khoảng cách tấn công mặc định mà có thể trigger vệ binh gần gũi của kẻ thù trong trục z. `top` và `bottom`.

### <a name="cns_size_crouch_sizebox">crouch.sizebox</a>

Định nghĩa chiều rộng và chiều cao của nhân vật trong khi cúi mình `stand.sizebox`.

**Chỉ có trong bản nightly:**
Nếu bỏ qua, nó là `stand.sizebox` với 75% chiều cao của nó.

### <a name="cns_size_down_sizebox">down.sizebox</a>

Định nghĩa chiều rộng và chiều cao của nhân vật khi nằm xuống `stand.sizebox`.

**Chỉ có trong bản nightly:**
Nếu bỏ qua, nó là `stand.sizebox` với 50% chiều cao của nó.

### <a name="cns_size_proj_attack_dist_width">proj.attack.dist.width</a>

Thiết lập khoảng cách dự án mặc định mà có thể trigger vệ binh gần gũi của kẻ thù trong trục x. `front` và `back`.
Khoảng cách phía sau cho phép tên lửa của một người chơi ở phía sau kẻ thù và vẫn cho phép họ bước vào bảo vệ gần.

### <a name="cns_size_proj_attack_dist_height">proj.attack.dist.height</a>

Thiết lập khoảng cách dự án mặc định mà có thể trigger vệ binh gần gũi của kẻ thù trong trục y. `top`và `bottom`.

### <a name="cns_size_proj_attack_dist_depth">proj.attack.dist.depth</a>

Thiết lập khoảng cách dự án mặc định mà có thể trigger vệ binh gần gũi của kẻ thù trong trục z. `top`và `bottom`.

### <a name="cns_size_pushfactor">pushfactor</a>

Các giá trị thấp hơn sẽ khiến người chơi đẩy "từ" nhau dần dần hơn `1.0`.

### <a name="cns_size_stand_sizebox">stand.sizebox</a>

Định nghĩa chiều rộng và chiều cao của nhân vật khi đứng. Sử dụng định dạng hình chữ nhật tương tự như Clsn hộp. bỏ qua các định dạng kích thước cũ như `ground.front` hoặc `height`.

Phương thức:
> stand.sizebox = *back_width*, *top_height*, *front_width*, *bottom_height*

Ví dụ
```ini
stand.sizebox = -15, -60, 16, 0
```

<a name="weight"></a>
### <a name="cns_size_weight">weight</a>

Các nhân vật có thể đẩy nhau bao nhiêu. Nếu hai người chơi đẩy nhau với cùng một tốc độ, người chơi có các trọng lượng cao nhất liên tục sẽ giành chiến thắng cuộc đấu tương xứng `100`.

### <a name="cns_size_depth">depth</a>

Định nghĩa chiều rộng người chơi trong trục Z. chấp nhận hai giá trị, cho kích thước `top` và `bottom` tương ứng.
Hằng số này được đặt tên là `z.width` trong phiên bản beta Mugen đầu tiên. Ikemen GO giới thiệu lại chức năng trục Z, vì vậy hằng số này được đưa trở lại.
Giống như `ground.front` và `ground.back` trong trục X.

### <a name="cns_size_attackdepth">attack.depth</a>

Độ rộng Z mặc định cho mỗi cuộc tấn công `attack.depth` khi một nhân vật sử dụng một `Hitdef`. chấp nhận hai giá trị: `top`và `bottom`.
Hằng số này được đặt tên là `attack.width` trong phiên bản beta Mugen đầu tiên. Ikemen GO giới thiệu lại chức năng trục Z, vì vậy hằng số này được đưa trở lại.

## <a name="cns_velocity">[Velocity]</a>

Nhóm các định vị [Velocity] chấp nhận các định vị mới sau đây.

### <a name="cns_velocity_airgethitkoadd">air.gethit.ko.add</a>

Tốc độ tăng thêm cho a KO'd ký tự trong không khí (x, y, z) `-2, -2, 0` cho 240p chars (tự động quy mô dựa trên localcoord, nếu bỏ qua).

### <a name="cns_velocity_airgethitkoymin">air.gethit.ko.ymin</a>

Tốc độ y tối thiểu cho một không rơi KOChữ d trong không khí `3` cho 240p chars (tự động quy mô dựa trên localcoord, nếu bỏ qua).

### <a name="cns_velocity_groundgethitkoxmul">ground.gethit.ko.xmul</a>

Tần số cho tốc độ x của a KOChữ d trên mặt đất `0.66` cho 240p chars.

### <a name="cns_velocity_groundgethitkoadd">ground.gethit.ko.add</a>

Tốc độ tăng thêm cho a KO'd ký tự trên mặt đất (x, y, z) `-2.5, -2, 0` cho 240p chars (tự động quy mô dựa trên localcoord, nếu bỏ qua).

### <a name="cns_velocity_groundgethitkoymin">ground.gethit.ko.ymin</a>

Tốc độ y tối thiểu cho một không rơi KOChữ d trên mặt đất `-6` cho 240p chars (tự động quy mô dựa trên localcoord, nếu bỏ qua).

# <a name="def">Character Definition</a>

Tệp định của nhân vật (tệp `DEF` chính nó) hỗ trợ các tính năng mới sau đây.

## <a name="def_files">[Files]</a>

Tất cả các tham số trong phần [File] của tệp định định ký tự bây giờ là tùy chọn. Cập nhật này đặc biệt hữu ích cho AttachedChars không có ý định sử dụng sprites, âm thanh hoặc lệnh, nhưng chỉ mã trạng thái ký tự. Trong những trường hợp như vậy, họ có thể đơn giản tuyên bố st tệp và tiến hành phù hợp mà không cần thêm các tham số.

### <a name="def_files_font">Font</a>

Tối đa 10 phông chữ có thể được chỉ định theo cùng một cách như trong các tệp định định nghĩa engine (*fight.def* và *system.def*) [Văn bản](State-controllers-(new).md#new_textrender) font được tìm kiếm theo thứ tự sau: thư mục file DEF của nhân vật, thư mục chủ đề, thư mục chương trình mugen, *data/*, và *font/* [Thêm Char](Stage-features.md#new_info_attachedchar) không được hỗ trợ.

```ini
font0 = font/jg.fnt
font1 = font/num1.fnt
font2 = mssansserif-tt36.def
font2.height = 36
```
### <a name="def_files_fx">FX</a>

Có thể tải [CommonFX](Miscellaneous-info.md#common) các tệp trực tiếp từ tệp .def của một nhân vật. Điều này hữu ích cho FightFX cụ thể của nhân vật mà bạn không muốn tải toàn cầu.
Trong tệp .def của nhân vật, dưới phần [Tệp], thêm phím fx. Bạn có thể chỉ định một hoặc nhiều tệp .def, tách bằng dấu ngoặc.

```ini
[Files]
fx = kfm_effects.def, data/fx/kfm_gofx.def
```
Engine sẽ tải kfm_effects.def và kfm_gofx.def khi nhân vật này được tải cho một trận đấu. Các tài sản liên quan sẽ tự động được giải phóng từ bộ nhớ khi chúng không còn được sử dụng nữa.

### <a name="def_files_movelist">Movelist</a>

Danh sách lệnh menu Pause có thể hiển thị dữ liệu được gán trong tệp DEF của nhân vật, dưới phần `[Files]`.

```ini
[Files]
movelist = movelist.dat
```

Các động viên chuyển động bổ sung có thể được gán với các tham số số. `movelist` và `movelist0` cả hai đều đề cập đến chỉ số 0. Nếu cả hai được xác định, `movelist` là ưu tiên.

```ini
[Files]
movelist = normal.dat
movelist1 = evil.dat
movelist2 = poweredup.dat
```

Các động viên hoạt động có thể được thay đổi trong một trận đấu với [Thay đổiMovelist](State-controllers-(new).md#new_changemovelist) Chỉ số di động được chọn vẫn tồn tại giữa các vòng và thiết lập lại khi nhân vật được tải hoặc sử dụng lại cho một trận đấu mới.

## <a name="def_info">[Info]</a>

Phần thông tin chấp nhận các tham số mới sau đây.

<a name="ikemenversion"></a>
### <a name="def_info_ikemenversion">IkemenVersion</a>

Tương tự như `mugenversion`, `ikemenversion` xác định phiên bản của Ikemen GO một trong những mục đích của nó là duy trì tương thích ngược với nội dung cũ, vì vậy, nói chung, nội dung không có tham số này sẽ hoạt động như nó đã làm trong Mugen Ikemen GOTuy nhiên, người ta nên sử dụng nó `0.0`.

Hành vi của một số kích hoạt và điều khiển trạng thái sẽ thay đổi khi tham số này được định nghĩa. Hãy xem các phần tương ứng của wiki này để xem những gì thay đổi khi `ikemenversion` được sử dụng.

### <a name="def_info_lifebarname">LifebarName</a>

Tên của nhân vật sẽ được hiển thị trên lifebar có thể được chỉ định. Nếu không có tên được chỉ định, tên mặc định "DisplayName" sẽ được sử dụng.

### <a name="def_info_portraitscale">PortraitScale</a>

Thiết lập quy mô vẽ chân dung (một ý tưởng giống như quy mô lifebar `[FightFx]`), vượt qua quy mô tự động xuất phát từ `localcoord` của nhân vật. Nếu không được thiết lập, một nhân vật độ phân giải cao hơn (`localcoord`) cần một bức chân dung lớn hơn tương đối, hoặc bạn có thể chỉ định `portraitscale` để bù đắp.

Để phù hợp với yếu tố quy mô, sử dụng: **`portraitscale = localcoordX / 320`**

Ví dụ: một nhân vật 720p (`localcoord = 1280,720`) sử dụng chân dung 120×240 cần quy mô sau đây để hiển thị ở cùng kích thước rõ ràng như trên một nhân vật 240p:
```ini
portraitscale = 4
```

### <a name="def_info_Fightfx.Prefix">Fightfx.Prefix</a>
Có thể bỏ qua fightfx mặc định (người thường được sử dụng với tiền tố F trong SCTRL như Explod hoặc PlaySnd) cho một ký tự cụ thể.
Trong tệp .def của nhân vật, dưới phần [Info], thêm phím fightfx.prefix. Giá trị phải là tiền tố của một [CommonFX](Miscellaneous-info.md#common) đã được tải lên toàn cầu (trong config.ini) hoặc thông qua định nghĩa fx của nhân vật.

```ini
[Info]
fightfx.prefix = KFMGO ; This character will now use 'KFMGO' as its default fightfx.

[Files]
; Make sure the corresponding CommonFX is loaded.
fx = data/fx/kfm_gofx.def
```
Ví dụ tập tin CommonFx .def:
```ini
[Info]
prefix = KFMGO
fx.scale = 1
localcoord = 320, 240

[Files]
sff = kfm_gofx.sff
air = kfm_gofx.air
snd = kfm_gofx.snd
```
Khi bạn sử dụng anim = F10 trong trạng thái của nhân vật này, công cụ sẽ tìm kiếm hoạt hình từ CommonFX với tiền tố KFMGO thay vì mặc định từ fight.def.
Điều này cho phép cung cấp cho các nhân vật của họ những tia lửa hit độc đáo, hiệu ứng bảo vệ và hình ảnh phổ biến khác mà không thay đổi các tập tin toàn cầu.

## <a name="def_map">[Map]</a>

Sự thay đổi này cho phép liên kết một chuỗi và giá trị float cho mỗi ký tự. Điều này có thể được sử dụng như một biến, như một thẻ, hoặc như một cờ cho một kỹ thuật cụ thể. Ví dụ, một bản đồ có thể được thiết lập bằng cách thêm mô tả sau đây vào tệp def ký tự:

```ini
[Map]
Ryu = 1
Streetfighter = 1
man = 1
birthyear = 1964
Japan = 1
Ansatsuken = 1
```

Bản đồ này có thể được nhận ra bởi một [Bản đồ](Triggers-(new).md#new_map) trigger và giá trị của nó có thể được sửa đổi hoặc đặt bởi [MapSet](State-controllers-(new).md#new_mapset) và [Thêm Map](State-controllers-(new).md#new_mapadd) lưu ý rằng không gian không thể được sử dụng trong tên bản đồ.

## <a name="def_music">[Music]</a> (nightly build only)

Các nhân vật có thể thiết lập âm nhạc màn hình chiến thắng của riêng họ trong một `[Music]` nhóm trong tập tin def của họ. Nó sử dụng các tham số và mặc định tương tự như giai đoạn và engine `[Music]` nhóm, bao gồm các danh sách theo dõi ngẫu nhiên `victory` các dấu vết được sử dụng cho đến nay.

```ini
[Music]
victory.bgm = kfmvictory.ogg
```

Âm nhạc chiến thắng của nhân vật chiến thắng thay thế `victory.bgm` của chủ đề. Nó không chơi nếu âm nhạc chiến thắng từ sân đấu hoặc select.def đã chơi.

## <a name="def_shaders">[Shaders]</a>

Các shader tùy chỉnh có thể được tải thông qua nhân vật.
Định nghĩa tên shader và xác định con đường tập tin của shader để tải.

```ini
[Shaders]
kfm_zss_distortion = distortion.frag
kfm_zss_wobble = wobble.frag
kfm_zss_disintegrate = disintegrate.frag
```

Hiện tại, các shader tùy chỉnh được tải có sẵn để sử dụng bởi toàn bộ nhân vật, vì vậy cần phải chọn một tên không xung đột với nhân vật khác.
Đối với Vulkan, một tệp spv có cùng tên và phần mở rộng .spv được thêm vào là cần thiết.

Các shader tùy chỉnh có thể được thiết lập hoặc sửa đổi bằng cách sử dụng [ShaderSet](State-controllers-(new).md#new_shaderset), Explod, và Projectile kiểm soát trạng thái.
Các shader tùy chỉnh trên một nhân vật có thể được nhận ra bởi [Shader](Triggers-(new).md#new_shader) kích hoạt.

## <a name="cns_remappreset">[RemapPreset X]</a>

Ikemen GO cho phép bạn tái lập bản đồ của nhân vật của bạn sử dụng [Phép lại tinh thần](State-controllers-(new).md#new_remapsprite) bộ điều khiển trạng thái. Bạn có thể sử dụng các phần *[RemapPreset X]*, được tuyên bố trong CNS của nhân vật của bạn (được gọi là `cns` trong tệp DEF của nhân vật), cùng với các nhóm liên tục khác, để chuẩn bị nhiều bản đồ sprite trước và sử dụng tất cả cùng một lúc. Có thể có nhiều phần *[RemapPreset X]* trong tệp cns; `X` là tên của cài đặt sẵn.

```ini
[RemapPreset Claw]
5000,0 = 5000,100
5071,10 = 5071,110
5071,20 = 5071,120

[RemapPreset ClawAndMask]
5000,0 = 5000,200
5071,10 = 5071,210
5071,20 = 5071,220
```

# <a name="st">Character States</a>

Các tệp States của nhân vật (được gọi là `st` trong tệp DEF của nhân vật) có các tính năng mới sau đây.

## <a name="st_negative">Negative States</a>

Trong MUGEN, tuyên bố một StateDef âm trong một tệp ngăn cản việc làm như vậy trong các tệp khác. Đối với các ký tự với `ikemenversion`, hạn chế này được gỡ bỏ, cho phép một người xác định cùng một trạng thái tiêu cực trong nhiều tệp. Các bộ điều khiển trạng thái được xác định trong `StateDef` hiện tại sẽ được thêm vào `StateDef` được xác định trước đó.

Lưu ý: Các tệp ZSS và các tệp được xác định dưới [Các quốc gia chung](Miscellaneous-info.md#common_states) không cần một phiên bản Ikemen được tuyên bố hoạt động như thế này.

<a name="statedef-constant"></a>
## <a name="st_statedef_constant">StatedefConstant</a>

Các tiêu đề `Statedef` bây giờ cũng có thể phân tích các định vị bằng cách sử dụng `Const` trigger. Điều này cho phép dễ dàng thay đổi số trạng thái nhân vật để tránh xung đột giữa các nhân vật và hệ thống chơi game.
Các biến liên tục mới có thể được sử dụng để làm cho mã của bạn dễ đọc hơn bằng cách thay thế các số gây nhầm lẫn (như trợ lý ID, trạng thái vv) với Const trigger.

```ini
[Constants]
TagInState = 5600

[StateDef const(TagInState)]
type = S
```

## <a name="st_variables">Variables </a>

Giới hạn Mugen là 60 `var`, 40 `fvar`, 5 `sysvar` và 5 `sysfvar` chỉ số này giờ đây sẽ chấp nhận bất kỳ điều gì tích cực `int32` số.
Vì lý do hiệu suất, `VarRangeSet` đã được giới hạn trong việc đặt 2500 biến mỗi lần sử dụng.

```ini
trigger1 = var(12345) > 0
```
