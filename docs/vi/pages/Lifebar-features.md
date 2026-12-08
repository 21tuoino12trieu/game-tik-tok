> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Lifebar-features.md).

Trong tài liệu này, “Lifebar” và “Fight Screen” đều chỉ giao diện hiển thị trong trận.

<a name="changes-to-existing-sections"></a>
# <a name="existing">Thay đổi các phần hiện có</a>

<a name="all-sections"></a>
## <a name="existing_all">*(tất cả các mục)*</a>

`layerno` là một yếu tố cho phép bạn đặt lớp mà các yếu tố hiển thị sẽ được vẽ trên. Lớp 0 là phía trước nền, nhưng phía sau người chơi. Lớp 1 là phía trước người chơi, nhưng phía sau tiền cảnh. Lớp 2 là phía trước tiền cảnh.

Ikemen GO cũng hỗ trợ một lớp bổ sung, -1, hoạt động tương tự như lớp 0, nhưng được render trước đó. Với việc sử dụng đúng lớp này, bạn có thể thay đổi thứ tự rendering của các nhóm và yếu tố lifebar khác nhau (ví dụ, rendering khuôn mặt dưới thước đo sự sống), mà không ảnh hưởng đến cách lifebar được vẽ liên quan đến người chơi.

### <a name="existing_all_palfx">PalFX</a>

Tương tự [state controller PalFX](https://potsmugen.github.io/ikemen-merged-docs/sctrl#palfx), các phần tử lifebar `anim` và `spr` có thể có hiệu ứng tạm thời hoặc vĩnh viễn được áp dụng cho các bảng màu của họ thông qua các loại yếu tố `palfx`:
* `palfx.time`: *duration*: chỉ định số ticks mà các hiệu ứng palette nên kéo dài (tầm: -1 - vô hạn)
* `palfx.add`: *add_r*, *add_g*, *add_b*: xem dưới đây
* `palfx.mul`: *mul_r*, *mul_g*, *mul_b*: mỗi thành phần bổ sung được thêm vào thành phần thích hợp của bảng màu, và kết quả được nhân bằng thành phần mul thích hợp chia bằng 256 (tầm: không thay đổi, i.e. add = 0,0,0 và mul = 256,256,256)
* `palfx.sinadd`: *ampl_r*, *ampl_g*, *ampl_b*, *period*: tạo ra một hiệu ứng bổ sung của palette sóng sin (thời gian xác định thời gian sóng sin trong game ticks, và các tham số cường độ kiểm soát cường độ sóng sin cho các thành phần tương ứng)
* `palfx.sinmul`: *ampl_r*, *ampl_g*, *ampl_b*, *period*: Tương tự như tham số "sinadd" nhưng thay vào đó nó tạo ra hiệu ứng liên quan đến tham số "mul".
* `palfx.sincolor`: *ampl*, *period*: Tương tự như tham số "sinadd" nhưng thay vào đó nó tạo ra hiệu ứng liên quan đến tham số "màu".
* `palfx.invertall`: nếu không bằng 0, thì màu sắc trong bảng sẽ được đảo ngược (được áp dụng trước các hiệu ứng của thêm và mul), tạo ra một hiệu ứng "film negative" (tầm: 0)
* `palfx.color`: điều này ảnh hưởng đến mức độ màu của bảng màu (được áp dụng trước khi invertall, add và mul) - nếu giá trị là 0, bảng màu chuyển sang thang xám; nếu giá trị là 256, không có sự thay đổi trong bảng màu; các giá trị giữa sẽ có hiệu ứng trung gian (tầm: 256, phạm vi 0 đến 256)

Trong lifebar, dùng PalFX để đổi bảng màu mà vẫn dùng lại cùng một sprite.

*Ví dụ:*

```ini
p1.front90.palfx.mul = 250,224,120
```

<a name="palfx-for-texts"></a>
### <a name="existing_all_palfx_text">PalFX cho tin nhắn </a>

Bắt đầu từ 1.0 RC1, các yếu tố văn bản sử dụng phông chữ sprite (sff hoặc fnt) cũng hỗ trợ PalFX

*Ví dụ:*

```ini
round.default.palfx.mul = 256, 64, 64
```

<a name="prefix-operators"></a>
### <a name="existing_all_prefix_opperators">Prefix Operator</a>

Các tham số bắt đầu với "pX" hoặc "teamX" bây giờ có thể sử dụng các nhà khai thác `*` và `|`, cho phép cùng một tham số được sử dụng bởi nhiều người chơi.
Các `*` (hoặc bất kỳ) nhà điều hành sẽ áp dụng các tham số cho tất cả players/teams, trong khi `|` (hoặc) nhà điều hành sẽ làm điều đó chỉ cho những người được chỉ định.

*Ví dụ:*

```
;p1.bg0.anim = 10
;p3.bg0.anim = 10
;p5.bg0.anim = 10
;p7.bg0.anim = 10
p1|p3|p5|p7.bg0.anim = 10

;team1.text.layerno = 2
;team2.text.layerno = 2
team*.text.layerno = 2
```

<a name="text-angle"></a>
### <a name="existing_all_text_angle">Text góc</a>

Các yếu tố văn bản bây giờ cũng hỗ trợ các tham số góc.

*Ví dụ:*

```ini
p1.name.angle = 30
```

### <a name="existing_all_top">Top layer</a>

Tất cả các phần có quyền truy cập vào trình chiếu các yếu tố nền (`bg`, `bg0` vv) cũng hỗ trợ một lớp bổ sung, được gọi là `top`, được trình chiếu trên các yếu tố khác từ cùng một lớp.

<a name="window-setting"></a>
### <a name="existing_all_window"> thiết lập cửa sổ</a>

Các thiết lập bố cục bổ sung có thể được sử dụng với các loại phần tử hiển thị như spr, anim và văn bản. Cài đặt `window` chỉ định một hộp hình chữ nhật với (x1, y1) và (x2, y2) ở các góc đối diện, với góc bên trên bên trái của màn hình là (0, 0). Chỉ có phần của kiểu phần tử hiển thị nằm trong hộp này ("cửa sổ") sẽ được vẽ. Nếu bạn không cần hiệu ứng cửa sổ, bạn có thể bỏ qua dòng này.

### <a name="xshear">xshear</a>

Cài đặt số lượng cắt ngang để áp dụng cho phần tử, các phần tử văn bản sử dụng phông chữ sprite (sff hoặc fnt) cũng hỗ trợ xshear.

```ini
p1.front.xshear = -.4
```

## <a name="existing_combo">[Combo]</a>

<a name="autoalign"></a>
### <a name="combo_autoalign">Autoalign</a>
* `teamX.autoalign`: Khi được đặt lên 0, nó vô hiệu hóa điều chỉnh khoảng cách tự động

<a name="damage-and-percentage-value"></a>
### <a name="existing_combo_value">Damage và giá trị phần trăm</a>

`teamX.text.text` có thể hiển thị các dữ liệu sau:
* `%i`: con số combo (đã tồn tại trong MUGEN)
* `%d`: thiệt hại kết hợp (tín tích hoàn toàn trả lại tổng thiệt hại kết hợp cho đến điểm này)
* `%p`: tỷ lệ thiệt hại kết hợp so với tuổi thọ tối đa

Giá trị phần trăm combo có thể được định dạng bằng cách sử dụng các tham số mới sau:
* `format.decimal.places`: bao nhiêu điểm thập phân cần phải tròn thiệt hại phần trăm đến (0 nghĩa là không có điểm thập phân sẽ được hiển thị)
* `format.decimal.separator`: biểu tượng nào nên được sử dụng để tách các điểm thập phân của giá trị

### <a name="existing_combo_shake_counter">Counter.shake</a>

Hiệu ứng rung động của số đếm combo bây giờ có thể cấu hình. Các tham số tương tự như bộ điều khiển trạng thái `EnvShake`.

* `counter.shake.time`: Tổng thời gian của vụ chích.
* `counter.shake.freq`: tần số dao động (độ trên mỗi frame)
* `counter.shake.phase`: giai đoạn ban đầu bù đắp (độ).
* `counter.shake.ampl`: độ dồn của vị trí bù đắp rung động.
* `counter.shake.scale`: độ dốc độ của động đất quy mô `scale` và `1/scale`.
* `counter.shake.dir`: góc ban đầu của cúi động trục xuất (độ).
* `counter.shake.diradd`: số tiền được thêm vào `dir` mỗi khung (đường).
* `counter.shake.decay`: biểu tượng phân rã: `1` = tuyến tính, `0` = liên tục, `>1` = giảm nhanh hơn, `<1` = giảm chậm hơn.

Lưu ý: Các tham số cũ hơn `counter.shake`, `counter.time` và `counter.mult` đã bị lỗi thời nhưng vẫn được hỗ trợ.

Ví dụ:
```ini
[Combo]
team*.counter.shake.time = 10
team*.counter.shake.freq = 90
team*.counter.shake.ampl = 2
team*.counter.shake.scale = 1.5
team*.counter.shake.decay = 2
```

### <a name="existing_combo_shake_text">Text.shake</a>

Nhóm văn bản hiển thị combo cũng hỗ trợ cùng các tham số như `counter.shake`.

Ví dụ:
```ini
[Combo]
team*.text.shake.time = 8
team*.text.shake.freq = 120
team*.text.shake.ampl = 3
team*.text.shake.dir = 90
team*.text.shake.diradd = 15
team*.text.shake.decay = 1.5
```

### <a name="existing_combo_speed">Unhardcoded show/hide Speed</a>

* `teamX.showspeed`: văn bản hiển thị tốc độ (1 = tức thời; mặc định = 8)
* `teamX.hidespeed`: tốc độ ẩn văn bản (tỷ lệ lớn hơn, tốc độ nhanh hơn; mặc định = 4)

<a name="multiple-fonts"></a>
### <a name="existing_combo_fonts"> Nhiều phông chữ</a>

Các yếu tố *counter.font* và *text.font* có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`counter<hits_count>.font`
`text<hits_count>.font`

font được gán như thế này thay thế yếu tố mặc định *counter.font* hoặc *text.font*, nếu số lượng hit cao hơn hoặc bằng với *\<hit_count\>*. Ví dụ *counter10.font* có nghĩa là yếu tố đếm sẽ sử dụng font này nếu số hit bằng hoặc lớn hơn 10 hits, nếu không yếu tố mặc định *counter.font* được sử dụng. Có thể có nhiều phân bổ font với giá trị bổ sung (không giới hạn cứng).

**Chỉ có trong bản nightly:**
*text* và *text\<hits_count\>* cũng chấp nhận `anim` và `spr`, vẽ thay vì văn bản, như trong Mugen.

<a name="face-all-variants"></a>
## <a name="existing_face"> [Face] *(tất cả các biến thể) *</a>

<a name="darken-share"></a>
### <a name="existing_face_darkenshare"> Darken chia sẻ</a>

`pX.face.darkenshare`: đặt lên 1 để làm cho bức chân dung tối hoặc không giống như nhân vật trong hiệu ứng của siêu nghỉ `darken` tham số. Nếu 0, bức chân dung sẽ luôn tối.

<a name="ko-overlay"></a>
### <a name="existing_face_ko">KO đặt </a>

`pX.ko`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)

Nó hoạt động giống như chế độ quay pX.teammate.ko, với một lớp phủ được hiển thị trên đỉnh thành viên đảng bị đánh bại.

### <a name="existing_face_leaderontop">leaderOnTop</a>

Việc cho phép tham số này đảo ngược thứ tự vẽ của các thành viên trong đội, do đó kéo người chơi 1 và 2 lên trên đối tác của họ.

<a name="palette-share"></a>
### <a name="existing_face_palshare">Cổ phần bảng màu</a>

`pX.face.palshare`: được thiết lập lên 0 để vô hiệu hóa chia sẻ bảng chân dung khuôn mặt với các nhân vật sprite (tầm: 1, WinMugen và MUGEN 1.0 hành vi)

### <a name="existing_face_palfxshare">PalFX share</a>

`pX.face.palfxshare`: được thiết lập lên 1 để cho phép PalFX ảnh hưởng đến nhân vật cũng ảnh hưởng đến chân dung khuôn mặt (tầm: 0, Mugen 1.1 hành vi)

## <a name="existing_files">[Files]</a>

### <a name="existing_files_commonfx">CommonFx</a>

`fx1 / fx2 / fx3`: tuyên bố tập tin fx thông thường [CommonFX từ config.json](Miscellaneous-info.md#common_fx).

## <a name="existing_info">[Info]</a>

<a name="author"></a>
### <a name="existing_info_author">author</a>

Lifebars giờ đây chấp nhận một tham số tên tác giả như các nhân vật và giai đoạn. Nó cho phép các nhân vật để xác định họ với `FightScreenVar` trigger.

<a name="doubleres"></a>
### <a name="existing_info_doubleres">doubleres</a>

Một số "D4" (bộ phân giải cao) cột sống được tạo ra cho phiên bản 2002 của MUGEN yêu cầu các thông số Doublees = 4 trong mugen.cfgMugen 1.0 thay thế chức năng Doubleres bằng không gian phối hợp lifebar hành vi (tất cả các phông chữ được quy mô xuống 50%).

<a name="ikemenversion"></a>
### <a name="existing_info_ikemenversion">ikemenversion</a>

Một tham số `ikemenversion` bây giờ có thể được thêm vào phần. Nó có thể ảnh hưởng đến hành vi của các tham số nhất định.
Hiện tại, xác định bất kỳ `ikemenversion` nào sẽ vô hiệu hóa sự chậm trễ cứng trên màn hình KO, Double KO và Time Over.

### <a name="existing_info_localcoord">localcoord</a>

`localcoord` đặt chiều rộng và chiều cao của không gian phối hợp địa phương, tương tự như screenpack's localcoord theo mặc định MUGEN, thợ cứu sống luôn sử dụng điều tương tự localcoord như các screenpack. Parameter này cho phép bạn thiết lập một không gian phối hợp cho lifebar là độc lập với screenpack.

<a name="mugenversion"></a>
### <a name="existing_info_mugenversion">mugenversion</a>

Để nói đầy đủ, một mục `mugenversion` cũng sẽ được phân tích.

<a name="name"></a>
### <a name="existing_info_name">name</a>

Lifebars giờ đây chấp nhận một tham số tên như các nhân vật và giai đoạn. Nó cho phép các nhân vật để xác định họ với `FightScreenVar` trigger.

<a name="lifebar-all-variants"></a>
## <a name="existing_lifebar"> [Lifebar] *(tất cả các biến thể) *</a>

<a name="front--mid-element-shifting"></a>
### <a name="existing_lifebar_shift">Front / yếu tố trung chuyển</a>

Các tham số được sử dụng để chuyển từ một sprite/animation (những yếu tố phía trước và giữa) sang một sprite/animation khác (những yếu tố chuyển đổi) tùy thuộc vào thời gian sống.

* `pX.shift`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `mid.shift`: được thiết lập lên 1 để các yếu tố chuyển đổi cũng ảnh hưởng đến yếu tố giữa (tầm: 0)

### <a name="existing_lifebar_leaderontop">leaderOnTop</a>

Việc cho phép tham số này đảo ngược thứ tự vẽ của các thành viên trong đội, do đó kéo người chơi 1 và 2 lên trên đối tác của họ.

<a name="lifebar-warning-range-and-element"></a>
### <a name="existing_lifebar_warn">Lifebar cảnh báo phạm vi và yếu tố</a>

Chỉ định phạm vi phần trăm cảnh báo và một yếu tố sẽ vẽ một sprite hoặc hoạt hình khi giá trị sống nằm trong phạm vi (*pX.warn.range* và *pX.warn*, tương ứng) hiển thị lớp cảnh báo sau khi các điểm cứu độ, điểm bảo vệ hoặc điểm gây tê trong `pX.warn.range`.

* `pX.warn.range`: cặp số nguyên được giải thích là tỷ lệ phần trăm của thanh, ví dụ `pX.warn.range = 20,1` sẽ trigger yếu tố `pX.warn` khi tỷ lệ phần trăm lifebar nằm giữa 20% và 1% (quá gần hết đối với lifebar).
* `pX.warn`: lớp sprite hoặc hoạt hình với tất cả các yếu tố tiêu chuẩn như *offset, laerno, đối mặt, vfacing,* và *spr* hoặc *anim*.

Ví dụ, để p1 hiển thị hoạt hình 6 khi thanh nằm giữa 20% và 1% (i.e. gần hết cho lifebar):

```ini
p1.warn.range = 20,1
p1.warn.anim = 6
p1.warn.offset = 0,0
p1.warn.layerno = 0
p1.warn.facing = 1
p1.warn.vfacing = 1
```

<a name="life-value"></a>
### <a name="existing_lifebar_value">Giá trị cuộc sống</a>

* `pX.value`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
* `pX.value.text`: yếu tố điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
`%d` = giá trị sống, `%p` = giá trị sống phần trăm

<a name="red-life-value"></a>
### <a name="existing_lifebar_red_value">Red Giá trị cuộc sống</a>

* `pX.red.value`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
* `pX.red.value.text`: yếu tố điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
`%d` = giá trị sống đỏ, `%p` = giá trị sống phần trăm

*red.value* element có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`red.value<redlife_value>`

các phông chữ được thêm như thế này thay thế yếu tố mặc định *red.value*, nếu giá trị sống đỏ cao hơn hoặc bằng với *\<redlife_value\>*. Ví dụ: *pX.red.value100.font* có nghĩa là màu đỏ sẽ sử dụng font được gán bởi yếu tố này nếu thời gian sống đỏ của người chơi đạt 100, nếu không, yếu tố mặc định *pX.red.value* được sử dụng. Có thể có nhiều nhiệm vụ fonts/texts với giá trị bổ sung (không giới hạn cứng).

<a name="multiple-bgx-elements-nightly-build-only"></a>
### <a name="existing_lifebar_bgX"> Nhiều yếu tố bgX</a> (nightly build only)

*bg0*, *bg1*, và *bg2* có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`bgX<life_percentage>`

spr / anim được thêm như thế này thay thế yếu tố mặc định *front*, nếu tỷ lệ sống cao hơn hoặc bằng với *\<life_percentage\>*. Ví dụ *pX.bg090.spr* có nghĩa là lifebar sẽ sử dụng sprite/animation được gán bởi yếu tố này nếu tỷ lệ sức khỏe của người chơi nằm giữa 90-100%, nếu không yếu tố mặc định *pX.bg0* được sử dụng. Có thể có nhiều nhiệm vụ spr/anim với giá trị bổ sung (không giới hạn cứng).

<a name="multiple-front-elements"></a>
### <a name="existing_lifebar_front"> Nhiều yếu tố phía trước</a>

Element *front* có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`front<life_percentage>`

spr / anim được thêm như thế này thay thế yếu tố mặc định *front*, nếu tỷ lệ sống cao hơn hoặc bằng với *\<life_percentage\>*. Ví dụ *pX.front90.spr* có nghĩa là lifebar sẽ sử dụng sprite/animation được gán bởi yếu tố này nếu tỷ lệ sức khỏe của người chơi nằm giữa 90-100%, nếu không yếu tố mặc định *pX.front* được sử dụng. Có thể có nhiều nhiệm vụ spr/anim với giá trị bổ sung (không giới hạn cứng).

<a name="multiple-value-elements"></a>
### <a name="existing_lifebar_valueX">Các yếu tố giá trị nhiều</a>

*value* element có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`value<life_percentage>`

font thêm như thế này thay thế yếu tố mặc định * value*, nếu tỷ lệ sống cao hơn hoặc bằng với *\<life_percentage\>*. Ví dụ *pX.value* có nghĩa là lifebar sẽ sử dụng font/text được gán bởi yếu tố này nếu tỷ lệ sức khỏe của người chơi nằm giữa 90-100%, nếu không yếu tố mặc định *pX.value* được sử dụng. Có thể có nhiều phần tử phân bổ có giá trị bổ sung (không giới hạn cứng).

### <a name="existing_lifebar_redlife">Red Life</a>

`pX.red`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)

Điều khiển hình ảnh thanh Red Life. Nếu được bật, thanh được hiển thị ở phía dưới (dưới các yếu tố `mid` và `front`)

*red* element có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`red<redlife_value>`

spr / anim được thêm như thế này thay thế yếu tố mặc định * đỏ *, nếu giá trị cuộc sống màu đỏ cao hơn hoặc bằng với *\<redlife_value\>*. Ví dụ *pX.red100.spr* có nghĩa là cuộc sống màu đỏ sẽ sử dụng sprite/animation được gán bởi yếu tố này nếu thời gian sống màu đỏ của người chơi đạt 100, nếu không thì yếu tố mặc định *pX.red* được sử dụng. Có thể có nhiều nhiệm vụ spr/anim với giá trị bổ sung (không giới hạn cứng).

<a name="unhardcoded-life-depleting-behavior"></a>
### <a name="existing_lifebar_depleting">Unhardcoded Cuộc sống làm suy giảm hành vi</a>

* `mid.freeze`: 0 vô hiệu hóa giữa phần tử chờ trong gethit/combo (tầm: 1)
* `mid.delay`: khung trước khi phần tử giữa bắt đầu giảm (đặc định: 30)
* `mid.mult`: mối quan hệ chuyển động giữa giá trị trung bình và tuổi thọ (đặc định: 1.0)
* `mid.steps`: bước giảm giá trị trung bình (đặc định: 8)
* `pX.scalefill`: cho phép các thanh để cạn kiệt bằng cách quy mô sprite chính nó thay vì cắt nó (đặc định: 0)
* `px.range.y`: xác định một phạm vi dọc cho thanh, cho phép nó cạn kiệt theo chiều dọc khi sử dụng thay vì range.x

<a name="name-all-variants"></a>
## <a name="existing_name"> (tên) - Tất cả các biến thể - </a>

### <a name="existing_name_leaderontop">leaderOnTop</a>

Việc cho phép tham số này đảo ngược thứ tự vẽ của các thành viên trong đội, do đó kéo người chơi 1 và 2 lên trên đối tác của họ.

<a name="powerbar-all-variants"></a>
## <a name="existing_powerbar"> [Powerbar] *(tất cả các biến thể) *</a>

### <a name="existing_powerbar_counter">Counter text</a>

Trong mugen `counter` yếu tố được sử dụng để in cấp độ powerbar hiện tại. Ikemen GO unhardcode chuỗi được sử dụng bởi yếu tố này.

`pX.counter.text`: yếu tố điều chỉnh chuỗi hiển thị, chấp nhận biến `%i` (được thay thế bằng mức năng lượng)

### <a name="existing_powerbar_leaderontop">leaderOnTop</a>

Việc cho phép tham số này đảo ngược thứ tự vẽ của các thành viên trong đội, do đó kéo người chơi 1 và 2 lên trên đối tác của họ.

<a name="front--mid-element-shifting-1"></a>
### <a name="existing_powerbar_shift">Front / yếu tố trung chuyển</a>

Các tham số được sử dụng để chuyển từ một spr/anim (* mặt trước* và * giữa* các yếu tố) sang một spr/anim (* giữa* các yếu tố), tùy thuộc vào lượng năng lượng (được thực hiện bằng cách tự động điều chỉnh các giá trị addalpha trans của các yếu tố * chuyển * được hiển thị trên mặt trước* và * giữa* các yếu tố)

* `pX.shift`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `mid.shift`: được thiết lập lên 1 để các yếu tố chuyển đổi cũng ảnh hưởng đến yếu tố giữa (tầm: 0)

<a name="level-sound-assignment-for-each-player"></a>
### <a name="existing_powerbar_levelsnd"> - Đơn vị âm thanh cấp độ cho mỗi người chơi </a>

Parameter `levelX.snd` từ bây giờ hỗ trợ tiền đề `pX.` để tùy chọn phân biệt âm thanh giữa các người chơi (hoặc vô hiệu hóa chúng cho một người chơi cụ thể bằng cách gán nhập âm thanh giả).

### <a name="existing_powerbar_bg0">Multiple bg0 elements</a>
*bg0* element có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`bg0<power_value>`

spr / anim thêm như thế này thay thế yếu tố mặc định *bg0*, nếu giá trị năng lượng cao hơn hoặc bằng với *\<power_value\>*. Ví dụ *pX.bg03000.spr* có nghĩa là thanh năng lượng sẽ sử dụng sprite/animation được gán bởi yếu tố này nếu sức mạnh của người chơi đạt đến cấp độ 3 (3000), nếu không yếu tố mặc định *pX.bg0* được sử dụng. Có thể có nhiều nhiệm vụ spr/anim với giá trị bổ sung (không giới hạn cứng).

### <a name="existing_powerbar_bgX">Multiple bg1 / bg2 elements</a> (nightly build only)
*Nhìn ở trên.*

<a name="multiple-front-elements-1"></a>
### <a name="existing_powerbar_front"> Nhiều yếu tố phía trước</a>

Element *front* có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`front<power_value>`

spr / anim thêm như thế này thay thế yếu tố mặc định *front*, nếu giá trị năng lượng cao hơn hoặc bằng với *\<power_value\>*. Ví dụ *pX.front3000.spr* có nghĩa là thanh năng lượng sẽ sử dụng sprite/animation được gán bởi yếu tố này nếu sức mạnh của người chơi đạt đến cấp độ 3 (3000), nếu không yếu tố mặc định *pX.front* được sử dụng. Có thể có nhiều nhiệm vụ spr/anim với giá trị bổ sung (không giới hạn cứng).

<a name="power-value"></a>
### <a name="existing_powerbar_value">Giá trị năng lượng</a>

* `pX.value`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
* `pX.value.text`: yếu tố điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
`%d` = giá trị năng lượng, `%p` = giá trị năng lượng phần trăm

<a name="configurable-lifebar-power-value-rounding"></a>
### Đ rounding giá trị năng lượng lifebar có thể cấu hình được

* `p#.counter.format.rounding` `int` `defaults: 1000`
Thay đổi vòng tròn của `p#.counter.text`.

* `p#.value.format.power.rounding` `int` `defaults: 1`
Thay đổi vòng tròn của `p#.value.text`.

<a name="separate-bar-for-each-power-level"></a>
### <a name="existing_powerbar_levelbars">Bản thanh riêng biệt cho mỗi cấp độ điện </a>

* `pX.levelbars`: 1 thay đổi thiết kế thanh đơn thành thanh riêng biệt cho mỗi mức năng lượng (tầm: 0) ~

<a name="multiple-fonts-1"></a>
### <a name="existing_powerbar_count"> Nhiều phông chữ</a>

*counter.font* element có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`counter.font<power_value>`

font được gán như thế này thay thế yếu tố mặc định *counter.font*, nếu giá trị năng lượng cao hơn hoặc bằng với *\<power_value\>*. Ví dụ: *pX.counter3000.font* có nghĩa là thanh năng lượng sẽ sử dụng font này nếu sức mạnh của người chơi đạt đến cấp độ 3 (3000), nếu không mặc định *pX.counter.font* được sử dụng. Có thể có nhiều lệnh font với giá trị bổ sung (không giới hạn cứng).

<a name="max-params-for-elements"></a>
### <a name="existing_powerbar_frontmax">Max Params cho các yếu tố </a>

`<elem>Max.`

Các yếu tố được gán như thế này thay thế yếu tố mặc định, nếu giá trị năng lượng là ở *\<power_max\>*. Ví dụ:
*pX.frontMax.anim* có nghĩa là thanh điện sẽ sử dụng front.anim này nếu sức mạnh của người chơi đạt đến mức tối đa, nếu không mặc định *pX.front.anim* được sử dụng.

## <a name="existing_round">[Round]</a>

<a name="default-sound-for-round-start"></a>
### <a name="existing_round_defaultsound"> âm thanh mặc định cho vòng bắt đầu</a>

Trong Mugen `round.default.snd` bài tập không hoạt động ở tất cả. trong Ikemen GO nó sẽ trigger một khi không còn hợp lệ hơn "roundX.snd" bài tập âm thanh phù hợp với số vòng hiện tại.

### <a name="existing_round_dko_showdraw">DKO.showdraw</a>

Khả năng tham số này cũng sẽ hiển thị thông báo trò chơi rút thăm cho KO đôi.

<a name="fadeinfadeout-anim-and-snd"></a>
### <a name="existing_round_fadeanim">Fadein/Fadeout hoạt hình và snd</a>

* `fadein.anim`: Animation mà nên chơi thay vì hiệu ứng fadein mặc định.
* `fadeout.anim`: Animation mà nên chơi thay vì hiệu ứng fadeout mặc định.
* `fadein.snd`: Âm thanh nên chơi ở đầu fadein.
* `fadeout.snd`: Âm thanh mà nên chơi ở đầu của fadeout.

<a name="single-round-elements"></a>
### <a name="existing_round_single">Thông tố tròn đơn </a>

Nếu nó tồn tại, nhóm `round.single.` sẽ được sử dụng khi trận đấu chỉ bao gồm 1 vòng.

```ini
round.single.offset = 640, 480
round.single.font = 1, 0, 0
round.single.text = "Get ready!"
round.single.displaytime = 60
round.single.scale = 1, 1
round.single.snd = 0, 11
```

<a name="final-round-elements"></a>
### <a name="existing_round_final">Thông tố tròn cuối cùng</a>

Nếu nó tồn tại, nhiệm vụ `round.final.` sẽ làm cho trigger trong vòng cuối cùng thay vì nhiệm vụ roundX.
Lưu ý: Một vòng được coi là "quyết điểm" khi ngay cả một trận hòa sẽ kết thúc trận đấu. Vì vậy nó có thể thay đổi theo thiết lập trận hòa tối đa.

<a name="background-and-top-layers-for-all-round-animations"></a>
### <a name="existing_bg_top_layers_roundanims">Tầm nền và các lớp trên cho tất cả các hình ảnh hoạt hình </a>

Tính năng nền tùy chọn và lớp trên được thêm vào các yếu tố `round_default, round_final, fight, ko, dko, to, draw, win, win2, win3` và `win4`:

* `.top`: tính năng lớp trên cùng; cho phép sprite hoặc hoạt hình hiển thị trên tất cả các lớp khác. layerno được bật cho lớp này nhưng luôn được rendered cuối cùng trong xếp hàng tương ứng của nó.
* `.bgX`: nơi X là một số 0-32. cho phép hiển thị một lớp sprite hoặc hoạt hình dưới các lớp gốc (xem danh sách các lớp gốc hỗ trợ bên dưới) animations/sprites trong nền hoặc tiền cảnh để đạt được các hiệu ứng phức tạp (i.e. bao quanh các ký tự).

Những lớp này không hỗ trợ lập luận của `displaytime`: ví dụ, các lớp `round.default.bgX` bị xóa khi `round.default` và `roundX` (nếu thích hợp) đã đạt đến `displaytime` của họ, hoặc khi `callfight` được kích hoạt.

Các chức năng nền và lớp trên có sẵn cho các yếu tố chính sau:
```ini
round.default.bgX
round.default.top
round.final.bgX
round.final.top
fight.bgX
fight.top
ko.bgX
ko.top
dko.bgX
dko.top
to.bgX
to.top
draw.bgX
draw.top
win.bgX
win.top
win2.bgX
win2.top
win3.bgX
win3.top
win4.bgX
win4.top
```

Định hướng của `round.default` là như sau:
```ini
round.default.bg0
...
round.default.bg32
round.default
roundX
round.default.top
```

Các thứ tự trình bày cho các yếu tố phụ tử khác ngoài `round.default` là như sau (ví dụ được cung cấp với yếu tố `fight`):

```ini
fight.bg0
...
fight.bg32
fight
fight.top
```

<a name="unhardcoded-ko-slowdown"></a>
### <a name="existing_round_slowdown">KO có mã cứng chậm lại</a>

* `slow.fadetime`: KO chậm trễ biến mất chiều dài (tầm: 75% của `slow.time`)
* `slow.speed`: KO làm chậm điều chỉnh tốc độ trò chơi (đặc định: 0.25)

Ví dụ:

```ini
slow.time = 60
slow.speed = 0.25
slow.fadetime = 45
```
Nó hoạt động như sau: KO chậm bắt đầu ngay khi đội đối thủ bị đánh bại. Tổng KO chậm đôi bằng * slow.time * số lượng khung hình (60). tốc độ trò chơi được nhân bằng giá trị * slow.speed * (25%), trong ví dụ này kéo dài 15 khung hình (với tốc độ mặc định ảnh hưởng bởi * slow.speed * nó kết thúc là 1s), và hơn là được khớp phục hồi đến 100% của tốc độ ban đầu trong thời gian của * slow.fadetime * (45 khung hình).

<a name="unhardcoded-match-fade"></a>
### <a name="existing_round_fade">Unhardcode match fade</a>

* `fadein.time`: vòng bắt đầu thời gian fade (tầm: 30)
* `fadein.col`: bắt đầu tròn màu mờ (tầm định: 0,0,0)
* `fadeout.time`: thời gian biến mất cuối tròn (tầm: 30, mở rộng `over.time` nếu `fadeout.time` dài hơn)
* `fadeout.col`: màu mờ tròn cuối (tầm định: 0,0,0)
* `shutter.time`: bỏ qua thời gian fade intro (tầm: 15, toàn bộ anim dài gấp đôi)
* `shutter.col`: skip intro fade color (tầm định: 0,0,0)

<a name="unhardcoded-time-before-fight-is-called"></a>
### <a name="existing_round_callfight">, thời gian trước khi chiến đấu được gọi là </a>

Trong thời gian mugen `round` phần tử được kích hoạt và `fight` được gọi là mã hóa cứng đến 60 khung Ikemen GO giá trị này có thể được điều chỉnh thông qua các tham số sau:
* `callfight.time`: thời gian chờ trước khi bắt đầu chiến đấu (tầm định: 60)

<a name="unhardcoded-win-pose-safety-timeout"></a>
### <a name="existing_round_forcewintime">Unhardcode thắng Pose an toàn thời gian ngoài </a>

Khi một vòng kết thúc, Mugen có một bộ hẹn giờ ẩn 900 khung sau đó người chơi sẽ bị buộc phải gửi đến nơi của họ win/lose trong trường hợp của Ikemen, bộ hẹn giờ này có thể được điều chỉnh bằng cách sử dụng `over.forcewintime` tham số.

<a name="unique-timing-for-time-over-and-double-ko"></a>
### <a name="existing_round_dko_time"> Thời gian độc đáo cho Time Over và Double KO</a>

Những thông báo này không cần thiết phải chia sẻ nữa `KO.time` và `KO.sndtime`. Thời gian độc đáo có thể được xác định bằng: `DKO.time`, `DKO.sndtime`, `TO.time` và `TO.sndtime`.

<a name="win-and-drawn-elements-sound-support"></a>
### <a name="existing_round_winsound">Win và các yếu tố vẽ hỗ trợ âm thanh</a>

Nếu tham số với hậu tố `.snd` được chỉ định, các yếu tố `win` (`win`, `win2`, `win3`, `win4`) yếu tố and/or `drawn` cũng âm thanh trigger.

<a name="win-element-team-side-variants"></a>
### <a name="existing_round_winside">Win yếu tố nhóm bên biến thể</a>

Các yếu tố `win` (`win`, `win2`, `win3`, `win4`) có thể được đặt trước với `p1.` and/or `p2.`, cho phép lifebar tạo ra chiến thắng khác nhau cho text/spr/anim cho đội 1 và đội 2.

<a name="win-element-team-size-variants"></a>
### <a name="existing_round_winsize">Win yếu tố nhóm kích thước biến thể</a>

Ikemen GO hỗ trợ thêm 2 yếu tố `win` phụ thuộc vào kích thước nhóm:
* `win3`: cho các trận đấu với 3 người chơi
* `win4`: cho các trận đấu với 4 người chơi và nhiều hơn

Nếu không nêu rõ lifebar sử dụng yếu tố `win2`.

<a name="win-type-events"></a>
### <a name="existing_round_wintype">Win loại sự kiện</a>

Các sự kiện kiểu chiến thắng sau đây được hỗ trợ:
* `n`: chiến thắng bằng cách tấn công bình thường
* `s`: chiến thắng bằng tấn công đặc biệt
* `h`: chiến thắng bằng siêu tấn công
* `c`: chiến thắng bằng phô mai (đánh bại khi chặn)
* `t`: chiến thắng theo thời gian qua
* `throw`: chiến thắng bằng cách ném bình thường
* `suicide`: chiến thắng bằng tự tử
* `teammate`: bị đánh bại bởi đồng đội của bạn
* `perfect`: hoàn hảo vòng
* `clutch`: clutch vòng

Các loại chiến thắng `perfect` luôn xảy ra khi vòng được giành chiến thắng mà không gây thiệt hại.
`clutch` win type luôn xảy ra khi vòng thắng với sức mạnh dưới ``clutch.threshold``. Nếu tham số không được xác định, mặc định là dưới 10%

Sử dụng tiền tố p1 hoặc p2, tùy thuộc vào đội chiến thắng, tiếp theo là tên sự kiện loại chiến thắng, tiếp theo là các tham số thông thường:
* `pos`
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `text`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
* `time`: bao nhiêu con ruồi từ KO đến text/bg nên được rendered
* `displaytime`: Bao lâu để render text/bg
* `snd`: âm thanh để chơi
* `sndtime`: bao nhiêu ticks kể từ KO đến snd nên chơi

*Ví dụ về nhiệm vụ:*

```ini
p1.perfect.pos = 0, 0
p1.perfect.bg.offset = 60, 170
p1.perfect.bg.anim = 80
p1.perfect.text.offset = 60, 170
p1.perfect.text.font = 1,0
p1.perfect.text.text = Perfect!
p1.perfect.time = 100
p1.perfect.displaytime = 200
p1.perfect.snd = 1,0
p1.perfect.sndtime = 100
```

### <a name="new_clutch_threshold">Clutch Win Type Threshold </a>

Giá trị ngưỡng yêu cầu cho trigger loại clutch win có thể được thay đổi bằng cách sử dụng tham số ``clutch.threshold``. Nếu tham số không được xác định, mặc định là 10%.

*Ví dụ:*

```ini
clutch.threshold = 5 ;Threshold at 5% health
```

<a name="ai-win-elements"></a>
### <a name="ai.win">AI thắng các yếu tố </a>

Nếu nó tồn tại, nhóm `ai.single` sẽ được sử dụng khi trận đấu được giành chiến thắng bởi một đối thủ bị AI kiểm soát.

*Ví dụ:*
```ini
ai.win.time = 60
ai.win.offset = 160, 70
ai.win.font = 4,0
ai.win.scale = 0.8, 0.8
ai.win.text = "You Lose!"
ai.win.palfx.time = 50
ai.win.displaytime = 540
ai.win.snd = 3, 1
```

<a name="ai-lose-elements"></a>
### <a name="ai.lose">AI mất các yếu tố </a>

Nếu nó tồn tại, nhóm `ai.lose` sẽ được sử dụng khi trận đấu được giành chiến thắng bởi một người chơi chống lại đối thủ bị AI kiểm soát.

*Ví dụ:*
```ini
ai.lose.time = 60
ai.lose.offset = 160, 70
ai.lose.font = 4,0
ai.lose.scale = 0.8, 0.8
ai.lose.text = "You Win!"
ai.lose.displaytime = 540
ai.lose.snd = 3, 0
```

## <a name="existing_simulface">[Simul Face]</a>

<a name="up-to-8-faces-for-simul-mode"></a>
### <a name="existing_simulface_8">Up đến 8 khuôn mặt cho chế độ simul</a>

Hỗ trợ cho phân bổ các tham số `p5`, `p6`, `p7`, `p8` trong phần hiện tại [Simul Face].

## <a name="existing_simulname">[Simul Name]</a>

<a name="up-to-8-names-for-simul-mode"></a>
### <a name="existing_simulname_8">Cho đến 8 tên cho chế độ simul</a>

Hỗ trợ cho phân bổ các tham số `p5`, `p6`, `p7`, `p8` trong phần [Simul Name] hiện có.

## <a name="existing_time">[Time]</a>

<a name="multiple-fonts-2"></a>
### <a name="existing_time_fonts"> Nhiều phông chữ</a>

*counter.font* element có thể lưu trữ giá trị bổ sung trong tên của nó, sử dụng định dạng sau:

`counter<time_value>.font`

font được gán như thế này thay thế yếu tố mặc định *counter.font*, nếu thời gian vòng cao hơn hoặc bằng với *\<time_value\>*. Ví dụ *counter10.font* có nghĩa là yếu tố đối số sẽ sử dụng font này nếu thời gian vòng bằng hoặc lớn hơn 10s, nếu không yếu tố mặc định *counter.font* được sử dụng. Có thể có nhiều phân bổ font với giá trị thêm (không giới hạn cứng).

## <a name="existing_turnsface">[Turns Face]</a>

<a name="teammates-faces"></a>
### <a name="existing_turnsface_teammates"> Các đồng đội đối mặt với </a>

* `pX.teammate.ko.hide`: nếu được đặt lên 1, ẩn bức chân dung của một đồng đội bị đánh bại.

<a name="teammates-palette-share"></a>
### <a name="existing_turnsface_palshare"> Các đồng nghiệp chia sẻ bảng </a>

`pX.teammate.face.palshare`: Khả năng hiển thị các bức chân dung của đồng đội với màu sắc được lựa chọn tương ứng.

## <a name="existing_turnsname">[Turns Name]</a>

<a name="teammates-names"></a>
### <a name="existing_turnsname_teammates">. Các đồng đội tên là </a>

Các tham số bổ sung để hiển thị tên của đồng đội chế độ lượt.

* `pX.teammate.pos`
* `pX.teammate.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `pX.teammate.ko.hide`: nếu được đặt lên 1, giấu tên của một đồng đội bị đánh bại.
* `pX.teammate.name`: tiếp theo là hậu tố thông thường để điều khiển các cài đặt định dạng phông chữ và văn bản (được bù đắp, đối diện, laerno, quy mô, cửa sổ)
* `pX.teammate.spacing`: x, y khoảng cách giữa các tên đồng đội

## <a name="existing_winicon">[WinIcon]</a>

### <a name="existing_winicon_counter">Counter text</a>

Trong mugen `counter` element được sử dụng để in số lượng trận đấu đã thắng (một khi đếm viên nội bộ vượt quá giá trị tham số `useiconupto`). Ikemen GO unhardcode string được sử dụng bởi yếu tố này.

`pX.counter.text`: yếu tố điều chỉnh chuỗi hiển thị, chấp nhận biến `%i` (được thay thế bằng số thắng)

### <a name="new_winicon_clutch">Clutch Win Icon</a>

Nhóm này xác định biểu tượng overlay cho loại win clutch

* Ví dụ*:
```ini
; Win by clutch (overlay icon)
p1.clutch.spr = 108,0
p1.clutch.scale = 0.5,0.5
p2.clutch.spr = 108,0
p2.clutch.scale = 0.5,0.5
```

<a name="new-lifebar-def-file-sections"></a>
# <a name="new">New lifebar DEF tập tin phần </a>

## <a name="new_action">[Action]</a>

Các tham số định nghĩa để hiển thị các tin nhắn text/sprites/anims được gọi bởi [LifebarAction](State-controllers-(new).md#new_lifebaraction) nhà kiểm soát nhà nước.

Các tham số được hỗ trợ: (trong tất cả các trường hợp *teamX* đề cập đến phía nhóm - *team1* / *team2*)
* `teamX.pos`: dây để cho thấy
* `teamX.max`: Số lượng lớn nhất các tin nhắn đồng thời
* `teamX.spacing`: x, y khoảng cách giữa các tin nhắn
* `teamX.start.x`: bắt đầu x-chord
* `teamX.bg`: phần tử nền tin nhắn spr/anim giao dịch, cài đặt bố cục (tương đương, đối diện, vfacing, laerno, quy mô, góc, cửa sổ)
* `teamX.front.offset`: Ofset được sử dụng bởi spr/anim gọi là qua sctrl
* `teamX.front.scale`: quy mô được sử dụng bởi spr/anim gọi là qua sctrl
* `teamX.text`: tiếp theo là hậu tố thông thường để điều khiển các cài đặt định dạng phông chữ và văn bản (được bù đắp, đối diện, laerno, quy mô, cửa sổ)
* `teamX.displaytime`: thời gian để hiển thị văn bản
* `teamX.showspeed`: thông điệp hiển thị tốc độ (1 = tức thời)
* `teamX.hidespeed`: tốc độ ẩn tin nhắn (tín hiệu lớn hơn, tốc độ nhanh hơn)

Xem các tệp * data/fight.def* (240p) và * data/mugen1/fight.def* (720p) để xem ví dụ làm việc.

## <a name="new_ailevel">[AILevel]</a>

hiển thị mức độ khó khăn khi người chơi được điều khiển bởi CPU.

* `pX.pos`
* `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `pX.text`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
  Element `pX.text.text` điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
  `%s` = AI mức giá trị (từ 1 đến 8), `%p` = AI mức hiển thị như phần trăm của giá trị tối đa
* `format.decimal.places`: đến bao nhiêu điểm thập phân mà mức AI phải được tròn lên (0 nghĩa là không có điểm thập phân nào sẽ được hiển thị)
* `format.decimal.separator`: biểu tượng nào nên được sử dụng để tách điểm thập phân của giá trị
* `pX.enabled.modeName`: được thiết lập lên 1 để cho phép hiển thị phần tử này trong chế độ chơi cụ thể (tầm: 0)

Ở đó `pX` là p1 and/or là p2, tùy thuộc vào phía đội. `modeName` nên được thay đổi thành một trong những chuỗi trả lại bởi [GameMode](Triggers-(new).md#new_gamemode) trigger.

## <a name="new_guardbar">[Guardbar]</a>

Điều khiển trình chiếu thanh bảo vệ nếu `Guard Break` được bật trong các tùy chọn ingame. Các tham số được hỗ trợ hầu hết giống như `[Lifebar]`. Ngoài ra nó hỗ trợ các tham số sau:

* `pX.invertfill`: giá trị 1 sẽ đảo ngược cách thanh hoạt động, làm cho nó trống khi điểm của người chơi đầy, và đầy khi điểm là 0.

*Ví dụ:*

```ini
[Guardbar]
p1.pos = 266, 61
p1.range.x = -6, -120
p1.invertfill = 0
p1.bg0.anim = 90
p1.bg0.offset = -6, 5
p1.bg0.layerno = 0
p1.bg1.spr = 91, 0
p1.bg1.layerno = 0
p1.front.spr = 92, 0
p1.front.offset = -6, 5
p1.front.layerno = 0
p1.warn.range = 0, 0
p1.warn.spr = 95, 0
p1.warn.palfx.sinadd = 128, 128, 128, 10
p1.warn.palfx.mul = 256, 128, 128
p1.warn.palfx.sinmul = 0, 128, 128, 10
p1.warn.offset = -63, 2
p1.warn.layerno = 0
```

## <a name="new_match">[Match]</a>

Các điều khiển phù hợp với việc hiển thị các yếu tố số (được sử dụng theo mặc định trong chế độ như Survival, VS 100 Kumite, Boss Rush).
* `pos`: X, Y phối hợp
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `text`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
Element `text.text` điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
  `%s` = số phù hợp
* `enabled.modeName`: được thiết lập lên 1 để cho phép hiển thị phần tử này trong chế độ chơi cụ thể (tầm: 0)

`modeName` nên được thay đổi để một trong những dây trả lại bởi [GameMode](Triggers-(new).md#new_gamemode) trigger.

## <a name="new_mode">[Mode]</a>

Cho phép hiển thị phần tử lifebar nên là độc đáo cho chế độ trò chơi cụ thể.
* `modeName.pos`: X, Y phối hợp
* `modeName.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `modeName.text`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)

Khi `modeName` tiền tố nên được thay đổi để một trong những chuỗi trả lại bởi [GameMode](Triggers-(new).md#new_gamemode) trigger.

## <a name="new_score">[Score]</a>

Kiểm soát điểm số trình chiếu phần tử đếm (được sử dụng theo mặc định trong chế độ như Arcade, Score Challenge).

* `pX.pos`: X, Y phối hợp
* `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `pX.text`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
  Element `pX.text.text` điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
  `%s` = giá trị điểm
* `pX.enabled.modeName`: được thiết lập lên 1 để cho phép hiển thị phần tử này trong chế độ chơi cụ thể (tầm: 0)

Ở đó `pX` là p1 and/or là p2, tùy thuộc vào phía đội. `modeName` nên được thay đổi thành một trong những chuỗi trả lại bởi [GameMode](Triggers-(new).md#new_gamemode) trigger.

* `format.integer.pad`: nguyên số bên trái đệm (những 0 dẫn)
* `format.integer.separator`: biểu tượng nào nên được sử dụng như phần tách hàng ngàn (không có một trong số đó theo mặc định)
* `format.decimal.places`: số điểm thập phân cần được tròn lên bao nhiêu (0 nghĩa là không có điểm thập phân nào sẽ được hiển thị, ngay cả khi điểm số được thêm với điểm nổi)
* `format.decimal.separator`: biểu tượng nào nên được sử dụng để tách điểm thập phân của giá trị
## <a name="new_simul3pface">[Simul_3P Face]</a>

Layout khuôn mặt cho chế độ đồng bộ bao gồm 3 người chơi, thay thế [Simul Face], nếu có.

## <a name="new_simul4pface">[Simul_4P Face]</a>

Layout khuôn mặt cho chế độ nhóm mô phỏng bao gồm ít nhất 4 người chơi, thay thế [Simul Face], nếu có.

## <a name="new_simul3plifebar">[Simul_3P Lifebar]</a>

Layout Lifebar cho chế độ nhóm simul bao gồm 3 người chơi, thay thế [Simul Lifebar], nếu có.

## <a name="new_simul4plifebar">[Simul_4P Lifebar]</a>

Layout Lifebar cho chế độ nhóm simul bao gồm ít nhất 4 người chơi, thay thế [Simul Lifebar], nếu có.

## <a name="new_simul3pname">[Simul_3P Name]</a>

Định dạng tên cho chế độ đội simul bao gồm 3 người chơi, thay thế [Simul Name], nếu có.

## <a name="new_simul4pname">[Simul_4P Name]</a>

Định dạng tên cho chế độ đội simul bao gồm ít nhất 4 người chơi, thay thế [Tên Simul], nếu có.

## <a name="new_simulpowerbar">[Simul Powerbar]</a>

Layout powerbar cho chế độ nhóm mô phỏng, thay thế [Powerbar], nếu có.

## <a name="new_simul3ppowerbar">[Simul_3P Powerbar]</a>

Layout powerbar cho chế độ nhóm simul bao gồm 3 người chơi, thay thế [Simul Powerbar], nếu có.

## <a name="new_simul4ppowerbar">[Simul_4P Powerbar]</a>

Layout powerbar cho chế độ nhóm simul bao gồm ít nhất 4 người chơi, thay thế [Simul Powerbar], nếu có.

## <a name="new_simulguardbar">[Simul Guardbar]</a>

Layout thanh bảo vệ cho chế độ nhóm mô phỏng, thay thế [Guardbar], nếu có.

## <a name="new_simul3pguardbar">[Simul_3P Guardbar]</a>

Layout thanh bảo vệ cho chế độ đội simul bao gồm 3 người chơi, thay thế [Simul Guardbar], nếu có.

## <a name="new_simul4pguardbar">[Simul_4P Guardbar]</a>

Layout thanh bảo vệ cho chế độ đồng bộ mô phỏng bao gồm ít nhất 4 người chơi, thay thế [Simul Guardbar], nếu có.

## <a name="new_simulstunbar">[Simul Stunbar]</a>

Layout Stunbar cho chế độ nhóm mô phỏng, thay thế [Stunbar], nếu có.

## <a name="new_simul3pstunbar">[Simul_3P Stunbar]</a>

Layout Stunbar cho chế độ đội simul bao gồm 3 người chơi, thay thế [Simul Stunbar], nếu có.

## <a name="new_simul4pstunbar">[Simul_4P Stunbar]</a>

Layout Stunbar cho chế độ đội simul bao gồm ít nhất 4 người chơi, thay thế [Simul Stunbar], nếu có.

## <a name="new_stunbar">[Stunbar]</a>

Điều khiển trình render thanh stun (dizzy) nếu `Dizzy` được bật trong các tùy chọn game. Các tham số được hỗ trợ hầu hết giống như `[Lifebar]`. Ngoài ra nó hỗ trợ các tham số sau:

* `pX.invertfill`: giá trị 1 sẽ đảo ngược cách thanh hoạt động, làm cho nó trống khi điểm của người chơi đầy, và đầy khi điểm là 0.

Lưu ý: Cho đến khi Ikemen GO 0.99 tương đương với `pX.invertfill = 1` được mã hóa cứng.

*Ví dụ:*

```ini
[Stunbar]
p1.pos = 390, 61
p1.range.x = -6, -120
p1.invertfill = 0
p1.bg0.anim = 90
p1.bg0.offset = -6, 5
p1.bg0.layerno = 0
p1.bg1.spr = 91, 0
p1.bg1.layerno = 0
p1.front.spr = 93, 0
p1.front.offset = -6, 5
p1.front.layerno = 0
p1.warn.range = 0, 0
p1.warn.spr = 96, 0
p1.warn.palfx.sinadd = 128, 128, 128, 10
p1.warn.palfx.mul = 256, 128, 128
p1.warn.palfx.sinmul = 0, 128, 128, 10
p1.warn.offset = -63, 2
p1.warn.layerno = 0
```

## <a name="new_tagface">[Tag Face]</a>

Layout khuôn mặt cho chế độ tag team, thay thế [Simul Face], nếu có.

## <a name="new_tag3pface">[Tag_3P Face]</a>

Layout khuôn mặt cho chế độ tag team bao gồm 3 người chơi, thay thế [Simul Face], nếu có.

## <a name="new_tag4pface">[Tag_4P Face]</a>

Layout khuôn mặt cho chế độ tag team bao gồm ít nhất 4 người chơi, thay thế [Simul Face], nếu có.

## <a name="new_taglifebar">[Tag Lifebar]</a>

Layout Lifebar cho chế độ tag team, thay thế [Simul Lifebar], nếu có.

## <a name="new_tag3plifebar">[Tag_3P Lifebar]</a>

Layout Lifebar cho chế độ Tag Team bao gồm 3 người chơi, thay thế [Tag Lifebar], nếu có.

## <a name="new_tag4plifebar">[Tag_4P Lifebar]</a>

Layout lifebar cho chế độ tag team bao gồm ít nhất 4 người chơi, thay thế [Tag Lifebar], nếu có.

## <a name="new_tagname">[Tag Name]</a>

Định dạng tên cho chế độ nhóm thẻ, thay thế [Simul Name], nếu có.

## <a name="new_tag3pname">[Tag_3P Name]</a>

Định dạng tên cho chế độ Tag Team bao gồm 3 người chơi, thay thế [Tag Name], nếu có.

## <a name="new_tag4pname">[Tag_4P Name]</a>

Định dạng tên cho chế độ nhóm thẻ bao gồm ít nhất 4 người chơi, thay thế [Tag Name], nếu có.

## <a name="new_tagpowerbar">[Tag Powerbar]</a>

Layout powerbar cho chế độ tag team, thay thế [Powerbar], nếu có.

## <a name="new_tag3ppowerbar">[Tag_3P Powerbar]</a>

Layout powerbar cho chế độ tag team bao gồm 3 người chơi, thay thế [Tag Powerbar], nếu có.

## <a name="new_tag4ppowerbar">[Tag_4P Powerbar]</a>

Layout powerbar cho chế độ tag team bao gồm ít nhất 4 người chơi, thay thế [Tag Powerbar], nếu có.

## <a name="new_tagguardbar">[Tag Guardbar]</a>

Layout thanh bảo vệ cho chế độ tag team, thay thế [Guardbar], nếu có.

## <a name="new_tag3pguardbar">[Tag_3P Guardbar]</a>

Layout guardbar cho chế độ tag team bao gồm 3 người chơi, thay thế [Tag Guardbar], nếu có.

## <a name="new_tag4pguardbar">[Tag_4P Guardbar]</a>

Layout guardbar cho chế độ tag team bao gồm ít nhất 4 người chơi, thay thế [Tag Guardbar], nếu có.

## <a name="new_tagstunbar">[Tag Stunbar]</a>

Layout Stunbar cho chế độ tag team, thay thế [Stunbar], nếu có.

## <a name="new_tag3pstunbar">[Tag_3P Stunbar]</a>

Layout Stunbar cho chế độ Tag Team bao gồm 3 người chơi, thay thế [Tag Stunbar], nếu có.

## <a name="new_tag4pstunbar">[Tag_4P Stunbar]</a>

Layout Stunbar cho chế độ Tag Team bao gồm ít nhất 4 người chơi, thay thế [Tag Stunbar], nếu có.

## <a name="new_turnspowerbar">[Turns Powerbar]</a>

Layout powerbar cho chế độ nhóm quay, thay thế [Powerbar], nếu có.

## <a name="new_turnsguardbar">[Turns Guardbar]</a>

Layout thanh bảo vệ cho chế độ nhóm lượt, thay thế [Guardbar], nếu có.

## <a name="new_turnsstunbar">[Turns Stunbar]</a>

Layout Stunbar cho chế độ nhóm lượt, thay thế [Stunbar], nếu có.

## <a name="new_timer">[Timer]</a>

Điều khiển trình chiếu phần tử đồng hồ (được sử dụng theo mặc định trong chế độ như Time Attack và Time Challenge).

* `pos`: X, Y phối hợp
* `bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `text`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
  Element `text.text` điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
   `%m` = phút, `%s` = giây, `%x` = millisecond
* `enabled.modeName`: được thiết lập lên 1 để cho phép hiển thị phần tử này trong chế độ chơi cụ thể (tầm: 0)

nơi `modeName` nên được thay đổi để một trong những dây trả lại bởi [GameMode](Triggers-(new).md#new_gamemode) trigger.

## <a name="new_wincount">[WinCount]</a>

Các điều khiển giành chiến thắng trình chiếu các yếu tố đếm (được sử dụng theo mặc định trong chế độ kiểu Versus).

* `pX.pos`: X, Y phối hợp
* `pX.bg`: spr/anim assignment, layout settings (offset, facing, vfacing, laerno, scale, angle, window)
* `pX.text`: tiếp theo là hậu tố thông thường để kiểm soát phông chữ, chuỗi hiển thị và cài đặt bố cục văn bản (được bù đắp, đối mặt, laerno, quy mô, cửa sổ)
  Element `pX.text.text` điều chỉnh chuỗi hiển thị, chấp nhận các biến sau:
  `%s` = giá trị chiến thắng
* `pX.enabled.modeName`: được thiết lập lên 1 để cho phép hiển thị phần tử này trong chế độ chơi cụ thể (tầm: 0)

Ở đó `pX` là p1 and/or là p2, tùy thuộc vào phía đội. `modeName` nên được thay đổi thành một trong những chuỗi trả lại bởi [GameMode](Triggers-(new).md#new_gamemode) trigger.
