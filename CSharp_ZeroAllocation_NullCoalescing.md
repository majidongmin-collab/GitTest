# Zero-Allocation 기법 · null 병합 연산자(??)

---

## 1. Zero-Allocation 기법

> 자주 실행되는 코드(**hot path**: `Update`, 매 프레임 루프, 이벤트 처리)에서 **힙 할당을 0으로 만드는** 코딩 방식

- "할당을 아예 안 한다"가 아니라 **"실행 중에는 안 한다"**
- 필요한 메모리는 **초기화 시점에 미리** 만들고, 실행 중에는 **재사용**

### 왜 필요한가: GC 스파이크

- `new`로 만든 참조 형식 객체 → **힙**에 할당 (동적 할당 복습)
- 다 쓴 객체는 **GC(가비지 컬렉터)** 가 나중에 회수
- GC가 도는 동안 프로그램이 **잠깐 멈춤** → Unity에서는 **프레임 끊김**

```mermaid
flowchart LR
    A["매 프레임 new<br/>(1KB × 60fps)"] --> B["힙에 쓰레기 누적"]
    B --> C["GC 실행"]
    C --> D["그 프레임만 툭 끊김<br/>(스파이크)"]
    Z["Zero-Allocation<br/>미리 할당 + 재사용"] --> Y["쓰레기 없음"]
    Y --> X["GC 돌 일 없음<br/>→ 프레임 안정"]
```

### 숨어 있는 할당들

`new`를 직접 안 써도 할당이 생기는 경우가 많음 → 실제로 신경 쓸 건 대부분 이쪽

| 할당 원인 | 예시 | 대안 |
|-----------|------|------|
| 매번 `new` | `Update`에서 `new List<T>()` | 필드로 두고 `Clear()` 후 재사용 |
| **박싱** | `object o = 10;`, struct를 인터페이스로 전달 | 제네릭 `T` 사용 |
| 문자열 연결 | `"HP: " + hp`, `$"{hp}"` | 값이 바뀔 때만 갱신, `StringBuilder` 재사용 |
| LINQ | `list.Where(...).ToList()` | 평범한 `for` 루프 |
| 캡처 람다(클로저) | `x => x > threshold` (지역변수 캡처) | 캡처 없는 람다, 메서드 사용 |
| 배열 반환 API | `Physics.RaycastAll`, `GetComponents<T>()` | `RaycastNonAlloc`, `GetComponents(list)` |
| 코루틴 | `yield return new WaitForSeconds(1)` | `WaitForSeconds` 캐싱 |

### 기법 1: 캐싱과 재사용

> 복습: 이벤트 큐 문서의 `QueuedAudioService`에 **할당 문제가 숨어 있었음**

```csharp
// ❌ 이전 코드: Update마다 HashSet 새로 생성 → 매 프레임 쓰레기
public void Update()
{
    var playedThisFrame = new HashSet<string>();   // 매 프레임 힙 할당!
    // ...
}
```

```csharp
// ✅ Zero-Allocation 버전
public class QueuedAudioService : IAudioService
{
    private readonly Queue<string> pending = new();             // 생성 시 1번만 할당
    private readonly HashSet<string> playedThisFrame = new();   // 필드로 올려 1번만 할당

    public void Play(string clip) => pending.Enqueue(clip);     // 큐에 넣기만

    public void Update()
    {
        playedThisFrame.Clear();   // 새로 만들지 않고 내용만 비움 → 내부 메모리 재사용

        while (pending.Count > 0)
        {
            string clip = pending.Dequeue();
            if (!playedThisFrame.Add(clip)) continue;   // 이번 프레임 중복은 건너뜀
            Console.WriteLine($"재생: {clip}");          // (보간 문자열도 할당 → 실제로는 로그도 주의)
        }
    }
}
```

> 💡 `Clear()`는 요소만 지우고 **내부 배열(용량)은 유지** → 재사용 시 할당 없음

### 기법 2: 미리 할당 (링 버퍼 복습)

- 이벤트 큐 문서의 **링 버퍼** = 대표적인 Zero-Allocation 자료구조
  - 생성자에서 배열 1번 할당 → 이후 `TryEnqueue`/`TryDequeue`는 **인덱스만 이동**
- `List<T>`, `Queue<T>`도 **용량을 미리 잡으면** 재할당 회피

```csharp
var list = new List<Enemy>(capacity: 256);   // 내부 배열 256칸 미리 확보
// 256개까지 Add해도 재할당 없음
// 넘으면 → 2배 크기 배열 새로 만들고 복사 (할당 발생)
```

### 기법 3: 오브젝트 풀링

> 자주 생기고 사라지는 객체(총알, 이펙트)를 **파괴하지 않고 반납 → 다시 꺼내 씀**

```csharp
public class BulletPool
{
    private readonly Stack<Bullet> pool = new();   // 쉬고 있는 총알 보관소

    public BulletPool(int size)
    {
        for (int i = 0; i < size; i++)
            pool.Push(new Bullet());   // 시작할 때 미리 생성 (초기화 시점 할당은 OK)
    }

    public Bullet Get()
    {
        // 남아 있으면 꺼내 쓰고, 다 떨어졌을 때만 새로 만듦
        return pool.Count > 0 ? pool.Pop() : new Bullet();
    }

    public void Release(Bullet b)
    {
        b.Reset();       // 다음 사용을 위해 상태 초기화
        pool.Push(b);    // 버리지 않고 반납 → GC 대상이 안 됨
    }
}
```

> 💡 Unity 2021+ `UnityEngine.Pool.ObjectPool<T>` 내장, .NET에는 배열용 `ArrayPool<T>.Shared`

### 기법 4: struct + 박싱 피하기

- `struct`(값 형식) 지역변수는 **스택**에 놓임 → GC 대상 아님
- 하지만 **박싱**되면 힙으로 복사 → 의미 없어짐

```csharp
public struct DamageEvent { public int Amount; }   // 이벤트 데이터를 struct로

// ❌ object로 받으면 박싱 → 힙 할당
void Publish(object evt) { /* ... */ }
Publish(new DamageEvent { Amount = 10 });   // struct가 상자(object)에 담겨 힙으로

// ✅ 제네릭으로 받으면 타입이 확정되어 박싱 없음
void Publish<T>(T evt) where T : struct { /* ... */ }
Publish(new DamageEvent { Amount = 10 });   // 값 그대로 전달
```

> 💡 이벤트 버스를 `struct` 이벤트 + 제네릭 `Publish<T>`로 설계하는 이유

### 기법 5: Unity NonAlloc API

```csharp
private readonly RaycastHit[] hits = new RaycastHit[16];   // 결과 담을 배열 1번만 할당

void Update()
{
    // ❌ Physics.RaycastAll → 호출마다 새 배열 반환
    // ✅ 미리 만든 배열에 결과를 채우고, 몇 개 찼는지만 반환
    int count = Physics.RaycastNonAlloc(transform.position, transform.forward, hits);

    for (int i = 0; i < count; i++)   // hits.Length가 아니라 count까지만!
        Debug.Log(hits[i].collider.name);
}
```

### 할당 확인 방법

| 환경 | 방법 |
|------|------|
| Unity | **Profiler** → CPU 모듈 → **GC Alloc** 열이 `Update` 항목에서 **0 B**인지 |
| 순수 C# | `GC.GetAllocatedBytesForCurrentThread()`를 실행 전후로 비교 |

> ⚠️ 모든 코드를 Zero-Allocation으로 만들 필요 없음. 초기화·씬 로딩·버튼 클릭처럼 **드물게 도는 코드는 편하게** 작성.
> 프로파일러로 **매 프레임 할당이 생기는 곳**만 찾아서 고치는 게 원칙

---

## 2. null 병합 연산자 `??`

> `a ?? b` → **a가 null이 아니면 a, null이면 b**

```csharp
string name = inputName ?? "이름 없음";

// 위와 같은 뜻
string name = inputName != null ? inputName : "이름 없음";
```

### null 관련 연산자 묶어 보기

복습: 이전 문서에서 이미 `?.` 사용 → `OnHpChanged?.Invoke(hp)`, `fs?.Dispose()`, `e.InnerException?.Message`

| 연산자 | 이름 | 의미 |
|--------|------|------|
| `?.` | null 조건 연산자 | 왼쪽이 null이면 **멈추고 null 반환**, 아니면 멤버 접근 |
| `??` | null 병합 연산자 | 왼쪽이 null이면 **오른쪽 값 사용** |
| `??=` | null 병합 할당 | 변수가 null일 **때만** 오른쪽 값 대입 |

```csharp
// ?. 와 ?? 조합: "중간에 하나라도 null이면 기본값"
string msg = e.InnerException?.Message ?? "원인 없음";
//           ① InnerException이 null → ?.가 null 반환
//           ② ??가 그 null을 받아 "원인 없음"으로 대체

int len = name?.Length ?? 0;   // name이 null이면 0
```

### `??=`: 처음 한 번만 만들기 (지연 초기화)

```csharp
private List<Enemy> enemies;

public List<Enemy> Enemies
{
    get
    {
        enemies ??= new List<Enemy>();   // null일 때만 생성, 두 번째부터는 기존 것 사용
        return enemies;
    }
}
```

### `?? throw`: null이면 즉시 예외

```csharp
public Player(IAudioService audio)
{
    // null이 들어오면 나중에 엉뚱한 곳에서 NullReferenceException이 나는 대신
    // 바로 여기서 원인이 명확한 예외를 던짐
    this.audio = audio ?? throw new ArgumentNullException(nameof(audio));
}
```

> 💡 catch 복습: `ArgumentNullException`은 `ArgumentException`의 자식 → `catch (ArgumentException)`으로도 잡히고, `e.ParamName`에 `"audio"`가 들어 있음

### `Nullable<T>`(`int?`)과 함께

```csharp
int? savedScore = LoadScore();     // 세이브가 없으면 null
int score = savedScore ?? 0;       // null이면 0 → 결과는 일반 int
```

### 오른쪽은 필요할 때만 실행 (단락 평가)

```csharp
var config = cachedConfig ?? LoadConfigFromDisk();
// cachedConfig가 있으면 LoadConfigFromDisk()는 아예 호출되지 않음 (&&, ||와 같은 원리)
```

### ⚠️ Unity 주의: `UnityEngine.Object`에는 `??` / `?.` / `??=` 금지

- Unity는 `Destroy`된 오브젝트에 대해 `== null`이 **true**가 되도록 `==`를 **오버로딩**
- 실제 C# 객체는 메모리에 남아 있는데 null인 척만 하는 상태 = **가짜 null**
- `??`, `?.`, `??=`는 오버로딩된 `==`를 거치지 않고 **진짜 null인지만** 검사

```mermaid
flowchart LR
    D["Destroy(target)"] --> F["가짜 null 상태<br/>(C# 객체는 살아 있음)"]
    F --> E1["target == null<br/>✅ true (Unity의 ==)"]
    F --> E2["target ?? fallback<br/>❌ 파괴된 target 선택"]
    F --> E3["target?.SetActive()<br/>❌ MissingReferenceException"]
```

```csharp
Destroy(target);   // 파괴됨 (가짜 null 상태)

if (target == null) { }      // ✅ true (Unity의 == 사용)
var t = target ?? fallback;  // ❌ 진짜 null이 아니라서 파괴된 target이 선택됨
target?.SetActive(false);    // ❌ 그대로 호출 → MissingReferenceException

// ✅ Unity 오브젝트는 명시적으로 비교
var t2 = target != null ? target : fallback;
if (target != null) target.SetActive(false);
```

> 💡 SO 이벤트 채널의 `OnEventRaised?.Invoke(value)`는 OK → **델리게이트는 일반 C# 객체**.
> 문제는 `GameObject`, `Component`, `ScriptableObject` 등 `UnityEngine.Object`를 상속한 타입에서만 발생

---

## 3. 두 키워드가 만나는 지점: `??=`로 한 번만 할당

> Zero-Allocation의 원칙 **"처음에 한 번만 만들고 이후 재사용"** 을 `??=` 한 줄로

```csharp
public class DamageTextSystem
{
    private StringBuilder sb;     // 아직 만들지 않음
    private List<int> buffer;

    public void Show(int dmg)
    {
        sb ??= new StringBuilder(32);        // 첫 호출에만 할당, 이후 기존 것 재사용
        buffer ??= new List<int>(64);

        sb.Clear();                          // 내용만 비우고
        sb.Append("-").Append(dmg);          // 재사용 → "-" + dmg 문자열 연결보다 할당 적음
        // ...
    }
}
```

오브젝트 풀의 `Get()`도 같은 사고방식

```csharp
// Stack<T>.TryPop: 꺼낼 게 있으면 true + out으로 전달
public Bullet Get() => pool.TryPop(out var b) ? b : new Bullet();

// 풀이 null을 반환하는 구조라면 ??로 "비었을 때만 new"
public Bullet Get() => TakeFromPool() ?? new Bullet();
```

> ⚠️ 프리팹 풀처럼 Unity 오브젝트를 다루면 `??` 대신 `!= null` 비교 사용 (가짜 null)
