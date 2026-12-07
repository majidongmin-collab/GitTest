# C# 박싱 (Boxing) & throw

## 1. 박싱 (Boxing)

> **값 형식**을 `object`·인터페이스 같은 **참조 형식** 자리에 넣을 때, 힙에 **상자(box)를 새로 만들어 값을 복사**해 넣는 것
> 반대로 상자에서 값을 꺼내는 것 = **언박싱 (Unboxing)**

> 📌 복습 (값 형식 vs 참조 형식): "값 형식을 `object`로 변환하면 힙에 복사본이 생긴다" → 그게 박싱

```
int hp = 100;
object o = hp;   // 박싱

     STACK                         HEAP
 +-------------+            +---------------------------+
 | hp = 100    |  값 복사 →  | [타입 정보: Int32] | 100  |  ← 새로 할당된 상자
 | o  ─────────┼──────────→ +---------------------------+
 +-------------+
 hp = 50으로 바꿔도 상자 안은 여전히 100 (서로 다른 복사본)
```

| 비용 | 내용 |
|---|---|
| 힙 할당 | 박싱할 때마다 새 객체 생성 → 나중에 GC가 치워야 함 |
| 복사 | 박싱 때 상자로 복사, 언박싱 때 다시 복사 |

### 언박싱은 "넣은 타입 그대로"만 꺼낼 수 있음

```csharp
object o = 100;        // int로 박싱됨

int a  = (int)o;       // ✅ 넣은 타입 그대로 꺼냄
long b = (long)o;      // ❌ InvalidCastException: 상자 안은 int라서 long으로 바로 꺼낼 수 없음
long c = (int)o;       // ✅ int로 먼저 꺼낸 뒤 long으로 변환하는 건 가능

object n = null;
int d = (int)n;        // ❌ NullReferenceException: 빈 상자에서는 값을 꺼낼 수 없음
```

→ 언박싱 실패 = **런타임이 예외를 throw** (아래 throw와 연결)

### 함정: 인터페이스로 받은 struct를 수정하면 복사본만 바뀜

```csharp
interface IHealth
{
    int Hp { get; }
    void Damage(int d);
}

struct Health : IHealth                // struct도 인터페이스 구현은 가능 (구조체 복습)
{
    public int Hp { get; private set; }
    public Health(int hp) { Hp = hp; }
    public void Damage(int d) => Hp -= d;
}

Health h = new Health(100);
IHealth ih = h;           // 인터페이스는 참조 형식 → 여기서 박싱 (상자에 복사본이 들어감)
ih.Damage(30);            // 상자 안 복사본만 70이 됨

Console.WriteLine(h.Hp);  // 100 ← 원본은 그대로
Console.WriteLine(ih.Hp); // 70
```

> 📌 복습: `transform.position.x = 5f`가 안 되는 `Vector3` 함정, finally에서 지역변수를 바꿔도 반환값이 안 바뀌던 것 → 모두 **값 형식은 복사된다**는 같은 원리

### 박싱 피하기: 제네릭

```csharp
// ❌ 매개변수가 인터페이스 타입 → struct를 넘기면 박싱
void Print(IHealth target) => Console.WriteLine(target.Hp);

// ✅ 제네릭 + 제약 → T가 Health로 확정되어 박싱 없이 호출
void Print<T>(T target) where T : IHealth => Console.WriteLine(target.Hp);
```

```csharp
ArrayList list = new ArrayList();
list.Add(1);                 // Add(object) → 넣을 때마다 박싱
int x = (int)list[0];        // 꺼낼 때마다 언박싱 (타입이 틀리면 예외)

List<int> list2 = new();
list2.Add(1);                // List<int>는 int를 그대로 저장 → 박싱 없음, 캐스팅도 필요 없음
```

### 코드에 안 보이는 박싱들

| 상황 | 왜 박싱되나 | 해결 |
|---|---|---|
| `ArrayList`, `Hashtable` | `object`로 저장 | `List<T>`, `Dictionary<K,V>` |
| `string.Format("{0}", hp)`, `params object[]` | 매개변수가 `object` | `hp.ToString()` 먼저 호출 / .NET 6+ 보간 문자열은 박싱 없음 |
| struct → 인터페이스 변수 대입 | 인터페이스는 참조 형식 | 제네릭 제약 `where T : I` |
| struct에서 override 안 한 `Equals` / `GetHashCode` / `ToString` | `ValueType` 기본 구현을 거침 | override 또는 `IEquatable<T>` 구현 |
| struct의 `GetType()` | `object`의 메서드 | 제네릭 안에서는 `typeof(T)` |

> `(Unity)` 박싱 한 번은 아주 작은 할당. 문제는 **`Update`·루프에서 매 프레임 반복**될 때 → GC 스파이크(순간 끊김). Profiler의 **GC Alloc** 열로 확인
> Unity는 C# 9라서 `$"HP: {hp}"` 보간 문자열도 박싱될 수 있음 → 매 프레임 UI 갱신에 주의

### 📌 복습: 이전 패턴들에서의 박싱

| 패턴 | 박싱? |
|---|---|
| 서비스 로케이터 `Dictionary<Type, object>` | `where T : class` 제약 → 값 형식이 못 들어옴 → 박싱 없음 |
| 이벤트 버스 `Publish<T>(T evt)` | 제네릭 → 이벤트를 struct로 만들어도 박싱 없음 (`Publish(object evt)`였다면 매번 박싱) |
| 이벤트 큐 `Queue<object>` / `Queue<IGameEvent>` | struct 이벤트를 넣을 때마다 박싱 |

---

## 2. throw

> 📌 복습 (Try 문서)
> - `throw` = 예외 객체를 던지고 **즉시 메서드 중단** → 맞는 `catch`를 만날 때까지 호출 스택을 거슬러 올라감
> - 다시 던질 땐 `throw;` (원래 스택 트레이스 유지), `throw e;`는 위치가 덮어씌워짐 ❌

### 던질 수 있는 건 `Exception`을 상속한 객체뿐

```csharp
throw new InvalidOperationException("이미 죽은 유닛");  // ✅ Exception 파생 클래스
// throw 404;              // ❌ 컴파일 에러: int 같은 값은 던질 수 없음
// throw "에러";            // ❌ string도 안 됨
Exception e = null;
throw e;                   // 컴파일은 되지만 실행하면 NullReferenceException이 대신 던져짐
```

→ 예외는 항상 **클래스(참조 형식)** → 던질 때마다 힙에 객체 생성 (박싱처럼 "안 보이는 할당")

### throw 식 (C# 7.0+)

원래 throw는 **문장**(혼자 한 줄) → 이제 `??`, `?:`, `=>`, `switch` 식 **안에서도** 사용 가능

```csharp
public class Player
{
    private readonly string name;

    public Player(string name)
    {
        // ?? : name이 null이면 그 자리에서 바로 throw
        this.name = name ?? throw new ArgumentNullException(nameof(name));
    }

    // => : 아직 구현 안 한 기능 표시
    public void Trade() => throw new NotImplementedException();
}

// switch 식 : 처리 못 하는 값이 들어오면 default 갈래(_)에서 throw
string GetName(ItemType t) => t switch
{
    ItemType.Sword  => "검",
    ItemType.Shield => "방패",
    _ => throw new ArgumentOutOfRangeException(nameof(t), t, "모르는 아이템 타입")
    //                                                    ↑ 이 매개변수는 object라서 enum 값 t가 박싱됨
    //                                                      (예외 상황에서 한 번뿐이라 문제없음)
};
```

### 어떤 예외를 던져야 하나

| 상황 | 던질 예외 |
|---|---|
| 인수가 `null` | `ArgumentNullException` |
| 인수가 허용 범위 밖 (점수 150점) | `ArgumentOutOfRangeException` |
| 그 밖에 인수가 잘못됨 | `ArgumentException` |
| 인수는 맞지만 **객체 상태**상 지금은 안 됨 (죽은 유닛 공격, 등록 안 된 서비스) | `InvalidOperationException` |
| 이 타입은 원래 지원 안 함 (읽기 전용 컬렉션에 Add) | `NotSupportedException` |
| 아직 안 만듦 (TODO) | `NotImplementedException` |
| 도메인 의미가 필요 | 직접 만든 예외 (Catch 문서의 `SaveLoadException`) |

- ❌ `throw new Exception(...)` → 너무 넓어서 받는 쪽이 골라 잡을 수 없음 (📌 catch는 **상속 관계**로 매칭)
- ❌ `NullReferenceException`, `IndexOutOfRangeException` 직접 던지기 → **런타임 전용** 예외
- 📌 복습: 서비스 로케이터 `Get<T>()`에서 미등록 서비스 → `InvalidOperationException` = "상태가 안 맞음"의 예

### 가드 절과 ThrowIf 헬퍼 (.NET 6+)

**가드 절** = 메서드 맨 앞에서 잘못된 입력을 먼저 걸러내는 패턴

```csharp
public void SetScores(int kor, int eng)
{
    // 옛날 방식: if + throw를 매번 직접 작성
    if (kor < 0 || kor > 100)
        throw new ArgumentOutOfRangeException(nameof(kor));

    // .NET 8+: 한 줄로 검사하고, 매개변수 이름도 자동으로 채워줌
    ArgumentOutOfRangeException.ThrowIfNegative(eng);
    ArgumentOutOfRangeException.ThrowIfGreaterThan(eng, 100);
}

public void Register(Player p)
{
    ArgumentNullException.ThrowIfNull(p);   // .NET 6+: p가 null이면 throw
}
```

> `(Unity)` 이 헬퍼들이 없는 API 버전 → `if + throw` 또는 `?? throw` 사용

---

## 두 키워드가 만나는 지점

### ① 언박싱 실패 = 런타임의 throw

타입이 확실하지 않을 때 `(int)o`로 바로 꺼내면 `InvalidCastException` 위험
→ 예외를 잡지 말고 **`is` 패턴으로 먼저 확인**
(📌 복습: "자주 일어날 수 있는 실패는 예외 대신 `TryXxx` / if로")

```csharp
object o = GetValue();

// ❌ 타입이 틀릴 수 있는데 예외로 처리 → 느리고, 예외를 흐름 제어용으로 쓰는 셈
try { int hp = (int)o; } catch (InvalidCastException) { }

// ✅ 타입 확인 + 언박싱을 한 번에. 실패해도 예외 없이 false
if (o is int hp)
    Console.WriteLine(hp);
```

### ② 둘 다 "코드에 안 보이는 비용"

| | 박싱 | throw |
|---|---|---|
| 숨은 비용 | 힙 할당 + 복사 → GC 부담 | 예외 객체 할당 + **스택 트레이스 수집** → 아주 느림 |
| 문제가 되는 때 | 루프·`Update`에서 반복될 때 | 흔한 상황에 예외를 쓸 때 |
| 피하는 법 | 제네릭, 미리 `ToString()` | if, `TryXxx`, `is` 패턴 |

> 💡 둘 다 **한 번은 괜찮고, 반복 경로에 들어가면 문제**
