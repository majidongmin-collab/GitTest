# Span&lt;T&gt; & null 병합 할당(??=)

---

## Span&lt;T&gt;

> 연속된 메모리(배열, `stackalloc`, 문자열)의 일부를 **복사 없이** 가리키는 "창(view)". 데이터를 갖지 않고 **시작 위치 + 길이**만 가짐

### 복습: 키워드 정리 30번

- `ref struct` → **스택에서만** 존재 (클래스 필드 ❌, 박싱 ❌, 람다 캡처 ❌, `await` 넘어 사용 ❌)
- 저장하거나 비동기로 넘겨야 하면 → `Memory<T>` (32번)

```
원본 배열 (힙)   [ 10 | 20 | 30 | 40 | 50 ]
                       ↑──────────↑
Span<int>        { 시작 위치(ref), 길이 = 3 }   ← "어디서부터 몇 개"만 기억
```

### 왜 필요한가: 자를 때마다 복사되는 문제

```csharp
string line = "HP:100";
string num = line.Substring(3);   // "100"이라는 새 string이 힙에 생성 (복사 + GC 대상)
int hp = int.Parse(num);          // 필요한 건 int 하나인데 중간 string이 하나 버려짐
```

`Update()`나 패킷 처리처럼 자주 실행되는 곳에서 이러면 버려지는 객체가 계속 쌓임 → **GC 스파이크** (동적할당 7번 복습)

```csharp
ReadOnlySpan<char> line = "HP:100";       // string → 읽기 전용 Span (복사 없음)
ReadOnlySpan<char> num  = line.Slice(3);  // "100" 부분을 가리키기만 함 (새 string X)
int hp = int.Parse(num);                  // int.Parse의 Span 오버로드 → 할당 0
```

### 예시: 할당 없는 파싱

```csharp
int Sum(ReadOnlySpan<char> text)          // 예: "10,20,30"
{
    int sum = 0;
    while (true)
    {
        int comma = text.IndexOf(',');            // 다음 쉼표 위치
        if (comma < 0)                            // 쉼표가 없으면 마지막 숫자
        {
            sum += int.Parse(text);
            break;
        }
        sum += int.Parse(text.Slice(0, comma));   // 쉼표 앞부분만 잘라서 파싱
        text = text.Slice(comma + 1);             // 창문을 쉼표 뒤로 이동 (복사 X)
    }
    return sum;
}
// string.Split(',')은 string[] 1개 + string 3개를 새로 만듦 → 이 방식은 0개
```

### ⚠️ 범위 연산자 `[a..b]`의 함정

```csharp
int[] arr = { 1, 2, 3, 4, 5 };

int[]     copy = arr[1..4];           // ❌ 배열에 쓰면 새 배열 생성 (복사!)
Span<int> view = arr.AsSpan()[1..4];  // ✅ Span에 쓰면 Slice와 동일 (복사 X)
```

> 문법은 같아도 **배열 → 복사**, **Span → view**

### 왜 스택 전용(`ref struct`)이어야 하나

```csharp
Span<byte> Danger()
{
    Span<byte> buf = stackalloc byte[16];  // Danger의 스택 프레임 안의 메모리
    return buf;                            // ❌ 컴파일 에러
}   // 메서드 종료 → 스택 프레임 해제 → buf는 사라진 메모리를 가리키게 됨
```

- 스택 메모리는 **메서드가 끝나면 사라짐** (지역변수 5번 복습)
- Span이 힙으로 빠져나가면(필드·박싱·캡처) 사라진 메모리를 가리킬 위험 → 컴파일러가 **원천 차단**

### 복습 연결: ByteStream · BitConverter

`BitConverter.GetBytes(100)`(25번)은 호출마다 `byte[]`를 새로 만듦 → Span 버전은 **기존 버퍼에 바로 씀**

```csharp
using System.Buffers.Binary;

Span<byte> packet = stackalloc byte[8];                       // 힙 할당 없는 8바이트 버퍼
BinaryPrimitives.WriteInt32LittleEndian(packet, 100);         // 0~3번 바이트: hp
BinaryPrimitives.WriteSingleLittleEndian(packet[4..], 3.5f);  // 4~7번 바이트: speed

int hp = BinaryPrimitives.ReadInt32LittleEndian(packet);      // 쓴 순서대로 읽기 (ByteStream 규칙 동일)
```

> `(Unity)` Unity 2021.2 이상(.NET Standard 2.1)에서 사용 가능

---

## null 병합 할당 연산자 `??=` (C# 8+)

> **왼쪽이 null일 때만** 오른쪽 값을 대입

```csharp
a ??= b;

// 위 코드와 같은 의미
if (a is null)
    a = b;
```

### 복습: null 연산자 패밀리

| 연산자 | 의미 | 노트에서 쓴 곳 |
|--------|------|----------------|
| `?.` | null이면 호출하지 않고 null 반환 | 옵저버 `OnHpChanged?.Invoke(hp)`, 상태 패턴 `currentState?.Exit()`, catch `e.InnerException?.Message` |
| `??` | 왼쪽이 null이면 오른쪽 값을 **사용** (대입 X) | - |
| `??=` | 왼쪽이 null이면 오른쪽 값을 **대입** | 싱글톤 `instance ??= new GameManager()` |
| `!` | "null이 아님을 보장한다" (컴파일러 경고만 끔) | - |

```csharp
string name = input ?? "무명";   // ??  : 결과만 "무명", input은 여전히 null
input ??= "무명";                // ??= : input 자체에 "무명" 저장
```

### 핵심 특징

```csharp
// 1) 단락 평가: 오른쪽은 왼쪽이 null일 때만 실행
cache ??= LoadHeavyData();   // cache가 있으면 LoadHeavyData()는 호출조차 안 됨

// 2) 식의 값 = 대입 후 왼쪽 값 → 대입하면서 바로 반환 가능
return instance ??= new GameManager();

// 3) 왼쪽: 대입 가능한 것(변수, 필드, 프로퍼티, 인덱서) + null 가능한 타입
int  a = 0;    // a ??= 5;  ❌ int는 null 불가 (값 형식 29번 복습)
int? b = null;
b ??= 5;       // ✅ Nullable<int>는 가능 → b == 5
```

### 활용 1: 지연 초기화 (싱글톤 복습)

```csharp
private static GameManager instance;
public static GameManager Instance => instance ??= new GameManager();
// 처음 접근할 때만 생성, 이후엔 같은 객체 반환
```

> ⚠️ "검사 + 대입"이 **원자적이지 않음** → 두 스레드가 동시에 null을 보면 두 번 생성될 수 있음. 멀티스레드면 `Lazy<T>` (싱글톤 문제점 18번 복습)

### 활용 2: 디폴트 파라미터 보완 (13번 복습)

디폴트 파라미터는 **컴파일 타임 상수**만 가능 → `new`가 필요한 기본값은 `null` + `??=`로 대체

```csharp
// void Spawn(List<string> tags = new List<string>())  ❌ 상수가 아니라 컴파일 에러

void Spawn(string name, List<string> tags = null)   // null은 상수 → OK
{
    tags ??= new List<string>();   // 인수를 안 넘겼으면 여기서 생성
    tags.Add("Enemy");             // 이후 null 걱정 없이 사용
}
```

### 활용 3: 서비스 로케이터 결과 캐싱

```csharp
public class Player
{
    private IAudioService audio;

    // 처음 한 번만 Dictionary에서 찾고, 이후엔 필드에 저장된 값 사용
    private IAudioService Audio => audio ??= ServiceLocator.Get<IAudioService>();

    public void Jump() => Audio.Play("jump");
}
```

### ⚠️ `(Unity)` 파괴된 오브젝트 함정

- `UnityEngine.Object`는 `==`를 재정의 → **Destroy된 오브젝트도 `== null`이 true**
- 하지만 `?.`, `??`, `??=`는 재정의된 `==`를 **쓰지 않고** 진짜 null인지만 확인

```csharp
private Rigidbody rb;

void Foo()
{
    rb ??= GetComponent<Rigidbody>();   // ❌ rb가 Destroy됐어도 C# 객체는 남아 있음
                                        //    → null 아님으로 판단 → 죽은 rb 사용
                                        //    → MissingReferenceException

    if (rb == null)                     // ✅ Unity 오브젝트는 == null로 검사
        rb = GetComponent<Rigidbody>();
}
```

> 💡 **순수 C# 객체 → `??=`** / **MonoBehaviour·GameObject·컴포넌트 → `== null`**

---

## 두 키워드가 만나는 지점

### ① Span에는 `??=`를 쓸 수 없음

- `Span<T>`는 struct → null이 될 수 없음
- `ref struct`는 `Nullable<T>`의 타입 인자가 될 수 없음 → `Span<int>?`도 ❌
- "비어 있음"은 null 대신 **`IsEmpty`** 로 확인

```csharp
Span<int> s = default;          // null이 아니라 길이 0짜리 Span
Console.WriteLine(s.IsEmpty);   // True
```

### ② 함께 쓰는 패턴: "버퍼는 한 번만 만들고, 쓸 때는 잘라서"

```csharp
public class PacketWriter
{
    private byte[] buffer;   // 처음엔 null

    public Span<byte> GetBuffer(int size)
    {
        buffer ??= new byte[1024];       // ??= : 최초 1회만 힙 할당 (지연 초기화)
        return buffer.AsSpan(0, size);   // Span : 필요한 만큼만 잘라서 빌려줌 (할당 0)
    }
}
// 몇 번을 호출해도 new는 처음 한 번 → GC 부담 없음
```

| 역할 | 담당 |
|------|------|
| **언제** 만들까 (처음 필요할 때 한 번) | `??=` |
| **어떻게** 나눠 쓸까 (복사 없이) | `Span<T>` |

> 💡 이벤트 큐의 **링 버퍼**가 "고정 크기 배열을 한 번만 만들고 재사용"하던 것과 같은 발상
