# IDisposable · 가변 파라미터 params

## 1. IDisposable

> 다 쓴 자원을 **"지금 당장 반납하겠다"** 고 약속하는 인터페이스. 멤버는 `void Dispose()` 하나뿐

```csharp
public interface IDisposable
{
    void Dispose();   // 자원 반납 시점을 "내가" 정함
}
```

### 왜 필요한가 (복습: GC는 메모리만 치운다)

| 구분 | GC | `Dispose` |
|------|------|------|
| 대상 | 관리 힙 메모리 | 파일 핸들, 소켓, DB 연결, 네이티브 메모리 |
| 시점 | 런타임이 알아서 (**예측 불가**) | 내가 정한 시점 (**확정적**) |
| 놓치면 | 언젠가는 회수됨 | 파일 잠김 유지, 연결 고갈, 누수 경고 |

- 파일을 연 객체는 GC 입장에선 **몇 바이트짜리 작은 객체** → GC가 언제 돌지 모르는 동안 OS 파일 핸들은 계속 잡혀 있음
- 그래서 **닫는 타이밍은 내가 정하는** 장치가 필요 = `IDisposable`

### 복습: Interface = 계약 → `using`이 받아주는 이유

- `using`은 **`IDisposable`을 구현한 타입이면 무엇이든** 받음
- 컴파일러는 계약(`Dispose()`가 있는지)만 확인, 구체 타입이 `FileStream`이든 `Socket`이든 상관 없음

```csharp
// ① using 문: 블록이 끝나면 Dispose
using (var fs = new FileStream("save.dat", FileMode.Open))
{
    // fs 사용
}   // ← 여기서 fs.Dispose()

// ② using 선언 (C# 8+): 변수의 스코프가 끝나면 Dispose
void Load()
{
    using var fs = new FileStream("save.dat", FileMode.Open);
    using var reader = new BinaryReader(fs);
    reader.ReadInt32();
}   // ← 메서드 끝. 선언의 역순으로 reader → fs Dispose
```

### 복습: `using` = try-finally (finally 문서)

```mermaid
flowchart LR
    A["using (var x = ...)<br/>{ 사용 }"] -- 컴파일러 변환 --> B["var x = ...;<br/>try { 사용 }<br/>finally { x?.Dispose(); }"]
    B --> C["정상 종료 ✅"]
    B --> D["return ✅"]
    B --> E["예외 발생 ✅"]
    C & D & E --> F["Dispose 반드시 호출"]
```

### 직접 구현 ① 관리 객체만 감싸는 경우 (대부분)

```csharp
public sealed class SaveWriter : IDisposable
{
    private readonly FileStream stream;   // 이미 IDisposable인 자원을 소유
    private bool disposed;                // 두 번 호출 대비 플래그

    public SaveWriter(string path) => stream = new FileStream(path, FileMode.Create);

    public void Write(byte value)
    {
        if (disposed) throw new ObjectDisposedException(nameof(SaveWriter));   // 반납 후 사용 금지 (throw 복습)
        stream.WriteByte(value);
    }

    public void Dispose()
    {
        if (disposed) return;   // 규칙: 여러 번 호출해도 안전해야 함 (멱등성)
        stream.Dispose();       // 내가 가진 자원을 대신 반납 (전달)
        disposed = true;
    }
}
```

- `sealed`라서 자식 클래스가 정리 로직을 확장할 일이 없음 → 단순하게 `Dispose()` 하나로 끝 (sealed 복습)

### 직접 구현 ② 네이티브 자원을 직접 쥔 경우: Dispose 패턴

```csharp
public class NativeBuffer : IDisposable
{
    private IntPtr handle;   // GC가 모르는 OS/네이티브 메모리
    private bool disposed;

    public NativeBuffer(int size) => handle = Marshal.AllocHGlobal(size);

    public void Dispose()
    {
        Dispose(true);              // 내가 직접 호출한 경우
        GC.SuppressFinalize(this);  // "정리 끝났으니 파이널라이저는 생략해" → F-reachable 큐 안 거침
    }

    ~NativeBuffer() => Dispose(false);   // Dispose를 깜빡했을 때의 최후 안전망 (파이널라이저)

    protected virtual void Dispose(bool disposing)   // 자식 클래스가 override로 정리 추가 가능
    {
        if (disposed) return;
        if (disposing)
        {
            // 관리 객체(다른 IDisposable) 정리는 여기서만
            // (파이널라이저에서 호출될 때는 그 객체들이 이미 수거됐을 수 있음)
        }
        Marshal.FreeHGlobal(handle);   // 네이티브 자원은 어느 경로든 해제
        handle = IntPtr.Zero;
        disposed = true;
    }
}
```

```mermaid
flowchart TD
    A["NativeBuffer 사용 끝"] --> B{"Dispose() 호출했나?"}
    B -- 예 --> C["Dispose(true)<br/>관리 + 네이티브 정리"]
    C --> D["GC.SuppressFinalize<br/>→ 다음 GC에서 바로 수거"]
    B -- 아니오 --> E["GC가 수거 대상으로 판단"]
    E --> F["F-reachable 큐 → 파이널라이저 실행<br/>Dispose(false): 네이티브만 정리"]
    F --> G["그 다음 GC에서야 수거<br/>(한 세대 더 생존, 비용↑)"]
```

> 💡 GC 복습: 파이널라이저가 있는 객체는 **GC 한 번에 안 죽고** 한 세대를 더 삶 → `SuppressFinalize`가 그 비용을 없애는 장치

### 자주 하는 오해와 실수

| 오해 / 실수 | 실제 |
|------|------|
| Dispose하면 메모리가 해제된다 | ❌ **자원만** 반납. 객체 자체는 참조가 끊긴 뒤 GC가 치움 |
| `using` 블록 안에서 만든 객체를 반환 | 블록을 나가는 순간 Dispose → **이미 닫힌 객체**를 넘겨줌 |
| Dispose 안에서 예외 던지기 | finally 안에서 터지면 원래 예외를 **덮어씀** → Dispose는 예외를 던지지 않는 게 규칙 |
| 누가 Dispose하나? | **만든 쪽(소유자)**. 남이 준 객체를 함부로 Dispose하지 않음 |
| struct가 `IDisposable` 구현 | `using`은 박싱 없이 바로 호출. 하지만 `(IDisposable)s` 캐스팅 시 **박싱** → 복사본을 Dispose (박싱 복습) |

### `(Unity)` 쓰이는 곳

- `NativeArray<T>` (Jobs/Burst): **반드시 `Dispose`** → 안 하면 콘솔에 누수 경고
- `UnityWebRequest`: `using`으로 감싸는 게 정석
- **구독 토큰 패턴**: `Subscribe()`가 `IDisposable`을 돌려주고, `Dispose`하면 구독 해제 → 이벤트 `-=` 누락 문제 감소 (아래 3번 예제)

---

## 2. 가변 파라미터 `params`

> 호출하는 쪽이 인자를 **몇 개든** 쉼표로 넘길 수 있게 해주는 키워드. 컴파일러가 인자들을 **배열로 묶어서** 전달

```csharp
static int Sum(params int[] numbers)   // 메서드 안에서 numbers는 그냥 int[]
{
    int total = 0;
    foreach (int n in numbers) total += n;
    return total;
}

Sum(1, 2, 3);              // 컴파일러가 Sum(new int[] { 1, 2, 3 })으로 바꿈
Sum();                     // 빈 배열 (Array.Empty<int>() 재사용 → 할당 없음)
Sum(new[] { 4, 5 });       // 배열을 직접 넘기면 그대로 전달 (새 배열 안 만듦)
```

```
 호출 코드                       컴파일러가 바꾼 코드
 Sum(1, 2, 3)          →        Sum(new int[] { 1, 2, 3 })
                                      └── 힙에 배열 할당!
```

### 규칙

| 규칙 | 예시 |
|------|------|
| 메서드당 **하나만** | `(params int[] a, params int[] b)` ❌ |
| 반드시 **마지막 매개변수** | `(params int[] a, string s)` ❌ / `(string s, params int[] a)` ✅ |
| `ref` / `out` / `in`과 함께 불가 | `params ref int[]` ❌ |
| 1차원 배열 (C# 12까지) | `params int[,]` ❌ |

```csharp
// 실용 예: 앞은 고정 인자, 뒤는 가변 인자
void Log(string tag, params object[] values)
{
    Console.WriteLine($"[{tag}] {string.Join(", ", values)}");
}

Log("HIT", "Slime", 10, true);   // [HIT] Slime, 10, True
```

### ⚠️ 숨은 비용 (복습: Zero-Allocation · 박싱)

```csharp
void Update()
{
    Sum(hp, mp, sp);   // ❌ 매 프레임 new int[3] → GC 쓰레기
    Log("POS", x, y);  // ❌ 배열 할당 + int 2개 박싱 (object[]에 담기니까)
}
```

- `params` 호출 **한 번 = 배열 `new` 한 번** → Zero-Allocation 문서 "숨어 있는 할당" 표에 추가될 항목
- `params object[]`에 값 형식 → **배열 할당 + 요소마다 박싱** = 두 번 손해

| 호출 | 배열 할당 | 박싱 |
|------|:---:|:---:|
| `Sum(1, 2, 3)` (`params int[]`) | ✅ 1회 | ❌ |
| `Log("A", 1, 2)` (`params object[]`) | ✅ 1회 | ✅ 2회 |
| `Sum()` | ❌ (`Array.Empty`) | ❌ |
| 고정 오버로드 `Max(1, 2)` | ❌ | ❌ |

### 표준 라이브러리 방식: 자주 쓰는 개수는 오버로드로 따로

```csharp
// string.Format 등도 인자 1~3개 오버로드를 따로 둠
static int Max(int a, int b)        => a > b ? a : b;       // 2개: 배열 없음
static int Max(int a, int b, int c) => Max(Max(a, b), c);   // 3개: 배열 없음
static int Max(params int[] values)                          // 4개 이상일 때만 배열
{
    int max = values[0];
    foreach (int v in values) if (v > max) max = v;
    return max;
}

Max(1, 2);        // 컴파일러는 params보다 고정 오버로드를 우선 선택 → 할당 0 (오버로딩 복습)
Max(1, 2, 3, 4);  // 여기서만 params 버전
```

### C# 13: params 컬렉션 (복습: Span)

```csharp
static int Sum(params ReadOnlySpan<int> numbers)   // 배열 대신 Span
{
    int total = 0;
    foreach (int n in numbers) total += n;
    return total;
}

Sum(1, 2, 3);   // 컴파일러가 스택에 버퍼를 잡아 전달 → 힙 할당 0
```

- `params List<T>`, `params IEnumerable<T>`도 가능
- `(Unity)` Unity 기본 C# 버전에서는 아직 사용 불가 → **오버로드 방식**이 현실적 대안

### 주의점

| 상황 | 결과 |
|------|------|
| `Sum(null)` | `numbers` 자체가 `null` → `foreach`에서 `NullReferenceException` (`numbers ?? Array.Empty<int>()`로 방어, `??` 복습) |
| 배열을 직접 넘긴 뒤 메서드 안에서 수정 | **원본 배열이 바뀜** (참조 형식 복습) |
| `params object[]`에 `object[]` 하나만 넘김 | 감싸지 않고 **그 배열 자체**가 인자 목록이 됨 |

---

## 3. 연결: params로 받고, 한꺼번에 Dispose

> 두 키워드 모두 **컴파일러가 대신 써주는 코드**: `using` → `try-finally + Dispose`, `params` → `new T[]`

```csharp
// 여러 IDisposable을 모아 두었다가 한 번에 정리
public sealed class CompositeDisposable : IDisposable
{
    private readonly Stack<IDisposable> items = new();   // 역순 정리를 위해 Stack (LIFO 복습)

    public void Add(params IDisposable[] disposables)    // 몇 개든 한 번에 등록
    {
        foreach (var d in disposables) items.Push(d);
    }

    public void Dispose()
    {
        while (items.TryPop(out var d))                  // 나중에 등록한 것부터 정리
        {
            try   { d.Dispose(); }
            catch (Exception e) { Debug.LogException(e); }   // 하나가 터져도 나머지는 계속 (catch 복습)
        }
    }
}
```

```csharp
// (Unity) SO 이벤트 채널에 구독 토큰 추가 (SO 이벤트 채널 복습)
public abstract class EventChannelSO<T> : ScriptableObject
{
    public event UnityAction<T> OnEventRaised;

    public IDisposable Subscribe(UnityAction<T> listener)
    {
        OnEventRaised += listener;
        return new Subscription(() => OnEventRaised -= listener);   // 해제 방법을 토큰에 담아 반환
    }

    private sealed class Subscription : IDisposable
    {
        private Action unsubscribe;
        public Subscription(Action unsubscribe) => this.unsubscribe = unsubscribe;

        public void Dispose()
        {
            unsubscribe?.Invoke();   // ?. 복습: 이미 해제됐으면 아무 일도 없음
            unsubscribe = null;      // 두 번 호출해도 안전
        }
    }
}

public class HpBarUI : MonoBehaviour
{
    [SerializeField] private IntEventChannelSO onDamaged;
    [SerializeField] private IntEventChannelSO onHealed;
    private CompositeDisposable subs;

    private void OnEnable()
    {
        subs = new CompositeDisposable();
        subs.Add(onDamaged.Subscribe(UpdateBar),
                 onHealed.Subscribe(UpdateBar));   // params로 한 번에 등록
    }

    private void OnDisable() => subs.Dispose();    // -=를 하나하나 안 써도 전부 해제

    private void UpdateBar(int hp) => Debug.Log($"HP: {hp}");
}
```

> 💡 `-=`를 구독마다 쓰는 대신 **Dispose 한 번** → SO 이벤트 채널 문서의 "해제 누락 → 메모리 누수" 문제를 구조적으로 줄임
>
> ⚠️ `subs.Add(...)`의 `params` 배열 할당은 `OnEnable`에서 한 번뿐이라 괜찮음. `Update`에서 반복 호출하는 곳만 주의

> 💡 IT 일반: "자원을 얻은 쪽이 스코프가 끝날 때 반납한다"는 발상은 C++ **RAII**(소멸자로 자동 해제), Python `with`, Java `try-with-resources`에도 똑같이 있음. 언어가 달라도 같은 문제를 같은 방식으로 해결
