> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/Miscellaneous-info.md).

<a name="character-processing-order"></a>
# <a name="character_processing_order">Thứ tự xử lý nhân vật</a>

Engine xác định thứ tự xử lý nhân vật theo MoveType và ID.

1. Người chơi trong MoveType A
2. Các trợ lý trong MoveType A
3. Người chơi trong MoveType I
4. Người chơi trong MoveType H
5. Các trợ lý trong MoveType I
6. Các trợ lý trong MoveType H

Nếu hai nhân vật nằm trong cùng một cấp độ, chúng sẽ được xử lý theo ID của họ, với các nhân vật có ID thấp hơn được xử lý trước.

Ví dụ, nếu cả P1 và P2 đều ở trạng thái chờ, engine xử lý P1 trước. Nếu P2 đang tấn công và P1 đang chờ, engine xử lý P2 trước.

Trật tự này phục vụ để giảm thiểu sự khác biệt về cơ học giữa các nhân vật chiến đấu ở phía bên trái hoặc bên phải của màn hình.

# <a name="challenger">Challenger match</a>

Trong Arcade hoặc Team Arcade, một người chơi khác có thể gián đoạn chạy hiện tại bằng cách nhấn Start trên một bộ điều khiển khác. Điều này kích hoạt trận đấu thách thức, nơi người chơi Arcade ban đầu ở bên P1 và người chơi gián đoạn gia nhập với P2.

Sau khi trận đấu thách thức kết thúc, người chiến thắng kiểm soát cuộc chạy Arcade. Họ được gửi trở lại thông qua dòng lựa chọn thích hợp (Character Select cho Arcade, hoặc Team/Character Select cho Team Arcade), và sau đó cuộc chạy tiếp tục từ điểm chính xác nơi nó bị gián đoạn.

Tất cả tiến bộ Arcade được bảo tồn, bao gồm số trận đấu, điểm số, danh sách và đối thủ sắp tới.

<a name="command-line-arguments"></a>
# <a name="cmd"> Tham số dòng lệnh </a>

Ikemen GO chấp nhận các tham số dòng lệnh tùy chọn cho chế độ Quick-VS.

Các định dạng là (các tham số tùy chọn được bao gồm trong các cặp vuông):

```ini
  ./Ikemen_GO [player1 player2 [-s stage]]
```

Ví dụ, để bắt đầu nhanh so với giữa các cầu thủ có tên *kfm* và *suave*, bạn có thể gõ:

```ini
  ./Ikemen_GO kfm suave
```

Để chơi cùng hai nhân vật trong một sân đấu có tên là *temple*, type:

```ini
  ./Ikemen_GO kfm suave -s temple
```

Bạn có thể xác định chính xác .def file paths cho cả người chơi và giai đoạn:

```ini
  ./Ikemen_GO kfm/newkfm.def suave -s stages/temple.def
```

Dưới đây là danh sách tất cả các tùy chọn dòng lệnh được hỗ trợ:

Quick VS Options:
* `-p<n> <playername>`: Load player n, ví dụ. -p3 kfm (nếu các player bị mất tích được tải theo thứ tự tăng)
* `-p<n>.ai <level>`: Đặt người chơi n's AI để *\<level\>*, ví dụ. - p1.ai 8
* `-p<n>.color <col>` / `-p<n>.pal <col>`: Đặt bảng của người chơi n thành *\<col\>*
* `-p<n>.power <power>`: Đặt quyền lực của người chơi n lên *\<power\>*
* `-p<n>.life <life>`: Đặt cuộc sống của người chơi n để *\<life\>*
* `-p<n>.lifeMax <lifeMax>`: Set player's max life to *\<lifeMax\>*
* `-p<n>.dizzyPoints <dizzyPoints>`: Set player n's [điểm chóng mặt](Miscellaneous-info.md#dizzy) *\<dizzyPoints\>*
* `-p<n>.guardPoints <guardPoints>`: Set player n's [điểm bảo vệ](Miscellaneous-info.md#guardbreak) *\<guardPoints\>*
* `-p<n>.input <pn>`: Đặt các điều khiển của player n để sử dụng cài đặt đầu vào của *\<pn\>*
* `-tmode1 <tmode>`: Set p1 team mode để *\<tmode\>*
* `-tmode2 <tmode>`: Đặt chế độ nhóm p2 lên *\<tmode\>*
* `-time <num>`: Thời gian vòng (-1 để vô hiệu hóa)
* `-rounds <num>`: chơi cho *\<num\>* vòng, và sau đó bỏ cuộc
* `-s <stagename>`: "Bọn <stagename\>" - stages/stage0.def
* `-loadmotif`: Quick-VS bắt đầu mà không bỏ qua chủ đề, chars và tải sân đấu
* `-ip`: có thể được sử dụng để thiết lập kết nối netplay cho Quick-VS. đặt địa chỉ IP cho đồng nghiệp, để lại lập luận trống cho chủ

General/Debug Options:
* `-h` / `-?`: Các màn hình giúp màn hình liệt kê một số tham số này
* `-log <logfile>`: Các hồ sơ phù hợp với dữ liệu<logfile\>*
* `-r <path>` / `-rubric <path>`: Loading engine *\<path\>*. ví dụ. -r động cơdir hoặc -r motifdir/system.def
* `-fight <path>`: Loads chiến đấu màn hình *\<path\>Đúng là.. data/fight.def
* `-storyboard <path>`: Loading storyboard *\<path\>Ví dụ: - Storyboard chars/kfm/intro.def
* `-config <path>`: Load *\<path\>* config file. ví dụ -config save/config2.json
* `-stats <path>`: Load *\<path\>* tệp thống kê. ví dụ. -Statistics save/stats2.json
* `-debug`: Bắt đầu trận đấu với chế độ debug đã được bật
* `-nojoy`: Thiết lập các thiết bị di động
* `-nomusic`: Thiết lập âm nhạc
* `-nosound`: Thiết lập tất cả các hiệu ứng âm thanh và âm nhạc
* `-togglelifebars`: Thiết lập hiển thị thanh Life và Power
* `-maxpowermode`: Khả năng tự động lấp đầy các thanh Power
* `-ailevel <level>`: Thay đổi cài đặt khó khăn trò chơi thành *\<level\>* (1-8)
* `-speed <speed>`: Thay đổi cài đặt tốc độ trò chơi thành *\<speed\>* (10%-200%)
* `-stresstest <frameskip>`: Thử nghiệm ổn định (AI phù hợp với tốc độ tăng lên bằng *\<frameskip\>*)
* `-speedtest`: Kiểm tra tốc độ (tốc độ phù hợp x100)
* `-windowed`: Thiết lập màn hình đầy đủ
* `-tcpport`: Overrides host TCP số cổng (nightly build only)
* `-udpport`: Overrides rollback UDP số cổng (nightly build only)

<a name="common-files-air-cmd-const-fx-states-shaders"></a>
# <a name="common">Các tập tin chung (air, cmd, const, fx, states, shaders)</a>

Các tập tin phổ biến có thể được định nghĩa trong các mảng riêng * save/config.ini *. Priority tìm kiếm đường dẫn tập tin: thư mục def character, thư mục screenpack, thư mục lifebar, thư mục ikemen chính, thư mục dữ liệu.

## <a name="common_air">Air</a>

Hình ảnh hoạt hình phổ biến sử dụng các tinh thần địa phương của nhân vật AIR dữ liệu.

## <a name="common_cmd">Cmd</a>

Chỉ huy chung, được gắn vào dữ liệu CMD của nhân vật.

## <a name="common_const">Const</a>

Các liên tục chung. được gắn vào dữ liệu CNS của nhân vật. có thể bị bỏ qua trong nhóm của nhân vật.

## <a name="common_fx">FX</a>

Thông thường FX là các gói đồ họa and/or hiệu ứng âm thanh được xác định trong tệp .def có thể được gọi trong trận đấu bằng cách sử dụng một tiền tố cụ thể trước hoạt hình và số âm thanh, giống như "F" cho lifebarChúng có thể được sử dụng ở mọi nơi lifebarFightFx có thể được sử dụng. mẫu tập tin CommonFx .def:

```ini
[Info]
prefix = MK
fx.scale = 1
localcoord = 320, 240

[Files]
sff = mk.sff
air = mk.air
snd = mk.snd
```

> [!NOTE]
> Các chữ cái "F" và "S" hiện đang được lưu trữ và không nên được sử dụng cho tiền đề của bạn.

## <a name="common_states">States</a>

Những trạng thái chung này giống như `common1.cns`, ngoại trừ chúng sẽ được tải bất kể tập tin `DEF` của nhân vật.

```ini
States = data/functions.zss, data/action.zss, data/system.zss
States1 = data/mystates.zss
```

## <a name="common_shaders">Shaders</a> (nightly build only)

Các shader phổ biến có thể được tải từ các tệp chứa định nghĩa shader. Các shader được tải bởi mỗi ký tự và có thể bị bỏ qua bởi các shader riêng của mỗi người.
Dữ liệu mẫu:

```ini
[Shaders]
burn = data\burn.frag
freeze = data\freeze.frag
```

# <a name="cornerpush">Corner Push</a>

Engine đẩy góc của Ikemen hơi khác với Mugen. Thay vì chỉ được kiểm tra vào thời điểm một cú đánh kết nối, tốc độ bù đắp bây giờ được lưu lại và sẽ chỉ được áp dụng khi mục tiêu đạt đến góc. Điều này có nghĩa là đánh một đối thủ cách xa một chút từ góc vẫn có thể gây ra cú đẩy góc trên người chơi, không giống như Mugen.

Ngoài ra, nếu nhân vật có IkemenVersion, sự chi phối đẩy góc sẽ phụ thuộc vào những gì mục tiêu đang làm (đứng, ngập chân, v.v.) như một cú đánh thường xuyên, thay vì sử dụng một giá trị cố định, tùy tiện.

<a name="dizzy-mechanics"></a>
# <a name="dizzy">Dizzy cơ khí</a>

Ikemen GO cung cấp giải pháp phổ biến cho các cơ chế Dizzy, thường được tìm thấy trong các trò chơi thương mại.

Khi tính năng này được bật trong các tùy chọn, nhân vật sẽ mất Điểm Dizzy bằng cách nhận thiệt hại.

Tính năng Dizzy có thể được điều chỉnh thông qua tệp `data/dizzy.zss`. Các trạng thái cá nhân được liệt kê ở đó có thể bị bỏ qua bằng cách thêm chúng vào mã của nhân vật, và các trạng thái tiêu cực có thể bị vô hiệu hóa trên cơ sở mỗi nhân vật, bằng cách đặt `Default.Enable.Dizzy` lên 0 trong tệp CNS của nhân vật dưới phần [[Constants]](Character-features.md#cns_constants).

Giá trị thiệt hại của điểm Dizzy chính xác có thể được gán trực tiếp trong HitDef, thông qua tùy chọn [điểm chóng mặt](State-controllers-(changed).md#changed_hitdef_dizzypoints) nếu bỏ qua, nó mặc định là *hit_damage* (từ parameter HitDef `damage`) nhân bằng giá trị của `Default.LifeToDizzyPointsMul` / `Super.LifeToDizzyPointsMul` được chỉ định trong `data/common.const`.

Điểm chóng mặt sẽ bắt đầu phục hồi, nếu nhân vật quản lý để tránh áp lực (bắt và nhận thiệt hại) trong một thời gian.

Số lượng Điểm Dizzy để bắt đầu có thể được thiết lập qua [điểm chóng mặt](Character-features.md#cns_data_dizzypoints) parameter trong phần cns [Data] của ký tự. Nếu bỏ qua, nó mặc định là parameter *Life*

Điểm Dizzy có thể được hình dung tùy chọn bằng máy tính, thông qua lifebar (Lifebar-features.md #new_stunbar)

Số quốc gia được dự trữ bởi Ikemen GO Dizzy thực hiện, như được định nghĩa trong [common.const](Miscellaneous-info.md#common_const):
```ini
; dizzy.zss states
StateDizzy = 6565300
StateDizzyFallDown_standCrouch = 6565301
StateDizzyFallDown_air = 6565302
StateDizzyLyingDown = 6565303
StateDizzyBirdsHelper = 6565310
```

# <a name="modes">Game Modes</a>

Theo mặc định, Ikemen GO hỗ trợ các chế độ chơi sau:

* **Arcade Mode** (`arcade`) Chiến đấu với một loạt các đối thủ CPU.
* Đội Arcade (`teamarcade`) Trận đấu với CPU đối thủ trong các trận đấu của đội.
* Nhóm hợp tác (`teamcoop`) Tham gia với các cầu thủ khác chống lại CPU.
* **Versus Mode** (`versus`) Chiến đấu với một người chơi thứ hai.
* Đội Vận Đội (`teamversus`) Chiến đấu với một cầu thủ thứ hai trong các trận đấu của đội.
* **Versus Cooperative** (`versuscoop`) Tham gia với những người chơi khác chống lại một đội ngũ người chơi khác.
* **Đáp ứng nhanh**`freebattle`) Trận đấu nhanh với CPU.
* **Chế độ câu chuyện** (`storymode`) Chơi qua story arcs. (Để chế độ này xuất hiện trong menu chính, ít nhất 1 arc cần được gán trong nhóm [StoryMode] trong select.def)
* **Online Versus** (`netplayversus`) Online versus chống lại người chơi kết nối.
* **Online Cooperative** (`netplayteamcoop`) Online arcade cooperative với người chơi kết nối.
* **Online Survival** (`netplaysurvivalcoop`) Online survival co-op với người chơi kết nối.
* **Chế độ đào tạo** (`training`) Thực hành tự do chống lại một đối thủ giả.
* ** Tiếng tấn công thời gian**`timeattack`) Tẩy ra chế độ nhanh nhất có thể.
* (`survival`) Thì sống sót với những đối thủ CPU vô tận cho đến khi bạn thua.
* ** Cooperative Survival** (`survivalcoop`) Tham gia với những người chơi khác chống lại những đối thủ CPU vô tận.
* ** Bonus Games** (`bonusgames`) Chơi các thử thách tiền thưởng có sẵn. (Để chế độ này xuất hiện trong menu chính ít nhất 1 ký tự cần tham số `bonus = 1` được thiết lập trong select.def)
* Watch Mode (`watch`) Watch CPU tự chiến đấu.
* **Randomtest** (`randomtest`) Xem các trận đấu ngẫu nhiên vô tận.
* (`replay`) Xem một trận đấu được lưu lại.
* ** Các tùy chọn** (`options`) Điều chỉnh cài đặt trò chơi.

Các chế độ nào có thể chọn trong trò chơi và cách chúng được tổ chức là [điều chỉnh](Screenpack-features.md#menus) qua screenpack.

<a name="global-states"></a>
# <a name="states">Global nói rằng</a>

Trong MUGEN, mỗi nhân vật có quyền truy cập vào ba trạng thái đặc biệt, toàn cầu, được số -1, -2, và -3.

Các trạng thái -1 thường chứa các bộ điều khiển trạng thái xác định các quy tắc chuyển đổi trạng thái dựa trên thông tin nhập của người dùng (lệnh lệnh) hoặc hướng dẫn CPU (AI).
Nhà nước -2 chứa các bộ điều khiển nhà nước khác cần phải kiểm tra mỗi lần.
State-3 chứa các bộ điều khiển trạng thái nên được kiểm tra mỗi lần đánh trừ khi người chơi tạm thời sử dụng dữ liệu trạng thái của người chơi khác (ví dụ, khi người chơi bị ném).

Một khi được tuyên bố trong một tập tin, các trạng thái này không thể được gán lại trong tập tin khác.

Nếu nhân vật là một "hỗ trợ", i.e. được tạo ra bởi bộ điều khiển trạng thái `Helper`, nó sẽ không có quyền truy cập vào trạng thái -2 và -3. Hỗ trợ cũng sẽ không truy cập vào trạng thái -1 trừ khi nó có tham số `keyctrl` được bật.

Ikemen GO hoạt động tương tự, nhưng cho phép tính linh hoạt hơn. Mỗi trạng thái tiêu cực có thể có nhiều tuyên bố `Statedef` trên nhiều tệp, gắn mỗi tệp trên các tệp hiện có. Điều này cho phép, ví dụ, sử dụng tệp `common1.cns` cho mã toàn cầu ảnh hưởng đến tất cả các ký tự tham khảo nó.

Ikemen GO cũng cho phép người trợ giúp truy cập các trạng thái -2 và -3 thông qua [keyctrl](State-controllers-(changed).md#changed_helper_keyctrl) tham số.

Đặc biệt, Ikemen GO cũng cung cấp 2 trạng thái toàn cầu mới:
* StateDef -4: trạng thái này hoạt động giống như trạng thái -2, ngoại trừ điều đó không bị dừng bởi Pause/SuperPause và có thể được sử dụng bởi các trợ lý mà không có bất kỳ hạn chế nào (ngay cả khi keyctrl được đặt lên 0).
* StateDef +1: trạng thái này hoạt động giống như trạng thái -4, ngoại trừ nó được xử lý sau trạng thái hiện tại của nhân vật. Điều này cho phép một số kiểm tra không thể trong các trạng thái tiêu cực.

Ikemen GO xử lý các trạng thái theo thứ tự sau: `-4`, `-3`, `-2`, `-1`, `normal states`, `+1`

**Quý vị quốc gia thực thi nhanh chóng**
♬ Nhà nước tạm dừng ♬ Nhà nước hải quan hỗ trợ ♬
--- | :---: | :---:| :---:
-4 | ✔️ | ✔️ | ✔️
-3 | ❌ | ❌ | ❌
-2 | ❌ | ✔️ | ❌
-1 | ❌ | ❌ | ❌
+1 | ✔️ | ✔️ | ✔️

<a name="guard-break-mechanics"></a>
# <a name="guardbreak">Guard Break cơ học</a>

Ikemen GO cung cấp giải pháp phổ biến cho cơ học Guard Break, thường được tìm thấy trong các trò chơi thương mại.

Khi tính năng này được bật trong các tùy chọn, nhân vật sẽ mất điểm bảo vệ bằng cách chặn các cuộc tấn công. Một khi không còn điểm bảo vệ, nhân vật sẽ vào trạng thái Break Guard (thời gian ngập ngừng ngắn trong đó chúng dễ bị tổn thương).

chức năng Guard Break có thể được điều chỉnh thông qua tệp `data/guardbreak.zss`. Các trạng thái cá nhân được liệt kê ở đó có thể bị bỏ qua bằng cách thêm chúng vào mã của nhân vật, và các trạng thái tiêu cực có thể bị vô hiệu hóa trên cơ sở mỗi nhân vật, bằng cách đặt `Default.Enable.GuardBreak` lên 0 trong tệp CNS của nhân vật dưới phần [[Constants]](Character-features.md#cns_constants).

Giá trị thiệt hại chính xác Guard Points có thể được gán trực tiếp trong HitDef, thông qua tùy chọn [các điểm bảo vệ](State-controllers-(changed).md#changed_hitdef_guardpoints) nếu bỏ qua, nó mặc định là *hit_damage* (từ parameter HitDef `damage`) nhân bằng giá trị của `Default.LifeToGuardPointsMul` / `Super.LifeToGuardPointsMul` được chỉ định trong `data/common.const`.

Các điểm bảo vệ sẽ bắt đầu phục hồi, nếu nhân vật quản lý để tránh áp lực (đanh chặn và nhận thiệt hại) trong một thời gian.

Số lượng điểm bảo vệ để bắt đầu có thể được thiết lập qua [các điểm bảo vệ](Character-features.md#cns_data_guardpoints) parameter trong phần cns [Data] của ký tự. Nếu bỏ qua, nó mặc định là parameter *Life*

Các điểm bảo vệ có thể được hiển thị tùy chọn bằng máy đo, thông qua lifebar [GuardBar]features.md#new_guardbarCác mục tiêu này được xem như là:

Các số nhà nước được dự trữ bởi Ikemen GO Guard Break thực hiện, như được định nghĩa trong [common.const](Miscellaneous-info.md#common_const):
```ini
; guardbreak.zss states
StateGuardBreakHit = 6565400
StateGuardBreakRecover = 6565401
```

# <a name="inputoptions">Input Options</a>

Tệp `config.ini` cho phép đặt một số tùy chọn nhập thêm.

## <a name="inputoptions_buttonassist">Button Assist</a>

Bộ phân tích đầu vào của Mugen có thể không ổn định khi nói đến sự chậm trễ đầu vào. Tuy nhiên, sự chậm trễ này có thể làm cho việc nhấn hai nút đồng thời dễ dàng hơn trong một trò chơi chiến đấu arcade cổ điển.
Bởi vì nhiều người chơi đã quen với sự nhẹ nhàng thêm này, Ikemen GO cung cấp tùy chọn để trì hoãn nhấn nút bằng một khung để làm cho việc nhấn nút đồng thời dễ dàng hơn như trong Mugen.

```ini
ButtonAssist = 1
```

## <a name="inputoptions_socdresolution">SOCD Resolution</a>

Thiết lập này cho phép xác định cách bạn muốn SOCD (các hướng chính trái ngược đồng thời) được giải quyết bởi engine.

>0 = Không có độ phân giải
>Cho phép nhấn cả hai hướng cùng một lúc.
>
>1 = ưu tiên đầu vào cuối cùng
>Chỉ có hướng cuối cùng được ghi nhận.
>
>2 = ưu tiên tuyệt đối
>F ưu tiên hơn B. U ưu tiên hơn D.
>
>3 = Cấp ưu tiên hướng đầu tiên
>Chỉ có hướng đầu tiên được đăng ký.
>
>4 = Phán cả hai hướng
>Không có gì xảy ra, hành vi của Ikemen đến phiên bản 0.99.

Trong netplay và replay, thiết lập của chủ nhà được sử dụng.

```ini
SOCDResolution = 4
```

<a name="guarding-and-frame-advantage"></a>
# <a name="guarding_frameadvantage">Guarding và khung lợi thế</a>

Trong Mugen, các nhân vật sẽ kiểm tra xem họ có nên bắt đầu bảo vệ trước khi xử lý trạng thái của mình hay không. Điều này làm cho rằng một nhân vật không thể bảo vệ trong cùng khung cảnh nơi họ trở lại trạng thái vô hiệu, và sai lầm khiến họ có thể bảo vệ trong khung cảnh đầu tiên của một cuộc tấn công.

Trong Ikemen GO, các trạng thái của một nhân vật sẽ được xử lý trước khi kiểm tra xem nhân vật có nên bắt đầu bảo vệ hay không. Điều này cho phép một nhân vật bảo vệ trong cùng khung hình khi họ trở lại trạng thái lười biếng.

Do sự thay đổi này và để duy trì khả năng tương thích ngược, các ký tự Mugen (không có phiên bản ikemen) gây ra +1 "hittime" trong mỗi Hitdef.

> [!NOTE]
> Vì những lý do này, các kịch bản dữ liệu khung được phát triển cho Mugen có thể bị tắt 1 khung khi được sử dụng trong Ikemen GO.

# <a name="gamepads">Gamepads (GameControllerDb.txt) </a>

IKEMEN GO sử dụng hệ thống GameController của SDL cho các gamepad. SDL biến các đầu vào phần cứng thô của thiết bị của bạn thành một bố cục bộ điều khiển tiêu chuẩn hóa (A/B/X/Y, Back/Start, L1 / R1, vv) bằng cách sử dụng cơ sở dữ liệu lập bản đồ.

Điều đó có nghĩa là có hai lớp riêng biệt mà bạn có thể thay đổi:

1) **Bindings IKEMEN GO** (các hành động Light Kick / Menu / etc. được ràng buộc)
2) **SDL controller mapping** (những gì nút vật lý của bạn được coi là: A vs B vs X vs Y, trục nào là "đậy trái", vv)

---

<a name="in-game-bindings"></a>
## Kết nối trong game

Sử dụng điều này khi bộ điều khiển hoạt động và các nút * cơ bản đúng*, nhưng bạn muốn hành động khác nhau.

* Đi đến ** Các tùy chọn → Cài đặt đầu vào → Joystick Config**
* Kết nối hành động của IKEMEN GO với các nút SDL tiêu chuẩn.

Điều này **không** sửa chữa một bộ điều khiển mà các nút vật lý đang được giải thích là các nút SDL sai.

---

<a name="sdl-raw-remapping-fix-wrong-buttons--controller-not-detected"></a>
## <a name="gamepads_fix">SDL raw remapping (chửa chữa các nút sai / bộ điều khiển không phát hiện) </a>

Sử dụng điều này khi:

* IKEMEN GO cho thấy **Controller không được phát hiện**, hoặc
* Máy điều khiển được phát hiện nhưng ** phím mặt / kích hoạt / d-pad / trục là sai** (swaped, không phù hợp, đảo ngược, vv)

Các bản đồ SDL là stored/overridden ở đây:

* `external/gamecontrollerdb.txt`

<a name="steps"></a>
### Steps

1) **Kết nối bộ điều khiển**
   * Kết nối nó vào và đảm bảo OS thấy nó (xem giải quyết các vấn đề nếu cần thiết).

2) **Tạo một đường lập bản đồ SDL**
   * Sử dụng công cụ gamepad SDL:
     https://generalarcade.com/gamepadtool/
   * Thực hiện theo các chỉ dẫn và sao chép chuỗi bản đồ đơn dòng** kết quả.

3) **Add/replace bản đồ trong IKEMEN GO**
   * Mở: `external/gamecontrollerdb.txt`
   * Đèn bản đồ vào một dòng mới.
   * Nếu một dòng đã tồn tại cho cùng một thiết bị, ** loại bỏ cái cũ** (những bản sao có thể gây ra kết quả nhầm lẫn).
   * Cứu.

4) **khởi động lại IKEMEN GO**
   * Bắt cửa hoàn toàn và mở lại.

5) **Các hành động tái buộc (không tùy chọn)**
   * Trở lại ** Các tùy chọn → cài đặt đầu vào → Joystick Config** để liên kết các hành động trò chơi.

<a name="submit-your-mapping-upstream"></a>
### <a name="gamepads_submit"> gửi bản đồ của bạn lên dòng </a>

Nếu bản đồ của bạn được chấp nhận vào cơ sở dữ liệu cộng đồng của SDL, Ikemen GO xây dựng trong tương lai (mà luôn gửi bản đồ SDL mới nhất) sẽ nhận ra bộ điều khiển của bạn mà không cần chỉnh sửa thủ công.

Đưa ra đây:
https://github.com/mdqinc/SDL_GameControllerDB

Bao gồm:
* đường lập bản đồ từ công cụ
* tên adapter/controller (ví dụ: `"SANWA SUPPLY JY-PSUAD2 + DUALSHOCK 2"`)
* nền tảng (Windows)

---

## <a name="gamepads_troubleshooting">Troubleshooting</a>

<a name="1-steam-input--non-game-controller-layouts-wrong-buttons-taunts-on-a-double-inputs-in-menus"></a>
### 1) Steam Input / "Non-Game Controller Layouts" (phím sai, trêu chọc A, nhập kép trong menu)

Steam có thể áp dụng ** Layouts Controller Desktop / Non-Game** cho bộ điều khiển của bạn ngay cả khi IKEMEN GO không được khởi chạy thông qua Steam.
* hành động sai lầm từ các nút khuôn mặt trong trò chơi (e.g. "A" đôi khi kích hoạt Taunt)
* extra/double nhập vào menu (mapping nhảy đến mục tiếp theo và ghi lại)
* thường là hành vi của UI

**Xây dựng**
1. Open **Steam → Settings → Controller**
2. Tìm ** Layouts Controller Non-Game**
3. Mở ** Layout Desktop** (và bất kỳ bố cục nào khác ngoài trò chơi bạn sử dụng)
4. Được thiết lập để ** Disabled / empty bindings** (hoặc vô hiệu hóa Steam Input cho bố cục đó)
5. khởi động lại IKEMEN GO

---

<a name="2-menu-scrolling-repeats-too-fast--jittery-analog"></a>
### 2) Menu cuộn lặp lại quá nhanh / nhức nhức analog

Các cài đặt `config.ini` điều khiển đầu vào thanh và menu lặp lại:

```ini
[Input]
; Analog stick sensitivity
ControllerStickSensitivity = 0.5
; Initial delay (in frames) before repeating starts
UiRepeatDelay              = 30
; Repeat interval (in frames) after the delay
UiRepeatRate               = 4
```

* Tăng `ControllerStickSensitivity` nếu một cái gậy nghỉ ngơi di chuyển trình chiếu.
* Tăng `UiRepeatDelay` hoặc `UiRepeatRate` nếu menu bỏ qua các mục.

---

<a name="3-sdl-gamepad-tool-doesnt-detect-the-controller"></a>
### 3) SDL Gamepad Tool không phát hiện bộ điều khiển

1. Đảm bảo Windows nhìn thấy nó:

   * **Win+R → `joy.cpl`** (Đường điều khiển trò chơi)
2. Hãy thử một cổng USB khác (tích USB 2.0) và tránh các nút không có nguồn.


<a name="juggle-system"></a>
# <a name="jugglesystem">Juggle hệ thống </a>

Hệ thống hành vi ngẫu nhiên được sử dụng bởi các nhân vật cư xử hơi khác với Mugen nếu nhân vật có `ikemenversion`. Nó thường sẽ cư xử theo cách dự đoán hơn.

* Điểm đánh bạc sẽ được đánh giá ngay cả khi kẻ thù chưa là mục tiêu của người chơi

* Các điểm đánh bại sẽ không được đánh giá nếu kẻ thù không rơi xuống

Ngoài ra, khi một `StateDef` là không `movetype = A`, của nó `juggle` parameter sẽ mặc định là 0 thay vì thừa kế giá trị của trạng thái trước đó `ikemenversion`.

# <a name="movelists">Movelists</a>

Ikemen GOmenu pause cho phép xem các lệnh nhập của nhân vật trong game DEF file, trong phần *[Files]* , sử dụng [người chuyển động](Character-features.md#def_files_movelist) tham số.

Việc thực hiện tương tự như [command.dat](http://www.progettosnaps.net/command/) định dạng từ MAME (những khái niệm tương tự, chỉ với sự sắp xếp và màu sắc tổng hợp bổ sung, và các quy ước đặt tên glyph trực quan hơn).

Dưới đây là một ví dụ về tuyên bố chuyển động:
```
<#f0f000>:Throws:</>
Seoi Nage				[_B/_F]_+[^MP/^HP]
Tsukami Nage				[_B/_F]_+[^MK/^HK]

<#f0f000>:Air Throw:</>
Izuna Otoshi				_AIR[_B/_F]_+[^MP/^HP]

<#f0f000>:Command Moves:</>
Hiji Otoshi				_AIR_D_+^MP
Kubi Kudaki				_F_+^MP
Kamaitachi				_DF_+^HK
Sankaku Tobi				_AIRcorner_F

<#f0f000>:Special Moves:</>
Forward Leap				_D_DF_F_+^P
_!Bushin Izuna Otoshi			_)^P
_!Izuna No Hiji Otoshi			_(^P
Houzantou				_D_DB_B_+^P
```
Với screenpack mặc định và tài nguyên nghệ thuật được phân phối với engine, tự động chuyển đổi để trông như thế này trong trò chơi:

![người chuyển động](https://user-images.githubusercontent.com/8928195/97225259-b8724680-17d2-11eb-833d-0111c3bdce42.png)

Một tệp `movelist.dat` là một tệp văn bản bình thường trong đó văn bản có thể được trộn với tham chiếu hình ảnh (được gọi là * glyphs *). Các chữ glyph được tuyên bố (tạm dịch là `_` và `^`, tiếp theo là chữ cái lớn hoặc biểu tượng) được trao đổi với các hình ảnh phù hợp quy mô để phù hợp với chiều cao phông chữ. Bao gồm một phần văn bản giữa `<#hex_rgba></>` (nơi `hex_rgba` là màu sắc RGBA hex kiểu HTML, chẳng hạn như `#ffffffff`) thay đổi màu văn bản. Sự sắp xếp văn bản có thể được điều chỉnh trong mỗi dòng thông qua phím TAB (không = sắp xếp bên trái, 1 TAB = tập trung văn bản, 2 hoặc nhiều hơn = sắp xếp phải).

Hãy xem *chars/kfm_zss/movelist.dat* cho một ví dụ khác về tuyên bố danh sách di động.

Glyph sprites trong một SFF tệp dự kiến sẽ có các sự bù đắp: x = 0, y = độ cao sprite SFF hồ sơ và tuyên bố thông qua một screenpack DEF tệp dưới `[Glyphs]` phần, sử dụng định dạng sau:
`glyphTextRef = spriteGroup, spriteIndex`

Dưới đây là một ví dụ tuyên bố hai glyph mới, `^3P` và `_QCF`:
```ini
[Glyphs]
^3P = 64, 0
_QCF = 109, 0
```

Xem phần `[Menu]` trong tệp DEF screenpack được phân phối với engine (* `data/system.def` *) cho một danh sách các tham số có thể được sử dụng để điều chỉnh phông chữ, quy mô, vị trí v.v.

Dưới đây là danh sách tất cả các glyph bao gồm với Ikemen GO theo mặc định:
<table class="tftable" border="1">
<tr><th>Image</th><th>Glyph</th><th>Spirit</th><th>Comment</th></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/54630c0b-eebd-4885-9582-441d67d773b1"</td><td>^A</td><td>1, 0</td><td>A</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/4c67699c-aac1-4cad-951b-7ba2bfb434d5"</td><td>^B</td><td>2, 0</td><td>B</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/a40e94f4-5f1f-4134-abab-a584a31adb16"</td><td>^C</td><td>3, 0</td><td>C</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/f0a47a88-8509-4700-b967-2a7f2c2e6d7f"</td><td>^D</td><td>4, 0</td><td>D</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/ad55f8aa-84f9-4cd6-887a-60d45a7705de"</td><td>^W</td><td>23, 0</td><td>W</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/22e62425-6d54-4298-8809-77245d6745a9"</td><td>^X</td><td>24, 0</td><td>X</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/16a00d79-9b8e-48b3-adbc-d04ac5616b86"</td><td>^Y</td><td>25, 0</td><td>Y</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/89e39518-0846-4ccc-a79b-a113b0426d4f"</td><td>^Z</td><td>26, 0</td><td>Z</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/6591a10c-e1d5-48ac-a01e-20d0b35c2fab"</td><td>_+</td><td>39, 0</td><td>+ (bấm cùng lúc với nút trước)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/7040f963-0f07-47c8-b842-9c6710c1c5ee"</td><td>_.</td><td>40, 0</td><td>...</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/5de709af-612f-4c98-b911-034ee36a990c"</td><td>_DB</td><td>41, 0</td><td>Down-Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/63a828bb-377a-4d6d-8921-23d91643c0ad"</td><td>_D</td><td>42, 0</td><td>Down</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/a529ea1f-bd31-4a88-9fba-fc26a586675e"</td><td>_DF</td><td>43, 0</td><td>Down-Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/6f35a611-e4be-4ab3-a0c9-071d4569778d"</td><td>_B</td><td>44, 0</td><td>Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/278162ef-27f0-4d40-8ba6-313c7d8d03ba"</td><td>_F</td><td>46, 0</td><td>Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/6b309023-bb70-4dbf-90d5-a2e5e3f1d1e8"</td><td>_UB</td><td>47, 0</td><td>Up-Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/02914ff2-d994-4ae1-a0f7-642353e2777c"</td><td>_U</td><td>48, 0</td><td>Up</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/35d6ea4e-3097-48c7-973b-f42e1f95fe93"</td><td>_UF</td><td>49, 0</td><td>Up-Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/64f688cb-8f2c-435a-9291-076595919d50"</td><td>^S</td><td>51, 0</td><td>Start</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/d1761afa-5306-4c6d-b414-dd52290d2c40"</td><td>^M</td><td>52, 0</td><td>Menu (Select/Back)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/14925b42-f92a-4ce0-80d6-ac2f9e87c712"</td><td>^P</td><td>53, 0</td><td>Bất kỳ Punch (X / Y / Z)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/22b8b35d-f14f-4af5-89c8-9d2b6ae25d93"</td><td>^K</td><td>54, 0</td><td>Bất kỳ cú đá (A / B / C)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/8b1d0f36-bb0d-4052-b503-6f163f8cc512"</td><td>LP</td><td>57, 0</td><td>Light Punch (X)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/306748d1-dfe9-449c-83e8-ff41c36f2eee"</td><td>MP</td><td>58, 0</td><td>Medium Punch (Y)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/4678cb76-9833-472e-9f51-f64bb92ba105"</td><td>^HP</td><td>59, 0</td><td>Heavy Punch (Z)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/3fcfb38d-df55-4206-9569-3f488d5977e1"</td><td>LK</td><td>60, 0</td><td>Light Kick (A)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/fdd6c1bc-1c52-42f5-ac68-eabaa769df4a"</td><td>MK</td><td>61, 0</td><td>Medium Kick (B)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/9109f87c-16ee-424b-b739-9ecff4bf3889"</td><td>HK</td><td>62, 0</td><td>Chip nặng (C)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/60865d21-da29-46fb-b3b0-fc2429fb3a76"</td><td>^3K</td><td>63, 0</td><td>3 Kick (A+B+C)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/ab7c13b3-7be8-4cb0-96d2-78d523c07da8"</td><td>^3P</td><td>64, 0</td><td>3 Punch (X+Y+Z)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/a10eb7e0-3ca2-4b89-a1aa-ef331c7612f0"</td><td>^2K</td><td>65, 0</td><td>2 Kick (A+B / B+C / A+C)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/01588f79-e38d-42e6-b232-ac8d3d2587ea"</td><td>^2P</td><td>66, 0</td><td>2 Punch (X+Y / Y+Z / X+Z)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/fda715a0-3e71-4bc6-881c-9355a04f728f"</td><td>_-</td><td>90, 0</td><td>Arrow (thấp vào nút ngay lập tức - sử dụng trong combos)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/4b331dd6-6651-492c-a38d-c7e86a07d47c"</td><td>_!</td><td>91, 0</td><td>Continue Arrow (tiếp tục với động thái này)</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/30ca22d7-c112-4aac-8ff4-d6e49401b69c"</td><td>DB</td><td>92, 0</td><td>Hold-Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/329d2f38-ff8d-43a7-83d1-0e95f9806440"</td><td>~D</td><td>93, 0</td><td>nằm xuống</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/da0eb676-e8b2-49e7-9467-75370b421b1c"</td><td>~DF</td><td>94, 0</td><td>giữ Down-Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/d49bcdb9-a78a-4c1c-bf2b-221f20a05d5b"</td><td>~B</td><td>95, 0</td><td>Hold trở lại</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/38608cdc-645b-418d-900b-2c01f2c7e907"</td><td>~F</td><td>96, 0</td><td>hold Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/84a674d4-deb2-455c-944d-c9b9b1f41c3f"</td><td>~UB</td><td>97, 0</td><td>HoldUp-Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/43a95447-4ece-46e5-9191-81c7d8b829b9"</td><td>~U</td><td>98, 0</td><td>đứng yên</td></tr>
 <tr> <td><img src="https://github.com/user-attachments/assets/29ae8d6a-fea4-49fb-8b4f-944a9f55d3cb"</td><td>~UF</td><td>99, 0</td><td>Hold Up-Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/59987cee-79df-460e-b6a4-8df11f8543b3"</td><td>_HCB</td><td>100, 0</td><td>1/2 Circle trở lại</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/eaf915b9-4c35-45bd-a13a-3263cfc96c7b"</td><td>_HUF</td><td>101, 0</td><td>1/2 vòng tròn phía trước</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/9e9efe40-5a31-4497-8897-72868464d51a"</td><td>_HCF</td><td>102, 0</td><td>1/2 Circle Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/516aca12-f546-4cee-b11d-05fa71ba913a"</td><td>_HUB</td><td>103, 0</td><td>1/2 Circle Back Up</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/876e55e4-c875-4279-8bcd-48a928cd1bab"</td><td>_QFD</td><td>104, 0</td><td>1/4 vòng tròn phía trước xuống</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/affd673c-3be9-4b69-a33f-47e02900ebe5"</td><td>_QDB / _QCB</td><td>105, 0</td><td>1/4 vòng tròn xuống </td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/b8ebe51a-14f7-4e88-bb07-726b3c66574b"</td><td>_QBU</td><td>106, 0</td><td>1/4 Circle Back Up</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/b4312ce5-f5ff-442d-bc6d-00ce91924a97"</td><td>_QUF</td><td>107, 0</td><td>1/4 Circle lên phía trước</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/ed6ac292-bf7d-4329-9b6b-f1efc84fc4b1"</td><td>_QBD</td><td>108, 0</td><td>1/4 Circle trở lại </td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/97b2f217-7884-46b7-98a3-dd917191a005"</td><td>_QDF / _QCF</td><td>109, 0</td><td>1/4 Circle xuống phía trước</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/da341a5f-ba9c-4431-8727-4efa6f15def5"</td><td>_QFU</td><td>110, 0</td><td>1/4 vòng tròn phía trước</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/98328f39-7399-4900-9ea1-fd9107d7cf40"</td><td>_QUB</td><td>111, 0</td><td>1/4 Circle Up Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/cee4eb11-e3f6-42ff-bc29-e958a57a39e0"</td><td>_FDF</td><td>112, 0</td><td>Full Clock Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/a8a54ba7-7552-44e0-8e73-e704372d3985"</td><td>_FUB</td><td>113, 0</td><td>Full Clock Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/7450056b-ffb8-43d7-b581-ea9135e24946"</td><td>_FUF</td><td>114, 0</td><td>Full Count Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/a58cf017-681a-46db-93a8-5439b854e306"</td><td>_FDB</td><td>115, 0</td><td>Full Count Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/f1c779cd-4599-4d2e-97c7-5b7f8eb655be"</td><td>_XFF</td><td>116, 0</td><td>2x Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/15853fd4-7f01-45af-a355-5a473a51e3d8"</td><td>_XBB</td><td>117, 0</td><td>2x trở lại</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/4a834212-b126-43b9-8be4-496bb579ab3f"</td><td>_DSF</td><td>118, 0</td><td>Dragon Screw Forward</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/3b73d8be-d633-412c-93a3-bd007ae6d96a"</td><td>_DSB</td><td>119, 0</td><td>Dragon Screw Back</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/afb8e4b0-a623-4888-8ad3-df5a7be7aac9"</td><td>_AIR</td><td>121, 0</td><td>AIR</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/253a51be-6f2b-4e56-ad8c-591c4d37e5e4"</td><td>_TAP</td><td>122, 0</td><td>TAP</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/e2fbf221-acc0-4265-b075-c44ae21db440"</td><td>_MAX</td><td>123, 0</td><td>MAX</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/412d6bb7-6b81-4c93-a1d5-38ca50060e33"</td><td>_EX</td><td>124, 0</td><td>EX</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/f3d45ca2-0d4d-43c7-8c9e-d94dd52e392e"</td><td></td><td>127, 0</td><td>Air</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/42b2a153-f780-48af-bfc5-ae91b793ab3a"</td><td>=</td><td>128, 0</td><td>Squatting</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/8e504c6b-7c7d-4c4f-8382-65ceee954153"</td><td></td><td>129, 0</td><td>Close</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/1454574c-0d6b-4f6a-9ddf-e603156aaab0"</td><td>_(</td><td>130, 0</td><td>Away</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/bf8da5e5-f440-4f03-87b4-273ec5d57fd9"</td><td>_`</td><td>135, 0</td><td>Small Dot</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/b5803b1c-835f-4686-bc47-ce425d247b66"</td><td>_CHARGE</td><td>136, 0</td><td>Charge</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/3b61fdb8-1214-4b0b-800a-8f5fdd228fff"</td><td>_HOLD</td><td>137, 0</td><td>Hold</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/7082df59-7028-49ed-a79a-1821e217047b"</td><td>_RELEASE</td><td>138, 0</td><td>Release</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/a7791823-d864-4ac9-8ee4-a7dc7398f39f"</td><td>_MASH</td><td>139, 0</td><td>Mash</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/611dbcbe-4bdf-4f0a-89cb-e835563441af"</td><td>_CLOSE</td><td>140, 0</td><td>Close</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/de753df4-409e-40a7-a587-c70c61672e6e"</td><td>_FAR</td><td>141, 0</td><td>Far</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/1e9b58f8-0f54-4406-9fc0-5a996f9ab2e1"</td><td>_AIROK</td><td>142, 0</td><td>AIR OK</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/ad1d1e90-8dd3-42b4-87c6-0f5e901de78e"</td><td>_THROW</td><td>143, 0</td><td>Throw</td></tr>
 <tr><td><img src="https://github.com/user-attachments/assets/a16e28f4-754f-4ad9-b773-b9bab73938aa"</td><td>_COUNTER</td><td>144, 0</td><td>Counter</td></tr>
</table>

<a name="mugen-compatibility-indicator"></a>
# <a name="mugencompatibilityindicator">Chỉ số tương thích Mugen</a>

Khi một ký tự Mugen được tải, bảng clip sẽ in một thông báo cho thấy chế độ tương thích nào mà nhân vật đang sử dụng (WinMugen, 1.0 hoặc 1.1). Điều này quan trọng bởi vì hành vi của một số bộ điều khiển trạng thái có thể thay đổi theo nó.

# <a name="midi">MIDI playback</a>

Ikemen GO hỗ trợ phát lại các tệp MIDI bằng cách sử dụng tệp soundfont (.sf2). tệp này không được bao gồm trong Ikemen GO mặc định, nhưng có thể được cung cấp bằng cách đặt tệp `soundfont.sf2` vào thư mục `sound`.

<a name="new-buttons"></a>
# <a name="buttons">Bọt mới</a>

Ikemen GO hỗ trợ thêm 2 giao dịch nút: `d` và `w`. Theo mặc định chúng được tuyên bố trong tệp common.cmd và được sử dụng bởi mã thẻ chung (tag.zss) để thay đổi người chơi tag team.

# <a name="netplay">Netplay</a>

<a name="general-information"></a>
## <a name="netplay_general">Thông tin chung</a>

Trong Ikemen GO không có các máy chủ chuyên dụng, một người chơi lưu trữ và người khác kết nối. Ikemen GO có lập trình dựa trên độ trì hoãn và mã mạng rollback, được chọn với tùy chọn `Netcode`. Bởi vì engine chỉ gửi đầu vào, cả hai người chơi đều cần cùng nội dung trò chơi (characters, giai đoạn, screenpack và vv). Các cài đặt ảnh hưởng đến gameplay, chẳng hạn như tốc độ, tuổi thọ và thời gian, được lấy từ người chủ cho phiên, vì vậy họ không cần phải phù hợp.

Người chủ không bao giờ phải nhập bất cứ thứ gì trong cửa sổ IP khi cố gắng netplay; người đồng nghiệp, tuy nhiên, cần nhập IP công cộng của người chủ.

Một giải pháp phổ biến là cho người chủ nhà [cổng phía trước](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide/) 7500 (hoặc bất kỳ cổng nào họ muốn sử dụng, hầu hết mọi người để lại nó ở mặc định của 7500) thông qua cài đặt bộ định tuyến của họ; làm như vậy cho phép người ngang nhập IP công cộng của máy chủ khi kết nối và tất cả nên tốt.

Quá trình này có thể được hợp lý hóa bằng cách sử dụng phần mềm VLAN / LANbridgers / tunneling như Hamachi và Radmin. Cả hai người chơi sẽ cần phải cài đặt cùng một phần mềm và chiếm cùng một room/lobby/whatever, với người đồng nghiệp nhập địa chỉ IP của chủ nhà như được gán bởi phần mềm (nhưng chia sẻ IP công khai của họ).

Nếu tất cả đã được thực hiện đúng và bạn vẫn không thể kết nối, hãy đảm bảo Ikemen GO và VLAN được phép thông qua tường lửa của bạn.

Tuy nhiên, có thể mở nhiều trường hợp và chơi trực tuyến.

## <a name="netplay_hamachi">Hamachi LAN</a>

Bạn có thể thiết lập một [Hamachi LAN](https://www.vpn.net) cho phép người trong mạng Hamachi của bạn kết nối với máy chủ LAN của bạn thông qua kết nối Hamachi.

**Thiết lập**
1. Làm cho bạn bè của bạn tham gia mạng Hamachi của bạn

**Nhà chủ**
1. Đặt các tùy chọn Hamachi và mở mạng LAN.
2. Chia sẻ địa chỉ IPv4 (IP) ảo trong phạm vi 25.x.x.x cho các người chơi khác; điều này có thể được thực hiện qua cửa sổ trò chuyện của Hamachi hoặc phương pháp trò chuyện khác.
3. Bắt đầu với IKEMEN và đi đến Network.
4. Nhấn "Vận đấu chủ nhà" và chờ đối thủ của bạn tham gia.

**Các cầu thủ khác**
1. Bắt đầu với IKEMEN và đi đến Network.
2. Nhấn "Join Game" và "New Address" (nếu đó là lần đầu tiên bạn kết nối với đối thủ này)
3. Nhập tên đối thủ vào IKEMEN.
4. Nhập vào địa chỉ IPv4 (IP) ảo mà bạn đã nhận được từ đối thủ của mình. Bấm Enter. Bây giờ bạn đã hoàn thành thêm đối thủ của mình vào danh sách tên của bạn để kết nối.
5. Trò chơi mạng sẽ bắt đầu sau khi chọn tên của người chơi hiện đang tổ chức một trò chơi.

# <a name="orderselect">Order Select</a>

Ikemen GO mở rộng hệ thống chuyển đổi lệnh màn hình Mugen với một thực hiện tiên tiến hơn lấy cảm hứng từ các trò chơi thương mại, chẳng hạn như King of Fighters và Capcom vs SNK 2.

Để duy trì sự tương thích ngược với các screenpack Mugen, theo mặc định hệ thống mới về mặt trực quan không khác so với màn hình bình thường, với tất cả các nút hành động được đặt để xác nhận trật tự được chọn hiện tại. Để kích hoạt chức năng chọn trật tự đầy đủ, các tham số phù hợp cần được thêm vào tệp screenpack * system.def * của bạn. Hãy tham khảo phần * data/system.base.def * `[VS Screen]` cho danh sách đầy đủ các tham số trật tự có sẵn.

Sau khi tập hợp đội của bạn (tất cả các chế độ nhóm đều hợp lệ), bạn có thể thay đổi thứ tự đội của mình trước khi mỗi trận đấu bắt đầu tải. Việc chuyển đổi thứ tự được thực hiện bằng cách nhấn các nút liên quan đến vị trí của đội cụ thể (ví dụ A, B, X, Y), cho đến khi bạn chọn tất cả các võ sĩ trong đội của bạn (với thành viên cuối cùng của đội được chọn tự động) CPU bên được kiểm soát, lựa chọn thứ tự là ngẫu nhiên.

Bạn có thể nhấn nút skip (Start theo mặc định) bất cứ lúc nào để ngừng thay đổi trật tự. Trong trường hợp đó các khe đội còn lại của bạn sẽ được lấp đầy theo thứ tự các nhân vật đã được chọn ban đầu.

Screenpack có thể được thiết lập để hiển thị phản hồi trực quan bao nhiêu thành viên nhóm vẫn cần được lựa chọn, nhưng vị trí thứ tự chính xác mà các chiến binh chiếm chỉ được tiết lộ khi cả hai bên xác nhận thứ tự của họ (những điều này dẫn đến các hình ảnh chân dung và biểu tượng thay đổi sang biến thể tùy chọn * đã làm*, với hình ảnh chân dung và tên vị trí được điều chỉnh theo thứ tự của các thành viên nhóm được chọn).

Theo mặc định, hệ thống Order Select được kích hoạt theo: [các chế độ chơi](Miscellaneous-info.md#modes): *arcade*, *bossrush*, *freebattle*, *netplayversus*, *survival*, *timeattack*, *versus*. Order Select cũng có thể bị vô hiệu hóa trên cơ sở bên đội - nếu nhóm chỉ bao gồm một nhân vật duy nhất, hoặc nếu nó bị vô hiệu hóa bởi phù hợp [launchFight](Lua.md#arcs_functions_launchfight) lập luận chức năng.

# <a name="rankings">Rankings</a>

Các chế độ trò chơi có mục tiêu nhất định để đạt được dữ liệu nhật ký của những thành tựu của bạn tạo ra bảng điểm cao (tỷ lệ xếp hạng). Tùy thuộc vào mục tiêu chế độ trò chơi, dữ liệu khác nhau được hiển thị trong bảng xếp hạng: tổng [điểm số](Miscellaneous-info.md#score), thời gian để xóa chế độ, số lượng kẻ thù bị đánh bại. Theo mặc định có 10 kết quả được ghi lại trong xếp hạng. Điểm tốt hơn kết quả được ghi nhớ tồi tệ nhất cho phép người chơi nhập tên mình trong màn hình xếp hạng và kết quả được ghi vào `save/stats.json` playthrough hỗ trợ với debug key không được ghi lại để sử dụng trong tương lai.

Cách xếp hạng trông như thế nào có thể được điều chỉnh thông qua `[Hiscore Info]` screenpack phần (xem mặc định system.def phân phối với engine cho một ví dụ làm việc).

Các bảng xếp hạng được hiển thị trong các tình huống sau:
- trong các chế độ có thể được "tẩy sạch" khi không còn các trận đấu (hoặc do mất và không còn tín dụng, hoặc hoàn thành chế độ toàn bộ), sau màn hình kết quả
- như là một phần của vòng lặp chế độ thu hút
- bằng cách nhấn nút bắt đầu khi bất kỳ chế độ nào tạo ra bảng xếp hạng được hiển thị ở menu chính (cần ít nhất 1 dữ liệu hecore đã đăng nhập, khóa có thể được thay đổi hoặc vô hiệu hóa thông qua tham số `menu.hiscore.key` dưới screenpack *[Title Info]*)

<a name="red-life-mechanics"></a>
# <a name="redlife">Red Life cơ học</a>

Ikemen GO cung cấp giải pháp phổ biến cho cơ học Red Life, thường được tìm thấy trong các trò chơi thương mại với chế độ Tag.

Khi tính năng này được bật trong các tùy chọn, các nhân vật sử dụng một thanh Red Life ngoài thanh Life thông thường của họ.

Red Life đo lường một nhân vật có thể phục hồi bao nhiêu cuộc sống trong những điều kiện đúng đắn. Nguyên tắc hoạt động của nó là các nhân vật bắt đầu mỗi vòng với thanh Red Life thứ cấp của họ được đặt vào cùng một giá trị như tối đa cuộc sống của họ. Bất cứ khi nào một nhân vật bị hư hại, một phần trăm của nó được trừ khỏi cuộc sống đỏ của họ. Khi nhân vật đang nghỉ ngơi, cuộc sống của họ phục hồi chậm cho đến khi nó giống như cuộc sống đỏ của họ. Thực hiện tái tạo cuộc sống có thể được điều chỉnh thông qua tệp `data/tag.zss`.

Giá trị Red Life chính xác có thể được gán trực tiếp trong HitDef, thông qua tùy chọn [redlife](State-controllers-(changed).md#changed_hitdef_redlife) parameter. Nếu bỏ qua, nó mặc định là hit_damage (từ parameter thiệt hại HitDef) nhân bằng giá trị của `Default.LifeToRedLifeMul` (đối với các cuộc tấn công bình thường và đặc biệt) hoặc `Super.LifeToRedLifeMul` (đối với các cuộc tấn công siêu cường) được chỉ định trong `data/common.const`. *TargetLifeAdd* mặc định cũng ảnh hưởng đến Red Life và được nhân bằng liên tục này.

Các bộ điều khiển trạng thái chuyên dụng có thể được sử dụng để kiểm soát bằng tay giá trị sống đỏ: [Mục tiêuRedLifeAdd](State-controllers-(new).md#new_targetredlifeadd), [RedLifeAdd](State-controllers-(new).md#new_redlifeadd), [RedLifeSet](State-controllers-(new).md#new_redlifeset).

Red Life có thể được hiển thị tùy chọn dưới phần [LifeBar], qua [pX.red](Lifebar-features.md#existing_lifebar_redlife) element. Vì sự phục hồi cuộc sống chỉ xảy ra (bằng mặc định) khi nhân vật được đánh dấu ra, việc hình dung Red Life chỉ có ý nghĩa cho phần Tag LifeBar (Lifebar-features.md#new_taglifebar) và biến thể của nó.

<a name="save-files"></a>
# <a name="save">Save file</a>

Thiết lập, thống kê trò chơi, tái phát và nhật ký lỗi được lưu trữ trong thư mục `save`.

<a name="score-system"></a>
# <a name="score">Hệ thống điểm</a>

Ikemen GO có hỗ trợ trong engine cho điểm số đủ linh hoạt để cho phép tạo ra cả hệ thống GP kiểu Capcom vs SNK 2 (tỷ lệ float, cùng một chuyển động ảnh hưởng đến cả điểm số của kẻ tấn công và đối thủ) cũng như điểm số kiểu Street Fighter truyền thống. Các giá trị có thể được gán trực tiếp trong sctrl HitDef, điểm số được ghi nhớ giữa các trận đấu, lifebar def file bây giờ có phần [Score], nơi bạn có thể điều chỉnh cách nó sẽ được hiển thị trong trò chơi.

Theo mặc định, engine cũng được phân phối với tệp score.zss, có chứa mã toàn cầu hoạt động cho tất cả các ký tự mà không cần sửa chữa, thực hiện phần thưởng điểm số mặc định (chính quyền điểm số HitDef ngăn chặn phần thưởng điểm số mặc định cho thiệt hại được xử lý).

Hệ thống phần thưởng điểm số mặc định dễ chỉnh sửa (score.zss có mã tự giải thích, nhờ việc sử dụng rộng rãi các kích hoạt chuyên dụng và bản đồ có tên), theo dõi phần thưởng điểm số được biết đến từ các trò chơi chiến đấu cổ điển của Capcom (được thiết kế sau Street Fighter Alpha 3, theo dõi mọi thứ mà trò chơi đã cho phần thưởng điểm số, sử dụng gần như cùng các giá trị), và được liên kết với thiệt hại để cung cấp kết quả tương đương cho tất cả các nhân vật mugen.

# <a name="shaders">Shaders</a>

I.K.E.M.E.N-Go hỗ trợ OpenGL shaders được viết như các tệp .frag và .vert cặp. .frag và .vert phải có tên giống nhau và nhạy cảm với trường hợp trên nền tảng UNIX. OpenGL 2.1 (`#version 120`), OpenGL 3.2 (`#version 150`) và Vulkan 1.3 (SPIR-V) được hỗ trợ; hãy nhớ rằng các shaders được viết cho một nền tảng có thể không hỗ trợ khác trừ khi sự khác biệt được giải thích đúng cách [các shaders bao gồm với engine](https://github.com/ikemen-engine/Ikemen-GO/tree/develop/external/shaders) bao gồm hỗ trợ cho cả OpenGL 2.1, OpenGL 3.2 và Vulkan 1.3 ((SPIR-V biên soạn từ phiên bản GLSL 450) vì vậy chúng tôi khuyên bạn nên nghiên cứu các shader mặc định này để tham khảo khi chuyển đổi hoặc viết các shader của riêng bạn cho engine.

Ikemen GO không hỗ trợ ngay lập tức biên soạn SPIR-V shader từ tệp GLSL. Bạn sẽ phải biên soạn các shader của riêng bạn vào SPIR-V để sử dụng chúng trong Vulkan. cài đặt Vulkan SDK và sử dụng các lệnh sau đây để biên soạn glsl shaders cho SPIR-V.
```glslc -fshader-stage=vert shader.vert.glsl -o shader.vert.spv -std=450```
```glslc -fshader-stage=frag shader.frag.glsl -o shader.frag.spv -std=450```

Để biết thêm thông tin về việc viết OpenGL Shaders, xin vui lòng đọc [tài liệu chính thức về Khronos](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language) cho ngôn ngữ bóng tối OpenGL [Các cụm kỹ thuật ngôn ngữ cốt lõi](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)) có thể đặc biệt thú vị.

Chọn các shader trong menu tùy chọn (hoặc thêm chúng vào config.ini) theo thứ tự bạn muốn chúng được xử lý.

## <a name="shaders_custom">Custom Sprite Shaders</a>

IKEMEN GO cho phép người dùng thay thế các mặc định sprite rendering shader [src/shaders/sprite.frag.glsl](https://github.com/ikemen-engine/Ikemen-GO/blob/develop/src/shaders/sprite.frag.glsl) với các màn hình phân đoạn tùy chỉnh. Điều này cho phép các hiệu ứng trực quan tiên tiến như biến dạng không gian, ánh sáng động và bản đồ bình thường trên mỗi ký tự hoặc mỗi hiệu ứng cơ sở.
[Các nhân vật có thể tải các shader tùy chỉnh của riêng mình thông qua các tệp .def của họ.](Character-features.md#shaders)

Ngoài các biến tiêu chuẩn được cung cấp bởi shader mặc định, các shader tùy chỉnh có quyền truy cập vào một số biến độc đáo:

**iTime nổi:**

Nó cho thấy thời gian bắt đầu của trò chơi. Giá trị tương đương với GameTime / 60.0.

**sTime nổi:**

Quảng cáo hình ảnh từ khi shader được áp dụng. Số tự động dừng lại khi trò chơi bước vào trạng thái tạm dừng hoặc tạm dừng.

**iResolution:**

Độ phân giải render hiện tại của trò chơi.

**aspectRatio nổi:**

Thông thường 1.0. Nếu tỷ lệ hình ảnh được thay đổi (e.g., thông qua menu tạm dừng), giá trị này thay đổi tương ứng.

**sampler2D bgl_RenderedTexture:**

Cung trữ kết cấu được lấy từ bộ đệm sau (màn hình phía sau sprite) vào thời điểm chính xác shader được gọi.

Lưu ý: Công cụ phân tích tệp shader cho chuỗi chính xác "bgl_RenderedTexture". Nếu nó được tìm thấy, quá trình GrabPass được thực hiện. Vì hoạt động này có hiệu suất nặng, hãy lưu ý rằng việc chụp sẽ xảy ra ngay cả khi chuỗi được bình luận trong mã shader của bạn.

**sampler2D tex1, tex2:**

Các kết cấu hoặc hình ảnh hoạt hình tùy chỉnh được truyền từ các bộ điều khiển trạng thái. hữu ích cho bản đồ bình thường, mặt nạ hoặc bản đồ di chuyển.

**vị lôi p0 đến p15:**

Các tham số động lực được truyền từ các bộ điều khiển trạng thái CNS / ZSS bằng cách sử dụng shaderparam.pX = giá trị.

<details>

<summary>Example Template</summary>

Dưới đây là một mẫu cơ bản để tạo ra một shader sprite tùy chỉnh hỗ trợ cả OpenGL và Vulkan.

```
//When converting to SPV, specify version 450
//#version 450 core

#if __VERSION__ >= 450
	// VULKAN PATH
	#define COMPAT_TEXTURE texture
	layout(binding = 1) uniform UniformBufferObject  {
		vec4 x1x2x4x3;
		vec4 tint;
		vec3 add;
		vec3 mult;
		float alpha, gray, hue;
		int mask;
		bool isFlat, isRgba, isTrapez, neg;
		float iTime;
		vec2 iResolution;
		float aspectRatio;
		float sTime;
	};
	layout(push_constant, std430) uniform u {
		vec4 palUV;
		float p0, p1, p2, p3, p4, p5, p6, p7;
		float p8, p9, p10, p11, p12, p13, p14, p15;
	};
	layout(binding = 2) uniform sampler2D tex;
	layout(binding = 3) uniform sampler2D pal;
	// Specifying the name of the bgl_texture to be used for GrabPass processing will execute the process of creating a BackBuffer
	// Do not specify the name of the bgl_texture if you do not use a BackBuffer
	layout(binding = 5) uniform sampler2D tex1;
	layout(binding = 6) uniform sampler2D tex2;
	layout(location = 0) in vec2 texcoord;
	layout(location = 0) out vec4 FragColor;
#else
	// OPENGL / GLES PATH
	#define COMPAT_VARYING in
	#define COMPAT_TEXTURE texture
	#ifdef GL_ES
		precision highp float;
		precision highp int;
	#endif
	out vec4 FragColor;

	uniform sampler2D tex;
	uniform sampler2D pal;
	// Specifying the name of the bgl_texture to be used for GrabPass processing will execute the process of creating a BackBuffer
	// Do not specify the name of the bgl_texture if you do not use a BackBuffer
	uniform sampler2D tex1;
	uniform sampler2D tex2;

	uniform vec4 x1x2x4x3;
	uniform vec4 tint;
	uniform vec3 add, mult;
	uniform float alpha, gray, hue;
	uniform int mask;
	uniform bool isFlat, isRgba, isTrapez, neg;

	uniform float p0, p1, p2, p3, p4, p5, p6, p7;
	uniform float p8, p9, p10, p11, p12, p13, p14, p15;

	uniform float iTime;
	uniform vec2 iResolution;
	uniform float aspectRatio;
	uniform float sTime;

	COMPAT_VARYING vec2 texcoord;
#endif

vec3 rgb2hsv(vec3 c)
{
    vec4 K = vec4(0.0, -1.0 / 3.0, 2.0 / 3.0, -1.0);
    vec4 p = mix(vec4(c.bg, K.wz), vec4(c.gb, K.xy), step(c.b, c.g));
    vec4 q = mix(vec4(p.xyw, c.r), vec4(c.r, p.yzx), step(p.x, c.r));

    float d = q.x - min(q.w, q.y);
    float e = 1.0e-10;
    return vec3(abs(q.z + (q.w - q.y) / (6.0 * d + e)), d / (q.x + e), q.x);
}

vec3 hsv2rgb(vec3 c)
{
    vec4 K = vec4(1.0, 2.0 / 3.0, 1.0 / 3.0, 3.0);
    vec3 p = abs(fract(c.xxx + K.xyz) * 6.0 - K.www);
    return c.z * mix(K.xxx, clamp(p - K.xxx, 0.0, 1.0), c.y);
}

vec3 hue_shift(vec3 color, float dhue) {
	vec3 colorhsv = rgb2hsv(color);
	colorhsv.x = mod(colorhsv.x+dhue, 1.0);
	return hsv2rgb(colorhsv);
}

vec4 GetIkemenPixel(vec2 uv) {
	vec4 c;
	vec3 neg_base = vec3(1.0);
	vec3 final_add = add;
	vec4 final_mul = vec4(mult, alpha);

	// Select flat color or textures
	if (isFlat) {
		c = tint;

		// Treat flat colors like RGBA for math consistency
		neg_base *= c.a;
		final_add *= c.a;
		final_mul.rgb *= alpha;
	} else {
		//vec2 uv = texcoord;
		if (isTrapez) {
			vec2 bounds = mix(x1x2x4x3.zw, x1x2x4x3.xy, uv.y);
			float gap = bounds[1] - bounds[0];
			#ifdef GL_ES
				if (abs(gap) < 0.0001) gap = 0.0001;
			#endif
			uv.x = (gl_FragCoord.x - bounds[0]) / gap;
		}
		c = COMPAT_TEXTURE(tex, uv);

		// Select with or without palette
		if (isRgba) {
			if (mask == -1) c.a = 1.0;
			neg_base *= c.a;
			final_add *= c.a;
			final_mul.rgb *= alpha;
		} else {
			// Palette lookup
			#if __VERSION__ >= 450
				c = COMPAT_TEXTURE(pal, vec2(palUV[0]+palUV[2]*c.r*0.9966, palUV[1]));
			#else
				c = COMPAT_TEXTURE(pal, vec2(c.r*0.9966, 0.5));
			#endif
			if (mask == -1) c.a = 1.0;
		}
	}

	// Apply PalFX
	// Hue
	if (hue != 0.0) {
		c.rgb = hue_shift(c.rgb, hue);
	}
	// Invertall
	if (neg) {
		c.rgb = neg_base - c.rgb;
	}
	// Color
	c.rgb = mix(vec3((c.r + c.g + c.b) / 3.0), c.rgb, 1.0 - gray);
	// Add
	c.rgb += final_add;
	// Mul
	c *= final_mul;

	// Apply tint
	// Sprites only, because flat colors are already tinted
	if (!isFlat) {
		c.rgb = mix(c.rgb, tint.rgb * c.a, tint.a);
	}
	return c;
}
// ----------------------

void main() {
    vec2 uv = texcoord;

    vec4 baseColor = GetIkemenPixel(uv);

    FragColor = baseColor;
}
```

</details>

<a name="tag-team-mode"></a>
# <a name="tag">Tag chế độ nhóm</a>

Tùy chọn chế độ nhóm mới được sử dụng với mã CNS / ZSS thực hiện hệ thống Tag. Máy điều khiển được phân phối với tệp `data/tag.zss`, chứa mã tag toàn cầu hoạt động cho tất cả các ký tự mà không cần sửa chữa. Các trạng thái cá nhân từ tệp này có thể bị bỏ qua bằng cách thêm chúng vào mã của chính ký tự, và các trạng thái tiêu cực có thể bị vô hiệu hóa trên cơ sở mỗi ký tự, bằng cách đặt `Default.Enable.Tag` lên 0 trong tệp CNS của nhân vật dưới phần [[Constants]](Character-features.md#cns_constants).

[TeamMode](Triggers-(changed).md#changed_teammode) trigger nhận ra chế độ nhóm này là `Tag`. Không giống như chế độ Simul, AI của các nhân vật được kiểm soát bởi phía người chơi bị vô hiệu hóa.

Để kích hoạt tùy chọn Tag Mode, thêm dòng sau này vào tệp screenpack DEF, trong [Số thông tin]:
```ini
teammenu.itemname.tag = Tag ;or other name that you want to display in team selection screen
```

Ikemen GO được phân phối với Barebones thực hiện hệ thống thẻ mà theo mặc định cho phép người chơi chuyển đổi chỉ khi nhân vật điểm đang có sự kiểm soát, ở trên mặt đất và không bị đánh. Mã này có thể được sử dụng như một mã cơ sở cho các thực hiện thẻ tùy chỉnh.

Nếu bạn đang sử dụng một hệ thống thẻ khác, định dạng phân bổ tệp zss trong [Các quốc gia chung](Miscellaneous-info.md#common_states) nên được gỡ bỏ từ config.json (hoặc thay thế bằng một tệp CNS / ZSS khác xử lý nhiệm vụ này, nếu hệ thống thẻ bên ngoài được thiết lập theo cách này - tham khảo tệp readme phân phối với hệ thống thẻ tùy chọn của bạn)

Các số nhà nước được dự trữ bởi Ikemen GO Tag thực hiện, như được định nghĩa trong [common.const](Miscellaneous-info.md#common_const):
```ini
; tag.zss states
StateTagEnteringScreen = 6565600
StateTagLeavingScreen = 6565610
StateTagWaitingOutside = 6565611
StateTagJumpingIn = 6565620
StateTagLanding = 6565621
```

# <a name="verbose_debug">Verbose Debug</a>

Hầu hết các lỗi không gây tử vong không được in trên máy điều khiển trong trò chơi sẽ được in vào dòng lệnh CNS, mất nước hoặc mất nước BGM vì lý do này nó được khuyến cáo để kiểm tra nó trong khi debugging nội dung.


<a name="zss-file-format"></a>
# <a name="zss">ZSS định dạng tập tin</a>

ZSS (Zantei State Script), được thêm vào IKEMEN GO, là một định dạng mô tả trạng thái có thể được sử dụng thay vì CNSCơ cấu cơ bản là giống như CNS, nhưng cú pháp là khác nhau đáng kể.

Hầu như tất cả CNS mô tả có thể được thay thế bằng: ZSS, và các biến và chức năng địa phương có thể được sử dụng như các tính năng không có sẵn trong CNS. ZSS có thể hữu ích cho những người:
* Cảm giác rằng định dạng CNS là dư thừa.
* Bạn muốn nén hoặc tái sử dụng mã.
* Tôi không thích mô tả quá trình phức tạp nhiều lần.
* Có kinh nghiệm lập trình.

Để tham khảo, kiểm tra nhân vật `kfm_zss` và các tệp ZSS mặc định được phân phối với công cụ, nằm trong thư mục dữ liệu.

Tài liệu đầy đủ của ZSS có sẵn ở đây: https://github.com/ikemen-engine/Ikemen-GO/wiki/ZSS
