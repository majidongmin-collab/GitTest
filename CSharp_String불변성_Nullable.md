# string의 불변성 · null 연산자(int?)

## 1. string의 불변성 (Immutability)

> `string` 객체는 **한 번 만들어지면 내용을 바꿀 수 없음**. "수정"처럼 보이는 코드는 매번 **새 string 객체를 힙에 만들고** 변수가 그걸 가리키게 바꾸는 것

```csharp
string s = "Hello";
// s[0] = 'J';          // ❌ 컴파일 에러 (CS0200): 인덱서가 읽기 전용(get만 있음)

s += " World";          // 기존 "Hello"를 고치는 게 아님
                        // → "Hello World"라는 새 객체를 힙에 생성하고 s가 그걸 가리킴
                        // → 원래 "Hello"는 아무도 참조하지 않으면 GC 수거 대상
```

```
 STACK            HEAP
 +-----+          +-----------------+
 |  s  |---X----> | "Hello"         |   ← 내용은 그대로, 연결만 끊김 (GC 대상)
 |     |---+      +-----------------+
 +-----+   +----> | "Hello World"   |   ← 새로 생성된 객체
                  +-----------------+
```

### 복습: 참조 형식인데 왜 값 형식처럼 동작할까?

> 참조 형식 정리 때 "`string`은 참조 형식이지만 **불변**이라 값 형식처럼 동작"한다고 했던 이유

```csharp
// 일반 클래스 (가변): 같은 객체를 공유 → b를 바꾸면 a도 바뀜
class Box { public int Value; }

Box a = new Box { Value = 10 };
Box b = a;              // 참조 복사 → 같은 객체
b.Value = 20;           // 공유 중인 객체의 '내용'을 직접 수정
Console.WriteLine(a.Value);   // 20

// string (불변): 대입은 똑같이 참조 복사지만, 내용을 바꿀 방법이 없음
string x = "hi";
string y = x;           // 참조 복사 → 잠깐 같은 객체 "hi"를 가리킴
x = x + "!";            // "hi"를 고치는 게 아니라 새 객체 "hi!"를 만들어 x만 옮겨감
Console.WriteLine(y);   // "hi" (y는 여전히 원래 객체를 가리킴)
```

| | `Box` (가변 클래스) | `string` (불변) |
|---|---|---|
| `b = a` | 참조 복사 | 참조 복사 |
| 한쪽에서 "수정" | 공유 객체의 **내용 변경** → 양쪽 다 영향 | **새 객체 생성** 후 한쪽만 옮겨감 |
| 결과 | 값 형식과 다르게 동작 | 값 형식처럼 동작 |

> 💡 공유된 객체의 내용을 고칠 수 없으니, 참조를 공유해도 **서로 영향을 줄 수 없음**

### 왜 불변으로 설계했을까?

| 이유 | 설명 |
|------|------|
| **안전한 공유** | 여러 곳(다른 스레드 포함)에서 같은 문자열을 써도 누가 몰래 바꿀 수 없음 |
| **Dictionary 키로 안전** | 키의 내용이 바뀌면 해시값이 달라져 못 찾게 되는데, 불변이라 그럴 일이 없음 |
| **인터닝(Interning)** | 같은 리터럴은 메모리에 **한 번만** 두고 재사용 (불변이라 공유해도 안전) |

```csharp
string a = "hero";
string b = "hero";
Console.WriteLine(object.ReferenceEquals(a, b));  // True: 같은 리터럴은 인터닝되어 같은 객체

string c = new string("hero".ToCharArray());      // 실행 중에 만든 문자열은 인터닝 X
Console.WriteLine(object.ReferenceEquals(a, c));  // False: 서로 다른 객체
Console.WriteLine(a == c);                        // True: string의 ==는 '내용' 비교로 재정의됨
```

### ⚠️ 자주 하는 실수 ①: 반환값을 안 받음

- `ToUpper`, `Replace`, `Trim`, `Substring` 등은 원본을 고치지 않고 **새 문자열을 반환**

```csharp
string name = "hero";
name.ToUpper();             // ❌ 새 문자열 "HERO"를 만들었지만 아무도 안 받음 → 버려짐
Console.WriteLine(name);    // "hero"

name = name.ToUpper();      // ✅ 반환값을 다시 대입해야 함
```

### ⚠️ 자주 하는 실수 ②: 반복문 안에서 `+=` → `StringBuilder`

- 매번 새 객체 생성 + 기존 내용 전체 복사 → 반복 횟수가 늘수록 비용이 **제곱**으로 증가, GC 쓰레기 누적
- `StringBuilder`는 내부에 **가변 char 버퍼**를 두고 직접 수정

```csharp
// ❌ 1000번 반복 = 새 string 객체 1000개 생성
string log = "";
for (int i = 0; i < 1000; i++)
    log += i + ",";

// ✅ StringBuilder: 같은 버퍼에 이어 붙이고 마지막에 한 번만 string 생성
var sb = new System.Text.StringBuilder();
for (int i = 0; i < 1000; i++)
    sb.Append(i).Append(',');      // 새 객체 X, 버퍼에 추가만
string result = sb.ToString();     // 여기서 딱 한 번 string 생성
```

| 구분 | `string` | `StringBuilder` |
|------|----------|-----------------|
| 가변성 | 불변 | 가변 |
| 수정 시 | 새 객체 생성 | 내부 버퍼 수정 |
| 적합한 경우 | 몇 번 안 바뀌는 문자열 | 반복적으로 이어 붙이는 문자열 |

### 복습: 동적할당(힙)·GC · `Span`

- `(Unity)` `Update()`에서 `scoreText.text = "Score: " + score;`를 매 프레임 실행 → 매 프레임 새 string이 힙에 생성 → **GC 스파이크** 원인. 값이 **바뀔 때만** 갱신하기
- 문자열 일부만 읽을 때는 `ReadOnlySpan<char>`: `Substring`은 새 string을 만들지만 `AsSpan().Slice()`는 원본을 **복사 없이** 가리키기만 함

```csharp
string line = "HP:100";
string sub = line.Substring(3);                    // 새 string "100" 생성 (힙 할당)
ReadOnlySpan<char> span = line.AsSpan(3);          // 원본의 일부를 가리키기만 함 (할당 X)
int hp = int.Parse(span);                          // Span 그대로 파싱 가능
```

## 2. null 연산자와 `int?` (Nullable 값 형식)

### `int?` = `Nullable<int>`

> **값 형식**은 원래 `null` 불가 → "값이 없음"을 표현하려면 `T?` 사용. `int?`는 `Nullable<int>` **구조체**의 줄임말

- 참조가 아니라 **"값 + 값이 있는지 여부(bool)"** 를 함께 들고 있는 구조체 → `int?`도 여전히 **값 형식**

```csharp
// int hp = null;       // ❌ 값 형식은 null 불가
int? hp = null;         // ✅ Nullable<int>

// Nullable<T> 내부 구조 (개념)
// struct Nullable<T> where T : struct
// {
//     bool hasValue;   // 값이 있는지 여부
//     T value;         // 실제 값
// }
```

```csharp
int? score = null;

Console.WriteLine(score.HasValue);              // False: 값이 있는지 확인
// Console.WriteLine(score.Value);              // ❌ 값이 없는데 .Value → InvalidOperationException
Console.WriteLine(score.GetValueOrDefault());   // 0: 없으면 기본값
Console.WriteLine(score.GetValueOrDefault(-1)); // -1: 기본값 직접 지정

score = 100;
if (score.HasValue)
{
    int s = score.Value;        // 값이 있을 때만 꺼냄
}
// int t = score;               // ❌ int? → int 자동 변환 불가 (null일 수 있으니까)
int t = (int)score;             // 명시적 캐스트 (null이면 예외)
```

**연산 전파(Lifted operator)**: 피연산자 중 하나라도 `null`이면 결과도 `null`

```csharp
int? a = null;
int? b = a + 10;      // null (null + 10 = null)
bool big = a > 5;     // false (비교 연산은 null이면 false)
```

**언제 쓰나?** `0`도 의미 있는 값이라 "없음"과 구분해야 할 때

```csharp
// 최고 기록: 0점도 유효한 기록 → "아직 플레이 안 함"을 0으로 표현하면 안 됨
int? bestScore = null;          // null = 기록 없음
```

### null 관련 연산자 모음

| 연산자 | 이름 | 의미 |
|--------|------|------|
| `?.` | null 조건 연산자 | 왼쪽이 null이면 멤버 접근 없이 **null 반환** |
| `?[]` | null 조건 인덱서 | 배열/리스트가 null이면 null 반환 |
| `??` | null 병합 연산자 | 왼쪽이 null이면 **오른쪽 값** 사용 |
| `??=` | null 병합 할당 | 변수가 null일 때만 대입 |
| `!` | null 허용(무시) 연산자 | "null 아님"이라고 컴파일러 **경고만** 끔 (런타임 동작 없음) |
| `is null` / `is not null` | null 검사 | `==` 재정의에 영향받지 않는 순수 null 검사 |

```csharp
Player player = FindPlayer();          // null일 수도 있음

// ?. : player가 null이면 .Name에 접근하지 않고 null 반환 (NullReferenceException 방지)
string name = player?.Name;

// ?. 결과가 값 형식이면 자동으로 Nullable이 됨
int? hp = player?.Hp;                  // Hp는 int지만 player가 null일 수 있으니 int?

// ?? : null이면 대체값
string display = player?.Name ?? "Unknown";    // 이름이 없으면 "Unknown"
int realHp = player?.Hp ?? 0;                  // int? → int로 안전하게 바꾸는 흔한 패턴

// ??= : null일 때만 초기화 (지연 초기화)
List<Item> items = null;
items ??= new List<Item>();            // null이니까 새 리스트 대입
items ??= new List<Item>();            // 이미 있으니까 아무것도 안 함

// ?[] : 배열 자체가 null일 수 있을 때
int[] scores = null;
int? first = scores?[0];               // null (예외 X)
```

### 복습: 옵저버 패턴 · 이벤트 채널의 `?.Invoke`

- 옵저버 패턴과 SO 이벤트 채널에서 쓴 `OnHpChanged?.Invoke(hp);`가 바로 `?.`
- 구독자가 한 명도 없으면 이벤트(delegate)가 `null` → 그냥 `OnHpChanged(hp)`로 호출하면 `NullReferenceException`
- `?.`가 "구독자가 있을 때만 호출"을 한 줄로 처리

```csharp
// ?.Invoke는 아래 코드의 축약형 (개념)
var handler = OnHpChanged;     // 지역변수로 복사 → 검사와 호출 사이에 다른 스레드가 구독 해제해도 안전
if (handler != null)
    handler(hp);
```

### 복습: 박싱

- `int?`를 `object`로 박싱하면 특별하게 동작
  - 값이 있으면 `Nullable<int>`가 아니라 **안의 `int`만** 박싱
  - null이면 박싱 없이 그냥 `null` 참조

```csharp
int? n = 5;
object o = n;                        // Nullable<int>가 아니라 int 5가 박싱됨
Console.WriteLine(o.GetType());      // System.Int32

int? m = null;
object o2 = m;                       // 박싱 없이 null
Console.WriteLine(o2 == null);       // True
```

### ⚠️ `(Unity)` `?.`와 `??`는 파괴된 오브젝트를 못 잡음

- `UnityEngine.Object`(`GameObject`, `MonoBehaviour` 등)는 `==`를 재정의해서 `Destroy()`된 오브젝트도 `== null`이 `true`가 되게 해 둠
- `?.`, `??`, `is null`은 **재정의된 `==`를 거치지 않고** 실제 참조만 검사 → C# 쪽 껍데기 객체는 살아 있으니 null이 아니라고 판단

```csharp
Destroy(enemy.gameObject);

if (enemy == null) { }        // ✅ true: Unity가 재정의한 == 사용
enemy?.TakeDamage(10);        // ❌ 파괴됐는데 통과 → MissingReferenceException
var e = enemy ?? backup;      // ❌ 마찬가지로 파괴된 enemy를 그대로 반환

// Unity 오브젝트는 == null 또는 bool 변환으로 검사
if (enemy) enemy.TakeDamage(10);   // ✅
```

- `(Unity)` 직렬화는 `int?`를 지원하지 않음 → `[SerializeField] int? x;`는 인스펙터에 표시되지 않음

## 3. 연결: `string?` vs `int?`

> 같은 `?`가 붙지만 의미가 전혀 다름

| | `int?` | `string?` |
|---|---|---|
| 실제 타입 | `Nullable<int>` (**다른 타입**) | 그냥 `string` (**같은 타입**) |
| 원래 null 가능? | ❌ (값 형식) | ✅ (참조 형식) |
| `?`의 역할 | null을 담을 수 있게 **구조체로 감쌈** | "null일 수 있음"을 컴파일러에게 알리는 **표시** (C# 8 nullable reference types) |
| 런타임 차이 | 있음 (`HasValue`, `Value` 등) | 없음 (컴파일 경고만 달라짐) |

```csharp
#nullable enable                // nullable reference types 기능 켜기
string  a = null;               // ⚠️ 경고: null 불가로 선언했는데 null 대입
string? b = null;               // OK: null 가능하다고 표시함
int len = b!.Length;            // ! : "확실히 null 아님" → 경고만 끔
                                //     실제로 null이면 NullReferenceException은 그대로 발생
```

> 💡 **값 형식**: 원래 null 불가 → `T?`로 감싸야 null 가능 / **참조 형식**: 원래 null 가능 → `T?`는 "null일 수도 있다"는 **의도 표시**
