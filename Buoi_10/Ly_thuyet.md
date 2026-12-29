# Buổi 10 — UI và HUD trong Unity

Buổi này dùng **uGUI** trong Unity 6.3. Các scene từ `01` đến `09` trong `Assets/Buoi10UI/Scenes` dùng nền trung tính và các thành phần cần thiết để quan sát từng khái niệm. Scene `00_ForestUIWorkshop` dùng lại Ninja Frog và táo của buổi 9 để ghép các phần đã học. [Pixel Adventure của Pixel Frog](https://pixelfrog-assets.itch.io/pixel-adventure-1)

## 1. Canvas — UI nằm ở đâu?

**Lý thuyết.** Canvas xác định nơi Unity vẽ UI. **Screen Space – Overlay** bám theo màn hình. **Screen Space – Camera** được vẽ trên mặt phẳng trước camera đã gán. **World Space** là một object trong scene và có thể đi theo nhân vật. [Unity Scripting API — RenderMode](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/RenderMode.html)

**Ví dụ — `01_Canvas`.** Chọn lần lượt `Overlay Canvas`, `Camera Canvas` và `World Space Canvas` rồi xem **Render Mode** trong Inspector. `Camera Canvas` có **Render Camera** và **Plane Distance**. Thử kéo `World Space Canvas` sang bên trong Scene View. Nhãn **World Space** di chuyển theo object, còn hai nhãn trên màn hình vẫn ở vị trí đã đặt.

**Khi nào dùng.** Overlay cho HUD, Camera cho giao diện được vẽ qua một camera cụ thể, World Space cho nhãn trên nhân vật hoặc vật thể.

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

**Lý thuyết.** **Source Image** là sprite dùng để vẽ. **Color** tô màu sprite. Với **Image Type = Filled**, `fillAmount` là phần ảnh được hiển thị, từ 0 đến 1.

**Ví dụ — `03_Image`.** Trước khi bấm Play, chọn `HP Fill` trong Hierarchy. Xem sprite đang gán ở **Source Image** và giữ **Color** ở trắng. Với **Image Type = Filled**, **Fill Method = Horizontal**, thử đổi **Fill Amount** từ `1` xuống `0.5` để thấy phần ảnh còn một nửa. `HP Background` là thanh xám giúp nhìn được chiều dài ban đầu.

**Khi nào dùng.** Dùng Image để hiển thị sprite. Khi làm thanh máu, gán `fillAmount = HP hiện tại / HP tối đa`. Trong Play Mode, **Take hit** giảm HP và **Refill** hồi đầy. Script gắn trên Canvas và nhận hai trường **Fill** và **Label**.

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

**Lý thuyết.** Trong Canvas, chọn **UI → Text - TextMeshPro** để tạo chữ. Khi project mới thiếu tài nguyên, dùng **Import TMP Essential Resources** trong hộp thoại của Unity. Thuộc tính `TMP_Text.text` nhận chuỗi. Dùng `ToString()` để hiển thị một số nguyên.

**Ví dụ — `04_TextMeshPro`.** Chọn `Fruit Count` trong Hierarchy để xem **Text Input** và **Font Size** trong Inspector. Trên Canvas, `FruitTextExample` nhận ô **Fruit Text**. Bấm **Collect apple** ba lần trong Play Mode để xem `TMP_Text.text` đổi từ `0` lên `3`.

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

**Lý thuyết.** Button phát sự kiện `onClick` khi người dùng bấm. Có thể kéo object có script vào danh sách **On Click()** trong Inspector, hoặc đăng ký một phương thức bằng `button.onClick.AddListener(ToggleApple)` trong C#. Nếu dùng listener bằng code trong `OnEnable`, gỡ listener tương ứng trong `OnDisable`. Mỗi hành động chỉ cần nối theo một cách.

**Ví dụ — `05_Button`.** Hai nút đều ẩn hoặc hiện cùng một quả táo. Chọn nút **Inspector** và xem mục **On Click()** đã gán `FruitButtonExample.ToggleApple`. Chọn nút **C#** và xem danh sách **On Click()** để trống. Nút này được kéo vào ô **Button From Code** của `FruitButtonExample` trên Canvas. Script dùng `AddListener` để nối hàm khi chạy.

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

**Lý thuyết.** **Min Value** là giá trị ở đầu thanh, **Max Value** là giá trị ở cuối thanh, còn **Value** là giá trị hiện tại. `onValueChanged` phát sự kiện khi Value thay đổi. Với âm lượng, đặt khoảng `0–1` và tắt **Whole Numbers** để chọn được giá trị lẻ.

**Ví dụ — `06_Slider`.** Chọn `Volume Slider` trong Inspector. Quan sát **Min Value = 0**, **Max Value = 1**, **Value = 0.65**. Bấm Play rồi kéo thanh tới giữa. Value bằng khoảng `0.5` và chữ hiện khoảng `50%`. Canvas có `VolumeSlider` với tham chiếu tới Slider, nhãn phần trăm và AudioSource. Nút **Test sound** gọi `PlayPreview()` để nghe thử.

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

**Lý thuyết.** Graphic bật **Raycast Target** có thể được `GraphicRaycaster` phát hiện dưới con trỏ. Nếu có một Image nằm trước Button, Image đó có thể chặn nút dù nó trong suốt.

**Ví dụ — `07_RaycastTarget`.** Một Image trong suốt tên `Cover raycast target` nằm trên nút **Test click**. Khi dòng trạng thái hiện **Raycast Target: ON**, bấm **Test click** và quan sát số lượt bấm giữ nguyên. Bấm **Toggle blocker** để tắt thuộc tính **Raycast Target** của Image, rồi bấm **Test click** lần nữa. Số tăng lên nhờ `FruitTextExample` từ mục 4.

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

**Khi nào dùng.** Giữ Raycast Target trên ảnh nhận bấm của Button. Tắt trên hình trang trí và text khi chúng chỉ để hiển thị.

![Raycast Target tắt và nút Test click đã đếm được một lần bấm](images/scene-07-raycast-target.png)

*Khi chuyển sang OFF, Image trong suốt thôi chặn thao tác. Bấm Test click một lần và bộ đếm tăng từ 0 lên 1.*

## 8. HUD — Ghép máu, giáp, điểm và wave

**Lý thuyết.** HUD gom các thông tin cần xem trong lúc chơi. Tách dữ liệu như `hp`, `shield`, `score` và `wave` khỏi phần hiển thị. Mỗi lần dữ liệu thay đổi, gọi một hàm cập nhật toàn bộ vùng HUD liên quan.

**Ví dụ — `08_ForestHUD`.** Góc trên trái có thanh **HP** và **Shield**. Góc trên phải có **Score** và **Wave**. Ba nút ở đáy giả lập sự kiện trong game để quan sát HUD. Chọn Canvas để xem `ForestHud` nhận hai Image và bốn ô TMP trong Inspector.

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

**Lý thuyết.** **Alpha** đổi độ trong suốt của cả nhóm. **Interactable** cho phép hoặc ngăn tương tác với các UI bên trong. **Blocks Raycasts** quyết định nhóm có chặn con trỏ hay không. Nhóm có alpha bằng 0 vẫn có thể chặn thao tác nếu quên tắt Blocks Raycasts.

**Ví dụ — `09_CanvasGroup`.** Chọn `Help panel group` trong Inspector lúc đang Play. Bấm **Open guide** để bảng hiện dần, rồi bấm **Close** và quan sát ba trường **Alpha**, **Interactable** và **Blocks Raycasts**. Bảng nằm ngay trên nút mở để học viên thử bấm nút lần nữa sau khi đóng. Object tiếp tục hoạt động để `Update()` chạy hiệu ứng.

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
