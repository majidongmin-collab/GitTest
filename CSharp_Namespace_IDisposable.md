# 네임스페이스 · IDisposable과 using

---

## 들어가기: 같은 `using`, 다른 의미

```csharp
using System.Collections.Generic;          // ① using 지시문: 네임스페이스를 가져옴 (파일 맨 위)

using (var fs = File.OpenRead("a.txt"))    // ② using 문: 블록이 끝나면 Dispose 호출 (메서드 안)
{
}
```

| 구분 | 위치 | 하는 일 | 동작 시점 |
|------|------|------|------|
| **using 지시문** | 파일 상단 / 네임스페이스 안 | 긴 이름 생략 | **컴파일 시** (실행 시 아무 일도 안 함) |
| **using 문 / 선언** | 메서드 안 | 자원 자동 정리 | **실행 시** (try-finally 생성) |

---

## 1. 네임스페이스 (namespace)

> 클래스, 구조체, 인터페이스 같은 형식을 **논리적으로 묶는 이름 공간**. 폴더처럼 구분해서 **이름 충돌을 막음**

### 왜 필요한가

```csharp
namespace Game.Combat
{
    public class Damage { }       // 실제 이름(전체 이름): Game.Combat.Damage
}

namespace Game.UI
{
    public class Damage { }       // 실제 이름: Game.UI.Damage → 이름이 같아도 충돌 없음
}
```

- 형식의 진짜 이름 = **네임스페이스.형식명** (예: `List<T>` → `System.Collections.Generic.List<T>`)
- `using` 지시문은 "이 네임스페이스는 앞에 안 붙이겠다"는 **축약 선언**일 뿐 → 실행 성능과 무관

```mermaid
flowchart TD
    G["Game"] --> C["Game.Combat"]
    G --> U["Game.UI"]
    C --> D1["Damage<br/>(Game.Combat.Damage)"]
    U --> D2["Damage<br/>(Game.UI.Damage)"]
```

### 네임스페이스를 쓰는 여러 방법

```csharp
using System;                              // 기본: System 안의 형식을 이름만으로 사용
using static System.Math;                  // using static: 정적 멤버를 클래스명 없이 사용 → Max(1, 2)
using Random = UnityEngine.Random;         // 별칭(alias): 이름이 겹칠 때 하나를 지정

namespace Game.Combat                      // 점(.)으로 중첩 = namespace Game { namespace Combat { } }
{
    public class Attack
    {
        void Hit()
        {
            int big = Max(3, 5);                         // using static 덕분에 Math. 생략
            float r = Random.Range(0f, 1f);              // 별칭 → UnityEngine.Random으로 확정
            var sr = new System.Random();                // 전체 이름으로 직접 지정해도 됨
            bool eq = global::System.Object.Equals(1, 1); // global:: = 최상위부터 찾으라는 뜻 (이름이 가려졌을 때)
        }
    }
}
```

### `(Unity)` 자주 겪는 충돌: `Random`

```csharp
using System;
using UnityEngine;

float r = Random.Range(0f, 1f);   // ❌ CS0104: System.Random과 UnityEngine.Random 중 어느 것인지 모호
```

- 해결: **별칭** `using Random = UnityEngine.Random;`
- `Object`, `Debug`(System.Diagnostics) 등도 같은 이유로 겹침

### 네임스페이스 ≠ 어셈블리 ≠ 접근 제한

| 개념 | 성격 | 예 |
|------|------|------|
| **네임스페이스** | **논리적** 이름 묶음 | `Game.Combat` |
| **어셈블리** | **물리적** 빌드 결과물 (.dll) | `Assembly-CSharp.dll`, Unity의 asmdef |
| **`internal`** | **어셈블리** 단위 접근 제한 | 네임스페이스 단위로 막는 기능은 없음 |

- 어셈블리 하나에 네임스페이스 여러 개 가능, 네임스페이스 하나가 여러 dll에 나뉠 수도 있음
- 네임스페이스를 안 적으면 **전역 네임스페이스** → Unity 기본 스크립트가 이 상태라 프로젝트가 커지면 이름이 겹침
- C# 10의 `namespace Game.Combat;`(파일 범위 네임스페이스), `global using`은 **Unity(C# 9)에선 사용 불가**

> 💡 **복습: 인터페이스 · 서비스 로케이터**
> `IAudioService` 같은 인터페이스와 구현체는 보통 `Game.Services`처럼 **역할별 네임스페이스**로 나눔
> → 파일 위의 `using` 목록만 봐도 이 파일이 무엇에 의존하는지 보임

---

## 2. IDisposable과 using

> `IDisposable` = **"다 쓰고 나면 정리가 필요한 객체"** 라는 약속. 메서드는 `void Dispose()` 하나

### 복습: GC는 메모리만 치운다 (GC 작동 원리)

| 구분 | GC | `Dispose` |
|------|------|------|
| 대상 | 힙 메모리 | 파일 핸들, 소켓, DB 연결, 네이티브 메모리 |
| 시점 | 언제 올지 모름 | **내가 정한 시점** (확정적) |
| 호출 | 자동 | 직접 or `using` |

- 파일을 열어둔 객체는 GC가 언젠가 치울 때까지 **파일 잠금 유지** → 그 사이 같은 파일을 열면 `IOException`
- 그래서 다 쓴 즉시 `Dispose`로 **바로 반납**

### using = try-finally + Dispose (finally 복습)

```csharp
using (var reader = new StreamReader("save.txt"))
{
    string line = reader.ReadLine();     // 여기서 예외가 나도
}                                        // 블록을 나갈 때 반드시 Dispose

// ↓ 컴파일러가 바꿔주는 코드 (개념)
var reader = new StreamReader("save.txt");
try
{
    string line = reader.ReadLine();
}
finally
{
    if (reader != null)                  // null이면 Dispose 생략 → using에 null을 넣어도 예외 없음
        ((IDisposable)reader).Dispose();
}
```

```mermaid
flowchart LR
    A["using 진입<br/>(자원 생성)"] --> B["블록 실행"]
    B -->|정상 종료| F["finally:<br/>Dispose()"]
    B -->|return / break| F
    B -->|예외 발생| F
    F --> E["블록 밖으로"]
```

### using 문 vs using 선언 (C# 8, Unity 사용 가능)

```csharp
void Save()
{
    using var fs = new FileStream("a.dat", FileMode.Create);  // 중괄호 없이 선언만
    using var bw = new BinaryWriter(fs);

    bw.Write(100);
    bw.Write(3.5f);
}   // ← 메서드(스코프)가 끝날 때 Dispose. 순서는 선언의 역순: bw → fs
```

| 형태 | Dispose 시점 | 특징 |
|------|------|------|
| `using (...) { }` | 블록 끝 | 정리 시점을 좁게 조절 가능 |
| `using var x = ...;` | 둘러싼 스코프 끝 | 들여쓰기가 줄어듦 |

- 여러 자원은 **나중에 만든 것부터 먼저 정리** (LIFO, 스택 복습) → 감싸는 쪽(bw)이 안쪽(fs)보다 먼저 닫혀야 하므로 자연스러운 순서
- using 변수는 **읽기 전용** → 다른 값 재대입 불가

### 직접 구현 ① 기본형: 다른 IDisposable을 들고 있을 때 (대부분 이걸로 충분)

```csharp
public class SaveSlot : IDisposable
{
    private FileStream _stream;    // 내부에 OS 파일 핸들을 가진 객체
    private bool _disposed;        // 정리 여부 플래그

    public SaveSlot(string path)
    {
        _stream = new FileStream(path, FileMode.OpenOrCreate);
    }

    public void Write(byte[] data)
    {
        if (_disposed)                                            // 정리된 뒤 사용하려 하면
            throw new ObjectDisposedException(nameof(SaveSlot));  // 전용 예외 (throw 복습)
        _stream.Write(data, 0, data.Length);
    }

    public void Dispose()
    {
        if (_disposed) return;     // 여러 번 호출돼도 안전해야 함 (규약)
        _stream?.Dispose();        // 내가 가진 자원을 정리 (?. 복습)
        _stream = null;            // 참조도 끊어 GC가 수거할 수 있게
        _disposed = true;
    }
}
```

### 직접 구현 ② 전체 Dispose 패턴: `IntPtr` 같은 비관리 자원을 직접 가질 때만

```csharp
public class NativeBuffer : IDisposable
{
    private IntPtr _ptr;           // 네이티브 메모리 (GC가 모르는 자원)
    private bool _disposed;

    public NativeBuffer(int size) => _ptr = Marshal.AllocHGlobal(size);

    public void Dispose()
    {
        Dispose(true);             // 내가 직접 호출함 → 관리 자원도 정리
        GC.SuppressFinalize(this); // 이미 정리했으니 파이널라이저는 생략하라고 알림
    }

    ~NativeBuffer()                // 파이널라이저: Dispose를 깜빡했을 때의 최후 안전망
    {
        Dispose(false);            // GC가 호출함 → 비관리 자원만 정리
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;
        if (disposing)
        {
            // 관리 자원(다른 IDisposable) 정리.
            // 파이널라이저 실행 중에는 그 객체들이 이미 정리됐을 수 있으므로 disposing == true일 때만 건드림
        }
        Marshal.FreeHGlobal(_ptr); // 비관리 자원은 어느 경로로 오든 반드시 해제
        _ptr = IntPtr.Zero;
        _disposed = true;
    }
}
```

| 호출 경로 | `disposing` | 관리 자원 정리 | 비관리 자원 정리 |
|------|:---:|:---:|:---:|
| 내가 `Dispose()` 호출 | `true` | ✅ | ✅ |
| GC가 파이널라이저 호출 | `false` | ❌ (이미 정리됐을 수 있음) | ✅ |

> 💡 **GC 복습: F-reachable 큐**
> 파이널라이저가 있는 객체는 GC 한 번에 안 죽고 **한 세대 더 살아남음**
> → `GC.SuppressFinalize`로 큐에 안 들어가게 해서 추가 비용 제거

### `(Unity)` 실전 예시

```csharp
// NativeArray: 네이티브 메모리 사용 → Dispose 안 하면 콘솔에 누수 경고
using (var arr = new NativeArray<int>(100, Allocator.Temp))
{
    arr[0] = 5;
}   // 자동 Dispose

// UnityWebRequest도 IDisposable
IEnumerator Load(string url)
{
    using (var req = UnityWebRequest.Get(url))
    {
        yield return req.SendWebRequest();      // 코루틴 안에서도 using 정상 동작
        Debug.Log(req.downloadHandler.text);
    }
}
```

### 복습 연결: struct + using은 박싱이 없다 (Boxing · Zero-Allocation)

```csharp
public struct Timer : IDisposable
{
    public void Dispose() { /* 측정 종료 등 */ }
}

using (var t = new Timer()) { }   // 컴파일 시점에 형식을 알므로 Dispose를 직접 호출 → 박싱 없음
IDisposable d = new Timer();      // ❌ 인터페이스 변수에 담으면 박싱 (힙 할당)
```

- `foreach`가 `List<T>`의 struct 열거자를 쓴 뒤 Dispose하는 것도 같은 원리 → 할당 없음

### 응용: 구독 해제를 IDisposable로 (이벤트 버스 · SO 이벤트 채널 복습)

```csharp
public class EventChannel<T>
{
    private Action<T> _handlers;

    public IDisposable Subscribe(Action<T> handler)
    {
        _handlers += handler;
        return new Unsubscriber(() => _handlers -= handler);  // "해제하는 방법"을 객체로 돌려줌
    }

    public void Raise(T value) => _handlers?.Invoke(value);

    private class Unsubscriber : IDisposable
    {
        private Action _onDispose;
        public Unsubscriber(Action onDispose) => _onDispose = onDispose;

        public void Dispose()
        {
            _onDispose?.Invoke();  // -= 실행
            _onDispose = null;     // 두 번 호출 방지
        }
    }
}

// 사용 측: 토큰 하나만 들고 있다가 Dispose하면 끝 → "-= 누락" 실수(메모리 누수) 방지
IDisposable _sub;
void OnEnable()  => _sub = channel.Subscribe(OnHit);
void OnDisable() => _sub?.Dispose();
```

### 자주 하는 실수

| 실수 | 결과 |
|------|------|
| `using` 블록 안에서 만든 객체를 `return`으로 밖에 넘김 | 받는 쪽에선 **이미 Dispose된 객체** → `ObjectDisposedException` |
| using 없이 생성 후 Dispose 전에 예외 발생 | 자원 누수 → using이 필요한 이유 |
| Dispose를 두 번 호출하면 에러 나게 구현 | 규약 위반. 두 번째 호출은 아무 일도 안 해야 함 |
| "GC가 알아서 해주겠지" | 메모리만 치움. 파일 잠금 · 네이티브 메모리는 그대로 |
