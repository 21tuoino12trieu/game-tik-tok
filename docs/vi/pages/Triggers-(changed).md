> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Triggers-(changed).md).

Các kích hoạt trong trang này đã tồn tại trong Mugen, nhưng đã được điều chỉnh hoặc nhận các tính năng mới trong Ikemen GO.

Sử dụng thanh bên để điều hướng nhanh chóng.

# <a name="redirection">Changed trigger redirections</a>

## <a name="redirection_enemynear">EnemyNear</a> (nightly build only)

Khi sắp xếp kẻ thù theo khoảng cách, giờ đây sự khác biệt độ cao cũng được tính.

## <a name="redirection_helper">Helper</a>

Việc chuyển hướng `Helper` bây giờ cũng chấp nhận một lập luận chỉ số tùy chọn, thông qua định dạng mới `Helper(ID, index)`.
Các định dạng cũ vẫn hoạt động tương tự.

**Ví dụ:**
```ini
trigger1 = NumHelper(1005) >= 2
trigger1 = Helper(1005, 1), MoveType = A; The second helper with ID 1005
```

## <a name="redirection_target">Target</a>

Việc chuyển hướng `Target` bây giờ cũng chấp nhận một lập luận chỉ số tùy chọn, thông qua định dạng mới `Target(ID, index)`.
Phương thức cũ vẫn hoạt động tương tự.

**Ví dụ:**
```ini
trigger1 = NumTarget >= 2
trigger1 = Target(-1, 1), Alive; The second target with any ID
```

# <a name="changed_trigger">Changed triggers</a>

## <a name="changed_authorname">AuthorName</a> (nightly build only)

`AuthorName` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The author is %s"; params: AuthorName}
```

## <a name="changed_command">Command</a>

### <a name="changed_command_ikemenversion">ikemenversion</a>

Nếu một nhân vật có `ikemenversion`, khi `Command` trigger được chuyển hướng sang một người chơi khác, engine sẽ kiểm tra trước nếu người chơi khác đang thực hiện lệnh của riêng mình với cùng tên. Nếu không, nó sẽ kiểm tra nếu nó đang thực hiện lệnh từ danh sách lệnh của riêng chúng tôi. Nếu không nó sẽ hoạt động như Mugen.

### <a name="changed_command_strings">String expressions</a> (nightly build only)

trigger bây giờ có thể sử dụng bất kỳ biểu hiện dây nào, không chỉ là chữ chữ.

```go
if command = ifElse(random < 500, "a", "b") || command = map(some_command) {...}
```

## <a name="changed_const">Const</a>

`Const` trigger bây giờ cũng có thể đọc Ikemen GO [các liên tục mới](Character-features.md#cns_constants).

### <a name="changed_const_constants">Const(constants)</a>

Trả lại giá trị của một trong các liên tục tùy chỉnh của người chơi từ phần [[Constants]](Character-features.md#cns_constants).

```ini
[Constants]
FireballState = 1000

[State -1, Fireball]
triggerall = NumHelper(Const(FireballState)) = 0
```

### <a name="changed_const_datadizzypoints">data.dizzypoints</a>

Trả lại giá trị của [Dữ liệu] của người chơi [điểm chóng mặt](Character-features.md#cns_data_dizzypoints) liên tục.

### <a name="changed_const_datafalldefenceup">data.fall.defence_up</a>

Trả lại giá trị của liên tục fall.defence_up của người chơi.

### <a name="changed_const_dataguardpoints">data.guardpoints</a>

Trả lại giá trị của [Dữ liệu] của người chơi [các điểm bảo vệ](Character-features.md#cns_data_guardpoints) liên tục.

### <a name="changed_const_dataguardsoundchannel">data.guardsound.channel</a>

Trả lại giá trị của [Dữ liệu] của người chơi [guardsound.channel](Character-features.md#cns_data_guardsoundchannel) liên tục.

### <a name="changed_const_datahitsoundchannel">data.hitsound.channel</a>

Trả lại giá trị của [Dữ liệu] của người chơi [hitsound.channel](Character-features.md#cns_data_hitsoundchannel) liên tục.

### <a name="changed_const_velocityairgethitkoadd">velocity.air.gethit.ko.add</a>

Trả lại giá trị của [Velocity] của người chơi [air.gethit.ko.add](Character-features.md#cns_velocity_airgethitkoadd) liên tục.
* `velocity.air.gethit.ko.add.x`
* `velocity.air.gethit.ko.add.y`
* `velocity.air.gethit.ko.add.z`

### <a name="changed_const_velocityairgethitkoymin">velocity.air.gethit.ko.ymin</a>

Trả lại giá trị của [Velocity] của người chơi [air.gethit.ko.ymin](Character-features.md#cns_velocity_airgethitkoymin) liên tục.

### <a name="changed_const_velocitygroundgethitkoxmul">velocity.ground.gethit.ko.xmul</a>

Trả lại giá trị của [Velocity] của người chơi [ground.gethit.ko.xmul](Character-features.md#cns_velocity_groundgethitkoxmul) liên tục.

### <a name="changed_const_velocitygroundgethitkoadd">velocity.ground.gethit.ko.add</a>

Trả lại giá trị của [Velocity] của người chơi [ground.gethit.ko.add](Character-features.md#cns_velocity_groundgethitkoadd) liên tục.
* `velocity.ground.gethit.ko.add.x`
* `velocity.ground.gethit.ko.add.y`
* `velocity.ground.gethit.ko.add.z`

### <a name="changed_const_velocitygroundgethitkoymin">velocity.ground.gethit.ko.ymin</a>

Trả lại giá trị của [Velocity] của người chơi [ground.gethit.ko.ymin](Character-features.md#cns_velocity_groundgethitkoymin) liên tục.

## <a name="changed_gameheight">GameHeight</a>

Nếu mugenVersion được xác định là 1.0 trong character's [[Info]](Character-features.md#def_infoPhần , GameHeight trả lại cùng một giá trị như ScreenHeight.

## <a name="changed_gamewidth">GameWidth</a>

Nếu mugenVersion được xác định là 1.0 trong character's [[Info]](Character-features.md#def_infoPhần , GameWidth trả lại cùng một giá trị như ScreenWidth.

## <a name="changed_gethitvar">GetHitVar</a>

### <a name="changed_gethitvar_air_velocity_x">air.velocity.x (y, z)</a>

Trả lại thành phần X, Y hoặc Z của tham số `air.velocity` HitDef cuối cùng, ngay cả khi người chơi không bị đánh trong không khí

### <a name="changed_gethitvar_airguard_velocity_x">airguard.velocity.x (y, z)</a>

Trả lại thành phần X, Y hoặc Z của tham số `airguard.velocity` HitDef cuối cùng, ngay cả khi người chơi không bảo vệ trong không khí

### <a name="changed_gethitvar_animtype">air.animtype, fall.animtype, ground.animtype</a>

Trả lại giá trị theo nghĩa đen được chỉ định trong HitDef.

### <a name="changed_gethitvar_attr">attr</a>

Trả lại nhiệm vụ cuối cùng của HitDef `attr`. yêu cầu so sánh với các lá cờ được biết đến

```ini
trigger1 = getHitVar(attr) = SCA, HA
```

**Chỉ có trong bản nightly:**
Khi được sử dụng trần truồng, `GetHitVar(attr)` bây giờ trả lại một chuỗi attr trực tiếp trong hình thức `"SCA, NA"`.

```go
displayToClipboard{text: "The attr is %s"; params: GetHitVar(attr)}
```

### <a name="changed_gethitvar_dizzypoints">dizzypoints</a>

Trả lại giá trị HitDef `dizzypoints` cuối cùng

### <a name="changed_gethitvar_down_velocity_x">down.velocity.x (y, z)</a>

Trả lại thành phần X, Y hoặc Z của tham số `down.velocity` HitDef cuối cùng, ngay cả khi người chơi không bị đánh trong khi xuống

### <a name="changed_gethitvar_facing">facing</a>

Trả lại giá trị HitDef `p2facing` cuối cùng

### <a name="changed_gethitvar_fallenvshakemul">fall.envshake.mul</a>

Trả lại giá trị HitDef `fall.envshake.mul` cuối cùng

### <a name="changed_gethitvar_fall_zvel">fall.zvel</a>

Trả về tốc độ z sau khi nhảy khỏi mặt đất (số thực)

### <a name="changed_gethitvar_frame">frame</a>

Trả lại đúng chỉ trong cùng khung hình khi người chơi bị tấn công. (bool)

### <a name="changed_gethitvar_ground_velocity_x">ground.velocity.x (y, z)</a>

Trả lại thành phần X, Y hoặc Z của tham số `ground.velocity` HitDef cuối cùng, ngay cả khi người chơi không bị đâm xuống mặt đất

### <a name="changed_gethitvar_guard_velocity_x">guard.velocity.x (y, z)</a>

Trả lại thành phần X, Y hoặc Z của tham số `guard.velocity` HitDef cuối cùng, ngay cả khi người chơi không bảo vệ trên mặt đất

### <a name="changed_gethitvar_guardpoints">guardpoints</a>

Trả lại giá trị HitDef `guardpoints` cuối cùng

### <a name="changed_gethitvar_guardcount">guardcount</a>

Trả lại bao nhiêu cú đánh mà người chơi đã bảo vệ mà không có cơ hội để chống lại

### <a name="changed_gethitvar_guarddamage">guarddamage</a>

Trả lại giá trị thứ hai của tham số `damage` HitDef cuối cùng

### <a name="changed_gethitvar_guardflag">guardflag</a>

Trả lại các tham số `guardflag` của HitDef cuối cùng đã đánh vào người chơi. yêu cầu so sánh với cờ được biết đến. (câu)

```ini
trigger1 = getHitVar(guardflag) = L
```

**Chỉ có trong bản nightly:**
Khi sử dụng trần truồng, `GetHitVar(guardflag)` bây giờ trả lại một chuỗi cờ bảo vệ trực tiếp trong hình thức `"HAD-"`.

```go
displayToClipboard{text: "The guardflag is %s"; params: GetHitVar(guardflag)}
```

### <a name="changed_gethitvar_guardko">guardko</a>

Trả lại 1 nếu người chơi bị KO'd bởi tổn thương vệ sĩ. (bool)

### <a name="changed_gethitvar_guardpower">guardpower</a>

Trả lại giá trị thứ hai của tham số HitDef `givepower` cuối cùng

### <a name="changed_gethitvar_hit">hit</a> (nightly build only)

Trở lại đúng nếu người chơi bị tấn công lần trước, mà không bảo vệ nó. Giống như `guarded`, nhưng chỉ để đánh

### <a name="changed_gethitvar_hitflag">hitflag</a>

Trả lại các tham số `hitflag` của HitDef cuối cùng đã đánh vào người chơi. yêu cầu so sánh với cờ được biết đến. (câu)

```ini
trigger1 = getHitVar(hitflag) = MA
```

**Chỉ có trong bản nightly:**
Khi được sử dụng trần truồng, `GetHitVar(hitflag)` bây giờ trả lại một chuỗi biểu ngữ trực tiếp trong hình thức `"HAD-"`.

```go
displayToClipboard{text: "The hitflag is %s"; params: GetHitVar(hitflag)}
```

### <a name="changed_gethitvar_hitpower">hitpower</a>

Trả lại giá trị đầu tiên của tham số `givepower` HitDef cuối cùng

### <a name="changed_gethitvar_hitdamage">hitdamage</a>

Trả lại giá trị đầu tiên của tham số HitDef `damage` cuối cùng

### <a name="changed_gethitvar_kill">kill</a>

Trả lại cờ giết người của lần tấn công cuối cùng hoặc LifeAdd nhân vật bị tổn thương. (int)

### <a name="changed_gethitvar_playerid">playerid</a>

Trả lại ID của nhân vật cuối cùng tấn công người chơi
Lưu ý: Cho đến phiên bản Ikemen GO 0.99, trigger này sử dụng cú pháp `ID` thay vì `playerID`.

### <a name="changed_gethitvar_playerno">playerno</a>

Trả lại [PlayerNo](Triggers-(new).md#new_playerno) của nhân vật cuối cùng tấn công người chơi

### <a name="changed_gethitvar_power">power</a>

Trả lại bao nhiêu sức mạnh người chơi nhận được từ cú đánh cuối cùng, bất kể bị tấn công hoặc bảo vệ. (int)

### <a name="changed_gethitvar_priority">priority</a>

Trả lại giá trị số của ưu tiên tấn công của HitDef cuối cùng

### <a name="changed_gethitvar_projid">projid</a>

Trả lại `projID` của tên lửa cuối cùng đã tấn công người chơi. Trả lại -1 nếu không bị tấn công bởi một tên lửa

### <a name="changed_gethitvar_redlife">redlife</a>

Trả lại giá trị HitDef `redlife` cuối cùng

### <a name="changed_gethitvar_reversed">reversed</a> (nightly build only)

Trở lại đúng nếu cuộc tấn công cuối cùng của người chơi đã được đảo ngược bởi một ReversalDefGiống như.. `guarded`, nhưng để đảo ngược. (bool)

### <a name="changed_gethitvar_score">score</a>

Trả lại giá trị HitDef `score` cuối cùng

### <a name="changed_gethitvar_sparkx">sparkx</a> (nightly build only)

Trả lại x-offset của tia lửa từ hit cuối cùng nhận được

### <a name="changed_gethitvar_sparky">sparky</a> (nightly build only)

Trả lại y-offset của tia lửa từ lần tiếp nhận cuối cùng

### <a name="changed_gethitvar_teamside">teamside</a>

Trả lại `teamside` của HitDef cuối cùng đánh vào người chơi

### <a name="changed_gethitvar_type">type</a>

Trả lại giá trị của loại đất hoặc loại không khí, tùy thuộc vào StateType của ký tự khi bị đánh trigger đã được ghi lại ở Mugen nhưng không hiệu quả.

### <a name="changed_gethitvar_xaccel">xaccel</a>

Trả lại tốc độ X được thiết lập bởi hit
NOTE: Hiện tại, tham số này sẽ chỉ hoạt động nếu nhân vật không vượt qua các trạng thái `common1.cns.zss` sử dụng nó.

### <a name="changed_gethitvar_xveladd">xveladd</a>

trigger này đã bị lừa ở Mugen, luôn quay lại 0 ở Ikemen, nó hoạt động như được ghi nhận.

### <a name="changed_gethitvar_yveladd">yveladd</a>

trigger này đã bị lừa ở Mugen, luôn quay lại 0 ở Ikemen, nó hoạt động như được ghi nhận.

### <a name="changed_gethitvar_zaccel">zaccel</a>

Trả lại tốc độ Z được thiết lập bằng hit
NOTE: Hiện tại, tham số này sẽ chỉ hoạt động nếu nhân vật không vượt qua các trạng thái `common1.cns.zss` sử dụng nó.

### <a name="changed_gethitvar_zvel">zvel</a>

Trả lại tốc độ z cố định được truyền bởi hit

### <a name="changed_gethitvar_zoff">zoff</a>

"Snap" z thay thế khi đánh.

## <a name="changed_hitdefattr">HitDefAttr</a>

### <a name="changed_hitdefattr_string">String return</a> (nightly build only)

Khi được sử dụng khỏa thân, `HitDefAttr` bây giờ trả lại một chuỗi attr dưới dạng `"SCA, NA"`.

```go
displayToClipboard{text: "The attr is %s"; params: HitDefAttr}
```

## <a name="changed_ishelper">IsHelper</a>

`IsHelper` trigger bây giờ cũng chấp nhận một lập luận chỉ số tùy chọn, thông qua định dạng mới `IsHelper(ID, index)`.
Các định dạng cũ vẫn hoạt động tương tự.

**Ví dụ:**
```ini
trigger1 = IsHelper(123, 2); Is the third helper with ID 123
```

## <a name="changed_movetype">MoveType</a>

### <a name="changed_movetype_string">String return</a> (nightly build only)

Khi được sử dụng khỏa thân, `MoveType` bây giờ trả lại một chuỗi kiểu chuyển động dưới dạng `"A"`.

```go
displayToClipboard{text: "The move type is %s"; params: MoveType}
```

## <a name="changed_name">Name</a> (nightly build only)

`Name` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The name is %s"; params: Name}
```

## <a name="changed_p2movetype">P2MoveType</a>

### <a name="changed_p2movetype_string">String return</a> (nightly build only)

Khi được sử dụng khỏa thân, `P2MoveType` bây giờ trả lại một chuỗi kiểu chuyển động dưới dạng `"A"`.

```go
displayToClipboard{text: "The opponent's move type is %s"; params: P2MoveType}
```

## <a name="changed_p2name">P2Name</a> (nightly build only)

`P2Name` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The opponent's name is %s"; params: P2Name}
```

## <a name="changed_p2statetype">P2StateType</a>

### <a name="changed_p2statetype_string">String return</a> (nightly build only)

Khi được sử dụng khỏa thân, `P2StateType` bây giờ trả lại một chuỗi kiểu trạng thái trong hình thức `"S"`.

```go
displayToClipboard{text: "The opponent's state type is %s"; params: P2StateType}
```

## <a name="changed_p3name">P3Name</a> (nightly build only)

`P3Name` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The teammate's name is %s"; params: P3Name}
```

## <a name="changed_p4name">P4Name</a> (nightly build only)

`P4Name` bây giờ có thể trả lại một chuỗi trực tiếp thay vì yêu cầu so sánh.

```go
displayToClipboard{text: "The opponent's name is %s"; params: P4Name}
```

## <a name="changed_p2bodydist">P2BodyDist</a>

### <a name="changed_p2bodydist_y">Y</a>

Trong Mugen, trigger chỉ làm điều tương tự như `P2Dist Y`. Nếu một nhân vật có `ikemenversion`, nó sẽ thay vào đó trả lại khoảng cách giữa các hộp kích thước của hai người chơi.

### <a name="changed_p2bodydist_z">Z</a>

P2BodyDist bây giờ cũng chấp nhận lập luận Z. Khi có sự chồng chéo giữa chiều rộng Z của người chơi, nó trả về 0, nếu không trả lại khoảng cách giữa các hộp chiều rộng lý thuyết của họ.

## <a name="changed_p2dist_z">P2Dist Z</a>

`P2Dist` trigger cũng chấp nhận lập luận `Z`, trả lại khoảng cách giữa các cầu thủ trong trục Z.

## <a name="changed_parentdist_z">ParentDist Z</a>

`ParentDist` trigger giờ đây cũng chấp nhận một lập luận `Z`.

## <a name="changed_rootdist_z">RootDist Z</a>

`RootDist` trigger bây giờ cũng chấp nhận một lập luận `Z`, trả lại khoảng cách giữa người trợ giúp và gốc của nó trong trục Z.

## <a name="changed_roundstate">RoundState</a>

`RoundState` trigger không còn trả lại 2 trong màn hình "Fight!", trước khi người chơi có quyền kiểm soát, trả lại 1 thay vào đó.
`RoundState = 2` thường được hiểu và ghi nhận là phần chính của cuộc chiến, vì vậy sự kỳ quặc này chỉ gây ra rắc rối ở Mugen.

## <a name="changed_statetype">StateType</a>

### <a name="changed_statetype_string">String return</a> (nightly build only)

Khi được sử dụng khỏa thân, `StateType` bây giờ trả lại một chuỗi kiểu trạng thái trong hình thức `"S"`.

```go
displayToClipboard{text: "The state type is %s"; params: StateType}
```

## <a name="changed_stagevar">StageVar</a>

### <a name="changed_stagevar_params">Tham số</a>

StageVar bây giờ chấp nhận tất cả các tham số giai đoạn mà [ModifyStageVar](State-controllers-(new).md#new_modifystagevar) bộ điều khiển trạng thái có thể thay đổi. Ngoài ra nó chấp nhận các tham số sau:

info.ikemenversion.major = *major version component* (int)
info.ikemenversion.minor = *minor version component* (int)
info.ikemenversion.patch = *patch version component* (int)
info.mugenversion.major = *major version component* (int)
info.mugenversion.minor = *minor version component* (int)
stageinfo.localcoord.x = *width* (int)
stageinfo.localcoord.y = *height* (int)

### <a name="changed_stagevar_string">String return</a> (nightly build only)

Một so sánh không còn bắt buộc nữa. Khi được sử dụng trần truồng, `StageVar` trả lại tên sân đấu, tên hiển thị hoặc tên tác giả như một chuỗi, vì vậy nó có thể được so sánh với một chuỗi khác thay vì chỉ là một chữ nghĩa đen.

```go
displayToClipboard{text: "The stage name is %s"; params: StageVar(info.name)}
```

## <a name="changed_teammode">TeamMode</a>

### <a name="changed_teammode_tag">Tag</a>

TeamMode bây giờ cũng có thể trả lại `Tag` khi chế độ đó được chọn.

```ini
trigger1 = TeamMode = Tag
```

### <a name="changed_teammode_string">String return</a> (nightly build only)

Khi sử dụng trần trụi, `TeamMode` trả lại chế độ hiện tại như một chuỗi trực tiếp, có thể được đọc bởi trigger khác hoặc hiển thị.

```go
displayToClipboard{text: "The current mode is %s"; params: TeamMode}
```
