> [Xem bản tiếng Anh](../../pages/Updating-to-1.1.md).

Một số thay đổi trong Ikemen GO 1.1 ảnh hưởng đến nội dung viết cho 1.0. Trang này hướng dẫn cách cập nhật.

# <a name="char">Thay đổi về nhân vật</a>

## <a name="char_sctrl">State controller</a>

### <a name="char_sctrl_hitdef">HitDef</a>

`HitDef` có `attr` thiếu cả ba cờ `S`, `C` và `A` sẽ luôn đánh trượt. Với hành vi cũ, đòn chỉ trượt đối với mục tiêu không có `HitBy`.

### <a name="char_sctrl_hitoverride">HitOverride</a>

Khi đối thủ có `HitOverride` phù hợp, đòn `HitDef` đặt `p1stateno` hoặc `p2stateno` nay vẫn trúng và đối thủ chuyển sang trạng thái do `HitOverride` chỉ định. Đòn bắt phản vẫn đánh trượt và `missonoverride` vẫn có hiệu lực.

### <a name="char_sctrl_modifybgm">ModifyBGM</a>

`volume` dùng cùng thang đo với `PlayBGM`. Với hành vi cũ, giá trị này là phần trăm của `MaxBGMVolume`.

### <a name="char_sctrl_screenbound">ScreenBound</a>

`stagebound` đã lỗi thời và không còn tác dụng. `ScreenBound` luôn áp dụng hành vi tương ứng, giống M.U.G.E.N 1.1 khi `mugenversion = 1.1`.

## <a name="char_triggers">Trigger</a>

### <a name="char_triggers_map">Map</a>

Một mục trong map chưa từng được gán sẽ trả về số nguyên `0`. Kiểu trả về trước đây là số thực.

# <a name="screenpack">Thay đổi về screenpack</a>

Bạn có thể chuyển đổi screenpack viết cho 1.0 bằng [công cụ cập nhật screenpack](https://github.com/ikemen-engine/screenpack-updater/releases).

* Trong `[Select Info]`, `p1.swap.snd` và `p2.swap.snd` được đổi tên thành `p1.slot.snd` và `p2.slot.snd`.
* Trong `[Option Info]`, `menu.valuename.yes`, `menu.valuename.no`, `menu.valuename.enabled` và `menu.valuename.disabled` được thay bằng `menu.valuename.on` và `menu.valuename.off`.
* Cấu hình mặc định bỏ phông Elecbyte. `[Files]` chỉ khai báo sẵn `font0` (`Open_Sans.def`) và `font1` (`default-3x5.def`). Hãy khai báo riêng nếu screenpack dùng `font2` đến `font9`.

# <a name="select">Thay đổi về select.def</a>

Để chuyển qua lại giữa các nhân vật chung một ô, dùng các nút `cell.slot.next.key` và `cell.slot.previous.key` trong `[Select Info]`. Hai tham số `next` và `previous` của từng ô đã được thay thế.

# <a name="lua">Thay đổi về Lua</a>

Một số hàm trong `start.lua` được đổi tên để dùng cùng quy ước `f_` với các hàm khác.

* `start.loadPalettes` → `start.f_loadPalettes`
* `start.stageShuffleBag` → `start.f_stageShuffleBag`
* `start.updateDrawList` → `start.f_updateDrawList`
