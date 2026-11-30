# 이벤트 큐 & catch

---

## 이벤트 큐 (Event Queue)

> 이벤트를 **보내는 시점**과 **처리하는 시점**을 분리하는 패턴. 보낸 이벤트는 큐(FIFO)에 쌓아두고, 나중에 정해진 타이밍(보통 매 프레임 `Update`)에 꺼내서 처리

```mermaid
flowchart LR
    subgraph OBS["옵저버 / 이벤트 버스 (즉시)"]
        S1[발신자] -- "Invoke / Publish" --> R1["수신자<br/>그 자리에서 바로 실행"]
    end
    subgraph EQ["이벤트 큐 (지연)"]
        S2[발신자] -- Enqueue --> Q[("E1 | E2 | E3 | _")]
        Q -- "Update에서 Dequeue" --> R2["수신자<br/>나중에 순서대로 처리"]
    end
```

### 복습: 옵저버 · 이벤트 버스와 비교

옵저버의 `OnHpChanged?.Invoke(hp)`나 이벤트 버스의 `EventBus.Publish(evt)`는 호출하는 순간 구독자 메서드가 **그 자리에서 바로(동기)** 실행됨. 이벤트 큐는 **실행 시점만 뒤로 미룸**

| 구분 | 옵저버 (`event`) | 이벤트 버스 | 이벤트 큐 |
|------|------------------|-------------|-----------|
| 결합도 | 구독자가 발행자 객체를 앎 | 둘 다 버스(이벤트 타입)만 앎 | 둘 다 큐만 앎 |
| 실행 시점 | **즉시** | **즉시** | **나중에** |
| 발신자 | 처리가 끝날 때까지 기다림 | 처리가 끝날 때까지 기다림 | 넣기만 하고 바로 다음 일 |
| 처리량 조절 | 불가 | 불가 | 가능 (프레임당 N개, 중복 합치기) |
| 흐름 추적 | 쉬움 | 어려움 | 더 어려움 (보낸 곳 ↔ 처리 시점까지 분리) |

> 💡 이벤트 버스의 `Publish` 안에 큐를 넣으면 **"버스 + 큐"** = 서로 모르면서(공간 분리) 처리 시점도 미루는(시간 분리) 구조가 됨

### 왜 미루나: 사운드 예시

몬스터 10마리가 한 프레임에 동시에 죽어서 `Play("die")`가 10번 즉시 실행되면 → 같은 소리가 겹쳐 볼륨 폭발 + 그 프레임이 느려짐.
큐에 쌓아두면 **같은 프레임의 같은 소리를 하나로 합칠 수 있음**

서비스 로케이터의 `IAudioService` 구현체 안에 큐를 숨기면, 사용하는 쪽 코드는 그대로

```csharp
public class QueuedAudioService : IAudioService   // 서비스 로케이터에 등록할 구현체
{
    // 재생 요청을 바로 실행하지 않고 쌓아두는 큐
    private readonly Queue<string> pending = new();

    // 1) 요청: 큐에 넣기만 하고 즉시 리턴 → 호출한 쪽은 기다리지 않음
    public void Play(string clip) => pending.Enqueue(clip);

    // 2) 처리: 게임 루프(Update)에서 매 프레임 한 번 호출
    public void Update()
    {
        var playedThisFrame = new HashSet<string>();   // 이번 프레임에 이미 재생한 소리 기록

        while (pending.Count > 0)
        {
            string clip = pending.Dequeue();            // 먼저 들어온 것부터 꺼냄 (FIFO)

            if (!playedThisFrame.Add(clip))             // 이미 재생한 소리면 Add가 false
                continue;                               // 중복이므로 건너뜀 (합치기)

            Console.WriteLine($"재생: {clip}");         // 실제 재생
        }
    }
}

// 사용하는 쪽은 바뀐 게 없음 (구현체만 교체)
ServiceLocator.Register<IAudioService>(new QueuedAudioService());
ServiceLocator.Get<IAudioService>().Play("die");   // 10번 불려도 한 프레임에 1번만 재생
```

### 링 버퍼 (원형 큐)

`Queue<T>`도 되지만, 게임에서는 **고정 크기 배열을 원형으로 돌려 쓰는 링 버퍼**를 많이 씀.
크기가 고정이라 생성 이후 **추가 `new`(힙 할당)가 없음 → GC 발생 X** (동적할당·배열 복습)

```
 배열 크기 8, head = 다음에 꺼낼 위치, tail = 다음에 넣을 위치

 [  ][  ][E1][E2][E3][  ][  ][  ]
          ↑head       ↑tail

 끝에 도달하면 인덱스를 0으로 되돌림 → (index + 1) % 배열크기
 [E7][  ][  ][  ][  ][E4][E5][E6]
      ↑tail           ↑head
```

```csharp
public class RingBuffer<T>
{
    private readonly T[] buffer;   // 고정 크기 배열 (생성 시 한 번만 할당)
    private int head;              // 다음에 꺼낼 위치
    private int tail;              // 다음에 넣을 위치
    private int count;             // 현재 들어있는 개수

    public RingBuffer(int size) => buffer = new T[size];

    public bool TryEnqueue(T item)
    {
        if (count == buffer.Length) return false;   // 꽉 참 → 실패 (예외 대신 Try 패턴)
        buffer[tail] = item;
        tail = (tail + 1) % buffer.Length;          // 끝에 도달하면 0으로 돌아감
        count++;
        return true;
    }

    public bool TryDequeue(out T item)              // out으로 꺼낸 값 전달
    {
        if (count == 0) { item = default; return false; }   // 비었음
        item = buffer[head];
        head = (head + 1) % buffer.Length;
        count--;
        return true;
    }
}
```

### 주의할 점

| 문제 | 설명 | 대응 |
|------|------|------|
| 상태가 바뀌어 있음 | "적 A가 공격" 이벤트를 처리할 때 적 A가 이미 죽었을 수도 | 처리 시점에 다시 확인 |
| 피드백 루프 | 처리 중에 같은 이벤트를 다시 넣으면 큐가 영원히 안 빔 | 처리 **시작 시점의 Count만큼만** 처리, 나머지는 다음 프레임 |
| 큐 넘침 | 링 버퍼가 꽉 참 | 버리기 / 가장 오래된 것 덮어쓰기 / 크기 늘리기 중 정책 결정 |
| 멀티스레드 | 다른 스레드에서 넣으면 꼬임 | `ConcurrentQueue<T>`, `Channel<T>` |

> 💡 **커맨드 패턴과 연결**: 큐에 커맨드 객체(`ICommand`)를 넣으면 "입력은 지금, 실행은 나중에" → 턴제 게임의 행동 예약, 네트워크 입력 동기화
>
> 💡 **IT 일반**: Windows의 **메시지 루프**(`GetMessage` → `DispatchMessage`), 서버의 **메시지 큐**(RabbitMQ, Kafka)도 같은 개념을 시스템 규모로 키운 것

---

## catch

> `try`에서 던져진(throw) 예외를 **받아서 처리하는 블록**. try 문서에서 본 전파·순서·`when`·`throw;`를 **catch 입장에서** 다시 정리

### 복습: try 문서 핵심 3줄

- 예외는 **맞는 catch를 만날 때까지** 호출 스택을 거슬러 올라감 (아무도 안 잡으면 종료)
- catch는 **위에서부터 매칭** → 구체적인 예외를 위에, `Exception`은 맨 아래 (`switch when`과 같은 원리)
- `when` 필터, 다시 던질 땐 `throw;`, 빈 catch로 삼키기 ❌

### "맞는 catch"의 기준 = 상속 관계

`catch (X e)`는 **X 타입 + X를 상속한 모든 자식 예외**를 잡음 (리스코프 치환·다형성 복습: 부모 타입 자리에 자식이 들어갈 수 있음)

```mermaid
flowchart TD
    E[Exception] --> SE[SystemException]
    E --> AE["ApplicationException (잘 안 씀)"]
    SE --> ARG[ArgumentException]
    ARG --> ANE[ArgumentNullException]
    ARG --> AOR[ArgumentOutOfRangeException]
    SE --> IOE[InvalidOperationException]
    SE --> IO[IOException]
    IO --> FNF[FileNotFoundException]
    SE --> FE[FormatException]
```

```csharp
try
{
    LoadSave(path);
}
catch (FileNotFoundException)   // 자식(구체적) → 파일만 없는 경우
{
    Console.WriteLine("세이브 파일 없음 → 새 게임 시작");
}
catch (IOException e)           // 부모 → FileNotFound를 제외한 나머지 입출력 오류 전부
{
    Console.WriteLine($"읽기 실패: {e.Message}");
}
// 순서를 반대로 쓰면 IOException이 FileNotFound까지 다 잡아버려서
// 아래 catch에 도달 불가 → 컴파일 에러 (CS0160)
```

### catch의 세 가지 형태

```csharp
catch (FormatException e) { Console.WriteLine(e.Message); }  // 1) 타입 + 변수: 예외 정보를 쓸 때
catch (FormatException)   { Console.WriteLine("숫자 아님"); } // 2) 타입만: 종류만 알면 될 때 (변수 생략)
catch                     { /* ... */ }                      // 3) 모든 예외: 정보도 못 씀 → 거의 안 씀
```

### 예외 객체에서 꺼낼 수 있는 정보

| 속성 | 내용 |
|------|------|
| `Message` | throw할 때 넣은 메시지 ("봉투 속 쪽지") |
| `StackTrace` | 예외가 거쳐 온 메서드 경로 (어디서 터졌나) |
| `InnerException` | 원인이 된 **안쪽 예외** (감싸서 다시 던졌을 때) |
| `GetType().Name` | 예외 종류 이름 |
| `ParamName` | (`ArgumentException` 계열) 문제가 된 매개변수 이름 |

```csharp
catch (Exception e)
{
    Console.WriteLine(e.GetType().Name);   // "FormatException"
    Console.WriteLine(e.Message);          // "The input string 'abc' was not in a correct format."
    Console.WriteLine(e.StackTrace);       // at Program.Main() in Program.cs:line 5 ...
    // e.ToString() → 위 정보를 한 번에 (로그용으로 가장 좋음)
}
```

### catch에서 하는 일 4가지

catch는 "에러 메시지 출력하는 곳"이 아니라, **이 예외를 여기서 어떻게 할지 결정**하는 곳

| 하는 일 | 언제 | 예시 |
|---------|------|------|
| **복구** | 대체 방법이 있을 때 | 세이브 없음 → 새 게임 시작, 네트워크 실패 → 재시도 |
| **알림** | 사용자가 알아야 할 때 | View에 "점수는 0~100" 표시 |
| **기록 후 다시 던지기** | 여기서 해결 못 하지만 흔적은 남기고 싶을 때 | `Log(e); throw;` |
| **변환해서 던지기** | 하위 계층의 예외를 상위 계층 말로 바꿀 때 | `IOException` → `SaveLoadException` |

#### 변환해서 던지기 (예외 감싸기)

```csharp
public class SaveLoadException : Exception          // 직접 만든 예외 (Exception 상속)
{
    public SaveLoadException(string msg, Exception inner)
        : base(msg, inner) { }                       // inner를 InnerException으로 보관
}

public GameData Load(string path)
{
    try
    {
        return Parse(File.ReadAllText(path));
    }
    catch (IOException e)
    {
        // 호출한 쪽은 "파일 시스템" 사정을 몰라도 되게 게임 용어로 바꿔서 던짐
        // e를 inner로 넘겨야 원래 원인(어떤 파일 오류였는지)이 사라지지 않음
        throw new SaveLoadException("세이브를 불러오지 못했습니다", e);
    }
}

// 상위 쪽: 게임 수준의 예외만 알면 됨
catch (SaveLoadException e)
{
    ShowPopup(e.Message);                       // "세이브를 불러오지 못했습니다"
    Log(e.InnerException?.Message);             // 원래 원인은 로그로
}
```

> 💡 MVC 복습: Model이 던진 예외를 Controller가 catch해서 View로 **알림** → "발견한 곳(Model) ≠ 처리할 곳(Controller)"

### catch는 어디에 둬야 하나

**"처리 방법을 아는 곳"에서만** 잡음. 모든 메서드에 try-catch를 두르는 건 ❌

```csharp
// ❌ 처리 방법도 모르면서 잡기만 함 → 결국 로그 찍고 null 리턴 → 호출한 쪽에서 NullReferenceException
string ReadName()
{
    try { return File.ReadAllText("name.txt"); }
    catch (Exception e) { Console.WriteLine(e); return null; }
}

// ✅ 중간 계층은 잡지 않고 통과 → 처리 방법을 아는 맨 위(UI, 게임 루프)에서 한 번에
```

---

## 두 키워드가 만나는 지점: 큐 처리 루프의 catch

이벤트 버스에서 `Publish`의 핸들러마다 try-catch로 감쌌던 것처럼, 이벤트 큐도 **이벤트 하나 단위로** 감싸야 함

catch가 없으면 → 이벤트 하나에서 예외 → `Update`의 루프 전체 중단 → **남은 이벤트가 큐에 그대로 쌓임** → 다음 프레임에 또 같은 지점에서 터지면 큐가 계속 불어남

```csharp
public void Update()
{
    int count = pending.Count;          // 처리 시작 시점 개수만 (피드백 루프 방지)

    for (int i = 0; i < count; i++)
    {
        var e = pending.Dequeue();      // 먼저 꺼내고 → 실패해도 큐에 다시 남지 않음
        try
        {
            Dispatch(e);                // 이벤트 타입에 맞는 핸들러 실행
        }
        catch (Exception ex)
        {
            // 이 이벤트 하나만 실패로 기록하고 다음 이벤트는 계속 처리
            Console.WriteLine($"[EventQueue] {e.GetType().Name} 처리 실패: {ex}");
        }
    }
}
```

> 이벤트 큐는 시간까지 분리되기 때문에, 예외가 났을 때 **보낸 쪽은 이미 다른 일을 하고 있음** → 보낸 쪽에서 catch할 방법이 없음.
> 그래서 처리 루프(받는 쪽)에서 잡아 **기록**하는 게 사실상 유일한 위치
