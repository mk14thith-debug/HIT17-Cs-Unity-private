# Buổi 6 — Làm quen Unity Editor, GameObject và Component

Buổi này bắt đầu chuyển từ chương trình C# Console sang làm việc trong Unity. Nội dung tập trung vào cách sử dụng Editor, hiểu các thành phần của một project và tạo những đối tượng đầu tiên trong Scene.

Các mục liên quan đến giao diện có **lý thuyết → mục đích → thao tác → ví dụ → khi nào dùng**. Phần viết script điều khiển nhân vật sẽ học ở các buổi sau.

## 1. Unity là gì?

### Lý thuyết

**Unity là một game engine**, cung cấp các công cụ để xây dựng và chạy trò chơi.

Khi làm game, ta cần kết hợp nhiều phần:

- Hình ảnh nhân vật, bản đồ và giao diện.
- Âm thanh.
- Xử lý điều khiển.
- Va chạm và vật lý.
- Luật chơi, điểm số và trạng thái trò chơi.

Unity cung cấp môi trường để tổ chức và kết nối những phần này. C# được sử dụng để viết logic, chẳng hạn xử lý di chuyển, trừ máu hoặc tính điểm.

**Unity Editor** là ứng dụng dùng để làm việc với project: bố trí đối tượng, chỉnh thông số, quản lý tài nguyên và chạy thử game.

### Mục đích sử dụng

Unity giúp người làm game vừa chỉnh sửa trực quan, vừa sử dụng code để xây dựng hành vi.

Ví dụ, với một xe tăng:

| Công việc | Cách thực hiện |
| --- | --- |
| Chọn hình ảnh xe tăng | Gán hình ảnh trong Editor |
| Đặt xe tăng vào bản đồ | Bố trí trong Scene |
| Điều chỉnh kích thước ban đầu | Chỉnh thông số trong Inspector |
| Di chuyển khi người chơi bấm phím | Viết script C# |
| Trừ máu khi trúng đạn | Viết script C# |

### Thao tác cơ bản

Quy trình làm việc thường gặp:

```text
Mở project
→ Mở Scene
→ Thêm và chỉnh sửa đối tượng
→ Lưu
→ Chạy thử
→ Điều chỉnh
```

### Ví dụ

Để dựng một màn chơi đơn giản, ta có thể:

1. Tạo một Scene.
2. Thêm hình vuông đại diện cho người chơi.
3. Đặt hình vuông vào vị trí mong muốn.
4. Chạy thử để kiểm tra hình ảnh qua camera.

**Kết quả:** Có một màn chơi hiển thị đối tượng người chơi. Đối tượng chưa tự di chuyển vì chưa có phần xử lý điều khiển.

### Khi nào dùng?

Dùng Unity Editor trong quá trình xây dựng, chỉnh sửa và kiểm tra trò chơi.

## 2. Project, Scene và Asset

### Lý thuyết

Ba khái niệm này có phạm vi khác nhau:

| Khái niệm | Ý nghĩa |
| --- | --- |
| **Project** | Toàn bộ dự án game, gồm tài nguyên, code, cấu hình và các Scene |
| **Scene** | Một không gian nội dung được lưu trong project, chứa các đối tượng và cách bố trí của chúng |
| **Asset** | Tài nguyên dùng trong project, như hình ảnh, âm thanh, script hoặc file Scene |

Một project có thể chứa nhiều Scene. Một Scene có thể sử dụng nhiều Asset.

Scene thường được dùng để tổ chức menu, màn chơi hoặc những phần nội dung khác của game.

### Mục đích sử dụng

- **Project:** Tập hợp mọi thứ thuộc về một trò chơi.
- **Scene:** Tổ chức các không gian hoặc màn hình của trò chơi.
- **Asset:** Lưu những tài nguyên được sử dụng để tạo nội dung.

### Cấu trúc minh họa

```text
Project Tank Battle
└── Assets
    ├── Scenes
    │   ├── MenuScene
    │   └── GameScene
    ├── Scripts
    ├── Sprites
    └── Audio
```

Đây là **cấu trúc minh họa**. Tên và cách chia thư mục trong project thực tế có thể khác.

### Ví dụ

Một game xe tăng có:

- `MenuScene`: Chứa nút bắt đầu và tên game.
- `GameScene`: Chứa xe tăng, bản đồ và kẻ địch.
- `Tank.png`: Hình ảnh xe tăng.
- `Shoot.wav`: Âm thanh bắn.
- `TankController.cs`: File code điều khiển xe tăng.

Trong ví dụ này:

- Cả trò chơi nằm trong một **Project**.
- Menu và màn chơi được tổ chức thành các **Scene**.
- Hình ảnh, âm thanh, script và file Scene đều là **Asset**.

### Khi nào dùng?

Khi cần xác định nội dung đang chỉnh sửa thuộc về toàn bộ dự án, một Scene cụ thể hay một tài nguyên.

**Kiểm tra nhanh:** File hình ảnh xe tăng là Scene hay Asset? Một project có thể có nhiều Scene không?

## 3. Các cửa sổ chính trong Unity Editor

Unity Editor được chia thành nhiều cửa sổ. Mỗi cửa sổ phục vụ một công việc riêng. Những cửa sổ cần nhận biết đầu tiên gồm **Scene, Game, Hierarchy, Inspector, Project và Console**. [Unity — Các cửa sổ trong Editor](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-windows-views-reference)

### 3.1. Scene — Nơi bố trí nội dung

**Lý thuyết**

Scene view là nơi quan sát và chỉnh sửa không gian của Scene: chọn đối tượng, đặt vị trí và sắp xếp nội dung.

Góc nhìn trong Scene view phục vụ người làm game. Việc thay đổi góc nhìn này không có nghĩa là đã di chuyển camera của trò chơi.

**Mục đích sử dụng**

Bố trí nhân vật, bản đồ, vật cản và các đối tượng khác.

**Thao tác**

```text
Mở tab Scene
→ Chọn đối tượng
→ Quan sát hoặc chỉnh sửa đối tượng
```

**Ví dụ**

Đặt một hình vuông đại diện cho xe tăng ở giữa Scene, sau đó bố trí vài hình vuông khác làm vật cản.

**Kết quả:** Có thể quan sát cách sắp xếp các đối tượng trong màn chơi.

**Khi nào dùng?** Khi xây dựng và chỉnh sửa bố cục màn chơi.

### 3.2. Game — Nơi xem hình ảnh qua camera

**Lý thuyết**

Game view hiển thị hình ảnh của trò chơi qua các camera được cấu hình để hiển thị lên màn hình.

Một đối tượng nhìn thấy trong Scene view chưa chắc xuất hiện trong Game view. Nó có thể nằm ngoài vùng nhìn của camera hoặc chưa có thành phần hiển thị phù hợp.

**Mục đích sử dụng**

Kiểm tra hình ảnh mà trò chơi sẽ hiển thị.

**Thao tác**

```text
Mở tab Game
→ Quan sát hình ảnh
→ Nhấn Play khi cần chạy thử
```

**Ví dụ**

Trong Scene có ba hình vuông, nhưng chỉ hai hình nằm trong vùng nhìn của camera.

**Kết quả:** Game view chỉ hiển thị hai hình vuông nằm trong vùng nhìn.

**Khi nào dùng?** Khi kiểm tra bố cục trên màn hình và chạy thử trò chơi.

### 3.3. Hierarchy — Danh sách đối tượng trong Scene

**Lý thuyết**

Hierarchy hiển thị các GameObject trong những Scene đang mở. Các đối tượng có thể được tổ chức theo quan hệ cha–con.

Ví dụ:

```text
GameScene
├── Main Camera
├── Player
└── Environment
    ├── Wall_01
    └── Wall_02
```

`Wall_01` và `Wall_02` là các đối tượng con của `Environment`.

Quan hệ cha–con trong Hierarchy là quan hệ tổ chức giữa các đối tượng, **khác với kế thừa class trong C#**.

**Mục đích sử dụng**

Tìm, chọn, đặt tên và tổ chức các GameObject trong Scene.

**Thao tác**

```text
Chọn tên đối tượng trong Hierarchy
→ Quan sát đối tượng trong Scene
→ Xem thông tin trong Inspector
```

**Ví dụ**

Chọn `Player` trong Hierarchy.

**Kết quả:** Unity chọn đối tượng `Player`; Inspector hiển thị thông tin của đối tượng đó.

**Khi nào dùng?** Khi Scene có nhiều đối tượng hoặc đối tượng khó chọn trực tiếp bằng chuột.

### 3.4. Inspector — Nơi xem và chỉnh thông tin

**Lý thuyết**

Inspector hiển thị thông tin của đối tượng hoặc Asset đang được chọn.

Khi chọn một GameObject, Inspector thường hiển thị:

- Tên và trạng thái của đối tượng.
- Các Component đang gắn trên đối tượng.
- Những thông số có thể chỉnh của từng Component.

Nội dung Inspector thay đổi theo mục đang chọn. [Unity — Inspector](https://docs.unity.com/en-us/engine/6000.0/manual/unity-editor/editor-windows-views-reference/using-the-inspector/inspector-options)

**Mục đích sử dụng**

Xem đối tượng có những thành phần nào và chỉnh các thông số của chúng.

**Thao tác**

```text
Chọn đối tượng
→ Tìm Component trong Inspector
→ Chỉnh thông số cần thiết
```

**Ví dụ**

Chọn một hình vuông có `Sprite Renderer`, sau đó thay đổi màu của nó.

**Kết quả:** Hình vuông đổi màu trong Scene và Game view nếu nó đang được camera nhìn thấy.

**Khi nào dùng?** Khi cần chỉnh dữ liệu hoặc kiểm tra cấu hình của đối tượng.

### 3.5. Project — Nơi quản lý tài nguyên

**Lý thuyết**

Project window cho phép xem và quản lý các Asset trong project.

Cần phân biệt:

| Cửa sổ | Nội dung chính |
| --- | --- |
| **Project** | Tài nguyên có trong dự án |
| **Hierarchy** | Các GameObject thuộc Scene đang mở |

**Mục đích sử dụng**

Tìm hình ảnh, âm thanh, script, Scene và những tài nguyên khác.

**Thao tác**

```text
Mở thư mục trong Project
→ Chọn Asset
→ Xem thông tin trong Inspector
```

**Ví dụ**

Trong Project có file hình ảnh `Tank.png`. Kéo Asset Sprite tương ứng từ Project vào Scene.

**Kết quả:** Unity tạo một GameObject trong Scene để hiển thị Sprite đó. File tài nguyên vẫn được giữ trong Project.

**Khi nào dùng?** Khi thêm, tìm hoặc sử dụng tài nguyên cho trò chơi.

### 3.6. Console — Nơi xem thông báo và lỗi

**Lý thuyết**

Console hiển thị thông báo của Unity và các thông báo do chương trình gửi ra.

Ba nhóm thường gặp:

| Loại | Ý nghĩa |
| --- | --- |
| **Log** | Thông tin được ghi lại |
| **Warning** | Cảnh báo cần xem xét |
| **Error** | Lỗi cần kiểm tra và xử lý |

Lỗi biên dịch C# có thể khiến Unity không cho vào Play Mode.

**Mục đích sử dụng**

Theo dõi chương trình và tìm nguyên nhân khi có lỗi.

**Thao tác**

```text
Mở tab Console
→ Chọn một thông báo
→ Đọc nội dung chi tiết
```

**Ví dụ**

Một script thiếu dấu `;`.

**Kết quả:** Unity báo lỗi biên dịch trong Console, kèm thông tin về file và vị trí lỗi.

**Khi nào dùng?** Khi code không chạy, không vào được Play Mode hoặc trò chơi có hành vi bất thường.

**Kiểm tra nhanh:** Muốn tìm hình ảnh dùng trong game thì xem Project hay Hierarchy? Muốn xem đối tượng đang có Component nào thì xem cửa sổ nào?

## 4. Mở project Tank Battle và đọc cấu trúc thư mục

### Lý thuyết

Một project Unity thường có các thư mục quan trọng:

| Thư mục | Vai trò |
| --- | --- |
| `Assets` | Chứa tài nguyên và nội dung do người làm game quản lý |
| `Packages` | Chứa thông tin cấu hình các package của project |
| `ProjectSettings` | Chứa các thiết lập của project |
| `Library` | Chứa dữ liệu được Unity tạo và nhập lại để phục vụ Editor |

Khi bắt đầu đọc project, nên quan sát cấu trúc trong `Assets` trước.

### Mục đích sử dụng

Biết nơi tìm Scene, code và tài nguyên, từ đó lần theo cách project được tổ chức.

### Thao tác

1. Mở Unity Hub.
2. Thêm project đã có từ ổ đĩa nếu project chưa xuất hiện trong danh sách.
3. Chọn thư mục gốc của project.
4. Mở bằng phiên bản Unity phù hợp với project.
5. Chờ Unity xử lý tài nguyên và biên dịch.
6. Trong Project window, mở `Assets` và tìm các thư mục nội dung.

Thư mục gốc cần chọn thường là thư mục chứa:

```text
Assets
Packages
ProjectSettings
```

### Ví dụ

Giả sử `Assets` được chia như sau:

```text
Assets
├── Scenes
├── Scripts
├── Sprites
├── Prefabs
└── Audio
```

Ta có thể lần lượt:

- Mở `Scenes` để tìm màn chơi.
- Mở `Scripts` để tìm code C#.
- Mở `Sprites` để tìm hình ảnh.
- Mở `Audio` để tìm âm thanh.
- Ghi nhận thư mục `Prefabs`; khái niệm Prefab sẽ học ở buổi sau.

**Kết quả:** Xác định được vị trí của những nội dung chính trong project.

### Khi nào dùng?

Khi nhận một project có sẵn hoặc cần tìm phần nội dung muốn chỉnh sửa.

## 5. GameObject — Đối tượng trong Scene

### Lý thuyết

**GameObject là đối tượng cơ bản dùng để tổ chức nội dung trong Scene.**

Nhân vật, camera, viên đạn hoặc một nhóm vật cản đều có thể được biểu diễn bằng GameObject.

Một GameObject chưa tự có đầy đủ hình ảnh hay hành vi. Khả năng của nó phụ thuộc vào các **Component** được gắn lên nó.

GameObject cũng không đồng nghĩa với mọi tài nguyên trong project. Ví dụ, file âm thanh trong Project là một Asset, không phải một GameObject đang nằm trong Scene. [Unity — GameObjects](https://docs.unity.cn/6000.0/Documentation/Manual/GameObjects.html)

### Mục đích sử dụng

Tạo các đối tượng xuất hiện trong Scene hoặc dùng để tổ chức các đối tượng khác.

### Thao tác tạo GameObject rỗng

```text
GameObject → Create Empty
```

Sau đó chọn đối tượng vừa tạo và đổi tên trong Inspector hoặc Hierarchy.

### Ví dụ

Tạo một Empty GameObject và đặt tên:

```text
Environment
```

Quan sát:

- Hierarchy xuất hiện `Environment`.
- Inspector có Component `Transform`.
- Game view không xuất hiện hình ảnh mới chỉ vì đã tạo Empty GameObject.

**Giải thích:** Empty GameObject chưa có Component hiển thị hình ảnh.

### Khi nào dùng?

- Tạo một đối tượng làm điểm đặt.
- Gom các đối tượng thành nhóm.
- Làm đối tượng quản lý khi học các hệ thống ở buổi sau.

## 6. Component — Thành phần tạo khả năng cho GameObject

### Lý thuyết

**Component là thành phần được gắn lên GameObject để cung cấp dữ liệu hoặc chức năng.**

Một GameObject có thể có nhiều Component. Mỗi GameObject có một `Transform` hoặc loại dẫn xuất của nó, chẳng hạn `RectTransform` dùng cho UI.

Ví dụ:

| Component | Vai trò |
| --- | --- |
| `Transform` | Lưu vị trí, góc xoay và tỉ lệ |
| `Sprite Renderer` | Hiển thị hình ảnh Sprite |
| `Camera` | Tạo góc nhìn để hiển thị trò chơi |
| `Rigidbody 2D` | Tham gia mô phỏng vật lý 2D |
| `Box Collider 2D` | Định nghĩa vùng va chạm hình hộp 2D |

Component có thể đảm nhiệm hiển thị, dữ liệu hoặc vật lý; script C# do người học viết cũng có thể trở thành Component khi được khai báo phù hợp. [Unity — Giới thiệu Component](https://docs.unity.cn/6000.6/Documentation/Manual/Components.html)

### Mục đích sử dụng

Kết hợp nhiều chức năng trên một đối tượng mà không cần dồn tất cả vào một class lớn.

### Cấu trúc minh họa

```text
Player — GameObject
├── Transform
├── Sprite Renderer
├── Rigidbody 2D
├── Box Collider 2D
└── Script điều khiển
```

Buổi này chỉ cần hiểu vai trò tổng quát; cách sử dụng vật lý và script sẽ học sau.

### Thao tác xem Component

```text
Chọn GameObject trong Hierarchy
→ Xem danh sách Component trong Inspector
```

Để thêm một Component:

```text
Chọn GameObject
→ Add Component
→ Tìm tên Component
→ Chọn Component phù hợp
```

### Ví dụ

Tạo một hình vuông 2D và chọn nó.

Trong Inspector sẽ có những thành phần như:

```text
Transform
Sprite Renderer
```

- `Transform` cho biết đối tượng được đặt như thế nào.
- `Sprite Renderer` giúp hiển thị hình vuông.

Nếu đối tượng không có thành phần hiển thị phù hợp, nó vẫn có thể tồn tại trong Hierarchy nhưng không có hình ảnh để người chơi nhìn thấy.

### Liên hệ với OOP

Một đối tượng xe tăng **có** thành phần hiển thị và **có** thành phần xử lý vật lý. Đây là cách tổ chức theo quan hệ **has-a**.

```text
Xe tăng
├── Có thành phần hiển thị
├── Có thành phần vật lý
└── Có thành phần điều khiển
```

Quan hệ GameObject–Component giúp các bạn thấy cách ghép nhiều trách nhiệm vào cùng một đối tượng trong game.

### Khi nào dùng?

Khi muốn bổ sung một khả năng cho GameObject hoặc kiểm tra vì sao đối tượng chưa hoạt động như mong muốn.

**Kiểm tra nhanh:** Tạo Empty GameObject xong nhưng chưa nhìn thấy hình ảnh trong Game view có phải luôn là lỗi không? Vì sao?

## 7. Tạo hình vuông 2D đầu tiên

### Lý thuyết

Trong game 2D, ta thường dùng **Sprite** để hiển thị hình ảnh.

Ở bước nhập môn, có thể dùng Sprite hình vuông làm hình đại diện tạm cho nhân vật hoặc vật cản. Một hình vuông 2D khác với `Cube`, là một đối tượng hình khối 3D.

### Mục đích sử dụng

Tạo đối tượng có thể nhìn thấy ngay để làm quen với quy trình:

```text
Tạo đối tượng
→ Chọn đối tượng
→ Chỉnh thông số
→ Xem kết quả
```

### Thao tác

Tùy phiên bản Unity và package 2D đang dùng, menu thường có dạng:

```text
GameObject → 2D Object → Sprites → Square
```

Nếu menu khác, tìm mục tạo `Square` trong nhóm đối tượng 2D của phiên bản đang sử dụng.

Sau khi tạo:

1. Đổi tên thành `Player`.
2. Chọn `Player` trong Hierarchy.
3. Tìm `Transform` trong Inspector.
4. Đặt Position về `(0, 0, 0)`.
5. Tìm `Sprite Renderer`.
6. Chọn một màu dễ nhận biết.

### Ví dụ

Thiết lập:

| Thông số | Giá trị |
| --- | --- |
| Name | `Player` |
| Position | `(0, 0, 0)` |
| Scale | `(1, 1, 1)` |
| Color | Xanh lá |

**Kết quả mong đợi:**

- Hierarchy có GameObject `Player`.
- Scene view hiển thị hình vuông màu xanh lá.
- Game view hiển thị hình vuông nếu nó nằm trong vùng nhìn của camera.

### Khi nào dùng?

Khi cần tạo nhanh hình đại diện để thử bố cục trước khi có hình ảnh chính thức.

## 8. Transform: nhận biết vị trí, góc xoay và tỉ lệ

### Lý thuyết

`Transform` mô tả cách đối tượng được đặt trong không gian qua ba nhóm thông số:

| Thông số | Ý nghĩa |
| --- | --- |
| **Position** | Vị trí |
| **Rotation** | Góc xoay |
| **Scale** | Tỉ lệ |

Ở buổi này chỉ cần nhận biết và thử thay đổi các giá trị. Hệ tọa độ, trục và cách di chuyển bằng code sẽ học kỹ hơn ở buổi 7.

### Mục đích sử dụng

Bố trí và điều chỉnh hình dạng hiển thị của đối tượng trong Scene.

### Thao tác

```text
Chọn đối tượng
→ Inspector
→ Transform
→ Thay đổi Position, Rotation hoặc Scale
```

### Ví dụ 1 — Thay đổi vị trí

Với `Player` không có đối tượng cha, đổi:

```text
Position: (0, 0, 0)
```

thành:

```text
Position: (2, 0, 0)
```

**Kết quả:** Đối tượng dịch sang phía chiều dương của trục X.

### Ví dụ 2 — Thay đổi tỉ lệ

Đổi:

```text
Scale: (1, 1, 1)
```

thành:

```text
Scale: (2, 1, 1)
```

**Kết quả:** Hình vuông được kéo rộng theo chiều X, trở thành hình chữ nhật trên mặt phẳng 2D.

### Ví dụ 3 — Thay đổi góc xoay

Đặt:

```text
Rotation: (0, 0, 45)
```

**Kết quả:** Hình vuông xoay 45 độ quanh trục Z.

### Khi nào dùng?

Khi cần đặt nhân vật, xoay vật cản hoặc điều chỉnh tỉ lệ hiển thị.

## 9. Play Mode và lưu thay đổi

### Lý thuyết

Unity có hai trạng thái làm việc cần phân biệt:

| Trạng thái | Công việc chính |
| --- | --- |
| **Edit Mode** | Chỉnh sửa và chuẩn bị nội dung |
| **Play Mode** | Chạy thử trò chơi trong Editor |

Các thay đổi trực tiếp trên GameObject trong Scene khi đang Play thường được hoàn tác khi dừng Play.

Không nên hiểu điều này là mọi thay đổi trong lúc Play đều được hoàn tác. Chỉnh sửa code hoặc một số Asset vẫn có thể được giữ lại.

### Mục đích sử dụng

Chạy thử để quan sát kết quả và phát hiện vấn đề trước khi tiếp tục chỉnh sửa.

### Thao tác

```text
Lưu Scene
→ Nhấn Play
→ Quan sát Game và Console
→ Nhấn Play lần nữa để dừng
```

Dùng `Ctrl + S` để lưu Scene đang chỉnh sửa. Với Scene chưa được lưu, Unity sẽ yêu cầu chọn tên và vị trí lưu.

### Ví dụ

1. Trong Edit Mode, đặt `Player` tại `(0, 0, 0)`.
2. Lưu Scene.
3. Nhấn Play.
4. Trong Play Mode, đổi Position của `Player` thành `(3, 0, 0)`.
5. Dừng Play.

**Kết quả:** Position của đối tượng trong Scene trở về giá trị trước khi chạy, tức `(0, 0, 0)`.

Nếu muốn lưu vị trí mới, hãy chỉnh lại trong Edit Mode rồi lưu Scene.

### Khi nào dùng?

Dùng Play Mode mỗi khi cần kiểm tra hành vi hoặc hình ảnh của trò chơi. Luôn quan sát trạng thái Play trước khi chỉnh nội dung muốn giữ lâu dài.

**Kiểm tra nhanh:** Em đổi màu nhân vật trong Play Mode, sau đó dừng chạy thì màu trở lại như cũ. Em cần làm gì để giữ màu mới?

## 10. Package và Package Manager

### Lý thuyết

**Package** là một gói cung cấp chức năng, công cụ hoặc tài nguyên cho project Unity.

**Package Manager** là cửa sổ để xem và quản lý những package này.

Ví dụ, một project có thể sử dụng package hỗ trợ Sprite 2D, giao diện hoặc hệ thống nhập điều khiển.

### Mục đích sử dụng

- Xem project đang dùng những package nào.
- Đọc thông tin và phiên bản package.
- Thêm công cụ cần thiết cho project.
- Cập nhật hoặc gỡ package khi có yêu cầu phù hợp.

Package Manager cung cấp các thao tác xem, cài đặt, cập nhật và gỡ package. Vị trí menu có thể khác giữa các phiên bản Unity. [Unity — Package Manager](https://docs.unity.com/en-us/engine/6000.0/manual/packages-list/upm-ui-window/upm-ui)

### Thao tác

Trong nhiều phiên bản Unity:

```text
Window → Package Manager
```

Một số phiên bản mới đặt cửa sổ này trong:

```text
Window → Package Management → Package Manager
```

Trong cửa sổ, làm quen với hai nguồn thường gặp:

| Mục | Ý nghĩa |
| --- | --- |
| **In Project** | Các package đang có trong project |
| **Unity Registry** | Các package có thể tìm từ registry của Unity |

### Ví dụ

1. Mở Package Manager.
2. Chọn `In Project`.
3. Tìm một package có trong project.
4. Chọn package.
5. Đọc tên, mô tả và phiên bản.

**Kết quả:** Biết được project đang sử dụng package nào và package đó cung cấp chức năng gì.

Buổi đầu chỉ cần đọc và nhận biết. Việc cài thêm hoặc đổi phiên bản package nên gắn với nhu cầu cụ thể của project.

### Khi nào dùng?

Khi cần kiểm tra công cụ đã có trong project hoặc bổ sung chức năng được cung cấp qua package.

## Thực hành cuối buổi — Tạo Scene giới thiệu người chơi

**Thời gian gợi ý: 15–20 phút.**

**Mục tiêu:** Tự sử dụng Project, Hierarchy, Inspector, Scene và Game để tạo một bố cục đơn giản.

### Yêu cầu

1. Tạo và lưu một Scene tên `Buoi6_Practice` trong thư mục phù hợp của `Assets`.
2. Tạo một Empty GameObject tên `Environment`.
3. Tạo một hình vuông 2D tên `Player`, đặt màu xanh lá.
4. Tạo hai hình vuông 2D tên `Wall_01` và `Wall_02`, đặt màu khác Player.
5. Đưa hai đối tượng tường làm con của `Environment` trong Hierarchy.
6. Bố trí để Player và hai tường đều xuất hiện trong Game view.
7. Chạy thử rồi dừng Play.
8. Kiểm tra Console và lưu Scene.

### Gợi ý

- Dùng Hierarchy để chọn và tổ chức đối tượng.
- Dùng Inspector để thay tên, màu và thông số.
- Dùng Scene để quan sát bố cục.
- Dùng Game để kiểm tra hình ảnh qua camera.
- Nếu nhìn thấy đối tượng trong Scene nhưng không thấy trong Game, kiểm tra vị trí của nó so với vùng nhìn của camera.

### Tự kiểm tra

- `Player` đang có những Component nào?
- Vì sao `Environment` có trong Hierarchy nhưng không có hình ảnh riêng trong Game?
- File Scene vừa lưu nằm trong Project hay Hierarchy?
- Khi chọn `Wall_01`, cửa sổ nào cho phép xem và chỉnh thông số của nó?
