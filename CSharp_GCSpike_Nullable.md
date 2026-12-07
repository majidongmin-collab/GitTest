# GC 스파이크 방지 대책 · Nullable

## 1. GC 스파이크 방지 대책

> 평소엔 프레임이 일정하다가, 쌓인 쓰레기(더 이상 안 쓰는 힙 객체)를 **GC가 한꺼번에 치우는 프레임만 크게 늦어지는 현상**. 프로파일러 그래프에서 뾰족하게 튀어서 "스파이크"

```
프레임 시간(ms)
 40 |                 █              ← GC가 돈 프레임 (화면이 툭 끊김)
 16 | ▂▂▂▂▂▂▂▂▂▂▂▂▂▂▂█▂▂▂▂▂▂▂▂▂▂▂▂
    +--------------------------------→ 프레임
      매 프레임 new → 쓰레기 누적 → 한도 도달 → 수집
```

```mermaid
flowchart LR
    A["Update에서 new<br/>(매 프레임)"] --> B[("관리 힙<br/>쓰레기 누적")]
    B -- 한도 도달 --> C["GC 실행<br/>힙 전체 스캔"]
    C --> D["그 프레임 멈춤<br/>= 스파이크"]
```

### Unity GC 특징

- `(Unity)` **Boehm GC**: 보수적(conservative) + 객체를 옮기지 않음(non-moving) + **세대 구분 없음** → 수집할 때마다 힙 전체를 훑음 → GC 비용에 민감
- **Incremental 모드가 기본값**: 수집 작업을 여러 프레임에 나눠서 한 번에 멈추는 시간을 줄임
- Unity 6.7에 실험 기능으로 CoreCLR 백엔드(세대별 GC)가 있지만, IL2CPP 빌드는 계속 Boehm 유지 예정 → 아래 대책은 계속 유효

### 핵심 원칙

> GC를 빠르게 하는 게 아니라 **쓰레기를 덜 만드는 것**. 특히 `Update`처럼 **매 프레임 반복되는 할당 = 0**이 목표
>
> `Awake`/`Start`에서 한 번 `new`는 괜찮음. 문제는 **반복**

### 숨은 할당과 대책

`new`를 직접 안 써도 힙 할당이 생기는 경우

| 원인 | 할당이 생기는 코드 | 대책 |
|------|-------------------|------|
| 문자열 연결 | `text.text = "HP: " + hp;` (매 프레임) | 값이 **바뀔 때만** 갱신, `StringBuilder` 재사용 |
| 매 프레임 컬렉션 생성 | `Update`의 `new List<T>()` | 필드로 한 번 만들고 `Clear()` |
| 박싱 | `object o = 5;`, struct → 인터페이스 전달 | 제네릭(`List<int>`) 사용 |
| 람다 캡처(클로저) | `list.Find(e => e.id == id)` (지역변수 캡처) | 일반 `for` 문 |
| LINQ | `.Where(...).ToList()` | `for` 문 |
| 배열 반환 Unity API | `GetComponents<T>()`, `Physics.RaycastAll` | `GetComponents(list)`, `Physics.RaycastNonAlloc` |
| 코루틴 대기 | `yield return new WaitForSeconds(1f);` | `WaitForSeconds`를 필드로 캐싱 |
| 태그 비교 | `gameObject.tag == "Enemy"` (새 문자열 반환) | `CompareTag("Enemy")` |
| 생성/파괴 반복 | 총알 `Instantiate` / `Destroy` | **오브젝트 풀** |

```csharp
// 문자열 · 코루틴 캐싱 예시
public class HpText : MonoBehaviour
{
    [SerializeField] private TMPro.TMP_Text text;
    private int lastHp = -1;                                       // 마지막으로 표시한 값
    private readonly WaitForSeconds wait1s = new WaitForSeconds(1f); // 한 번만 생성해서 재사용

    public void Refresh(int hp)
    {
        if (hp == lastHp) return;      // 값이 그대로면 문자열을 새로 만들지 않음
        lastHp = hp;
        text.text = $"HP: {hp}";       // 바뀔 때만 할당 발생
    }

    private IEnumerator Regen()
    {
        while (true)
            yield return wait1s;       // ❌ new WaitForSeconds(1f) 를 매번 쓰면 1초마다 쓰레기
    }
}
```

### 복습: 이전 정리 코드 다시 보기

**이벤트 큐** 문서의 `QueuedAudioService.Update()`에 매 프레임 할당이 있었음

```csharp
public void Update()
{
    var playedThisFrame = new HashSet<string>();   // ❌ 매 프레임 새 HashSet → 매 프레임 쓰레기
    ...
}
```

```csharp
// ✅ 수정: 필드로 한 번만 만들고 재사용
private readonly HashSet<string> playedThisFrame = new();   // 생성 시 1번만 할당

public void Update()
{
    playedThisFrame.Clear();                     // 내용만 비움 → 내부 배열은 재사용 (할당 0)
    while (pending.Count > 0)
    {
        string clip = pending.Dequeue();
        if (!playedThisFrame.Add(clip)) continue; // 중복 합치기 로직은 그대로
        Console.WriteLine($"재생: {clip}");
    }
}
```

- **SO 이벤트 채널** 문서의 안전한 `RaiseEvent`: `GetInvocationList()`는 호출마다 **새 `Delegate[]` 배열** 생성 → 가끔 발행하면 OK, 매 프레임 발행하는 채널이면 구독자를 `List<UnityAction<T>>`로 직접 관리하는 게 나음
- **링 버퍼**: "생성 이후 추가 할당 없음" → 그 자체가 GC 스파이크 대책

### 오브젝트 풀 (Unity 내장 `ObjectPool<T>`)

> 파괴하지 않고 **꺼두었다가 다시 켜서 재사용** → `Instantiate`/`Destroy` 반복으로 인한 할당·쓰레기 제거

```mermaid
flowchart LR
    S["Fire()"] -- "Get()" --> P[("풀<br/>비활성 총알들")]
    P -- "SetActive(true)" --> B["활성 총알"]
    B -- "화면 밖 → Release()" --> P
    P -. "비었을 때만" .-> N["Instantiate"]
```

```csharp
using UnityEngine;
using UnityEngine.Pool;

public class BulletSpawner : MonoBehaviour
{
    [SerializeField] private Bullet prefab;
    private ObjectPool<Bullet> pool;

    private void Awake()   // 람다는 여기서 1번만 생성 → 괜찮음
    {
        pool = new ObjectPool<Bullet>(
            createFunc: () =>                                    // 풀이 비었을 때만 진짜 생성
            {
                Bullet b = Instantiate(prefab);
                b.Pool = pool;                                   // 총알이 스스로 반납할 수 있게 풀을 알려줌
                return b;
            },
            actionOnGet:     b => b.gameObject.SetActive(true),  // 꺼낼 때 켜기
            actionOnRelease: b => b.gameObject.SetActive(false), // 반납할 때 끄기 (Destroy 대신)
            actionOnDestroy: b => Destroy(b.gameObject),         // maxSize 초과분만 실제 파괴
            defaultCapacity: 50,                                 // 내부 리스트 초기 용량 (미리 생성 X)
            maxSize: 200);
    }

    public void Fire()
    {
        Bullet b = pool.Get();                       // new 없이 재사용
        b.transform.position = transform.position;
    }
}

public class Bullet : MonoBehaviour
{
    public IObjectPool<Bullet> Pool { get; set; }   // 구체 클래스 대신 인터페이스에 의존 (DIP 복습)

    private void OnBecameInvisible() => Pool.Release(this);   // 화면 밖 → 파괴 대신 반납
}
```

> ⚠️ `defaultCapacity`는 미리 만들어두는 기능이 아님. 첫 발사 때 생성 비용을 피하려면 로딩 중에 `Get()` N번 → `Release()` N번으로 **예열(prewarm)** 필요

### 그래도 생기는 GC는 "언제 돌릴지" 조절

| 방법 | 설명 |
|------|------|
| Incremental GC (기본 ON) | Project Settings → Player에서 확인. 수집을 여러 프레임에 분산 |
| 로딩 화면에서 `GC.Collect()` | 어차피 멈춰 있는 타이밍에 미리 청소 |
| `GarbageCollector.GCMode = Disabled` | 보스전 등 특정 구간만 GC 끔. 힙이 계속 커지므로 **할당이 거의 없을 때만** 쓰는 최후 수단 |

> 💡 **확인 방법**: Profiler → CPU Usage의 **GC Alloc 열**. `Update` 계열이 매 프레임 **0 B**인지 확인

---

## 2. Nullable

> C#의 null 이야기는 **두 갈래**

| 구분 | 표기 | 정체 | 런타임 차이 |
|------|------|------|:---:|
| **Nullable 값 형식** | `int?`, `float?` | 실제로 다른 타입 `Nullable<int>` (struct) | ✅ 있음 |
| **Nullable 참조 형식** (C# 8+) | `string?`, `Enemy?` | 같은 `string`. 컴파일러 **경고용 표시** | ❌ 없음 |

### 2-1. Nullable 값 형식 `int?`

값 형식은 원래 null 불가 → `int?` = **"값 있음/없음" 플래그를 붙인 struct**

```csharp
int a = null;          // ❌ CS0037: 값 형식에는 null 불가
int? b = null;         // ✅ Nullable<int>

if (b.HasValue)                    // 값이 있는지 확인
    Console.WriteLine(b.Value);    // 없는데 .Value 접근 → InvalidOperationException

int c = b ?? 0;                    // null이면 0 사용
int d = b.GetValueOrDefault();     // null이면 default(int) = 0
```

```csharp
// 개념상 구조 (실제 Nullable<T>를 단순화)
public struct Nullable<T> where T : struct   // T는 값 형식만
{
    private readonly bool hasValue;   // 값이 있나?
    internal T value;                 // 실제 값

    public bool HasValue => hasValue;
    public T Value => hasValue ? value : throw new InvalidOperationException();
}
// int(4바이트) → int?(bool + 패딩 포함 8바이트). 여전히 struct라 힙 할당 X
```

**왜 쓰나?** "0"과 "아직 없음"을 구분

```csharp
int selectedSlot = -1;      // ❌ 매직 넘버: -1이 "선택 안 함"이라는 건 주석으로만 알 수 있음
int? selectedSlot2 = null;  // ✅ 타입 자체가 "없을 수 있음"을 표현 (0번 슬롯도 정상 값)
```

**주의: null과의 연산**

```csharp
int? x = null;
int? y = x + 1;     // null (null이 연산 결과로 전파)
bool p = x > 0;     // false
bool q = x <= 0;    // false ← 둘 다 false! "크지 않으면 작거나 같다"가 성립 안 함
```

### 2-2. Nullable 참조 형식 `string?`

참조 형식은 원래 null 가능 → 기능을 켜면 컴파일러가 **"null일 수 있는 곳"과 "null이 아닌 곳"을 구분해서 경고**

```csharp
#nullable enable                 // 파일 단위로 켜기 (Unity는 기본 꺼짐)

string name = null;              // ⚠️ CS8600: null 불가 타입에 null 대입
string? nick = null;             // ✅ "null일 수 있음"을 명시

int len = nick.Length;           // ⚠️ CS8602: null일 수 있는데 바로 접근
int len2 = nick?.Length ?? 0;    // ✅ null이면 0
```

> 💡 런타임 동작은 완전히 같음. **NullReferenceException을 실행 전에 컴파일러가 미리 찾아주는 장치**

### null 관련 연산자

| 연산자 | 의미 | 예 |
|--------|------|-----|
| `?.` | null이면 멈추고 null 반환 | `player?.TakeDamage(10)` |
| `??` | 왼쪽이 null이면 오른쪽 | `name ?? "이름 없음"` |
| `??=` | null일 때만 대입 | `cache ??= new List<Enemy>();` |
| `!` | "null 아님, 내가 보장" (경고 끄기) | `nick!.Length` (틀리면 그대로 예외) |
| `is null` / `is not null` | `==` 재정의와 무관한 진짜 null 검사 | `if (x is null)` |

### 복습: catch 문서의 `return null`

```csharp
// catch 문서의 ❌ 예시: 실패하면 null 리턴 → 호출한 쪽에서 NullReferenceException
string ReadName() { try { ... } catch { return null; } }

// 반환 타입을 string? 로 쓰면 → 호출한 쪽에 "null 체크하세요" 경고가 뜸
string? ReadName2() { ... }
```

- 링 버퍼의 `bool TryDequeue(out T item)` 같은 **Try 패턴** = 실패를 null 대신 `bool`로 알리는 또 다른 방법

### ⚠️ Unity 함정: `?.` · `??`는 파괴된 오브젝트를 못 거름

```csharp
Destroy(target);
// ... 다음 프레임

if (target == null) { }   // true → Unity가 ==를 재정의해서 "파괴됨"도 null로 취급
target?.Attack();         // ❌ ?.는 재정의된 ==를 거치지 않음
                          //    C# 객체 껍데기는 아직 살아 있음 → 호출됨 → MissingReferenceException

if (target != null) target.Attack();   // ✅ UnityEngine.Object는 == / != 로 검사
```

- SO 이벤트 채널의 `OnEventRaised?.Invoke(value)`는 OK → 대상이 `UnityEngine.Object`가 아니라 **C# 델리게이트**

---

## 3. 두 키워드가 만나는 지점

### `int?`는 할당 없는 "없음" 표현

- "없음"을 표현하려고 클래스로 감싸면(`class Box { int v; }`) 힙 할당 발생 → `Nullable<T>`는 struct라 **GC 부담 없이** 같은 일
- 단, `object o = (int?)5;`처럼 `object`에 넣으면 **박싱** 발생 (값이 있으면 `int`가 박싱, null이면 그냥 null 참조)

### 빈 결과를 어떻게 돌려줄까

```csharp
Enemy[] FindTargets()
{
    if (noTarget) return null;                 // ❌ 호출한 쪽에서 NRE 위험
    if (noTarget) return new Enemy[0];         // ⚠️ 안전하지만 호출마다 할당 → GC
    if (noTarget) return Array.Empty<Enemy>(); // ✅ 미리 만들어진 공유 빈 배열 → null도 X, 할당도 X
    ...
}
```

### `??=`로 지연 생성 + 캐싱

```csharp
private List<Enemy>? buffer;          // 아직 안 만들었을 수 있음 → ? 표시

List<Enemy> GetBuffer()
{
    buffer ??= new List<Enemy>(64);   // 처음 한 번만 생성 (null일 때만 대입)
    buffer.Clear();                   // 이후로는 재사용 → 매 호출 할당 0
    return buffer;
}
```

> 💡 정리: **null 안전성**(Nullable)과 **할당 줄이기**(GC 대책)는 둘 다 "반환값·필드를 어떻게 설계하나"의 문제. `Array.Empty`, `??=` 캐싱, Try 패턴은 두 문제를 동시에 해결함
