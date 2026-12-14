# stackalloc · this vs base

---

## 1. `stackalloc`

> 배열 메모리를 **힙이 아닌 스택**에 잡는 키워드. 메서드가 끝나면 스택 프레임과 함께 **자동 해제** → **GC와 무관**

### 복습 연결

- **지역변수(스택) 5번**: 스택 프레임은 메서드 종료 시 통째로 해제됨 → `stackalloc` 메모리도 그 프레임 안에 있음
- **Span 문서**: `Span<byte> buf = stackalloc byte[16];` → 오늘은 그 오른쪽 `stackalloc` 자체
- **Zero-Allocation**: "임시 버퍼가 잠깐 필요한데 `new`는 쓰기 싫을 때" 쓰는 대표적인 해결책

```
new byte[16]                          stackalloc byte[16]
┌ 스택 ┐      ┌──── 힙 ────┐          ┌──────── 스택 ────────┐
│ arr ─┼────→ │ [16바이트]  │          │ buf → [16바이트]      │
└──────┘      └────────────┘          └──────────────────────┘
          메서드가 끝나도 남아 있음          메서드가 끝나면 프레임째로 사라짐
          → 나중에 GC가 수거               → GC가 할 일 없음
```

### 기본 사용

```csharp
// C# 7.2+ : Span으로 받으면 unsafe 없이 안전하게 사용 가능
Span<int> nums = stackalloc int[5];            // 스택에 int 5칸 (기본적으로 0으로 초기화됨)
nums[0] = 10;                                   // 일반 배열처럼 인덱스로 접근
// nums[5] = 1;                                 // ❌ 범위 검사가 있음 → IndexOutOfRangeException

Span<int> init = stackalloc int[] { 1, 2, 3 }; // 초기값을 바로 줄 수도 있음

// 옛날 방식 (C# 7.2 이전): 포인터로만 받을 수 있어서 unsafe 필요
// unsafe { int* p = stackalloc int[5]; }      // 범위 검사 없음 → 위험
```

### 예시: 할당 없이 숫자 → 문자 변환

```csharp
void PrintHp(int hp)
{
    Span<char> buffer = stackalloc char[16];          // 스택에 char 16칸 (힙 할당 0)

    // hp.ToString()은 호출마다 새 string 생성 → TryFormat은 버퍼에 직접 씀
    if (hp.TryFormat(buffer, out int written))         // written = 실제로 쓴 글자 수
    {
        ReadOnlySpan<char> text = buffer[..written];   // 쓴 부분만 가리키는 view (Span이라 복사 X)
        Console.Out.Write(text);                       // Span을 받는 Write 오버로드 사용
    }
}   // 메서드 종료 → buffer는 스택 프레임과 함께 자동 해제
```

### ⚠️ 주의 ① 반복문 안에서 쓰지 말 것 (가장 흔한 실수)

```csharp
// ❌ 반복마다 1KB씩 새로 잡히고, "메서드가 끝날 때" 한꺼번에 해제됨
for (int i = 0; i < 10000; i++)
{
    Span<byte> tmp = stackalloc byte[1024];   // 반복 블록이 끝나도 해제 안 됨!
}                                             // 1KB × 10000 ≈ 10MB → StackOverflowException

// ✅ 루프 밖에서 한 번 잡고 재사용 (Zero-Allocation의 "미리 할당 + 재사용"과 같은 발상)
Span<byte> tmp = stackalloc byte[1024];
for (int i = 0; i < 10000; i++)
{
    tmp.Clear();                              // 내용만 비우고 같은 메모리 재사용
}
```

> 일반 지역변수는 블록 `{ }` 단위로 스코프가 끝나지만, `stackalloc` 메모리는 **메서드 단위**로 해제됨

### ⚠️ 주의 ② 크기는 작게

- 스택은 보통 **1MB 정도** → 수백 바이트~수 KB 수준이 적당
- 크기가 실행 중에 정해지면 **상한을 두고 분기**

```csharp
const int MaxStack = 256;

Span<byte> buf = size <= MaxStack
    ? stackalloc byte[MaxStack]    // 작으면 스택 (고정 크기로 잡는 게 JIT에 유리)
    : new byte[size];              // 크면 힙으로 fallback (또는 ArrayPool 대여)

buf = buf[..size];                 // 실제로 필요한 길이만큼만 잘라서 사용
```

### ⚠️ 주의 ③ 반환 불가

- Span 문서의 `Danger()` 예시와 같은 이유 → 메서드가 끝나면 사라지는 메모리라 컴파일러가 차단

### ⚠️ 주의 ④ unmanaged 타입만 가능

```csharp
Span<int>     a = stackalloc int[4];       // ✅ 기본 값 형식
Span<Vector3> b = stackalloc Vector3[4];   // ✅ 참조를 포함하지 않는 struct
// stackalloc string[4];                   // ❌ string은 참조 형식 (GC가 추적해야 하는 대상)
```

| 구분 | `new T[n]` | `stackalloc T[n]` | `ArrayPool<T>.Shared.Rent(n)` |
|------|-----------|-------------------|-------------------------------|
| 위치 | 힙 | 스택 | 힙 (미리 만든 배열 재사용) |
| GC 부담 | 있음 | **없음** | 거의 없음 (반납 필요) |
| 크기 | 큼 OK | **작게만** | 큼 OK |
| 메서드 밖으로 전달 | ✅ | ❌ | ✅ (반납 전까지) |
| 받는 타입 | 배열 | `Span<T>` | 배열 |

> `(Unity)` Span 기반 `stackalloc`은 Unity 2021.2 이상에서 사용 가능

---

## 2. `this` vs `base`

| | `this` | `base` |
|---|---|---|
| 의미 | **현재 객체 자신** | 현재 객체의 **부모 클래스 부분** |
| 메서드 호출 | `this.Attack()` → **가상 호출** (실제 타입의 override 실행) | `base.Attack()` → **부모 구현을 직접** 호출 |
| 생성자 체이닝 | `: this(...)` → 같은 클래스의 다른 생성자 | `: base(...)` → 부모 생성자 |
| 단독 사용 | ✅ `Register(this)`처럼 자신을 전달 | ❌ `base` 자체를 값으로 넘길 수 없음 |
| static 메서드 안 | ❌ | ❌ |

### 핵심: 둘은 **같은 객체**를 가리킨다

- `base`는 "부모 객체가 따로 있다"는 뜻이 아님
- `new Dragon()` → 힙에 객체 **1개**, 그 안에 부모가 물려준 부분이 함께 들어 있음

```
힙: new Dragon() → 객체는 단 1개
┌──────────────────────────┐
│  Monster 부분 (hp, name)  │ ← base로 접근: "부모 버전의 구현으로 처리해 줘"
│  Dragon 부분              │
└──────────────────────────┘
 ↑ this: 이 객체 전체 (실제 타입 = Dragon)
```

### 예시: 생성자 순서 + 가상 호출 차이

> 복습 연결: 추상 클래스 문서의 `this.hp = hp`, `: base(30)` / 오버라이드 45번의 `base.Attack()`

```csharp
public class Monster
{
    protected string name;
    protected int hp;

    public Monster(string name, int hp)
    {
        this.name = name;      // this.name = 필드, name = 매개변수 (이름이 같을 때 구분)
        this.hp = hp;
        Console.WriteLine($"Monster 생성자: {name}");
    }

    public Monster(string name) : this(name, 100) { }   // this 체이닝: 위 생성자에 위임 (hp 기본값 100)

    public virtual void Attack() => Console.WriteLine("기본 공격");

    public void Hit() => this.Attack();   // 부모 코드 안의 this여도 '실제 객체'의 Attack 호출
}

public class Dragon : Monster
{
    public Dragon() : base("드래곤", 500)  // 부모 생성자 지정 → 부모 생성자가 먼저 실행됨
    {
        Console.WriteLine("Dragon 생성자");
    }

    public override void Attack()
    {
        base.Attack();                     // 부모 구현을 직접 호출 (가상 호출 X)
        Console.WriteLine("불 뿜기");
    }
}

Monster m = new Dragon();
// 출력: Monster 생성자: 드래곤 → Dragon 생성자   (항상 부모 → 자식 순서)

m.Hit();
// 출력: 기본 공격 → 불 뿜기
// Hit()은 Monster에 있지만 this의 실제 타입이 Dragon → Dragon.Attack() 실행
```

- 한 생성자에는 `: this(...)` / `: base(...)` 중 **하나만** 사용 가능
- `: base(...)`를 생략하면 부모의 **매개변수 없는 생성자**가 자동 호출 → 없으면 컴파일 에러

### `this`의 다른 용도

```csharp
eventBus.Subscribe(this);                       // 자기 자신을 인자로 전달 (EventBus 문서의 구독 패턴)

public int this[int index] => items[index];     // 인덱서 선언 (obj[0]처럼 접근하게 해 줌)

public static int Square(this int x) => x * x;  // 확장 메서드의 this (5.Square()) — 의미가 다른 별개 문법
```

### ⚠️ 주의 ① override 안에서 `base.`를 빼먹으면 무한 재귀 (스택 복습)

```csharp
public override void Attack()
{
    Attack();        // ❌ this.Attack()과 같음 → 자기 자신을 계속 호출
}                    // 스택 프레임이 무한히 쌓임 → StackOverflowException
```

### ⚠️ 주의 ② 생성자에서 virtual 메서드 호출 금지

부모 생성자가 **먼저** 실행되기 때문에 생기는 문제

```csharp
class Base
{
    public Base() { Init(); }                   // 이 시점에 this는 이미 Child → Child.Init() 실행
    protected virtual void Init() { }
}

class Child : Base
{
    private List<int> items;
    public Child() { items = new List<int>(); } // 이 줄은 Base 생성자가 끝난 '뒤'에 실행됨
    protected override void Init() => items.Add(1);  // ❌ items가 아직 null → NullReferenceException
}
```

> `(Unity)` 부모가 `protected virtual void Awake()`를 갖고 자식이 `override`할 때 `base.Awake();`를 빼먹으면 부모 초기화가 통째로 생략됨 → 실제로 자주 나오는 버그
