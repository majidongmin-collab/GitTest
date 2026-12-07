# 가비지 컬렉터(GC) 작동 원리 · Queue

---

## 1. 가비지 컬렉터(GC) 작동 원리

> 힙에서 **더 이상 아무도 쓰지 않는 객체**를 찾아 메모리를 자동으로 회수하는 런타임 기능

### 복습: 동적할당(힙)

- `new`로 만든 참조 형식 객체는 **힙**에 생성, 변수(스택)에는 **주소만** 저장
- `p = null;` → 참조가 끊김 → "이후 GC 수거 대상" ← 오늘은 이 **"이후"** 에 일어나는 일

### "안 쓰는 객체"의 기준 = 도달 가능성 (Reachability)

참조 개수를 세는 방식(참조 카운팅: C++ `shared_ptr`, Python)이 아니라, **루트(Root)에서 참조를 따라가서 닿는지**로 판단

| 루트 종류 | 예 |
|------|------|
| 스택의 지역변수 · 매개변수 | `Player p = new Player();`의 `p` |
| static 필드 | `static List<Enemy> all;` |
| CPU 레지스터 | 실행 중인 코드가 들고 있는 참조 |
| GC 핸들 | 네이티브 코드에 넘긴 객체 등 |

- 닿으면 **생존**, 닿지 않으면 **쓰레기**
- 서로만 참조하는 **순환 참조**도 루트에서 닿지 않으면 수거됨 (참조 카운팅의 약점 해결)

### 3단계: Mark → Sweep → Compact

```mermaid
flowchart LR
    subgraph ROOT["루트"]
        S["스택 지역변수"]
        ST["static 필드"]
    end
    subgraph HEAP["힙 (GC 전)"]
        A((A)) --> C((C))
        B((B))
        D((D))
        E((E)) --> F((F))
        F --> E
    end
    S --> A
    ST --> D
```

```
 1. Mark    : 루트에서 따라가며 표시           A ✔  B ✘  C ✔  D ✔  E ✘  F ✘ (E↔F 순환이어도 ✘)
 2. Sweep   : 표시 없는 객체 메모리 회수
 3. Compact : 생존자를 한쪽으로 밀어 모음 + 참조 주소 갱신

 GC 전  [A][B][C][D][E][F]
 GC 후  [A][C][D][          빈 공간          ]
                 ↑ 다음 new 위치 (포인터만 밀면 할당 끝)
```

- 압축 덕분에 빈 공간이 **한 덩어리** → `new`는 포인터 이동만 하면 돼서 **매우 빠름**
- 진짜 비용은 할당 시점이 아니라 **GC가 도는 시점**에 발생

```csharp
class Node { public Node Next; }

static Node cache;                 // static 필드 = 루트

static void Build()
{
    Node a = new Node();           // 스택의 a → 힙의 Node A
    Node b = new Node();           // 스택의 b → 힙의 Node B
    a.Next = b;                    // A → B
    b.Next = a;                    // B → A  (순환 참조)
    cache = a;                     // 루트(static)에서도 A를 가리킴
}   // Build 종료 → 지역변수 a, b 사라짐
    // 그래도 cache → A → B 경로가 있으므로 둘 다 생존

static void Clear()
{
    cache = null;                  // 루트에서 가는 길이 끊김
    // A, B는 서로를 참조하지만 루트에서 닿지 않음 → 둘 다 수거 대상
    // (참조 카운팅이었다면 서로 1씩 남아 영원히 해제 안 됨)
}
```

### 세대(Generation): 전부 검사하면 느리니까

> **세대 가설**: 대부분의 객체는 금방 죽는다 (임시 문자열, 임시 리스트, LINQ 결과 등)
> → 새 객체 영역만 자주, 오래된 영역은 가끔 검사

| 세대 | 들어가는 객체 | GC 빈도 | 비용 |
|------|------|------|------|
| **Gen 0** | 방금 `new`한 객체 | 매우 자주 | 매우 쌈 |
| **Gen 1** | Gen 0 GC에서 한 번 살아남음 | 가끔 | 중간 (완충 지대) |
| **Gen 2** | 오래 살아남음 (매니저, 캐시, static 데이터) | 드물게 | 비쌈 (**Full GC**) |
| **LOH** | 85,000바이트 이상 큰 객체 (큰 배열) | Gen 2와 함께 | 기본적으로 압축 안 함 |

GC에서 살아남으면 한 세대씩 **승격**

```csharp
var obj = new object();
Console.WriteLine(GC.GetGeneration(obj));   // 0 : 막 태어남

GC.Collect();                               // 강제 GC (테스트용, 실제 코드에선 거의 안 씀)
Console.WriteLine(GC.GetGeneration(obj));   // 1 : 한 번 살아남아 승격

GC.Collect();
Console.WriteLine(GC.GetGeneration(obj));   // 2 : 최고 세대
```

### GC는 언제 돌고, 왜 게임에서 문제인가

- 주로 **Gen 0 할당 예산이 찼을 때** 실행 (+ `GC.Collect()`, 시스템 메모리 부족)
  → `new`를 많이 할수록 GC가 자주 돎
- Mark·Compact 중에는 객체가 움직이면 안 되므로 **프로그램 스레드를 멈춤 (Stop-the-world)**
  → 게임에서 **GC 스파이크 = 프레임 끊김**

`(Unity)` .NET GC가 아니라 **Boehm GC** 사용

| 구분 | .NET GC | Unity (Boehm) |
|------|------|------|
| 세대 구분 | ✅ | ❌ → 매번 힙 전체 검사 |
| 압축 | ✅ | ❌ → 빈 공간이 조각남 (단편화) |
| 보완 | - | Incremental GC (작업을 여러 프레임에 분산) |

→ Unity에서 "`Update`에서 `new` 금지", "**오브젝트 풀링**"이 특히 강조되는 이유

### GC가 있어도 메모리 누수는 생긴다

GC 규칙은 **"도달 가능하면 살린다"** → 안 쓰는데 **참조가 남아있으면** 못 치움

| 원인 | 설명 |
|------|------|
| **이벤트 구독 해제 누락** (옵저버 · SO 이벤트 채널 복습) | `player.OnHpChanged += ui.UpdateBar;` → Player의 delegate가 UI를 **참조** → Player가 살아있는 한 UI도 생존. 그래서 `OnDisable`의 `-=`가 필수 |
| **static 컬렉션에 Add만** | static = 루트 → 들어간 객체는 영원히 생존 |
| **꺼낸 뒤에도 배열 칸에 참조가 남음** | 아래 Queue × GC ② 참고 |

### GC는 메모리만 치운다: Dispose와 구분 (finally 복습)

| 구분 | GC | `Dispose` / `using` |
|------|------|------|
| 대상 | 힙 메모리 | 파일, 소켓, DB 연결 등 OS 자원 |
| 시점 | 런타임이 알아서 (예측 불가) | 내가 정한 시점 (확정적) |
| 호출 | 자동 | 직접 or `using` (= try-finally + Dispose) |

- **파이널라이저** `~ClassName()`: Dispose를 깜빡했을 때의 최후 안전망
- 파이널라이저가 있는 객체는 **GC 한 번에 안 죽음**
  1. 수거 대상이 되면 **F-reachable 큐**에 들어감
  2. 파이널라이저 스레드가 큐에서 하나씩 꺼내 실행
  3. **다음 GC**에서야 메모리 회수 → 한 세대 더 오래 삶 (비용↑)

---

## 2. Queue

> 먼저 넣은 것이 먼저 나오는 **FIFO**(First In First Out) 자료구조. 줄 서기, 은행 번호표

### 복습: 스택(LIFO)과 반대

```
 Stack<T> (LIFO)                 Queue<T> (FIFO)

  Push ↓   ↑ Pop                Enqueue → [ 3 | 2 | 1 ] → Dequeue
     [ 3 ]  ← 마지막에 넣은 게        (뒤로 넣고)        (앞에서 꺼냄)
     [ 2 ]     먼저 나옴
     [ 1 ]
```

### 주요 멤버

| 멤버 | 하는 일 | 비어있을 때 |
|------|------|------|
| `Enqueue(x)` | 맨 뒤에 넣기 | - |
| `Dequeue()` | 맨 앞을 꺼내고 제거 | `InvalidOperationException` |
| `Peek()` | 맨 앞을 보기만 (제거 X) | `InvalidOperationException` |
| `TryDequeue(out x)` / `TryPeek(out x)` | 실패 시 `false` | 예외 없음 |
| `Count` | 개수 | 0 |
| `Contains(x)` | 포함 여부 (처음부터 훑음) | `false` |
| `Clear()` | 전부 비우기 | - |

> 💡 catch 복습: `InvalidOperationException` = "지금 상태에선 이 작업 불가". 비어있을 수 있다면 catch보다 **`TryDequeue`** (링 버퍼의 Try 패턴과 같음)

```csharp
var q = new Queue<string>();
q.Enqueue("A");                     // [A]
q.Enqueue("B");                     // [A, B]
q.Enqueue("C");                     // [A, B, C]

Console.WriteLine(q.Peek());        // A  (보기만, 큐는 그대로)
Console.WriteLine(q.Dequeue());     // A  (꺼냄 → [B, C])
Console.WriteLine(q.Count);         // 2

while (q.TryDequeue(out var item))  // 비면 false → 루프 종료
    Console.WriteLine(item);        // B, C
```

### 내부 구조 (복습: 링 버퍼)

`Queue<T>` 내부 = 이벤트 큐 문서에서 직접 만든 **링 버퍼(원형 배열)**. 차이는 **꽉 찼을 때**

| 구분 | 직접 만든 `RingBuffer<T>` | `Queue<T>` |
|------|------|------|
| 꽉 찼을 때 | `false` 반환 (크기 고정) | **2배 크기 새 배열 `new` → 복사 → 옛 배열 버림** |
| GC | 생성 후 할당 없음 | 확장할 때마다 옛 배열이 쓰레기 |

```
 용량 4, 꽉 참             용량 8 새 배열로 복사 (앞부터 다시 정렬)
 [E3][E4][E1][E2]   →    [E1][E2][E3][E4][  ][  ][  ][  ]
          ↑head                                 버려진 옛 배열 → GC 대상
```

| 연산 | 시간 복잡도 |
|------|------|
| `Enqueue` | O(1) (확장할 때만 O(n)) |
| `Dequeue` / `Peek` | O(1) |
| `Contains` | O(n) |

> 💡 `List<T>`로 줄을 흉내내 `RemoveAt(0)` 하면 뒤 요소를 전부 당겨야 해서 **O(n)**. 큐는 `head`만 이동 → **O(1)**

### 대표 활용: BFS (너비 우선 탐색)

시작점에서 **가까운 칸부터** 퍼져나가며 탐색 → "먼저 발견한 칸 먼저 처리" = FIFO
(array2D 복습: 격자 맵은 직사각형 배열 `int[,]`)

```csharp
// 0 = 길, 1 = 벽. start에서 goal까지 최단 칸 수 (못 가면 -1)
int Bfs(int[,] map, (int r, int c) start, (int r, int c) goal)
{
    int rows = map.GetLength(0), cols = map.GetLength(1);   // 직사각형 배열 크기
    var dist = new int[rows, cols];                         // 각 칸까지 거리 (0 = 미방문)
    var q = new Queue<(int r, int c)>();                    // 튜플(값 형식)을 담는 큐

    q.Enqueue(start);
    dist[start.r, start.c] = 1;                             // 시작칸 표시 (1부터 세고 마지막에 -1)

    int[] dr = { -1, 1, 0, 0 };                             // 상하좌우 이동량
    int[] dc = { 0, 0, -1, 1 };

    while (q.Count > 0)
    {
        var (r, c) = q.Dequeue();                           // 가장 먼저 발견한 칸부터 처리
        if ((r, c) == goal) return dist[r, c] - 1;          // 도착

        for (int i = 0; i < 4; i++)
        {
            int nr = r + dr[i], nc = c + dc[i];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;   // 맵 밖
            if (map[nr, nc] == 1 || dist[nr, nc] != 0) continue;          // 벽 or 이미 방문

            dist[nr, nc] = dist[r, c] + 1;                  // 한 칸 더 멂
            q.Enqueue((nr, nc));                            // 나중에 처리하도록 줄 세움
        }
    }
    return -1;                                              // 큐가 비었는데 못 찾음 = 길 없음
}
```

- Queue 대신 Stack을 쓰면 **DFS**(깊이 우선) → 최단 거리 보장 X
- 그 밖의 활용: 이벤트 큐(복습), 입력 버퍼(격투 게임 커맨드), 턴 순서, 매칭 대기열, 멀티스레드는 `ConcurrentQueue<T>`

---

## 3. 두 키워드가 만나는 지점

### ① 큐 확장 = 쓰레기 생성 → 용량 미리 지정

```csharp
var q = new Queue<Bullet>(256);   // 처음부터 256칸 → 256개까지 배열 재할당(=옛 배열 쓰레기) 없음
// 크게 늘었다가 줄었으면 q.TrimExcess()로 남는 공간 반납 가능
```

### ② 꺼낸 칸은 비워야 GC가 치울 수 있다 (링 버퍼 코드 개선)

이벤트 큐 문서의 `RingBuffer<T>.TryDequeue`는 `head`만 옮기고 **배열 칸에 참조를 남겨둠**
→ 배열이 살아있으니 꺼낸 객체도 "도달 가능" → 덮어쓸 때까지 수거 불가 (작은 메모리 누수)
→ 실제 `Queue<T>`는 꺼낸 칸을 `default`로 비움

```csharp
public bool TryDequeue(out T item)
{
    if (count == 0) { item = default; return false; }
    item = buffer[head];
    buffer[head] = default;              // ★ 추가: 칸을 비워 참조를 끊음 → GC가 수거 가능
    head = (head + 1) % buffer.Length;
    count--;
    return true;
}
```

### ③ 오브젝트 풀 = Queue로 구현하는 GC 회피 (동적할당 복습)

매번 `new` / 파괴 대신, 다 쓴 객체를 큐에 넣었다가 다시 꺼내 씀 → 새 할당이 없으니 GC가 돌 일 자체가 줄어듦

```csharp
public class BulletPool
{
    private readonly Queue<Bullet> pool;

    public BulletPool(int size)
    {
        pool = new Queue<Bullet>(size);          // 용량 미리 지정 (①)
        for (int i = 0; i < size; i++)
            pool.Enqueue(new Bullet());          // 로딩 시간에 한꺼번에 할당해 둠
    }

    public Bullet Get()
    {
        // 남은 게 있으면 재사용, 없으면 어쩔 수 없이 새로 생성
        return pool.TryDequeue(out var b) ? b : new Bullet();
    }

    public void Return(Bullet b)
    {
        b.Reset();                               // 상태 초기화 (위치, 속도 등)
        pool.Enqueue(b);                         // 버리지 않고 다시 줄 세움 → 계속 참조되므로 GC 대상 X
    }
}
```

### ④ GC 내부에도 큐가 있다

파이널라이저 대상 객체는 **F-reachable 큐**에서 대기 → 파이널라이저 스레드가 하나씩 꺼내 처리
→ 이벤트 큐와 같은 구조: **넣는 쪽(GC)** 과 **처리하는 쪽(파이널라이저 스레드)** 을 분리
