> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Stage-features.md).

<a name="changes-to-stage-parameters"></a>
# <a name="changed">Thay đổi tham số sân đấu</a>

Một số tham số sân đấu kế thừa từ M.U.G.E.N có hành vi thay đổi trong Ikemen GO.

## <a name="changed_camera">[Camera]</a>

**Nightly build only:** Với sân có trục Z sử dụng `tensionhigh` và `tensionlow`, camera xác định khung hình theo độ cao và độ sâu của các nhân vật sau khi chiếu lên màn hình. Một cú nhảy ở phía sau sân có thể làm tăng khoảng cách theo chiều dọc với nhân vật ở phía trước. Cú nhảy ở phía trước có thể làm khoảng cách đó giảm.

## <a name="changed_reflection">[Reflection]</a>

<a name="same-parameters-as-shadow-group"></a>
### <a name="changed_reflection_matching_params"> Các tham số tương tự như `[Shadow]` nhóm </a>

Ngoài các tham số mới, hiệu ứng phản chiếu hỗ trợ toàn bộ tham số gốc của nhóm `[Shadow]`, gồm `color`, `yscale` và `fade.range`.

### <a name="changed_reflection_layerno">layerno</a>

>layerno = *layer_number* (int)
>Chỉ định lớp sân dùng để vẽ ảnh phản chiếu.

Đặt `layerno = -1` để vẽ ảnh phản chiếu phía sau lớp 0, chẳng hạn để tạo hiệu ứng phản chiếu trên vũng nước.

### <a name="changed_reflection_offset">Offset</a>

>offset = *offset_x*, *offset_y* (float, float)
>Chỉ định độ lệch dùng khi vẽ ảnh phản chiếu.

`offset` dịch ảnh phản chiếu của nhân vật theo `offset_x` và `offset_y`.

### <a name="changed_reflection_window">Window</a>

>window = *x1*, *y1*, *x2*, *y2* (float, float, float, float)
>Chỉ định kích thước vùng chữ nhật theo hệ tọa độ sân.

`window` tạo vùng chữ nhật tương đối với sân. Engine chỉ vẽ ảnh phản chiếu trong vùng đó.

### <a name="changed_reflection_xscale">XScale</a>

>xscale= *scale* (float)

Điều chỉnh hệ số co giãn ảnh phản chiếu theo chiều ngang.
Mặc định là `1`.

### <a name="changed_reflection_ydelta">YDelta</a>

>ydelta = *delta* (float)

`ydelta` quy định mức ảnh phản chiếu đi theo chuyển động trên trục Y của nhân vật. Giá trị `1` giữ nguyên mức di chuyển, `0` cố định ảnh phản chiếu theo trục Y, còn những giá trị khác co giãn tuyến tính.
Lỗi mặc định là 1.

## <a name="changed_shadow">[Shadow]</a>

### <a name="changed_shadow_color">Color</a>

`color` bị vô hiệu hóa nếu sân có `mugenversion` bằng `1.1` và `ikemenversion` bằng `0`.

### <a name="changed_shadow_offset">Offset</a>

>offset = *offset_x*, *offset_y* (float, float)
>Định rõ sự thay đổi mà bóng sẽ được vẽ.

Các tham số `offset` sẽ bù đắp bóng của người chơi bằng `offset_x`, `offset_y` số tiền.

### <a name="changed_shadow_window">Window</a>

>window = *x1*, *y1*, *x2*, *y2* (float, float, float, float)
>Cụ thể kích thước của một hình chữ nhật liên quan đến sân đấu

Các tham số `window` hình thành một hình chữ nhật tương đối với sân đấu, bên ngoài đó bóng sẽ không được vẽ.

### <a name="changed_shadow_xscale">XScale</a>

>xscale= *scale* (float)

Xác định quy mô ngang của bóng.
Lỗi mặc định là 1.

### <a name="changed_shadow_ydelta">YDelta</a>

>ydelta = *delta* (float)

Xác định rằng bóng sẽ theo sát chuyển động của người chơi trong trục y như thế nào. Một giá trị `ydelta` của 1 sẽ không thay đổi, giá trị 0 sẽ khiến bóng không di chuyển trong trục y, và các giá trị khác đo đường thẳng.
Lỗi mặc định là 1.

<a name="changed-y-tilespacing-from-winmugen"></a>
### Khoảng cách ô theo trục Y so với WinMUGEN

>tilespacing = *tilespacing_x*, *tilespacing_y* (float, float)
>Mô tả khoảng cách giữa các tấm trong mỗi trục.

Tilespacing trong WinMugen có thể được tuyên bố là một tham số thay vì hai. nếu giai đoạn WinMugen của bạn trông xấu, nó có lẽ là như thế này. chỉ cần lặp lại tilespacing cho cả hai trục để sửa chữa nó.

<a name="new-stage-parameters"></a>
# <a name="new">Tham số sân đấu mới</a>

Các tham số dưới đây được Ikemen GO bổ sung.

## <a name="new_bound">[Bound]</a>

### <a name="new_bound_zscreentop">ZScreenTop</a> (nightly build only)

>ZScreenTop = *margin* (float)

Khoảng cách chừa từ mép trên màn hình khi giới hạn chuyển động theo trục Z. Engine dùng hộp va chạm tư thế đứng kể cả khi nhân vật đang cúi hoặc nhảy. Giá trị dương chừa thêm chỗ phía trên nhân vật. Đơn vị là tọa độ cục bộ của sân, mặc định `0`.

### <a name="new_bound_zscreenbottom">ZScreenBottom</a> (nightly build only)

>ZScreenBottom = *margin* (float)

Khoảng cách chừa từ mép dưới màn hình khi giới hạn chuyển động theo trục Z. Giá trị dương giữ đáy hộp va chạm tư thế đứng cách mép dưới xa hơn. Đơn vị là tọa độ cục bộ của sân, mặc định `0`.

Biên âm cho phép hộp va chạm tư thế đứng vượt qua mép màn hình tương ứng. Hai biên này có hiệu lực khi nhân vật bật [ScreenBound](State-controllers-(changed).md#changed_screenbound_value) cho trục Z. Giới hạn chiều sâu vật lý của sân do `topbound` và `botbound` trong [PlayerInfo](Stage-features.md#new_playerinfo) kiểm soát riêng.

## <a name="new_camera">[Camera]</a>

### <a name="new_camera_autozoom">AutoZoom</a>

Tự động tính mức thu nhỏ khung hình và điều chỉnh cách camera vận hành.

* Engine tự tính `ZoomOut` mặc định từ giới hạn sân. Nếu khai báo `ZoomOut`, engine giới hạn giá trị để tránh lộ vùng trống.
* Engine suy ra giá trị tương đương `zoomdelta` từ `delta`.
* Giá trị mặc định của `zoomindelay`, `zoomoutspeed` và `zoominspeed` thay đổi.
* `boundhighzoomdelta` mặc định là `1`.
* `zoomanchor` mặc định là `bottom`.
* `autoresizeparallax` bật theo mặc định.
* `boundleft`, `boundright` và `boundhigh` độc lập với giá trị `ZoomOut`.

Tính năng này mô phỏng cách thu phóng của engine IKEMEN đời cũ.

### <a name="new_camera_autocenter">AutoCenter</a>

Cố giữ camera ở giữa các nhân vật. Khi bật tham số này, `Tension` chỉ được dùng để tính độ thu phóng.

### <a name="new_camera_boundhighzoomdelta">BoundHighZoomDelta</a>

>BoundHighZoomDelta = _bg_y_delta_ (float)<br/>
>Đặt giá trị `>0` để mở rộng `BoundHigh` khi camera phóng to. Mặc định là `0`.

Tham số này liên quan đến hành vi camera của Ikemen GO `v0.99.0` trở về trước.

Tự động tăng `BoundHigh` khi độ thu phóng vượt mức tối thiểu `ZoomOut`, để camera thấy thêm phần sân. Mặc định là `0`, tức `BoundHigh` cố định. Với giá trị dương, giá trị càng gần `0` thì độ chênh càng lớn. Có thể xem tham số này như `delta` theo trục Y của lớp nền `BG` dùng để xác định `BoundHigh` phù hợp, khi `ZoomDelta` của lớp đó bằng `1`.

Nếu lớp nền quyết định `BoundHigh` chỉ dùng `delta` theo trục Y và bỏ qua `ZoomDelta`, đặt `BoundHighZoomDelta` bằng đúng giá trị `delta` theo trục Y của lớp đó. Ví dụ:

```ini
[BG Sky]
Type = normal
SpriteNo = 0, 0
Start = 0, 0
Delta = 0.5, 0.7
```

Đặt camera như sau:

```ini
[Camera]
BoundHighZoomDelta = 0.7
```

Nếu lớp nền chỉ dùng `ZoomDelta`, hoặc dùng cả `ZoomDelta` và `delta` theo trục Y, hãy chỉnh giá trị bằng tay. Dưới đây là một vài ví dụ. Các sân khác có thể cần giá trị khác.

  - `ZoomDelta = 0.7` => `BoundHighZoomDelta = 1.95`,
  - `ZoomDelta = 0.4` => `BoundHighZoomDelta = 4.7`,
  - `ZoomDelta = 0.7`, `Delta=?, 0.7` => `BoundHighZoomDelta = 1.375`.

### <a name="new_camera_verticalfollowzoomdelta">VerticalFollowZoomDelta</a>

>VerticalFollowZoomDelta = _vf_zoom_delta_ (float)<br/>
>Đặt giá trị lớn hơn `0` để camera tăng `VerticalFollow` khi phóng to. Mặc định là `0`.

Tự động tăng `VerticalFollow` khi độ thu phóng vượt mức tối thiểu `ZoomOut`. Mặc định `0` giữ `VerticalFollow` cố định. Với giá trị dương, `VerticalFollow` tăng thêm một lượng bằng _`current_zoom_in`_ nhân _`vf_zoom_delta`_. Trong đó _`current_zoom_in`_ là chênh lệch giữa độ thu phóng hiện tại và mức tối thiểu do `ZoomOut` đặt.

### <a name="new_camera_far">Far</a>

Xác định mặt phẳng xa của thể tích nhìn khi dựng mô hình 3D.

### <a name="new_camera_fov">fov</a>

>fov= *fov* (float)

Góc nhìn của camera khi dựng mô hình 3D.

### <a name="new_camera_lowestcap">LowestCap</a>

Cho phép camera thu nhỏ khi hai nhân vật đứng gần nhau nhưng chạm giới hạn của sân theo chiều dọc.
Mặc định là `0`. Trước Ikemen GO 1.0, hành vi camera tương đương với `lowestcap = 1`.

### <a name="new_camera_near">Near</a>

Xác định mặt phẳng gần của thể tích nhìn khi dựng mô hình 3D.

<a name="tensionvel"></a>
### <a name="new_camera_tensionvel">TensionVel</a>

Đặt tốc độ hiệu chỉnh theo `tension`, tức tốc độ camera bám theo nhân vật theo chiều ngang. Dễ thấy khác biệt khi nhân vật dịch chuyển tức thời từ mép này sang mép kia theo trục X. Mặc định là `1`.

Tham số này cũng tác động đến tốc độ thu phóng camera của sân.

### <a name="new_camera_yshift">YShift</a>

Đặt độ dịch theo trục Y của camera khi dựng mô hình 3D.

### <a name="new_camera_yscrollspeed">YScrollSpeed</a>

>YScrollSpeed = _speed_factor_ (float)<br/>
>Đặt giá trị từ `0` đến `1` để giảm tốc độ dịch chuyển dọc của camera. Mặc định là `1`.

Mỗi frame, engine nhân độ thay đổi vị trí camera theo trục Y với _`speed_factor`_. Giá trị mặc định `1` cho tốc độ nhanh nhất, tương đương M.U.G.E.N 1.1.

Có thể dùng tham số này để giảm tốc độ dịch chuyển dọc ở chế độ _<q>Y Tension</q>_ khi đặt `TensionLow` và `TensionHigh`. `VerticalFollow` không áp dụng ở chế độ này. Tham số hữu ích khi đã giảm tốc độ thu phóng qua [`TensionVel`](Stage-features.md#new_camera_tensionvel) hoặc [`ZoomOutSpeed`](Stage-features.md#new_camera_zoomoutspeed).

### <a name="new_camera_zoomanchor">ZoomAnchor</a>

Khôi phục cách thu nhỏ của Ikemen GO 0.98.2. Khi ??t `ZoomAnchor` l? `bottom`, camera neo vào mép dưới màn hình. Với các giá trị khác, camera dùng `center`, giống M.U.G.E.N 1.1.

### <a name="new_camera_zoomindelay">ZoomInDelay</a>

Quy định số frame camera chờ trước khi bắt đầu phóng to.

### <a name="new_camera_zoominspeed">ZoomInSpeed</a>

>ZoomInSpeed = _speed_factor_ (float)<br/>
>Đặt giá trị từ `0` đến `1` để giảm tốc độ phóng to. Mặc định là `1`.

Mỗi frame, engine nhân độ thay đổi mức thu phóng với _`speed_factor`_ khi phóng to. Mặc định `1` cho tốc độ nhanh nhất, tương đương M.U.G.E.N 1.1.

### <a name="new_camera_zoomoutspeed">ZoomOutSpeed</a>

>ZoomOutSpeed = _speed_factor_ (float)<br/>
>Đặt giá trị từ `0` đến `1` để giảm tốc độ thu nhỏ. Mặc định là `1`.

Mỗi frame, engine nhân độ thay đổi mức thu phóng với _`speed_factor`_ khi thu nhỏ. Mặc định `1` cho tốc độ nhanh nhất, tương đương M.U.G.E.N 1.1.

Tham số này giới hạn tốc độ thu nhỏ trực tiếp. Nếu đặt quá thấp, nhân vật di chuyển nhanh có thể vướng mép màn hình trước khi camera thu nhỏ xong. Xem thêm [`TensionVel`](Stage-features.md#new_camera_tensionvel).

### <a name="new_ztension">Ztension</a> (nightly build only)

>Ztension = *ztension* (int)
>Quy định khoảng cách theo trục Z từ nhân vật đến mép màn hình tại thời điểm camera bắt đầu dịch lên hoặc xuống.

### <a name="new_ztensionvel">ZtensionVel</a> (nightly build only)

>ZtensionVel = *ztensionvel* (float)
>Đặt tốc độ hiệu chỉnh theo `ztension`, tức tốc độ camera bám nhân vật theo trục Z. Dễ thấy khác biệt khi nhân vật dịch chuyển tức thời theo trục Z. Mặc định là `1`.

Tham số này cũng ảnh hưởng đến tốc độ thu phóng camera khi di chuyển theo trục Z.

### <a name="new_zboundtop">ZBoundTop</a> (nightly build only)

>Zboundtop = *zboundtop* (int)
>Giới hạn trên của camera theo trục Z. Giá trị là số âm. Giảm giá trị để camera đi xa hơn theo chiều Z âm.

### <a name="new_zboundbot">ZBoundBot</a> (nightly build only)

>Zboundbot = *zboundbot* (int)
>Giới hạn dưới thường là số dương. Tăng giá trị để camera đi xa hơn theo chiều Z dương.

### <a name="new_zautocenter">ZAutocenter</a> (nightly build only)

>ZAutocenter = *ZAutocenter* (bool)
>Cố giữ camera ở giữa các nhân vật. Khi bật, `ztension` chỉ dùng để tính độ thu phóng.

## <a name="new_constants">[Constants]</a>

Các giai đoạn trong Ikemen GO có thể có các biến số liên tục kiểu nổi được đặt dưới phần DEF của giai đoạn. Trong trò chơi những biến số liên tục này có thể được phát hiện bởi tất cả các nhân vật qua [StageConst](Triggers-(new).md#new_stageconst) trigger, tên biến liên tục không nên có khoảng trống và vòng đệm.

**Chỉ có trong bản nightly:**
Trong việc xây dựng ban đêm, các liên tục giai đoạn được tự động đánh dấu.

```ini
[Constants]
WaterGround = 1
FloorType = "wood"; nightly build only
```

## <a name="new_info">[Info]</a>

<a name="attachedchar"></a>
### <a name="new_info_attachedchar">AttachedChar</a>

Nhân vật với con đường được chỉ định xuất hiện như nhân vật ở phía sân đấu. Việc sử dụng chính là để cho phép các giai đoạn thực hiện các chức năng không thể thực hiện với tập tin DEF sân đấu một mình, chẳng hạn như tương tác sân đấu.

Nhân vật bổ sung này không được tính đến cho bất cứ điều gì liên quan đến trận đấu (không thể hiện lifebar, không cần phải bị đánh bại để hoàn thành vòng, không có khả năng giết người, không thuộc nhóm P1 hoặc P2). `TeamSide` trigger trả lại 0 cho nhân vật này.

Mẹo: Sử dụng `AssertSpecial` sctrl để biến nhân vật gắn vô hình and/or làm cho nó không ảnh hưởng đến camera/pushboxes. [RedirectID](State-controllers-(new).md#changed_all_redirectid) có thể hữu ích để tạo ra sự tương tác giai đoạn.

*Ví dụ:*

```ini
AttachedChar = stages/myStage/stageInteraction.def
```

### <a name="new_info_multiple_attachedchar">Multiple AttachedChars</a>

Tối đa 4 Char được gắn có thể được gán cho một giai đoạn.

*Ví dụ:*

```ini
AttachedChar1 = stages/myStage/stageInteraction1.def
AttachedChar2 = stages/myStage/stageInteraction2.def
AttachedChar3 = stages/myStage/stageInteraction3.def
AttachedChar4 = stages/myStage/stageInteraction4.def
```

<a name="ikemenversion"></a>
### <a name="new_info_ikemenversion">IkemenVersion</a>

Định dạng phiên bản engine mà sân đấu được tạo ra. Có thể thay đổi hành vi của các tính năng nhất định.

### <a name="new_info_roundxdef">RoundXDef</a>

`RoundXDef` các tham số có thể được sử dụng để tải trước nhiều hơn 1 giai đoạn trước khi kết hợp và trao đổi với nó tại vòng cụ thể. *X* trong tên tham số đề cập đến số vòng và tham số chỉ ra giai đoạn DEF tập tin. giai đoạn tải cuối cùng vẫn còn nếu vòng tiếp theo không có `RoundXDef` tham số được gán. con đường được chỉ định có thể tương đối với giai đoạn chính DEF tập tin, thư mục dữ liệu hoặc thư mục top ikemen.

Lưu ý: Các giá trị được đọc từ `RoundXDef`, `AttachedChar` và `Music` các phần sẽ được đọc từ giai đoạn chính thay vì mỗi giai đoạn được tải trước DEF hồ sơ thay vì trong từng giai đoạn riêng lẻ.

Mẹo: Bước chính chính có thể là một giai đoạn bình thường (trong trường hợp đó gán tham số `round1def` không có ý nghĩa nhiều) hoặc một "vỏ" ví dụ chỉ với *[Info]* và *[Âm nhạc]* các phần, nếu nó được sử dụng chỉ để tải kết hợp các tham số `RoundXDef` cụ thể.

*Ví dụ:*

```ini
round1def = stages/kfm.def
round2def = stages/kfm_evening.def
round3def = stages/kfm_night.def
```

### <a name="new_info_roundloop">RoundLoop</a>

Nếu được thiết lập lên 1, giai đoạn chính, cũng như các giai đoạn tải qua [RoundXDef](Stage-features.md#new_info_roundxdef) các tham số, sẽ xuất hiện theo thứ tự tăng lên (không kể các số tròn được gán trong các tham số `RoundXDef`), vòng qua nếu cần thiết.

## <a name="model">[Model]</a>

<a name="environment"></a>
### <a name="model_environment">Environment</a>

>Environment= *hdr_file* (string)

Tên tập tin của tệp HDR. Điều khiển ánh sáng dựa trên hình ảnh của mô hình 3D.

<a name="environmentintensity"></a>
### <a name="model_environmentintensity">EnvironmentIntensity</a>

>EnvironmentIntensity= *environmentintensity* (float)

Kiểm soát sự đóng góp của ánh sáng dựa trên hình ảnh vào kết quả hiển thị của mô hình 3d

### <a name="model_offset">Offset</a>

>Offset= *offset_x*, *offset_y*, *offset_z* (float, float, float)

X, Y, và các phối hợp Z của mô hình 3D

### <a name="model_scale">Scale</a>

>Offset= *offset_x*, *offset_y*, *offset_z* (float, float, float)

Skala X, Y và Z của mô hình 3D

## <a name="music">[Music]</a>

<a name="multiple-tracks-random-selection"></a>
### <a name="music_random">Multiple tracks (chọn chọn ngẫu nhiên) </a>

Các tham số `*.bgmusic` có thể chỉ ra **nhiều hơn một** tệp âm nhạc.

```ini
round2.bgmusic = sound/bgm/a.ogg, sound/bgm/b.ogg, sound/bgm/c.ogg
```

Khi engine cần phải chơi khe nhạc đó, nó sẽ ngẫu nhiên chọn một trong những bài hát được liệt kê.

Nếu bạn sử dụng nhiều bài hát, bất kỳ cài đặt liên quan cho mỗi bài hát (điểm vòng / khối lượng) cũng có thể được viết như ** danh sách tách biệt bằng dấu chấm**, nơi mỗi giá trị áp dụng cho bài hát ở vị trí tương tự:

```ini
round2.bgmloopstart = 12345, 45678, 11111
round2.bgmloopend   = 23456, 56789, 22222
round2.bgmvolume    = 100,   90,   100
```

### <a name="music_bgmusicfinal">final.bgmusic</a>

Hành vi giống như bgmusic, nhưng đề cập đến một bài hát nên chơi trong vòng cuối.
Lưu ý: Một vòng được coi là "quyết điểm" khi ngay cả một trận hòa sẽ kết thúc trận đấu. Vì vậy nó có thể thay đổi theo thiết lập trận hòa tối đa.

Các điều chỉnh tùy chọn:
* `final.bgmloopstart`
* `final.bgmloopend`
* `final.bgmvolume`

### <a name="new_music_bgmusicroundX">roundX.bgmusic</a>

Phân xử như bgmusic, nhưng đề cập đến một bài hát nên chơi trên vòng được chỉ định trong tên tham số (e.g. round2.bgmusic sẽ chơi trên vòng thứ hai).

Các điều chỉnh tùy chọn:
* `roundX.bgmloopstart`
* `roundX.bgmloopend`
* `roundX.bgmvolume`

### <a name="new_music_bgmusiclife">life.bgmusic</a>

Giống như bgmusic nhưng đề cập đến theo dõi rằng trigger nên khi cuộc sống của nhân vật đạt được một phần trăm giá trị nhất định.

Các điều chỉnh tùy chọn:
* `bgmratio`: tỷ lệ sống mà trigger bgmusic.life nên theo dõi (30% mặc định)
* `bgmtrigger`: 0 = âm nhạc kích hoạt chỉ khi nhân vật có nguy cơ bị loại bỏ (sẽ không có vòng tiếp theo khi he/she thua), 1 = âm nhạc kích hoạt trong tất cả các vòng
* `life.bgmloopstart`
* `life.bgmloopend`
* `life.bgmvolume`

### <a name="new_music_bgmusicvictory">victory.bgmusic</a>

Giống như bgmusic nhưng đề cập đến bài hát mà trigger nên ngay sau vòng cuối cùng K.O và tiếp tục trong suốt màn hình chiến thắng.

Các điều chỉnh tùy chọn:
* `victory.bgmloopstart`
* `victory.bgmloopend`
* `victory.bgmvolume`

## <a name="new_playerinfo">[PlayerInfo]</a>

### <a name="new_playerinfo_partnerspacing">PartnerSpacing</a>

Định nghĩa số lượng pixel giữa các thành viên nhóm tại khởi đầu vòng (tín hiệu tự động tính đến localcoord giai đoạn) (phụ thể: 25)

```ini
partnerspacing = 15
```
### <a name="new_playerinfo_startx">Startx (P5-P8) </a>

Đặt vị trí x khởi đầu, bây giờ hỗ trợ giá trị cho tối đa 8 người chơi.

```ini
p6startx = 100
```
<a name="starty-p5-p8"></a>
### <a name="new_playerinfo_starty"> (P5-P8) </a>

Đặt vị trí bắt đầu y, bây giờ hỗ trợ giá trị cho tối đa 8 người chơi.

```ini
p7starty = 20
```
### <a name="new_playerinfo_startz">Startz</a>

Đặt vị trí bắt đầu z (được sử dụng với trục z), bây giờ hỗ trợ giá trị cho tối đa 8 người chơi.

```ini
p1startz = -20
```
<a name="facing-p5-p8"></a>
### <a name="new_playerinfo_facing"> đối mặt với (P5-P8) </a>

Điều khiển hướng nào người chơi đối mặt khi bắt đầu, bây giờ hỗ trợ giá trị cho tối đa 8 người chơi.

```ini
p8facing = -1
```

### <a name="new_playerinfo_topbound">TopBound</a>

> topbound = *z_position* (float)

Giới hạn chuyển động bằng cách sử dụng điều phối địa phương giai đoạn `TopBound` là giới hạn phía sau đặt `TopBound` dưới `BotBound` để cho phép chuyển động trục Z.

<a name="botbound"></a>
### <a name="new_playerinfo_botbound">BotBound</a>

> botbound = *z_position* (float)

Giới hạn chuyển động bằng cách sử dụng điều phối địa phương giai đoạn `BotBound` là giới hạn phía trước đặt `TopBound` dưới `BotBound` để cho phép chuyển động trục Z.

## <a name="new_scaling">[Scaling]</a>

Các giai đoạn có thể cho phép chuyển động trục Z và quy mô các ký tự dựa trên độ sâu của chúng. Ban đầu có sẵn trong phiên bản beta của DOS MUGEN, các tham số giai đoạn này được hỗ trợ lại trong Ikemen GO.

### <a name="new_scaling_topz">TopZ</a>

> topz = *z_position* (float)

Đề xuất vị trí Z cho `TopScale`. mặc định đến 0, giá trị bằng với `BotZ` vô hiệu hóa quy mô độ sâu.

### <a name="new_scaling_botz">BotZ</a>

> botz = *z_position* (float)

Đề xuất vị trí Z cho `BotScale`. mặc định đến 0, giá trị bằng với `TopZ` vô hiệu hóa quy mô độ sâu.

### <a name="new_scaling_topscale">TopScale</a>

> topscale = *scale* (float)

Số nhân quy mô tại `TopZ`. Tầm định là 1 (kích thước bình thường); 0.5 nghĩa là nửa kích thước.

Scaling là tuyến tính, bao gồm cả ngoài các vị trí tham chiếu, với tối thiểu 0. Nó ảnh hưởng đến kích thước sprite và khoảng cách ngang từ trung tâm camera.

Ví dụ:

```ini
[PlayerInfo]
topbound = -50     ; Back movement limit
botbound = 50      ; Front movement limit

[Scaling]
topz = -50        ; Back scaling reference
botz = 50         ; Front scaling reference
topscale = 0.8    ; 80% size at the back
botscale = 1.2    ; 120% size at the front
```

### <a name="new_scaling_botscale">BotScale</a>

> botscale = *scale* (float)

Số nhân quy mô tại `BotZ`. Tầm định là 1 (kích thước bình thường); 0.5 nghĩa là nửa kích thước.

### <a name="new_scaling_depthtoscreen">DepthToScreen</a>

Xác định vị trí Z của người chơi ảnh hưởng đến sự thay đổi Y của họ trên màn hình, cho phép kiểm soát góc nhìn tốt hơn.

Ví dụ:
```ini
depthtoscreen = 0.5; For every 2 pixels in Z space, player is offset 1 pixel in vertical screen space
```

## <a name="new_stageshaders">[Shaders]</a> (nightly build only)

Các shader tùy chỉnh có thể được tải qua sân đấu và đặt lên một bg với BGCtrl [ShaderSet](Background-features.md#shaderset-nightly-build-only).
Định nghĩa tên shader và xác định con đường tập tin của shader để tải.

```ini
[Shaders]
temple_distortion = distortion.frag
temple_wobble = wobble.frag
temple_disintegrate = disintegrate.frag
```

Đối với Vulkan, một tệp spv có cùng tên và phần mở rộng .spv được thêm vào là cần thiết.
Bg shader giai đoạn tùy chỉnh có thể được sửa đổi bằng cách sử dụng [ModifyStageBGCtrl](State-controllers-(new).md#modifybgctrl)

## <a name="new_stageinfo">[StageInfo]</a>

### <a name="new_stageinfo_portraitscale">PortraitScale</a>

Đặt quy mô vẽ chân dung (những ý tưởng tương tự như quy mô lifebar `[FightFx]`), vượt qua quy mô tự động xuất phát từ `localcoord` của sân đấu. Nếu không được thiết lập, một sân đấu độ phân giải cao hơn (`localcoord`) cần một bức chân dung lớn hơn tương đối, hoặc bạn có thể chỉ đặt `portraitscale` để bù đắp.

Để phù hợp với yếu tố quy mô, sử dụng: **`portraitscale = localcoordX / 320`**

Ví dụ: một sân đấu 720p (`localcoord = 1280,720`) sử dụng bức chân dung 240×100 cần quy mô sau đây để hiển thị ở cùng kích thước rõ ràng như trên sân đấu 240p:
```ini
portraitscale = 4
```

## <a name="new_stageportrait">Stage Portraits</a>

Tương tự như cách các nhân vật có thể có một bức chân dung, các sân đấu có thể có một bức chân dung được hiển thị trên màn hình chọn. Các bức chân dung giai đoạn được lưu trữ trong tệp SFF của giai đoạn đó, sử dụng chỉ số `9000, 1` và độ phân giải mặc định là 240x100. Chỉ số được sử dụng có thể được thay đổi trong `system.def` nếu muốn.

# <a name="zip">Loading Stages from ZIP Archives</a>
Tương tự như cách Ikemen GO có thể tải các nhân vật từ hồ sơ ZIP, chức năng này đã được mở rộng đến các giai đoạn.
Để tải một giai đoạn từ hồ sơ ZIP, chỉ cần thêm con đường vào tệp .zip dưới phần [ExtraStages] trong tệp select.def của bạn.

```ini
[ExtraStages]
; The engine will look for my_stage.def inside the zip
stages/my_stage.zip
```
tên của tập tin định nghĩa chính của sân đấu (.def) bên trong tệp phải phù hợp với tên của tập tin ZIP.
Ví dụ, cho một tệp có tên heaven.zip, công cụ sẽ tìm kiếm heaven.def bên trong nó. tệp .def có thể ở gốc của tệp hoặc bên trong một thư mục phụ có cùng tên, giống như với các ký tự.
