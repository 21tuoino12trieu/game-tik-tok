> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/State-controllers-(changed).md).

Các kiểm soát viên nhà nước được liệt kê trong trang này đã tồn tại ở Mugen, nhưng đã được điều chỉnh hoặc mở rộng ở Ikemen GO.

Sử dụng thanh bên để điều hướng nhanh chóng.

# <a name="changed">Changed state controller features</a>

## <a name="changed_afterimage">AfterImage parameters</a>

### <a name="changed_afterimage_framegap">framegap</a>

Không phải điều chỉnh tham số trực tiếp, nhưng nếu nhân vật có `ikemenVersion` nó nhận được một số sửa lỗi làm cho hình ảnh sau hoạt động như mong đợi.

Ví dụ, cho các giá trị tham số của `framegap = 5` và `length = 20`:
- Một nhân vật Mugen sẽ hiển thị hình ảnh sau cho khung 0th, 4th, 9th và 14th ghi lại.
- Một nhân vật Ikemen sẽ hiển thị hình ảnh sau cho khung 5th, 10th, 15th và 20th ghi lại.

### <a name="changed_afterimage_invertblend">palinvertblend </a>

**palinvertblend = *blend_mode* (int)**

Chuyển đổi chế độ hỗn hợp hiện tại nếu bật để Sub trở thành Add và Add trở thành Sub.

Đối với PalFx nó chấp nhận 4 giá trị:
* 0 = Thiếu năng lực (Mugen 1.0 hành vi pha trộn)
* 1 = Được kích hoạt (Mugen 1.0 hành vi pha trộn)
* -1 = Thiếu năng lực (Mugen 1.1 hành vi pha trộn)
* 2 = Được kích hoạt (Mugen 1.1 hành vi pha trộn)

If character MugenVersion is 1.1 and invertall = 1 and if invertblend param is omitted, it inverts blend by default. For all other MugenVersion invertblend is 0 if omitted.

### <a name="new_afterimage_shader">shader.name</a> (nightly build only)

**shader.name = "*shader_name*" (string)**

Chỉ định tên của shader tùy chỉnh hiện đang tải sẽ áp dụng shader đó cho hình ảnh sau.

### <a name="changed_afterimage_shader_param">shader.paramX</a> (nightly build only)

**shader.paramX = *value* (float)**

Chỉ định giá trị để gửi đến shader tùy chỉnh. Giá trị được chỉ định ở đây có thể được sử dụng như một biến trong shader tùy chỉnh.
X được giới hạn từ 0 đến 15, và tối đa 16 giá trị có thể được gửi.

### <a name="changed_afterimage_texx.spr">shader.texX.spr</a> (nightly build only)

**shader.texX.spr = *group*, *image* (int, int)**

### <a name="changed_afterimage_texx.anim">shader.texX.anim</a> (nightly build only)

**shader.texX.anim = *anim_no* (int)**

### <a name="changed_afterimage_shader_playerno">shader.playerno</a> (nightly build only)

**shader.playerno = *player_number* (int)**

Chỉ định số người chơi sở hữu shader được sử dụng.

### <a name="changed_afterimage_alpha">alpha</a>

**alpha = *source*, *dest* (int, int)**
Đặt nguồn và mục đích alpha được sử dụng bởi `trans`, như trong [Trans](State-controllers-(changed).md#changed_trans) cần `trans` được thiết lập.

### <a name="changed_afterimage_ignorehitpause">ignorehitpause</a>

**ignorehitpause = *flag* (bool)**
Ngoài ý nghĩa thông thường của nó, quyết định liệu các khung hình sau ảnh có tiếp tục được ghi lại trong thời gian tạm dừng hit `afterimage.` prefix (Explod, Projectile) nó chỉ có ý nghĩa này.

### <a name="changed_afterimage_palhue">palhue</a>

**palhue = *hue* (int)**
Chuyển đổi màu sắc của hình ảnh sau [màu sắc](State-controllers-(changed).md#changed_palfx_hue) parameter, mặc định là 0.

### <a name="changed_afterimage_palscroll">palscroll</a> (nightly build only)

**palscroll = *scroll* (int)**
Chuyển các màu sắc bảng của hình ảnh sau [cuộn giấy](State-controllers-(changed).md#changed_palfx_scroll) parameter, mặc định là 0.

## <a name="changed_allpalfx">AllPalFx parameters</a>

### <a name="changed_allpalfx_invertblend">invertblend</a>

**invertblend = *blend_mode* (int)**

Chuyển đổi chế độ hỗn hợp hiện tại nếu bật để Sub trở thành Add và Add trở thành Sub.

Đối với AllPalFx nó chấp nhận 2 giá trị:
* 0 = Thiếu năng lực (Mugen 1.0 hành vi pha trộn)
* 1 = Được kích hoạt (Mugen 1.1 hành vi pha trộn)

Tầm để 0 nếu bỏ qua. Nếu 1 nó đảo ngược sự pha trộn trên chars "layer".

## <a name="changed_angledraw">AngleAdd, AngleDraw, AngleSet, AngleMul parameters</a>

### <a name="changed_angledraw_xangle">xangle</a>

**xangle = *xangle* (int)**

### <a name="changed_angledraw_yangle">yangle</a>

**yangle = *yangle* (int)**

## <a name="changed_angledraw_parameters">AngleDraw parameters</a>

### <a name="changed_angledraw_pivot">pivot</a> (nightly build only)

**pivot = *pivot_x*, *pivot_y* (float, float)**

Chuyển trung tâm xoay của sprite bằng các thay thế x và y được chỉ định.

## <a name="changed_clipboard">AppendToClipboard, DisplayToClipboard</a>

Không giống như Mugen, Ikemen GO có thể sử dụng không giới hạn số lượng các lập luận số. Nó cũng hỗ trợ các định dạng cụ thể, e.g. %0.2f (bác in giá trị float cắt giảm thành 2 chữ số), %v (bác in giá trị trong một định dạng mặc định và định dạng tối ưu, bất kể nó là int, float hoặc chuỗi).

## <a name="changed_assertspecial">AssertSpecial parameters</a>

### <a name="changed_assertspecial_enabled">Enabled</a>

Đặt tham số này lên 0, sẽ vô hiệu hóa các cờ được chỉ định thay vào đó.

### <a name="changed_assertspecial_flag">Flag</a>

AssertSpecial giờ cho phép đặt lên đến 8 cờ cùng một lúc.

**flagN = *flag_name* (string)**
`flag4` đến `flag8` làm việc như `flag`, `flag2` và `flag3`.

**Ví dụ:**
```ini
[State Test]
type = AssertSpecial
trigger1 = 1
flag = ...
flag2 = ...
flag3 = ...
flag4 = ...
flag5 = ...
flag6 = ...
flag7 = ...
flag8 = ...
```

Ngoài ra, các lá cờ sau đây đã được thêm vào hoặc thay đổi.

#### <a name="changed_assertspecial_flag_animatehitpause">AnimateHitpause</a>

Mặc dù được khẳng định, cờ này làm cho hoạt hình của người chơi tiến bộ bình thường ngay cả trong thời gian hitpause.

#### <a name="changed_assertspecial_flag_animfreeze">AnimFreeze</a>

Trong khi được khẳng định, hoạt hình của người chơi sẽ bị đóng băng trên khung hiện tại.

#### <a name="changed_assertspecial_flag_autoguard">AutoGuard</a>

Khi được khẳng định, làm cho người chơi bảo vệ tự động, không cần phải nhấn hướng ngược.
Người chơi cũng sẽ tự động chuyển đổi giữa người đứng và người lấp lánh.

**Chỉ có trong bản nightly:**
Không có tác dụng trong khi [GuardDef](State-controllers-(new).md#new_guarddef) được sử dụng.

#### <a name="changed_assertspecial_flag_camerafreeze">CameraFreeze</a>

Khi được khẳng định, ngăn chặn camera cập nhật, hiệu quả đóng băng nó tại chỗ.

#### <a name="changed_assertspecial_flag_drawunder">DrawUnder </a>

Trong khi được khẳng định, làm cho người chơi được vẽ với các thuộc tính tương tự của thông số Explod `under`.

#### <a name="changed_assertspecial_flag_globalnoko">GlobalNoKo</a>

Trong khi khẳng định tất cả các cầu thủ sẽ không chết vì bị tổn thương.

#### <a name="changed_assertspecial_flag_noaibuttonjam">NoAIButtonJam</a>

Trong khi được khẳng định, vô hiệu hóa hướng ngẫu nhiên và nút tắc nghẽn của AI mặc định của Ikemen.

#### <a name="changed_assertspecial_flag_noaicheat">NoAICheat</a>

Trong khi được khẳng định, làm cho AI của người chơi không thể lừa lệnh, i.e. hoàn thành chúng mà không thực hiện các đầu vào tương ứng.

#### <a name="changed_assertspecial_flag_noailevel">NoAiLevel</a>

Khi được khẳng định, làm cho người chơi AILevel và AILevelF kích hoạt trở lại 0.

#### <a name="changed_assertspecial_flag_noairjump">NoAirJump</a>

Thiết lập các chuyển đổi trạng thái mã hóa cứng đến trạng thái 45 khi `Ctrl=1 && StateType=A && Command="holdup"` và `AirJump.Num` cho phép

#### <a name="changed_assertspecial_flag_nobrake">NoBrake</a>

Thiết lập các chuyển đổi trạng thái mã hóa cứng sang trạng thái 0 khi `StateNo=20 && Command!="holdfwd" && Command!="holdback"`

#### <a name="changed_assertspecial_flag_nocombodisplay">NoComboDisplay</a>

Trong khi được khẳng định, vô hiệu hóa hiển thị bộ đếm combo bởi người chơi này (bộ cờ phải được khẳng định trên người lãnh đạo đội để vô hiệu hóa trình chiếu bộ đếm combo cho bên đội).

#### <a name="changed_assertspecial_flag_nocornerpush">NoCornerPush</a>

Trong khi khẳng định, người chơi sẽ không bị ảnh hưởng bởi HitDef `cornerpush.veloff`.

#### <a name="changed_assertspecial_flag_nocrouch">NoCrouch</a>

Thiết lập các chuyển đổi trạng thái mã hóa cứng sang trạng thái 10 khi `Ctrl=1 && StateType=S && Command="holddown"`.

#### <a name="changed_assertspecial_flag_nodestroyself">NoDestroySelf</a>

Trong khi được khẳng định, vô hiệu hóa `destroyself` sctrl.

#### <a name="changed_assertspecial_flag_nodizzypointsdamage">NoDizzyPointsDamage</a>

Trong khi được khẳng định, người chơi sẽ không bị ảnh hưởng bởi một tham số điểm chóng mặt của HitDef.

#### <a name="changed_assertspecial_flag_nofacedisplay">NoFaceDisplay</a>

Khi khẳng định, vô hiệu hóa hiển thị biểu tượng khuôn mặt cho người chơi này.

#### <a name="changed_assertspecial_flag_nofacep2">NoFaceP2</a>

Trong khi được khẳng định, tham số StateDef `facep2` sẽ không có tác động.

#### <a name="changed_assertspecial_flag_nofastrecoverfromliedown">NoFastRecoverFromLieDown</a>

Thiết lập mã hóa cứng nhanh hơn phục hồi từ nằm xuống vào đầu vào khóa mashing khi `StateType=L && GetHitVar(RecoverTime)>0`.

#### <a name="changed_assertspecial_flag_nofallcount">NoFallCount</a>

Thiết lập phần tăng FallCount cứng khi `StateNo=5070 || StateNo=5100`.

#### <a name="changed_assertspecial_flag_nofalldefenceup">NoFallDefenceUp</a>

Thiết lập hệ thống bảo vệ cứng khi `StateNo=5070 || StateNo=5100` tăng.

#### <a name="changed_assertspecial_flag_nofallhitflag">NoFallHitflag</a>

Trong khi được khẳng định, mỗi `HitDef` sẽ hành động như thể `HitFlag` của nó không có tham số `F`.

#### <a name="changed_assertspecial_flag_nogetupfromliedown">NoGetUpFromLieDown</a>

Thiết lập các chuyển đổi trạng thái mã hóa cứng sang trạng thái 5120 khi `StateNo=5110 && GetHitVar(RecoverTime)=0`.

#### <a name="changed_assertspecial_flag_noguardko">NoGuardKo</a>

Trong khi một người chơi được khẳng định sẽ không chết vì bị tổn thương chip.

#### <a name="changed_assertspecial_flag_noguardbardisplay">NoGuardBarDisplay</a>

Trong khi được khẳng định, vô hiệu hóa hiển thị thanh bảo vệ bởi người chơi này.

#### <a name="changed_assertspecial_flag_noguarddamage">NoGuardDamage</a>

Mặc dù khẳng định, người chơi sẽ không bị ảnh hưởng bởi HitDef thiệt hại *guard_damage*.

#### <a name="changed_assertspecial_flag_noguardpointsdamage">NoGuardPointsDamage</a>

Trong khi được khẳng định, người chơi sẽ không bị ảnh hưởng bởi các điểm bảo vệ của HitDef.

#### <a name="changed_assertspecial_flag_nohardcodedkeys">NoHardcodedKeys</a>

Thiết lập các chuyển đổi trạng thái cứng khi nhấn phím định hướng (combination của `NoJump`, `NoAirJump`, `NoCrouch`, `NoStand`, `NoWalk`, `NoBrake`, `NoStandGuard`, `NoCrouchGuard`, `NoAirGuard`).

#### <a name="changed_assertspecial_flag_nohitdamage">NoHitDamage</a>

Mặc dù khẳng định, người chơi sẽ không bị ảnh hưởng bởi HitDef thiệt hại *hit_damage*.

#### <a name="changed_assertspecial_flag_noinput">NoInput</a>

Khi được khẳng định, khiến người chơi bỏ qua bất kỳ đầu vào nào của player/CPU.

#### <a name="changed_assertspecial_flag_nointroreset">NoIntroReset</a>

Trong khi được khẳng định, ngăn cản một người chơi bị buộc phải ở vị trí khởi đầu của họ sau khi thông báo số vòng.

#### <a name="changed_assertspecial_flag_nojump">NoJump</a>

Thiết lập các chuyển đổi trạng thái mã hóa cứng sang trạng thái 40 khi `Ctrl=1 && StateType=S && Command="holdup"`

#### <a name="changed_assertspecial_flag_noko">NoKo</a>

Trong khi được khẳng định, người chơi sẽ không chết vì bị tổn thương.

Nếu `ikemenversion` không phải 0, `NoKO` cờ chỉ ảnh hưởng đến người chơi đã gọi nó MUGEN hành vi được sao chép, và tất cả người chơi đều bị ảnh hưởng `GlobalNoKo` cờ có thể được sử dụng để sao chép cũ MUGEN hành vi.

#### <a name="changed_assertspecial_flag_nokofall">NoKoFall</a>

Trong khi được khẳng định, người chơi sẽ không bị buộc phải rơi khi nhận được một cú đánh mà làm suy giảm cuộc sống còn lại của họ.

#### <a name="changed_assertspecial_flag_nokovelocity">NoKoVelocity</a>

Trong khi được khẳng định, người chơi sẽ không bị ảnh hưởng bởi sự điều chỉnh tốc độ của HitDef trên KO.

#### <a name="changed_assertspecial_flag_nolifebaraction">NoLifeBarAction</a>

Trong khi được khẳng định, vô hiệu hóa hiển thị các hành động của lifebar bởi người chơi này (bộ cờ phải được khẳng định trên lãnh đạo đội để vô hiệu hóa các hành động lifebar trình bày cho bên đội).

#### <a name="changed_assertspecial_flag_nolifebardisplay">NoLifeBarDisplay</a>

Trong khi được khẳng định, người bị khuyết tật hiển thị các thanh cứu hộ của người chơi này.

#### <a name="changed_assertspecial_flag_nomakedust">NoMakeDust</a>

Trong khi được khẳng định, người chơi không tạo ra hiệu ứng bụi cứng `MakeDust` nhà kiểm soát nhà nước cũng sẽ không có tác động.

#### <a name="changed_assertspecial_flag_nonamedisplay">NoNameDisplay</a>

Trong khi được khẳng định, vô hiệu hóa hiển thị tên của người chơi này.

#### <a name="changed_assertspecial_flag_nopowerbardisplay">NoPowerBarDisplay</a>

Trong khi được khẳng định, vô hiệu hóa hiển thị các thanh điện bởi player này (với tùy chọn chia sẻ năng lượng nhóm cho phép thiết kế and/or lifebar chỉ có 1 thanh điện mỗi bên, cờ phải được khẳng định trên người lãnh đạo đội để vô hiệu hóa trình chiếu thanh điện cho toàn bộ đội).

#### <a name="changed_assertspecial_flag_noredlifedamage">NoRedLifeDamage</a>

Mặc dù được khẳng định, người chơi sẽ không bị ảnh hưởng bởi HitDef *redlife*.

#### <a name="changed_assertspecial_flag_noscore">NoScore</a>

Trong khi được khẳng định, người chơi sẽ không bị ảnh hưởng bởi HitDef *score* hoặc `ScoreAdd` / `TargetScoreAdd` kiểm soát nhà nước.

#### <a name="changed_assertspecial_flag_nostand">NoStand</a>

Thiết lập các chuyển đổi trạng thái mã hóa cứng sang trạng thái 12 khi `StateType=C && Command!="holddown"`.

#### <a name="changed_assertspecial_flag_nostunbardisplay">NoStunBarDisplay</a>

Trong khi khẳng định, vô hiệu hóa hiển thị stunbar bởi người chơi này.

#### <a name="changed_assertspecial_flag_notimedisplay">NoTimeDisplay</a>

Trong khi khẳng định, vô hiệu hóa hiển thị màn hình chiến đấu `[Time]` yếu tố.

#### <a name="changed_assertspecial_flag_noturntarget">NoTurnTarget</a>

Khi được khẳng định, ngăn cản đối thủ tự động quay về phía người chơi `facep2` tham số.

#### <a name="changed_assertspecial_flag_nowinicondisplay">NoWinIconDisplay</a>

Trong khi được khẳng định, vô hiệu hóa hiển thị winicon bởi người chơi này (bức cờ phải được khẳng định trên người lãnh đạo đội để vô hiệu hóa trình chiếu winicon cho bên cạnh đội).

#### <a name="changed_assertspecial_flag_postroundinput">PostRoundInput</a>

Mặc dù khẳng định, đầu vào của người chơi không bị vô hiệu hóa sau trận đấu (`RoundState>2 || RoundState=-1`).

#### <a name="changed_assertspecial_flag_projtypecollision">ProjTypeCollision</a>

Trong khi được khẳng định, người chơi sẽ đụng độ với các viên đạn (và những người chơi khác cùng cờ) nếu các hộp `Clsn2` của họ chồng chéo. Điều này cho phép người giúp đỡ dễ dàng sao chép kiểu đụng độ đạn này.

#### <a name="changed_assertspecial_flag_roundfreeze">RoundFreeze</a>

Trong khi được khẳng định, các hành động lifebar liên quan đến vòng và thời gian nội bộ bị đóng băng (cho phép duy trì trạng thái vòng hiện tại).

#### <a name="changed_assertspecial_flag_roundnotskip">RoundNotSkip</a>

Thiết lập phần giới thiệu và chiến thắng nhảy qua nhấn nút.

#### <a name="changed_assertspecial_flag_runfirst">RunFirst</a>

Khi được khẳng định, làm cho mã người chơi được xử lý trước bất kỳ người chơi nào khác.

#### <a name="changed_assertspecial_flag_runlast">RunLast</a>

Khi được khẳng định, làm cho mã người chơi được xử lý sau tất cả các người chơi khác.

#### <a name="changed_assertspecial_flag_sizepushonly">SizePushOnly</a>

Trong Ikemen, giống như Mugen, các nhân vật sẽ đẩy nhau khi cả hai hộp kích thước của họ (thiều * chiều cao) và hộp Clsn2 của họ chồng chéo.

**Chỉ có trong bản nightly:**
Clsn2 không còn cần thiết nữa, vì vậy cờ này vô hiệu hóa kiểm tra sự hiện diện của Clsn2 thay vào đó.

#### <a name="changed_assertspecial_flag_skipfightdisplay">SkipFightDisplay</a>

Trong khi được khẳng định, thông báo về trận đấu trên vòng khởi đầu sẽ bị bỏ qua.

#### <a name="changed_assertspecial_flag_skipkodisplay">SkipKoDisplay</a>

Trong khi được khẳng định, thông báo KO trên vòng cuối sẽ bị bỏ qua.

#### <a name="changed_assertspecial_flag_skiprounddisplay">SkipRoundDisplay</a>

Trong khi được khẳng định, thông báo số vòng về vòng bắt đầu sẽ bị bỏ qua.

#### <a name="changed_assertspecial_flag_skipwindisplay">SkipWinDisplay</a>

Trong khi được khẳng định, thông báo về người chiến thắng ở cuối vòng sẽ bị bỏ qua.

## <a name="changed_attackdist">AttackDist Parameters</a>

### <a name="changed_attackdist_value">Value</a>

Các tham số `value` bây giờ lấy một con số thứ hai. con số này xác định khoảng cách mà một người chơi có thể tấn công phía sau kẻ thù và vẫn cho phép họ vào bảo vệ gần.

**Ví dụ:**
```ini
[State Test]
type = AttackDist
trigger1 = 1
value = 100, 50
```

### <a name="changed_attackdist_width">Width</a>

Nó cũng như Value.

### <a name="changed_attackdist_height">Height</a>

Thay đổi giá trị của tham số attack.dist.height cho HitDef hiện tại của người chơi.

**Ví dụ:**
```ini
[State Test]
type = AttackDist
trigger1 = 1
height = 160, 0
```

### <a name="changed_attackdist_depth">Depth</a>

Thay đổi giá trị của tham số attack.dist.depth cho HitDef hiện tại của người chơi.

**Ví dụ:**
```ini
[State Test]
type = AttackDist
trigger1 = 1
depth = 10, 10
```

## <a name="changed_attackmulset">AttackMulSet Parameters</a>

### <a name="changed_attackmulset_damage">Damage</a>

Đặt một nhân tấn công chỉ cho thiệt hại thường xuyên.

### <a name="changed_attackmulset_dizzypoints">DizzyPoints</a>

Đặt nhân tấn công chỉ cho các điểm chóng mặt.

### <a name="changed_attackmulset_guardpoints">GuardPoints</a>

Đặt số nhân tấn công chỉ cho điểm bảo vệ.

### <a name="changed_attackmulset_redlife">RedLife</a>

Đặt một nhân tấn công chỉ cho Red Life.

### <a name="changed_attackmulset_value">Value</a>

Đặt số nhân tấn công cho tất cả các loại thiệt hại.

**Ví dụ:**
```ini
[State Test]
type = AttackMulSet
trigger1 = 1
Damage = 0.50
RedLife = 2.00
DizzyPoints = 0.75
GuardPoints = 0.00
```

## <a name="changed_bgpalfx">BGPalFX</a>

BGPalFX bây giờ cũng chấp nhận các tham số `ID` và `index`. Điều này cho phép nó áp dụng PalFX cho các yếu tố BG cụ thể của sân đấu.

**Lưu ý: Tính năng này đã được chuyển đến `ModifyStageBG` trong các bộ phim ban đêm.**

### <a name="changed_bgpalfx_id">ID</a>

ID của yếu tố BG giai đoạn để ảnh hưởng.

### <a name="changed_bgpalfx_index">Index</a>

Chỉ số của yếu tố BG giai đoạn để ảnh hưởng.

**Ví dụ:**
```ini
[State Test]; Invert colors for the sixth BG element with any ID
type = BGPalFX
trigger1 = 1
ID = -1
index = 5
time = 10
invertall = 1
```

## <a name="changed_BindToTarget">BindToTarget Parameters</a>

### <a name="changed_bindtotarget_posz">PosZ</a>

**posz = *pos_z* (float)**

Định nghĩa các đường trượt (trong trục z) để liên kết. có thể được bỏ qua, vì vậy nó tương thích ngược với các đường chỉ có x,y được tuyên bố.

### <a name="changed_bindtotarget_index">Index</a>

Chỉ số mục tiêu để liên kết.

## <a name="changed_changeanim">ChangeAnim Parameters</a>

### <a name="changed_changeanim_elemtime">ElemTime</a>

Chỉ định thời gian chính xác của một yếu tố hoạt hình để thay đổi.

**Ví dụ:**
```ini
[State 1000, Anim]; Change to animation 1003, element 4, second frame
type = ChangeAnim
trigger1 = Time = 30
value = 1003
elem = 4
elemtime = 1
```

### <a name="changed_changeanim_animplayerno">AnimPlayerNo</a>

Các thông số này cho phép một nhân vật sử dụng hoạt hình được chỉ định từ một nhân vật khác.

### <a name="changed_changeanim_spriteplayerno">SpritePlayerNo</a>

Hiểu này cho phép một nhân vật sử dụng các sprite được chỉ định từ một nhân vật khác.

### <a name="changed_changeanim_readplayerid">ReadPlayerID</a>

Các tham số này cho phép một nhân vật sử dụng hoạt hình được chỉ định từ một nhân vật khác, bao gồm cả các sprite của họ.

## <a name="changed_changeanim2">ChangeAnim2 Parameters</a>

### <a name="changed_changeanim2_elemtime">ElemTime</a>

Xem ChangeAnim.

### <a name="changed_changeanim2_readplayerid">ReadPlayerID</a>

Các tham số này cho phép một nhân vật sử dụng hoạt hình được chỉ định từ một nhân vật khác, nhưng duy trì các sprite của riêng họ.

## <a name="changed_changestate">ChangeState parameters</a>

### <a name="changed_changestate_continue">Continue</a>

Do cách trạng thái -1 thường được sử dụng để đọc đầu vào và thay đổi các trạng thái, Mugen đã có nó để sử dụng một `ChangeState` trong trạng thái tiêu cực sẽ ngăn chặn việc thực hiện phần còn lại của mã trong trạng thái đó `Continue` 1 sẽ vô hiệu hóa hành vi này.
Khi một `ChangeState` được chuyển hướng, `Continue` sẽ mặc định là 1.

### <a name="changed_changestate_readplayerid">ReadPlayerID</a>

**readplayerid = *player_id* (int)**
Thay đổi vào trạng thái của nhân vật với người chơi được chỉ định ID. Nếu thành công, nó sẽ đưa nhân vật với PlayerID được chỉ định đến trạng thái được chọn.

## <a name="changed_defencemulset">DefenceMulSet Parameters</a>

Ở Mugen, `DefenceMulSet` thay đổi nhân số phòng thủ cuối cùng của người chơi. Điều đó có nghĩa là nó sẽ vượt qua bất kỳ buffs phòng thủ như những người đạt được thông qua `fall.defence_up` liên tục hoặc `SuperPause` `p2defmul` parameter Ikemen GO, nó chỉ là một nhân tố khác, có nghĩa là những người hâm mộ phòng thủ khác vẫn sẽ hoạt động đúng cách.

### <a name="changed_defencemulset_ikemenversion">IkemenVersion</a>

Các nhân vật với `ikemenversion` sẽ có `DefenceMulSet` làm việc đúng và trực quan hơn theo mặc định `MulType` và `OnHit`.

### <a name="changed_defencemulset_multype">MulType</a>

**multype = *bvalue* (boolean int)**

Định nghĩa thiệt hại được thực hiện phải được nhân lên như thế nào.

Nếu 0, thiệt hại được thực hiện được nhân bằng `value`.
Nếu 1, phòng thủ được nhân bằng `value` (do đó thiệt hại được chia).

Tầm định là 1 cho các ký tự với `ikemenversion`, và 0 nếu không.

### <a name="changed_defencemulset_onhit">OnHit</a>

**onHit = *bvalue* (boolean int)**

Định nghĩa nếu giá trị phòng thủ cũng nên áp dụng bên ngoài `moveType = H`.

Nếu 0, giá trị phòng thủ hoạt động ngay lập tức.
Nếu 1, giá trị phòng thủ chỉ hoạt động nếu char đã ở trong `moveType = H`.

Lập tắt đến 0 cho các ký tự với `ikemenversion`, và 1 nếu không.

**Ví dụ:**
```ini
[State -2, Evil Ryu Defense]
type = defencemulset
trigger1 = map(evilryu) != 0
value = 0.80
onhit = 0
multype = 1
ignorehitpause = 1
```

## <a name="changed_destroyself">DestroySelf parameters</a>

### <a name="changed_destroyself_removetexts">RemoveTexts</a>

**removetexts = *flag* (bool)**
Nếu được đặt lên 1, cũng loại bỏ các văn bản được tạo ra bởi người chơi với [Văn bản](State-controllers-(new).md#new_textrender) controller, mặc định là 0.

## <a name="changed_envshake">EnvShake parameters</a>

### <a name="changed_envshake_decay">Decay</a>

**decay = *exponent* (float)**

Lấy một sự phân hủy theo cấp số cho độ dốc theo thời gian, làm cho nó tự động biến mất.

- `decay = 0`: không có sự sụp đổ
- `0 < decay < 1`: biến mất chậm, sau đó nhanh chóng
- `decay = 1`: biến mất theo đường thẳng
- `decay > 1`: biến mất nhanh, sau đó chậm

**Ví dụ:**
```ini
[State Shake]
type = envshake
trigger1 = !time
time = 30
ampl = 10
freq = 90
decay = 1.5
```

### <a name="changed_envshake_dir">Dir</a>

**dir = *angle* (int)**

Thay đổi hướng trong độ mà động đất được áp dụng. mặc định là 0. Đối với một âm âm, 90 sẽ làm cho màn hình rung từ trái sang phải.

### <a name="changed_envshake_diradd">DirAdd</a>

**diradd = *angle* (int)**

Tăng góc rung động bằng giá trị được chỉ định mỗi khung. Cho phép hiệu ứng xuất hiện quá mức và không ổn định hơn.

### <a name="changed_envshake_mul">Mul</a>

**mul = *factor* (float)**

Đối với mỗi chu kỳ EnvShake, chiều cao được nhân bằng giá trị này.

**Ví dụ:**
```ini
[State 3051, Shake]
type = envshake
trigger1 = !time
time = 30
ampl = 5
freq = 180
mul = 0.9
```

Trong trường hợp này, màn hình rung 5 pixel trong chu kỳ đầu tiên, sau đó 4,50 pixel, sau đó 4,05 và như vậy.

Lưu ý: Parameter này đã được thay thế bởi parameter `decay`.

## <a name="changed_explod">Explod parameters</a>

### <a name="changed_explod_aferimage">AfterImage</a>
chấp nhận [AfterImage](State-controllers-(changed).md#changed_afterimage) các tham số với `afterimage.` ví dụ: `afterimage.time`. <!-- inherit: afterimage prefix=afterimage. -->

### <a name="changed_explod_animelem">AnimElem</a>

**animelem = *elem_no* (int)**

Đặt phần tử nơi hoạt hình của vụ nổ bắt đầu.

### <a name="changed_explod_animplayerno">AnimPlayerNo</a>

**animplayerno = *playerno* (int)**

Các thông số này cho phép một vụ nổ sử dụng hoạt hình được chỉ định từ một nhân vật khác.

### <a name="changed_explod_hidewithbars">HideWithBars</a>

**hidewithbars = *bvalue* (boolean int)**

Các thông số này sẽ ẩn nổ tự động khi màn hình chiến đấu bị ẩn.

### <a name="changed_explod_spriteplayerno">SpritePlayerNo</a>

**spriteplayerno = *playerno* (int)**

Các thông số này cho phép một vụ nổ sử dụng các sprite được chỉ định từ một nhân vật khác.

### <a name="changed_explod_animelemtime">AnimElemTime</a>

**animelemtime = *time* (int)**

Đặt thời gian mà yếu tố hoạt hình của vụ nổ nên bắt đầu.

### <a name="changed_explod_animfreeze">AnimFreeze</a>

**animfreeze = *bvalue* (boolean int)**

Đóng băng hoạt hình của vụ nổ.

**Ví dụ:**
```ini
[State 0, Custom Afterimage]
type = Explod
trigger1 = time%5=0
anim = anim
animelem = animelemno(0)
animfreeze = 1
ID = 1000
postype = none
pos = pos x+camerapos x,pos y
facing = 1
vfacing = 1
bindtime = 1
supermovetime = 0
pausemovetime = 0
scale = 1,1
sprpriority = 10
ontop = 0
shadow = 0,0,0
ownpal = 1
trans = add
removetime = 40
palfx.time = 40
palfx.sinmul = -255,-255,-255,160
removeongethit = 0
ignorehitpause = 1
```

### <a name="changed_explod_focallength">FocalLength</a>

Độ dài trọng tâm của sự chiếu. Không làm gì khi `projection` không là quan điểm hoặc quan điểm2.
Giá trị này được cố định trong Mugen 1.1, các vụ nổ sẽ trông khác nhau dưới zoom resolution/loaclcoord/camera khác nhau.
Trong Ikemen, giá trị này cân bằng bên trong như cân bằng xy để các vụ nổ sẽ luôn trông giống nhau.
Giá trị mặc định là 2048.

**Chỉ có trong bản nightly:**
Giá trị mặc định là 512, quy mô đến localcoord như các mặc định khác (2048 cho một localcoord rộng 1280).

### <a name="changed_explod_fricction">Friction</a>

Sử dụng độ chi phối để nổ trên trục được xác định (ví dụ giá trị chi phối: 0,95).

**Friction = *friction_x*, *friction_y*, *friction_z* (float, float, float)**

### <a name="changed_explod_interpolation">Interpolation</a>

Interpolation hoạt động giống như đối tác .air, interpolating linearly giữa 2 giá trị.

Sự kết hợp của nó là như sau:
**interpolation.parameter**
Ở đó "pharameter" là thuộc tính sẽ được phân tích.

** interpolation.time** là cần thiết cho bất kỳ tham số nào để hoạt động.

**interpolation.time = *value* (int)**

Định nghĩa thời gian hoạt hình (nếu bị bỏ qua, mặc định là 0).

**interpolation.animelem = *elem_no* (int)**

Định nghĩa mục tiêu động vật cho sự phân cực. Nếu bỏ qua động vật, mặc định là 1 interpolation.animelem.

**interpolation.alpha = *alpha_source*, *alpha_dest* (int, int)**

Định nghĩa các giá trị alpha nguồn và đích cho việc phân cực. sub và add1 không được hỗ trợ.

**interpolation.angle = *angle*, *xangle*, *yangle* (float, float, float)**

Định nghĩa các giá trị góc mục tiêu, xangle và yangle cho việc phân cực.

Lưu ý: Đối với việc xây dựng ban đêm, chúng đã được tách ra thành các tham số riêng lẻ.

**interpolation.focallength = *value* (float)**

Định nghĩa giá trị độ dài trọng tâm mục tiêu

**interpolation.offset = *offset_x*, *offset_y* (float, float)**

Định nghĩa các giá trị bù đắp mục tiêu x và y cho việc phân cực.

**interpolation.scale = *scale_x*, *scale_y* (float, float)**

Định nghĩa các giá trị thang x và y mục tiêu cho việc phân cực.

**interpolation.xangle = *xangle* (float)** (nightly build only)

Định nghĩa giá trị mục tiêu *xang* cho việc phân cực.

**interpolation.xshear = *value* (float)**

Định nghĩa giá trị xshear mục tiêu.

**interpolation.yangle = *yangle* (float)** (nightly build only)

Định nghĩa giá trị mục tiêu *ngôi* cho việc phân cực.

PalFX cũng tương thích với cú pháp. **interpolation.palfx.time**và**ownppal = 1** là cần thiết để bất kỳ tham số nào hoạt động.

**interpolation.palfx.mul = *mul_r*, *mul_g*, *mul_b* (int, int, int)**

Định nghĩa các giá trị nhân số mục tiêu màu đỏ, xanh lá cây và xanh lá cây. Nếu palfx.mul bị bỏ qua, mặc định là 256, 256, 256.

**interpolation.palfx.add = *add_r*, *add_g*, *add_b* (int, int, int)**

Chỉ định các giá trị cộng màu đỏ, xanh lá cây và xanh. Nếu palfx.add bị bỏ qua, mặc định là 0, 0, 0.

**interpolation.palfx.hue = *value* (int)**

Chỉ định giá trị màu mục tiêu. Nếu palfx.hue bị bỏ qua, mặc định là 0.

**interpolation.palfx.scroll = *value* (float)** (nightly build only)

Định nghĩa giá trị scroll mục tiêu. Nếu palfx.scroll bị bỏ qua, mặc định là 0.

**interpolation.palfx.color = *value* (int)**

Định nghĩa giá trị màu mục tiêu. Nếu palfx.color bị bỏ qua, mặc định là 256.

Các tham số này có thể được sử dụng tương ứng.

**Ví dụ:**

* Chuyện xoay làm một vòng tròn đầy đủ trong thời gian 60 cái:

```ini
angle = 0;
xAngle = 0;
yAngle = 0;
interpolation.time = 60;
interpolation.angle = 360, 0, 0;
```

* Đối tượng di chuyển từ 0, 0 đến 50, 0 trong một thời gian 100 tick:

```ini
pos = 0, 0;
interpolation.time = 100;
interpolation.offSet = 50, 0;
```

* Vật vật biến mất trong 30 con ruồi:

```ini
trans = addAlpha;
alpha = 256, 0;
interpolation.time = 30;
interpolation.alpha = 0, 256;
```

* Đối tượng thay đổi từ màu xanh dương sang màu đỏ trong 50 con ruồi:

```ini
palfx.time = 50;
palfx.mul = 0, 0, 256;
interpolation.time = 50;
interpolation.palFx.mul = 256, 0, 0;
```

### <a name="changed_explod_layerno">LayerNo</a>

Định nghĩa được lớp nào để vẽ bùng nổ. Giá trị hợp lệ là -1, 0 và 1.
Lớp số 1 thực sự giống như tham số `ontop` cũ.

### <a name="changed_explod_palfx">PalFx</a>

Tác dụng hiệu ứng bảng màu cho vụ nổ [PalFX](State-controllers-(changed).md#changed_palfx) các tham số với `palfx.` ví dụ: `palfx.hue`. <!-- inherit: palfx prefix=palfx. -->
đòi hỏi `ownpal` phải là một giá trị không bằng 0.

### <a name="changed_explod_projection">Projection</a>

ảnh hưởng đến cách nổ được vẽ khi `xangle` hoặc `yangle` không bằng 0.
- orthographic: Giá trị mặc định khi phiên bản Mugen không phải là 1.1 hoặc phiên bản Ikemen không phải 0.
- góc nhìn: Giá trị mặc định khi phiên bản Mugen là 1.1 và phiên bản Ikemen là 0. Vụ nổ được vẽ bằng cách chiếu góc nhìn.
- perspective2: Vụ nổ được vẽ bằng cách sử dụng chiếu góc nhìn. Sự biến dạng bị ảnh hưởng bởi vị trí của sprite so với trung tâm của hoạt hình.

### <a name="changed_explod_reflection">Reflection</a>

Nếu 0, vô hiệu hóa phản xạ trên vụ nổ bất kể màu bóng của nó. Nếu 1, cho phép phản chiếu trên vụ nổ bất kể màu bóng của nó.

### <a name="changed_explod_removeonchangestate">RemoveOnChangeState</a>

Nếu đặt lên 1, bùng nổ sẽ bị xóa nếu ký tự thay đổi trạng thái.

### <a name="changed_explod_shader">Shader</a>

chấp nhận [ShaderSet](State-controllers-(new).md#new_shaderset) các thông số với tiền tố `shader.`, ví dụ `shader.name`. (nightly build only) <!-- inherit: shaderset prefix=shader. -->

**shader = "*shader_name*" (string)**

Đặt tên của shader tùy chỉnh hiện đang tải sẽ áp dụng shader đó cho Explod.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.name`.

### <a name="changed_explod_shadertime">ShaderTime</a>

**shadertime = *time* (int)**

Việc xác định tham số này sẽ loại bỏ shader tùy chỉnh sau khi nó đã được hiển thị cho số ticks được chỉ định. Giá trị mặc định là -1.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.time`.

### <a name="changed_explod_shadersaram.px">ShaderParam.pX</a>

**shaderparam.pX = *value* (float)**

Chỉ định giá trị để gửi đến shader tùy chỉnh. Giá trị được chỉ định ở đây có thể được sử dụng như một biến trong shader tùy chỉnh.
X được giới hạn từ 0 đến 15, và tối đa 16 giá trị có thể được gửi.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.paramX`.

### <a name="changed_explod_shadertexx.spr">ShaderTexX.spr</a>

**shadertexX.spr = *group*, *image* (int, int)**

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.texX.spr`.

### <a name="changed_explod_shadertexx.anim">ShaderTexX.anim</a>

**shadertexX.anim = *anim_no* (int)**

Chỉ định kết cấu để gửi đến shader tùy chỉnh. các sprite được chỉ định ở đây có thể được sử dụng như kết cấu trong shader tùy chỉnh.
Bạn có thể xác định 1 hoặc 2 cho X, và gửi lên đến hai sprite.
Mỗi text có thể được gán một số sprite (spr) hoặc một số anim.
Lưu ý rằng vì các kết cấu được tải như dữ liệu thô, hình ảnh với bảng màu có thể không hiển thị chính xác như hiện tại.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.texX.anim`.

### <a name="changed_explod_shader_playerno">shader.playerno</a> (nightly build only)

**shader.playerno = *player_number* (int)**

Chỉ định số người chơi sở hữu shader được sử dụng.

### <a name="changed_explod_shader_shadow">shader.shadow</a> (nightly build only)

**shader.shadow = *shadow_flag* (boolean)**

Chỉ định nếu bóng nổ bị ảnh hưởng bởi Shader.

### <a name="changed_explod_shader_reflection">shader.reflection</a> (nightly build only)

**shader.reflection = *reflection_flag* (boolean)**

Định nghĩa nếu phản xạ nổ bị ảnh hưởng bởi shader.

### <a name="changed_explod_shader_afterimage">shader.afterimage</a> (nightly build only)

**shader.afterimage = *afterimage_flag* (boolean)**

Chỉ định nếu ảnh sau vụ nổ bị ảnh hưởng bởi shader.

### <a name="changed_explod_spriteplayerno_2">SpritePlayerNo</a>

**spriteplayerno = *playerno* (int)**

Các thông số này cho phép một vụ nổ sử dụng các sprite được chỉ định từ một nhân vật khác.

### <a name="changed_explod_syncid">syncid</a>

**syncid = *id* (int)**

Định nghĩa ID của một nhân vật để đồng bộ hóa với. Explod sẽ tập hợp với mục tiêu trong thứ tự rút ra. Nếu syncparams là 1, nó cũng sao chép các thuộc tính vẽ của mục tiêu (Phương vị, Scale, Angle, Trans, vv).

### <a name="changed_explod_synclayer">synclayer</a>

**synclayer = *layer* (int)**

Điều chỉnh trật tự vẽ so với nhân vật được chỉ định trong syncid.
* 0: cùng lớp với ký tự (tầm định).
* \> 0: được vẽ trước nhân vật.
* < 0: Được vẽ phía sau ký tự.

### <a name="changed_explod_syncparams">syncparams</a>

**syncparams = *value* (bool)**

Nếu được đặt lên 1, các tham số hình ảnh (Scale, Angle, Trans, vv) liên tục được sao chép từ nhân vật được chỉ định trong syncid.

### <a name="changed_explod_under">under</a>

Nếu được thiết lập lên 1 và vụ nổ là trên lớp 0, nó sẽ luôn được vẽ phía sau các thanh cứu hộ và bóng của nhân vật.

### <a name="changed_explod_window">window</a>

**window = *x1*, *y1*, *x2*, *y2* (float)**

Các tham số này lấy bốn con số (tương tự như định dạng của một hộp Clsn) tạo thành một hình chữ nhật bên ngoài mà các pixel sẽ không được hiển thị.

### <a name="changed_explod_xshear">xshear</a>

**xshear = *xshear* (float)**

Chỉ định số lượng cắt ngang để áp dụng cho vụ nổ.

### <a name="changed_explod_alpha">alpha</a>

**alpha = *source*, *dest* (int, int)**
Đặt nguồn và mục đích alpha được sử dụng bởi `trans`, như trong [Trans](State-controllers-(changed).md#changed_trans) cần `trans` được thiết lập.

### <a name="changed_explod_velocity">velocity</a>

**velocity = *x_vel*, *y_vel*, *z_vel* (float, float, float)**
Tên thay thế cho `vel`, chỉ được sử dụng khi `vel` không được xác định.

## <a name="changed_forcefeedback">Forcefeedback parameters</a>
Lưu ý: Các tham số dưới đây được coi là "mới" API" và bỏ qua tất cả `freq` và `ampl` các tham số của ForceFeedback. `ampl` được phớt lờ bất kể API dùng.

### <a name="changed_forcefeedback_lo">lo</a>

**lo = *lo_value* (int)**

Thiết lập tần số cho engine thổi phồng tần số thấp (dưới).

### <a name="changed_forcefeedback_hi">hi</a>

**hi = *hi_value* (int)**

Thiết lập tần số cho engine thổi phồng tần số cao (trái).

## <a name="changed_helper">Helper parameters</a>

### <a name="changed_helper_clsnproxy">ClsnProxy</a>

Nếu được thiết lập lên 1, bất kỳ sự chồng chéo nào với các hộp clsn của trợ lý sẽ thay vào đó ảnh hưởng đến người cha của nó như thể các hộp clsn của trợ lý là một phần của anim của người cha.

### <a name="changed_helper_extendsmap">ExtendsMap</a>

Nếu được đặt lên 1, bản đồ bậc cha được thừa kế bởi người trợ giúp.

### <a name="changed_helper_immortal">Immortal</a>

Nếu đặt lên 1, cuộc sống của người trợ giúp không thể được giảm xuống 0, mặc định là 0.

### <a name="changed_helper_inheritchannels">InheritChannels</a>

Nếu được đặt lên 1, trợ lý chia sẻ các kênh âm thanh của cha mẹ.

### <a name="changed_helper_inheritjuggle">InheritJuggle</a>

Nếu được đặt lên 1, các cuộc tấn công của người trợ giúp cũng cập nhật danh sách mục tiêu của cha mẹ và thêm vào các điểm đùa của cha mẹ. Ngoài ra, người trợ giúp sẽ thừa hưởng các điểm đùa của cha mẹ của mình chống lại kẻ thù bị tấn công.

### <a name="changed_helper_keyctrl">keyctrl</a>

Trong Mugen tham số này chấp nhận một giá trị int boolean duy nhất làm cho người trợ giúp có thể đọc lệnh nhập và thừa hưởng trạng thái gốc của nó -1 Ikemen GO, bên trên chức năng này, tham số tùy chọn chấp nhận nhiều giá trị hơn cho phép thừa kế trạng thái âm của gốc bổ sung (2 nghĩa là người hỗ trợ thừa hưởng trạng thái -2 của gốc của nó và như vậy).

```ini
keyctrl = 1, 3
```

### <a name="changed_helper_kovelocity">KOVelocity</a>

Nếu đặt lên 1, người trợ giúp sẽ bị ảnh hưởng bởi tăng KO Velocity (chữ vật thất bại bay qua màn hình), giống như người chơi bình thường.

### <a name="changed_helper_map">Map</a>

Các bản đồ của một người trợ giúp có thể được đặt ngay lập tức khi nó được tạo ra thông qua tổng hợp `map.<mapname>`.

```
helper{...; map.speed: 8; map.angle: 45}
```

### <a name="changed_helper_name">Name</a> (nightly build only)

Tên của một người trợ giúp bây giờ có thể sử dụng bất kỳ biểu hiện chuỗi nào.

```
helper{name: map(helper_name)}
```

### <a name="changed_helper_ownclsnscale">OwnClsnScale</a>

Một người trợ giúp với tham số này sẽ có quy mô hộp đụng độ của nó dựa trên các định vị `size.xscale` và `size.yscale` của riêng nó chứ không phải là gốc của nó.

### <a name="changed_helper_ownprojectile">OwnProjectile</a>

Một người trợ giúp với tham số này có thể sở hữu tên lửa của riêng mình thay vì người chơi gốc.
Lưu ý: Nếu một người trợ giúp bị phá hủy trong khi đạn còn hoạt động, đạn mất khả năng tương tác với các cầu thủ khác.

### <a name="changed_helper_preserve">Preserve</a>

Nếu được đặt lên 1, người trợ giúp sẽ không bị phá hủy sau khi bỏ qua vòng 1 và sẽ chuyển sang vòng tiếp theo, giống như người chơi bình thường.

### <a name="changed_helper_size">Size</a>

Các vĩnh viễn kích thước mới như `depth` và `weight` cũng có thể được gán cho những người trợ giúp khi tạo ra, với tiền tố `size`.

**size.depth = *top*, *bottom* (int, int)**
Nhìn [độ sâu](Character-features.md#cns_size_depth).

**size.weight = *weight* (int)**
Nhìn [trọng lượng](Character-features.md#cns_size_weight).

**size.pushfactor = *factor* (float)**
Nhìn [lực đẩy](Character-features.md#cns_size_pushfactor).

**Ví dụ:**
```ini
type = Helper
size.weight = 200
size.depth = 10, 10
```

### <a name="changed_helper_standby">Standby</a>

Những người trợ giúp thừa hưởng cờ chờ từ các ký tự gốc. Bằng cách sử dụng tham số này, một nhân vật có thể buộc một sự chờ cụ thể cho người trợ giúp của mình, bất kể giá trị chờ của chính ký tự.

## <a name="changed_hitby">HitBy parameters</a>

### <a name="changed_hitby_ikemenversion">IkemenVersion</a>

Trong Mugen, hành vi của `HitBy` (và `NotHitBy`Sự bất bại của người chơi được so sánh với kiểu quốc gia thực tế của kẻ thù thay vì Hitdef của họ `SCA` cờ. Nếu một nhân vật có `ikemenversion`, nó sẽ hoạt động như đã ghi chép.

### <a name="changed_hitby_newsyntax">New syntax</a>

`HitBy` (và `NotHitBy`) bây giờ cũng chấp nhận một cách tổng hợp tương tự như `HitOverride`, sử dụng `attr` và `slot` thay vì `value`.
Sự kết hợp mới này là cần thiết để sử dụng các tính năng mới.

**attr = *attr_string* (string)**
Tương tự như `value`.

**slot = *slot_no* (int)**
Chiếc khe để đặt, từ 0 đến 7.

**Ví dụ:** Equivalent code in old and new syntax:
```ini
[State -3, Old Syntax]
type = hitby
trigger1 = 1
value = SC, AP
time = 1

[State -3, New Syntax]
type = hitby
trigger1 = 1
attr = SC, AP
slot = 0
time = 1
```

### <a name="changed_hitby_clsn_group">clsn.group</a> (nightly build only)

**clsn.group = *box_type* (int)**

Xác định loại Clsn hộp bị ảnh hưởng. giá trị hợp lệ là `All`, `None`, `Clsn1`, `Clsn2`, `Size` và `Dummy`.
Theo mặc định là `All`.

### <a name="changed_hitby_clsn_indexp">clsn.index</a> (nightly build only)

**clsn.index = *box_index* (int)**

Xác định chỉ số của hộp Clsn bị ảnh hưởng.
Lỗi mặc định của `-1` (tất cả các hộp).

```
# Third Clsn2 is invulnerable to projectiles
hitBy{
    slot: 0;
    attr: SCA, AA, AT;
    clsn.group: clsn2;
    clsn.index: 2;
    time: 10;
}
```

### <a name="changed_hitby_stack">Stack</a>

**stack = *value* (bool)**

Sử dụng tham số này tạo ra một lỗ hổng xếp chồng với các lỗ hổng khác. Điều này cho phép thiết lập các kết hợp lỗ hổng trước đây không thể trong Mugen.

Ví dụ, làm cho một người chơi dễ bị tấn công thường xuyên và đạn không:

```ini
[State -2, Test]
type = hitby
trigger1 = 1
attr = S, AA
time = 1
slot = 0
stack = 1

[State -2, Test]
type = hitby
trigger1 = 1
attr = A, AP
time = 1
slot = 1
stack = 1
```

### <a name="changed_hitby_playerno">PlayerNo</a>

**playerno = *player_number* (int)**

Sử dụng tham số này giới hạn sự tổn thương cho một số người chơi cụ thể.

### <a name="changed_hitby_playerid">PlayerID</a>

**playerid = *player_id* (int)**

Sử dụng tham số này giới hạn sự dễ bị tổn thương cho một người chơi cụ thể ID.

## <a name="changed_hitdef">HitDef parameters</a>

chấp nhận [PalFX](State-controllers-(changed).md#changed_palfx) các tham số với `palfx.` ví dụ: `palfx.hue`. <!-- inherit: palfx prefix=palfx. -->

chấp nhận [EnvShake](State-controllers-(changed).md#changed_envshake) các tham số với `envshake.` ví dụ: `envshake.diradd`. <!-- inherit: envshake prefix=envshake. -->

chấp nhận [EnvShake](State-controllers-(changed).md#changed_envshake) các tham số với `fall.envshake.` ví dụ: `fall.envshake.diradd`. <!-- inherit: envshake prefix=fall.envshake. -->

### <a name="changed_hitdef_air_cornerpush_velmul">air.cornerpush.velmul (changed)</a> (nightly build only)

Hãy gặp `ground.cornerpush.velmul`.

### <a name="changed_hitdef_airguard_cornerpush_velmul">airguard.cornerpush.velmul (changed)</a> (nightly build only)

Hãy gặp `ground.cornerpush.velmul`.

### <a name="changed_hitdef_airjuggle">air.juggle (changed)</a>

Trong Mugen, tham số `air.juggle` chỉ được sử dụng bởi bộ điều khiển trạng thái `Projectile`. Các nhân vật với `ikemenversion` bây giờ có thể sử dụng tham số này trong một `Hitdef` để cập nhật điểm đùa của họ.

### <a name="changed_hitdef_air_velocity">air.velocity (changed)</a>

Các thông số này bây giờ lấy một giá trị thứ ba, nó chỉ định tốc độ z.

**air.velocity = *x_vel*, *y_vel*, *z_vel* (float, float, float)**

### <a name="changed_hitdef_airguard_velocity">airguard.velocity (changed)</a>

Các thông số này bây giờ lấy một giá trị thứ ba, nó chỉ định tốc độ z.

**airguard.velocity = *x_vel*, *y_vel*, *z_vel* (float, float, float)**

### <a name="changed_hitdef_animtype">animtype</a> (nightly build only)

Các thông số này bây giờ chấp nhận biểu hiện chuỗi. Kết quả phải là một tên kiểu đầy đủ, chẳng hạn như `light` hoặc `hard`.
Điều này cũng áp dụng cho các tham số `air.animtype` và `fall.animtype`, và cho các bộ điều khiển trạng thái khác sử dụng chúng.

Ví dụ:
`animtype = ifelse(random < 500, "light", "hard")`

### <a name="changed_hitdef_attackdepth">attack.depth</a>

**attack.depth = *z_dist_front*, *z_dist_back* (int, int)**

Định nghĩa phạm vi tấn công trong máy bay Z. Một cuộc tấn công sâu hơn tiếp cận sâu hơn vào hoặc ra khỏi máy bay Z `attack.depth` số lượng liên tục.

### <a name="changed_hitdef_attr">attr</a> (nightly build only)

Đoạn này bây giờ chấp nhận biểu hiện chuỗi. Kết quả được đọc như một giá trị `attr` thông thường.
Điều này cũng áp dụng cho các tham số `attr` của các bộ điều khiển trạng thái khác.

Ví dụ:
`attr = ifelse(random < 500, "S, NA", "A, SP")`

### <a name="changed_hitdef_dizzypoints">dizzypoints</a>

**dizzypoints = *hit_value* (int)**

Định nghĩa số điểm chóng mặt để cung cấp cho P2 nếu HitDef kết nối thành công. Nếu bỏ qua, nó mặc định là hit_damage (từ tham số "hư hại") nhân bằng giá trị của `Default.LifeToDizzyPointsMul` / `Super.LifeToDizzyPointsMul` được xác định trong data/common.const, quy mô bởi các nhân viên phòng thủ của mục tiêu nếu cần thiết.

### <a name="changed_hitdef_down_cornerpush_velmul">down.cornerpush.velmul (changed)</a> (nightly build only)

Hãy gặp `ground.cornerpush.velmul`.

### <a name="changed_hitdef_downrecover">down.recover</a>

**down.recover = *recover_flag* (bool)**

Định nghĩa này kiểm soát khả năng của kẻ thù để sử dụng "sự phục hồi nhanh chóng từ nằm xuống" sau khi bị đâm.

### <a name="changed_hitdef_downrecovertime">down.recovertime</a>

**down.recovertime = *recover_time* (int)**

Các thông số này xác định thời gian kẻ thù sẽ ở lại (trong trạng thái 5110) sau khi bị hạ xuống `data.liedown.time` liên tục `down.recover`, điều này cho phép một người có hiệu quả áp dụng "những trạng thái hạ cánh cứng" trên kẻ thù.

### <a name="changed_hitdef_down_velocity">down.velocity (changed)</a>

**down.velocity = *x_vel*, *y_vel*, *z_vel* (float, float, float)**

Các thông số này bây giờ lấy một giá trị thứ ba, nó chỉ định tốc độ z.

### <a name="changed_hitdef_envshakemul">envshake.mul</a>

**envshake.mul = *envshake_mul* (float)**

Đối với mỗi chu kỳ cúm, envshake.ampl được nhân bằng giá trị này.

### <a name="changed_hitdef_envshakedir">envshake.dir</a>

**envshake.dir = *angle* (int)**

Thay đổi hướng trong độ mà động đất được áp dụng. mặc định là 0. Đối với một âm âm, 90 sẽ làm cho màn hình rung từ trái sang phải.

### <a name="changed_hitdef_fallenvshakemul">fall.envshake.mul</a>

**fall.envshake.mul = *fall_envshake_mul* (float)**

Đối với mỗi chu kỳ fall.envshake, fall.envshake.ampl được nhân bằng giá trị này.

### <a name="changed_hitdef_fallenvshakedir">fall.envshake.dir</a>

**fall.envshake.dir = *angle* (int)**

Thay đổi hướng trong độ mà động đất được áp dụng. mặc định là 0. Đối với một âm âm, 90 sẽ làm cho màn hình rung từ trái sang phải.

### <a name="changed_hitdef_zvelocity">fall.zvelocity</a>

**fall.zvelocity = *fall_zvelocity* (float)**

Đây là tốc độ z mà P2 nhận được khi nhảy từ mặt đất trong trạng thái "đã" mặc định không thay đổi nếu bỏ qua.

### <a name="changed_hitdef_forcecrouch">forcecrouch</a>

**forcecrouch = *bvalue* (boolean int)**

Bắt buộc một đối thủ đứng phải cúi xuống khi bị đánh.

### <a name="changed_hitdef_ground_cornerpush_velmul">ground.cornerpush.velmul (changed)</a> (nightly build only)

Xác định độ soá để áp dụng cho cú đẩy góc `-1` làm cho sự chi phối phụ thuộc vào kiểu trạng thái của mục tiêu.
Các mặc định là -1 cho ký tự Ikemen và 0,7 cho ký tự Mugen.

### <a name="changed_hitdef_guard_cornerpush_velmul">guard.cornerpush.velmul (changed)</a> (nightly build only)

Hãy gặp `ground.cornerpush.velmul`.

### <a name="changed_hitdef_guard_ctrltime">guard.ctrltime</a> (nightly build only)

Nếu nhân vật có `ikemenversion`, `guard.ctrltime` mặc định là `guard.hittime` thay vì `guard.slidetime`, vì vậy kiểm soát trở lại khi sự ngập ngừng của người bảo vệ kết thúc.

### <a name="changed_hitdef_guardpoints">guardpoints</a>

**guardpoints = *hit_value* (float)**

Định nghĩa số điểm bảo vệ để cho P2 nếu HitDef này được bảo vệ. Nếu bỏ qua, nó mặc định là hit_damage (từ tham số "hư hại") nhân bằng giá trị của `Default.LifeToGuardPointsMul` / `Super.LifeToGuardPointsMul` được xác định trong data/common.const, quy mô bởi các nhân viên phòng thủ của mục tiêu nếu cần thiết.

### <a name="changed_hitdef_guardflag">guardflag</a>

Hãy gặp `hitflag`.

### <a name="changed_hitdef_ground_type">ground.type</a> (nightly build only)

Các thông số này bây giờ chấp nhận biểu hiện chuỗi. Kết quả phải là một tên kiểu đầy đủ, chẳng hạn như `high` hoặc `low`.
Điều này cũng áp dụng cho tham số `air.type`, và cho các bộ điều khiển trạng thái khác sử dụng chúng.

Ví dụ:
`ground.type = ifelse(random < 500, "high", "low")`

### <a name="changed_hitdef_ground_velocity">ground.velocity (changed)</a>

Các thông số này bây giờ lấy một giá trị thứ ba, nó chỉ định tốc độ z.

**ground.velocity = *x_vel*, *y_vel*, *z_vel* (float, float, float)**

### <a name="changed_hitdef_guard_dist">guard.dist (changed)</a>

**guard.dist = *x_dist_front*, *x_dist_back* (int, int)**

Các thông số này bây giờ lấy một giá trị thứ hai. Nó xác định khoảng cách mà một người chơi có thể tấn công phía sau kẻ thù và vẫn cho phép họ vào bảo vệ gần. giá trị thứ hai mặc định là 0.

### <a name="changed_hitdef_guard_width">guard.dist.width</a>

**guard.dist.width = *x_dist_front*, *x_dist_back* (int, int)**

Hình ngữ pháp thay thế cho guard.dist, để phù hợp với `guard.dist.height` và `guard.dist.depth`.

### <a name="changed_hitdef_guard_height">guard.dist.height</a>

**guard.dist.height = *y_dist_top*, *y_dist_bottom* (int, int)**

Định nghĩa khoảng cách dọc (giãn độ) trong đó một người chơi tấn công có thể trigger bảo vệ gần gũi của kẻ thù.

**guard.dist.depth = *z_dist_top*, *z_dist_bottom* (int, int)**

Định nghĩa phạm vi độ sâu (gần trục Z) trong đó tấn công của một người chơi có thể trigger đường độ mặc định là 4, 4.

### <a name="changed_hitdef_guard_velocity">guard.velocity (changed)</a>

**guard.velocity = *x_vel*, *y_vel*, *z_vel* (float, float, float)**

Các thông số này bây giờ lấy một giá trị thứ hai và thứ ba. nó chỉ định tốc độ bảo vệ Y và Z.

### <a name="changed_hitdef_guardsparkangle">guard.sparkangle</a>

**guard.sparkangle = *angle_value* (float)**

Định nghĩa sự xoay chuyển của tia lửa bảo vệ trực tiếp từ Hitdef.

### <a name="changed_hitdef_guardsparksclae">guard.sparkscale</a>

**guard.sparkscale = *x_scale*, *y_scale* (float, float)**

Định nghĩa quy mô của tia lửa bảo vệ trực tiếp từ Hitdef. Tầm định là 1, 1 (không thay đổi).

### <a name="changed_hitdef_stand.friction">stand.friction</a>

**stand.friction = *friction_value* (float)**

Tháo qua các liên tục Movement.Stand.Friction của đối thủ trong khi họ đang ở trạng thái đã gây ra bởi HitDef này.

### <a name="changed_hitdef_crouch.friction">crouch.friction</a>

**crouch.friction = *friction_value* (float)**

Tháo qua các liên tục Movement.Crouch.Friction của đối thủ trong khi họ đang ở trạng thái đã gây ra bởi HitDef này.

### <a name="changed_hitdef_guardsoundchannel">guardsound.channel</a>

**guardsound.channel = *channel_no* (int)**

Định nghĩa cho các kênh âm thanh của người chơi mà âm thanh bảo vệ nên chơi trên. Nếu bỏ qua, channel_no mặc định là -1, có nghĩa là âm thanh sẽ chơi trên bất kỳ kênh miễn phí nào.

### <a name="changed_hitdef_hitflag">hitflag</a> (nightly build only)

Đoạn này bây giờ chấp nhận biểu hiện chuỗi. Kết quả được đọc như một giá trị `hitflag` thông thường.
Điều này cũng áp dụng cho các tham số `hitflag`/`guardflag` của các bộ điều khiển trạng thái khác.

Ví dụ:
`hitflag = ifelse(random < 500, "M", "A")`

### <a name="changed_hitdef_hitsoundchannel">hitsound.channel</a>

**hitsound.channel = *channel_no* (int)**

Định nghĩa cho các kênh âm thanh của người chơi mà hitsound nên chơi trên. Nếu bỏ qua, channel_no mặc định là -1, có nghĩa là âm thanh sẽ chơi trên bất kỳ kênh miễn phí nào.

### <a name="changed_hitdef_ignorereversaldef">ignorereversaldef</a>

**ignorereversaldef = *value* (bool)**

Nếu được đặt lên 1, HitDef sẽ bỏ qua bất kỳ ReversalDef hoạt động trên đối thủ, đánh chúng bình thường.

### <a name="changed_hitdef_keepstate">keepstate</a>

**keepstate = *value* (bool)**

Nếu được đặt lên 1, hit sẽ áp dụng hiệu ứng (hư hại, hitpause, vv) nhưng đối thủ sẽ không thay đổi sang trạng thái gethit.

### <a name="changed_hitdef_maxdist">maxdist (changed)</a>

Các tham số này bây giờ lấy một giá trị thứ ba. nó chỉ định Z maxdist.

### <a name="changed_hitdef_mindist">mindist (changed)</a>

Đoạn này bây giờ lấy một giá trị thứ ba. Nó xác định mindist Z.

### <a name="changed_hitdef_missonoverride">missonoverride </a>

**missonoverride = *bvalue* (boolean int)**

Các tham số này cho phép bạn lựa chọn liệu một HitDef sẽ bị bỏ qua hay không nếu nó sẽ được vượt qua ((HitOverride), mặc định, nó chỉ bị bỏ qua nếu P1StateNo, P2StateNo, hoặc P2GetP1State được chỉ định.
P1StateNo và P2StateNo không áp dụng nếu hit bị bỏ qua.

### <a name="changed_hitdef_nochainid">nochainID (changed)</a>

Các tham số này bây giờ chấp nhận lên đến 8 giá trị, lên từ 2.

### <a name="changed_hitdef_p1sprpriority">p1sprpriority</a>

Trong Mugen, giá trị mặc định cho tham số này không trực quan và thường trở thành một vấn đề.

### <a name="changed_hitdef_p2clsncheck">p2clsncheck</a>

**p2clsncheck = *clsn_type* (string)**

Các giá trị hợp lệ là `None`, `Clsn1`, `Clsn2`, `Size` và `Dummy` (nightly build only).
Theo truyền thống, các trò chơi chiến đấu kiểm tra ném với hộp `Size`.

### <a name="changed_hitdef_p2clsnrequire">p2clsnrequire</a>

**p2clsnrequire = *clsn_type* (string)**

Các thông số này ngăn chặn một cú đánh xảy ra nếu đối thủ không có một loại hộp va chạm cụ thể, bất kể chúng chồng chéo với người chơi hay không.

Lưu ý: Tất cả các nhân vật Mugen được tạo ra dựa trên giả định rằng thiếu `Clsn2` làm cho chúng trở nên không bị tổn thương. Do đó, nếu một nhân vật được thiết kế để tương thích với các nhân vật Mugen khác, tham số này nên được sử dụng khi kiểm tra đánh vào các loại hộp va chạm khác.

### <a name="changed_hitdef_redlife">redlife</a>

**redlife = *hit_value*, *guard_value* (int)**

Định nghĩa số lượng mạng đỏ để cung cấp cho P2 nếu HitDef kết nối thành công. Nếu bỏ qua, nó mặc định là hit_damage (từ tham số "hư hại") nhân bằng giá trị của `Default.LifeToRedLifeMul` / `Super.LifeToRedLifeMul` được xác định trong data/common.const, quy mô bởi nhân số phòng thủ của mục tiêu nếu cần thiết. Giá trị thứ hai bổ sung là tùy chọn và gán một lượng mạng đỏ bảo vệ cho P2.

### <a name="changed_hitdef_score">score</a>

**score = *p1_value*, *p2_value* (float)**

Định nghĩa giá trị điểm cộng cho số điểm P1 và P2.

### <a name="changed_hitdef_snap">snap</a>

Các thông số này bây giờ thực sự sử dụng giá trị thứ ba. nó chỉ định P2 Pos Z.
`snap` đưa ra 4 lập luận, lần thứ 4 là thời gian nhanh.

### <a name="changed_hitdef_sparkangle">sparkangle</a>

**sparkangle = *angle_value* (float)**

Chỉ định quay hitspark trực tiếp từ Hitdef.

### <a name="changed_hitdef_sparksclae">sparkscale</a>

**sparkscale = *x_scale*, *y_scale* (float, float)**

Định nghĩa quy mô của tia lửa hit trực tiếp từ Hitdef. Tầm định đến 1, 1 (không thay đổi).

### <a name="changed_hitdef_teamside">teamside</a>

Làm cho HitDef được coi như một cuộc tấn công từ TeamSide bạn chỉ định (tương tự như trigger của TeamSide).

Khi được sử dụng với `Projectile`, thiết lập một bên đội khác với người chơi sẽ cho phép đạn bắn vào chủ sở hữu của nó và tương tác với các đạn khác từ cùng một người chơi.

### <a name="changed_hitdef_unhittabletime">unhittabletime</a>

**unhittabletime = *p1_time*, *p2_time* (int)**

Làm cho người chơi hoặc kẻ thù bất khả chiến thắng cho số lượng khung được chỉ định sau khi đánh.
Lập mặc định là `p1_pausetime + 1, p1_pausetime + 1` cho các cuộc tấn công thuộc tính, `0, p1_pausetime + 1` cho ReversalDef, hoặc `-1, -1` nếu không.

### <a name="changed_hitdef_xaccel">xaccel</a>

**xaccel = *accel* (float)**

Chỉ định tốc độ x để truyền cho P2 nếu hit kết nối.
Vì lý do tương thích ngược, tốc độ này không được sử dụng theo mặc định, vì nó không được gọi bởi `common1.cns`.

### <a name="changed_hitdef_zaccel">zaccel</a>

**zaccel = *accel* (float)**

Chỉ định tốc độ z để truyền cho P2 nếu hit kết nối.
Vì lý do tương thích ngược, tốc độ này không được sử dụng theo mặc định, vì nó không được gọi bởi `common1.cns`.

### <a name="changed_hitdef_sprpriority">sprpriority</a>

**sprpriority = *drawing_priority* (int)**
Tên thay thế cho `p1sprpriority`, được giữ DOS M.U.G.E.NChỉ được sử dụng khi `p1sprpriority` không được xác định.

### <a name="changed_hitdef_n">n (velocity preservation)</a> (nightly build only)

Các tham số ground.velocity, air.velocity, down.velocity, guard.velocity, airguard.velocity chấp nhận `n` thay vì bất kỳ thành phần tốc độ nào (X, Y hoặc Z).

Sử dụng `n` bảo tồn tốc độ hiện tại của P2 trên trục tương ứng khi cuộc tấn công kết nối.

**Ví dụ:**
```ini
ground.velocity = n, -5, n
```

## <a name="changed_hitoverride">HitOverride parameters</a>

### <a name="changed_hitoverride_allowpalfx">allowpalfx</a> (nightly build only)

**allowpalfx = *value* (bool)**

Nếu được thiết lập là 1, một hit bị bỏ qua vẫn có thể áp dụng Hit PalFX đến mục tiêu.

### <a name="changed_hitoverride_forceguard">forceguard</a>

**forceguard = *value* (bool)**

Nếu được đặt lên 1, một cuộc đảo ngược thành công sẽ được coi là một cuộc tấn công được bảo vệ.

### <a name="changed_hitoverride_guardflag">guardflag</a>

**guardflag = *hit_flags* (string)**

Chỉ có những cú đánh chứa các lá cờ cụ thể trong `guardflag` của họ sẽ bị bỏ qua.

### <a name="changed_hitoverride_guardflagnot">guardflag.not</a>

**guardflag.not = *hit_flags* (string)**

Các bài có các lá cờ được chỉ định trong `guardflag` của họ sẽ không bị bỏ qua.

**Ví dụ:**
```ini
[State Test]; Override attacks that can be blocked standing but not crouching (overheads)
type = HitOverride
trigger1 = 1
attr = SCA, AA
guardflag = H
guardflag.not = L
```

### <a name="changed_hitoverride_keepstate">keepstate</a>

**keepstate = *value* (bool)**

Nếu đặt lên 1, nhân vật sẽ bỏ qua một hit mà không thay đổi trạng thái.

## <a name="changed_hitvelset">HitVelSet parameters</a>

### <a name="changed_hitvelset_z">Z</a>

**z = *z_flag* (int)**

Một lá cờ không bằng 0 có nghĩa là thay đổi thành phần z của tốc độ của người chơi thành tốc độ gethit.

## <a name="changed_modifyexplod">ModifyExplod parameters</a>

Tự chấp nhận tất cả [Vụ nổ](State-controllers-(changed).md#changed_explod) các tham số. <!-- inherit: explod -->

### <a name="changed_modifyexplod_ikemenversion">IkemenVersion</a>

Nói chung, các nhân vật với `ikemenversion` có thể thay đổi vụ nổ của họ một cách tự do hơn.

Ngoài ra, nếu một nhân vật có `ikemenversion`, việc sửa đổi một bộ hẹn giờ nổ như `bindtime` hoặc `removetime` sẽ sử dụng khung hiện tại như thời gian tham chiếu. Ví dụ, nếu `removetime` được sửa đổi thành 10, vụ nổ sẽ được loại bỏ 10 khung sau đó, bất kể thời gian ban đầu là gì.

### <a name="changed_modifyexplod_anim">anim</a>

Điều chỉnh `anim` parameter của một Explod hiện có `ikemenversion`.

### <a name="changed_modifyexplod_animelem">animelem</a>

Thay đổi tham số `animelem` của một Explod hiện có.

### <a name="changed_modifyexplod_animelemtime">animelemtime</a>

Thay đổi tham số `animelemtime` của một Explod hiện có.

### <a name="changed_modifyexplod_ignorehitpause">ignorehitpause</a>

Điều chỉnh `ignorehitpause` parameter của một Explod hiện có `ikemenversion`.

### <a name="changed_modifyexplod_index">index</a>

Chỉ số của vụ nổ sẽ bị ảnh hưởng.

### <a name="changed_modifyexplod_space">space</a>

Điều chỉnh `space` parameter của một Explod hiện có `ikemenversion`.

### <a name="changed_modifyexplod_under">under</a>

Thay đổi tham số `under` của một Explod hiện có.

## <a name="changed_nothitby">NotHitBy parameters</a>

Tự chấp nhận tất cả [HitBy](State-controllers-(changed).md#changed_hitby) các tham số. <!-- inherit: hitby -->

## <a name="changed_palfx">PalFx parameters</a>

### <a name="changed_palfx_invertblend">invertblend</a>

**invertblend = *blend_mode* (int)**

Chuyển đổi chế độ hỗn hợp hiện tại nếu bật để Sub trở thành Add và Add trở thành Sub.

Đối với PalFx nó chấp nhận 4 giá trị:
* 0 = Thiếu năng lực (Mugen 1.0 hành vi pha trộn)
* 1 = Được kích hoạt (Mugen 1.0 hành vi pha trộn)
* -1 = Thiếu năng lực (Mugen 1.1 hành vi pha trộn)
* 2 = Được kích hoạt (Mugen 1.1 hành vi pha trộn)

If character MugenVersion is 1.1 and invertall = 1 and if invertblend param is omitted, it inverts blend by default. For all other MugenVersion invertblend is 0 if omitted.

### <a name="changed_palfx_hue">hue</a>

**hue = *value* (int)**

Điều này ảnh hưởng đến mức độ màu sắc của bảng màu.

### <a name="changed_palfx_sinmul">sinmul</a>

**sinmul = *ampl_r*, *ampl_g*, *ampl_b*, *period* (int)**

Tương tự như tham số "sinadd" nhưng thay vào đó nó tạo ra hiệu ứng liên quan đến tham số "mul".

### <a name="changed_palfx_sincolor">sincolor</a>

**sincolor = *ampl*, *period* (int)**

Tương tự như tham số "sinadd" nhưng thay vào đó nó tạo ra hiệu ứng liên quan đến tham số "màu".

### <a name="changed_palfx_sinhue">sinhue</a>

**sinhue = *ampl*, *period* (int)**

Tương tự như tham số "sinadd" nhưng thay vào đó nó tạo ra hiệu ứng liên quan đến tham số "hue".

### <a name="changed_palfx_scroll">scroll</a> (nightly build only)

**scroll = *value* (float)**

Chuyển độ sáng của màu sắc và lôi xung quanh từ phía sau rực rỡ sang tối, trong khi giữ sự bão hòa của chúng.
`256` là một vòng hoàn toàn, mang lại màu sắc ban đầu.
Tạo ra hiệu ứng đạp xe retro.

### <a name="changed_palfx_sinscroll">sinscroll</a> (nightly build only)

**sinscroll = *ampl*, *period* (int)**

Tương tự như tham số "sinadd" nhưng thay vào đó nó tạo ra một hiệu ứng liên quan đến tham số "scroll".

### <a name="changed_palfx_waveform">waveform</a> (nightly build only)

**waveform = *wave_shape* (string)**

Đặt hình dạng sóng của tất cả các tham số "sin".
- `sine`: sóng trơn. Đây là mặc định.
- `saw`: tăng với tốc độ ổn định, sau đó giảm lại ngay lập tức.
- `triangle`: tăng và giảm với tốc độ ổn định.
- `square`: nhảy giữa các giá trị cao và thấp.

Cũng chấp nhận biểu hiện chuỗi. Mỗi hình dạng sử dụng cùng phạm vi như `sine`.
`saw` hữu ích cho các hiệu ứng vòng tròn: với một độ rộng của một nửa vòng tròn (`sinhue = 256, period` hoặc `sinscroll = 128, period`), màu sắc đi qua một vòng tròn đầy đủ với tốc độ ổn định và vòng tròn mà không có một bước nhảy hiển thị.

## <a name="changed_parentvar">ParentVarAdd, ParentVarSet parameters</a>

Tự chấp nhận tất cả [VarSet](State-controllers-(changed).md#changed_varset) các tham số, bao gồm `sysv` và `sysfv`. <!-- inherit: varset -->
ParentVarAdd thêm vào biến như VarAdd.

## <a name="changed_playerpush">PlayerPush parameters</a>

### <a name="changed_playerpush_priority">Priority</a>

`PlayerPush` bây giờ chấp nhận một tham số `priority`. Một người chơi có ưu tiên cao hơn không thể bị đẩy bởi một người chơi có ưu tiên thấp hơn và cũng sẽ đẩy họ ra khỏi một góc giai đoạn.

### <a name="changed_playerpush_affectteam">AffectTeam</a>
**affectteam = *team_type* (string)**

xác định các cầu thủ của đội nào có thể bị đẩy.

 - F: Chỉ cho phép các đồng minh bị đẩy ra ngoài (kẻ thù sẽ đi qua)
 - B: Đẩy cả đồng minh và kẻ thù
 - E: Đẩy chỉ kẻ thù (đặc định)

## <a name="changed_playsnd">PlaySnd parameters</a>

### <a name="changed_playsnd_priority">Priority</a>

**priority = *snd_priority* (int)**

Đặt ưu tiên của âm thanh. Không làm gì khi kênh không được chỉ định. Một âm thanh với ưu tiên cao hơn sẽ không bị gián đoạn bởi âm thanh với ưu tiên thấp hơn.

### <a name="changed_playsnd_loopstart">LoopStart</a>

**loopstart = *loop_start_sample* (int)**

Đặt mẫu để bắt đầu vòng lặp từ.

### <a name="changed_playsnd_loopend">LoopEnd</a>

**loopend = *loop_end_sample* (int)**

Đặt mẫu để kết thúc vòng lặp tại.

### <a name="changed_playsnd_startposition">StartPosition</a>

**startposition = *start_sample* (int)**

Đặt mẫu để bắt đầu chơi từ.

### <a name="changed_playsnd_loopcount">LoopCount</a>

**loopcount =** *loop_count*

Nếu thiết lập, sẽ chơi âm thanh *loop_count* số lần trước khi dừng `loop` tham số.

### <a name="changed_playsnd_stopongethit">StopOnGetHit</a>

**stopongethit = *stop* (bool)**

Các thông số này làm cho âm thanh bị gián đoạn nếu người chơi bị đánh.

### <a name="changed_playsnd_stoponchangestate">StopOnChangeState</a>

**stoponchangestate = *stop* (bool)**

Các thông số này làm cho âm thanh bị gián đoạn nếu người chơi thay đổi trạng thái.

### <a name="changed_playsnd_volume">Volume</a>

**volume = *volume* (int)**
Điều chỉnh khối lượng từ các phiên bản cũ của M.U.G.E.N. Thêm * khối lượng* × 25 / 128 vào quy mô khối lượng. Sử dụng `volumescale` thay vào đó.

## <a name="changed_posvel">PosAdd, PosSet, VelAdd, VelMul, VelSet parameters</a>

### <a name="changed_posvel_z">Z</a>

**z = *z_value* (float)**
Phần của trục Z, được sử dụng như `x` và `y`.

## <a name="changed_projectile">Projectile parameters</a>

chấp nhận [AfterImage](State-controllers-(changed).md#changed_afterimage) các tham số với `afterimage.` ví dụ: `afterimage.palhue`. <!-- inherit: afterimage prefix=afterimage. -->

chấp nhận [ShaderSet](State-controllers-(new).md#new_shaderset) các thông số với tiền tố `shader.`, ví dụ `shader.name`. (nightly build only) <!-- inherit: shaderset prefix=shader. -->

### <a name="changed_projectile_ikemenversion">IkemenVersion</a>

Trong MUGEN, trái ngược với tài liệu của nó, các projectile không hỗ trợ các tham số ChainID và NochainID. Hành vi này đã được sao chép theo mặc định trong Ikemen GO. Tuy nhiên, khi `ikemenversion` của một nhân vật không phải 0, các projectile thực sự tính đến các tham số này.

### <a name="changed_projectile_projangle">ProjAngle</a>

Định nghĩa góc để xoay chuyển động Projectile.

### <a name="changed_projectile_projxangle">ProjXAngle</a>

Chỉ định X góc của hoạt hình Projectile.

### <a name="changed_projectile_projyangle">ProjYAngle</a>

Định nghĩa bộ phim hoạt hình của Bộ phim Projectile

### <a name="changed_projectile_projclsnangle">ProjClsnAngle</a>

Định nghĩa góc cho các hộp va chạm của đạn, bằng độ.

### <a name="changed_projectile_projclsnscale">ProjClsnScale</a>

Định nghĩa quy mô hộp va chạm cho tên lửa.

### <a name="changed_projectile_projdepthbound">ProjDepthBound</a>

Giống như `projedgebound` nhưng cho không gian Z, xác định được tên lửa có thể đi xa bao nhiêu bên ngoài giới hạn của Z trước khi bị loại bỏ.

### <a name="changed_projectile_projlayerno">ProjLayerNo</a>

Định nghĩa được lớp nào mà tên lửa nên được vẽ. Giá trị hợp lệ là -1, 0 và 1.

### <a name="changed_projectile_projfocallenth">ProjFocalLength</a>

Độ dài trọng tâm của chiếu. Không làm gì khi chiếu không phải là quan điểm hoặc quan điểm2.

### <a name="changed_projectile_projprojection">ProjProjection</a>

ảnh hưởng đến cách đạn được vẽ khi xangle hoặc yangle không bằng 0.

 - orthographic: Giá trị mặc định, tên lửa được vẽ bằng cách sử dụng chiếu orthographic.
 - góc nhìn: Các viên đạn được vẽ bằng cách sử dụng chiếu góc nhìn. Sự biến dạng bị ảnh hưởng bởi vị trí của sprite so với trung tâm màn hình.
 - perspective2: Các projectile được vẽ bằng cách sử dụng chiếu góc nhìn.

### <a name="changed_projectile_projreflection">ProjReflection</a>

Nếu 0, vô hiệu hóa phản xạ trên đạn bất kể màu bóng của nó. Nếu 1, cho phép phản chiếu trên đạn bất kể màu bóng của nó.

### <a name="changed_projectile_projwindow">ProjWindow</a>

Các tham số này lấy bốn con số (tương tự như định dạng của một hộp Clsn) tạo thành một hình chữ nhật bên ngoài mà các pixel sẽ không được hiển thị.

### <a name="changed_projectile_projxshear">ProjXshear</a>

Định nghĩa số lượng cắt ngang để áp dụng cho đạn.

### <a name="changed_projectile_shader">Shader</a>

**shader = "*shader_name*" (string)**

Chỉ định tên của shader tùy chỉnh hiện đang tải sẽ áp dụng shader đó cho Projectile.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.name`.

### <a name="changed_projectile_shadertime">ShaderTime</a>

**shadertime = *time* (int)**

Việc xác định tham số này sẽ loại bỏ shader tùy chỉnh sau khi nó đã được hiển thị cho số ticks được chỉ định. Giá trị mặc định là -1.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.time`.

### <a name="changed_projectile_shader_paramx">ShaderParam.pX</a>

**shaderparam.pX = *value* (float)**

Chỉ định giá trị để gửi đến shader tùy chỉnh. Giá trị được chỉ định ở đây có thể được sử dụng như một biến trong shader tùy chỉnh.
X được giới hạn từ 0 đến 15, và tối đa 16 giá trị có thể được gửi.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.paramX`.

### <a name="changed_projectile_shadertexx.spr">ShaderTexX.spr</a>

**shadertexX.spr = *group*, *image* (int, int)**

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.texX.spr`.

### <a name="changed_projectile_shadertexx.anim">ShaderTexX.anim</a>

**shadertexX.anim = *anim_no* (int)**

Chỉ định kết cấu để gửi đến shader tùy chỉnh. các sprite được chỉ định ở đây có thể được sử dụng như kết cấu trong shader tùy chỉnh.
Bạn có thể xác định 1 hoặc 2 cho X, và gửi lên đến hai sprite.
Mỗi text có thể được gán một số sprite (spr) hoặc một số anim.
Lưu ý rằng vì các kết cấu được tải như dữ liệu thô, hình ảnh với bảng màu có thể không hiển thị chính xác như hiện tại.

Lưu ý: Trong buổi tối xây dựng tổng hợp thay đổi thành `shader.texX.anim`.

### <a name="changed_projectile_shader_playerno">shader.playerno</a> (nightly build only)

**shader.playerno = *player_number* (int)**

Chỉ định số người chơi sở hữu shader được sử dụng.

### <a name="changed_projectile_shader_shadow">shader.shadow</a> (nightly build only)

**shader.shadow = *shadow_flag* (boolean)**

Chỉ định nếu bóng đạn bị ảnh hưởng bởi shader.

### <a name="changed_projectile_shader_reflection">shader.reflection</a> (nightly build only)

**shader.reflection = *reflection_flag* (boolean)**

Định nghĩa nếu phản xạ đạn bị ảnh hưởng bởi shader.

### <a name="changed_projectile_shader_afterimage">shader.afterimage</a> (nightly build only)

**shader.afterimage = *afterimage_flag* (boolean)**

Chỉ định nếu hình ảnh sau của đạn bị ảnh hưởng bởi shader.

## <a name="changed_removeexplod">RemoveExplod parameters</a>

### <a name="changed_removeexplod_index">index</a>

Chỉ số của vụ nổ sẽ bị ảnh hưởng.

## <a name="changed_reversaldef">ReversalDef parameters</a>

ReversalDef cũng có thể sử dụng các tham số HitDef mới.

### <a name="changed_reversaldef_reversalguardflag">reversal.guardflag</a>

**reversal.guardflag = *hit_flags* (string)**

Chỉ có những cú đánh chứa các lá cờ cụ thể trong `guardflag` của họ sẽ được đối phó.

### <a name="changed_reversaldef_reversalguardflagnot">reversal.guardflag.not</a>

**reversal.guardflag.not = *hit_flags* (string)**

Những lần đánh bao gồm các lá cờ được chỉ định trong `guardflag` của họ sẽ không bị phản đối.

**Ví dụ:**
```ini
[State Test]; Counter attacks that can be blocked crouching but not standing (lows)
type = ReversalDef
trigger1 = 1
reversal.attr = SCA, AA
reversal.guardflag = L
reversal.guardflag.not = H
```

## <a name="changed_screenbound">ScreenBound parameters</a>

### <a name="changed_screenbound_value">Value</a> (nightly build only)

**value = *bound_x*, *bound_z* (boolean, boolean)**

Giá trị đầu tiên kiểm soát liệu nhân vật có được giữ trên màn hình trong X hay không. Giá trị tùy chọn thứ hai kiểm soát việc chứa trong Z. Nếu chỉ có một giá trị được đưa ra, nó áp dụng cho cả hai trục. Nếu tham số bị bỏ qua, cả hai cờ mặc định là 0.

Ví dụ, `value = 0, 1` cho phép nhân vật rời khỏi các bên trong khi giữ chuyển động Z của nó trong sân đấu [Lề màn hình Z](Stage-features.md#new_bound_zscreentop) Sử dụng [Độ sâu](State-controllers-(new).md#new_depthbound) để kiểm soát giới hạn vật lý Z.

### <a name="changed_screenbound_stagebound">StageBound</a>

Cho phép một nhân vật bỏ qua trái và phải từ sân đấu.

**Lưu ý:**
Các thông số này đã bị lỗi trong xây dựng ban đêm `value` tham số.
Sử dụng tham số là không hoạt động, nhưng loại bỏ nó được khuyến khích cho mã ZSS.

## <a name="changed_selfstate">SelfState parameters</a>

### <a name="changed_selfstate_readplayerid">ReadPlayerID</a>

Thay đổi vào trạng thái của nhân vật với người chơi được chỉ định ID. Nếu thành công, nó sẽ đưa nhân vật với PlayerID được chỉ định đến trạng thái được chọn.

Xem thêm [ChangeState](State-controllers-(changed).md#changed_changestate).

## <a name="changed_sprpriority">SprPriority Parameters</a>

### <a name="changed_sprpriority_layerno">LayerNo</a>

**layerno = *layer_number* (int)**

Thay đổi số lớp mà người chơi được rút trên. giá trị hợp lệ là -1, 0 và 1.
[TODO - Liên kết với lời giải thích về trật tự vẽ lớp]

**Ví dụ:**
```ini
[State Test]
type = SprPriority
trigger1 = Time = 0
value = 5
layerno = -1
```

## <a name="changed_statetypeset">StateTypeSet</a> (nightly build only)

### <a name="changed_statetypeset_movetype">MoveType</a>

Type `U` cũng có thể được sử dụng. cùng một chức năng như trong StateDef: giữ cho `moveType` không thay đổi.
Sự thay đổi này chủ yếu là vì sự nhất quán của mã nguồn.

### <a name="changed_statetypeset_statetype">StateType</a>

Type `U` cũng có thể được sử dụng. cùng một chức năng như trong StateDef: giữ cho `stateType` không thay đổi.
Sự thay đổi này chủ yếu là vì sự nhất quán của mã nguồn.

### <a name="changed_statetypeset_strings">String expressions</a>

Tất cả các tham số bây giờ chấp nhận biểu hiện chuỗi.

Ví dụ:
`statetype = ifelse(random < 500, "S", "C")`

### <a name="changed_statetypeset_value">Value</a>

**value = *state_type* (string)**
Tên thay thế cho `statetype`, chỉ được sử dụng khi `statetype` không được xác định.

## <a name="changed_stopsnd">StopSnd parameters</a>

### <a name="changed_stopsnd_channel">Channel</a>

Mugen cho phép dừng tất cả các âm thanh cho tất cả người chơi với `channel = -1`, nhưng không có cách nào để ngăn chặn chỉ các kênh âm thanh của người chơi `channel = -2` sẽ làm điều đó.

## <a name="changed_superpause">SuperPause</a>

Tự chấp nhận tất cả [Hỗng nghỉ](https://potsmugen.github.io/ikemen-merged-docs/sctrl#pause-old) các tham số. <!-- inherit: pause -->

### <a name="changed_superpause_brightness">Brightness</a>

Xác định màn hình nên tối đến mức nào trong thời gian tạm dừng. Giá trị hợp lệ nằm giữa 0 (mục đen) và 255 (không thay đổi) `darken` tham số).

## <a name="changed_targetbind">TargetBind parameters</a>

### <a name="changed_targetbind_index">Index</a>

Chỉ số mục tiêu bị ảnh hưởng.

### <a name="changed_targebind_pos">Pos (changed)</a>

**pos = *x_pos*, *y_pos*, *pos_z* (float, float, float)**

Các tham số này bây giờ lấy một giá trị thứ ba, xác định sự thay đổi từ trục z của người chơi để liên kết mục tiêu với.

## <a name="changed_targetfacing">TargetFacing parameters</a>

### <a name="changed_targetfacing_index">Index</a>

Chỉ số mục tiêu bị ảnh hưởng.

## <a name="changed_targetlifeadd">TargetLifeAdd parameters</a>

### <a name="changed_targetlifeadd_dizzy">Dizzy</a>

Nếu được đặt vào 1, cho phép chuyển đổi hỗ trợ chuyển đổi đến điểm chóng mặt bằng cách sử dụng const `Default.LifeToDizzyPointsMul` / `Super.LifeToDizzyPointsMul`.

### <a name="changed_targetlifeadd_index">Index</a>

Chỉ số mục tiêu bị ảnh hưởng.

### <a name="changed_targetlifeadd_redlife">RedLife</a>

**redlife = *redlife_flag* (bool)**
Nếu được thiết lập là 1, cho phép chuyển đổi cuộc sống sang mạng đỏ hỗ trợ sử dụng const `Default.LifeToRedLifeMul` / `Super.LifeToRedLifeMul`.

## <a name="changed_targetpoweradd">TargetPowerAdd parameters</a>

### <a name="changed_targetpoweradd_index">Index</a>

Chỉ số mục tiêu bị ảnh hưởng.

## <a name="changed_targetstate">TargetState parameters</a>

### <a name="changed_targetstate_index">Index</a>

Chỉ số mục tiêu bị ảnh hưởng.

## <a name="changed_targetveladd">TargetVelAdd parameters</a>

### <a name="changed_targetveladd_index">Index</a>

Chỉ số mục tiêu bị ảnh hưởng.

### <a name="changed_targetveladd_z">Z</a>

**z = *z_value* (float)**

Chỉ định giá trị để thêm vào tốc độ z của mục tiêu.

## <a name="changed_targetvelset">TargetVelSet parameters</a>

### <a name="changed_targetvelset_index">Index</a>

Chỉ số mục tiêu bị ảnh hưởng.

### <a name="changed_targetvelset_z">Z</a>

**z = *z_value* (float)**

Định nghĩa giá trị để đặt tốc độ z của mục tiêu đến.

## <a name="changed_trans">Trans parameters</a>

Ikemen GO có một số lựa chọn minh bạch mở rộng.
Lưu ý: áp dụng cho tất cả các định nghĩa `trans` (e.g. nổ, nền, vv).

### <a name="changed_trans_sub">Sub</a>

Sự minh bạch của `sub` bây giờ cũng hỗ trợ các giá trị alpha.

```
trans{trans: sub; alpha: 192, 64}
```

### <a name="changed_trans_subadd">SubAdd</a>

Các chế độ minh bạch `subadd` đã được thêm vào. Nó vẽ sprite trong độ minh bạch trừu tượng ở quy mô xám, sau đó vẽ lại trong độ minh bạch bổ sung đầy đủ màu sắc. Kết quả là một hiệu ứng minh bạch trông vững chắc hơn và dễ dàng nhìn thấy hơn so với nền sáng.
Các tham số nguồn `alpha` kiểm soát cường độ của lớp phụ gia, trong khi đích kiểm soát lớp trừu tượng.
Thực hiện bản địa của một trò chơi Mugen cổ điển.

```
trans{trans: subAlpha; alpha: 256, 256}
```

## <a name="changed_varset">VarSet, VarAdd parameters</a>

### <a name="changed_varset_sysv">SysV, SysFV</a>

**sysv = *var_no* (int)**
Chọn biến int hệ thống *var_no* (`SysVar`), cùng cách `v` chọn `Var`.

**sysfv = *var_no* (int)**
Chọn biến float hệ thống *var_no* (`SysFVar`), cùng cách `fv` chọn `FVar`.

## <a name="changed_zoom">Zoom parameters</a>

Zoom là một tính năng beta trong Mugen 1.1. Nó là một bộ điều khiển trạng thái đầy đủ chức năng trong Ikemen GO.

### <a name="changed_zoom_camerabound">CameraBound</a>

Nếu được đặt lên 1, vị trí zoom bị giới hạn với vị trí camera hiện tại.

### <a name="changed_zoom_endlag">EndLag</a>

Giống như tham số `lag`, nhưng nó áp dụng sau khi hiệu ứng Zoom kết thúc.

### <a name="changed_zoom_lag">Lag</a>

Điều khiển hiệu ứng làm mượt mà cho vị trí camera và chuyển đổi quy mô trong quá trình phóng to, với các giá trị nhỏ hơn dẫn đến điều chỉnh nhanh hơn và các giá trị lớn hơn gây ra những thay đổi dần dần hơn.
Các giá trị hợp lệ là giữa 0 và 1, nơi 0 chụp camera ngay lập tức và 1 trì hoãn hiệu ứng zoom vô thời hạn.
Tầm định là 0.

### <a name="changed_zoom_pos">Pos</a>

Vị trí trên màn hình để liên kết zoom, tương đối với trung tâm màn hình P1.

### <a name="changed_zoom_scale">Scale</a>

Các giá trị lớn hơn 1 zoom vào, trong khi các giá trị giữa 0 và 1 zoom ra. Ví dụ, một giá trị 2 gấp đôi kích thước của các sprite.

### <a name="changed_zoom_stagebound">StageBound</a>

Nếu được đặt lên 1, vị trí zoom bị giới hạn ở các ranh giới giai đoạn.

** Chỉ xây dựng ban đêm:** Trên các giai đoạn trục Z, phạm vi dọc có sẵn cho zoom bao gồm các chuyến đi camera được phép bởi `zboundtop` và `zboundbot`.

### <a name="changed_zoom_time">Time</a>

Thời gian đếm ngược điều khiển thời gian áp dụng hiệu ứng zoom, giảm 1 mỗi khung hình. Một khi nó đạt 0, zoom dừng lại và camera đặt lại hành vi mặc định của nó mà không có bất kỳ hiệu ứng mượt mà hoặc zoom.
