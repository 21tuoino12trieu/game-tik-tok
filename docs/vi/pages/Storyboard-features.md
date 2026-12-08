> [Xem bản tiếng Anh](../../pages/Storyboard-features.md).

# <a name="scenedef">[Scenedef]</a>

## <a name="scenedef_keys">keys</a>

`key.skip` hiện toàn bộ đoạn chữ đang được vẽ dần. Khi chữ đã hiện hết, nút này chuyển sang cảnh tiếp theo. Mặc định là `s`.

`key.cancel` dừng trình chiếu storyboard. Mặc định là `a`, `b`, `c`, `x`, `y`, `z`, `m`.

## <a name="scenedef_stopmusic">stopmusic</a>

`stopmusic` quy định nhạc có dừng khi bắt đầu và kết thúc trình chiếu storyboard hay không. Mặc định là `1`.

# <a name="scene">[Scene X]</a>

## <a name="scene_bgmvolume">bgm.volume</a>

`bgm.volume` chỉnh âm lượng nhạc. Giá trị `100` tương ứng với 100% và cũng là mặc định.

## <a name="scene_bgmloopstart">bgm.loopstart</a>

`bgm.loopstart` chỉ định vị trí bắt đầu lặp theo số thứ tự mẫu âm thanh.

## <a name="scene_bgmloopend">bgm.loopend</a>

`bgm.loopend` chỉ định vị trí kết thúc lặp theo số thứ tự mẫu âm thanh.

## <a name="scene_fontscale">layerX.font.scale</a>

`layerX.font.scale` đặt hệ số co giãn cho `layerX.font`.

## <a name="scene_fontheight">layerX.font.height</a>

`layerX.font.height` ghi đè chiều cao phông TTF của `layerX.font`.

## <a name="scene_palfx">layerX.palfx</a>

Tương tự [state controller PalFX](https://potsmugen.github.io/ikemen-merged-docs/sctrl#palfx), các phần tử `anim` và `spr` của storyboard có thể áp dụng hiệu ứng tạm thời hoặc lâu dài lên bảng màu qua các tham số `palfx`. Xem [danh sách hậu tố PalFX](Lifebar-features.md#existing_all_palfx) để biết tác dụng của từng tham số tùy chọn.

## <a name="scene_textspacing">layerX.textspacing</a>

`layerX.textspacing` tăng khoảng cách giữa các ký tự theo trục `x` và `y`. Mặc định là `0, 0`.

## <a name="scene_textwindow">layerX.textwindow</a>

`layerX.textwindow` xác định vùng vẽ chữ qua `x1, y1, x2, y2`. Khi khai báo vùng này, văn bản tự xuống dòng trong đó như ô chữ ở màn hình chiến thắng.

## <a name="scene_velocity">layerX.velocity</a>

`layerX.velocity` đặt vận tốc theo `x` và `y` của lớp chữ, dùng cho chữ cuộn và các hiệu ứng tương tự. Mặc định là `0, 0`.
