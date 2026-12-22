# Buổi 9 — Prefab, Animation và tính điểm trong Unity

Trong “Hành trình vượt rừng”, các quả táo và quái nấm được đặt từ Prefab, đạn xuất hiện khi người chơi bắn, còn Ninja Frog đổi hoạt ảnh theo trạng thái di chuyển. Buổi này dùng những tình huống đó để học cách tạo đối tượng dùng lại, điều khiển hoạt ảnh và phản ứng khi điểm thay đổi. Ví dụ tính điểm dùng Console để quan sát kết quả.

## 1. Prefab — Tạo mẫu đối tượng dùng lại

**Lý thuyết và mục đích.** Prefab Asset là mẫu lưu trong cửa sổ Project. Khi kéo mẫu vào scene, Unity tạo một Prefab Instance có liên kết với mẫu gốc. Chỉnh mẫu gốc sẽ cập nhật các instance ở những thuộc tính chưa bị ghi đè. Mỗi instance vẫn có thể có vị trí và cấu hình riêng.

| Thao tác | Cách làm và kết quả |
|---|---|
| Tạo Prefab | Tạo `Mushroom` có sprite, collider và script, rồi kéo từ Hierarchy vào thư mục `Prefabs`. Kéo asset trở lại scene để có thêm quái. |
| Chỉnh mẫu | Nhấp đúp Prefab trong Project để vào Prefab Mode. Sửa sprite hoặc component ở đây nếu muốn những quái dùng chung mẫu nhận cấu hình mới. |
| Ghi đè trên một instance | Chọn một quái trong scene và đổi giá trị HP. Giá trị riêng này gọi là **override**. Trong mục **Overrides**, dùng **Revert** để lấy lại giá trị từ mẫu hoặc **Apply** khi muốn đưa thay đổi lên mẫu. |
| Tạo Prefab Variant | Bấm chuột phải Prefab trong Project và chọn **Create → Prefab Variant**. Đặt tên `StrongMushroom`, rồi chỉnh HP hoặc màu trong Prefab Mode. Variant tiếp tục nhận thay đổi từ mẫu gốc ở các thuộc tính chưa bị ghi đè. |
| Unpack | Bấm chuột phải instance trong Hierarchy và chọn **Prefab → Unpack** để tách liên kết với mẫu hiện tại. **Unpack Completely** tách cả liên kết Prefab lồng bên trong và liên kết mẫu gốc đối với Variant. |

**Ví dụ.** Quái thường có 2 HP, quái mạnh có 4 HP. Tạo Prefab Variant cho quái mạnh rồi đổi kích thước collider trên mẫu gốc. Kết quả là cả hai loại dùng collider mới nếu Variant chưa ghi đè thuộc tính đó, còn quái mạnh vẫn có 4 HP. Dùng Unpack khi cần biến một instance thành đối tượng riêng để chỉnh độc lập. [Unity Manual — Prefab Variants](https://docs.unity3d.com/6000.3/Documentation/Manual/PrefabVariants.html)

## 2. Instantiate — Sinh đối tượng khi game đang chạy

**Lý thuyết và mục đích.** `Instantiate(mau, viTri, gocXoay)` tạo một bản sao ở vị trí và góc xoay cho trước, rồi trả về bản sao vừa tạo. Dùng khi một đối tượng chỉ nên xuất hiện lúc có hành động, ví dụ viên đạn xuất hiện lúc bắn.

**Ví dụ.** Gắn `ExampleShooter.cs` vào Player, kéo Prefab đạn vào ô **Projectile Prefab** và một GameObject con đứng trước nhân vật vào ô **Fire Point**. Gọi `Shoot()` từ đoạn xử lý phím bắn của buổi 8.

```csharp
using UnityEngine;

public class ExampleShooter : MonoBehaviour
{
    [SerializeField] private GameObject projectilePrefab;
    [SerializeField] private Transform firePoint;

    public void Shoot()
    {
        Instantiate(projectilePrefab, firePoint.position, firePoint.rotation);
    }
}
```

**Kết quả.** Mỗi lần gọi `Shoot()`, một viên đạn xuất hiện tại `FirePoint`. Nếu chỉ viết đoạn trên thì viên đạn mới xuất hiện, còn vận tốc được thiết lập ở script đạn trong mục sau. Khi nhân vật quay trái, hãy cập nhật cả vị trí lẫn góc xoay của `FirePoint`. Chỉ đổi `SpriteRenderer.flipX` sẽ lật hình nhân vật nhưng không xoay điểm bắn.

## 3. Destroy — Hủy đối tượng sau khi sử dụng

**Lý thuyết và mục đích.** `Destroy(gameObject)` yêu cầu Unity hủy GameObject và các component của nó. `Destroy(gameObject, delay)` hẹn hủy sau một số giây tính theo thời gian game. Với `Time.timeScale = 0`, thời gian chờ này tạm dừng. Có thể dùng cho đạn hết hạn, vật phẩm đã nhặt hoặc quái bị hạ. [Unity Scripting API — Object.Destroy](https://docs.unity3d.com/6000.3/Documentation/ScriptReference/Object.Destroy.html)

**Ví dụ.** Gắn `ExampleProjectile.cs` lên Prefab đạn có `Rigidbody2D` và Collider 2D bật **Is Trigger**. Đặt **Gravity Scale** bằng 0. Đoạn mẫu chỉ xử lý đạn gặp Tilemap.

```csharp
using UnityEngine;
using UnityEngine.Tilemaps;

[RequireComponent(typeof(Rigidbody2D))]
public class ExampleProjectile : MonoBehaviour
{
    [SerializeField] private float speed = 10f;

    private void Start()
    {
        Rigidbody2D body = GetComponent<Rigidbody2D>();
        body.linearVelocity = (Vector2)transform.right * speed;
        Destroy(gameObject, 2f);
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.TryGetComponent<TilemapCollider2D>(out _))
            Destroy(gameObject);
    }
}
```

**Kết quả.** Đạn bay theo trục X cục bộ của đối tượng. Nếu đạn gặp collider của Tilemap, nó biến mất khi Unity xử lý yêu cầu hủy. Nếu bay hụt, nó tự biến mất sau 2 giây. Khi mở rộng để gây sát thương, dùng một cờ như `hasHit` để chặn việc cùng một viên đạn xử lý nhiều collider trước khi bị hủy.

## 4. Animation Clip — Tạo hoạt ảnh từ các khung hình

**Lý thuyết và mục đích.** Animation Clip lưu giá trị thay đổi theo thời gian. Với nhân vật 2D, mỗi khung có thể đổi thuộc tính **Sprite** của `SpriteRenderer`. Clip có thể phát lặp như `Idle`, `Run` hoặc phát một lần như `Hit`.

### 4.1. Thực hành từ Art/Run.png đến FrogRun.anim

Trong demo, **`Art/Run.png` là file ảnh gốc**, còn **`Animations/FrogRun.anim` là clip tạo trong Unity**. File PNG này chứa 12 hình chạy của Ninja Frog xếp trên một hàng. Sau khi cắt ảnh, ta đưa các sprite vào timeline để clip biết cần hiển thị hình nào ở mỗi thời điểm. [Pixel Adventure của Pixel Frog trên itch.io](https://pixelfrog-assets.itch.io/pixel-adventure-1)

![Cửa sổ Project có ảnh Run trong Art và clip FrogRun trong Animations](images/animation-art-and-clip.png)

**Bước 1. Import ảnh Run.png.**

1. Nếu làm từ đầu, giải nén bộ Pixel Adventure, lấy ảnh trong `Main Characters/Ninja Frog/Run (32x32).png` rồi kéo vào thư mục `Art` trong Project. Trong demo, file này đã được đặt tên là `Run.png`.
2. Chọn ảnh trong Project. Chỉnh Inspector theo bảng rồi nhấn **Apply**.

| Thông số | Giá trị ví dụ | Tác dụng |
|---|---|---|
| **Texture Type** | `Sprite (2D and UI)` | Dùng ảnh cho nhân vật 2D. |
| **Sprite Mode** | `Multiple` | Cho phép lấy nhiều sprite từ cùng một file PNG. |
| **Pixels Per Unit** | `32` | Với giá trị ví dụ này, 32 px tương ứng 1 Unity unit. Nếu đang ghép vào game có PPU khác, dùng PPU phù hợp với tỉ lệ của nhân vật trong game. |
| **Filter Mode** | `Point (no filter)` | Giữ đường nét pixel rõ khi phóng to. |

**Bước 2. Cắt ảnh thành từng sprite.**

1. Trong Inspector, mở **Sprite Editor** rồi chọn **Slice**.
2. Chọn **Grid By Cell Size**. Nhập **X = 32**, **Y = 32**, giữ **Offset** và **Padding** ở `0` cho ảnh này, đặt Pivot là **Center**.
3. Nhấn **Slice**, rồi nhấn **Apply** trong Sprite Editor. Về Project và bấm mũi tên cạnh `Run.png` để xem các sprite con.

**Kết quả.** Ảnh `384 × 32 px` cho 12 sprite `32 × 32 px`, theo thứ tự từ trái sang phải. Nếu chưa có nút **Sprite Editor**, kiểm tra package **2D Sprite** trong Package Manager. [Unity Manual — Sprite Editor](https://docs.unity3d.com/6000.3/Documentation/Manual/SpriteEditor.html)

![Spritesheet Run gốc của Ninja Frog với 12 khung hình chạy](images/ninja-frog-run-sheet.png)

**Bước 3. Tạo GameObject và lưu clip.**

1. Kéo **sprite con đầu tiên** từ Project vào Scene để tạo GameObject có `SpriteRenderer`. Đổi tên thành `Ninja Frog`. Nếu đã có Player, chọn GameObject có `SpriteRenderer` mà bạn muốn animate.
2. Chọn GameObject, mở **Window → Animation → Animation**, rồi nhấn **Create**. Lưu clip vào `Animations/FrogRun.anim`.
3. Nếu Player đã có clip, mở danh sách tên clip ở góc trên trái cửa sổ Animation, chọn **Create New Clip…** rồi lưu `FrogRun.anim`. Nếu đang dùng chính scene demo và đã có clip tên này, mở clip sẵn để xem hoặc lưu bản thực hành thành `FrogRun_Practice.anim`.

**Bước 4. Đưa 12 sprite lên timeline.**

1. Trong Project, mở rộng ảnh `Run.png`, chọn từ sprite đầu đến sprite cuối bằng **Shift**. Kiểm tra thứ tự theo dãy chạy trước khi kéo.
2. Trong Animation Window, chọn clip `FrogRun`, đặt thanh thời gian ở đầu clip, rồi kéo **12 sprite con** vào vùng timeline. Unity tạo các keyframe trên hàng **Sprite Renderer → Sprite**. Mỗi keyframe ghi lại sprite được hiển thị ở thời điểm đó.
3. Nếu muốn phát **20 hình mỗi giây**, đặt **Samples = 20** và kiểm tra 12 keyframe nằm trên 12 mốc frame liên tiếp. Nếu chúng bị thưa, chỉnh lại khoảng cách keyframe. Có thể kéo thanh thời gian từ đầu đến cuối để kiểm tra từng hình trước khi phát.

**Bước 5. Bật lặp và kiểm tra.**

1. Chọn `FrogRun.anim` trong Project và bật **Loop Time** trong Inspector.
2. Quay lại Animation Window và nhấn nút **Play** của cửa sổ này để xem trước. Khi chạy game, clip phát khi Animator đi vào state có **Motion = FrogRun**. Nếu muốn thử ngay trong scene trống, dùng `FrogRun` làm state mặc định để **Entry** trỏ tới nó.
3. Khi thử xong Run, có thể làm tương tự với `Idle.png → FrogIdle.anim`. Với clip phản ứng như `Hit`, tắt **Loop Time** để clip phát một lần.

**Kết quả mong đợi.** Nhân vật chạy tại chỗ, các hình đổi theo thứ tự và clip lặp. Nếu chỉ thấy một hình, hãy kiểm tra hàng **Sprite Renderer → Sprite** có đủ keyframe. Nếu preview phát được mà Play Mode vẫn đứng yên, kiểm tra component **Animator**, Controller và **Motion** của state đang sáng trong Animator.

### 4.2. Nếu art chỉ có một hình

Một sprite đơn vẫn có thể tạo clip bằng cách animate thuộc tính khác. Ví dụ, để tạo hiệu ứng quả táo nảy nhẹ, kéo sprite táo vào Scene, tạo clip `AppleBounce.anim` rồi thêm hàng **Transform → Local Position** trong Animation Window. Đặt **Y = vị trí ban đầu** ở giây `0`, **Y = vị trí ban đầu + 0.2** ở giây `0.3`, rồi đưa **Y** về vị trí ban đầu ở giây `0.6`. Bật **Loop Time** nếu muốn táo nảy liên tục. Khi xem trước, hình quả táo giữ nguyên còn vị trí thay đổi theo keyframe.

## 5. Animator Controller — State, Transition và Parameter

**Lý thuyết và mục đích.** Component `Animator` dùng một **Animator Controller** để quyết định đang phát hoạt ảnh nào. **State** là trạng thái hiện tại, ví dụ `Idle`. **Transition** là đường chuyển trạng thái, ví dụ từ `Idle` sang `Run`. **Parameter** giữ dữ liệu để Animator đánh giá điều kiện trên đường chuyển. [Unity Manual — Animation Parameters](https://docs.unity3d.com/6000.3/Documentation/Manual/AnimationParameters.html)

| Parameter | Dùng khi nào | Ví dụ |
|---|---|---|
| `float` | Một giá trị có độ lớn | `Speed = 3.5` |
| `bool` | Trạng thái đúng hoặc sai kéo dài qua nhiều frame | `Grounded = true` |
| `trigger` | Yêu cầu chuyển trạng thái khi một hành động xảy ra | `Hit` khi nhận sát thương |

**Ví dụ cấu hình.** Mở **Window → Animation → Animator**. Tạo các state từ clip `Idle`, `Run`, `Jump`, `Fall`, `Hit` và đặt `Idle` làm state mặc định. Tạo thêm `VelocityY` kiểu float để phân biệt bay lên với rơi xuống.

| Transition | Điều kiện |
|---|---|
| `Idle → Run` | `Grounded = true` và `Speed > 0.1` |
| `Run → Idle` | `Grounded = true` và `Speed < 0.1` |
| `Idle/Run → Jump` | `Grounded = false` và `VelocityY > 0` |
| `Idle/Run → Fall` | `Grounded = false` và `VelocityY < 0`, ví dụ bước khỏi mép bệ |
| `Jump → Fall` | `VelocityY < 0` |
| `Fall → Idle/Run` | `Grounded = true`. Dùng thêm `Speed` để chọn đứng hay chạy. |
| `Any State → Hit` | Trigger `Hit`. Tắt **Can Transition To Self** nếu muốn tránh vào lại `Hit` khi clip đang phát. |

Tắt **Has Exit Time** trên các transition cần phản ứng ngay với chuyển động hoặc lúc trúng đòn. Để clip `Hit` phát xong, bật **Has Exit Time** trên các đường **ra khỏi Hit**. Chọn đường ra theo `Grounded`, `Speed` và `VelocityY` nếu nhân vật có thể trúng đòn trên không.

**Ví dụ cập nhật parameter từ script.** Đặt phương thức dưới đây trong script Player có tham chiếu `Animator animator`. Gọi `UpdateAnimation(body.linearVelocity, isGrounded)` sau khi đã đọc vận tốc và kiểm tra mặt đất. Gọi `PlayHitAnimation()` tại chỗ xử lý nhận sát thương.

```csharp
private void UpdateAnimation(Vector2 velocity, bool isGrounded)
{
    animator.SetFloat("Speed", Mathf.Abs(velocity.x));
    animator.SetFloat("VelocityY", velocity.y);
    animator.SetBool("Grounded", isGrounded);
}

private void PlayHitAnimation()
{
    animator.SetTrigger("Hit");
}
```

**Kết quả.** Khi đang đứng trên đất và vận tốc ngang tăng lên, Animator chuyển sang `Run`. Khi đang ở trên không, vận tốc Y dương tương ứng `Jump`, âm tương ứng `Fall`. Khi trúng đòn, script gửi trigger để Animator vào `Hit` nếu transition đã được thiết lập. Tên và kiểu parameter trong code cần khớp với Animator.

### 5.1. Inspector của một State — Idle

Bấm vào **ô Idle** trong cửa sổ Animator. Inspector cho biết state này sẽ phát clip nào và phát như thế nào.

![Inspector của state Idle trong Unity](images/animator-state-idle.png)

| Thông số | Ý nghĩa và ví dụ |
|---|---|
| **Name, Tag** | `Idle` là tên state. **Tag** là nhãn tùy chọn để script nhận biết một nhóm state, chẳng hạn `Locomotion` cho các state di chuyển. Ví dụ này để trống Tag. |
| **Motion** | Clip hoặc Blend Tree mà state sẽ phát. Trong ảnh, khi vào `Idle`, Animator phát clip `FrogIdle`. Muốn clip đứng yên phát lặp, chọn asset clip và bật **Loop Time** trong Inspector của clip. |
| **Speed** | Hệ số phát clip. `1` là tốc độ gốc, `0.5` là chậm một nửa, `2` là nhanh gấp đôi. Trường này điều khiển tốc độ hoạt ảnh. |
| **Multiplier / Parameter** | Cho phép dùng một Animator parameter kiểu `float` để nhân thêm vào tốc độ clip. Ví dụ giữ **Speed = 1** và đặt parameter `AnimRate = 1.5` để phát nhanh gấp 1.5 lần. |
| **Motion Time / Parameter** | Cho phép điều khiển vị trí phát trong clip bằng một parameter. Ví dụ dùng giá trị từ `0` đến `1` để chọn vị trí từ đầu đến cuối clip. Với `Idle` phát bình thường, để tùy chọn này tắt. |
| **Cycle Offset** | Dịch pha phát của clip. Với clip lặp, `0` bắt đầu theo pha gốc và `0.5` dịch nửa vòng. Có thể dùng để hai quái cùng đứng yên nhưng nhúc nhích lệch nhịp. Ô **Parameter** cho phép dùng parameter để thay đổi mức lệch. |
| **Mirror, Foot IK** | **Mirror** phản chiếu hoạt ảnh Humanoid. **Foot IK** hỗ trợ xử lý vị trí bàn chân của rig Humanoid. Ninja Frog dùng sprite 2D, nên lật hướng bằng `SpriteRenderer.flipX`. |
| **Write Defaults** | Khi bật, state ghi giá trị mặc định cho các thuộc tính Animator quản lý mà Motion của state này không animate. Ví dụ `Hit` animate màu sprite còn `Idle` chỉ animate hình, thì quay về `Idle` có thể khôi phục màu mặc định. Với ví dụ này, giữ cấu hình mặc định. |
| **Transitions** | Danh sách các đường **đi ra** từ state đang chọn. **List is Empty** trong ảnh nghĩa là `Idle` chưa có đường đi ra trực tiếp. Đường `Any State → Idle` vẫn có thể tồn tại vì đó là đường đi vào `Idle`. |
| **Add Behaviour** | Gắn `StateMachineBehaviour` vào state để chạy code khi vào, ở trong hoặc rời state, chẳng hạn phát âm thanh trong `OnStateEnter`. Ví dụ sprite cơ bản chưa cần dùng. |

**Hai chỗ cùng tên Speed.** `Speed = 1` trên ô `Idle` là tốc độ phát clip. `Speed` trong tab **Parameters** là dữ liệu do script cập nhật để chọn state. Trong ví dụ, parameter này lưu độ lớn vận tốc ngang. Có thể đổi **Speed của state** từ `1` thành `0.5` để thấy hoạt ảnh `FrogIdle` chậm lại trong khi ngưỡng quyết định đứng hay chạy vẫn là `0.1`. [Unity Manual — Animation States](https://docs.unity3d.com/6000.3/Documentation/Manual/class-State.html)

### 5.2. Inspector của một Transition — Any State → Idle

Bấm vào **mũi tên Any State → Idle**, thay vì bấm ô Idle. Inspector cho biết **khi nào được chuyển**, **chuyển trong bao lâu** và **bắt đầu clip đích ở đâu**.

![Inspector của transition Any State sang Idle trong Unity](images/animator-transition-any-state-idle.png)

| Thông số | Ý nghĩa và ví dụ |
|---|---|
| **Any State → Idle** | Animator có thể xét việc chuyển sang `Idle` từ state hiện tại. Dùng khi muốn áp dụng cùng một quy tắc cho nhiều state. |
| **Solo, Mute** | Dùng để cô lập khi kiểm tra. **Solo** ưu tiên tập transition đã chọn trong nhóm. **Mute** tắt transition đó. Để cả hai ô trống khi kiểm tra luồng chuyển thông thường. |
| **Has Exit Time** | Nếu bật, transition có thêm mốc thời gian của clip nguồn. **Exit Time = 0.75** tương ứng mốc 75% thời lượng nguồn. Trong ảnh ô này tắt, nên đường sang `Idle` có thể được xét ngay khi các điều kiện đúng. |
| **Fixed Duration, Transition Duration** | Khi bật **Fixed Duration**, Duration dùng giây, ví dụ `0.1` là 0.1 giây. Khi tắt, Duration tính theo phần thời lượng của state nguồn. Ví dụ `0.1` là 10% thời lượng nguồn. Sprite 2D có thể bắt đầu thử với Duration bằng `0` để thấy rõ thời điểm đổi hình. |
| **Transition Offset** | Vị trí bắt đầu trong clip **đích**. `0` phát từ đầu clip, `0.5` phát từ giữa clip. |
| **Interruption Source, Ordered Interruption** | Điều khiển Animator có thể xét những đường nào để chen ngang khi đang chuyển, và xét theo thứ tự nào. Ví dụ, một yêu cầu `Hit` có thể cần chen ngang lúc nhân vật đang chuyển từ `Idle` sang `Run`. Có thể giữ mặc định khi mới học. |
| **Can Transition To Self** | Khi mở **Settings** trên đường đi từ Any State, tùy chọn này quyết định transition có thể vào lại state đích khi nó đã là state hiện tại hay không. Với `Any State → Idle`, nên tắt để `FrogIdle` phát tiếp khi nhân vật đứng yên. |
| **Preview source state, timeline** | Chọn state nguồn để xem thử. Trong ảnh đang xem với nguồn `Idle`, nên hai thanh trên timeline đều ghi `Idle`. Đây là thiết lập xem trước trong Editor. Mũi tên trên graph vẫn là `Any State → Idle`. |
| **Conditions** | Tất cả điều kiện trong cùng một transition phải đúng. `Less` là nhỏ hơn, `Greater` là lớn hơn. Nút **+** thêm điều kiện, nút **−** xóa điều kiện. |

**Đọc điều kiện trong ảnh.** `Grounded = true` **và** `Speed < 0.1` nghĩa là nhân vật đang chạm đất và gần như không di chuyển ngang.

| Grounded | Speed | Đường sang Idle đủ điều kiện? |
|---|---:|---|
| `true` | `0.02` | Có |
| `true` | `0.10` | Không. `Less 0.1` không bao gồm giá trị bằng 0.1. |
| `true` | `2.5` | Không. Nhân vật đang di chuyển. |
| `false` | `0` | Không. Nhân vật đang ở trên không. |

**Thử trong Play Mode.** Cho nhân vật chạy rồi thả phím. Quan sát tab **Parameters** để thấy `Speed` giảm qua `0.1`, sau đó xem state `Idle` sáng lên. Nếu controller có thêm state `Hit`, hãy thử nhận sát thương khi đứng yên. Một đường `Any State → Idle` với hai điều kiện trên cũng có thể kéo nhân vật ra khỏi `Hit` sớm. Để dành thời gian cho clip `Hit`, có thể dùng các đường `Run → Idle`, `Fall → Idle` và một đường ra riêng từ `Hit` có **Has Exit Time**. [Unity Manual — Animation Transitions](https://docs.unity3d.com/6000.3/Documentation/Manual/class-Transition.html)

## 6. Tính điểm bằng biến static

**Lý thuyết và mục đích.** Một field `static` có một giá trị dùng chung cho cả class. Có thể dùng để giữ điểm của lượt chơi hiện tại. Ví dụ dùng một `RoundScore` trong scene và đặt lại điểm tại `Awake` khi lượt mới bắt đầu. Điểm được cộng khi quái bị hạ, dù quái có thể nhận nhiều đòn trước đó.

**Ví dụ.** Lưu class sau trong `RoundScore.cs` và gắn vào một GameObject quản lý lượt chơi. Trong script quái, gọi `RoundScore.Add(10)` ở nhánh HP vừa về 0. Sau đó đặt trạng thái đã chết hoặc tắt collider để chặn cộng điểm lần hai.

```csharp
using System;
using UnityEngine;

public class RoundScore : MonoBehaviour
{
    private static int score;
    public static int Score => score;
    public static event Action<int> Changed;

    private void Awake()
    {
        score = 0;
    }

    public static void Add(int points)
    {
        score += points;
        Changed?.Invoke(score);
    }
}
```

**Kết quả.** Lượt mới bắt đầu với 0 điểm. Hạ lần lượt hai quái, mỗi quái 10 điểm, thì `RoundScore.Score` có giá trị 10 rồi 20. Event `Changed` phát điểm mới cho các script đã đăng ký theo dõi.

## 7. OnDisable — Hủy đăng ký event và dọn trạng thái

**Lý thuyết và mục đích.** Unity gọi `OnEnable` khi component được bật và đang hoạt động trong Hierarchy, rồi gọi `OnDisable` khi component ngừng hoạt động. Nếu một component đăng ký event để nhận thông báo khi bật, hãy hủy đăng ký khi tắt. Cặp này cũng giúp tránh đăng ký lặp khi bật lại component.

**Ví dụ.** Gắn `ScoreLogger.cs` lên một GameObject riêng. Script nghe sự kiện của `RoundScore` từ mục 6.

```csharp
using UnityEngine;

public class ScoreLogger : MonoBehaviour
{
    private void OnEnable()
    {
        RoundScore.Changed += PrintScore;
    }

    private void OnDisable()
    {
        RoundScore.Changed -= PrintScore;
    }

    private void PrintScore(int newScore)
    {
        Debug.Log($"Điểm: {newScore}");
    }
}
```

**Kết quả.** Khi bật logger và hạ quái đầu tiên, Console hiện `Điểm: 10`. Tắt component logger rồi hạ quái thứ hai, điểm vẫn là 20 nhưng logger không in dòng mới. Bật lại logger và hạ quái thứ ba, Console hiện đúng một dòng `Điểm: 30`.

Ngoài event, `OnDisable` có thể dùng để dọn trạng thái do component đó quản lý. Ví dụ, một script điều khiển tạm dừng có thể khôi phục `Time.timeScale` nếu chính nó đã tạm dừng game trước khi bị tắt.

## 8. Tilemap — Dựng địa hình 2D theo ô lưới

**Lý thuyết và mục đích.** Tilemap lưu các ô đã được vẽ và vị trí của chúng trên lưới. Trong game đi map, ta có thể dùng chung một bộ ô để vẽ mặt đất, tường, bệ và lớp trang trí. Khi muốn làm hố, chỉ cần xóa các ô ở đoạn đó rồi kiểm tra lại khoảng cách nhảy.

| Thành phần | Vai trò | Ví dụ |
|---|---|---|
| **Tileset** | Ảnh nguồn chứa nhiều hình ô | Một ảnh có ô cỏ, đất và mép bệ |
| **Tile Asset** | Một ô có thể vẽ, lưu sprite và kiểu collider | Tile cỏ có hình ngọn cỏ và collider theo ô |
| **Tile Palette** | Bảng chọn các tile và công cụ vẽ | Chọn ô cỏ để vẽ mặt bệ |
| **Grid** | Quy định cách các ô xếp vào lưới | Lưới chữ nhật cho màn platformer |
| **Tilemap** | Lưu tile tại từng tọa độ ô | Tilemap `Ground` chứa các ô đất và bệ |
| **Tilemap Renderer** | Hiển thị các tile đã vẽ | Vẽ `Ground` phía trước lớp `Decoration` |
| **Tilemap Collider 2D** | Tạo va chạm từ các Tile Asset | Cho Player đứng trên bệ và chặn đạn |

### 8.1. Cắt tileset và tạo Tile Palette

**Ví dụ.** Dùng một tileset pixel art có ô **16 × 16 px** như bộ địa hình trong “Hành trình vượt rừng”.

1. Chọn ảnh trong Project. Đặt **Texture Type = Sprite (2D and UI)**, **Sprite Mode = Multiple**, **Pixels Per Unit = 16** và **Filter Mode = Point (no filter)**. Nhấn **Apply**. Với kích thước này, một sprite 16 px rộng 1 đơn vị Unity.
2. Mở **Sprite Editor → Slice**. Chọn **Grid By Cell Size**, nhập **16 × 16**, rồi chọn **Slice → Apply**. Nếu ảnh có lề hoặc khoảng cách giữa các ô, nhập thêm **Offset** hoặc **Padding** theo tileset. Chọn kích thước cắt theo ảnh đang dùng.
3. Mở **Window → 2D → Tile Palette**, tạo palette kiểu **Rectangular**. Mở rộng ảnh trong Project và kéo các sprite đã cắt vào Palette. Chọn lưu Tile Asset trong một thư mục như `Tiles`.

**Kết quả.** Có thể chọn riêng ô cỏ, ô đất và ô mép để vẽ. Nếu Editor thiếu mục Tile Palette hoặc Sprite Editor, kiểm tra hai package **2D Tilemap Editor** và **2D Sprite** trong Package Manager. [Unity Manual — Tilemap](https://docs.unity3d.com/6000.3/Documentation/Manual/class-Tilemap.html)

### 8.2. Vẽ mặt đất, bệ và lớp trang trí

1. Chọn **GameObject → 2D Object → Tilemap → Rectangular**. Unity tạo một `Grid` và một Tilemap con. Đổi tên Tilemap thành `Ground`.
2. Trong Tile Palette, chọn `Ground` ở ô **Active Target**. Dùng **Brush** để vẽ từng ô, **Box Fill** để tô một vùng chữ nhật hoặc **Eraser** để xóa. Vẽ ở cửa sổ **Scene**.
3. Tạo thêm Tilemap `Decoration` dưới cùng `Grid`. Chuyển **Active Target** sang `Decoration` rồi vẽ phần nền hoặc đất trang trí. Chỉnh **Order in Layer** thấp hơn `Ground` nếu hai lớp dùng chung Sorting Layer.

**Ví dụ và kết quả.** Vẽ hai đoạn nền, chừa một hố khoảng hai ô giữa chúng và đặt một bệ phía trên. Nếu muốn phần đất nhìn liền đến mép dưới như trong demo, dùng `Decoration` để vẽ phần đất chỉ dùng làm hình ảnh. Hố vẫn là khoảng trống trên `Ground`. Khi vẽ thêm bệ, vào Play Mode để thử khoảng cách nhảy thực tế.

### 8.3. Thêm va chạm cho địa hình

**Lý thuyết.** Nhìn thấy ô đất trong Game View chỉ cho biết Renderer đang vẽ nó. Để nhân vật đứng được trên đất, thêm **Tilemap Collider 2D** vào `Ground`, tắt **Is Trigger** và kiểm tra **Collider Type** trên Tile Asset.

| Collider Type | Kết quả | Khi nào dùng |
|---|---|---|
| `Grid` | Collider chiếm cả ô lưới | Đất và tường vuông |
| `Sprite` | Collider theo Physics Shape của sprite hoặc đường bao do Unity tạo | Ô có biên đặc biệt |
| `None` | Tile không sinh collider | Cỏ, hoa hoặc đồ trang trí |

**Ví dụ.** Chọn Tile Asset của mặt đất, đặt **Collider Type = Grid**. Thêm `TilemapCollider2D` vào `Ground`. Đặt Player có `Rigidbody2D` và Collider 2D bên trên. Khi nhấn Play, Player rơi xuống và đứng lại trên mặt đất. Nếu `GroundCheck` của Player lọc qua **LayerMask**, gán layer phù hợp cho GameObject `Ground` và chọn đúng layer trong mask.

**Khi có nhiều ô liền nhau.** Có thể gộp collider bằng cách thêm **Composite Collider 2D** vào chính `Ground`, đặt **Body Type = Static** trên `Rigidbody2D` đi kèm, rồi chọn **Composite Operation = Merge** trên **Tilemap Collider 2D** trong Unity 6. Khi dùng Composite Collider trên cùng GameObject, đoạn đạn ở mục 3 vẫn nhận ra địa hình vì nó tìm component `TilemapCollider2D` trên GameObject đã va chạm. [Unity Manual — Va chạm Tilemap](https://docs.unity3d.com/6000.3/Documentation/Manual/tilemaps/work-with-tilemaps/tilemap-collider-2d.html)

### 8.4. Đọc và đặt tile bằng C#

**Cú pháp và mục đích.** `WorldToCell` đổi một vị trí trong scene sang tọa độ ô. `HasTile` kiểm tra ô có tile hay không. `SetTile(ô, tile)` đặt tile vào ô, còn truyền `null` sẽ xóa tile. Có thể dùng để làm cầu xuất hiện hoặc phá một ô đất.

**Ví dụ.** Gắn script `TilemapExample.cs` lên một GameObject trong scene thử nghiệm. Kéo `Ground` vào ô **Ground** và kéo một Tile Asset đất vào ô **Ground Tile**. Chọn `cell` là một ô đang trống dễ nhìn khi chạy.

```csharp
using UnityEngine;
using UnityEngine.Tilemaps;

public class TilemapExample : MonoBehaviour
{
    [SerializeField] private Tilemap ground;
    [SerializeField] private TileBase groundTile;
    [SerializeField] private Vector3Int cell = new Vector3Int(2, 0, 0);

    private void Start()
    {
        Debug.Log($"Trước khi vẽ: {ground.HasTile(cell)}");
        ground.SetTile(cell, groundTile);
        Debug.Log($"Sau khi vẽ: {ground.HasTile(cell)}");
    }
}
```

**Kết quả.** Với một ô ban đầu trống, Console in `False` rồi `True`, và ô đất xuất hiện ở vị trí đã chọn. Khi thử đổi dòng đặt tile thành `ground.SetTile(cell, null)` với một ô vốn có tile, ô đó sẽ biến mất trong Play Mode.

## Thực hành cuối buổi — Một góc tập bắn

**Thời gian gợi ý: 35–45 phút.** Có thể dùng lại phần điều khiển nhân vật từ buổi 8.

1. Dùng Tile Palette vẽ một đoạn nền và một bệ cao trên `Ground`. Thử cho nhân vật đứng trên cả hai. Vẽ thêm vài ô lên `Decoration` để kiểm tra lớp này không cản nhân vật.
2. Đặt một bia thường và một bia mạnh từ Prefab. Bia mạnh là Variant và cần nhiều đạn hơn để bị hạ.
3. Tạo đạn tại `FirePoint`. Kiểm tra đạn biến mất khi chạm địa hình và tự hủy sau 2 giây nếu bắn hụt.
4. Tạo một clip `Hit` ngắn cho bia, ví dụ đổi màu hoặc co giãn nhẹ. Dùng Animator Trigger để phát khi trúng đạn.
5. Bia thường cho 10 điểm, bia mạnh cho 20 điểm. Tắt và bật lại `ScoreLogger` trong Play Mode để kiểm tra event.

**Gợi ý.** Làm cho một bia hoạt động trước rồi tạo Variant. Tách việc giảm HP, phát hoạt ảnh và cộng điểm thành các bước có thể kiểm tra riêng. Thử bắn hụt, bắn trúng một lần và bắn hạ cả hai bia. Kết quả cuối là **30 điểm**, mỗi bia chỉ được tính một lần.
