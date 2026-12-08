> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Background-features.md).

<a name="changes-to-background-parameters"></a>
# <a name="changed">Thay đổi các tham số nền</a>

Một số tham số nền kế thừa từ M.U.G.E.N có hành vi thay đổi trong Ikemen GO.

<a name="bg-shared-parameters"></a>
## <a name="changed_bg"> [BG] (các tham số chung) </a>

### <a name="changed_bg_zoomdelta">zoomdelta</a>

>zoomdelta = *dzoom_x*, *dzoom_y* (float, float)
>Chỉ định số lượng mà ảnh hưởng đến quy mô của yếu tố.

Điểm thứ hai của `zoomdelta` không được đọc trong MUGEN 1.1, nhưng ở đây nó được xử lý như ** Y hướng** zoomdelta. Nếu bỏ qua, cùng một giá trị như mục đầu tiên được nhập và cùng một xử lý như MUGEN 1.1 được thực hiện.

### <a name="changed_bg_layerno">layerno</a>

>layerno = *layer_number* (int)
>Định nghĩa lớp giai đoạn mà các yếu tố sẽ được vẽ

Ngoài 0 và 1, tham số này bây giờ cũng chấp nhận **-1**.
Các yếu tố trong lớp **-1**sẽ được vẽ** đằng sau lớp 0**. Mặc dù điều này không thay đổi chức năng sân đấu, nó có thể cho phép các nhân vật được vẽ giữa các yếu tố trong hai lớp đó.

* Lưu ý:* Vì sự tương thích ngược, hiện tại tính năng này chỉ hoạt động trong các sân đấu với `ikemenversion`.

## <a name="changed_bgctrl"> [BGCtrl] (Controllers) </a>

<a name="sinx-and-siny"></a>
### <a name="changed_bgctrl_sinxy">SinX và SinY</a>

MUGEN 1.1 có một lỗi trong đó `SinX` và `SinY` của `BGCtrl` bỏ qua cha mẹ `BGCtrlDef` *looptime*. Do đó, trong Ikemen GO, chuyển động của `SinX` và `SinY` của một sân đấu được tạo ra với MUGEN 1.1 trong tâm trí có thể trông kỳ lạ.
Điều này có thể được giải quyết bằng cách so sánh thời gian vòng lặp của `BGCtrlDef` và thời gian của `SinX` và `SinY`.

<a name="new-background-parameters"></a>
# <a name="new">Các tham số nền mới</a>

Dưới đây là các tham số mới độc quyền cho Ikemen GO.

<a name="bgdef-definition"></a>
## <a name="new_bgdef"> [BGDef] (định nghĩa) </a>

### <a name="new_bgdef_roundpos">RoundPos</a>

>RoundPos = *round_flag* (bool)
>Đặt lên 1 để xoay quanh vị trí của các yếu tố nền đến sàn, mô phỏng hành vi của MUGEN cũ hơn.

Tầm định **1**nếu `mugenversion` là dưới**1.0**và `ikemenversion` là**0** (đường độ cũ).
Các thông số này cũng có thể được sử dụng trong một yếu tố nền riêng lẻ (các khối `[BG]`).

### <a name="new_bgdef_model">Model</a>

>Model = *model_file* (string)
>Tên tập tin của một tập tin mô hình 3D. Được hỗ trợ: **gltf**, **glb**.

Nó được khuyến cáo để sử dụng các định dạng hình ảnh PNG / JPEG / nhúng cho kết cấu. ** DDS**kết cấu nén** không được hỗ trợ.
Hãy chắc chắn nguồn gốc thế giới của mô hình là ở điểm khởi đầu camera.

### <a name="new_bgdef_scenenumber">SceneNumber</a>

>SceneNumber = *scene_number* (int)
>Khảnh tượng để sử dụng từ một tập tin mô hình 3D.

Tầm định nghĩa đến 0, yêu cầu `Model` được xác định.

### <a name="new_bgdef_fov">FOV</a>

>FOV = *field_of_view* (float)
>Khu vực nhìn được sử dụng cho mô hình 3D.

Tầm định nghĩa đến 0, yêu cầu `Model` được xác định.

### <a name="new_bgdef_near">Near</a>

>Near = *near_distance* (float)
>Bảng gần của khung cảnh khi mô hình 3D được hiển thị.

Các mặc định là 0. Nó được khuyến cáo để đặt nó cho một giá trị thấp nhưng không bằng 0, chẳng hạn như `0.1`- yêu cầu `Model` được định nghĩa.

### <a name="new_bgdef_far">Far</a>

>Far = *far_distance* (float)
>Bảng xa của khung hình khi mô hình 3D được hiển thị.

Các mặc định đến 0. Nó được khuyến cáo để thiết lập nó cho một giá trị cao, chẳng hạn như: `1000`- yêu cầu `Model` được định nghĩa.

### <a name="new_bgdef_modeloffset">ModelOffset</a>

>ModelOffset = *offset_x*, *offset_y*, *offset_z* (float, float, float)
>Tương đương vị trí của mô hình 3D

Các mặc định là 0, 0, 0. Dịch mô hình trong không gian 3D, với (0, 0, 0) là nguồn gốc thế giới của mô hình `Model` được định nghĩa.

### <a name="new_bgdef_modelrotate">ModelRotate</a>

>ModelRotate = *rotate_x*, *rotate_y*, *rotate_z* (float, float, float)
>Tránh xoay của mô hình 3D

Tiểu đồ xoay trong không gian 3D xung quanh nguồn gốc thế giới của mô hình `Model` được định nghĩa.

### <a name="new_bgdef_modelscale">ModelScale</a>

>ModelScale = *scale_x*, *scale_y*, *scale_z* (float, float, float)
>Tỷ lệ quy mô của mô hình 3D

Các mặc định đến 1, 1, 1. Scaling mô hình xung quanh thế giới nguồn gốc của mô hình `Model` được định nghĩa.

### <a name="new_bgdef_shader_name">Shader.name</a> (nightly build only)

>Shader.name = *shader_name* (string)

Chỉ định tên của shader tùy chỉnh hiện đang tải sẽ áp dụng shader đó cho BG.

### <a name="new_bgdef_shader_paramX">Shader.paramX</a> (nightly build only)

>Shader.paramX = *value* (float)

X được giới hạn từ 0 đến 15, và tối đa 16 giá trị có thể được gửi.

### <a name="new_bgdef_shader_tex_spr">Shader.texX.spr</a> (nightly build only)

>Shader.texX.spr = *group, image* (int)

### <a name="new_bgdef_shader_tex_anim">Shader.texX.anim</a> (nightly build only)

>Shader.texX.anim = *anim_no* (int)

Chỉ định kết cấu để gửi đến shader tùy chỉnh. Các sprite được chỉ định ở đây có thể được sử dụng như kết cấu trong shader tùy chỉnh. Bạn có thể xác định 1 hoặc 2 cho X, và gửi lên đến hai sprite. Mỗi text có thể được gán một số sprite (spr) hoặc một số anim. Không thể gán cả hai số sprite và anim cho cùng một số text đồng thời. lưu ý rằng vì các kết cấu được tải như dữ liệu thô, hình ảnh với bảng màu có thể không hiển thị chính xác như hiện tại.

<a name="bg-type--video"></a>
## <a name="new_bgvideo"> [BG] (tiêu = video) </a>

Ikemen GO thêm một loại hình nền ** video** chơi phương tiện như một yếu tố BG. Nó sử dụng khối `[BG ...]` thông thường và tham gia vào thứ tự vẽ giống như các loại BG khác.

<a name="media-support"></a>
### Hỗ trợ truyền thông
* **Containers:** WebM (`.webm`), Matroska (`.mkv`)
* *Codec video:* VP8, VP9
* ** Các codec âm thanh:** Opus, Vorbis
> Các bản phát âm nếu có trong phương tiện truyền thông.

<a name="coordinate-system--base-pivot"></a>
### Hệ thống phối hợp & vòng xoay cơ sở
* **Stages:**base pivot is the**center of the screen**.
* **Mô-tiêu & storyboards:**trọng tâm cơ sở là** phía trên bên trái của màn hình**.

<a name="parameters-video-specific"></a>
### Các tham số (đặc biệt với video)
>type = `video` (trừng, cần thiết)
>Có thể là `video`.

>path = *filepath* (string, required)
>Path to the media file. By default resolves relative to the engine ⁇ s **video** directory (các path tuyệt đối cũng được hỗ trợ).

>volume = *volume* (int, optional)
>Tầm âm thanh, mặc định là **100**.

>loop = *loop_flag* (boolean int, optional)
>Đặt lên **1** để lặp video.

>ignoregamespeed = *ignore_flag* (boolean int, optional) (nightly build only)
>Theo mặc định, video và âm thanh của nó chậm lại và tăng tốc với trò chơi, giống như các yếu tố giai đoạn khác (KO chậm lại, tùy chọn tốc độ trò chơi), và làm chậm phát âm ở độ cao thấp hơn.

>scalemode = *mode* (string, optional)
>Làm thế nào khung video được kích thước vào cửa sổ.
>`none` (không có quy mô) · `fit` (đơn vị phù hợp, letter/pillar-box nếu cần thiết) · `fitwidth` (thiết độ phù hợp; chiều cao crop/pad) · `fitheight` (thiết độ phù hợp; chiều rộng crop/pad) · `zoomfill` (chiếc bìa đồng bộ; tràn trung tâm cây trồng) · `stretch` (không đồng bộ lấp đầy; có thể làm sai lệch).

>scalefilter = *filter* (string, optional)
>Scaling filter, mặc định của fastbilinear, tùy chọn: `lanczos`, `fastbilinear`, `bilinear`, `bicubic`, `experimental`, `neighbor`, `area`, `bicublin`, `gauss`, `sinc`, `spline`.

* Lưu ý:* Các biến đổi cấp độ yếu tố như `scalestart` / `scaledelta` và phóng to camera (`zoomdelta`, `zoomscaledelta`) được áp dụng **ngoài** kích thước được ám chỉ bởi `scalemode`.

<a name="standard-background-parameters"></a>
### Các tham số nền tiêu chuẩn
Công việc sau đây với video giống như đối với các yếu tố normal/anim trừ khi ghi chú:
`layerno`, `start`, `delta`, `positionlink`, `id`, `velocity`, `sin.x`, `sin.y`, `scalestart`, `scaledelta`, `zoomdelta`, `zoomscaledelta`, `maskwindow`, `window`, `windowdelta`, `roundpos`, `angle`, `xangle`, `yangle`, `projection`, `focallength`, `xshear`.

<a name="untested"></a>
### Untested
`trans`, `alpha`, `palfx`.

<a name="bg-shared-parameters-1"></a>
## <a name="new_bg"> [BG] (các tham số chung) </a>

### <a name="new_bg_angle">Angle</a>

>Angle = *angle* (int)
>Chỉ định góc quay của yếu tố BG.

### <a name="new_bg_xangle">XAngle</a>

>XAngle = *xangle* (int)
>Định nghĩa sự xoay quanh trục X của yếu tố BG.

### <a name="new_bg_yangle">YAngle</a>

>YAngle = *yangle* (int)
>Chỉ định xoay trục Y của yếu tố BG.

### <a name="new_bg_autoresizeparallax">AutoResizeParallax</a>

>AutoResizeParallax = *resize_flag* (boolean)
>Thiết lập 1 để tự động sửa kích thước nhịp điệu khi phóng to.

Định nghĩa xem có phải tự động điều chỉnh kích thước của các yếu tố `parallax` khi phóng to. Bằng cách đặt điều này lên **0** và xác định `ZoomDelta`, bạn có thể tái tạo hành vi tương tự như khi `parallax` phóng to trong MUGEN 1.1.

### <a name="new_bg_xbottomzoomdelta">XBottomZoomDelta</a>

>XBottomZoomDelta = *xzoom* (float)
>Chỉ định tỷ lệ giảm thang X của cạnh dưới cùng của hình ảnh khi phóng to.

Phản ứng cho các sân đấu sử dụng `parallax` nơi quy mô X trên bề mặt dưới trở nên nhỏ bất thường / đông lạnh khi phóng to nghiêm trọng (bằng cách thiết kế) [`AutoResizeParallax`](#new_bg_autoresizeparallax) được thiết lập là **1**.

### <a name="new_bg_projection">projection</a>

>Projection = *projection* (string)
>`perspective`: biến dạng so với ** trung tâm màn hình**
>`perspective2`: sự biến dạng so với **sprite**
>`orthographic`: không có sự biến dạng
Theo mặc định là `orthographic`.

### <a name="new_bg_focallength">FocalLength</a>

>FocalLength = *focallength* (float)
>Độ dài trọng tâm cho các dự đoán góc nhìn. Không có hiệu ứng trừ khi `projection` là `perspective` hoặc `perspective2`.

### <a name="new_bg_xshear">XShear</a>

>XShear = *xshear* (float)
>Chỉ định cắt ngang để áp dụng cho yếu tố BG.

### <a name="new_bg_zoomscaledelta">ZoomScaleDelta</a>

>ZoomScaleDelta = *zscale_dx*, *zscale_dy* (float, float)
>Lập ngược `ZoomDelta`, mặc định là 0,0.

Sử dụng một sự điều chỉnh ngược cho `ZoomDelta`, chủ yếu là để sửa sai lệch tỷ lệ hình ảnh khi phóng to. đọc hai giá trị cho X và Y; bạn có thể áp dụng sự điều chỉnh chỉ cho một trục bằng cách bỏ qua trục khác.

## <a name="new_bgctrl"> [BGCtrl] (Controllers) </a>

### <a name="new_bgctrl_palfx">PalFX</a>

Nó hoạt động giống như nhân vật `PalFX`, nhưng với các yếu tố nền. hiệu ứng được áp dụng ** vĩnh viễn** (do cách `BGCtrl`s hoạt động). Để thiết lập lại nó, tuyên bố `PalFX` một lần nữa với các tham số trống (tất cả là tùy chọn). Sử dụng `BGPalFX` trong một nhân vật sẽ tạm thời thay thế tất cả `PalFX` `BGCtrl`.

*Ví dụ về tổng hợp:*

```ini
; Example only — actual parameters mirror char PalFX
[BGCtrl pal_example]
type = PalFX
time = 0, 60
; add = r,g,b
; mul = r,g,b
; sinadd = r,g,b, period, offset
```

### <a name="new_bgctrl_remappal">RemapPal</a>

Quét lại một bảng màu từ sân đấu SFF file to another palette from the same file.This can be used to perform static palette changes without duplicating sprites, and to remap palette dynamically using `ModifyBGCtrl`.

*Ví dụ về tổng hợp:*

```ini
[BGCtrl 1]
type = RemapPal
time = 200
source = 0,0
dest = 2,5
```

### <a name="new_bgctrl_sctrlid">SctrlId</a>

>sctrlid = *ID* (int)
>Chỉ định một số ID để đề cập đến khối điều khiển nền này.

Được sử dụng như vậy một ký tự [`ModifyBGCtrl`](State-controllers-(new).md#modifybgctrl) có thể nhắm mục tiêu vào các bộ điều khiển nền giai đoạn cụ thể ID nếu cần thiết.

<a name="shaderset-nightly-build-only"></a>
### <a name="new_bgctrl_shaderset">ShaderSet</a> (nightly build only)

Nó hoạt động giống như nhân vật `ShaderSet`, nhưng với các yếu tố nền hiệu ứng kéo dài trong khi bộ điều khiển hoạt động.

*Ví dụ về tổng hợp:*

```ini
[BGCtrl Shader]
type = ShaderSet
time = 0, 300
name = distortion
param0 = 0.1
param1 = 0.001
```
