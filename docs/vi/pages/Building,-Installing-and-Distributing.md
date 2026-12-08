> [Xem bản tiếng Anh](../../pages/Building,-Installing-and-Distributing.md).

# <a name="building">Biên dịch</a>

Xem [hướng dẫn biên dịch](../../../BUILDING.md) đi kèm mã nguồn để biết chi tiết.

# <a name="installing">Cài đặt và phân phối</a>

## <a name="installing_engine">Cài engine</a>

Tải bản phát hành từ [trang Releases](https://github.com/ikemen-engine/Ikemen-GO/releases). Nếu muốn thử tính năng đang phát triển, tải [bản nightly](https://github.com/ikemen-engine/Ikemen-GO/releases/tag/nightly). Bản nightly có thể còn lỗi. Cả hai bản dựng đều đi kèm nội dung mẫu để chạy sau khi giải nén.

## <a name="installing_chars">Cài nhân vật và sân đấu</a>

Giải nén nhân vật vào `chars/` và sân đấu vào `stages/`. Thêm cả hai vào `select.def`. Đường dẫn mặc định là `data/select.def` và có thể thay đổi theo motif đang dùng.

Xem chú thích trong `select.def` đi kèm bản dựng để biết cú pháp thêm nhân vật và sân.

**Trên Android**, hãy sao chép `select.def` vào thư mục con của motif rồi sửa bản sao. Ví dụ, nếu `system.def` của motif nằm trong `data/ikemen1/`, hãy sửa `data/ikemen1/select.def`. Ứng dụng có thể ghi đè `data/select.def` khi giải nén tài nguyên lúc cài lần đầu hoặc khi cập nhật nightly.

## <a name="installing_motifs">Sử dụng motif</a>

Motif là bộ cấu hình diện mạo và âm thanh của giao diện, cùng những phần như danh sách nhân vật. Motif gốc nằm trong `data/`. Đặt motif tùy chỉnh vào thư mục con, chẳng hạn `data/kfm/`. Có thể chọn motif bằng tùy chọn dòng lệnh `-r` hoặc chỉnh cấu hình. Xem [tham số dòng lệnh](Miscellaneous-info.md#cmd).

Một motif có thể gồm:

- `select.def` chứa danh sách nhân vật, sân đấu, tham số của từng mục và thiết lập cơ bản cho các chế độ.
- `system.def` khai báo screenpack, gồm hình ảnh, âm thanh, nhạc giao diện và các tham số tùy chỉnh.
- Các tệp storyboard.
- `fight.def` khai báo thanh máu và điều khiển hình ảnh, âm thanh trong trận.

**Ghi chú đối chiếu mã nguồn.** Bản tiếng Anh ở mục này nhắc đến `save/config.json`. Checkout hiện tại đọc `save/config.ini`. Để đặt motif mặc định, chỉnh khóa `Motif` trong mục `[Config]`, ví dụ `Motif = data/kfm/system.def`. Xem [cấu hình mặc định](../../../src/resources/defaultConfig.ini).

Để cài motif tải về, giải nén vào một thư mục riêng. Nếu thư mục đó chứa các tệp của motif, chuyển cả thư mục vào `data/` của Ikemen GO. Nếu thư mục chỉ chứa thêm một thư mục con, hãy chuyển thư mục con chứa các tệp motif vào `data/`.

## <a name="installing_customizing">Tùy chỉnh và phân phối motif</a>

Tài liệu đi kèm M.U.G.E.N khuyên giữ các tệp motif gốc và chỉnh trên bản sao. Cách này đặc biệt hữu ích với Ikemen GO vì các tệp cơ sở còn đóng vai trò ví dụ chạy được cho tính năng mới. Tách tùy chỉnh riêng cũng giúp chuyển sang phiên bản engine khác dễ hơn.

Để tạo motif riêng, tạo một thư mục con trong `data/` và sao chép `system.def` vào đó. Với các tệp khác cần sửa, cũng sao chép vào thư mục motif trước. Khi motif thiếu một tệp dữ liệu, engine sẽ tìm tệp mặc định trong `data/`. Ví dụ, nếu bạn bỏ qua `select.def`, engine dùng `data/select.def`.

Engine tìm phông theo thứ tự sau:

1. Thư mục con của motif.
2. Thư mục `data/`.
3. Thư mục `font/`.

Nên để phông riêng cùng các tệp motif và dùng đường dẫn tương đối. Ví dụ, nếu `data/kfm/system.def` tham chiếu `font/myFont.def`, engine sẽ tìm `data/kfm/font/myFont.def` trước.

Khi phát hành riêng motif, hãy đóng gói các tệp liên quan đến motif. Bản game hoàn chỉnh hoặc tuyển tập có thể đóng gói engine cùng nội dung. Tách motif khỏi tệp thực thi cũng giúp người dùng trên các hệ điều hành khác nhau dễ cài đặt và chuyển phiên bản.

## <a name="installing_mugen">Cập nhật nội dung M.U.G.E.N</a>

Ikemen GO hướng tới tương thích với nhân vật, sân, storyboard, lifebar và screenpack phát hành cho M.U.G.E.N 1.0 và 1.1. Với nội dung WinMUGEN, mức tương thích nhắm tới là mức của M.U.G.E.N 1.1. Nếu nội dung gặp lỗi, hãy kiểm tra cú pháp trước vì Ikemen GO có thể xử lý cú pháp sai nghiêm ngặt hơn. Nếu đó là lỗi tương thích, tìm báo cáo trùng rồi [gửi issue](https://github.com/ikemen-engine/Ikemen-GO/issues).

Nhân vật và sân có thể sử dụng các tính năng mới của Ikemen GO dù tệp `.def` của chúng đặt `mugenversion` nào.

Để giữ tương thích với motif M.U.G.E.N, phần lớn tính năng screenpack và lifebar riêng của Ikemen GO mặc định tắt trên các motif đó. Chẳng hạn, các [menu con](Screenpack-features.md#submenus-grouping), [chế độ mới](Miscellaneous-info.md#modes), chế độ đội [Tag](Miscellaneous-info.md#tag) và [Ratio](Miscellaneous-info.md#modes), cùng [hệ thống điểm](Miscellaneous-info.md#score) có thể cần được bật hoặc cấu hình thêm.

Trước khi nâng cấp motif cũ, hãy thử screenpack và lifebar mặc định để làm quen với các tính năng mới. Bản tiếng Anh liệt kê các tệp mẫu sau. Tệp đi kèm có thể khác giữa các gói và phiên bản:

- `data/select.def` có chú thích về tham số nhân vật, sân và cấu hình chế độ.
- `data/system.def` khai báo screenpack WinMUGEN 240p.
- `data/mugen1/system.def` khai báo screenpack M.U.G.E.N 1.0 720p.
- `data/big/system.def` là biến thể 720p có nhiều ô chọn nhân vật hơn.
- `data/fight.def` khai báo lifebar WinMUGEN 240p.
- Gói mẫu M.U.G.E.N 1.0 720p cũng có định nghĩa lifebar. Hãy tra tệp được mục `[Files]` trong `system.def` tham chiếu.

Có thể cập nhật motif M.U.G.E.N bằng cách sao chép mục và tham số mới từ tệp `.def` mặc định của Ikemen GO vào tệp screenpack hoặc lifebar của bạn. Sau đó chỉnh giá trị theo thiết kế. Các tệp mẫu đánh dấu tham số riêng bằng chú thích `Ikemen feature`.

Xem các trang về [lifebar](Lifebar-features.md) và [screenpack](Screenpack-features.md). Mức độ tài liệu hóa khác nhau theo tham số. Bạn cũng có thể tra tên mặc định trong tệp cấu hình mẫu của engine.

Thư mục `data/work` trong gói nội dung mẫu chứa hình và âm thanh để nhập vào screenpack hoặc lifebar bằng [Fighter Factory](http://fighterfactory.virtualltek.com/). Tệp `import.ffe` có thể dùng để tự động hóa bước nhập.

## <a name="installing_updating">Nâng cấp phiên bản engine</a>

Nếu đã tách nội dung tùy chỉnh theo hướng dẫn trên, hãy chuyển thư mục motif và các thư mục `chars/`, `sound/` và `stages/` sang bản mới. Sau đó kiểm tra lại khóa `Motif` trong cấu hình.

## <a name="installing_android">Cài nội dung bổ sung trên Android</a>

Dùng chế độ chuyển tệp nếu thiết bị hỗ trợ, hoặc dùng ADB để chép nội dung vào `/sdcard/Android/data/org.ikemen_engine.ikemen_go/files/` và các thư mục con tương ứng. Bản nightly dùng các thư mục như `data/`, `chars/` và `stages/` tại đây. Android gọi vùng lưu trữ này là `/sdcard/` kể cả khi thiết bị không có thẻ SD.

Ví dụ chép `options.lua` bằng ADB:
```bash
adb push /path/to/external/script/options.lua /sdcard/Android/data/org.ikemen_engine.ikemen_go/files/external/script/options.lua
```

# <a name="linux_compatibility">Tương thích với các bản phân phối Linux</a>

Danh sách dưới đây là kết quả thử nghiệm mà tài liệu gốc ghi nhận ngày 26/03/2024. Xem [hướng dẫn biên dịch](../../../BUILDING.md) để biết yêu cầu của checkout hiện tại.

- Ubuntu/Debian, SUSE, Manjaro và Fedora được hỗ trợ.
- Arch/Artix, Puppy và Kali cần cài hoặc cập nhật glibc, Mesa và OpenAL.
- Tiny Core không được hỗ trợ.
- Batocera được [hỗ trợ](https://wiki.batocera.org/systems:ikemen).
- Solus chưa xác định.
- Alpine cần biên dịch với musl.

Cảm ơn Cylia Margatroid và Gacel đã thử nghiệm.
