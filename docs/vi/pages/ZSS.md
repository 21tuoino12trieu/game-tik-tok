> Bản dịch tham chiếu. [Xem bản tiếng Anh](../../pages/ZSS.md).

<a name="about-zss"></a>
# Giới thiệu ZSS

ZSS (Zantei State Script) là định dạng mô tả trạng thái của Ikemen GO có thể dùng thay CNS. Hai định dạng có cấu trúc cơ bản giống nhau, nhưng cú pháp khác đáng kể.

Bạn có thể viết lại gần như toàn bộ phần mô tả CNS bằng ZSS và dùng thêm biến cục bộ hoặc hàm. ZSS phù hợp nếu bạn:

- Thấy cú pháp CNS lặp lại nhiều.
- Muốn rút gọn hoặc tái sử dụng mã.
- Muốn gom logic phức tạp vào một chỗ để dùng lại.
- Đã quen với lập trình.

Dùng `common1.cns.zss` làm mẫu. So sánh tệp này với `common1.cns` gốc để xem cách hai định dạng mô tả cùng hành vi.

Nếu bạn đang sử dụng Notepad++, hãy xem xét cài đặt [ZSS điểm nhấn tổng hợp](https://github.com/ikemen-engine/zss_npp).

Hướng dẫn dưới đây dành cho người đã biết CNS của M.U.G.E.N.

<a name="loading-zss"></a>
# Nạp ZSS

Khai báo tệp ZSS trong mục `[Files]` của tệp DEF nhân vật. Nhân vật có thể dùng cả CNS và ZSS, miễn là mã ở các tệp riêng.

Dùng phần mở rộng `.zss` cho tệp ZSS.

**Ví dụ:**
```ini
st1 = kfm.zss
```

Nếu tệp được tham chiếu không tồn tại, engine cũng có thể nạp tệp có cùng tên với phần `.zss` nối thêm ở cuối.

**Ví dụ: Tên tệp**
```ini
common1.cns.zss
```

**Ví dụ: Mô tả trong tệp DEF. (dưới [Tệp])**
```ini
stcommon = common1.cns
```

<a name="how-to-write-zss"></a>
# Cách viết ZSS

## StateDefs

Tương tự CNS, ZSS gồm nhiều `StateDef`. Viết các tham số của mỗi `StateDef` bên trong cặp ngoặc vuông.

**Ví dụ: CNS**
```ini
[Statedef 0]
type = S
physics = S
sprpriority = 0
```

**Ví dụ: ZSS**
```ini
[StateDef 0; type: S; physics: S; sprPriority: 0;]
```

Để xác định giá trị, hãy viết `:` thay vì `=`.
Các tham số phân tách được thực hiện bằng cách sử dụng `;`.

Ví dụ trên cũng có thể được viết như thế này (không gian trắng không quan trọng):
```c#
[StateDef 0;
  type: S;
  physics: S;
  sprPriority: 0;]
```

Viết mã xử lý trạng thái bên dưới mục StateDef.

<a name="state-controllers"></a>
## Kiểm tra viên nhà nước

**Cú pháp:**
`State controller name {parameter name: value}`

Các bộ điều khiển nhà nước trong ZSS được viết theo định dạng tương tự như CNS, nhưng các kích hoạt không phải là một phần của định nghĩa SCTRL.

**Ví dụ: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
```

**Ví dụ: ZSS**
```c#
posAdd{x: 10}
```

Khi viết nhiều tham số, sử dụng `;` để tách chúng ra, giống như trong Statedefs.

**Ví dụ: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
y = -10
```

**Ví dụ: ZSS**
```c#
posAdd{x: 10; y: -10}
```

**Ví dụ: Với không gian trắng**
```c#
posAdd{
    x: 10;
    y: -10;
}
```

Trên các bộ điều khiển trạng thái không có tham số, để lại các dây đeo bên trong trống.

**Ví dụ:**
```
turn{}
```

<a name="if-statement"></a>
## Nếu tuyên bố

Trong các ví dụ cho đến nay, không có gì được viết trong khu vực xung quanh, vì vậy Statedef được thực hiện mỗi khung (như viết "1" như trigger của bất kỳ SCTRL nào trong CNS).

ZSS sử dụng các tuyên bố của `if` thay vì kích hoạt CNS.
Việc sử dụng gần giống như các câu "nếu" trong một ngôn ngữ lập trình điển hình.

**Cú pháp:**
`"if" conditional statement {code to be executed}`

**Ví dụ: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = time = 0
x = 10
```

**Ví dụ: ZSS**
```go
if time = 0 {
    posAdd{x: 10}
}
```

`if` sử dụng cùng một tuyên bố điều kiện như CNS kích hoạt.
Nếu mã được thêm vào sau câu lệnh điều kiện, và được bao gồm trong `{}`. Mã bên trong nó chỉ được thực hiện khi điều kiện `if` được đáp ứng.

Khi bạn muốn đặt nhiều hơn một điều kiện, bạn có thể viết nó như thế này:

**Ví dụ: CNS**
```ini
[State Sample]
type = PosAdd
triggerall = time = 0
trigger1 = stateType = S
trigger2 = stateType = C
trigger3 = stateType = L
x = 10
```
**Ví dụ: ZSS**
```go
if time = 0 {
    if stateType = S || stateType = C || stateType = L {
        posAdd{x: 10}
    }
}
```

Bạn có thể viết ifs bên trong nếu khác để viết các điều kiện phức tạp hơn.
Một tuyên bố `if` kiểm tra điều kiện của nó và thực hiện nó là phần `{` hoặc là phần `else` tương ứng.
Khi bạn viết nested ifs, bạn cũng có thể kết hợp cả `if` và `else` trong cùng một dòng (được gọi là câu `else if` trong ngôn ngữ lập trình).

**Ví dụ: CNS**
```ini
[State Sample]
type = PosAdd
triggerall = time = 0
trigger1 = stateType = S
y = -50

[State Sample]
type = VelAdd
triggerall = time = 0
trigger1 = stateType = A
y = 0.1

[State Sample]
type = PosSet
triggerall = time = 0
trigger1 = stateType != S
trigger1 = stateType != A
y = -20
```

**Ví dụ: ZSS**
```go
if time = 0 {
    if stateType = S {
        posAdd{y: -50}
    } else if stateType = A {
        velAdd{y: 0.1}
    } else {
        posSet{y: -20}
    }
}
```

<a name="switch-statement"></a>
## Thông báo chuyển đổi

Như một sự thay thế cho if/else, `switch` tuyên bố có thể được sử dụng để tạo ra mã tươi hơn, dễ hiểu hơn. các trường hợp được xác định bên trong tuyên bố, nơi nhiều trường hợp trigger có thể khối mã tương tự (làm cách tách chúng bằng cách sử dụng `;`), và một khối mặc định có thể được xác định nếu tất cả các trường hợp khác thất bại với trigger.

**Ví dụ: Nếu tuyên bố**
```go
if stateNo = 0 {
     playSnd{value: 2,1}
} else if stateNo = 10 || stateNo = 20 {
     playSnd{value: 2,2}
} else {
     playSnd{value: 2,0}
}
```

**Ví dụ: lệnh chuyển đổi**
```go
switch stateNo {
    case 0:
        playSnd{value: 2,1}
    case 10; 20:
        playSnd{value: 2,2}
    default:
        playSnd{value: 2,0}
}
```

<a name="ignorehitpause-and-persistent"></a>
## Tránh bỏ HITPAUSE và kiên trì

Sử dụng `ignoreHitPause` để phớt lờ những đợt dừng.
Sử dụng `persistent` để xác định khoảng thời gian giữa các khung thực hiện.
Mã mà nên bị ảnh hưởng bởi IgnoreHitPause và Persistent cần phải được bao gồm trong {} (cũng ảnh hưởng đến các khối tổ).
Chúng có thể được sử dụng riêng lẻ, hoặc như là một phần của tuyên bố `if` (được gõ trước `if`).
Không giống như IgnoreHitPause từ CNS, nó không phải là một tham số SCTRL riêng biệt (ngoại trừ Explod, cho phép đặt tham số này tùy tiện).

**Ví dụ: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
ignorehitpause = 1
```
**Ví dụ: ZSS**
```go
ignoreHitPause {
    posAdd{x: 10}
}
```
**Ví dụ: CNS**
```ini
[State Sample]
type = PosAdd
trigger1 = 1
x = 10
persistent = 5
```
**Ví dụ: ZSS**
```go
persistent(5) {
    posAdd{x: 10}
}
```

Cả hai IgnoreHitPause và Persistent có thể được chỉ định cùng một lúc. Nếu bạn chỉ định nhiều hơn một, hãy đưa câu `if` vào cuối.

Ví dụ: CNS
```ini
[State Sample]
type = PosAdd
trigger1 = Time = 0
x = 10
ignorehitpause = 1
persistent = 5
```
Ví dụ: ZSS
```go
ignoreHitPause persistent(5) if time = 0 {
    posAdd{x: 10}
}
```

<a name="about-variables"></a>
## Về các biến

Trong ZSS, các hoạt động biến đơn giản như VarSet/MapSet đã lỗi thời.
Thay vào đó, điều khiển các biến bằng cách sử dụng `:=`.
Nó giống như một biểu hiện nhiệm vụ có thể được viết với CNS trigger.

Ví dụ: CNS
```ini
[State Sample]
type = VarSet
trigger1 = 1
Var(59) = 1
```
Ví dụ: ZSS
```go
var(59) := 1;
```
Ví dụ: CNS
```ini
[State Sample]
type = MapAdd
trigger1 = 1
Map(collection) = 1
```
Ví dụ: ZSS
```go
map(collection) := map(collection) + 1;
```
Thêm `;` vào cuối mỗi biểu hiện bài tập.

Nếu bạn muốn gán một biến cho một nhân vật khác, chỉ định chuyển hướng đến character/helper như thường lệ.

Ví dụ: CNS
```ini
[State Sample]
type = ParentVarSet
trigger1 = 1
Var(59) = 1
```
Ví dụ: ZSS
```go
parent,var(59) := 1;
```

<a name="comments"></a>
## Comments
Trong ZSS, sử dụng `#` để bình luận các dòng mã thay vì `;`.

<a name="local-variables"></a>
## Các biến địa phương

Một biến chỉ có thể được sử dụng trong một trạng thái xác định và không ảnh hưởng đến các trạng thái khác.
Tối đa 256 có thể được thiết lập. Được sử dụng chủ yếu để chuyển các biến dùng một lần trong trạng thái hoặc để chuyển các hàm theo số.

<a name="local-variable-declaration"></a>
### Diễn biến địa phương

**Cú pháp:**
`let name = value;`
Nhìn thấy `;` ở cuối.

Nhiều biến có thể được tuyên bố trong cùng một dòng:
`let a, b, c = 1, 2, 3;`

**Kiểu:**
Các biến địa phương được tự động gõ. Chúng trở thành một số nguyên, nổi hoặc chuỗi (nightly build only) theo nhiệm vụ cuối cùng của họ.

**Ví dụ:**

```js
let randomValue100 = Random%100;
```

Nếu bạn muốn thay đổi giá trị này sau đó, hãy viết nó theo chính xác cùng một cách.
Hãy nhớ rằng tất cả các mô tả để đặt các giá trị vào các biến địa phương đều trong định dạng này.

<a name="referencing-local-variables"></a>
### Đề xuất các biến địa phương

Sử dụng: `$name`
Để tham khảo biến được tuyên bố trong ví dụ trên.

```go
$randomValue100
```

<a name="loop-statements"></a>
## Các báo cáo vòng lặp

<a name="for"></a>
### For

`For` lặp lại mã bên trong một phạm vi nghiêm ngặt. Bộ tiêu đề tuyên bố chấp nhận ba biểu hiện, nơi `exp1` và `exp2` là phạm vi của vòng lặp, trong số nguyên, và `exp3` là một biểu thức tăng trưởng tùy chọn có thể tích cực hoặc âm (một giá trị tăng trưởng âm sẽ thực hiện vòng lặp từ một số lớn hơn đến một số thấp hơn).

**Ví dụ 1:**
```go
for 0; 10 {
    map(collection) := map(collection) + 1;
}
```

Ngoài ra, một biến điều khiển có thể được tuyên bố trong biểu thức đầu tiên của tiêu đề. Giá trị từ biến địa phương này sẽ tồn tại sau khi vòng lặp kết thúc.

**Ví dụ 2:**
```go
for i = 20; 10; -1 {
    map(collection) := map(collection) + $i%4;
}
```

<a name="while"></a>
### While

`While` sẽ lặp lại một block trạng thái vô hạn cho đến khi biểu hiện tiêu đề trở lại sai.

**Ví dụ:**
```go
while var(20) < 40 {
    var(20) := var(20) + 1;
}
```

### Break/Continue

Các câu Break/continue hữu ích để kiểm soát dòng chảy của các khối vòng. Chúng được dự kiến là bên trong một khối vòng và phải kết thúc với một `;`. Thay đổi trạng thái bên trong vòng cũng sẽ phá vỡ chúng.

**Ví dụ:**
```go
let i = 0;
while $i < 10 {
    if $i = 8 {
        break;
    }
    let i = $i + 1;
    if $i > 5 {
        continue;
    }
    map(collector) := map(collector) + 1;
}
```

Vì lý do an toàn và hiệu suất, vòng sẽ tự động bị phá vỡ sau 2500 lần lặp lại.

<a name="functions"></a>
## Hàm

Một chức năng là một nhóm các quy trình cho phép bạn gọi và thực hiện công việc mà bạn đã viết trước đó ở một vị trí riêng biệt.

Thay vì viết một quá trình để được sử dụng nhiều lần, bạn có thể trừu tượng quá trình dưới dạng một hàm và chỉ viết tuyên bố gọi trong chính Statedef.

Trong CNS, các chức năng được thực hiện phức tạp hơn, mã trở nên phức tạp hơn ZSS, điều này có thể được giải quyết ở một mức độ nào đó bằng cách sử dụng các hàm.

<a name="function-definition"></a>
### Định nghĩa chức năng

Sử dụng: ``[Function FunctionName()]``

**Ví dụ:** Function that plays voice during KO.

```c#
[Function PlayKOSound()]
playSnd{value: 11,0}
```

Bạn cũng có thể viết lập luận và trả lại các giá trị nếu bạn cần chúng.

`[Function FunctionName(argumentName) return valueName]`

<a name="calling-a-function"></a>
### Gọi một hàm

Viết theo định dạng:
`call FunctionName();`
Chỉ có các chức năng được viết trên trạng thái gọi có thể được gọi, vì vậy hãy chú ý đến thứ tự của các cuộc gọi.

Ví dụ: Gọi chức năng PlayKOSound() được viết ở trên:
`call PlayKOSound ();`
Bạn cũng có thể bao gồm các lập luận bằng cách sử dụng:
`call FunctionName(argumentName);`
Xem dưới đây để biết chi tiết.

<a name="function-arguments"></a>
### Các lập luận hàm
Một hàm có thể nhận lập luận và xử lý nó. Điều này có thể được sử dụng để viết các quy trình khác nhau trong đầu vào.
Các lập luận được liệt kê trong vòng luồng, và được tách bằng dấu ngoặc.
Để gọi lập luận bên trong hàm, sử dụng `$`.

**Ví dụ:** Play a sound in the volume specified in the argument.
```csharp
[Function PlayKOSound(VoiceVolume)]
playSnd{
    value: 11,0;
    volumescale: $VoiceVolume;
}
```
* Nguyên lý nhận được được xử lý như một biến địa phương bởi hàm.
Để gọi nó chúng ta sử dụng:
`call PlayKOSound(200);` hay `call PlayKOSound(50);`

Có thể sử dụng nhiều lập luận.
**Ví dụ:** The function above but with the capacity of also setting the frequency.
```csharp
[Function PlayKOSound(VoiceVolume, Frequency)]
PlaySnd{
    value: 11,0;
    volumeScale: $VoiceVolume;
    freqMul: $Frequency;
}
```
Và để gọi nó chúng ta sử dụng:
`call PlayKOSound(200, 0.5);`

<a name="function-return-value"></a>
### Giá trị trả lại hàm
Các hàm có thể trả lại các giá trị cho người gọi. Giá trị có thể được xác định bằng cách viết nó sau định nghĩa chức năng.

Ví dụ về một hàm với lập luận trả lại:
```js
[Function IsHelperID() ret]

let ret = 0;

if isHelper(1) {
    let ret = 1;
} else if isHelper(2) {
    let ret = 2;
} else if isHelper(3) {
    let ret = 3;
} else if isHelper(4) {
    let ret = 4;
} else if isHelper(5) {
    let ret = 5;
}
```
Trong trường hợp này giá trị trả lại được chỉ định là `ret` trong `[Function IsHelperID () ret]`
Ví dụ, bạn có thể lấy lại giá trị như thế này:
```js
let helperIdValue = call IsHelperID();
```
