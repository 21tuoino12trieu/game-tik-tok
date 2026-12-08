> [Xem bản tiếng Anh](../../pages/3D-Model-features.md).

<a name="overview"></a>
# Tổng quan
Ikemen GO dùng định dạng [glTF](https://www.khronos.org/Gltf) (`.glb` hoặc `.gltf`) để nạp tài nguyên 3D. Bạn có thể xuất định dạng này từ công cụ dựng hình như [Blender](https://www.blender.org/). Engine hiển thị được mô hình 3D khai báo trong sân đấu và screenpack.

<a name="standard-features"></a>
# Tính năng tiêu chuẩn
Xem [đặc tả glTF™ 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) để biết danh sách đầy đủ các tính năng của định dạng.

* **COLOR_n** — Engine hỗ trợ `COLOR_0`.
* **TEXCOORD_n** — Mọi texture đều dùng bộ tọa độ `TEXCOORD_0`.
* **JOINTS_n,WEIGHTS_n** — Hỗ trợ tối đa hai bộ chỉ số khớp xương và trọng số.
* **Morph Target Animation** — Hỗ trợ tối đa tám thuộc tính biến dạng đang hoạt động trên mỗi primitive.

<a name="supported-gltf-extensions"></a>
# Các phần mở rộng glTF được hỗ trợ

* [KHR_animation_pointer](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_animation_pointer/README.md)
* [KHR_lights_punctual](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_lights_punctual/README.md) (tối đa bốn nguồn sáng)
* [KHR_materials_unlit](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_materials_unlit/README.md)
* [KHR_texture_transform](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_transform/README.md)

<a name="extras--custom-properties"></a>
# Thuộc tính tùy chỉnh trong extras
Trường `extras` trong node glTF cho phép điều chỉnh cách Ikemen GO dựng hình cho từng đối tượng.

## trans
> Kiểu giá trị là chuỗi `"ADD"`, `"SUB"`, `"MUL"` hoặc `"NONE"`.
> Mặc định là `"NONE"`.

Vẽ đối tượng với chế độ hòa trộn đã chọn.

## id
> Kiểu giá trị là số nguyên.
> Không có giá trị mặc định.

ID để `BGCtrl3D` xác định node cần điều khiển. Có thể gán thuộc tính này cho node và animation trong tệp glTF.

## loopCount
> Kiểu giá trị là số nguyên.
> Mặc định là `-1`.

Quy định số lần lặp của animation. Giá trị `-1` cho phép lặp vô hạn. Tên này phân biệt chữ hoa và chữ thường, với chữ `C` viết hoa.

## enabled
> Kiểu giá trị là chuỗi.
> Mặc định là `"1"`.

Quy định animation có chạy hay không. Đặt `"0"` hoặc `"false"` để tắt.

## castShadow
> Kiểu giá trị là số nguyên.
> Mặc định là `1`.

Quy định node có đổ bóng hay không. Đặt `0` để tắt.

## shadowMapBias:
> Kiểu giá trị là số thực.
> Mặc định là `0.02`.

Độ lệch bản đồ bóng của nguồn sáng. Tăng giá trị để giảm vết rỗ do tự đổ bóng (*shadow acne*). Giảm giá trị để bóng bớt tách khỏi vật thể (*peter panning*).

## shadowMapNear, shadowMapFar, shadowMapBottom, shadowMapTop, shadowMapLeft, shadowMapRight:
> Kiểu giá trị là số thực.
> Mặc định lần lượt là `0.1` với nguồn sáng điểm hoặc đèn rọi, hoặc `-20` với nguồn sáng định hướng, rồi `50`, `-20`, `20`, `-20`, `20`.

Các tham số này xác định thể tích chiếu dùng để tạo bản đồ bóng của nguồn sáng. Thể tích đó cần bao phủ các vật thể đang hiển thị để bóng được dựng đúng.

## disableZTest
> Kiểu giá trị là boolean.
> Mặc định là `false`.

Tắt kiểm tra độ sâu khi vẽ node. Chỉ bật thuộc tính này khi đã xác định thứ tự hiển thị cần thiết.

## disableZWrite
> Kiểu giá trị là boolean.
> Mặc định là `false`.

Tắt ghi độ sâu của node vào bộ đệm, hữu ích khi vẽ các phần tử 2D trong mô hình.

## layerNumber
> Kiểu giá trị là số nguyên.
> Mặc định là `0` cho mô hình screenpack hoặc scene 0 của mô hình sân, và là `1` cho scene 1 của mô hình sân.

Chọn lớp hiển thị của node. Các giá trị hợp lệ là `-1` (chỉ dành cho mô hình sân), `0` và `1`.

## meshOutline
> Kiểu giá trị là số thực.
> Mặc định là `0`.

Đặt giá trị dương để đẩy các đỉnh thuộc mặt sau ra ngoài và tạo đường viền quanh lưới. Giá trị càng lớn, đường viền càng dày.

<a name="custom-attributtes"></a>
# Thuộc tính đỉnh tùy chỉnh

## _OUTLINE_ATTRIBUTE
> Kiểu giá trị là `vec4`.
> Mặc định là `(0,0,0,0)`.

Thuộc tính này có tác dụng khi bật đường viền lưới. Ba thành phần `xyz` chỉ hướng đẩy đỉnh, còn `w` quy định độ đẩy. Nếu bỏ qua thuộc tính, engine dùng pháp tuyến của đỉnh làm hướng đẩy.

<a name="mesh-outline"></a>
# Đường viền lưới
Ikemen GO dùng kỹ thuật *inverted hull* để vẽ đường viền quanh lưới. Kỹ thuật này chỉ hoạt động với lưới đục có bật loại bỏ mặt sau (*back-face culling*).

Đặt `meshOutline` của node lớn hơn `0` để bật đường viền. Theo mặc định, các đỉnh thuộc mặt sau được đẩy theo hướng pháp tuyến. Với lưới có cạnh sắc, bạn thường cần dùng `_OUTLINE_ATTRIBUTE` để chỉnh hướng đẩy.
