> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Screenpack-features.md).

<a name="new-parameters"></a>
# <a name="parameters">Các tham số mới</a>

Ikemen GO bổ sung nhiều tham số screenpack. Tài liệu gốc lưu ý rằng các tham số này có thể thay đổi trong quá trình engine ổn định tính năng.

Tra tên tham số và chú thích tính năng trong `data/system.base.def`. Tệp này được sao chép từ `src/resources/defaultMotif.ini`, là cấu hình motif mặc định được nạp trước `system.def`.

Bạn có thể dùng screenpack mặc định trong `data/mugen1/system.def` của gói mẫu để xem cách khai báo tính năng mới và điều chỉnh các mục cần dùng cho screenpack của mình.

Xem [hướng dẫn cập nhật nội dung M.U.G.E.N](Building,-Installing-and-Distributing.md#installing_mugen) để biết cách đưa các tính năng Ikemen GO vào screenpack cũ.

# <a name="menus">Menu</a>

Khai báo các mục bằng những dòng `menu.itemname.*` trong tệp DEF của screenpack. Cách này áp dụng cho menu chính, mục tùy chọn và các màn hình menu khác.

<a name="basic-rules"></a>
## Quy tắc cơ bản

<a name="show--rename-an-item"></a>
### Hiện hoặc đổi tên một mục

```ini
menu.itemname.arcade = "ARCADE"
```

<a name="disable-hide-an-item"></a>
### Tắt hoặc ẩn một mục

Ghi khóa với giá trị trống để tắt mục. Chuyển dòng thành chú thích vẫn giữ mục mặc định.

```ini
menu.itemname.arcade =
```

<a name="change-order"></a>
### Đổi thứ tự

Các mục xuất hiện theo thứ tự khai báo trong tệp DEF.

<a name="ikemen-only-modes"></a>
### Chế độ riêng của Ikemen GO

Nhiều chế độ bổ sung chưa có `itemname` mặc định. Hãy khai báo mục để chúng xuất hiện trong menu.

```ini
menu.itemname.freebattle = "QUICK MATCH"
```

<a name="submenus-grouping"></a>
## Menu con

<a name="syntax"></a>
### Cú pháp

```ini
menu.itemname.<optional_submenus>.<item> = "Displayed text"
```

* `<optional_submenus>` là một hoặc nhiều tên tùy chọn, phân tách bằng dấu chấm. Các tên này dùng để nhóm mục, tương tự thư mục.
* `<item>` là mã mục được engine dành riêng, có trong danh sách bên dưới.

<a name="how-to-make-a-submenu"></a>
### Tạo menu con

Một menu con có hai phần.

1. Dòng khai báo mục dùng để mở menu con.

```ini
menu.itemname.extras = "EXTRAS"
```

2. Các dòng khai báo mục bên trong, dùng chung tiền tố.

```ini
menu.itemname.extras.freebattle = "QUICK MATCH"
menu.itemname.extras.back       = "BACK"
```

<a name="disabling-a-submenu"></a>
### Tắt menu con

Ví dụ tắt mục mở menu con:

```ini
menu.itemname.menuvideo =
```

Thao tác này cũng xóa các mục nằm dưới `menuvideo.*`.

Khi dựng lại menu, chọn một trong hai cách sau.

* Dùng tên mới cho menu con.
* Tắt từng mục cụ thể bên trong menu con.

<a name="notes"></a>
### Lưu ý

* `back` quay lại menu trước.
* `spacer` chèn một dòng trống. Dùng `spacer1`, `spacer2` và các tên tương tự để chèn nhiều dòng. Mọi giá trị khác rỗng đều bật mục này.

---

<a name="supported-item-names-reserved-by-the-engine"></a>
## Tên `item` được engine hỗ trợ

`item` là tên dùng để mở chế độ chơi, chỉnh tùy chọn hoặc điều hướng menu.

<a name="all-menus"></a>
### Các mục dùng chung

* `back` quay lại menu trước.
* `spacer` chèn dòng trống. Dùng `spacer1`, `spacer2` và các tên tương tự. Mọi giá trị khác rỗng đều bật mục này.

<a name="main-menu-mugen-defaults"></a>
### Menu chính mặc định của M.U.G.E.N

Engine nạp các mục mặc định khi screenpack không ghi đè bằng menu riêng.

* `arcade`: Arcade Mode
* `versus`: Versus Mode
* `teamarcade`: Team Arcade
* `teamversus`: Đội Vận
* `teamcoop`: Nhóm hợp tác
* `survival`: Sự sống sót
* `survivalcoop`: Hợp tác xã sống sót
* `training`: Chế độ đào tạo
* `watch`: Chế độ xem
* `options`: Các lựa chọn
* `exit`: Thôi ra khỏi trò chơi

<a name="main-menu-ikemen-go-extras"></a>
### Các mục bổ sung của Ikemen GO

Thêm các mục sau để mở những chế độ và chức năng riêng của Ikemen GO.

* `versuscoop`: Đối với hợp tác
* `freebattle`: Đáp ứng nhanh
* `storymode`: Chế độ câu chuyện
* `serverhost`: Game chủ nhà
* `serverjoin`: Join Game (đặt sẵn)
* `server`: được mở tự động bởi `serverhost`/`serverjoin` (đặt sẵn)
* `joinadd`: mới IP Địa chỉ
* `netplayversus`: Online Versus
* `netplayteamcoop`: Hợp tác xã trực tuyến
* `netplaysurvivalcoop`: Cuộc sống trực tuyến
* `timeattack`Tiêu khắc:
* `bonusgames`: Các trò chơi tiền thưởng
* `randomtest`: Endless Watch
* `replay`: Chơi lại
* `back`: trở lại menu trước
* `bonus`: được sử dụng nội bộ (được lưu trữ)
* `connect`: được sử dụng nội bộ (được lưu trữ)

Có thể thêm chế độ chơi bằng mô-đun bên ngoài. [Repo mô-đun](https://github.com/ikemen-engine/modules) có các chế độ mẫu sau.

* `bossrush`Boss Rush:
* `vs100kumite`: VS 100 Kumite
* `timechallenge`: Thách thức thời gian
* `scorechallenge`: Score Challenge

<a name="options"></a>
### Options

* `language`Ngôn ngữ:
* `difficulty`: Mức độ khó khăn
* `roundtime`: Giới hạn thời gian
* `lifemul`Cuộc sống
* `singlevsteamlife`: Cuộc sống đồng đội VS đơn
* `gamespeed`: Game Speed
* `roundsnumsingle`: Rounds to Win (Bản đơn)
* `maxdrawgames`: Max Draw Games
* `credits`: tín dụng
* `aipalette`: Arcade Palette
* `aisurvivalpalette`: Thang liệu sống sót
* `airamping`: AI Ramping
* `quickcontinue`: Nhanh tiếp tục
* `autoguard`: tự động bảo vệ
* `dizzy`: Giật gân
* `guardbreak`: Bắt khe bảo vệ
* `redlife`Đời sống đỏ
* `teamduplicates`: Nhóm Duplicates
* `teamlifeshare`: chia sẻ cuộc sống nhóm
* `teampowershare`: chia sẻ sức mạnh của nhóm
* `roundsnumtag`: round to win (Tag)
* `losekotag`: Đối tác KOed Lose
* `mintag`: Min Tag Chars
* `maxtag`: Max Tag Chars
* `roundsnumsimul`: Rounds to Win (Simul)
* `losekosimul`: Player KOed Lose
* `minsimul`Min Simul Chars
* `maxsimul`: Max Simul Chars
* `turnsrecoverybase`: Chuyển lại căn cứ phục hồi
* `turnsrecoverybonus`: Trở lại tiền thưởng phục hồi
* `minturns`: Min biến Chars
* `maxturns`: Max chuyển Chars
* `renderer`: Renderer
* `gles32`: OpenGL ES 3.2 Giới thiệu
* `gl33`: OpenGL 3.3 Nhà cung cấp
* `vk13`: Vulkan 1.3 Nhà cung cấp
* `resolution`: Định nghĩa (đặt sẵn)
* `resolution.WxH`: Định nghĩa từ hậu tố (e.g `320x240`)
* `resolution.customres`: Lập nhập độ phân giải tùy chỉnh
* `fullscreen`: Fullscreen
* `vsync`: VSync
* `aspectratio`: Aspect Ratio (để lưu trữ menu)
* `aspectratio.defaultaspect`: Tỷ lệ Aspect mặc định
* `aspectratio.stageaspect`: Tỷ lệ khía cạnh sân đấu
* `aspectratio.customaspect`: Tỷ lệ khía cạnh tùy chỉnh
* `aspectratio.WxH`: Tỷ lệ Aspect từ hậu tố (e.g. `3x4`)
* `keepaspect`: Giữ tỷ lệ hình ảnh
* `windowscalemode`: Mode quy mô cửa sổ
* `msaa`: MSAA
* `shaders`: Shaders (đặt sẵn; tự động lấp đầy từ `external/shaders`)
* `noshader`: Thiết lập chọn shader
* `enablemodel`: Mô hình 3D
* `enablemodelshadow`: 3D Model Shadow
* `mastervolume`: Volume Master
* `bgmvolume`: BGM Số lượng
* `sfxvolume`: SFX Số lượng
* `audioducking`: Audio Ducking
* `stereoeffects`: Stereo hiệu ứng
* `panningrange`: Panning Range
* `keyboard`: Key Config
* `gamepad`: Joystick Config
* `inputdefault`: Cài đặt lại cài đặt Key/Joystick
* `players`: Max Players
* `debugkeys`: Debug Keys
* `debugmode`: Chế độ Debug
* `vsscreenloading`: VS Screen Loading
* `turnsloading`: Chuyển tải
* `portchange`: Cảng chủ (TCP)
* `rollbackport`: Port Rollback (UDP) (nightly build only)
* `netcode`: Netcode
* `framedelay`: Trễ quay lại khung
* `default`: Giá trị mặc định
* `savesettings`: Save Settings
* `savereturn`: Cứu và trở lại
* `return`: Trở lại mà không tiết kiệm

<a name="key-menu"></a>
### Menu khóa

* `configall`: Config All
* `up`Đứng lên:
* `down`Đứng xuống:
* `left`Bên trái:
* `right`Đúng:
* `a`: A
* `b`: B
* `c`: C
* `x`: X
* `y`: Y
* `z`: Z
* `start`Bắt đầu:
* `d`: D
* `w`: W
* `menu`: Menu
* `rumble`: Rumble
* `back`Trở lại:
* `page`: Page

<a name="pause-menu"></a>
### Menu tạm dừng

* `keyboard`: Key Config
* `gamepad`: Joystick Config
* `inputdefault`: Cài đặt lại cài đặt Key/Joystick
* `commandlist`: Những người chuyển động
* `characterchange`: Trở lại màn hình chọn
* `exit`: Trở lại menu chính
* `reset`: Round Reset
* `reload`Rematch:

<a name="training-menu"></a>
### Menu đào tạo

Tương tự như menu Pause, với một vài mục cụ thể về đào tạo:

* `dummycontrol`: Dumb Control
* `ailevel`: AI Mức độ
* `dummymode`: Chế độ Dummy
* `guardmode`: Chế độ bảo vệ
* `fallrecovery`: Tái phục hồi mùa thu
* `distance`: Khoảng cách
* `buttonjam`: Button Jam

---

<a name="extra-behavior-and-tips"></a>
## Hành vi và mẹo bổ sung

* Bạn có thể pha trộn và di chuyển các mặt hàng vào các phân khúc khác nhau (bao gồm cả những thứ được tổ) mà không giới hạn.
* Các menu phụ nên được khai báo trước các mục sử dụng chúng.
* Trong Menu chính, nếu một menu phụ chỉ chứa một tùy chọn hợp lệ (`back` không tính), Ikemen có thể bỏ qua việc hiển thị submenu và trigger tùy chọn đó trực tiếp.
* Các tên mục được thêm vào qua các mô-đun bên ngoài cũng hoạt động với hệ thống này.
* Hãy xem `data/system.base.def` là một ví dụ hoàn chỉnh.

<a name="disabling-default-options-categories-start-from-scratch"></a>
### Thiết lập các danh mục tùy chọn mặc định (bắt đầu từ không)

```ini
menu.itemname.menugame =
menu.itemname.menuvideo =
menu.itemname.menuaudio =
menu.itemname.menuinput =
menu.itemname.menuengine =
menu.itemname.spacer1 =
menu.itemname.portchange = Port Change
menu.itemname.default = Default Values
menu.itemname.spacer2 =
menu.itemname.savereturn = Save and Return
menu.itemname.return = Return Without Saving
```

<a name="selectdef-parameters-and-options"></a>
# <a name="select">select.def tham số và tùy chọn</a>

Hãy tham khảo tệp `select.def` mặc định được phân phối với engine để biết chi tiết và hướng dẫn liên quan đến các tham số nhân vật và giai đoạn mới, cũng như các tùy chọn chế độ mới có thể được đặt thông qua `select.def`.
