# Buổi 7 — Transform, hiển thị hình ảnh, vật lý 2D và script đầu tiên

[← Lý thuyết buổi 6](../Buoi_6/Ly_thuyet.md)

Buổi 6 giúp các bạn làm quen Unity Editor và tạo GameObject. Buổi 7 tìm hiểu cách đặt đối tượng trong không gian, hiển thị hình ảnh, thiết lập vật lý 2D và gắn script C# lên GameObject.

**Mục tiêu sau buổi học:**

- Hiểu Position, Rotation, Scale và phân biệt tọa độ thế giới với tọa độ cục bộ.
- Sử dụng Sprite Renderer, Sorting Layer và Order in Layer.
- Phân biệt Rigidbody 2D, Collider 2D, Collision và Trigger.
- Tạo và gắn script kế thừa `MonoBehaviour`.
- Sử dụng `[SerializeField]`, `[Header]` và `GetComponent<T>()`.
- Tạo và gán Layer cho GameObject.

Các ví dụ code chạy **trong project Unity**, không chạy trong C# Console. Mỗi script được lưu thành file trùng tên class và gắn lên GameObject theo hướng dẫn.

## 1. Transform — Position, Rotation và Scale

### Lý thuyết

`Transform` là Component mô tả cách một GameObject được đặt trong không gian.

| Thuộc tính | Ý nghĩa |
| --- | --- |
| **Position** | Vị trí |
| **Rotation** | Góc xoay |
| **Scale** | Tỉ lệ theo từng trục |

Unity dùng ba trục:

- **X:** Trái – phải trong góc nhìn 2D thông thường.
- **Y:** Dưới – trên.
- **Z:** Chiều sâu, vuông góc với mặt phẳng XY.

Trong game 2D thông thường, ta bố trí đối tượng trên mặt phẳng XY và xoay hình quanh trục Z.

**Một đơn vị Unity không mặc định là một pixel.** Kích thước Sprite còn liên quan đến thiết lập Pixels Per Unit.

### Mục đích sử dụng

Đặt nhân vật, bố trí vật cản, xoay hướng và điều chỉnh tỉ lệ đối tượng.

### Thao tác

```text
Chọn GameObject → Inspector → Transform
→ Chỉnh Position, Rotation, Scale
```

### Ví dụ

Tạo một Sprite hình vuông, đặt tên `Player`, không có đối tượng cha.

| Thông số | Giá trị | Kết quả |
| --- | --- | --- |
| Position | `(2, 1, 0)` | Đặt tại X = 2, Y = 1 |
| Rotation | `(0, 0, 45)` | Xoay 45° quanh trục Z |
| Scale | `(2, 1, 1)` | Kéo rộng theo trục X |

### Cú pháp trong code

Các dòng dưới đặt trong một phương thức của script Unity:

```csharp
transform.position = new Vector3(2f, 1f, 0f);
transform.rotation = Quaternion.Euler(0f, 0f, 45f);
transform.localScale = new Vector3(2f, 1f, 1f);
```

`Vector3` chứa ba giá trị X, Y, Z. `Quaternion.Euler()` tạo góc xoay từ các góc tính bằng độ.

### Khi nào dùng?

Khi đặt vị trí ban đầu, xoay hoặc thay đổi tỉ lệ đối tượng. Với đối tượng tham gia mô phỏng vật lý, cách di chuyển bằng Rigidbody sẽ được học riêng.

## 2. Tọa độ thế giới và tọa độ cục bộ

### Lý thuyết

**World space** là hệ tọa độ chung của Scene. **Local space** là hệ tọa độ của đối tượng so với đối tượng cha.

| Thuộc tính | Ý nghĩa |
| --- | --- |
| `transform.position` | Vị trí trong thế giới |
| `transform.localPosition` | Vị trí so với cha |
| `transform.rotation` | Góc xoay trong thế giới |
| `transform.localRotation` | Góc xoay so với cha |
| `transform.localScale` | Tỉ lệ cục bộ |

Các giá trị Transform trong Inspector thể hiện thông số tương đối với cha. Khi đối tượng không có cha, vị trí cục bộ và thế giới trùng nhau.

### Mục đích sử dụng

Tổ chức các bộ phận đi cùng nhau, chẳng hạn thân xe và nòng súng.

### Ví dụ

Tạo:

```text
Tank
└── Barrel
```

Giả sử:

- `Tank` có Position `(3, 0, 0)`.
- `Tank` không xoay và Scale bằng `(1, 1, 1)`.
- `Barrel` có Local Position `(0, 1, 0)`.

**Kết quả:**

```text
Barrel.localPosition = (0, 1, 0)
Barrel.position      = (3, 1, 0)
```

Di chuyển `Tank` sang `(5, 0, 0)` thì vị trí thế giới của `Barrel` trở thành `(5, 1, 0)`.

Nếu cha có xoay hoặc thay đổi Scale, vị trí con còn chịu ảnh hưởng của các phép biến đổi đó; không thể luôn cộng đơn giản hai vị trí.

### Khi nào dùng?

Dùng tọa độ thế giới để đặt đối tượng tại một điểm trong Scene. Dùng tọa độ cục bộ khi đặt bộ phận theo đối tượng cha.

**Kiểm tra nhanh:** Muốn nòng súng luôn nằm phía trên thân xe khi di chuyển cả xe, nên cho chúng quan hệ thế nào trong Hierarchy?

## 3. Space.World và Space.Self

### Lý thuyết

Khi gọi một số phương thức Transform, ta có thể chọn thực hiện theo trục thế giới hoặc trục cục bộ.

| Giá trị | Ý nghĩa |
| --- | --- |
| `Space.World` | Theo các trục cố định của thế giới |
| `Space.Self` | Theo các trục cục bộ hiện tại của đối tượng |

Với `Translate()`, nếu không truyền tham số không gian thì mặc định là `Space.Self`. [Unity — Transform.Translate](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/transform/translate)

### Mục đích sử dụng

Chọn hướng di chuyển có phụ thuộc vào góc xoay của đối tượng hay không.

### Cú pháp

```csharp
transform.Translate(displacement, Space.World);
transform.Translate(displacement, Space.Self);
```

`displacement` là lượng dịch chuyển, không phải vị trí đích.

### Code mẫu — SpaceExample.cs

Gắn script lên một hình vuông **không có Rigidbody 2D**.

```csharp
using UnityEngine;

public class SpaceExample : MonoBehaviour
{
    [SerializeField] private bool useLocalSpace;

    private void Start()
    {
        transform.position = Vector3.zero;
        transform.rotation = Quaternion.Euler(0f, 0f, 90f);

        Space selectedSpace =
            useLocalSpace ? Space.Self : Space.World;

        transform.Translate(Vector3.right * 2f, selectedSpace);
    }
}
```

### Kết quả

Chạy riêng từng trường hợp trên đối tượng không có cha:

| Use Local Space | Kết quả gần đúng |
| --- | --- |
| Tắt | Đối tượng đến `(2, 0, 0)` |
| Bật | Đối tượng đến `(0, 2, 0)` |

Đối tượng đã xoay 90° nên trục X cục bộ hướng lên trên. Giá trị rất nhỏ gần 0 có thể xuất hiện do tính toán số thực.

`[SerializeField]` và `Start()` sẽ được giải thích ở các mục sau.

### Khi nào dùng?

- `World`: Dịch sang phải màn chơi dù đối tượng đang xoay.
- `Self`: Tiến theo hướng cục bộ của đối tượng.

## 4. Sprite và Sprite Renderer

### Lý thuyết

**Sprite** là tài nguyên hình ảnh dùng để hiển thị trong game 2D. **Sprite Renderer** là Component hiển thị Sprite trên GameObject.

```text
Sprite: Hình ảnh được sử dụng
Sprite Renderer: Thành phần hiển thị hình ảnh
```

### Mục đích sử dụng

Hiển thị nhân vật, vật phẩm, đạn và vật cản 2D.

### Thao tác nhập ảnh

1. Đưa file ảnh PNG vào thư mục như `Assets/Sprites`.
2. Chọn file ảnh trong Project.
3. Trong Inspector, đặt Texture Type thành `Sprite (2D and UI)` nếu chưa đúng.
4. Với ảnh đơn, chọn Sprite Mode là `Single`.
5. Nhấn `Apply` nếu đã thay đổi thiết lập.
6. Kéo Sprite từ Project vào Scene.

### Ví dụ

Kéo ảnh `Player.png` vào Scene.

**Kết quả:** Unity tạo GameObject có `Transform` và `Sprite Renderer`.

| Thuộc tính | Công dụng |
| --- | --- |
| Sprite | Chọn hình ảnh |
| Color | Phủ màu và điều chỉnh độ trong suốt |
| Flip X | Lật hình theo chiều ngang |
| Flip Y | Lật hình theo chiều dọc |

Màu của Sprite Renderer được kết hợp với màu ảnh gốc. Một Sprite trắng sẽ thể hiện rõ màu được chọn.

### Khi nào dùng?

Khi cần hiển thị hình ảnh 2D. Sprite Renderer không tự tạo vùng va chạm; việc đó cần Collider 2D.

## 5. Sorting Layer và Order in Layer

### Lý thuyết

Khi các Sprite chồng lên nhau, cần xác định hình nào được vẽ trước và hình nào được vẽ sau.

| Thuộc tính | Vai trò |
| --- | --- |
| **Sorting Layer** | Chia nhóm thứ tự hiển thị |
| **Order in Layer** | Sắp xếp trong cùng một Sorting Layer |

Trong cùng Sorting Layer và với thiết lập hiển thị thông thường, Sprite có Order in Layer lớn hơn được vẽ phía trước.

### Mục đích sử dụng

Để nền nằm sau nhân vật và hiệu ứng xuất hiện phía trước khi cần.

### Thao tác

```text
Chọn GameObject → Sprite Renderer
→ Sorting Layer / Order in Layer
```

### Ví dụ

Tạo hai hình vuông chồng nhau:

| Đối tượng | Sorting Layer | Order in Layer |
| --- | --- | --- |
| Background | Default | 0 |
| Player | Default | 1 |

**Kết quả:** Player nằm phía trên hình nền tại vùng chồng nhau.

Đổi Order của Background thành `2`.

**Kết quả:** Background che Player tại vùng hai hình chồng nhau.

### Khi nào dùng?

Khi đối tượng bị hình khác che hoặc cần tổ chức các nhóm nền, nhân vật và hiệu ứng.

**Lưu ý:** Sorting Layer phục vụ hiển thị. Nó khác với **Layer** dùng để phân nhóm đối tượng và lọc tương tác ở mục 12.

## 6. Rigidbody 2D — Mô phỏng vật lý

### Lý thuyết

`Rigidbody 2D` giúp GameObject tham gia mô phỏng vật lý 2D.

| Body Type | Đặc điểm cơ bản | Ví dụ |
| --- | --- | --- |
| **Dynamic** | Chịu trọng lực, lực và phản ứng vật lý | Nhân vật hoặc thùng có thể rơi |
| **Kinematic** | Thường được điều khiển chủ động, không tự chịu trọng lực/lực như Dynamic | Bệ di chuyển bằng code |
| **Static** | Dành cho vật thể đứng yên trong mô phỏng | Tường, nền cố định |

Với va chạm rắn thông thường, Kinematic mặc định tương tác với Dynamic; không nên hiểu Kinematic sẽ va chạm giống Dynamic với mọi Body Type. [Unity — Rigidbody 2D](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/rigidbody2d), [Unity — Kinematic](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityengine/rigidbodytype2d/kinematic)

### Mục đích sử dụng

Cho đối tượng rơi, chịu lực hoặc tham gia phản ứng va chạm.

### Thao tác

```text
Chọn Player → Add Component → Rigidbody 2D
```

### Các thông số cần biết

| Thông số | Công dụng |
| --- | --- |
| Body Type | Chọn cách tham gia mô phỏng |
| Gravity Scale | Điều chỉnh mức ảnh hưởng của trọng lực |
| Freeze Position X/Y | Khóa chuyển động theo trục |
| Freeze Rotation Z | Khóa xoay quanh Z |

`Gravity Scale = 0` chỉ bỏ ảnh hưởng trọng lực, không tự khóa vị trí hay dừng mọi chuyển động.

### Ví dụ

Tạo Player ở phía trên nền:

- Body Type: `Dynamic`.
- Gravity Scale: `1`.

Nhấn Play.

**Kết quả:** Với trọng lực project mặc định hướng xuống, Player rơi xuống. Muốn Player dừng trên nền, còn cần thiết lập Collider phù hợp.

Đặt Gravity Scale về `0`, rồi chạy lại từ trạng thái ban đầu.

**Kết quả:** Player không tự rơi vì trọng lực.

### Khi nào dùng?

- Game đi cảnh: Nhân vật chịu trọng lực.
- Game nhìn từ trên xuống: Có thể dùng Dynamic với Gravity Scale bằng `0`.
- Cần giữ nhân vật không xoay khi va chạm: bật Freeze Rotation Z.

## 7. Collider 2D — Vùng va chạm

### Lý thuyết

`Collider 2D` mô tả hình dạng dùng trong kiểm tra va chạm 2D. Collider không nhất thiết trùng hoàn toàn với hình ảnh.

| Loại | Phù hợp với |
| --- | --- |
| Box Collider 2D | Hình hộp, tường |
| Circle Collider 2D | Hình tròn |
| Capsule Collider 2D | Nhân vật có thân dài |
| Polygon Collider 2D | Vùng đa giác |

### Mục đích sử dụng

Xác định vùng mà đối tượng có thể va chạm hoặc phát hiện đối tượng khác.

### Thao tác

```text
Chọn GameObject → Add Component → Box Collider 2D
```

Với Box Collider 2D:

- `Size`: Kích thước vùng va chạm.
- `Offset`: Độ lệch vùng va chạm.
- `Edit Collider`: Chỉnh vùng trực quan.
- `Is Trigger`: Chuyển sang vùng phát hiện xuyên qua.

### Ví dụ — Player rơi xuống nền

**Player:**

```text
Sprite Renderer
Rigidbody 2D: Dynamic
Box Collider 2D
```

**Ground:**

```text
Sprite Renderer
Box Collider 2D
```

Đặt Player phía trên Ground. Không bật Is Trigger ở hai Collider.

**Kết quả:** Player rơi và được nền đỡ lại nếu cấu hình Layer cho phép va chạm.

Ground không có Rigidbody 2D sẽ được xem là Collider tĩnh trong trường hợp này.

### Khi nào dùng?

Khi tạo tường, nền, vùng va chạm nhân vật hoặc vùng phát hiện.

**Lưu ý:** Dùng các Component có hậu tố `2D` cùng nhau. Hệ vật lý 2D và 3D là hai hệ riêng.

## 8. Collision và Trigger

### Lý thuyết

| Collision rắn | Trigger |
| --- | --- |
| Dùng Collider không bật Is Trigger | Có Collider bật Is Trigger |
| Có thể tạo phản ứng vật lý như chặn, đỡ, đẩy | Phát hiện chồng lấn, không tạo phản ứng chặn của cặp Trigger |
| Phù hợp nền, tường | Phù hợp vùng nhặt đồ, vùng phát hiện |

Trigger vẫn dùng Collider để xác định vùng tương tác.

### Mục đích sử dụng

Chọn giữa việc **cản đối tượng** và **phát hiện đối tượng đi qua**.

### Ví dụ 1 — Nền đỡ Player

- Player: Dynamic Rigidbody 2D + Box Collider 2D.
- Ground: Box Collider 2D, Is Trigger tắt.

**Kết quả:** Player rơi xuống và nằm trên Ground.

### Ví dụ 2 — Vùng phát hiện

Giữ Player như trên. Bật Is Trigger ở Ground.

**Kết quả:** Player có thể đi xuyên qua vùng đó; Ground không còn đỡ Player bằng cặp Collider này.

Để nhận thông báo Trigger 2D trong script, một cấu hình cơ bản là hai đối tượng đều có Collider 2D, ít nhất một bên có Rigidbody 2D và Layer cho phép tương tác. Các hàm `OnTriggerEnter2D()` và `OnCollisionEnter2D()` sẽ học ở buổi sau.

### Khi nào dùng?

- **Collision:** Tường và sàn.
- **Trigger:** Vùng nhặt vật phẩm, vùng hoàn thành màn chơi hoặc phát hiện mục tiêu.

## 9. Script đầu tiên và MonoBehaviour

### Lý thuyết

Một class kế thừa `MonoBehaviour` có thể được Unity sử dụng làm Component gắn lên GameObject.

Ở C# Console, chương trình thường bắt đầu tại `Main()`. Với script Unity, Unity gọi các phương thức theo vòng đời của Component.

Buổi này chỉ cần biết:

```csharp
private void Start()
{
    // Chạy trước lần Update đầu tiên khi script bắt đầu hoạt động.
}
```

### Mục đích sử dụng

Viết hành vi hoặc xử lý dữ liệu của GameObject.

### Thao tác

1. Tạo thư mục `Assets/Scripts`.
2. Tạo script MonoBehaviour tên `PlayerIntroduction`.
3. Mở và nhập code bên dưới.
4. Lưu, quay lại Unity và chờ biên dịch.
5. Kéo script lên `Player`, hoặc thêm bằng Add Component.
6. Nhấn Play và xem Console.

### Code mẫu — PlayerIntroduction.cs

```csharp
using UnityEngine;

public class PlayerIntroduction : MonoBehaviour
{
    private void Start()
    {
        Debug.Log("Player da san sang.");
        Debug.Log("Ten doi tuong: " + gameObject.name);
    }
}
```

### Kết quả

Nếu GameObject tên `Player`, Console hiển thị:

```text
Player da san sang.
Ten doi tuong: Player
```

`gameObject` là GameObject mà script đang gắn lên. `Debug.Log()` dùng để ghi thông báo vào Console của Unity.

### Khi nào dùng?

Khi cần bổ sung hành vi cho đối tượng. Với bài này, tên file và tên class phải cùng là `PlayerIntroduction`.

## 10. SerializeField và Header

### Lý thuyết

`[SerializeField]` cho phép Unity lưu dữ liệu của một field phù hợp và hiển thị field đó trong Inspector, dù field là `private`.

`[Header("...")]` tạo tiêu đề nhóm trong Inspector.

```csharp
[SerializeField] private int hp = 100;
```

`hp` vẫn là field private trong C#. Việc hiện trên Inspector không biến nó thành public.

### Mục đích sử dụng

Chỉnh dữ liệu trong Editor mà vẫn giữ quyền truy cập hợp lý trong code.

### Cú pháp

```text
[Header("Tên nhóm")]
[SerializeField] private KieuDuLieu tenField;
```

### Code mẫu — PlayerSettings.cs

```csharp
using UnityEngine;

public class PlayerSettings : MonoBehaviour
{
    [Header("Chi so nhan vat")]
    [SerializeField] private int hp = 100;
    [SerializeField] private int damage = 20;

    [Header("Hien thi")]
    [SerializeField] private Color playerColor = Color.green;

    private void Start()
    {
        Debug.Log($"HP: {hp} | Damage: {damage}");
        Debug.Log($"Mau da chon: {playerColor}");
    }
}
```

### Ví dụ và kết quả

Gắn script lên Player. Trong Edit Mode, đổi HP thành `150`, Damage thành `30`, rồi nhấn Play.

Console in:

```text
HP: 150 | Damage: 30
```

`playerColor` mới chỉ lưu màu. Muốn màu thực sự áp dụng lên hình ảnh, cần lấy Sprite Renderer và gán màu ở mục tiếp theo.

**Lưu ý:** Sau khi field đã có dữ liệu lưu trên Component, đổi giá trị khởi tạo trong file code không tự thay thế giá trị đang được lưu trong Inspector.

### Khi nào dùng?

Khi muốn chỉnh HP, sát thương, màu sắc hoặc tham chiếu Component từ Editor.

## 11. GetComponent<T>() — Lấy Component trên cùng GameObject

### Lý thuyết

`GetComponent<T>()` tìm Component có kiểu `T` trên GameObject được gọi.

```csharp
SpriteRenderer renderer = GetComponent<SpriteRenderer>();
```

Trong lời gọi này, `T` là `SpriteRenderer`. Đây là một ứng dụng của generic đã học ở buổi 5.

Nếu không tìm thấy Component phù hợp, kết quả có thể là `null`.

### Mục đích sử dụng

Cho script truy cập các Component khác trên cùng đối tượng.

### Code mẫu — PlayerAppearance.cs

Gắn lên Player đã có Sprite Renderer.

```csharp
using UnityEngine;

public class PlayerAppearance : MonoBehaviour
{
    [Header("Mau nhan vat")]
    [SerializeField] private Color playerColor = Color.green;

    private SpriteRenderer spriteRenderer;

    private void Start()
    {
        spriteRenderer = GetComponent<SpriteRenderer>();

        if (spriteRenderer == null)
        {
            Debug.LogWarning("Doi tuong chua co Sprite Renderer.");
            return;
        }

        spriteRenderer.color = playerColor;

        Debug.Log("Da cap nhat mau Player.");
    }
}
```

### Kết quả

- Player có Sprite Renderer: Hình ảnh nhận màu đã chọn trong Inspector.
- Script gắn lên Empty GameObject không có Sprite Renderer: Console hiện cảnh báo, không cố truy cập `.color`.

### Khi nào dùng?

Khi lấy Sprite Renderer để đổi màu, Rigidbody 2D để xử lý vật lý hoặc script khác trên cùng GameObject.

`GetComponent<T>()` không tự tìm tất cả GameObject trong Scene.

## 12. Layer — Phân nhóm GameObject

### Lý thuyết

**Layer** phân GameObject vào các nhóm như Player, Enemy, Ground. Một GameObject có một Layer tại một thời điểm.

Layer có thể được sử dụng để:

- Lọc đối tượng camera hiển thị.
- Cấu hình các nhóm được phép va chạm.
- Lọc kết quả kiểm tra vật lý khi viết code.

### Mục đích sử dụng

Xác định đối tượng thuộc nhóm nào và những nhóm nào cần tương tác.

### Thao tác

```text
Chọn GameObject → Layer ở đầu Inspector → Add Layer...
→ Tạo tên Layer → Quay lại và gán cho đối tượng
```

Ví dụ tạo `Player`, `Enemy`, `Ground`.

Để kiểm tra tương tác vật lý 2D:

```text
Edit → Project Settings → Physics 2D → Layer Collision Matrix
```

### Ví dụ

- Player thuộc Layer `Player`.
- Ground thuộc Layer `Ground`.
- Hai đối tượng có cấu hình Rigidbody/Collider phù hợp.

Nếu ma trận cho phép `Player` tương tác `Ground`, Player được nền đỡ.

Nếu tắt tương tác của cặp Layer này, Player không va chạm với nền qua cặp đó.

### Phân biệt Layer và Sorting Layer

| Layer | Sorting Layer |
| --- | --- |
| Phân nhóm GameObject để lọc và cấu hình tương tác | Phân nhóm thứ tự hiển thị Sprite |
| Ví dụ: Player, Enemy, Ground | Ví dụ: Background, Characters, Effects |
| Chỉnh ở đầu Inspector | Chỉnh trong Sprite Renderer |

### Khi nào dùng?

Khi cần quy định nhóm nào va chạm với nhau hoặc lọc một nhóm đối tượng.

## Thực hành cuối buổi — Hình vuông rơi xuống nền

**Thời gian gợi ý: 20–30 phút.**

### Yêu cầu

1. Tạo Scene `Buoi7_Practice`.
2. Tạo Player bằng Sprite hình vuông, đặt phía trên nền.
3. Player có Sprite Renderer, Rigidbody 2D (Dynamic), Box Collider 2D và bật Freeze Rotation Z.
4. Tạo Ground bằng hình chữ nhật, có Box Collider 2D và không bật Is Trigger.
5. Tạo Layer `Player`, `Ground` và gán đúng đối tượng.
6. Đặt thứ tự hiển thị để Player nằm trước phần nền hình ảnh khi chồng nhau.
7. Viết script có field màu `private` hiển thị trong Inspector.
8. Dùng `GetComponent<SpriteRenderer>()` để áp dụng màu khi chạy.
9. Chạy thử: Player đổi màu, rơi xuống và được Ground đỡ.
10. Bật Is Trigger ở Ground rồi chạy lại để quan sát sự khác biệt.

### Gợi ý

- Dùng Scale để biến hình vuông thành nền dài.
- Kiểm tra cả hai bên đều có Collider 2D.
- Nếu Player không rơi, kiểm tra Body Type, Gravity Scale và Constraints.
- Nếu Player xuyên nền khi Is Trigger tắt, kiểm tra vị trí Collider và Layer Collision Matrix.
- Nếu script không gắn được, kiểm tra Console và tên file/class.

### Tự kiểm tra

- Sprite Renderer và Collider 2D khác nhau ở điểm nào?
- Gravity Scale bằng `0` có đồng nghĩa với khóa vị trí không?
- Vì sao Ground bật Is Trigger thì không đỡ Player?
- `[SerializeField] private` có làm field thành public trong C# không?
- `GetComponent<SpriteRenderer>()` trả về gì nếu đối tượng không có Sprite Renderer?
