# sealed 키워드 · .NET GC 대형 객체 힙(LOH)

---

## 1. sealed 키워드

> **"여기서 상속 끝"** 이라고 못 박는 키워드. 클래스에 붙이면 **더 이상 자식 클래스를 만들 수 없고**, override 메서드에 붙이면 **더 이상 재정의할 수 없음**

### 복습: abstract와 정반대

| 구분 | `abstract` (추상 클래스 문서) | `sealed` |
|------|------|------|
| 의미 | 미완성 → **상속해서 완성해야 함** | 완성품 → **상속 금지** |
| `new`로 생성 | ❌ | ✅ |
| 상속 | **필수** | **불가** |
| 메서드에 붙이면 | 자식이 **반드시** override | 자식이 **더 이상** override 불가 |

```mermaid
classDiagram
    class Monster {
        <<abstract>>
        +Attack()* abstract
        +Die() virtual
    }
    class Dragon {
        +Attack() override
        +Die() sealed override
    }
    class Slime {
        <<sealed>>
        +Attack() override
    }
    Monster <|-- Dragon
    Monster <|-- Slime
    Dragon <|-- AncientDragon : Attack()만 재정의 가능
```

### 사용법 ① sealed 클래스

```csharp
public sealed class Slime : Monster       // 이 클래스를 끝으로 상속 사슬이 끝남
{
    public Slime() : base(30) { }
    public override void Attack() => Console.WriteLine("몸통 박치기");
}

// public class KingSlime : Slime { }     // ❌ CS0509: sealed 형식에서 파생될 수 없음
```

### 사용법 ② sealed override 메서드

**"클래스 상속은 허용하되, 이 메서드만큼은 내 구현으로 고정"**

```csharp
public class Dragon : Monster
{
    public Dragon() : base(500) { }
    public override void Attack() => Console.WriteLine("불 뿜기");

    // 부모(Monster)의 virtual Die를 재정의하면서, 아래로는 더 이상 못 바꾸게 막음
    public sealed override void Die() => Console.WriteLine("드래곤이 포효하며 쓰러짐");
}

public class AncientDragon : Dragon          // Dragon은 sealed가 아니므로 상속 OK
{
    public override void Attack() => Console.WriteLine("고대의 브레스");   // ✅ 가능
    // public override void Die() { }        // ❌ CS0239: sealed 멤버는 재정의 불가
}
```

- `sealed`는 **`override`와 함께만** 메서드에 붙일 수 있음. 처음부터 virtual이 아닌 메서드는 원래 재정의가 안 되니 막을 필요 없음 (붙이면 CS0238)

### 이미 sealed인 것들

| 대상 | 이유 |
|------|------|
| `string` | String 불변성 복습: 자식이 내부를 바꿔 **불변을 깨는 것을 막음** → 보안·해시 키 안전성 |
| 모든 **struct** | 값 형식은 상속 자체가 불가 = 암묵적으로 sealed (박싱 문서 복습: struct는 `ValueType`을 상속하는 것으로 끝) |
| `static class` | IL(컴파일 결과)에서는 `abstract sealed` = "생성도 상속도 불가" |
| `(Unity)` `GameObject` | 엔진 내부(C++)와 연결된 클래스라 마음대로 확장하면 안 됨 → 확장은 **컴포넌트**로 |

### 왜 쓰나?

**① 설계 의도 표현 (깨지기 쉬운 부모 클래스 문제 방지)**

- 상속을 허용하면 부모의 내부 구현을 바꿀 때 **어떤 자식이 깨질지 모름**
- "상속을 위한 설계를 하지 않았다면 막아라" → 상속을 고려하지 않은 클래스는 `sealed`로 두는 게 안전
- 나중에 풀기는 쉬움 (sealed 제거는 기존 코드를 안 깨뜨림), 반대는 어려움 (이미 상속한 코드가 전부 깨짐)

**② 성능: 가상 호출 제거 (Devirtualization)**

```csharp
public class Enemy { public virtual void Tick() { } }
public sealed class Bat : Enemy { public override void Tick() { /* ... */ } }

Enemy e = GetEnemy();
e.Tick();      // 실제 타입을 모름 → 가상 메서드 테이블(vtable)을 거쳐 찾아가야 함 (간접 호출)

Bat b = GetBat();
b.Tick();      // Bat은 sealed → "Bat보다 아래 타입은 존재 불가" 확정
               // → JIT/IL2CPP가 직접 호출로 바꾸고, 짧으면 인라인까지 가능
```

- `is` / 형변환 검사도 빨라짐: sealed 타입은 자식이 없으니 **타입 정확 비교 한 번**으로 끝
- `(Unity)` IL2CPP도 sealed 클래스·메서드의 가상 호출을 직접 호출로 바꿔줌 → `Update`에서 많이 불리는 메서드라면 의미 있음
- .NET 분석기 **CA1852**: "외부에 공개 안 되고 상속도 안 되는 internal 클래스는 sealed로" 권장

### 복습: 인터페이스와 함께 쓰기

sealed 클래스도 인터페이스 구현은 자유 → **"확장은 인터페이스로, 구현체는 sealed로"**

```csharp
public interface IAudioService { void Play(string clip); }   // 서비스 로케이터 문서의 서비스 계약

// 구현체는 완성품 → 상속으로 동작을 바꾸지 말고, 다른 구현이 필요하면 인터페이스를 새로 구현
public sealed class FmodAudioService : IAudioService
{
    public void Play(string clip) => Console.WriteLine($"FMOD 재생: {clip}");
}

public sealed class NullAudioService : IAudioService          // 널 서비스 (아무것도 안 함)
{
    public void Play(string clip) { }
}
```

---

## 2. .NET GC — 대형 객체 힙 (LOH, Large Object Heap)

> **85,000바이트 이상**인 객체를 따로 모아두는 힙 영역. "85KB"라고 흔히 부르지만 정확히는 **85,000바이트(≈83KiB)**, 객체 헤더 포함 크기 기준

### 복습: GC 문서의 세대 표 마지막 줄

GC 문서에서 `LOH | 85,000바이트 이상 | Gen 2와 함께 | 기본적으로 압축 안 함` 한 줄로만 넘어갔던 부분

```mermaid
flowchart LR
    N["new"] --> Q{"85,000바이트<br/>이상?"}
    Q -- 아니오 --> SOH["SOH (작은 객체 힙)<br/>Gen0 → Gen1 → Gen2<br/>압축 O"]
    Q -- 예 --> LOH["LOH<br/>처음부터 Gen2 취급<br/>압축 X (기본)"]
```

### 무엇이 LOH에 들어가나

필드 몇 개짜리 일반 객체는 85,000바이트를 넘기 어려움 → 사실상 **큰 배열**과 **긴 문자열**

| 객체 | LOH 진입 기준 (64비트) |
|------|------|
| `byte[]` | 약 85,000개 |
| `int[]` / `float[]` (4바이트) | 약 21,250개 |
| `double[]` / `long[]` (8바이트) | 약 10,625개 |
| `string` (`char` = 2바이트) | 약 42,500자 |
| `Vector3[]` (12바이트 struct) | 약 7,080개 |

```csharp
var small = new byte[84_000];
var large = new byte[85_000];                // 헤더 포함 85,000바이트 초과 → LOH

Console.WriteLine(GC.GetGeneration(small));  // 0 : 일반 객체처럼 Gen0에서 시작
Console.WriteLine(GC.GetGeneration(large));  // 2 : 태어나자마자 Gen2 (LOH는 Gen2와 함께 관리)
```

### 왜 따로 두나: 큰 객체를 옮기는 건 비싸다

GC 문서 복습: Compact = 생존자를 **복사해서** 한쪽으로 밀기 → 수 MB 배열을 매번 복사하면 너무 느림
→ 큰 객체는 **옮기지 않는 영역**에 따로

| 구분 | SOH (작은 객체) | LOH (큰 객체) |
|------|------|------|
| 시작 세대 | Gen 0 | **Gen 2** |
| 수거 시점 | Gen0 GC마다 (자주) | **Gen 2 GC(Full GC) 때만** |
| 압축 | ✅ | ❌ (기본값) → **빈 칸 목록(free list)** 으로 관리 |
| 할당 방식 | 포인터만 밀면 끝 (매우 빠름) | 맞는 빈 칸을 찾아야 함 + **메모리 0 초기화** 비용 |

### LOH의 3가지 문제

**① 짧게 쓰고 버리면 Full GC 유발**

- "큰 객체는 오래 산다"는 가정으로 Gen2에 넣은 것 → 임시 큰 배열을 반복 생성하면 가정이 깨짐
- LOH 할당량이 한도를 넘으면 **Gen 2 GC(가장 비싼 GC)** 가 돎 → GC 스파이크 복습: 큰 스파이크

```csharp
void Update()
{
    var buffer = new float[50_000];   // ❌ 200KB → 매 프레임 LOH 할당
    // ... 처리 후 버림 → 짧게 사는 LOH 객체 = 최악의 조합 (Full GC 유발)
}
```

**② 단편화 (Fragmentation)**

압축을 안 하니 중간중간 빈 칸이 생김 → 총 빈 공간은 충분해도 **연속된 큰 칸이 없으면** 새로 메모리를 늘림

```
 LOH  [ A 200KB ][  빈 100KB  ][ B 300KB ][  빈 150KB  ][ C 100KB ]

 new byte[200_000] 요청 → 빈 공간 합계 250KB인데 200KB짜리 연속 칸이 없음
                       → 힙을 새로 늘림 → 메모리 사용량 계속 증가 (OutOfMemory 위험)
```

**③ 할당 자체가 느림**: 빈 칸 탐색 + 큰 메모리를 0으로 지우는 작업

### 해결책

**① 재사용: 버퍼를 필드로 한 번만 (GC 스파이크 문서 원칙 그대로)**

```csharp
private readonly float[] buffer = new float[50_000];   // 처음 한 번만 LOH 할당 → 계속 Gen2에 살아있음 (정상 사용법)

void Update()
{
    Array.Clear(buffer, 0, buffer.Length);   // 내용만 지우고 재사용 → 할당 0
}
```

**② `ArrayPool<T>` 빌려 쓰고 반납 (제로 얼로케이션 · Span 복습)**

```csharp
using System.Buffers;

void ProcessFile(Stream stream)
{
    byte[] buf = ArrayPool<byte>.Shared.Rent(1_000_000);  // 풀에서 빌림 (요청보다 클 수 있음)
    try
    {
        int read = stream.Read(buf, 0, 1_000_000);
        Span<byte> data = buf.AsSpan(0, read);            // 실제 쓴 만큼만 Span으로 다룸 (복사 X)
        // ... data 처리
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buf);               // finally 복습: 예외가 나도 반드시 반납
    }
}
```

> 💡 오브젝트 풀(Queue 문서)과 같은 아이디어를 **배열**에 적용한 것

**③ 큰 덩어리 대신 작은 조각(Chunk)으로 나누기**

- StringBuilder 복습: 내부를 **최대 8,000자(16KB) 조각들의 연결**로 관리 → 아무리 길어져도 조각 자체는 LOH에 안 들어감
- 단, 마지막 `ToString()` 결과가 42,500자 이상이면 그 **문자열은 LOH**

**④ 용량 미리 지정 (Queue 문서 ① 복습)**

```csharp
var list = new List<Vector3>();          // ❌ 4 → 8 → 16 → ... → 8192 → 16384 (LOH 진입)
for (int i = 0; i < 10_000; i++)         //    커질 때마다 옛 배열 버림 → 큰 배열 쓰레기가 LOH에 쌓임
    list.Add(Vector3.zero);

var list2 = new List<Vector3>(10_000);   // ✅ 처음부터 한 번만 할당 → 확장·복사·쓰레기 없음
```

**⑤ 그래도 단편화됐다면 한 번만 압축 (로딩 화면 등)**

```csharp
using System.Runtime;

GCSettings.LargeObjectHeapCompactionMode = GCLargeObjectHeapCompactionMode.CompactOnce; // 다음 Full GC 때 한 번만 LOH 압축
GC.Collect();                            // 지금 Full GC 실행 → 압축 후 설정은 자동으로 Default로 돌아감
```

### 참고

- **POH (Pinned Object Heap, .NET 5+)**: 네이티브 코드에 넘기느라 **움직이면 안 되는(고정된)** 배열 전용 힙 → `GC.AllocateArray<byte>(size, pinned: true)`. 고정 객체가 SOH 압축을 방해하던 문제를 분리
- **`GCLOHThreshold`** 설정(.NET Core 3.0+)으로 85,000 기준을 올릴 수 있음 (낮출 순 없음)
- `(Unity)` Boehm GC(GC 문서 복습)에는 .NET식 LOH 구분이 없음. 하지만 Boehm은 **애초에 압축을 안 함** → 큰 배열을 반복 할당하면 단편화·스파이크는 똑같이 발생 → **재사용 · 풀링 · 용량 지정** 대책은 그대로 유효. CoreCLR 백엔드에서는 LOH 개념이 그대로 적용됨

---

## 3. 두 키워드가 만나는 지점

### ① `string`은 sealed + 불변 → 긴 문자열 수정 = LOH 쓰레기

`string`은 sealed라 "수정 가능한 string 자식"을 만들어 우회할 수도 없음 → 바꿀 때마다 **새 문자열**

```csharp
string log = new string('x', 50_000);    // 100KB → LOH
log += "\n새 로그";                       // ❌ 100KB짜리 새 문자열 생성 (LOH) + 옛 문자열은 쓰레기
                                          //    로그를 쌓을 때마다 LOH 쓰레기 → Full GC

var sb = new StringBuilder();            // ✅ 8,000자 조각 단위로 늘어남 → LOH 진입 X
sb.Append("새 로그").Append('\n');
```

### ② 큰 버퍼 관리 클래스는 sealed로

큰 배열을 쥐고 재사용하는 클래스는 **"언제 빌리고 언제 반납하는지"** 규칙이 핵심 → 자식이 override로 규칙을 깨면 LOH 누수·이중 반납 발생 → 상속을 막아 규칙 고정

```csharp
public sealed class SampleBuffer : IDisposable          // 상속 금지: 빌림/반납 규칙을 바꿀 수 없게
{
    private float[]? data;                              // Nullable 복습: 반납 후엔 null

    public SampleBuffer(int size)
        => data = ArrayPool<float>.Shared.Rent(size);   // 생성 시 풀에서 빌림 (큰 크기여도 새 LOH 할당 X)

    public Span<float> Span => data ?? throw new ObjectDisposedException(nameof(SampleBuffer));

    public void Dispose()                               // using으로 확정적 반납 (GC 문서의 Dispose 복습)
    {
        if (data is null) return;                       // 두 번 반납 방지
        ArrayPool<float>.Shared.Return(data);
        data = null;                                    // 참조 끊기 (Queue 문서 ② 복습)
    }
}

// 사용
using (var buf = new SampleBuffer(100_000))             // 400KB여도 풀 재사용 → LOH 쓰레기 없음
{
    buf.Span.Fill(0f);
}                                                       // 블록 끝 → 자동 Dispose → 반납
```

> 💡 정리: **sealed** = 클래스 설계를 고정해서 **실수와 가상 호출 비용**을 줄이고, **LOH 대책** = 큰 배열을 고정해서(재사용) **Full GC와 단편화**를 줄임. 둘 다 "바뀌지 않게 고정하면 런타임이 편해진다"는 같은 방향
