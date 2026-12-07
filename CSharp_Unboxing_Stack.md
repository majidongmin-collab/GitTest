# 언박싱 & Stack

---

## 언박싱 (Unboxing)

> `object`(참조 형식) 안에 **박싱되어 있던 값 형식을 꺼내 원래 타입으로 되돌리는 것**. 박싱의 반대 과정이며 반드시 **명시적 캐스트** `(int)obj`가 필요

### 복습: 박싱 (Boxing)

값 형식을 `object`나 인터페이스 타입으로 바꾸면 **힙에 "상자"가 새로 할당**되고, 그 안에 값이 복사됨 → 자주 일어나면 GC 부담 (값 형식 / 참조 형식 / 동적할당 복습)

```
        STACK                         HEAP
  +----------------+
  | int a = 10     |
  +----------------+   ① 박싱 (암시적, 자동)
  | object o  -----+-----> [ 상자: int | 10 ]   ← 새로 할당 (GC 대상)
  +----------------+            |
  | int b = 10     | <----------+  ② 언박싱 (명시적 캐스트)
  +----------------+               타입 확인 → 값을 스택으로 복사
```

```csharp
int a = 10;
object o = a;        // 박싱: 아무것도 안 써도 자동 → 힙에 상자 생성
int b = (int)o;      // 언박싱: 반드시 (int)를 명시해야 함

b = 99;
Console.WriteLine(o); // 10 → 상자 안 값과 b는 별개 (값 형식이므로 복사본)
```

### 언박싱이 하는 일 (2단계)

1. **타입 검사**: 런타임에 상자 안 값이 **정확히 그 타입**인지 확인
2. **값 복사**: 힙의 상자에서 값을 꺼내 스택으로 복사

| 구분 | 박싱 | 언박싱 |
|------|------|--------|
| 방향 | 값 형식 → `object` | `object` → 값 형식 |
| 문법 | 암시적 (자동) | **명시적 캐스트** 필수 |
| 힙 할당 | ✅ 새 상자 생성 | ❌ (복사만) |
| 실패 가능성 | 없음 | 타입이 다르면 예외 |

> 💡 언박싱 자체는 할당이 없어 가볍지만, 보통 **박싱과 짝으로** 일어나기 때문에 둘을 합친 비용이 문제가 됨

### ⚠️ 함정: "정확히 같은 타입"으로만 꺼낼 수 있음

```csharp
object o = 10;              // int가 박싱됨

long x1 = (long)o;          // ❌ InvalidCastException — int 상자는 long으로 못 엶
long x2 = (long)(int)o;     // ✅ 먼저 int로 언박싱 → 그다음 long으로 숫자 변환

object n = null;
int y1 = (int)n;            // ❌ NullReferenceException — 열 상자가 없음
int? y2 = (int?)n;          // ✅ nullable로는 null도 꺼낼 수 있음 (y2 == null)

// 안전하게 꺼내기: 패턴 매칭 (실패해도 예외 없이 false)
if (o is int value)
    Console.WriteLine(value + 1);   // 11
```

> 평소에는 `int → long` 변환이 자연스럽게 되지만, 상자를 열 때는 **숫자 변환 규칙이 아니라 타입 검사**만 하기 때문에 실패함

### struct를 박싱하면: 꺼낸 건 복사본

```csharp
struct Point { public int X; }

Point p = new Point { X = 1 };
object o = p;               // 박싱 → 힙에 p의 복사본

Point q = (Point)o;         // 언박싱 → 또 복사본
q.X = 100;                  // q만 바뀜

Console.WriteLine(((Point)o).X);   // 1 → 상자 안의 값은 그대로
// ((Point)o).X = 5;       // ❌ 컴파일 에러: 언박싱 결과는 임시 복사본이라 수정 불가
```

### 숨어서 일어나는 박싱·언박싱

| 상황 | 이유 |
|------|------|
| `ArrayList`, `Hashtable`, 비제네릭 `Stack` 등 | 요소를 `object`로 저장 |
| `object` 매개변수에 값 형식 전달 | `string.Format("{0}", 5)` |
| struct를 인터페이스 타입으로 다룰 때 | `IComparable c = 5;` → 박싱 |
| `(Unity)` 위 상황이 `Update()`에서 반복 | 매 프레임 힙에 쓰레기 → **GC 스파이크로 프레임 끊김** |

```csharp
// ❌ 비제네릭 컬렉션: 넣을 때 박싱, 꺼낼 때 언박싱
ArrayList list = new ArrayList();
list.Add(5);                 // 박싱 (int → object)
int x = (int)list[0];        // 언박싱 (object → int)

// ✅ 제네릭 컬렉션: int를 그대로 저장 → 박싱/언박싱 없음
List<int> list2 = new List<int>();
list2.Add(5);                // 그냥 int로 저장
int y = list2[0];            // 캐스트도 필요 없음
```

> 💡 **해결책 = 제네릭**. `List<T>`, `Stack<T>`, `Queue<T>`는 타입을 정해서 저장하므로 박싱이 일어나지 않음 → 아래 Stack과 연결

---

## Stack (스택 자료구조, `Stack<T>`)

> **LIFO (Last In, First Out)**: 마지막에 넣은 것이 가장 먼저 나오는 자료구조. 접시를 쌓고 맨 위부터 꺼내는 것과 같음

```
   Push(3)        Pop() → 3      Peek() → 2 (보기만)
  +-----+
  |  3  | ← top   +-----+        +-----+
  |  2  |         |  2  | ← top  |  2  | ← top
  |  1  |         |  1  |        |  1  |
  +-----+         +-----+        +-----+
```

```csharp
var stack = new Stack<int>();   // 제네릭 → int를 그대로 저장 (박싱 없음)

stack.Push(1);                  // 맨 위에 넣기
stack.Push(2);
stack.Push(3);                  // [1, 2, 3]  ← 3이 top

int top  = stack.Peek();        // 3 : 맨 위를 보기만 함 (제거 X)
int last = stack.Pop();         // 3 : 맨 위를 꺼내면서 제거
Console.WriteLine(stack.Count); // 2

foreach (int n in stack)
    Console.Write(n);           // "21" → top부터 아래로 순회

// 빈 스택에서 Pop/Peek → InvalidOperationException
// try-catch로 잡기보다 Try 패턴이 깔끔함 (링 버퍼의 TryDequeue와 같은 방식)
if (stack.TryPop(out int v))    // 비어 있으면 false, 예외 없음
    Console.WriteLine(v);
```

| 메서드 | 동작 | 시간복잡도 |
|--------|------|-----------|
| `Push(x)` | 맨 위에 추가 | O(1) (배열이 꽉 차면 2배로 늘림) |
| `Pop()` | 맨 위를 꺼내고 제거 | O(1) |
| `Peek()` | 맨 위를 보기만 함 | O(1) |
| `TryPop` / `TryPeek` | 비어 있으면 `false` 반환 (예외 없음) | O(1) |
| `Contains(x)` | 포함 여부 검사 | O(n) |
| `Count` / `Clear()` | 개수 / 전부 비우기 | O(1) / O(n) |

- 내부는 **배열** → 배열의 끝을 top으로 쓰기 때문에 넣고 빼는 게 매우 빠름
- 중간 요소에 인덱스로 접근하는 기능은 없음 (꼭 필요하면 `List<T>` 사용)

### 복습 ①: 스택 메모리 (콜 스택)와 같은 원리

앞서 정리한 **지역변수(스택)** 의 스택도 이 자료구조와 같은 **LIFO**

```
 Main() → A() → B() 호출 시

 +---------+
 |  B()    | ← 가장 마지막에 호출 = 가장 먼저 끝남 (Pop)
 |  A()    |
 |  Main() |
 +---------+
```

- 메서드 호출 → 스택 프레임 **Push**, 메서드 종료 → 스택 프레임 **Pop** (지역변수 자동 해제)
- 재귀가 끝없이 Push만 하면 → `StackOverflowException`

### 복습 ②: Queue와 비교 (이벤트 큐)

| 구분 | `Stack<T>` | `Queue<T>` |
|------|------------|------------|
| 순서 | **LIFO** (마지막 것부터) | **FIFO** (처음 것부터) |
| 넣기 / 빼기 | `Push` / `Pop` | `Enqueue` / `Dequeue` |
| 보기만 | `Peek` | `Peek` |
| 게임 예시 | 되돌리기(Undo), UI 뒤로가기 | 이벤트 큐, 사운드 요청 처리 |

### 복습 ③: 박싱과 연결

```csharp
// ❌ System.Collections.Stack (비제네릭) — object로 저장
var old = new System.Collections.Stack();
old.Push(5);                // 박싱
int a = (int)old.Pop();     // 언박싱 (타입 틀리면 런타임 예외)

// ✅ System.Collections.Generic.Stack<T>
var s = new Stack<int>();
s.Push(5);                  // 박싱 없음
int b = s.Pop();            // 캐스트 없음, 타입 오류는 컴파일 때 잡힘
```

### 활용 ① UI 팝업 뒤로가기 `(Unity)`

```csharp
public class UIManager : MonoBehaviour
{
    // 열린 창을 쌓아두는 스택 → 가장 최근에 연 창이 top
    private readonly Stack<GameObject> openPanels = new();

    public void Open(GameObject panel)
    {
        panel.SetActive(true);
        openPanels.Push(panel);              // 새 창을 맨 위에 쌓음
    }

    public void Back()                       // ESC 키에 연결
    {
        if (openPanels.TryPop(out var top))  // 열린 창이 없으면 아무것도 안 함
            top.SetActive(false);            // 가장 마지막에 연 창부터 닫힘
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
            Back();
    }
}
// 인벤토리 → 아이템 상세 → 확인창 순서로 열면
// ESC마다 확인창 → 아이템 상세 → 인벤토리 순서로 닫힘
```

### 활용 ② 되돌리기 (커맨드 패턴 + Stack)

```csharp
public interface ICommand
{
    void Execute();   // 실행
    void Undo();      // 실행 취소
}

public class MoveCommand : ICommand
{
    private readonly Transform target;
    private readonly Vector3 offset;

    public MoveCommand(Transform target, Vector3 offset)
    {
        this.target = target;
        this.offset = offset;
    }

    public void Execute() => target.position += offset;   // 이동
    public void Undo()    => target.position -= offset;   // 반대로 이동
}

public class CommandHistory
{
    private readonly Stack<ICommand> history = new();     // 실행한 커맨드 기록

    public void Run(ICommand cmd)
    {
        cmd.Execute();
        history.Push(cmd);                                // 실행한 것을 위에 쌓음
    }

    public void Undo()
    {
        if (history.TryPop(out var cmd))                  // 가장 최근 커맨드부터
            cmd.Undo();                                   // 되돌림
    }
}
```

> 💡 이벤트 큐에서는 커맨드를 **Queue**에 넣어 "나중에 순서대로 실행", 여기서는 **Stack**에 넣어 "최근 것부터 되돌리기" → 같은 커맨드 객체라도 담는 자료구조에 따라 용도가 달라짐

### 그 밖의 활용

| 용도 | 설명 |
|------|------|
| DFS (깊이 우선 탐색) | 미로·그래프 탐색, 재귀 대신 `Stack`으로 구현하면 콜 스택 오버플로 방지 |
| 괄호 짝 검사 | `(`는 Push, `)`가 나오면 Pop해서 짝 확인 → 컴파일러·수식 계산기 |
| 상태 스택 (Pushdown FSM) | 일시정지 메뉴를 Push → 닫으면 Pop해서 이전 상태(게임 플레이)로 복귀 |
| 브라우저 뒤로가기 | 방문한 페이지를 Push, 뒤로가기 시 Pop |

---

> 💡 **한 줄 정리**: 언박싱은 "상자에서 꺼내기"이며 **정확한 타입 검사 + 복사**가 핵심. `Stack<T>`는 **제네릭이라 박싱 없이** LIFO를 쓰게 해 주는 도구이고, 콜 스택과 같은 원리
