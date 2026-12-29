# Buổi 10 — UI và HUD trong Unity

Buổi này dùng **uGUI** trong Unity 6.3. Các scene từ `01` đến `09` trong `Assets/Buoi10UI/Scenes` dùng nền trung tính và các thành phần cần thiết để quan sát từng khái niệm. Scene `00_ForestUIWorkshop` dùng lại Ninja Frog và táo của buổi 9 để ghép các phần đã học. [Pixel Adventure của Pixel Frog](https://pixelfrog-assets.itch.io/pixel-adventure-1)

## 1. Canvas — UI nằm ở đâu?

### Đọc Canvas trong Inspector

Canvas quyết định UI được vẽ ở đâu. Cùng một nhãn TextMeshPro có thể nằm cố định trên màn hình hoặc tồn tại như một vật thể trong scene, tùy vào Canvas chứa nó.

| Thông số | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| **Render Mode → Screen Space – Overlay** | Vẽ UI trực tiếp trên màn hình, không cần gán camera. | HUD, menu tạm dừng và các nút luôn bám màn hình. |
| **Render Mode → Screen Space – Camera** | Vẽ UI trên một mặt phẳng trước camera đã gán. | Khi giao diện cần được vẽ qua một camera cụ thể. |
| **Render Mode → World Space** | Biến Canvas thành một mặt phẳng trong scene. Position, Rotation và Scale của nó ảnh hưởng cách nhìn thấy từ camera. | Tên trên đầu nhân vật hoặc nút trên một bảng trong thế giới game. |
| **Render Camera** | Camera dùng để vẽ Canvas ở chế độ Screen Space – Camera. | Gán camera mà màn hình đang dùng để hiển thị giao diện. |
| **Plane Distance** | Khoảng cách từ Render Camera đến mặt phẳng UI. | Chỉnh vị trí mặt phẳng khi kết hợp UI với vật thể trước camera. Giá trị cần nằm trong vùng camera có thể vẽ. |
| **Event Camera** | Camera dùng để xác định vị trí con trỏ trên Canvas World Space. | Gán khi người chơi cần bấm nút hoặc tương tác với UI World Space. |
| **Sort Order / Order in Layer** | Điều chỉnh lớp nào được vẽ phía trên trong cùng ngữ cảnh sắp xếp. Tên trường thay đổi theo Render Mode. | Để hộp thoại phủ HUD. Trong cùng một Canvas, UI con xuất hiện sau trong Hierarchy thường vẽ lên trên UI đứng trước. |
| **Sorting Layer** | Nhóm thứ tự vẽ của Canvas ở các chế độ có trường này. | Khi cần sắp xếp một nhóm UI so với các đối tượng dùng sorting layer. |
| **Target Display / Pixel Perfect** | Target Display chọn màn hình đích khi trường này có mặt. Pixel Perfect giúp căn nét UI theo pixel trong chế độ hỗ trợ. | Target Display hữu ích khi xuất nhiều màn hình. Pixel Perfect hữu ích với giao diện pixel art. |

![Inspector của Overlay Canvas với Screen Space – Overlay, Sort Order và Target Display](images/inspector-01-canvas-overlay.png)

*Overlay Canvas vẽ trực tiếp lên màn hình. Có thể chọn Target Display mà không cần gán Render Camera.*

![Inspector của Camera Canvas với Render Mode, Render Camera và Plane Distance](images/inspector-01-canvas-camera.png)

*Camera Canvas dùng Screen Space – Camera. Render Camera trỏ vào Main Camera, còn Plane Distance đặt khoảng cách tới mặt phẳng UI.*

![Inspector của World Space Canvas với Event Camera](images/inspector-01-canvas-world-space.png)

*Ở chế độ World Space, trường Event Camera phục vụ việc xác định thao tác con trỏ trên Canvas.*

**Ví dụ ngay trên Canvas.** Trong `01_Canvas`, chọn `World Space Canvas` và kéo sang phải trong Scene View. Chữ **World Space** đi theo object. Chọn `Camera Canvas` để xem camera được gán và `Overlay Canvas` để thấy chế độ này dùng được mà không cần ô Render Camera. [Unity Manual — Canvas](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/class-Canvas.html)

### Đọc Canvas Scaler trong Inspector

| Thông số | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| **UI Scale Mode** | **Constant Pixel Size** dùng kích thước theo pixel với Scale Factor. **Scale With Screen Size** đổi tỉ lệ theo kích thước cửa sổ. **Constant Physical Size** dựa vào DPI để giữ kích thước vật lý. | Chọn **Scale With Screen Size** cho giao diện game cần chạy ở nhiều độ phân giải. Dùng Constant Physical Size khi có yêu cầu theo kích thước vật lý và biết DPI thiết bị. |
| **Reference Resolution** | Kích thước làm mốc để thiết kế bố cục. | Ví dụ buổi này dùng `1280 × 720` làm mốc bố trí UI. |
| **Screen Match Mode** | **Match Width Or Height** chọn cách cân theo chiều rộng và chiều cao. **Expand** mở rộng vùng bố cục khi khác tỉ lệ, còn **Shrink** thu vùng bố cục theo chiều cần thiết. | Dùng Match Width Or Height khi muốn chủ động chọn chiều ưu tiên. |
| **Match** | `0` ưu tiên chiều rộng, `1` ưu tiên chiều cao, `0.5` cân bằng giữa hai chiều. | Dùng khi Screen Match Mode là **Match Width Or Height**. |
| **Reference Pixels Per Unit** | Mốc so sánh với Pixels Per Unit của sprite khi đưa sprite vào UI. | Quan tâm khi nhiều sprite cần nhất quán về kích thước gốc và cách vẽ. |

![Inspector Canvas Scaler với Reference Resolution 1280 × 720 và Match 0.5](images/inspector-01-canvas-scaler.png)

*Canvas Scaler của scene dùng Scale With Screen Size với độ phân giải tham chiếu 1280 × 720.*

**Ví dụ ngay trên Canvas Scaler.** Mở `02_RectTransform`, chuyển Game View sang `4:3` rồi thử **Match = 0** và **Match = 1** trên Canvas. So sánh kích thước chữ ở hai lần thử. Anchor của các nhãn vẫn giữ nhiệm vụ bám góc, còn Canvas Scaler thay đổi tỉ lệ hiển thị. [Unity Manual — Canvas Scaler](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-CanvasScaler.html)

![Ba nhãn của ba Canvas trong Game View](images/scene-01-canvas.png)

*Hai nhãn phía trên bám theo màn hình. Nhãn World Space ở giữa nằm trong scene và di chuyển khi đổi vị trí của Canvas trong Scene View.*

## 2. Rect Transform — Anchor, Pivot và Stretch

### Đọc Rect Transform trong Inspector

**Rect Transform** mô tả vị trí và kích thước hình chữ nhật của một UI như Text, Image hoặc Button. **Anchor** chọn mốc trên object cha. **Pivot** chọn điểm trên chính UI. Khi hai Anchor trùng nhau, **Position** cho biết Pivot lệch khỏi mốc Anchor bao nhiêu.

![Inspector của nhãn Top Left với Anchor ở góc trái trên và Pivot ở tâm](images/scene-02-rect-transform-inspector.png)

#### Anchor — UI bám vào đâu trên object cha?

`Anchors Min` và `Anchors Max` dùng tọa độ theo tỉ lệ của Rect Transform cha. Trên trục X, `0` là mép trái và `1` là mép phải. Trên trục Y, `0` là mép dưới và `1` là mép trên.

| Giá trị Anchor | Vị trí trên object cha |
| --- | --- |
| `(0, 0)` | Góc trái dưới |
| `(0, 1)` | Góc trái trên |
| `(0.5, 0.5)` | Tâm |
| `(1, 1)` | Góc phải trên |

Trong ảnh, **Min = Max = `(0, 1)`** nên nhãn dùng góc trái trên của object cha làm mốc. Nếu cha là Canvas phủ màn hình thì mốc đó là góc màn hình. Nếu cha là một Panel, mốc đó là góc của Panel. Khi đổi Game View từ `16:9` sang `4:3`, nhãn vẫn bám góc vì Unity lấy lại điểm mốc từ kích thước mới của object cha.

#### Pivot và Position — Unity đặt điểm nào của UI tại vị trí đó?

Pivot `(0.5, 0.5)` nằm ở tâm, `(0, 1)` nằm ở góc trái trên và `(0, 0.5)` nằm giữa mép trái của UI. Pivot cũng là điểm mà UI xoay hoặc đổi Scale quanh nó.

Trong ví dụ hai Anchor trùng nhau, **Pos X** và **Pos Y** là độ lệch từ Anchor đến Pivot. X dương đi sang phải, Y dương đi lên.

| Thông số trong ảnh | Ý nghĩa |
| --- | --- |
| `Pos X = 98` | Tâm UI nằm bên phải Anchor 98 đơn vị |
| `Pos Y = -37` | Tâm UI nằm thấp hơn Anchor 37 đơn vị |
| `Width = 160` | Hình chữ nhật rộng 160 đơn vị |
| `Height = 36` | Hình chữ nhật cao 36 đơn vị |

Vì Pivot ở tâm, khoảng cách từ mép trái UI tới mép trái của cha là `98 - 160 / 2 = 18` đơn vị. Khoảng cách từ mép trên UI tới mép trên của cha là `37 - 36 / 2 = 19` đơn vị. Cũng có thể đặt cả Anchor và Pivot tại góc trái trên `(0, 1)`, rồi nhập `Pos X = 18` và `Pos Y = -19` để có cùng bố cục. Lúc này hai giá trị Position thể hiện trực tiếp khoảng lệch của góc trái trên.

#### Stretch — Khi nào UI đổi kích thước theo object cha?

Anchor hoạt động riêng trên mỗi trục. Khi Min và Max trùng nhau trên một trục, UI có một điểm mốc trên trục đó. Khi Min và Max khác nhau, UI có thể giãn giữa hai mốc.

**Ví dụ.** Đặt `Anchor Min = (0, 0)` và `Anchor Max = (1, 0)` để làm một thanh bám đáy và giãn theo chiều ngang.

- Trên trục X, Anchor bám mép trái và mép phải. Inspector hiện **Left** và **Right** để chỉnh hai lề.
- Trên trục Y, cả hai Anchor đều bám đáy. Inspector vẫn hiển thị **Pos Y** và **Height**.

Nếu hai lề đều bằng `30`, cha rộng `600` thì thanh rộng `540`. Khi cha thu còn `400`, thanh rộng `340` và hai lề vẫn bằng `30`.

#### Rotation, Scale và Canvas Scaler

- **Rotation Z** xoay UI trong mặt phẳng màn hình quanh Pivot. Đặt `Z = 15` để nhãn xoay 15 độ.
- **Scale X** đổi chiều rộng hiển thị quanh Pivot. Nếu `Width = 160` và `Scale X = 2`, Width trong Inspector vẫn là `160` nhưng UI hiển thị rộng gấp đôi. Với Pivot X bằng `0`, thanh giãn từ mép trái. Với Pivot X bằng `0.5`, thanh giãn về cả hai phía.
- **Pos Z** là độ lệch theo chiều sâu. Với UI của ví dụ **Screen Space – Overlay**, có thể để `0`.
- **Canvas Scaler** điều chỉnh tỉ lệ hiển thị của Canvas. Trong chế độ **Scale With Screen Size**, `Width = 160` là 160 đơn vị bố cục. Số pixel hiển thị phụ thuộc tỉ lệ Canvas ở kích thước màn hình hiện tại.

**Kiểm tra nhanh.** Trong ảnh, giữ nguyên Anchor và Pivot rồi tăng Width từ `160` lên `200`. Tâm có di chuyển không?

**Đáp án.** Tâm giữ nguyên. Hình chữ nhật rộng thêm `40`, gồm `20` mỗi phía. Mép trái đang cách mép cha `18` nên sẽ vượt ra ngoài mép cha `2` đơn vị.

**Ví dụ — `02_RectTransform`.** Đổi Game View từ **16:9** sang **4:3**. Hai nhãn **Top Left** và **Top Right** bám hai góc, còn thanh **Stretch** ở đáy đổi chiều rộng. Chọn `Left pivot sample` và tăng **Scale X** từ `1` lên `2` để thấy thanh giãn từ mép trái. Sau đó đặt lại Scale X về `1`, đổi **Pivot X** từ `0` sang `0.5` rồi tăng Scale X lần nữa để xem thanh giãn quanh tâm. Canvas dùng **Scale With Screen Size** với độ phân giải tham chiếu **1280 × 720**.

| Game View 16:9 | Game View 4:3 |
| --- | --- |
| ![Anchor và Stretch ở tỉ lệ 16:9](images/scene-02-rect-transform-16x9.png) | ![Anchor và Stretch ở tỉ lệ 4:3](images/scene-02-rect-transform-4x3.png) |

*Đổi tỉ lệ để quan sát hai nhãn vẫn bám góc và thanh Stretch luôn chừa lề ở hai mép. Thanh trắng ở giữa dùng để thử đổi Pivot và Scale X.*

## 3. Image — Làm thanh HP

### Đọc Image trong Inspector

Image vẽ một sprite trong vùng Rect Transform. Có thể dùng sprite để hiện icon, vẽ nền hoặc tạo phần đầy của thanh máu.

| Thông số | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| **Source Image** | Sprite được vẽ. Kích thước hiển thị do Rect Transform quyết định. | Gán icon, ảnh nút hoặc sprite dùng để vẽ thanh máu. |
| **Color** | Màu nhân lên sprite. Trắng giữ màu gốc của sprite. Kênh A điều chỉnh độ trong suốt. | Giữ trắng cho ví dụ này. Giảm A khi muốn làm Image mờ. |
| **Material** | Material dùng khi vẽ Image. | Để mặc định với Image thông thường. Gán material khi cần shader UI riêng. |
| **Image Type** | **Simple** vẽ sprite thông thường. **Sliced** giữ viền nhờ border đã thiết lập trong Sprite Editor. **Tiled** lặp sprite. **Filled** vẽ một phần của ảnh. | Simple cho icon, Sliced cho nền co giãn, Tiled cho nền lặp và Filled cho thanh máu hoặc hồi chiêu. |
| **Preserve Aspect / Set Native Size** | Preserve Aspect giữ tỉ lệ gốc khi vẽ. Set Native Size đặt lại Rect Transform theo kích thước tự nhiên của sprite. Các tùy chọn xuất hiện tùy loại Image. | Giữ tỉ lệ để quả táo không bị kéo dẹt. Dùng kích thước gốc để bắt đầu bố trí một icon. |
| **Fill Method** | Cách phần ảnh lộ ra. **Horizontal** theo chiều ngang, **Vertical** theo chiều dọc và **Radial** theo góc. | Horizontal cho thanh HP. Radial 360 cho biểu tượng hồi chiêu hình tròn. |
| **Fill Origin / Clockwise** | Origin chọn phía bắt đầu. Clockwise chọn chiều quét khi dùng kiểu Radial. | Chọn **Left** để thanh HP giữ phần đầy từ trái sang phải. |
| **Fill Amount** | Tỉ lệ hiển thị từ `0` đến `1`. `0.5` là một nửa, `1` là toàn bộ. | Gán `(float)hp / maxHp` để nối lượng máu với hình hiển thị. |
| **Raycast Target / Raycast Padding** | Raycast Target cho phép Image tham gia nhận diện con trỏ. Raycast Padding điều chỉnh vùng kiểm tra quanh hình chữ nhật. | Bật cho ảnh nhận thao tác của nút. Tắt trên phần đầy của thanh HP khi nó chỉ hiển thị. |
| **Maskable** | Cho phép phần hiển thị của Image bị cắt bởi UI Mask của cha. | Dùng khi Image nằm trong vùng cuộn hoặc khung có mặt nạ. |

![Inspector của HP Fill, gồm Source Image, Image Type, Fill Method, Fill Origin và Fill Amount](images/inspector-03-image.png)

*HP Fill dùng ảnh kiểu Filled. Thử kéo Fill Amount ngay trong Inspector trước khi chạy scene.*

**Ví dụ trong `03_Image`.** Trước khi bấm Play, chọn `HP Fill`, giữ **Type = Filled**, **Method = Horizontal**, **Origin = Left** và thử Fill Amount `1 → 0.5 → 0`. Thanh xám `HP Background` vẫn giữ chiều dài ban đầu. Sau đó bấm Play để script đặt lại HP đầy. Bấm **Take hit** hai lần để thấy code đưa Fill Amount về `0.5`, rồi thử **Refill**. [Unity Manual — Image](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-Image.html)

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class HealthBarExample : MonoBehaviour
{
    [SerializeField] private Image fill;
    [SerializeField] private TMP_Text label;
    private const int MaxHp = 100;
    private int hp = MaxHp;

    private void Start() => ShowHealth();

    public void TakeHit()
    {
        hp = Mathf.Max(0, hp - 25);
        ShowHealth();
    }

    public void Refill()
    {
        hp = MaxHp;
        ShowHealth();
    }

    private void ShowHealth()
    {
        fill.fillAmount = (float)hp / MaxHp;
        label.text = $"{hp} / {MaxHp}";
    }
}
```

**Kết quả.** Bấm Take hit hai lần, HP từ `100/100` xuống `50/100` và thanh còn một nửa. Ép `hp` sang `float` trước phép chia để giữ phần thập phân.

![Thanh Image còn một nửa sau hai lần bấm Take hit](images/scene-03-image.png)

*Hai lần bấm Take hit làm HP từ 100 xuống 50. Phần trắng của thanh dài bằng một nửa phần nền vì Fill Amount bằng 0,5.*

## 4. TextMesh Pro — Đếm táo

### Đọc TextMeshPro trong Inspector

Tạo chữ trong Canvas bằng **UI → Text - TextMeshPro**. Component dùng cho trường hợp này là `TextMeshProUGUI`. Code có thể dùng kiểu `TMP_Text` để đổi chuỗi hiển thị. Nếu Unity hỏi khi dùng TMP lần đầu, chọn **Import TMP Essential Resources**.

| Thông số | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| **Text Input** | Chuỗi đang hiển thị. Khi script gán `text` trong Play Mode, giá trị hiển thị đổi theo script. | Nhập tiêu đề cố định hoặc đặt giá trị ban đầu như `0`. |
| **Font Asset / Material Preset** | Font Asset cung cấp các ký tự. Material Preset là kiểu vật liệu của font, có thể chứa viền hoặc hiệu ứng chữ. | Dùng font có đủ ký tự tiếng Việt khi viết giao diện tiếng Việt. Chọn preset mặc định cho nhãn đếm. |
| **Font Style / Font Size** | Style cung cấp kiểu như đậm hoặc nghiêng. Size là cỡ chữ trong UI. | Chữ số trong HUD cần dễ đọc ở khoảng cách người chơi thường nhìn. |
| **Auto Size / Min / Max** | Tự tìm cỡ chữ phù hợp với khung trong giới hạn đã đặt. | Có thể dùng cho nội dung dài ngắn thay đổi. Dùng cỡ cố định để các ô số cùng hàng không đổi cỡ khi thêm chữ số. |
| **Vertex Color / Color Gradient** | Màu chữ và tùy chọn chuyển màu giữa các góc ký tự. | Giữ màu trắng của scene mẫu để tập trung vào nội dung đang thay đổi. |
| **Alignment** | Căn chữ ngang và dọc bên trong Rect Transform. | Căn giữa cho bộ đếm độc lập. Căn phải nếu muốn hàng đơn vị của nhiều số nằm thẳng nhau. |
| **Spacing Options / Margins** | Spacing Options chỉnh khoảng cách chữ, từ, dòng hoặc đoạn. Margins tạo khoảng cách từ chữ tới các mép của vùng hiển thị. | Dùng để giữ chữ cách mép nút hoặc làm đoạn hướng dẫn dễ đọc. |
| **Wrapping / Overflow** | Wrapping điều khiển việc xuống dòng. Overflow quyết định cách xử lý khi chữ không vừa khung, chẳng hạn **Ellipsis** hiện dấu ba chấm. | Cho phép xuống dòng với hướng dẫn dài. Dùng một dòng cho bộ đếm ngắn. |
| **Rich Text / Raycast Target** | Rich Text cho phép thẻ như `<b>`. Raycast Target cho phép phần chữ tham gia nhận diện con trỏ. | Dùng Rich Text nếu cần nhấn mạnh vài từ. Tắt Raycast Target cho nhãn chỉ để đọc. |

![Inspector TextMeshPro của Fruit Count với ô nhập chữ, font, cỡ chữ và căn lề](images/inspector-04-textmesh-pro.png)

*Fruit Count có nội dung ban đầu là 0. Có thể thử cỡ chữ và cách căn lề tại đây trước khi để script cập nhật số.*

**Ví dụ trong `04_TextMeshPro`.** Chọn `Fruit Count` trước Play. Đổi **Text Input** và **Alignment** để xem chữ đổi nội dung và vị trí bên trong cùng một khung. Khi bấm Play, script đặt lại giá trị `0`. Bấm **Collect apple** ba lần để thấy `TMP_Text.text` đổi thành `3`. [Unity Manual — TextMeshPro UI](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.2/manual/TMPObjectUIText.html)

```csharp
using TMPro;
using UnityEngine;

public class FruitTextExample : MonoBehaviour
{
    [SerializeField] private TMP_Text fruitText;
    private int fruit;

    private void Start() => ShowFruit();

    public void Collect()
    {
        fruit++;
        ShowFruit();
    }

    private void ShowFruit()
    {
        fruitText.text = fruit.ToString();
    }
}
```

![TextMeshPro hiện số 1 sau khi bấm Collect apple](images/scene-04-textmeshpro.png)

*Mỗi lần bấm Collect apple, script tăng biến đếm rồi đổi nội dung ô TextMeshPro. Ảnh chụp sau lần bấm đầu tiên.*

## 5. Button — Gọi hàm từ On Click

### Đọc Button trong Inspector

Button gọi sự kiện `onClick` khi người dùng bấm hợp lệ. Một Button thường có Image để vẽ nền và một object con để hiện chữ. Component Button xử lý việc chọn, bấm và gọi hàm.

| Thông số | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| **Interactable** | Cho phép Button nhận thao tác kích hoạt. Khi tắt, nút có thể vẫn hiện trên màn hình. | Tắt nút Confirm khi người dùng chưa chọn mục cần thiết. |
| **Transition** | Cách nút đổi hình thức theo trạng thái. **None** giữ nguyên, **Color Tint** đổi màu, **Sprite Swap** đổi sprite và **Animation** dùng Animator. | Color Tint mặc định đủ để thấy đang trỏ vào hoặc nhấn nút. Animation dùng khi cần hiệu ứng riêng. |
| **Target Graphic** | Image hoặc Graphic mà hiệu ứng Transition tác động lên. | Thường kéo Image nền của chính nút vào đây. |
| **Normal / Highlighted / Pressed / Selected / Disabled Color** | Màu khi bình thường, được trỏ vào, đang nhấn, đang được chọn và bị vô hiệu hóa. | Để người dùng nhận ra nút đang được bàn phím chọn hoặc không thể bấm. |
| **Color Multiplier / Fade Duration** | Hệ số của màu và thời gian chuyển màu trong Color Tint. | Giữ giá trị mặc định trong bài cơ bản. |
| **Navigation** | Cách chuyển vùng chọn giữa các nút. **Automatic** để Unity tìm nút theo hướng, **Horizontal** hoặc **Vertical** giới hạn hướng, **Explicit** gán từng hướng, **None** bỏ điều hướng giữa các control. | Dùng Explicit khi bố cục cần thứ tự điều hướng rõ ràng. |
| **On Click ()** | Danh sách hàm được gọi. Mỗi dòng chọn một object nhận sự kiện và một hàm trên object đó. | Nối hành động cố định như mở menu. Khi cần nối lúc chạy, dùng `button.onClick.AddListener(...)`. |

![Inspector của nút Inspector, có Interactable, Transition, Navigation và sự kiện ToggleApple](images/inspector-05-button.png)

*On Click () của nút Inspector trỏ đến hàm ToggleApple trên Canvas.*

**Ví dụ trong `05_Button`.** Chọn nút **Inspector** và xem `FruitButtonExample.ToggleApple` trong **On Click ()**. Sau đó chọn nút **C#**. Danh sách On Click của nút này trống vì script trên Canvas dùng **Button From Code** để đăng ký. Bấm **Inspector** để ẩn táo và **C#** để hiện lại. Thử tắt **Interactable** trên một nút trong Play Mode và bấm lại. Mỗi nút chỉ cần đăng ký hàm theo một cách để một lần bấm chỉ đảo trạng thái một lần. [Unity Manual — Button](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-Button.html)

```csharp
using UnityEngine;
using UnityEngine.UI;

public class FruitButtonExample : MonoBehaviour
{
    [SerializeField] private GameObject apple;
    [SerializeField] private Button buttonFromCode;

    private void OnEnable()
    {
        if (buttonFromCode != null)
            buttonFromCode.onClick.AddListener(ToggleApple);
    }

    private void OnDisable()
    {
        if (buttonFromCode != null)
            buttonFromCode.onClick.RemoveListener(ToggleApple);
    }

    public void ToggleApple()
    {
        apple.SetActive(!apple.activeSelf);
    }
}
```

**Kết quả.** Bấm **Inspector** để ẩn táo, rồi bấm **C#** để hiện táo trở lại. Quan sát `Apple sprite` trong Hierarchy. Cả hai nút đều gọi cùng một hàm.

![Hai nút Inspector và C# cùng điều khiển một quả táo](images/scene-05-button.png)

*Bấm Inspector để ẩn quả táo, rồi bấm C# để hiện lại. Hai nút gọi cùng một hàm bằng hai cách đăng ký sự kiện.*

## 6. Slider — Chỉnh âm lượng tiếng thử

### Đọc Slider trong Inspector

Slider cho người dùng chọn một số trong một khoảng. Cần tách **giá trị hiện tại** khỏi **hình biểu diễn vị trí núm**. Script nhận số đó rồi quyết định dùng nó cho âm lượng, độ nhạy hoặc một thiết lập khác.

| Thông số | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| **Min Value / Max Value** | Hai đầu của khoảng giá trị. | Dùng `0–1` cho âm lượng AudioSource, hoặc `1–5` khi cần chọn một mức nguyên. |
| **Value** | Giá trị hiện tại của Slider. Vị trí giữa thanh biểu diễn nửa khoảng từ Min tới Max. | Với `0–1`, giữa thanh là `0.5`. Với `0–100`, giữa thanh là `50`. |
| **Whole Numbers** | Giới hạn Value ở số nguyên. | Bật để chọn cấp độ nguyên. Tắt cho âm lượng `0–1` để chọn được giá trị giữa hai đầu. |
| **Direction** | Hướng giá trị tăng. Có thể đặt trái sang phải, phải sang trái, dưới lên hoặc trên xuống. | Left To Right cho âm lượng ngang. Bottom To Top cho thanh dọc. |
| **Fill Rect** | Rect Transform của phần được tô theo giá trị hiện tại. | Gán phần Fill nếu muốn thanh thể hiện trực quan tỉ lệ đã chọn. |
| **Handle Rect** | Rect Transform của núm kéo. | Gán núm để nhìn và kéo vị trí hiện tại. |
| **Interactable / Transition / Target Graphic / Navigation** | Các thiết lập thao tác, phản hồi hình ảnh và điều hướng tương tự Button. | Ví dụ Target Graphic thường trỏ vào ảnh của núm để núm đổi trạng thái khi được chọn. |
| **On Value Changed (Single)** | Gọi listener khi giá trị đổi và có thể truyền giá trị `float` mới qua lựa chọn động. | Nối với hàm cập nhật âm lượng, nhãn phần trăm hoặc áp dụng thay đổi tức thì. |

![Inspector của Volume Slider với Min 0, Max 1, Whole Numbers tắt và Value 0.65](images/inspector-06-slider.png)

*Volume Slider cho phép chọn giá trị lẻ. Script đăng ký listener lúc chạy nên danh sách On Value Changed trong Inspector để trống.*

**Ví dụ trong `06_Slider`.** Chọn `Volume Slider` để xem `Min = 0`, `Max = 1` và `Value = 0.65`. Trong Play Mode, kéo tới giữa rồi bấm **Test sound**. Script `VolumeSlider` lấy khoảng `0.5`, đặt vào `AudioSource.volume` và đổi chữ thành khoảng `50%`. Tạm bật **Whole Numbers** trong Play Mode để thấy với khoảng `0–1` chỉ còn hai giá trị. Scene đăng ký listener trong code, vì vậy **On Value Changed** có thể trống trong Inspector. [Unity Manual — Slider](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-Slider.html)

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class VolumeSlider : MonoBehaviour
{
    [SerializeField] private Slider slider;
    [SerializeField] private TMP_Text valueText;
    [SerializeField] private AudioSource previewSound;

    private void OnEnable()
    {
        slider.onValueChanged.AddListener(SetVolume);
        SetVolume(slider.value);
    }

    private void OnDisable()
    {
        slider.onValueChanged.RemoveListener(SetVolume);
    }

    private void SetVolume(float value)
    {
        previewSound.volume = value;
        valueText.text = $"{Mathf.RoundToInt(value * 100f)}%";
    }

    public void PlayPreview()
    {
        previewSound.Play();
    }
}
```

**Kết quả.** Kéo từ `65%` xuống `0%` rồi bấm Test sound. Ở mức 0, AudioSource vẫn phát nhưng âm lượng bằng 0. Thử tăng lên `100%` và bấm lại.

![Slider âm lượng ở mức 35 phần trăm](images/scene-06-slider.png)

*Trong ảnh, Value là 0,35. Cùng một giá trị đặt âm lượng AudioSource và cập nhật chữ thành 35%. Nút Test sound dùng để nghe thử mức đó.*

## 7. Raycast Target — Lớp nào nhận thao tác bấm?

### Theo dõi thao tác bấm trong Inspector

EventSystem nhận thao tác con trỏ qua input module. Graphic Raycaster trên Canvas tìm các Graphic tại điểm bấm. Graphic bật **Raycast Target** có thể xuất hiện trong kết quả và một Graphic nằm trước nút có thể che nút dù trong suốt.

| Vị trí trong Inspector | Thông số | Khi nào dùng |
| --- | --- | --- |
| **Image hoặc TextMeshPro** | **Raycast Target** cho phép Graphic tham gia kiểm tra điểm bấm. **Raycast Padding** mở rộng hoặc thu hẹp vùng kiểm tra từ Rect Transform. | Bật trên bề mặt nhận tương tác. Tắt trên chữ, icon và ảnh chỉ để hiển thị. |
| **Image → Color** | Kênh A điều khiển độ trong suốt nhìn thấy. | Đặt A bằng `0` khi cần một vùng trong suốt. Nếu vùng ấy cũng cần cho thao tác đi xuyên qua thì tắt Raycast Target. |
| **Graphic Raycaster → Ignore Reversed Graphics** | Bỏ qua Graphic quay mặt ra xa hướng raycast khi bật. | Hữu ích với UI World Space có thể xoay. |
| **Graphic Raycaster → Blocking Objects / Blocking Mask** | Chọn collider 2D hoặc 3D và layer có thể che tia ở chế độ Canvas tương ứng. | Dùng khi vật thể trong scene cần che tương tác với UI. Ví dụ lớp phủ trong bài chỉ dùng UI Graphic. |
| **EventSystem → First Selected** | Chọn UI nhận vùng chọn ban đầu nếu thiết lập. | Dùng khi menu hỗ trợ điều hướng bằng bàn phím hoặc tay cầm. |
| **EventSystem → Send Navigation Events / Drag Threshold** | Cho phép sự kiện điều hướng và đặt số pixel tối thiểu để bắt đầu kéo. | Cần khi thiết kế menu có điều hướng hoặc UI kéo thả. |

![Inspector của ảnh phủ trong suốt vẫn bật Raycast Target](images/inspector-07-raycast-target.png)

*Cover raycast target có màu trong suốt nhưng vẫn bật Raycast Target và có thể chặn nút bên dưới.*

![Inspector của Graphic Raycaster trên Canvas](images/inspector-07-graphic-raycaster.png)

*Graphic Raycaster tìm các Graphic dưới con trỏ. Blocking Objects đặt ở None trong scene này.*

![Inspector của EventSystem với điều hướng và ngưỡng kéo](images/inspector-07-event-system.png)

*EventSystem có các thiết lập điều hướng và ngưỡng kéo. First Selected đang để trống vì demo được thử bằng chuột.*

**Ví dụ trong `07_RaycastTarget`.** Chọn `Cover raycast target` và đối chiếu hai trường **Color** và **Raycast Target**. Lúc mới Play, ảnh trong suốt vẫn bật Raycast Target nên bấm **Test click** không tăng bộ đếm. Bấm **Toggle blocker** để trạng thái thành OFF rồi bấm **Test click**. Số đổi thành `1` dù ảnh vẫn trong suốt. [Unity Manual — Graphic Raycaster](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-GraphicRaycaster.html)

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class RaycastExample : MonoBehaviour
{
    [SerializeField] private Image cover;
    [SerializeField] private TMP_Text status;

    public void ToggleRaycast()
    {
        cover.raycastTarget = !cover.raycastTarget;
        status.text = cover.raycastTarget ? "Raycast Target: ON" : "Raycast Target: OFF";
    }
}
```

![Raycast Target tắt và nút Test click đã đếm được một lần bấm](images/scene-07-raycast-target.png)

*Khi chuyển sang OFF, Image trong suốt thôi chặn thao tác. Bấm Test click một lần và bộ đếm tăng từ 0 lên 1.*

## 8. HUD — Ghép máu, giáp, điểm và wave

### Đọc các trường HUD trong Inspector

HUD là cách tổ chức UI để người chơi xem thông tin trong lúc chơi. Scene này dùng Image để hiện tỉ lệ và TextMeshPro để hiện số chính xác. Component `ForestHud` trên Canvas giữ dữ liệu và gọi `RefreshHud()` sau mỗi thay đổi.

| Thông số trên Canvas | Gán gì | Khi nào dùng |
| --- | --- | --- |
| **Hp Fill** | Image `HP Fill` có **Type = Filled**. Code gán `hp / MaxHp` sau khi đổi sang số thực. | Cần nhìn nhanh lượng máu còn lại qua độ dài thanh. |
| **Shield Fill** | Image `Shield Fill` có **Type = Filled**. Code gán `shield / MaxShield`. | Cần thấy giáp còn bao nhiêu trước khi sát thương trừ vào HP. |
| **Hp Text / Shield Text** | Hai ô TMP hiện dạng `hiện tại / tối đa`. | Hiện giá trị cụ thể ngay cạnh thanh. |
| **Score Text / Wave Text** | Hai ô TMP hiện điểm và số đợt hiện tại. | Hiện giá trị thay đổi theo hành động của người chơi hoặc tiến trình màn. |
| **Button → On Click ()** | **Take hit** gọi `TakeHit()`, **Collect fruit** gọi `Collect()` và **Next wave** gọi `NextWave()`. | Các nút giả lập sự kiện để thử HUD. Trong game, cùng các hàm có thể được gọi từ va chạm, thu thập hoặc hệ thống đợt. |
| **Rect Transform → Anchors** | HP và giáp bám góc trái trên. Điểm và đợt bám góc phải trên. | Giữ vị trí quen thuộc khi người chơi đổi kích thước cửa sổ. |

`MaxHp = 100`, `MaxShield = 40` và các biến dữ liệu của ví dụ nằm trong code. Inspector của `ForestHud` hiện sáu trường tham chiếu có `[SerializeField]` để nối đúng phần hiển thị.

![Inspector của Forest Hud với hai tham chiếu Image và bốn tham chiếu TextMeshPro](images/inspector-08-forest-hud.png)

*Hai trường Fill nhận Image. Bốn trường Text nhận ô TMP hiển thị HP, giáp, điểm và đợt.*

**Ví dụ trong `08_ForestHUD`.** Bấm **Take hit** một lần. Giáp từ `40` còn `15`, còn HP vẫn `100`. Bấm thêm lần nữa. Giáp về `0` và HP còn `90`. Sau đó bấm **Collect fruit** và **Next wave** để kiểm tra điểm và đợt cập nhật ở góc phải.

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class ForestHud : MonoBehaviour
{
    [SerializeField] private Image hpFill;
    [SerializeField] private Image shieldFill;
    [SerializeField] private TMP_Text hpText;
    [SerializeField] private TMP_Text shieldText;
    [SerializeField] private TMP_Text scoreText;
    [SerializeField] private TMP_Text waveText;

    private const int MaxHp = 100;
    private const int MaxShield = 40;
    private int hp = MaxHp;
    private int shield = MaxShield;
    private int score;
    private int wave = 1;

    private void Start() => RefreshHud();

    public void TakeHit()
    {
        const int damage = 25;
        int absorbed = Mathf.Min(shield, damage);
        shield -= absorbed;
        hp = Mathf.Max(0, hp - (damage - absorbed));
        RefreshHud();
    }

    public void Collect()
    {
        score += 10;
        RefreshHud();
    }

    public void NextWave()
    {
        wave++;
        RefreshHud();
    }

    private void RefreshHud()
    {
        hpFill.fillAmount = (float)hp / MaxHp;
        shieldFill.fillAmount = (float)shield / MaxShield;
        hpText.text = $"{hp} / {MaxHp}";
        shieldText.text = $"{shield} / {MaxShield}";
        scoreText.text = score.ToString();
        waveText.text = wave.ToString();
    }
}
```

**Kết quả.** Một đòn trừ 25 giáp trước. Sau hai lần bấm Take hit, giáp bằng 0 và HP còn 90. Thu một quả cho 10 điểm. Next wave tăng số đợt thêm 1.

![HUD sau hai lần nhận đòn, một lần nhặt táo và chuyển đợt](images/forest-hud.png)

*Ảnh chụp sau hai lần bấm Take hit, một lần Collect fruit và một lần Next wave. HUD hiển thị HP 90/100, giáp 0/40, điểm 10 và đợt 2.*

## 9. Canvas Group — Mở và đóng bảng hướng dẫn

### Đọc Canvas Group trong Inspector

Canvas Group điều khiển một nhóm UI từ object cha. Có thể đổi độ trong suốt, khả năng bấm và việc chặn con trỏ của nhiều phần tử cùng lúc.

| Thông số | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| **Alpha** | Độ đậm của cả nhóm từ `0` đến `1`. `0` trong suốt, `1` giữ độ đậm gốc. Độ đậm còn chịu ảnh hưởng của Graphic và các nhóm liên quan phía trên. | Tạo hiệu ứng hiện hoặc mờ dần của menu. |
| **Interactable** | Cho phép các control bên trong như Button và Slider nhận tương tác. | Tắt khi đóng bảng hoặc khi bảng đang chờ xử lý. |
| **Blocks Raycasts** | Khi bật, các Graphic phù hợp trong nhóm có thể chặn thao tác tới UI phía dưới. Khi tắt, tia UI bỏ qua nhóm. | Bật khi một hộp thoại cần che nút bên dưới. Tắt sau khi đóng để người dùng bấm lại được. |
| **Ignore Parent Groups** | Cho phép nhóm được xét độc lập với thiết lập tương tác và lọc raycast của các Canvas Group cha. | Dùng khi có chủ đích cho nhóm con xử lý riêng. Giữ tắt trong ví dụ để theo nhóm cha. |
| **PanelFade → Fade Speed** | Tốc độ đổi Alpha của script đi kèm. Ví dụ đặt `5`, nên đi hết khoảng `0–1` trong khoảng `0.2` giây. | Giảm để quan sát hiệu ứng lâu hơn. Script dùng `Time.unscaledDeltaTime` nên hiệu ứng vẫn chạy lúc game tạm dừng. |

| Trạng thái trong scene | Alpha | Interactable | Blocks Raycasts |
| --- | --- | --- | --- |
| Đã đóng | `0` | Tắt | Tắt |
| Bắt đầu mở | Tăng dần tới `1` | Bật | Bật |
| Bắt đầu đóng | Giảm dần tới `0` | Tắt | Tắt |

![Inspector của Help panel group với Alpha, Interactable, Blocks Raycasts và Fade Speed](images/inspector-09-canvas-group.png)

*Ảnh chụp các giá trị đã lưu trong Edit Mode. Khi vào Play Mode, PanelFade đặt Alpha về 0 và tắt tương tác cho tới khi bấm Open guide.*

**Ví dụ trong `09_CanvasGroup`.** Chọn `Help panel group` trong Play Mode. Bấm **Open guide** để quan sát cả nhóm hiện lên, rồi bấm **Close**. Hai ô tương tác tắt ngay khi bảng bắt đầu mờ. Bấm lại **Open guide** để thấy nút phía dưới đã nhận thao tác. Có thể giảm **Fade Speed** trong Play Mode để dễ nhìn Alpha thay đổi. [Unity Manual — Canvas Group](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/class-CanvasGroup.html)

```csharp
using UnityEngine;

[RequireComponent(typeof(CanvasGroup))]
public class PanelFade : MonoBehaviour
{
    [SerializeField] private float fadeSpeed = 5f;
    private CanvasGroup group;
    private bool visible;

    private void Awake()
    {
        group = GetComponent<CanvasGroup>();
        group.alpha = 0f;
        SetVisible(false);
    }

    private void Update()
    {
        float target = visible ? 1f : 0f;
        group.alpha = Mathf.MoveTowards(group.alpha, target, fadeSpeed * Time.unscaledDeltaTime);
    }

    public void Show() => SetVisible(true);
    public void Hide() => SetVisible(false);

    private void SetVisible(bool value)
    {
        visible = value;
        group.interactable = value;
        group.blocksRaycasts = value;
    }
}
```

**Kết quả.** Bảng hướng dẫn hiện dần khi mở. Lúc bắt đầu đóng, nhóm thôi chặn thao tác bấm và alpha giảm từ từ. `Time.unscaledDeltaTime` giúp hiệu ứng vẫn chạy khi game đang tạm dừng.

![Bảng CanvasGroup đang mở với nút Close](images/scene-09-canvas-group.png)

*Khi bảng mở, nút Close nhận thao tác. Bấm Close để xem bảng mờ dần và nút Open guide bên dưới nhận lại thao tác.*

## Thực hành có hướng dẫn — Menu, HUD và âm lượng

Dành **35–45 phút** cho bài này. Mỗi bước đi theo cùng một trình tự. Giải thích component dùng để làm gì, tạo UI trong Hierarchy, nối trường hoặc sự kiện trong Inspector, rồi bấm Play để kiểm tra một hành vi. Có thể chiếu scene mẫu trong một phút trước khi dựng cùng lớp.

**Chuẩn bị.** Mở `Assets/Buoi9Examples/Scenes/05_AnimatorController.unity`, chọn **File → Save As** để làm bài trên một bản sao. Scene này đã có Ninja Frog, sàn và các bục để chạy nhảy. Bản hoàn chỉnh nằm ở `Assets/Buoi10UI/Scenes/00_ForestUIWorkshop.unity`.

### Bước 1 — Dựng menu và kiểm tra nút (10 phút)

**Mục đích.** Canvas chứa UI trên màn hình. EventSystem và Graphic Raycaster giúp Unity xác định nút đang nhận thao tác. `Button.onClick` cho phép nối thao tác bấm với phương thức của một component.

1. Tạo **Canvas** với **Screen Space – Overlay**. Trong **Canvas Scaler**, chọn **Scale With Screen Size**, Reference Resolution **1280 × 720**, Match **0.5**. Kiểm tra Hierarchy có một **EventSystem**.
2. Tạo ba nhóm dưới Canvas. Dùng **Panel** cho menu và cài đặt, cùng một **Rect Transform** kéo giãn toàn Canvas cho HUD. Đặt một Panel con ở giữa mỗi bảng để chứa nút và nội dung.
3. Tạo object `Workshop Controller` bên ngoài Canvas. Gắn `ForestWorkshopFlow`. Kéo ba nhóm UI vào **Menu**, **Hud**, **Settings**. Kéo Player có `ExampleAnimatorPlayer` vào **Player**, rồi kéo chữ TMP con của nút Play vào **Play Label**.
4. Trong **On Click ()**, kéo `Workshop Controller` vào từng nút và chọn phương thức theo bảng. Tắt sẵn HUD và Settings trong Hierarchy để kiểm tra bố cục menu.

| Nút | Vị trí | Phương thức |
| --- | --- | --- |
| Play | Menu | `ForestWorkshopFlow.Play()` |
| Settings | Menu | `ForestWorkshopFlow.OpenSettings()` |
| Pause | HUD | `ForestWorkshopFlow.Pause()` |
| Back | Cài đặt | `ForestWorkshopFlow.BackToMenu()` |

**Code mẫu — `ForestWorkshopFlow.cs`**

```csharp
using TMPro;
using UnityEngine;

public class ForestWorkshopFlow : MonoBehaviour
{
    [SerializeField] private GameObject menu;
    [SerializeField] private GameObject hud;
    [SerializeField] private GameObject settings;
    [SerializeField] private ExampleAnimatorPlayer player;
    [SerializeField] private TMP_Text playLabel;

    private void Start() => Pause();

    public void Play()
    {
        menu.SetActive(false);
        settings.SetActive(false);
        hud.SetActive(true);
        player.enabled = true;
        Time.timeScale = 1f;
        playLabel.text = "Resume";
    }

    public void Pause()
    {
        player.enabled = false;
        Time.timeScale = 0f;
        hud.SetActive(false);
        settings.SetActive(false);
        menu.SetActive(true);
    }

    public void OpenSettings()
    {
        menu.SetActive(false);
        settings.SetActive(true);
    }

    public void BackToMenu()
    {
        settings.SetActive(false);
        menu.SetActive(true);
    }

    private void OnDisable() => Time.timeScale = 1f;
}
```

**Kiểm tra.** Khi vào Play Mode, menu hiện và Ninja Frog đứng yên. Bấm **Play** rồi dùng **A/D** để chạy và **Space** để nhảy. Bấm **Pause** để mở lại menu. Nút **Resume** dùng cùng hàm `Play()` để tiếp tục ngay trong scene.

### Bước 2 — Nối HUD với gameplay (12 phút)

**Mục đích.** TextMeshPro chỉ hiển thị số. Khi Player chạm táo, trigger gọi `Collect()` trong `FruitTextExample` ở mục 4 để tăng số và cập nhật chữ.

1. Trong HUD, đặt biểu tượng táo hoặc nhãn **APPLES** và một **Text – TextMeshPro** ở góc trái trên. Đặt **Pause** ở góc phải trên. Dùng Anchor tương ứng, rồi thử đổi tỉ lệ Game View.
2. Gắn `FruitTextExample` vào `Workshop Controller`. Kéo ô số TMP vào trường **Fruit Text**.
3. Tạo object táo bằng sprite buổi 9. Thêm **Circle Collider 2D**, bật **Is Trigger**, gắn `WorkshopApple` rồi kéo `Workshop Controller` vào trường **Counter**. Có thể nhân bản thành ba quả. Player của scene đã có Collider 2D và Rigidbody 2D.

**Code mẫu — `WorkshopApple.cs`**

```csharp
using UnityEngine;

public class WorkshopApple : MonoBehaviour
{
    [SerializeField] private FruitTextExample counter;
    private bool collected;

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (collected || !other.TryGetComponent<ExampleAnimatorPlayer>(out _))
            return;

        collected = true;
        counter.Collect();
        gameObject.SetActive(false);
    }
}
```

**Kiểm tra.** Ban đầu HUD hiện 0. Chạm quả thứ nhất, quả biến mất và HUD hiện 1. Mở menu rồi bấm **Resume**, số táo vẫn giữ nguyên.

### Bước 3 — Dựng bảng âm lượng (10 phút)

**Mục đích.** Slider cung cấp giá trị từ 0 đến 1. Script dùng cùng giá trị để chỉnh `AudioSource.volume` và đổi chữ sang phần trăm.

1. Trong bảng cài đặt, tạo **Slider**, một ô TMP cho phần trăm, nút **Test sound** và nút **Back**. Đặt Slider từ **0** đến **1**, bỏ **Whole Numbers**.
2. Thêm **Audio Source** vào `Workshop Controller`, gán hiệu ứng âm thanh ngắn và tắt **Play On Awake**. Gắn `VolumeSlider` ở mục 6 vào bảng cài đặt rồi gán **Slider**, **Value Text**, **Preview Sound** trong Inspector.
3. Nối **Test sound** với `VolumeSlider.PlayPreview()`. Script `VolumeSlider` đã đăng ký sự kiện đổi giá trị trong `OnEnable()`.

**Kiểm tra.** Mở **Settings** từ menu, kéo thanh đến khoảng 25% rồi bấm **Test sound**. Chữ phần trăm cập nhật trong lúc game tạm dừng. Bấm **Back**, mở Settings lần nữa và kiểm tra thanh vẫn giữ giá trị.

**Câu hỏi chốt.** Khi Ninja Frog chạm táo, object nào phát hiện va chạm và component nào đổi chữ trên HUD? Nếu nút **Pause** hiện đúng vị trí nhưng bấm không chạy, em sẽ kiểm tra mục nào trên Button trước?

![Menu của scene thực hành UI](images/workshop-menu.png)

![HUD sau khi Ninja Frog nhặt được một quả táo](images/workshop-hud.png)


![Bảng cài đặt âm lượng của scene thực hành tổng hợp](images/workshop-settings.png)

*Bảng Settings dùng lại Slider từ mục 6. Có thể chỉnh âm lượng và bấm Test sound trong khi gameplay đang tạm dừng.*

## Thực hành cuối buổi — UI cho màn vượt rừng

Dùng art buổi 9 để làm HUD đếm táo và một nút mở bảng hướng dẫn. Đặt số táo ở góc trên, bảng hướng dẫn ở giữa, và làm hiệu ứng đóng mở bằng CanvasGroup. Tự thử ở hai tỉ lệ màn hình. Kiểm tra khi bảng tắt, các nút phía dưới nhận thao tác bấm.
