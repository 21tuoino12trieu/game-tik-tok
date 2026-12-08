# Tài liệu Ikemen GO bằng tiếng Việt

Các trang dưới đây giải thích những tính năng Ikemen GO bổ sung hoặc thay đổi so với M.U.G.E.N. Để tra cứu các tính năng kế thừa nguyên vẹn, xem [tài liệu hợp nhất Ikemen GO và M.U.G.E.N](https://potsmugen.github.io/ikemen-merged-docs/).

Đây là bản dịch song song của [tài liệu tiếng Anh](../README.md) tại commit `d14e2e1d`. Một số trang tham chiếu dài được dịch tự động và mới qua kiểm tra cấu trúc. Khi cần xác nhận hành vi hoặc tham số, hãy đối chiếu trang tiếng Anh tương ứng. Các mục có nhãn `(nightly build only)` chỉ có trong bản nightly.

## Bắt đầu

| Trang | Nội dung |
|---|---|
| [Biên dịch, cài đặt và phân phối](pages/Building,-Installing-and-Distributing.md) | Tải bản dựng, biên dịch từ mã nguồn, cài nội dung M.U.G.E.N và phân phối game |
| [Nâng cấp lên 1.0](pages/Updating-to-1.0.md) | Các thay đổi ảnh hưởng đến nội dung viết cho 0.99 |
| [Nâng cấp lên 1.1](pages/Updating-to-1.1.md) | Các thay đổi ảnh hưởng đến nội dung viết cho 1.0 |
| [Thông tin khác](pages/Miscellaneous-info.md) | Tệp dùng chung, chế độ chơi, state toàn cục, điều khiển và netplay |

## Nhân vật và logic trạng thái

| Trang | Nội dung |
|---|---|
| [State controller mới](pages/State-controllers-(new).md) | Các lệnh điều khiển trạng thái được Ikemen GO bổ sung |
| [State controller đã thay đổi](pages/State-controllers-(changed).md) | Các tham số mới hoặc thay đổi của state controller kế thừa từ M.U.G.E.N |
| [Trigger mới](pages/Triggers-(new).md) | Các trigger và cú pháp chuyển đối tượng truy vấn được bổ sung |
| [Trigger đã thay đổi](pages/Triggers-(changed).md) | Các trigger và cú pháp chuyển đối tượng truy vấn có hành vi mới hoặc thay đổi |
| [Tính năng nhân vật](pages/Character-features.md) | Các tính năng mới của `.def`, `.cns`, `.air` và `.cmd` |
| [ZSS](pages/ZSS.md) | Zantei State Script, cú pháp khác để viết trạng thái |

## Sân đấu, giao diện và nội dung khác

| Trang | Nội dung |
|---|---|
| [Tính năng sân đấu](pages/Stage-features.md) | Tham số mới trong tệp `.def` của sân, bao gồm camera và phối cảnh |
| [Tính năng lớp nền](pages/Background-features.md) | Các phần tử nền mới và bộ điều khiển `BGCtrl` |
| [Tính năng mô hình 3D](pages/3D-Model-features.md) | Mô hình glTF cho sân đấu và screenpack |
| [Tính năng screenpack](pages/Screenpack-features.md) | Các tính năng mới của giao diện qua `system.def` |
| [Tính năng thanh máu](pages/Lifebar-features.md) | Các tính năng mới của giao diện trong trận qua `fight.def` |
| [Tính năng storyboard](pages/Storyboard-features.md) | Các tính năng của cảnh trình chiếu |
| [Lua](pages/Lua.md) | Kịch bản Lua, tuyến Arcade, mô-đun bên ngoài và hàm của engine |

## Đóng góp vào tài liệu

Xem [hướng dẫn chỉnh sửa](EDITING.md) để biết định dạng trang và các kiểm tra chạy trên pull request. Bản tiếng Anh trong `docs/pages/` được xuất bản lên [Wiki](https://github.com/ikemen-engine/Ikemen-GO/wiki).
