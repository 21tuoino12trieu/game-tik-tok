> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Triggers-(new).md).

Trang này liệt kê các trigger được Ikemen GO bổ sung.

Dùng thanh bên để tìm nhanh một mục.

# <a name="redirection">Cú pháp chuyển đối tượng truy vấn mới</a>

## <a name="redirection_helperindex">HelperIndex(n)</a>

Chuyển truy vấn sang thực thể helper có chỉ số đã cho.

Mỗi helper có chỉ số theo vị trí trong danh sách helper của người chơi. Chỉ số bắt đầu từ 1. Chỉ số 0 chỉ người chơi gốc `root`. Ví dụ, một người chơi có năm helper sẽ có các chỉ số helper từ 1 tới 5.

Có thể kết hợp với cú pháp chuyển đối tượng để truy vấn helper do một helper khác tạo.

**Ví dụ:**
```ini
trigger1 = NumHelper >= 2
trigger1 = HelperIndex(2), MoveType = A
```

## <a name="redirection_p2">P2</a>

Chuyển hướng trigger cho cùng một người chơi như "P2" gia đình của các triggers (P2StateNo, vv) `P2, StateNo` tương đương với `P2StateNo`.

kẻ thù của "P2" có một số tính chất đáng chú ý:
- Nếu nó ở trạng thái 5150 (KO), nó sẽ bị bỏ qua
- Có phải nhân vật sẽ luôn tự động đối mặt (`facep2`, vv)
- Chỉ thay đổi khi một kẻ thù khác ít nhất 30 pixel gần hơn với người chơi, làm cho nó ít bất ổn trong chế độ nhóm

Tất cả các tính chất này làm cho `P2` trở thành sự chuyển hướng tối ưu của kẻ thù trong hầu hết các trường hợp.

Lưu ý: Việc chuyển hướng này không nên nhầm lẫn với "Player(2)", luôn là người chơi số 2.

**Ví dụ:**
```ini
trigger1 = P2, DizzyPoints <= 100
```

## <a name="redirection_player">Player(n)</a>

Chuyển hướng một trigger đến nhân vật với PlayerNo được chỉ định.

**Ví dụ:**
```ini
trigger1 = Player(1), AILevel
trigger2 = Player(TeamLeader), MoveType = A
```

## <a name="redirection_playerindex">PlayerIndex(n)</a>

Mỗi người chơi được gán một chỉ số cụ thể trong danh sách người chơi nội bộ. `PlayerIndex` sẽ chuyển hướng một trigger sang người chơi (bao gồm các trợ lý) với chỉ số được chỉ định. Chỉ số đầu tiên là 0. Nếu có 20 người chơi trên màn hình, chỉ số hợp lệ sẽ là 0 đến 19.

Giống như tất cả các kích hoạt "số chỉ số", điều này đặc biệt hữu ích trong vòng `for` và `while`.

**Ví dụ:**
```go
trigger1 = PlayerIndexExist(1)
trigger1 = PlayerIndex(1), id = 56

# Count all explods on screen
let totalExplod = 0;
for i = 0; NumPlayer - 1; 1 {
	if PlayerIndexExist($i) {
		let totalExplod = $totalExplod + PlayerIndex($i), NumExplod;
	}
}
```

## <a name="redirection_stateowner">StateOwner</a>

Chuyển hướng một trigger đến chủ sở hữu của trạng thái hiện tại nhân vật đang trong. hữu ích khi một mục tiêu được xác định tùy chỉnh cần phải chuyển hướng một trigger đến người chơi.
Trạng thái thuộc sở hữu của nhân vật gốc.

**Ví dụ:**
```ini
trigger1 = StateOwner,AILevel
```

# <a name="new">Trigger mới</a>

## <a name="new_ailevelf">AiLevelF</a>

Trả về độ khó của AI dưới dạng số thực. Trigger *AILevel* lấy phần nguyên để giữ tương thích. AI đang bật cho giá trị từ 1 (dễ nhất) đến 8 (khó nhất), còn AI đã tắt trả về 0. Mức độ khó số thực đến từ hệ thống điều chỉnh độ khó AI. Xem tệp `select.def` đi kèm engine để biết thêm chi tiết.

**Cú pháp:** `AiLevelF`

**Đối số:** Không có

**Kiểu trả về:** số thực

**Ví dụ:**
```ini
trigger1 = Random < (500 * (AILevelF ** 2 / 64.0))
```

## <a name="new_airjumpcount">AirJumpCount</a>

Trả lại số lần nhảy (thông thường) trên không mà P1 đã thực hiện.

**Cú pháp:**
AirJumpCount

**Đối số:**
không có

**Kiểu trả về:**
int

## <a name="new_alpha">Alpha</a>

Trả lại giá trị của source/dest alpha của người chơi được áp dụng với Trans sctrl.

**Cú pháp:**
Nguyên lý Alpha

**Đối số:**
nguồn, dest

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = Alpha source >= 128 && Alpha dest >= 128
```

## <a name="new_analog">Analog</a>

Trả lại giá trị của trục tương ứng analog của người chơi. Các giá trị được bình thường hóa từ [-1,1] ngoại trừ các kích hoạt tương tự (`RightTrigger` và `LeftTrigger`) được bình thường hóa đến [0,0,1.0).

Lưu ý: bên trong, 256 bước tương tự khác nhau tồn tại cho mỗi trục ngoại trừ các kích hoạt tương tự được giảm một nửa (128 bước khác nhau).

**Cú pháp:**
Nguyên lý trục

**Đối số:**
LeftX, LeftY, RightX, RightY, LeftTrigger, RightTrigger

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Analog(LeftX) >= 0.5 && Analog(RightTrigger) > 0.75
```

## <a name="new_animloopcount">AnimLoopCount</a> (nightly build only)

Trả lại số lần hoạt hình hiện tại đã looped. Nó có thể tăng lên hoặc bằng cách đạt đến kết thúc trên hoạt hình bình thường, hoặc bằng cách quay trở lại một điểm `LoopStart`.

**Cú pháp:**
AnimLoopCount

**Đối số:**
không có

**Kiểu trả về:**
int

**Điều kiện lỗi:**
không có

**Ví dụ:**
```ini
trigger1 = AnimLoopCount > 3
```

## <a name="new_animprefix">AnimPrefix</a> (nightly build only)

Trả lại tiền tố được sử dụng để lấy lại hoạt hình hiện tại, e.g. `F` cho lifebar thông thường FX.
Trả lại `S` nếu không sử dụng FX thông thường.

**Cú pháp:**
AnimPrefix

**Đối số:**
không có

**Kiểu trả về:**
chuỗi

**Điều kiện lỗi:**
không có

**Ví dụ:**
```
# Any common FX animation
if animPrefix != "S" {
```

## <a name="new_angle">Angle</a>

Trả lại giá trị góc của người chơi được áp dụng với AngleDraw/AngleSet/AngleAdd/AngleMul sctrl.

**Cú pháp:**
góc

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Angle >= 90
```

## <a name="new_xangle">XAngle</a>

Trả lại giá trị Xangle của người chơi được áp dụng với AngleDraw/AngleSet/AngleAdd/AngleMul sctrl.

**Cú pháp:**
XAngle

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = XAngle >= 90
```

## <a name="new_yangle">YAngle</a>

Trả lại giá trị của cái đống của người chơi được áp dụng với AngleDraw/AngleSet/AngleAdd/AngleMul sctrl.

**Cú pháp:**
YAngle

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = YAngle >= 90
```

## <a name="new_animelemvar">AnimElemVar</a>

Trả lại thông tin về khung hoạt hình hiện tại của người chơi như được định nghĩa trong AIR tập tin AIR tài liệu tập tin cho ý nghĩa của mỗi tham số.
Lưu ý: trigger này cũng được gọi là `AnimFrame` tại một thời điểm trong quá trình phát triển.

**Cú pháp:**
AnimElemVar(param_name)

**Đối số:**
param_name
Tên của tham số để kiểm tra.
AlphaDest, AlphaSource, Angle, Group, HFlip, Image, NumClsn1, NumClsn2, Time, VFlip, XOffset, XScale, YOffset, YScale

**Ví dụ:**
```ini
trigger1 = AnimElemVar(Group) = 200
trigger1 = AnimElemVar(NumClsn1) > 0
```

## <a name="new_animplayerno">AnimPlayerNo</a>

Trả lại số người chơi của chủ sở hữu hoạt hình hiện tại của người chơi.
Thông thường trả lại cùng một số như số người chơi của người chơi, nhưng khi ví dụ `ChangeAnim2` được sử dụng trong trạng thái tùy chỉnh, nó sẽ trả lại số người sở hữu hoạt hình đó.

**Cú pháp:**
AnimPlayerNo

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = Player(AnimPlayerNo), SelfAnimExist(1234)
```

## <a name="new_animlength">AnimLength</a>

Trả lại tổng chiều dài của hoạt hình P1 hiện tại.

**Cú pháp:**
Độ dài động vật

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = Time = AnimTime - AnimLength
trigger1 = Time = GetHitVar(hittime) - AnimLength
```

## <a name="new_attack">Attack</a>

Trả lại giá trị tấn công hiện tại của P1.

**Cú pháp:**
Nhận động

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = Attack = 100
```

## <a name="new_attackmul">AttackMul</a>

Trả lại giá trị tấn côngmul hiện tại của người chơi.

**Cú pháp:**
tấn côngMul

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = AttackMul > 1.0
```

## <a name="new_atan2">Atan2 (Math)</a>

Lấy hai lập luận, và trả lại vòng cung tangent của hai lập luận được chỉ định.

**Cú pháp:**
Atan2(exp1,exp2)

**Đối số:**
exp1
Tức là 1

exp2
Khả năng 2

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
fvar(10) = Atan2(enemy,pos y-pos y, enemy,pos x-pos x)
```

## <a name="new_bgmvar">BgmVar</a>

Cho phép kiểm tra tên tập tin, freqmul, chiều dài, vòng lặp, đếm vòng lặp, loopend, loopstart, vị trí, vị trí bắt đầu và khối lượng của BGM đang chơi.

**Cảnh báo: Kết quả của điều này trigger là NOT an toàn mạng do cài đặt của người dùng như `Sound.BGMRAMSwap` gây biến động trong tính không đồng bộ của BGM sử dụng này trigger trong môi trường sản xuất không được khuyến khích.**

**Cú pháp:**
BGMVar

**Đối số:**
param_name
Tên biến để kiểm tra. Giá trị hợp lệ là:
tên tập tin, freqmul, chiều dài, vòng lặp, đếm vòng lặp, kết thúc vòng lặp, khởi đầu vòng lặp, vị trí, mẫu (nightly build only), khởi đầu vị trí, khối lượng.

**Kiểu trả về:**
biến

**Ví dụ:**
```ini
trigger1 = BGMVar(position) = 32768
trigger2 = BGMVar(startPosition) = 0
trigger3 = BGMVar(loopstart) = 1741
trigger4 = BGMVar(loopend) = 65536
trigger5 = BGMVar(volume) = 98
trigger6 = BGMVar(filename) = "sound/test.mp3"
trigger7 = BGMVar(length) = 65536
```

### <a name="new_bgmvar_string">String return</a> (nightly build only)

`filename` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The filename is %s"; params: bgmVar(filename)}
```

## <a name="new_bindid">BindID</a> (nightly build only)

Trả lại ID của người chơi mà người chơi hiện tại bị ràng buộc. Trả lại -1 nếu không bị ràng buộc.

**Cú pháp:**
BindedID

**Đối số:**
không có

**Kiểu trả về:**
int

## <a name="new_botboundbodydist">BotBoundBodyDist</a>

Giống như `BotBoundDist`, ngoại trừ trigger này là đối tượng của parameter `edge` dưới cùng của người chơi, theo định nghĩa của bộ điều khiển nhà nước `Depth`.

## <a name="new_botbounddist">BotBoundDist</a>

BotBoundDist cho biết khoảng cách giữa trục z của người chơi và giới hạn `botbound` của sân đấu.

**Cú pháp:**
BotBoundDist

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = BotBoundDist < 40
```

## <a name="new_clamp">Clamp (Math)</a>

Lấy ba lập luận, trả lại một giá trị được gắn vào phạm vi bao gồm hai lập luận được chỉ định.
**Cú pháp:**
Clamp ((đáng giá,min,max)

**Đối số:**
giá trị
Tức là 1

min
Khả năng 2

tối đa
Khả năng 3

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
fvar(10) = Clamp(fvar(10),10 100)
```

## <a name="new_clsnoverlap">ClsnOverlap</a>

Trở lại đúng nếu loại hộp va chạm được xác định của người chơi đang chồng chéo các hộp va chạm của người chơi khác.
trigger này sử dụng khả năng phát hiện va chạm nội bộ của Ikemen, vì vậy nó sẽ hoạt động ngay cả với các hộp góc và quy mô lại.

**Cú pháp:**
- box_type_1, playerID, box_type_2

**Đối số:**
box_type_1
Các giá trị hợp lệ là Clsn1, Clsn2, Size và Dummy (nightly build only)

playerID
ID của người chơi để kiểm tra sự chồng chéo

box_type_2
Các giá trị hợp lệ là Clsn1, Clsn2, Size và Dummy (nightly build only)

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = ClsnOverlap(clsn1, p2,ID, clsn2)
```

## <a name="new_clsnvar">ClsnVar</a>

Trả lại tọa độ CLSN được xác định từ chỉ số CLSN được xác định. Back luôn trả lại tọa độ phía sau, và trước luôn trả lại tọa độ phía trước, ngay cả khi chúng được đảo ngược trong tệp AIR. Tất cả tọa độ đều trong cùng không gian tọa độ với .AIR.
**Cú pháp:**
ClsnVar(value_type,index,elem)

**Đối số:**
value_type
Các giá trị hợp lệ là Clsn1, Clsn2, Size và Dummy (nightly build only)

chỉ số
Phản ứng

elem
Các giá trị hợp lệ là phía sau, phía trước, trên và dưới

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
fvar(0) = ClsnVar(Clsn2, 0, Back)
```

## <a name="new_combocount">ComboCount</a>

Trả lại tổng số cú đánh của bên người chơi trong combo đang diễn ra. Giá trị này là hợp lệ miễn là số lượng combo của đội đối lập vẫn ở trên 0, nếu không nó cũng trả về 0. Giá trị được trả lại luôn phù hợp với con số combo hiện tại theo dõi bởi lifebar.

**Cú pháp:**
ComboCount

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = ComboCount > 8
```

## <a name="new_consecutivewins">ConsecutiveWins</a>

Trả lại số trận đấu được đội này thắng liên tiếp. Số lượng đếm tăng cho đội chiến thắng cùng lúc MatchOver trigger bắt đầu trả lại 1.

**Cú pháp:**
Lợi nhuận liên tiếp

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = ConsecutiveWins > 0
```

## <a name="new_const1080p">Const1080p</a>

Chuyển đổi một giá trị từ không gian phối hợp 1080p sang không gian phối hợp của người chơi. Tỷ lệ chuyển đổi giữa các không gian phối hợp là tỷ lệ chiều rộng của chúng.

**Cú pháp:**
Const1080p ((exprn)

**Đối số:**
bơm
Khả năng chứa giá trị để chuyển đổi. (float)

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
value = Const1080p(12)
; Sets value 2 if the player has a coordinate space of 320x240 (240p).
; Sets value 4 if the player has a coordinate space of 640x480 (480p).
; Sets value 8 if the player has a coordinate space of 1280x720 (720p).
; Sets value 12 if the player has a coordinate space of 1920x1080 (1080p).
```

## <a name="new_customboundleft">CustomBoundLeft</a> (nightly build only)

Trả lại tọa độ X của ranh giới bên trái tùy chỉnh của người chơi được đặt bởi CustomBoundSet. Nếu không có ranh giới tùy chỉnh hoạt động, trả lại ranh giới giai đoạn bên trái mặc định.

Giá trị được trả lại sử dụng các tọa độ thế giới và không bị ảnh hưởng bởi localcoord, đối mặt hoặc tham số `camerabound` của CustomBoundSet.

**Cú pháp:**
CustomBoundTrong bên trái

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = CustomBoundLeft < -200
```

## <a name="new_customboundright">CustomBoundRight</a> (nightly build only)

Trả lại tọa độ X của ranh giới bên phải tùy chỉnh của người chơi được đặt bởi CustomBoundSet. Nếu không có ranh giới tùy chỉnh hoạt động, trả lại ranh giới giai đoạn bên phải mặc định.

Giá trị được trả lại sử dụng các tọa độ thế giới và không bị ảnh hưởng bởi localcoord, đối mặt hoặc tham số `camerabound` của CustomBoundSet.

**Cú pháp:**
CustomBoundRight

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = CustomBoundRight > 200
```

## <a name="new_customboundztop">CustomBoundZTop</a> (nightly build only)

Trả lại ranh giới phía sau Z được cấu hình cho người chơi như một float trong các tọa độ thế giới `topbound` trong các phối hợp thế giới khi không có ranh giới Z tùy chỉnh hoạt động localcoord và cắt camera không ảnh hưởng đến kết quả [CustomBoundSet](State-controllers-(new).md#new_customboundset).

## <a name="new_customboundzbottom">CustomBoundZBottom</a> (nightly build only)

Trả lại ranh giới phía trước Z được cấu hình cho người chơi như một float trong các tọa độ thế giới `botbound` trong các phối hợp thế giới khi không có ranh giới Z tùy chỉnh hoạt động localcoord và cắt camera không ảnh hưởng đến kết quả [CustomBoundSet](State-controllers-(new).md#new_customboundset).

## <a name="new_debugmode">DebugMode</a>

Trả lại thông tin liên quan đến chế độ debug.

**Cú pháp:**
DebugMode ((param_name)

**Đối số:**
param_name
Tên của tham số để kiểm tra.
accel, clsndisplay, debugdisplay, life guard, wireframe display, roundrestarted

**Ví dụ:**
```ini
trigger1 = DebugMode(accel) != 0
trigger1 = DebugMode(clsndisplay)
```

## <a name="new_decisiveround">DecisiveRound</a>

Trả lại 1 nếu trận đấu kết thúc nếu đội của người chơi thắng.

**Cú pháp:**
Định nghĩa

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = DecisiveRound
```

## <a name="new_deg">Deg (Math)</a>

Chuyển đổi giá trị đối số từ radian thành độ.

**Cú pháp:**
Deg(exp)

**Đối số:**
exp
Phản ứng

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Deg(pi/2) = 90
```

## <a name="new_defence">Defence</a>

Trả lại giá trị phòng thủ hiện tại của người chơi.

**Cú pháp:**
Quốc phòng

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Defence = 100
```

## <a name="new_defencemul">DefenceMul</a>

Trả lại giá trị phòng thủ hiện tại của người chơi.

**Cú pháp:**
Vệ binh

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = DefenceMul > 1.0
```

## <a name="new_displayname">DisplayName</a>

Trả lại tên hiển thị của người chơi lifebar tên không nhất thiết là giống nhau.

**Cú pháp:**
DisplayName [oper] "name"

**Đối số:**
[Câu thuẫn]
=, != (các nhà khai thác khác không hợp lệ)

"tên" (string)
Tên để so sánh.

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = EnemyNear, DisplayName = "Gopher"
```

### <a name="new_displayname_string">String return</a> (nightly build only)

`DisplayName` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The displayed name is %s"; params: displayName}
```

## <a name="new_dizzy">Dizzy</a>

Trả lại 1 nếu ký tự là dưới [hiệu ứng chóng mặt](Miscellaneous-info.md#dizzy) (được chỉ định bởi [DizzySet](State-controllers-(new).md#new_dizzyset) sctrl).

**Cú pháp:**
Chị bị chóng mặt

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = !Dizzy
```

## <a name="new_dizzypoints">DizzyPoints</a>

Trả lại số tiền của [điểm chóng mặt](Character-features.md#dizzypoints) người chơi đã.

**Cú pháp:**
Điểm khớp mắt

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = DizzyPoints = 0
```

## <a name="new_dizzypointsmax">DizzyPointsMax</a>

Trả lại số lượng tối đa của [điểm chóng mặt](Character-features.md#dizzypoints) người chơi có thể có. Đây thường là cùng một giá trị với LifeMax (có thể điều chỉnh trong phần CNS `[Data]` của nhân vật).

**Cú pháp:**
DizzyPointsMax

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = DizzyPoints < DizzyPointsMax / 2
```

## <a name="new_drawpal">DrawPal</a>

trả về giá trị của nhóm và chỉ số của bảng màu được sử dụng để vẽ các sprite tại thời điểm này, không giống như PalNo, trả lại bảng màu được chọn trong màn hình chọn ký tự.

**Cú pháp:**
DrawPal (đối luận)

**Đối số:**
nhóm, chỉ số

**Kiểu trả về:**
int

**Ví dụ:**
```ini
[State -2, PowerAdd]
type = PowerAdd
trigger1 = DrawPal(group) = 1 && DrawPal(index) = 12
value = 30
```

## <a name="new_envshakevar">EnvShakeVar</a>

Cho phép kiểm tra thời gian, tần số và độ lớn của EnvShake hiện tại.

**Cú pháp:**
EnvShakeVar

**Đối số:**
param_name
Tên của liên tục để kiểm tra. giá trị hợp lệ là: thời gian, tần số, amp

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = EnvShakeVar(time) = 1
trigger2 = EnvShakeVar(freq) = 60
trigger3 = EnvShakeVar(ampl) = -4
```

## <a name="new_explodvar">ExplodVar</a>

Trả lại tham số nổ được chỉ định. Sử dụng -1 để ID lặp lại trên tất cả các vụ nổ.

**Cú pháp:**
ExplodVar ((id, chỉ số, param)

**Đối số:**
iD
Tức là 1

chỉ số
Khả năng 2

param
Các giá trị hợp lệ là tốc độ x, tốc độ y, góc, góc x, góc y, anim, animelem, animelemtime, animalloopcount (nightly build only), animprefix (nightly build only), bindid, bindtime, facing, drawpal.group, drawpal.index, ID, laerno, pausemovetime, pos x, pos y, removetime, thang x, thang y, shader, sprpriority, time, vel x, vel y

**Kiểu trả về:**
int hoặc float

## <a name="new_fightscreenstate">FightScreenState</a>

Cho phép kiểm tra xem màn hình chiến đấu có hiển thị màn hình cụ thể hay không.

**Cú pháp:**
FightScreenState(param)

**Đối số:**
param
Các tham số để kiểm tra. Xem chi tiết

**Chi tiết:**
* `fightdisplay`: Trở lại đúng nếu cuộc gọi chiến đang được hiển thị. (bool)
* `kodisplay`: Trở lại đúng nếu màn hình KO đang được hiển thị
* `rounddisplay`: Trả lại đúng nếu màn hình số tròn được hiển thị
* `windisplay`: Trả lại đúng nếu màn hình công bố người chiến thắng được hiển thị

**Ví dụ:**
```ini
trigger1 = FightScreenState(rounddisplay) = 1
trigger2 = FightScreenState(fightdisplay) = 1
```

## <a name="new_fightscreenvar">FightScreenVar</a>

Cung cấp thông tin về màn hình chiến đấu (thường được gọi là "bàn sống").

**Cú pháp:**
FightScreenVar ((param_name)

**Đối số:**
param_name
Tên của tham số để kiểm tra.
info.author, info.localcoord.x, info.localcoord.y, info.name, round.ctrl.time, round.over.hittime, round.over.time, round.over.waittime, round.over.wintime, round.slow.time, round.start.waittime, round.callfight.time, time.framespercount

Hãy tham khảo tài liệu lifebar và ví dụ về chức năng của mỗi lập luận.

**Ví dụ:**
```ini
trigger1 = FightScreenVar(Info.Name) = "Some lifebar"
trigger1 = FightScreenVar(Info.LocalCoord.X) = 1280
trigger1 = Time > FightScreenVar(Round.Ctrl.Time)
```

### <a name="new_fightscreenvar_string">String return</a> (nightly build only)

`info.name` và `info.author` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The lifebar name is %s"; params: fightScreenVar(info.name)}
```

## <a name="new_fighttime">FightTime</a>

Trả lại số lượng gạch từ khi bắt đầu cuộc chiến thực tế.

**Cú pháp:**
Thời gian chiến đấu

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = FightTime > 600
```

## <a name="new_firstattack">FirstAttack</a>

Trả lại 1 nếu nhân vật này đã hạ cánh cuộc tấn công đầu tiên (trước bất kỳ đối thủ hoặc đối tác đội nào) trong vòng hiện tại. Nếu không trả lại 0.

**Cú pháp:**
Nhận động đầu tiên

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = FirstAttack
```

## <a name="new_float">Float (math)</a>

Chuyển đổi lập luận đánh giá từ loại int thành kiểu float.

**Cú pháp:**
Float(exp)

**Đối số:**
exp
Phản ứng

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
fvar(10) = Float(Life) / LifeMax
```

## <a name="new_gamemode">GameMode</a>

Khôi phục chế độ trò chơi hiện tại.

**Cú pháp:**
GameMode [oper] "tên"

**Đối số:**
[Câu thuẫn]
=, != (các nhà khai thác khác không hợp lệ)

"tên" (string)
Tên để so sánh.

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = GameMode = "arcade"
```

Các chế độ chơi sau đây có thể được phát hiện theo mặc định:
- arcade
- tiền thưởng
- bossrush
- người thách thức
- demo
- chiến đấu tự do
- netplay survivalcoop
- netplayteamcoop
- netplayverse
- randomtest
- sống sót
- survivabilitycoop
- teamcoop
- tấn công thời gian
- đào tạo
- đối với
- tương đối với
- xem

trigger cũng có thể được sử dụng để phát hiện [story mode arc](Lua.md#arcs) và các chế độ được thêm qua [các mô-đun bên ngoài](Lua.md#modules).

### <a name="new_gamemode_string">String return</a> (nightly build only)

`GameMode` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The game mode is %s"; params: gameMode}
```

## <a name="new_gameoption">GameOption</a>

Cho phép kiểm tra các tùy chọn trò chơi khác nhau như được định nghĩa trong config.ini (TBD)
Hãy nhớ rằng cho đến khi hỗ trợ dây được thêm vào engine, chỉ có giá trị số hữu ích để trả lại.

**Cú pháp:**
GameOption

**Đối số:**
param_name
Tên của biến để kiểm tra.

**Kiểu trả về:**
biến

**Ví dụ:**
```ini
trigger1 = GameOption(sound.wavchannels) = 32
```

## <a name="new_gamevar">GameVar</a>

Cho phép kiểm tra một số biến hệ thống thường không biện minh cho việc có các kích hoạt riêng của họ.

**Cú pháp:**
GameVar(param)

**Đối số:**
param
Các tham số để kiểm tra. Xem chi tiết

**Chi tiết:**
* `introtime`: Trả lại bộ đồng hồ nội bộ điều khiển màn hình trước trận đấu
* `outrotime`: Khôi phục bộ đồng hồ nội bộ điều khiển màn hình sau trận chiến
* `pausetime`: Trả lại thời gian mà trò chơi đang dưới ảnh hưởng của `Pause`
* `slowtime`: Trả lại thời gian mà trò chơi đang bị ảnh hưởng bởi sự chậm lại của KO
* `superpausetime`: Trả lại thời gian mà trò chơi đang dưới ảnh hưởng của `SuperPause`
* `persistrounds`: Cứ trả lại `1` nếu lá cờ liên tục được kích hoạt
* `persistlife`: Trả về `1` nếu lá cờ tồn tại cuộc sống hoạt động
* `persistmusic`: Trả `1` nếu âm nhạc vẫn giữ cờ hoạt động
* `hidebars`: Trả về `1` nếu lá cờ của thanh ẩn đang hoạt động

**Ví dụ:**
```ini
trigger1 = GameVar(superpausetime) = 0
trigger2 = GameVar(introtime) = FightScreenVar(round.ctrl.time)
```

## <a name="new_groundangle">GroundAngle</a>

Trả lại góc, bằng độ, của nền tảng đạn tên lửa mà người chơi đang đứng trên, và 0 khi người chơi không ở trên một.
Hiện tại không có tham số điều khiển trạng thái nào đặt góc nền tảng, vì vậy trigger này trả về 0.

**Cú pháp:**
Đường độ đất

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = GroundAngle != 0
```

## <a name="new_groundlevel">GroundLevel</a>

Trả về mức độ mặt đất của nhân vật, thường là 0 nhưng có thể được thay đổi qua [Tỷ lệ giảm giá](State-controllers-(new).md#new_groundleveloffset).

**Cú pháp:**
Tỷ lệ cấp

**Đối số:**
không có

**Kiểu trả về:**
số thực

## <a name="new_guardbreak">GuardBreak</a>

Trả lại 1 nếu ký tự là dưới [phá vỡ bảo vệ](Miscellaneous-info.md#guardbreak) (được chỉ định bởi [GuardBreakSet](State-controllers-(new).md#new_guardbreakset) sctrl).

**Cú pháp:**
GuardBreak

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = !GuardBreak
```

## <a name="new_guardcount">GuardCount</a>

Nhận lại số lượng các vụ tấn công hiện tại được bảo vệ.

**Cú pháp:**
GuardCount

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = GuardCount >= 2
```

## <a name="new_guardpoints">GuardPoints</a>

Trả lại số tiền của [điểm bảo vệ](Character-features.md#guardpoints) người chơi đã.

**Cú pháp:**
GuardPoints

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = GuardPoints = 0
```

## <a name="new_guardpointsmax">GuardPointsMax</a>

Trả lại số lượng tối đa của [điểm bảo vệ](Character-features.md#guardpoints) người chơi có thể có. Đây thường là cùng một giá trị với LifeMax (có thể điều chỉnh trong phần CNS `[Data]` của nhân vật).

**Cú pháp:**
GuardPointsMax

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = GuardPoints < GuardPointsMax / 2
```

## <a name="new_helperindexexist">HelperIndexExist(n)</a>

Trả lại 1 nếu người hỗ trợ của một người chơi với số chỉ số được chỉ định tồn tại, hoặc 0 nếu không.

**Ví dụ:**
```ini
trigger1 = HelperIndexExist(5)
trigger1 = HelperIndex(5),time > 0
```

## <a name="new_helpername">HelperName</a>

Trả lại tên trợ lý (được gán qua tham số tên trợ lý, mặc định là "\<parent\>'s helper" nếu không được gán một tên độc đáo).

**Cú pháp:**
HelperName [oper] "name"

**Đối số:**
[Câu thuẫn]
=, != (các nhà khai thác khác không hợp lệ)

"tên" (string)
Tên để so sánh.

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = HelperName = "Fireball"
```

### <a name="new_helpername_string">String return</a> (nightly build only)

`HelperName` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The helper name is %s"; params: helperName}
```

## <a name="new_helpervar">HelperVar</a>

Trả lại các thuộc tính độc đáo của một trợ lý. Nếu được gọi từ một trình phát gốc, trả lại luôn không hợp lệ.

**Cú pháp:**
helpervar(param)

**Đối số:**
param
Các tham số để kiểm tra. Xem chi tiết

**Kiểu trả về:**
Có thể thay đổi, xem chi tiết

**Chi tiết:**
* `clsnproxy`: Trả lại clsnproxy `ID` tham số (bool)
* `helpertype`: trả lại tham số `helpertype` như một int. trả lại 1 cho `normal`, 2 cho `player` và 3 cho `projectile` (int)
* `ID`: trả lại tham số `ID` (int)
* `keyctrl`: trả lại các tham số `keyctrl` (bool)
* `ownclsnscale`: trả lại các tham số `ownclsnscale` (bool)
* `ownpal`: trả lại các tham số `ownpal` (bool)
* `preserve`: trả lại các tham số `preserve` (bool)

**Ví dụ:**
```ini
trigger1 = Helper(1000), HelperVar(keyctrl)
```

## <a name="new_hitbyattr">HitByAttr</a>

Kiểm tra xem người chơi có thể bị tấn công bằng thuộc tính được chỉ định không.
Xem cũng tài liệu cho tham số `attr` trong `HitDef` cũng như `HitDefAttr`.

**Cú pháp:**
HitByAttr(vạch1, vạch2)

**Đối số:**
cờ1
Lập quốc gia.

cờ2
Lái cờ kiểu tấn công.

**Kiểu trả về:**
boolean int (1 hoặc 0)

Lưu ý: Bởi vì `HitBy` và `NotHitBy` thường chỉ kéo dài một khung hình, lệnh xử lý người chơi có thể có ảnh hưởng lớn đến sự trở lại của trigger này.

**Ví dụ:**
```ini
trigger1 = HitByAttr(S, NT); Returns true if the player can be hit by standing throws
```

## <a name="new_hitdefvar">HitDefVar</a>

Trả lại thông tin về người chơi hiện đang hoạt động HitDef hoặc ReversalDefCác định dạng tham số là giống như trong `HitDef` nhà kiểm soát nhà nước.
Lưu ý: Khi người chơi không có hoạt động HitDef hoặc ReversalDef, cái này trigger sẽ trả lại các giá trị mặc định của mỗi tham số HitDef hoặc ReversalDef hoạt động đầu tiên với `HitDefAttr` hoặc `ReversalDefAttr`.

**Cú pháp:**
HitDefVar ((param)

**Đối số:**
param

Các tham số để kiểm tra.
Xem chi tiết

**Kiểu trả về:**
Có thể thay đổi, xem chi tiết

**Chi tiết:**
* `guard.dist.depth.bottom`: Trả lại khoảng cách bảo vệ trong trục z, bên dưới char
* `guard.dist.depth.top`: Trở lại khoảng cách bảo vệ trong trục z, trên trục char
* `guard.dist.height.bottom`: Trả lại khoảng cách bảo vệ trong trục y, dưới trục
* `guard.dist.height.top`: Trả lại khoảng cách bảo vệ trong trục y, trên trục char
* `guard.dist.width.back`: Trở lại khoảng cách bảo vệ trong trục x, phía sau xe
* `guard.dist.width.front`: Trở lại khoảng cách bảo vệ trong trục x, phía trước của char
* `guard.pausetime`: Trả lại giá trị đầu tiên của tham số `guard.pausetime` Hitdef (int)
* `guard.sparkno`: Số hoạt hình phát sáng bảo vệ (int)
* `guard.shaketime`: Trả lại giá trị thứ hai của tham số `guard.pausetime` của Hitdef (int)
* `guarddamage`: Trả lại giá trị thứ hai của tham số `damage` của Hitdef (int)
* `guardflag`: Kiểm tra xem các lá cờ được chỉ định có tồn tại trong Hitdef `guardflag`. Đấu hiệu hợp lệ `HLMAFDP+-` (bàn)
* `guardsound.group`: Khôi phục nhóm âm thanh bảo vệ (đáng giá đầu tiên) (int)
* `guardsound.number`: Trả lại số âm thanh bảo vệ (đáng giá thứ hai) (int)
* `hitdamage`: Trả lại giá trị đầu tiên của tham số `damage` Hitdef (int)
* `hitflag`: Kiểm tra xem các lá cờ được chỉ định có tồn tại trong Hitdef `hitflag`. Đấu hiệu hợp lệ `HLMAFDP+-` (bàn)
* `hitsound.group`: Trả lại nhóm âm thanh hit (điều trị đầu tiên) (int)
* `hitsound.number`: Trả lại số âm thanh hit (đáng giá thứ hai) (int)
* `id`: Trả lại các tham số `id` của Hitdef (int)
* `p1stateno`: Trả lại các tham số `p1stateno` của Hitdef (int)
* `p2stateno`: Trả lại các tham số `p2stateno` của Hitdef (int)
* `pausetime`: Trả lại giá trị đầu tiên của tham số `pausetime` Hitdef (int)
* `priority`: Trả lại giá trị đầu tiên của tham số `priority` Hitdef (int)
* `shaketime`: Trả lại giá trị thứ hai của tham số `pausetime` của Hitdef (int)
* `sparkno`: Trả lại số hoạt hình phát (int)
* `sparkx`: Trả lại thành phần X của tham số `sparkxy` của Hitdef (bơm)
* `sparky`: Trả lại thành phần Y của tham số `sparkxy` của Hitdef (bơm)
* `xaccel`: Trả lại các tham số `xaccel` của Hitdef (bơm)
* `yaccel`: Trả lại các tham số `yaccel` của Hitdef (bơm)
* `zaccel`: Trả lại các tham số `zaccel` của Hitdef (bơm)
* `ground.velocity.x`: Trả lại thành phần X của tham số `ground.velocity` của Hitdef (bơm)
* `ground.velocity.y`: Trả lại thành phần Y của tham số `ground.velocity` của Hitdef (bơm)
* `ground.velocity.z`: Trả lại thành phần Z của tham số `ground.velocity` của Hitdef (bơm)
* `air.velocity.x`: Trả lại thành phần X của tham số `air.velocity` của Hitdef (bơm)
* `air.velocity.y`: Trả lại thành phần Y của tham số `air.velocity` của Hitdef (bơm)
* `air.velocity.z`: Trả lại thành phần Z của tham số `air.velocity` của Hitdef (bơm)
* `down.velocity.x`: Trả lại thành phần X của tham số `down.velocity` của Hitdef (bơm)
* `down.velocity.y`: Trả lại thành phần Y của tham số `down.velocity` của Hitdef (bơm)
* `down.velocity.z`: Trả lại thành phần Z của tham số `down.velocity` của Hitdef (bơm)
* `guard.velocity.x`: Trả lại thành phần X của tham số `guard.velocity` của Hitdef (bơm)
* `guard.velocity.y`: Trả lại thành phần Y của tham số `guard.velocity` của Hitdef (bơm)
* `guard.velocity.z`: Trả lại thành phần Z của tham số `guard.velocity` của Hitdef (bơm)
* `airguard.velocity.x`: Trả lại thành phần X của tham số `airguard.velocity` của Hitdef (bơm)
* `airguard.velocity.y`: Trả lại thành phần Y của tham số `airguard.velocity` của Hitdef (bơm)
* `airguard.velocity.z`: Trả lại thành phần Z của tham số `airguard.velocity` của Hitdef (bơm)
* `ground.cornerpush.veloff`: Trả lại các tham số `ground.cornerpush.veloff` của Hitdef (bơm)
* `air.cornerpush.veloff`: Trả lại các tham số `air.cornerpush.veloff` của Hitdef (bơm)
* `down.cornerpush.veloff`: Trả lại các tham số `down.cornerpush.veloff` của Hitdef (bơm)
* `guard.cornerpush.veloff`: Trả lại các tham số `guard.cornerpush.veloff` của Hitdef (bơm)
* `airguard.cornerpush.veloff`: Trả lại các tham số `airguard.cornerpush.veloff` của Hitdef (bơm)
* `fall.velocity.x`: Trả lại thành phần X của tham số `fall.velocity` của Hitdef (bơm)
* `fall.velocity.y`: Trả lại thành phần Y của tham số `fall.velocity` của Hitdef (bơm)
* `fall.velocity.z`: Trả lại thành phần Z của tham số `fall.velocity` của Hitdef (bơm)

**Lưu ý:**
* `guardflag` và `hitflag` không chỉ đơn giản là một đọc trực tiếp của các tham số Hitdef `HitDefVar(guardflag) = L` trở lại đúng liệu cờ bảo vệ của Hitdef là `L`, `M` hoặc `MA` ví dụ.

**Ví dụ:**
```ini
trigger1 = HitDefVar(hitdamage) >= 100
trigger2 = P2, HitDefVar(guardflag) = L; attack can be blocked crouching
trigger3 = P2, HitDefVar(guardflag) != H; attack cannot be blocked standing
```

### <a name="new_hitdefvar_string">String return</a> (nightly build only)

Khi sử dụng khỏa thân, `guardflag` và `hitflag` trả lại một chuỗi cờ dưới dạng `"HAD-"`.

```go
displayToClipboard{text: "The guardflag is %s"; params: hitDefVar(guardflag)}
```

## <a name="new_hitoverridden">HitOverridden</a>

Khôi phục 1 trong khung trong đó người chơi đã vượt qua hành vi mặc định của nó thông qua điều khiển trạng thái HitOverride. Nếu không trả lại 0.

**Cú pháp:**
HitOverridden

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = HitOverridden
```

## <a name="new_ikemenversion">IkemenVersion</a>

Trả lại một thành phần của phiên bản Ikemen của nhân vật như một số nguyên.

**Cú pháp:**
IkemenVersion ((param_name)

**Đối số:**
param_name
Các thành phần phiên bản để trả lại.
Tối cao, nhỏ, Patch

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = IkemenVersion(major) = 0 && IkemenVersion(minor) = 98 && IkemenVersion(patch) = 2
````

## <a name="new_incustomanim">InCustomAnim</a>

Trả lại 1 nếu nhân vật trong một hoạt hình tùy chỉnh, chẳng hạn như khi `ChangeAnim2` được sử dụng trong trạng thái tùy chỉnh.

**Cú pháp:**
InCustomAnim

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = InCustomAnim
```

## <a name="new_incustomstate">InCustomState</a>

Trả lại 1 nếu nhân vật ở trạng thái tùy chỉnh (được gửi vào trạng thái của người chơi khác).

**Cú pháp:**
InCustomState

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = InCustomState
```


## <a name="new_index">Index</a>

Trả lại chỉ số của người chơi như một số nguyên [PlayerIndex](Triggers-(new).md#redirection_playerindex).


## <a name="new_indialogue">InDialogue</a>

Lập lại 1 trong cuộc đối thoại đang diễn ra được khởi xướng bởi [Đối thoại](State-controllers-(new).md#new_dialogue) nhà kiểm soát nhà nước.

**Cú pháp:**
InDialogue

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = InDialogue
```


## <a name="new_inputtime">InputTime</a>

Trả lại số khung kể từ khi một nút nhất định đã được nhấn hoặc phát hành. Một số tích cực có nghĩa là nút đang được giữ, trong khi một số tiêu cực có nghĩa là nó đã được phát hành. Đối với người chơi không có `keyctrl`, nó trả về 0.

Thời gian này tiến lên bất kể người chơi bị tạm dừng.

**Cú pháp:**
InputTime (tấm)

**Đối số:**
nút
nút để kiểm tra giá trị hợp lệ là:
B, F, D, U, a, b, c, x, y, z, s, d, w, m, L, R
Đây là bốn đầu vào hướng chính (B, F, D, U); sáu nút tấn công (a, b, c, x, y, z); bắt đầu (s); hai nút attack/tag mới (d, w); nút select/back/menu (m); và đầu vào hướng left/right tuyệt đối (L, R).

**Ví dụ:**
```ini
trigger1 = InputTime(F) > 0; forward is being held
trigger2 = InputTime(U) < 0; up is not being held
trigger3 = InputTime(a) = 1; a was just pressed
trigger4 = InputTime(b) = 30; b has been held for 30 frames
trigger5 = InputTime(c) = -40; c was released 40 frames ago
```


## <a name="new_inrunstate">InRunState</a> (nightly build only)

Trả lại 1 nếu trạng thái hiện tại đang được thực hiện bởi kiểm soát viên `RunState`.

**Cú pháp:**
Trong trạng thái

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
if !inRunState{
    playSnd{...}
}
```


## <a name="new_IntroState">IntroState</a>

Trả lại số trạng thái giới thiệu hiện tại:
0: Không áp dụng, hoặc người chơi đã đạt được ctrl sau khi "quả chiến!"
1: Pre-intro (RoundState = 0)
2: Intros của người chơi (RoundState = 1)
3: Thông báo chung
4: Cuộc chiến được gọi

**Cú pháp:**
Nội địa

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = IntroState = 3
```

## <a name="new_isasserted">IsAsserted</a>

Trả lại 1 nếu nhân vật đã xác định AssertSpecial kiểm soát trạng thái cờ khẳng định. Các cờ ảnh hưởng đến tất cả các nhân vật cùng một lúc không cần phải được khẳng định trực tiếp bởi nhân vật để được phát hiện.

**Cú pháp:**
Được khẳng địnhflag_name)

**Đối số:**
flag_name
Tên của lá cờ kiểm soát viên AssertSpecial để kiểm tra (trống).

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = IsAsserted(noBG)
```

## <a name="new_isclsnproxy">IsClsnProxy</a>

Trở lại nếu người trợ giúp là một [Clsn Proxy](State-controllers-(changed).md#changed_helper_clsnproxy).

**Cú pháp:**
IsClsnProxy

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = IsClsnProxy
```

## <a name="new_ishost">IsHost</a>

Trở về nếu người chơi là chủ nhà trong trận đấu trực tuyến.

**Cú pháp:**
IsHost

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = IsHost
```

## <a name="new_jugglepoints">JugglePoints</a>

Trả lại các điểm hành lang còn lại giữa người chơi và một người chơi khác với ID được chỉ định. Nếu ID được chỉ định chưa là mục tiêu của người chơi đầu tiên, trigger sẽ đơn giản trả lại các điểm hành lang tối đa.

**Cú pháp:**
JugglePoints ((exprn)

**Đối số:**
bơm
Một biểu hiện đánh giá cho một người chơi số ID (int).

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = JugglePoints(EnemyNear, ID) < 10
```

## <a name="new_lastplayerid">LastPlayerID</a>

Trả lại số ID của người chơi hoặc trợ lý cuối cùng sinh ra.

**Cú pháp:**
LastPlayerID

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = PlayerID(LastPlayerID), HitDefAttr = SCA, AP
```

## <a name="new_layerno">LayerNo</a>

Trả lại số lớp mà nhân vật hiện đang được vẽ trên.

**Cú pháp:**
LayerNo

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = LayerNo = -1
```

## <a name="new_lerp">Lerp (Math)</a>

Interpolation tuyến tính: lấy ba lập luận, và trả lại một số giữa hai lập luận được chỉ định ở một sự gia tăng cụ thể.

**Cú pháp:**
(a,b,tương đương)

**Đối số:**
a
Tức là 1

b
Khả năng 2

số lượng ((Phạm vi bay 0-1)
Khả năng 3

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Lerp(0, 100, 0.5) = 50
```

## <a name="new_localcoord">LocalCoord</a>

Trả lại nhân vật của `localcoord` như một con tàu nổi trigger trả lại một giá trị liên tục ngay cả khi người chơi đang ở trạng thái tùy chỉnh.

**Cú pháp:**
LocalCoord [phụ thể]

**Đối số:**
[Phần]
X, Y

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = LocalCoord X < Enemy, LocalCoord Y
```


## <a name="new_map">Map</a>

Trả lại giá trị của bản đồ của người chơi với tên được chỉ định. Trả lại 0 nếu bản đồ đó chưa được thiết lập.

Lưu ý: Trong việc xây dựng mỗi đêm, bản đồ hiện nay được tự động gõ thay vì bị khóa vào kiểu nổi.

**Cú pháp:**
Bản đồ (tên)
Bản đồ, tên, chỉ số (nightly build only)

**Đối số:**
tên
Tên của bản đồ

index (int) (tự chọn) (nightly build only)
Chỉ số mục nhập bản đồ. Điều này cho phép một tên bản đồ duy nhất hoạt động như một mảng.
Index `0` giống như không có index, vì vậy `Map(foo, 0)` cũng giống như `Map(foo)`.

**Kiểu trả về:**
float (tự xây dựng ổn định)
int, float hoặc string (tự tạo mỗi đêm)

**Ví dụ:**
```ini
trigger1 = Map(age) >= 18
trigger1 = Map(ifelse(random < 500, "foo", "bar")) := "word"; nightly build only
trigger1 = Map(inventory, 2) = 5; nightly build only
```


## <a name="new_max">Max (math)</a>

Lấy hai lập luận, và trả lại số có giá trị cao nhất.

**Cú pháp:**
Max(exp1,exp2)

**Đối số:**
exp1
Tức là 1

exp2
Khả năng 2

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Max(var(3), 10)
```

## <a name="new_memberno">MemberNo</a>

Trả lại vị trí thành viên nhóm của nhân vật. Lãnh đạo nhóm là 1, trong khi các đối tác nhận được số liên tiếp. Trong chế độ Tag giá trị này là động.

**Cú pháp:**
Thành viên

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = MemberNo = 1
```

## <a name="new_min">Min (math)</a>

Lấy hai lập luận, và trả lại số có giá trị thấp nhất.

**Cú pháp:**
Min(exp1,exp2)

**Đối số:**
exp1
Tức là 1

exp2
Khả năng 2

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Min(var(3), 10)
```

## <a name="new_motifstate">MotifState</a>

Cho phép lấy lại liệu chuỗi sau vòng được chỉ định có hoạt động hay không.

**Cú pháp:**
MotifState(pharameter)

**Đối số:**
tham số
Tên của trạng thái engine để kiểm tra. giá trị hợp lệ là:
challenger, màn hình liên tục, continuyes, continueno, demo, đối thoại, menu, màn hình victoryscreen, màn hình thắng, hiscore

**Kiểu trả về:**
boolean int (1 hoặc 0)

## <a name="new_motifvar">MotifVar</a>

Cho phép kiểm tra các tùy chọn screenpack khác nhau như được định nghĩa trong system.def (TBD)
Hãy nhớ rằng cho đến khi hỗ trợ dây được thêm vào engine, chỉ có giá trị số hữu ích để trả lại.

**Cú pháp:**
MotifVar

**Đối số:**
param_name
Tên của biến để kiểm tra.

**Kiểu trả về:**
biến

**Ví dụ:**
```ini
trigger1 = MotifVar(info.mugenversion) >= 1
```

## <a name="new_movecountered">MoveCountered</a>

Cái này trigger moveCountered trả lại 1 khi tiếp xúc với cuộc tấn công, tại khung chính xác mà p1 gián đoạn cuộc tấn công p2 (sự thật cho 1 khung, ngay cả khi cả hai đều P1 và P2 sau khi tiếp xúc, giá trị trả lại của MoveCountered sẽ tăng 1 cho mỗi lần đánh game P1 không dừng lại. nó sẽ đưa ra 0 nếu không `MoveContact` trigger để biết thêm thông tin.

**Cú pháp:**
Động tác

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = MoveCountered = 1
```

## <a name="new_movehitvar">MoveHitVar</a>

Tương tự như `GetHitVar`, trigger này cho phép lấy lại thông tin về cú đánh cuối cùng của người chơi.
trigger này sẽ hoạt động ngay cả khi vụ tấn công đó không có `target`.

**Cú pháp:**
MoveHitVar ((pharameter)

**Đối số:**
tham số
Tên của tham số hit để kiểm tra.
cornerpush.veloff, frame, overridden, playerid, playerno, sparkx, Sparky, uniqhit

**Kiểu trả về:**
Có thể thay đổi, xem chi tiết

**Chi tiết:**
* `cornerpush.veloff`: Trả lại chuyển đổi tốc độ được lưu trữ được sử dụng để đẩy góc
* `frame`: Trả lại đúng chỉ trong cùng khung mà người chơi kết nối một cuộc tấn công
* `overridden`: Trở lại đúng nếu hit cuối cùng gặp phải một HitOverride. (bàn)
* `playerid`: ID trở về của người chơi cuối cùng bị HitDef đánh
* `playerno`: trả lại số người chơi của người chơi cuối cùng bị đánh bởi HitDef
* `power`: Trả lại sức mạnh mà người chơi đã đạt được hoặc mất từ cú đánh cuối cùng
* `sparkx`: Trả lại sự thay đổi ngang của các hitparks được tạo ra bởi Hitdef
* `sparky`: Trả lại sự thay đổi thẳng đứng của các hitparks được tạo ra bởi Hitdef
* `uniqhit`: Trả lại số người chơi mà HitDef kết nối cuối cùng với

**Lưu ý:**
* Không giống như `MoveHit`, `MoveHitVar(frame)` cập nhật trong một hitpause.
* `MoveHitVar(sparkx)` và `MoveHitVar(sparky)` bị trục xuất tương đối với vị trí của người chơi tấn công.

**Ví dụ:**
```ini
[State FX]
type = explod
trigger1 = MoveHit = 1
trigger1 = MoveHitVar(Frame) = 1
postype = p1
pos = MoveHitVar(SparkX), MoveHitVar(SparkY)
```

## <a name="new_mugenversion">MugenVersion</a>

Trả lại một thành phần của phiên bản Mugen của nhân vật như một số nguyên.

Các nhân vật có phiên bản Ikemen được coi là Mugen 1.1, bất kể giá trị được chỉ định trong tệp DEF.

**Cú pháp:**
MugenVersion ((param_name)

**Đối số:**
param_name
Các thành phần phiên bản để trả lại.
Tướng, Trẻ

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = MugenVersion(major) = 1 && MugenVersion(minor) = 1
````

## <a name="new_numplayer">NumPlayer</a>

Trả lại tổng số người chơi (bao gồm các trợ lý, chars gắn, vv) hiện có trong game.

**Ví dụ:**
```ini
trigger1 = NumPlayer > 5
```

## <a name="new_numstagebg">NumStageBG</a>

Trả lại số các yếu tố BG trong giai đoạn có ID được chỉ định. Nếu không sử dụng lập luận ID, hoặc nếu ID là -1, nó trả lại tổng số.

**Cú pháp:**
1. NumStageBG
2. NumStageBG(ID)

**Đối số:**
ID
Khả năng đánh giá đến một số ID (int)

**Kiểu trả về:**
int

**Ví dụ:**
```go
if numStageBG > 0 {
	for i = 0; numStageBG(-1) - 1; 1 {
		modifyStageBG{
			ID: -1;
			index: $i;
			pos.x: randomRange(-10, 10);
			pos.y: randomRange(-10, 10);
		}
	}
}
```

## <a name="new_numtext">NumText</a>

Cái này trigger mất một ID số như một lập luận tùy chọn ID số được bỏ qua, NumText trả lại số văn bản thuộc sở hữu của người chơi ID số được bao gồm, sau đó NumText trả lại số văn bản với đó ID số thuộc sở hữu của người chơi ID số phải lớn hơn -1 ID số -1 hoặc ít hơn sẽ cho cùng một hành vi như nếu ID số được bỏ qua.

**Cú pháp:**
1.Thông văn
2.NumText ((exprn)

**Đối số:**
bơm
Khả năng đánh giá đến một số ID (int)

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = NumText >= 2
trigger1 = NumText(1234) >= 2
```

## <a name="new_offset">Offset</a>

Trả lại giá trị của x,y offset của người chơi được áp dụng với OffSet sctrl.

**Cú pháp:**
Nguyên lý OffSet

**Đối số:**
x, y

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = OffSet x > 100 && OffSet y > 50
```

## <a name="new_OutroState">OutroState</a>

Trả lại số trạng thái outro hiện tại:
0: Không áp dụng
1: Người trả tiền vẫn có thể hành động, cho phép một KO đôi có thể
2: Người chơi vẫn có quyền kiểm soát, nhưng kết quả trận đấu không thể được thay đổi nữa
3: Người chơi mất quyền kiểm soát, nhưng vòng vẫn chưa vào trạng thái chiến thắng
4: Người chơi thắng
5: Round over (bắt đầu từ khung cuối cùng của chuỗi RoundState và tiếp tục qua toàn bộ chuỗi sau vòng, có thể tách ra một cách riêng lẻ với [Nguyên nhân](Triggers-(new).md#motifstate) trigger)

**Cú pháp:**
Tiểu bang

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = OutroState = 3
```

## <a name="new_pxname">P5Name, P6Name, P7Name, P8Name</a>

Tương tự như P1Name-P4Name, ngoại trừ những người này trả lại tên của các thành viên khác trong nhóm, nếu có mặt. Nếu không có đối thủ như vậy, thì nó trả về 0 bất kể tên nào được chỉ định.

**Cú pháp:**
PXName [oper] "name"

**Đối số:**
[Câu thuẫn]
=, != (các nhà khai thác khác không hợp lệ)

"tên" (string)
Tên để so sánh.

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = P5Name = "Kumquat"
```

### <a name="new_pxname_string">String return</a> (nightly build only)

`P5Name` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The team member's name is %s"; params: p5Name}
```

## <a name="new_palfxvar">PalFXVar</a>

[TODO] Cung cấp thông tin về người chơi, nền hoặc toàn cầu ("tất cả") PalFX. Các tham số được chấp nhận:

thời gian
add.r, add.g, add.b
mul.r, mul.g, mul.b
màu sắc, màu sắc, cuộn, ngược, trộn ngược
bg.time
bg.add.r, bg.add.g, bg.add.b
bg.mul.r, bg.mul.g, bg.mul.b
bg.color, bg.hue, bg.scroll, bg.invertall
all.time
all.add.r, all.add.g, all.add.b
all.mul.r, all.mul.g, all.mul.b
all.color, all.hue, all.scroll, all.invertall, all.invertblend

`scroll`, `bg.scroll` và `all.scroll` chỉ làm việc mỗi đêm.

**Ví dụ:**
```ini
trigger1 = PalFXVar(add.r) != 0
  ;triggers when red has been added to the player via PalFX
```

## <a name="new_parentexist">ParentExist</a>

Trở lại đúng nếu cha mẹ của người giúp đỡ vẫn có mặt trong trò chơi.

**Ví dụ:**
```
if parentExist {
    bindToParent{}
}
```

## <a name="new_pausetime">PauseTime</a>

Trả lại thời gian cho đến khi hiệu ứng Pause and/or SuperPause hoạt động hết hạn (nhà nào kéo dài hơn). Giá trị không phải 0 chỉ được trả lại sau khi tham số thời gian chuyển động của các sctrl này hết hạn (player không thể di chuyển nữa).

Thông thường các trạng thái không chạy trong pause và superpause, vì vậy trigger này sẽ chỉ hoạt động khi được sử dụng trong một trạng thái đặc biệt của -4, mà bỏ qua các bộ điều khiển trạng thái này.

**Cú pháp:**
PauseTime

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = PauseTime = 0
  ;triggers when the player's movement is not paused by Pause/SuperPause sctrls.
```

## <a name="new_physics">Physics</a>

Trả lại kiểu vật lý của người chơi. Hãy xem phần về StateDef trong tài liệu CNS để biết thêm chi tiết về vật lý.

**Cú pháp:**
Vật lý physics_type

**Đối số:**
[Câu thuẫn]
=, != (các nhà khai thác khác không hợp lệ)

physics_type (trừng)
S, C, A, N *(đứng, cúi, không khí, không có gì) *

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = Physics != A
```

### <a name="new_physics_string">String return</a> (nightly build only)

Một so sánh không còn bắt buộc nữa. Khi được sử dụng trần truồng, `Physics` trả lại một chuỗi kiểu vật lý dưới dạng `"S"`.

```go
displayToClipboard{text: "The physics type is %s"; params: physics}
```

## <a name="new_playerindexexist">PlayerIndexExist(n)</a>

Trả lại 1 nếu một người chơi có số chỉ số được chỉ định tồn tại, 0 nếu không [PlayerIndex](Triggers-(new).md#redirection_playerindex).

**Ví dụ:**
```ini
trigger1 = PlayerIndexExist(2)
```

## <a name="new_playerno">PlayerNo</a>

Trả lại số người chơi của nhân vật. Người chơi 1 bên sử dụng số lẻ (1, 3, 5, 7), người chơi 2 bên số ngay (2, 4, 6, 8) [Thêm Char](Stage-features.md#new_info_attachedchar) sử dụng số ngoài phạm vi tối đa của người chơi (9).

**Cú pháp:**
PlayerNo

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = PlayerNo < 3
```

## <a name="new_playernoexist">PlayerNoExist</a>

Đánh giá liệu số người chơi được chỉ định hiện đang được sử dụng.

**Cú pháp:**
Người chơi không tồn tại (player_number)

**Đối số:**
player_number
Một biểu thức đánh giá cho số người chơi để kiểm tra (int)

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = PlayerNoExist(3); Returns true if there's a player number 3
trigger1 = Player(3), Alive
```

## <a name="new_prevanim">PrevAnim</a>

Trả lại số của bộ phim mà người chơi đã chơi cuối cùng.

**Ví dụ:**

**Cú pháp:**
PreviousTình ảnh

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = PrevAnim = 200
```

## <a name="new_prevmovetype">PrevMoveType</a>

Trả lại MoveType mà người chơi đã vào cuối cùng.

**Ví dụ:**

**Cú pháp:**
PrevMoveType

**Đối số:**
[Câu thuẫn]
=, != (các nhà khai thác khác không hợp lệ)

move_type
move_type để so sánh với: A, I, H (Tình ảnh tấn công, vô hiệu và GetHit tương ứng)

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = PrevMoveType = H
```

### <a name="new_prevmovetype_string">String return</a> (nightly build only)

Một so sánh không còn bắt buộc nữa. Khi được sử dụng trần truồng, `PrevMoveType` trả lại một chuỗi kiểu chuyển động dưới dạng `"A"`.

```go
displayToClipboard{text: "The previous move type is %s"; params: prevMoveType}
```

## <a name="new_prevstatetype">PrevStateType</a>

Trả lại StateType mà người chơi đã vào cuối cùng.

**Ví dụ:**

**Cú pháp:**
PrevStateType

**Đối số:**
[Câu thuẫn]
=, != (các nhà khai thác khác không hợp lệ)

state_type
state_type để so sánh với: S, C, A, L (Sự đứng, Crouch, Air và Liedown tương ứng)

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = PrevStateType = C
```

### <a name="new_prevstatetype_string">String return</a> (nightly build only)

Một so sánh không còn bắt buộc nữa. Khi được sử dụng trần truồng, `PrevStateType` trả lại một chuỗi kiểu trạng thái dưới dạng `"S"`.

```go
displayToClipboard{text: "The previous state type is %s"; params: prevStateType}
```

## <a name="new_projclsnoverlap">ProjClsnOverlap</a>

Trở lại đúng nếu hộp va chạm của tên lửa (hoặc Clsn1 hoặc Clsn2) chồng chéo với hộp va chạm của người chơi khác.
trigger này sử dụng khả năng phát hiện va chạm nội bộ của Ikemen, vì vậy nó sẽ hoạt động ngay cả với các hộp góc và quy mô lại.
Nếu bạn muốn xác định một tên lửa với một projID cụ thể, tạo ra một quá trình vòng tròn kết hợp projID với ProjVar.

**Cú pháp:**
ProjClsnOverlap ((index, playerID, box_type)

**Đối số:**
chỉ số
Một số chỉ số dựa trên tất cả các tên lửa thuộc sở hữu của người chơi.
Chỉ số tương đương với chỉ số khi -1 được xác định cho ID trong ProjVar.

playerID
ID của người chơi để kiểm tra sự chồng chéo

box_type
Các giá trị hợp lệ là Clsn1, Clsn2, Size và Dummy (nightly build only)

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = ProjClsnOverlap(var(3), p2,ID, clsn2)
```

## <a name="new_projvar">ProjVar</a>

Trả lại tham số tên lửa được chỉ định. Sử dụng -1 để ID lặp lại trên tất cả các tên lửa.

**Cú pháp:**
ProjVar(id, index, param)

**Đối số:**
iD
Tức là 1

chỉ số
Khả năng 2

param
Các giá trị hợp lệ là acceler x, acceler y, góc, góc x, góc y, anim, animelem, animprefix (nightly build only), attr, drawpal.group, drawpal.index, guardflag, highbound, hitflag, laerno, lowbound, pausemovetime, pos x, pos y, projcancelanim, projedgebound, projhitanim, projhits, projID, projmisstime, projpriority, projremovetime, projremovetime, projremetime, projstagebound, remvelocity x, remvelocity y, scale x, scale y, shader, shadow r, shadow g, shadow b, sprypriority, teams yide, x, velmul velmul x, velmul y

**Kiểu trả về:**
int hoặc float

Lưu ý:
`attr`, `guardflag` và `hitflag` cần phải so sánh với những lá cờ nổi tiếng.

**Ví dụ:**
```ini
trigger1 = ProjVar(1000, 0, vel Y) > 0
trigger2 = ProjVar(2000, 0, attr) = SCA, HP
trigger3 = ProjVar(3000, 0, guardflag) = L
```

### <a name="new_projvar_string">String return</a> (nightly build only)

Một so sánh không còn bắt buộc nữa. Khi được sử dụng khỏa thân, `attr` trả lại một chuỗi attr dưới dạng `"SCA, NA"`, trong khi `guardflag` và `hitflag` trả lại một chuỗi cờ dưới dạng `"HAD-"`.

```go
displayToClipboard{text: "The attr is %s"; params: projVar(1000, 0, attr)}
```

## <a name="new_rad">Rad (Math)</a>

Chuyển đổi giá trị lập luận từ độ thành radian.

**Cú pháp:**
Rad(exp)

**Đối số:**
exp
Phản ứng

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Rad(Angle) > pi*0.5
```

## <a name="new_rand">RandomRange(math)</a>

Tạo ra các số nguyên giả ngẫu nhiên được phân phối một cách đồng đều giữa phạm vi được đưa ra (cả hai ranh giới bao gồm).

**Cú pháp:**
RandomRange ((nhiều hơn, nhiều hơn)

**Đối số:**
thấp hơn
Phạm vi thấp hơn (bao gồm)

trên
Phạm vi trên (bao gồm)

**Kiểu trả về:**
int

**Ví dụ:**
```ini
type = Explod
trigger1 = RandomRange(var(3), 666) > 100
pos = RandomRange(-300, 600), 0
```

## <a name="new_receiveddamage">ReceivedDamage</a>

Trả lại tổng thiệt hại do nhóm đối lập gây ra cho nhân vật này, trong combo đang diễn ra. Giá trị này là hợp lệ miễn là số lượng combo của nhóm đối lập ở trên 0, nếu không nó cũng sẽ trả về 0.

**Cú pháp:**
Được nhậnDamage

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = ReceivedDamage > (LifeMax / 10)
```

## <a name="new_receivedhits">ReceivedHits</a>

Trả lại tổng số lượt truy cập được thực hiện bởi nhóm đối lập với nhân vật này, trong combo hiện đang diễn ra. Không giống như GetHitVar ((hitcount), nó tính đến tất cả các lượt truy cập, bao gồm cả những người được áp dụng bởi HitAdd. Giá trị này là hợp lệ miễn là số lượng combo của nhóm đối lập vẫn ở trên 0, nếu không nó cũng sẽ trả về 0.

**Cú pháp:**
Nhận đượcHits

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = ReceivedHits > 10
```

## <a name="new_redlife">RedLife</a>

Trả lại số tiền của [cuộc sống đỏ](Miscellaneous-info.md#redlife) người chơi đã.

**Cú pháp:**
RedLife

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = RedLife = 0
```

## <a name="new_reversaldefattr">ReversalDefAttr</a>

Kiểm tra các tham số thuộc tính của người chơi hiện đang hoạt động ReversalDefNếu người chơi hiện không có một ReversalDef, thì không có tham số nào sẽ phù hợp AI để phát hiện một bộ đếm hoặc mã hóa điều gì đó xảy ra nếu nó tồn tại.

Lưu ý: ReversalDefAttr != value1, value2 hợp lý tương đương với !(ReversalDefAttr = value1, value2).

**Cú pháp:**
	Trở lạiDefAttr [oper] value1, value2

**Đối số:**
	[Câu thuẫn]
=, !=

	giá trị1
Một chuỗi có ít nhất một trong các chữ cái "S", "C" và "A" để đứng, cúi và tấn công không khí tương ứng. Ví dụ, "SA" là cho đứng và tấn công không khí.

	giá trị2
Một tập hợp chuỗi 2 ký tự, được tách ra bởi dấu ngoặc. Mỗi chuỗi 2 ký tự phải có hình thức được mô tả: ký tự đầu tiên là "N" cho "thông thường", "S" cho "đặc biệt", hoặc "H" cho "hyper". ký tự thứ hai phải là "A" cho "vụ tấn công" (một cuộc tấn công tấn công bình thường) hoặc "T" cho "để ném". Ví dụ, "NA, ST" là cho các cuộc tấn công bình thường và ném đặc biệt.

Giả sử thuộc tính của ReversalDefAttr của người chơi là:

arg1, arg2

sau đó điều kiện trigger chỉ được xác định là đúng nếu arg1 là một tiểu tập hợp của giá trị1, AND arg2 là một tiểu tập hợp của giá trị2.

**Kiểu trả về:**
 boolean int (1 hoặc 0)

**Điều kiện lỗi:**
 không có

**Ví dụ:**
```ini
trigger1 = ReversalDefAttr = A, HA
  Triggers when the player activates a ReversalDef with the following attributes:
    1. player will reverse an aerial attack
    2. player will reverse a hyper (super) attack

trigger1 = ReversalDefAttr = SC, NA, SA
  Triggers when the player activates a ReversalDef with the following attributes:
    1. player will reverse both standing and crouching attacks
    2. player will reverse both normal and special attacks
```

### <a name="new_reversaldefattr_string">String return</a> (nightly build only)

Một so sánh không còn bắt buộc nữa. Khi được sử dụng trần truồng, `ReversalDefAttr` trả lại một chuỗi attr dưới dạng `"SCA, NA"`.

```go
displayToClipboard{text: "The reversal attr is %s"; params: reversalDefAttr}
```

## <a name="new_round_math">Round (math)</a>

Trả lại giá trị tròn của `val` cho `precision` được chỉ định (tỷ số sau điểm thập phân). `precision` cũng có thể là âm hoặc không.

**Cú pháp:**
Round ((val, độ chính xác)

**Đối số:**
val
Khả năng đánh giá đến giá trị tròn.

độ chính xác
Khả năng đánh giá với số chữ số thập phân để tròn đến. Nếu độ chính xác là tích cực, tròn sẽ xảy ra sau điểm thập phân. Nếu độ chính xác là âm, tròn sẽ xảy ra trước điểm thập phân. Nếu giá trị tuyệt đối của độ chính xác lớn hơn hoặc bằng với số chữ số, kết quả tròn sẽ bằng 0.

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Round(var(3), -2) > 100
```

```ini
trigger1 = Round(1.0055, 3) ; returns 1.006
```

## <a name="new_roundswon">RoundsWon</a>

Trả lại tổng số vòng đội đã thắng trong trận đấu hiện tại.

[TODO]

## <a name="new_roundtime">RoundTime</a>

Trả lại số lượng tick kể từ khi round bắt đầu.

**Cú pháp:**
Thời gian quay

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = RoundTime > 600
```

## <a name="new_runorder">RunOrder</a>

Vào đầu mỗi khung, người chơi được sắp xếp thành một danh sách để xử lý mã dựa trên các hành động hiện tại của họ (xem [lệnh xử lý ký tự](Miscellaneous-info.md#character-processing-order)`RunOrder` trả lại vị trí của họ trong danh sách này như một số nguyên.

## <a name="new_scale">Scale</a>

Trả lại giá trị của thang đo vẽ của người chơi. `Scale X` và `Scale Y` đề cập đến thang đo được áp dụng bởi `AngleDraw`. `Scale Z` đề cập đến việc tái quy mô ảnh hưởng đến người chơi khi di chuyển trong không gian Z.

**Cú pháp:**
Nguyên lý quy mô

**Đối số:**
x, y, z

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Scale x > 2 && Scale y > 1
```

## <a name="new_score">Score</a>

Trả lại điểm số được thu được trong vòng này bởi tất cả các thành viên của đội.

**Cú pháp:**
Điểm số

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = Score > 10000
```

## <a name="new_scoretotal">ScoreTotal</a>

Trả lại tổng giá trị điểm điểm. Tờ vào tất cả các thành viên đội, vòng trước và các trận đấu trước đó kể từ khi bắt đầu chế độ trò chơi này.

**Cú pháp:**
ScoreTotal

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = ScoreTotal > 1000000
```

## <a name="new_selfcommand">SelfCommand</a>

[TODO]

## <a name="new_selfstatenoexist">SelfStatenoExist</a>

Kiểm tra sự tồn tại của một trạng thái chỉ trong số trạng thái của P1, ngay cả khi P1 được xác định theo tùy chỉnh bằng hit.

**Cú pháp:**
SelfStatenoExist ((exprn)

**Đối số:**
bơm
Một biểu thức đánh giá đến một số trạng thái (int).

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = !SelfStatenoExist(200)
  ;Triggers if the player is missing state 200.
```

## <a name="new_shader">Shader</a>

Trả lại tên của shader tùy chỉnh được áp dụng cho người chơi. Nếu không có shader tùy chỉnh được áp dụng, "" được trả về.

**Ví dụ:**
```ini
trigger1 = shader != ""
  ;Triggers if any shader is applied to the player.
```

### <a name="new_shader_string">String return</a> (nightly build only)

`Shader` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The shader is %s"; params: shader}
```

## <a name="new_sign">Sign (Math)</a>

Trả lại dấu hiệu của một số thực. Nếu giá trị < 0 trả lại -1. Nếu giá trị 0 trả lại 0. nếu giá trị > 0 trả lại 1.

**Cú pháp:**
Tín hiệu

**Đối số:**
exp
Phản ứng

**Kiểu trả về:**
int

**Ví dụ:**
```ini
var(0) = var(0)*Sign(vel x)
```

## <a name="new_soundvar">SoundVar</a>

Trả lại tham số kênh âm thanh được chỉ định. Sử dụng -1 để channelNo tìm âm thanh đầu tiên có sẵn.

**Cảnh báo: Kết quả của điều này trigger là NOT mạng an toàn do bản chất không đồng bộ của phát âm trigger trong môi trường sản xuất không được khuyến khích.**

**Cú pháp:**
SoundVar ((channelNo, param)

**Đối số:**
channelNo
Phản ứng

param
Các giá trị hợp lệ là nhóm, số, tần số, isplaying, chiều dài, loopcount, loopstart, loopend, pan, vị trí, ưu tiên, mẫu (nightly build only), startposition, volumescale

**Kiểu trả về:**
int hoặc float

**Ví dụ:**
```ini
var(0) = SoundVar(0, IsPlaying)
fvar(1) = SoundVar(1, VolumeScale)
```

## <a name="new_spriteplayerno">SpritePlayerNo</a>

Trả lại số người chơi của chủ sở hữu sprite hiện tại của người chơi.
Thông thường trả lại cùng số với số người chơi của người chơi, nhưng khi ví dụ `ChangeAnim2` được sử dụng trong một trạng thái tùy chỉnh, nó sẽ trả lại số người sở hữu sprite đó.

**Cú pháp:**
SpritePlayerNo

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = Player(SpritePlayerNo), SelfAnimExist(1234)
```

## <a name="new_spritevar">SpriteVar</a>

Trả lại thông tin về sự phát triển hiện tại của người chơi.

**Cú pháp:**
SpriteVar(param_name)

**Đối số:**
param_name
Tên của tham số để kiểm tra.
Nhóm, chiều cao, hình ảnh, chiều rộng, XOffset, YOffset

**Ví dụ:**
```ini
; top left corner of sprite
pos = -SpriteVar(xoffset), -SpriteVar(yoffset)
; lower right corner of sprite
pos = -SpriteVar(xoffset) + SpriteVar(width), -SpriteVar(yoffset) + SpriteVar(height)
```

## <a name="new_sprpriority">SprPriority</a>

Trả lại giá trị SprPriority hiện tại của s/helper của người chơi.

**Cú pháp:**
Tỷ lệ ưu tiên

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = SprPriority > 0
```

## <a name="new_stagebackedgedist">StageBackEdgeDist</a>

Trở lại khoảng cách đến cạnh sân đấu (vòng) phía sau người chơi.

**Cú pháp:**
StageBackEdgeDist

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = StageBackEdgeDist < 100
```

## <a name="new_stagebgvar">StageBGVar</a>

Trả lại thông tin về các yếu tố BG của sân đấu.

**Cú pháp:**
stagebgvar(ID, index, param)

**Đối số:**
ID
ID của yếu tố được kiểm tra

chỉ số
Chỉ số của yếu tố được kiểm tra

param
Các tham số để kiểm tra. Xem chi tiết

**Kiểu trả về:**
Có thể thay đổi, xem chi tiết

**Chi tiết:**
* `actionno`: Khôi phục số hoạt hình cho các yếu tố `type = anim` (int)
* `animelem`: Khôi phục yếu tố hoạt hình hiện tại (int) (nightly build only)
* `animelemtime`: Khôi phục thời gian phần tử hoạt hình hiện tại (int) (nightly build only)
* `animloopcount`: Khôi phục số lần hoạt hình đã looped (int) (nightly build only)
* `animtime`: Trở lại thời gian cho đến khi hoạt hình kết thúc (int) (nightly build only)
* `delta.x`: Khôi phục X delta (bơi nổi)
* `delta.y`: Khôi phục Y delta (số thực)
* `id`: Trả lại ID (int)
* `layerno`: trả lại số lớp (int)
* `pos.x`: Trả lại vị trí X liên quan đến vị trí bắt đầu (số thực)
* `pos.y`: Trả lại vị trí Y liên quan đến vị trí bắt đầu (số thực)
* `start.x`: Khôi phục vị trí khởi đầu X (số thực)
* `start.y`: Khôi phục vị trí khởi đầu Y (số thực)
* `tile.x`: Trả lại cờ x (bool)
* `tile.y`: Trả lại lá cờ Y (bool)
* `velocity.x`: Trả lại tốc độ X (bơi nổi)
* `velocity.y`: Trả lại tốc độ Y (số thực)

**Ví dụ:**
```ini
trigger1 = StageBGVar(4, 1, actionno) = 40
```

## <a name="new_stageconst">StageConst</a>

Trả lại giá trị của một trong các liên tục của giai đoạn DEF [Thường xuyên]features.md#constants) phần.

**Cú pháp:**
StageConst ((param_name)

**Đối số:**
param_name
Tên của liên tục để kiểm tra (trống).

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = StageConst(WaterGround) = 1
```

## <a name="new_stagefrontedgedist">StageFrontEdgeDist</a>

Trở lại khoảng cách đến cạnh sân đấu (vòng) phía trước người chơi.

**Cú pháp:**
StageFrontEdgeDist

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = StageFrontEdgeDist < 100
```

## <a name="new_stagetime">StageTime</a>

Trả lại thời gian nội bộ của sân đấu, hoặc số lượng ticks kể từ lần thiết lập lại giai đoạn cuối cùng. Giá trị được trả lại bởi trigger này tương ứng trực tiếp với số lần nền sân đấu đã được cập nhật (trước vào `pausebg`, `resetbg`, vv), cho phép một ví dụ đồng bộ đáng tin cậy [đính kèm](Stage-features.md#new_info_attachedchar) hành động cho những gì hiện đang được hiển thị trên sân đấu.

**Cú pháp:**
StageTime

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = StageTime > 600
```

## <a name="new_standby">Standby</a>

Trả lại 1 nếu ký tự đang trong hiệu ứng chờ (được chỉ định bởi [TagOut](State-controllers-(new).md#new_tagout) sctrl).

**Cú pháp:**
Đang chờ

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = !Standby
```

## <a name="new_teamleader">TeamLeader</a>

Giá trị trả về [playerno](Triggers-(new).md#playerno) trong các chế độ mà chỉ có một người chơi được kiểm soát trong một vòng cụ thể (* đơn*, * quay* và * tỷ lệ *) nó sẽ là hoặc 1 hoặc 2, tùy thuộc vào phía đội. Trong chế độ *simul* và *tag*, nhà lãnh đạo đội là thành viên bên đầu tiên (một lần nữa 1 hoặc 2) theo mặc định, nhưng người được coi là nhà lãnh đạo cũng có thể được điều chỉnh năng động thông qua tùy chọn [TagIn](State-controllers-(new).md#new_tagin) sctrl *leader* tham số.

Hướng dẫn thay đổi giao dịch các yếu tố lifebar - người lãnh đạo luôn sử dụng P1 (hoặc P2, tùy thuộc vào phía đội) các yếu tố lifebar, vị trí của người chơi còn lại được di chuyển phù hợp, theo thứ tự người chơi tăng lên.

**Cú pháp:**
TeamLeader

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = TeamLeader = PlayerNo
```

## <a name="new_teamsize">TeamSize</a>

Trả lại kích thước nhóm của nhân vật (đối với chế độ * quay* nó trả lại thông tin trước đây không có sẵn, cho các chế độ nhóm khác giá trị được trả lại tương đương với sử dụng `NumPartner + 1`)

**Cú pháp:**
TeamSize

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = TeamSize = 4
```

## <a name="new_timeelapsed">TimeElapsed</a>

Trả lại số ticks đồng hồ kể từ khi cuộc chiến bắt đầu (0 nếu thời gian bị vô hiệu hóa). Giá trị trả lại bằng trigger này tương ứng với bộ hẹn giờ lifebar (chỉ ticks trong RoundState = 2)

**Cú pháp:**
Thời gian đã trôi qua

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = TimeElapsed > 600
```

## <a name="new_timeremaining">TimeRemaining</a>

Trả lại số lượng ticks đồng hồ cho đến khi thời gian qua (-1 nếu thời gian bị vô hiệu hóa). Giá trị trả lại bởi trigger này tương ứng với bộ hẹn giờ lifebar (chỉ ticks trong RoundState = 2)

**Cú pháp:**
Thời gian còn lại

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = TimeRemaining > 600
```

## <a name="new_timetotal">TimeTotal</a>

Trả lại tổng số ticks đồng hồ đã trôi qua cho đến nay. Tờ vào các vòng và trận đấu trước đây kể từ khi bắt đầu chế độ trò chơi này.

**Cú pháp:**
Thời gianTotal

**Đối số:**
không có

**Kiểu trả về:**
int

**Ví dụ:**
```ini
trigger1 = TimeTotal > 5940
```

## <a name="new_topboundbodydist">TopBoundBodyDist</a>

Giống như `TopBoundDist`, ngoại trừ trigger này là đối tượng `edge` trên cùng của người chơi, theo định nghĩa của người kiểm soát nhà nước `Depth`.

## <a name="new_topbounddist">TopBoundDist</a>

TopBoundDist cho thấy khoảng cách giữa trục z của người chơi và giới hạn `topbound` của sân đấu.

**Cú pháp:**
TopBoundDist

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = TopBoundDist < 40
```

## <a name="new_winclutch">WinClutch</a>

Trả lại đúng nếu người chơi (hoặc đội của người chơi, trong chế độ nhóm) đã giành chiến thắng vòng với sức khỏe dưới giới hạn được đặt bởi ``clutch.threshold`` in fight.def. Nếu tham số không được xác định, mặc định là dưới 10%.

**Cú pháp:**
WinClutch

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

## <a name="new_winhyper">WinHyper</a>

Trả lại đúng nếu người chơi (hoặc đội của người chơi, trong chế độ nhóm) đã giành chiến thắng vòng với cú đánh cuối cùng là một cuộc tấn công siêu.

**Cú pháp:**
WinHyper

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = !WinHyper
```

## <a name="new_winspecial">WinSpecial</a>

Trả lại đúng nếu người chơi (hoặc đội của người chơi, trong chế độ nhóm) đã giành chiến thắng vòng với cú đánh cuối cùng là một cuộc tấn công đặc biệt.

**Cú pháp:**
WinSpecial

**Đối số:**
không có

**Kiểu trả về:**
boolean int (1 hoặc 0)

**Ví dụ:**
```ini
trigger1 = !WinSpecial
```

## <a name="new_xshear">Xshear</a>

Trả lại giá trị xshear của người chơi được áp dụng với TransformSprite sctrl.

**Cú pháp:**
xshear

**Đối số:**
không có

**Kiểu trả về:**
số thực

**Ví dụ:**
```ini
trigger1 = xshear > 40
```

## <a name="new_zoomvar">ZoomVar</a>

Cho phép kiểm tra quy mô, pos x, pos y, lag, và thời gian còn lại của hiện tại Zoom sctrl.

**Cú pháp:**
ZoomVar(param_name)

**Đối số:**
param_name
Tên biến để kiểm tra. Giá trị hợp lệ là:
scale, pos.x, pos.y, lag, thời gian

**Kiểu trả về:**
int hoặc float

**Ví dụ:**
```ini
trigger1 = ZoomVar(scale) < 0.9
trigger2 = ZoomVar(pos.x) >= 100

```
