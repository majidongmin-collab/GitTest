# 네임스페이스 · using 지시문 / .NET GC 세대 (Generation 0/1/2)

---

## 1. 네임스페이스와 using 지시문

> **네임스페이스 = 타입 이름 앞에 붙는 "성(姓)"**. 이름이 같은 클래스도 성이 다르면 서로 다른 타입

```
System.Random          ← .NET의 난수 클래스
UnityEngine.Random     ← Unity의 난수 클래스
MyGame.Random          ← 내가 만든 클래스
```

### 선언

```csharp
namespace MyGame.Combat          // 점(.)으로 계층 표현 (MyGame 안의 Combat)
{
    public class Weapon { }      // 풀네임: MyGame.Combat.Weapon
}

// C# 10+: 파일 범위 네임스페이스 (중괄호 없이 파일 전체에 적용)
// namespace MyGame.Combat;
// (Unity) Unity는 C# 9까지만 지원 → 이 문법 사용 불가, 블록 형태로 작성
```

**자주 하는 오해**

| 오해 | 실제 |
|------|------|
| 폴더 구조와 같아야 한다 | 관례일 뿐, 컴파일러는 상관 안 함 |
| 네임스페이스로 접근을 막을 수 있다 | 접근 제어는 `public` / `internal` 같은 **접근 제한자**의 일 |
| 네임스페이스 = dll | dll은 **어셈블리**. dll 하나에 네임스페이스 여러 개 가능 |

### using 지시문: "이 성은 생략하고 부를게"

`using`은 **타이핑을 줄여주는 기능**일 뿐. 무언가를 불러오거나(import) 메모리에 올리지 않음

```csharp
using System;                              // ① 일반: Console만 써도 System.Console로 해석
using static System.Math;                  // ② static: 클래스 이름 없이 Max(), PI 사용
using Random = UnityEngine.Random;         // ③ 별칭(alias): "Random"은 무조건 Unity 것으로 해석
// global using System;                    // ④ C# 10+: 프로젝트 전체 파일에 적용 (Unity 불가)

class Demo
{
    void Run()
    {
        Console.WriteLine(Max(3, 7));      // System.Console + Math.Max → 7
        float r = Random.Range(0f, 1f);    // 별칭 덕분에 모호하지 않음
    }
}
```

### 📌 복습: using **지시문** vs using **문** (finally)

이름만 같고 완전히 다른 기능

| 구분 | 위치 | 하는 일 |
|------|------|------|
| `using System.IO;` (지시문) | 파일 맨 위 | 이름 생략 (컴파일 때만 의미) |
| `using (var fs = ...) { }` (문) | 메서드 안 | `try-finally` + `Dispose()` → 실행 중 **자원 해제** |

```csharp
using System.IO;   // ❌ "이걸 쓰면 파일이 자동으로 닫힌다"는 착각

var fs = new FileStream("save.dat", FileMode.Open);
// 파일이 계속 잠겨 있음 → 지시문은 이름만 생략해줄 뿐 Dispose를 해주지 않음
// GC는 메모리만 회수, 파이널라이저로 닫히더라도 언제일지 모름 (F-reachable 큐 복습)

using (var fs2 = new FileStream("save.dat", FileMode.Open)) { }   // ✅ 블록 끝나면 즉시 닫힘
```

### 확장 메서드는 using이 있어야 보인다

```csharp
// using System.Linq; 가 없으면
list.Where(x => x > 0);   // ❌ CS1061: 'List<int>'에 'Where'에 대한 정의가 없습니다
```

- `Where`는 `List`의 메서드가 아니라 `System.Linq.Enumerable`의 **확장 메서드** → 그 네임스페이스를 using해야 `list.` 뒤에 나타남
- 📌 GC 스파이크 문서의 LINQ 할당 문제도 결국 이 `System.Linq`에서 시작

### 이름을 찾는 순서

컴파일러는 **안쪽 네임스페이스부터 바깥쪽으로** 찾음

```
1. 현재 타입 안의 중첩 타입
2. 현재 네임스페이스 (MyGame) 안의 타입     ← 여기서 찾으면 바로 종료
3. 바깥 네임스페이스 ...
4. 파일 맨 위 using으로 가져온 네임스페이스  ← 2에서 찾았으면 여기까지 안 옴
```

### ⚠️ 주의 ① 내 타입이 using보다 먼저 선택됨 (에러 없음)

```csharp
using UnityEngine;

namespace MyGame
{
    public class Random { public static int Range(int a, int b) => a; }   // 팀원이 만든 테스트용 클래스

    public class Spawner : MonoBehaviour
    {
        void Spawn()
        {
            int x = Random.Range(0, 10);   // ⚠️ 항상 0. 에러도 경고도 없음
            // MyGame.Random이 using UnityEngine 보다 먼저 선택됨 (이름 찾는 순서 2번)
            // → "Unity 난수가 고장났다"가 아니라 다른 타입을 부르고 있는 것
        }
    }
}
```

> 💡 확인 방법: IDE에서 `Random` 위에 **F12(정의로 이동)** 또는 마우스 오버 → 어떤 풀네임인지 확인

### ⚠️ 주의 ② 모호성 에러 CS0104 → 별칭으로 해결

```csharp
using System;
using UnityEngine;
// Random.Range(...)  → ❌ CS0104: 'UnityEngine.Random'과 'System.Random' 사이에 모호한 참조
// Debug.Log(...)     → using System.Diagnostics; 를 추가하면 같은 에러

using Random = UnityEngine.Random;   // ✅ 별칭으로 확정 (using System; 을 지우지 않아도 됨)
```

- 갑자기 이 에러가 나면 코드가 아니라 **using 목록이 바뀐 것** → IDE가 자동으로 using을 추가했는지 먼저 확인

---

## 2. .NET GC 세대 (Generation 0/1/2)

### 📌 복습 (GC · Queue 문서)

- GC의 판단 기준 = **루트에서 닿는가 (도달 가능성)**
- 수집 과정: Mark → Sweep → Compact
- 세대 표 Gen0/1/2/LOH, `GC.GetGeneration`으로 0 → 1 → 2 승격 확인

→ 오늘은 **왜 세대를 나누면 빨라지는지**, **일부만 검사하는데 어떻게 틀리지 않는지**

### 세대 가설: 객체는 대부분 젊어서 죽는다

```
객체 수
 ███
 ███                         ← 대부분 생성 직후 사망 (임시 문자열, LINQ 결과, 지역 리스트)
 ███▆▃▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▂▂▂▂  ← 소수만 오래 생존 (매니저, 캐시, 로드된 데이터)
 +-------------------------→ 수명
```

→ **새 객체 구역만 자주 검사**하면 적은 비용으로 대부분의 쓰레기 회수

### 수집 범위: 위 세대를 수집하면 아래 세대도 함께

| GC 종류 | 검사 범위 | 빈도 | 비용 |
|------|------|------|------|
| Gen0 GC | Gen0 | 매우 잦음 | 아주 작음 (보통 1ms 미만) |
| Gen1 GC | Gen0 + Gen1 | 가끔 | 작음 |
| **Gen2 GC = Full GC** | Gen0 + 1 + 2 + LOH | 드묾 | **큼** |

```mermaid
flowchart LR
    N["new"] --> G0["Gen0"]
    G0 -- "Gen0 GC 생존" --> G1["Gen1<br/>(완충 지대)"]
    G1 -- "Gen1 GC 생존" --> G2["Gen2"]
    G2 -- "Full GC 생존" --> G2
    G0 -. "죽음 (대부분)" .-> X(("회수"))
    G1 -. 죽음 .-> X
    G2 -. 죽음 .-> X
```

```
 [ Gen2 (오래된 객체, 큼) ][ Gen1 ][ Gen0 ] ← 새 객체는 여기에 포인터 이동으로 할당
                                    ▲
          Gen0 예산 초과 → Gen0 GC → 생존자는 Gen1로 승격
          Gen1 예산 초과 → Gen1 GC → 생존자는 Gen2로 승격
          Gen2 예산 초과 → Full GC → Gen2 생존자는 그대로 Gen2
```

- **예산(budget)**: 세대마다 "이만큼 할당되면 수집"하는 한도. 런타임이 생존율을 보고 자동 조절
- **Gen1 = 완충 지대**: Gen0 GC 순간에 **우연히 사용 중이던** 객체가 곧장 Gen2로 가지 않게 한 번 더 걸러줌

### 핵심 문제: Gen2 객체가 Gen0 객체를 참조하면?

```csharp
class Inventory { public Item Last; }   // Inventory는 오래 살아서 Gen2에 있음

inventory.Last = new Item();            // 새 Item은 Gen0
// Gen0 GC에서 루트(스택, static)만 따라가면 Item에 못 닿음
// → 살아있는 Item을 쓰레기로 착각해서 회수하면 큰일!
```

### 해결: 카드 테이블(Card Table) + 쓰기 장벽(Write Barrier)

```
 Gen2 영역을 작은 칸(카드)으로 나눠 표시
 [카드0][카드1][카드2][카드3] ...
          ▲ dirty
 inventory.Last = item;  ← 참조 필드에 대입할 때마다 런타임이 끼워 넣은 코드(쓰기 장벽)가
                           "Gen2의 이 칸에 젊은 객체를 가리키는 참조가 생겼을 수 있음" 표시

 Gen0 GC 시: 루트 + dirty 카드만 추가로 검사 → Gen2 전체를 안 훑어도 정확함
```

> 💡 참조 대입 비용을 아주 조금 늘리는 대신, Gen0 GC를 아주 싸게 만드는 거래

### 📌 복습: LOH · POH (sealed · LOH 문서)

| 영역 | 대상 | 특징 |
|------|------|------|
| **LOH** | 85,000바이트 이상 (큰 배열, 긴 문자열) | 처음부터 **Gen2 취급**, 기본 압축 X |
| **POH** (.NET 5+) | 고정(pin)해야 하는 배열 | 움직이면 안 되는 객체를 따로 모음 |

```csharp
var big = new byte[100_000];
Console.WriteLine(GC.GetGeneration(big));   // 2 ← 만들자마자 Gen2 (LOH)
```

→ 큰 배열을 자주 만들고 버리면 **매번 Full GC를 부르는 셈** → `ArrayPool<T>.Shared`로 재사용

### 중년의 위기 (Mid-life Crisis)

GC가 가장 싫어하는 패턴 = **Gen2까지 승격된 뒤에 죽는 객체**

```csharp
// 몇 초짜리 기록: Gen0/1 GC를 몇 번 버틸 만큼만 살다가 Gen2에서 죽음
class DamageLog
{
    private readonly List<string> recent = new();   // 계속 새 string 추가

    public void Add(string s)
    {
        recent.Add(s);
        if (recent.Count > 1000) recent.RemoveAt(0); // 오래된 것 제거
    }
}
// 각 string: 생성 → Gen0 생존 → Gen1 생존 → Gen2 승격 → 그제서야 제거
// → Gen2 쓰레기 누적 → Full GC 빈도 증가
```

| 객체 수명 | GC 입장 |
|------|------|
| 금방 죽음 | 👍 Gen0에서 싸게 회수 |
| 영원히 삶 | 👍 Gen2에 두고 거의 안 건드림 |
| **애매하게 살다 죽음** | 👎 승격 비용 + Full GC 비용 |

- 대책: **아주 짧게 쓰거나, 아예 재사용(풀링)**
- 📌 오브젝트 풀이 GC에 좋은 이유 = 할당을 줄이는 것 + 객체를 **"영원히 사는" 쪽으로 몰아주기**

### 세대 직접 관찰하기

```csharp
int g0 = GC.CollectionCount(0);   // 지금까지 Gen0 GC 횟수 (Gen1/2 GC도 Gen0을 포함하므로 같이 셈)
int g1 = GC.CollectionCount(1);
int g2 = GC.CollectionCount(2);

for (int i = 0; i < 1_000_000; i++)
{
    var tmp = new int[10];        // 즉시 버려지는 임시 배열
}

Console.WriteLine($"Gen0: {GC.CollectionCount(0) - g0}");   // 수십~수백 회 → 정상
Console.WriteLine($"Gen1: {GC.CollectionCount(1) - g1}");   // 훨씬 적음
Console.WriteLine($"Gen2: {GC.CollectionCount(2) - g2}");   // 0에 가까움 ← 이게 늘면 의심
```

### ⚠️ 주의: `GC.Collect()` 강제 호출은 해결책이 아님

```csharp
void Update()
{
    if (Time.frameCount % 60 == 0) GC.Collect();   // ❌ "GC가 게을러서 메모리가 쌓인다"는 착각
}
```

| 잘못된 판단 | 실제 |
|------|------|
| GC가 안 돌아서 메모리가 쌓인다 | GC는 돌고 있음. **참조가 남아서(도달 가능)** 못 치우는 것 |
| `GC.Collect()`로 청소하면 된다 | 매번 Full GC → 스파이크 증가 + 살아있던 임시 객체까지 억지로 Gen2로 **조기 승격** |
| Gen0 수집이 잦다 = 누수 | Gen0이 자주 도는 건 **정상**. 늘면 안 되는 건 **Gen2 횟수와 크기** |

**Gen2가 계속 커진다면 → "누가 붙잡고 있나?"** (GC · Queue 문서 복습)

- 이벤트 구독 해제 누락 (`OnDisable`의 `-=` 빠짐)
- static 컬렉션에 Add만 하고 Remove 없음
- 꺼낸 뒤에도 배열 칸에 남아 있는 참조 (링 버퍼 `TryDequeue`)

> 💡 강제 호출이 괜찮은 경우는 **로딩 화면처럼 어차피 멈춰 있는 타이밍** 정도 (GC 스파이크 문서)

### 📌 복습: Unity와의 차이

| 구분 | .NET GC | Unity (Boehm) |
|------|------|------|
| 세대 | ✅ 위 내용 전부 적용 | ❌ 매번 힙 전체 검사 |
| 카드 테이블 | ✅ | ❌ 필요 없음 (애초에 전체를 봄) |
| 결과 | 짧게 사는 임시 객체에 관대 | 임시 객체도 **전부 비용** |

→ 순수 .NET에서 "Gen0에서 죽으니 괜찮다"인 코드가 Unity에서는 **스파이크 원인**

---

## 3. 두 키워드가 만나는 지점

### 둘 다 "범위를 좁혀서 찾는 규칙"

| 구분 | 네임스페이스 · using | GC 세대 |
|------|------|------|
| 하는 일 | 이름을 **어디서 찾을지** 정함 | 쓰레기를 **어디서 먼저 찾을지** 정함 |
| 좁히는 방법 | 안쪽 네임스페이스 → 바깥 → using | Gen0 → Gen1 → Gen2 |
| 놓치면 안 되는 것 | 같은 이름의 다른 타입 (별칭으로 확정) | Gen2 → Gen0 참조 (카드 테이블로 보완) |

### `System` 네임스페이스의 GC 도구

`GC` 클래스의 풀네임은 `System.GC` → `using System;` 하나로 사용 가능

```csharp
using System;              // GC, Console 둘 다 System 소속
using System.Runtime;      // GCSettings (LOH 압축 설정 등, sealed · LOH 문서)
using System.Buffers;      // ArrayPool<T> (큰 배열 재사용)

Console.WriteLine(GC.GetGeneration(new object()));    // 0
Console.WriteLine(GC.MaxGeneration);                  // 2 (Gen0~2)
Console.WriteLine(GCSettings.IsServerGC);             // 워크스테이션 GC면 false
```

> 💡 정리: **using 지시문**은 "이 이름이 실제로 어떤 타입인가", **GC 세대**는 "이 객체를 지금 누가 붙잡고 있는가". 둘 다 겉보기(이름 · 메모리 증가)가 아니라 **실제로 무엇과 연결되어 있는지**를 확인하는 게 핵심
