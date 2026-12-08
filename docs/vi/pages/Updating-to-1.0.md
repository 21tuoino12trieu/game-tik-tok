> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Updating-to-1.0.md).

Một số tính năng có thể thay đổi trong quá trình phát triển của Ikemen GO, khiến nội dung được tạo cho các phiên bản cũ của engine đôi khi trở nên không tương thích với các phiên bản mới hơn.

# <a name="char">Thay đổi về nhân vật</a>

## <a name="char_sctrl">State controller</a>

### <a name="char_sctrl_hitscaleset">HitScaleSet</a>

Bộ điều khiển trạng thái này đã bị loại bỏ hoàn toàn trong Ikemen GO 1.0. Nhiều phương pháp khác có sẵn để xây dựng hệ thống quy mô của riêng bạn.

## <a name="char_triggers">Trigger</a>

### <a name="char_triggers_animelemlength">AnimElemLength</a>

Là một thuộc tính của khung hình hoạt hình hiện tại, `AnimElemLength` bây giờ được bao gồm trong `AnimElemVar` trigger, như `AnimElemVar(time)`.

### <a name="char_triggers_bgmlength">BgmLength</a>

Là một tài sản của BGM hiện tại, `BgmLength` bây giờ được bao gồm trong `BgmVar` trigger, như `BgmVar(length)`.

### <a name="char_triggers_bgmposition">BgmPosition</a>

Là một tài sản của BGM hiện tại, `BgmPosition` bây giờ được bao gồm trong `BgmVar` trigger, như `BgmVar(position)`.

### <a name="char_triggers_framespercount">FramesPerCount</a>

Là một tham số màn hình chiến đấu, `FramesPerCount` bây giờ được bao gồm trong `FightScreenVar` trigger, như `FightScreenVar(time.framespercount)`.

<a name="gethitvarattr"></a>
### <a name="char_triggers_gethitvar_attr">GetHitVar(attr)</a>

Các tham số thuộc tính bây giờ là kiểu chuỗi thay vì int, sắp xếp nó với HitDef `attr` nhiệm vụ cũng như `HitDefAttr` trigger.

```ini
;trigger1 = GetHitVar(attr) = const(AttrAerialSpecialProjectile); old syntax
trigger1 = GetHitVar(attr) = A, SP; new syntax
```

### <a name="char_triggers_gethitvar_id">GetHitVar(ID)</a>

Sự hợp pháp của `ID` cho trigger này đã bị khước từ `playerID`, vì sự rõ ràng.

```ini
;trigger1 = GetHitVar(ID) = 100; old syntax
trigger1 = GetHitVar(playerID) = 100; new syntax
```

### <a name="char_triggers_getplayerid">GetPlayerID</a>

`GetPlayerID` đã bị loại bỏ trong Ikemen GO 1.0, nó có thể được thay thế bằng một chuyển hướng `Player` sạch hơn.

```ini
;trigger1 = GetPlayerID(5); old syntax
trigger1 = Player(5), ID; new syntax
;trigger2 = PlayerID(GetPlayerID(5)), Life; old syntax
trigger2 = Player(5), Life; new syntax
```

### <a name="char_triggers_indialogue">InDialogue</a>

Là một tham số liên quan đến engine, `InDialogue` bây giờ được bao gồm trong `MotifState` trigger, như `MotifState(dialogue)`.

### <a name="char_triggers_localscale">LocalScale</a>

Mặc dù không phải là thay thế trực tiếp, `LocalCoord` hoặc `Const240p` (hoặc một thang đo thích hợp khác) có thể được sử dụng thay vào đó trong các tính toán của bạn.

### <a name="char_triggers_majorversion">MajorVersion</a>

`MajorVersion` đã được loại bỏ trong Ikemen GO 1.0. Nó tương đương `MugenVersion >= 1.0`Bạn cũng có thể quan tâm đến `IkemenVersion` trigger.

### <a name="char_triggers_rand">Rand</a>

Tên `Rand` trigger, trước đó đã bị lỗi thời trong phiên bản 0.98, đã được loại bỏ hoàn toàn để ủng hộ tên `RandomRange` trigger hiện có.

### <a name="char_triggers_roundstate">RoundState = -1</a>

Để phù hợp hơn với nội dung Mugen, Mugen vani `RoundState` bây giờ trả lại 0 thay vì -1 trong chuỗi sau vòng, giống như Mugen `ContinueScreen`, `VictoryScreen`, và `WinScreen`, đã được thêm vào để phát hiện một cách đáng tin cậy chuỗi sau vòng của một trận đấu.

### <a name="char_triggers_roundtype">RoundType</a>

`RoundType` đã được loại bỏ trong Ikemen GO 1.0 thuận lợi cho `DecisiveRound` trigger. Giá trị được trả lại bởi `RoundType` tương đương với:
>Trận quyết định: trận đấu kết thúc nếu người chơi thắng
>p2,DecisiveRound: trận đấu kết thúc nếu đối thủ của người chơi thắng
>Đặt kết quả vòng tròn p2,Đặt kết quả: trận đấu kết thúc nếu một trong hai cầu thủ thắng (trận cuối cùng)

<a name="timeleft"></a>
### <a name="char_triggers_timeleft">TimeLeft</a>

Tên `TimeLeft` trigger, trước đó đã bị lỗi thời trong phiên bản 0.98, đã được loại bỏ hoàn toàn để ủng hộ tên `TimeRemaining` trigger hiện có.

<a name="lifebar-changes"></a>
# <a name="lifebar">Thay đổi về thanh máu</a>

## <a name="lifebar_action">[Action]</a>

### <a name="lifebar_action_spacing">Spacing</a>

Các tham số khoảng cách đã được thay đổi để là tuyệt đối thay vì được đo từ cuối của thông điệp sprite (những gì gây ra các tính toán sai lầm) lifebar được thực hiện cho một phiên bản Ikemen cũ hơn sẽ cần phải tăng `team1.spacing` và `team2.spacing`.

## <a name="lifebar_stunbar">[Stunbar]</a>

Theo mặc định thanh stun giờ đây sẽ hoạt động như các thanh khác, bắt đầu từ đầy và trống khi người chơi mất điểm `pX.invertfill = 1` tham số có thể được thêm vào.

# <a name="stage">Thay đổi về sân đấu</a>

[TODO]
- Lưu ý về camera sân đấu thay đổi hoàn toàn
- Những người khác

<a name="other-changes"></a>
# <a name="other">Các thay đổi khác</a>

<a name="deprecated-functions"></a>
## <a name="other_deprecated">Tác dụng bị suy giảm</a>
Các chức năng script.go đã bị loại bỏ. Các tương đương trực tiếp có sẵn, và chúng không yêu cầu cung cấp playerno. Giống như các chức năng trigger khác hoạt động trên người chơi trong một trận đấu, chúng có thể được chuyển hướng, làm cho chúng mạnh hơn các chức năng cũ bị lỗi thời.

- `charChangeAnim` → `changeAnim`
- `charChangeState` → `changeState`
- `charMapSet` → `mapSet`
- `charSndPlay` → `sndPlay`
- `charSndStop` → `sndStop`

<a name="lua-scripts"></a>
## <a name="other_scripts">Lua kịch bản</a>
Nhiều chức năng Lua bây giờ lấy các tham số fewer/different; một số đã được loại bỏ hoàn toàn (e.g, gói văn bản được xử lý tự nhiên trong font.go). Chúng tôi sẽ không duy trì các tiện ích Lua chưa sử dụng. Nếu mô-đun của bạn dựa vào các trợ lý di sản, cung cấp chúng bên trong mô-đun của bạn. Tất cả các chức năng Lua nhúng được ghi lại ở đây: https://github.com/ikemen-engine/Ikemen-GO/wiki/Lua

Ở đây, chúng tôi sẽ chỉ đề cập đến một ví dụ thực tế về việc tạo ra phông chữ và văn bản, vì các chức năng trợ giúp trước đó bị thiếu.
```lua
-- Font userdata creation (can be skipped if you're using one of the already loaded fonts, e.g., motif.Fnt[1])
local fnt = fontNew(path)

-- TextSprite userdata creation (can be skipped if you're using one of the existing TextSpriteData entries in the motif table.)
local ts = textImgNew()

-- Assign font userdata to ts
textImgSetFont(ts, fnt)

-- This should be done before calling scaling and positioning functions (defaults to 240p).
textImgSetLocalcoord(ts, width, height)

-- Without assigning text, there is nothing to render.
textImgSetText(ts, text)

-- Other functions are optional - use them only if you want to change the default values.
textImgAddPos(ts, dx, dy)
textImgAddText(ts, text)
textImgApplyFontTuple(ts, fontTuple)
textImgApplyVel(ts, source)
textImgSetAccel(ts, ax, ay)
textImgSetAlign(ts, align)
textImgSetBank(ts, bank)
textImgSetColor(ts, r, g, b, a)
textImgSetPos(ts, x, y)
textImgSetFriction(ts, fx, fy)
textImgSetLayerno(ts, layer)
textImgSetMaxDist(ts, xDist, yDist)
textImgSetScale(ts, sx, sy)
textImgSetTextDelay(ts, delay)
textImgSetTextSpacing(ts, spacing)
textImgSetTextWrap(ts, wrap)
textImgSetVelocity(ts, vx, vy)
textImgSetWindow(ts, x1, y1, x2, y2)
textImgSetXShear(ts, xshear)
textImgSetAngle(ts, angle)
textImgSetXAngle(ts, xangle)
textImgSetYAngle(ts, yangle)
textImgSetProjection(ts, projection)
textImgSetFocalLength(ts, fLength)

-- Update advances the ts timers responsible for things like applying velocity.
-- It can be skipped if you are only rendering normal text.
textImgUpdate(ts)

-- Actual drawing call; should be called each frame.
-- The layer argument can be omitted (it will use whatever layer value is currently assigned).
textImgDraw(ts, layer)

-- Dumps the struct data for debugging purposes.
textImgDebug(ts, prefix)

-- In default scripts, we often reset only position or text so that changes made by
-- textImgAddPos and textImgAddText in the current frame are not cumulative.
textImgReset(ts, parts)
```

## <a name="other_hooks">Lua Hooks</a>
Các mô-đun đã chỉnh sửa màn hình này có thể bị hỏng hoặc cần cập nhật Lua những cái nát vẫn có sẵn nhưng được đổi tên:
* `start.f_result` → `game.result`
* `start.f_victory` → `game.victory`
* `start.f_continue` → `game.continue`
* `start.f_hiscore` → `game.hiscore`
* `start.f_challenger` → `game.challenger`

## <a name="other_modules">Modules</a>
Một số mô-đun hiện đã lỗi thời. Các tính năng bản địa mới (e.g, lựa chọn âm nhạc ngẫu nhiên, hỗ trợ lệnh vẽ layerno) thay thế các giải pháp dựa trên mô-đun trước đó.

## <a name="other_screenpack">Screenpack</a>
Bộ phân tích mới được sắp xếp chặt chẽ hơn với các quy ước mugen và chia sẻ trên các phần. Kết quả là một số tham số chỉ có Ikemen đã được đổi tên.
https://github.com/ikemen-engine/screenpack-updater/releases
Các screenpack vanilla mugen mà không có các tính năng chỉ iKemen không yêu cầu bất kỳ thay đổi nào.
Các screenpack parser giờ đây cảnh báo về bất kỳ trường không được nhận ra DEF- phong cách config, nó được khuyến cáo để giữ nó bên ngoài system.def và sử dụng:
* loadIni - đọc DEF/INI vào bảng Lua
* jsonDecode - tải JSON

## <a name="other_music">Music</a>
Phân tích âm nhạc thống nhất: thay đổi quy định đặt tên.
Trong select.def: âm nhạc, round.music, final.music, life.music, victory.music. khối lượng, loopstart, loopend là tùy chọn và có thể được xác định ngay sau tham số (được tách bằng spacebar).
Trong các tệp .def giai đoạn: hậu tố trở thành tiền tố. Ví dụ:
* bgmusic.final -> final.bgmusic
* bgmloopstart.victory -> victory.bgmloopstart

Khi xác định nhiều BGM trong các giai đoạn, các giá trị cho mỗi tham số chấp nhận danh sách tách biệt bằng dấu ngoặc, một giá trị cho mỗi đường (e.g., bgmloopstart = 12345, 45678).
