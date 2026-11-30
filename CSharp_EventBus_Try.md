# 이벤트 버스 & try (예외 처리)

---

## 이벤트 버스 (Event Bus)

이벤트를 **보내는 쪽(Publisher)**과 **받는 쪽(Subscriber)**이 서로를 전혀 모르고, 중간의 **버스**만 통해 메시지를 주고받는 구조.
"누가 듣든 말든 **일어난 일을 방송**한다."

```mermaid
flowchart LR
    P1[Player] -- "Publish(PlayerDied)" --> B((Event Bus))
    P2[Enemy] -- "Publish(EnemyKilled)" --> B
    B --> S1[UI: 게임오버 화면]
    B --> S2[Sound: 사망 효과음]
    B --> S3[Achievement: 업적 체크]
```

### "버스" = 여럿이 함께 쓰는 공용 통로

컴퓨터 하드웨어의 **시스템 버스**에서 따온 이름.

| 버스 없음 (일대일 연결) | 버스 있음 (공용선) |
|---|---|
| 장치 N개 → 연결선 N×(N-1)/2개 | 모두 버스 하나에만 연결 |
| 장치 추가 = 기존 장치 전부에 선 추가 | 장치 추가 = 버스에 하나만 꽂으면 끝 |

이벤트 버스도 같은 원리: 객체끼리 직접 참조하지 않고 **버스에만 연결** → 새 시스템을 추가해도 기존 코드 수정 없음.

> 💡 **CAN 버스**(자동차·임베디드 통신)와 거의 같은 방식. 메시지에 받는 사람 주소 없이 **메시지 ID**만 붙여 흘리고, 각 노드가 관심 있는 ID만 골라 처리.
> CAN의 메시지 ID ≈ 이벤트 버스의 **이벤트 타입** (`PlayerDied` 등)

### 왜 쓰나

```csharp
// 버스 없이 직접 호출
void Die()
{
    ui.ShowGameOver();      // Player가 UI를 알아야 함
    sound.Play("death");    // Player가 Sound를 알아야 함
    achievement.Check();    // 시스템이 늘어날 때마다 Player를 수정해야 함
}

// 버스 사용
void Die()
{
    EventBus.Publish(new PlayerDied("동민", 1200));   // "나 죽었어"만 알리면 끝
}
```

### 구현

```csharp
public static class EventBus
{
    // 이벤트 타입별로 구독자(핸들러) 목록을 보관
    // 예: typeof(PlayerDied) → [UI 핸들러, Sound 핸들러, ...]
    private static readonly Dictionary<Type, List<Delegate>> _handlers = new();

    // 구독: "T 타입 이벤트가 오면 handler를 실행해 줘"
    public static void Subscribe<T>(Action<T> handler)
    {
        if (!_handlers.TryGetValue(typeof(T), out var list))      // 이 타입의 목록이 아직 없으면
            _handlers[typeof(T)] = list = new List<Delegate>();   // 새로 만들어 등록
        list.Add(handler);
    }

    // 구독 해제: 더 이상 안 들을 때 (안 하면 메모리 누수)
    public static void Unsubscribe<T>(Action<T> handler)
    {
        if (_handlers.TryGetValue(typeof(T), out var list))
            list.Remove(handler);
    }

    // 발행: T 타입을 구독한 모든 핸들러에게 이벤트 전달
    public static void Publish<T>(T evt)
    {
        if (!_handlers.TryGetValue(typeof(T), out var list)) return;   // 구독자 없으면 그냥 끝

        foreach (var h in list.ToArray())   // 순회 중 구독 해제돼도 안전하게 복사본 사용
        {
            try
            {
                ((Action<T>)h)(evt);        // 저장해 둔 Delegate를 원래 타입으로 바꿔 실행
            }
            catch (Exception e)
            {
                // 한 구독자의 실패가 다른 구독자에게 번지지 않게 격리 (아래 try 참고)
                Console.WriteLine($"[EventBus] {typeof(T).Name} 처리 중 오류: {e.Message}");
            }
        }
    }
}

// 이벤트 = "무슨 일이 일어났는지"를 담은 데이터 묶음
public record PlayerDied(string Name, int Score);
```

```csharp
// 구독 (UI 쪽) - Player의 존재를 모름, PlayerDied 타입만 앎
EventBus.Subscribe<PlayerDied>(e => Console.WriteLine($"{e.Name} 게임오버! 점수: {e.Score}"));

// 발행 (Player 쪽) - 누가 듣는지 모름
EventBus.Publish(new PlayerDied("동민", 1200));
```

### C# `event` 키워드와 차이

| | C# `event` | Event Bus |
|---|---|---|
| 구독 | `player.OnDied += Handler;` | `EventBus.Subscribe<PlayerDied>(Handler);` |
| 구독자가 알아야 하는 것 | **발행자 객체** (`player`) | **이벤트 타입**만 |
| 결합도 | 발행자 ↔ 구독자 연결 | 둘 다 버스만 앎 |

### 복습: 서비스 로케이터와 비교

- **서비스 로케이터**: "오디오 서비스 줘" → **꺼내서 직접 호출** (요청, 1:1)
- **이벤트 버스**: "플레이어 죽었음" → 듣는 쪽들이 **알아서 반응** (알림, 1:N)

### 복습: MVC와 비교

목표(서로 모르게 해서 결합도 낮추기)는 같지만 **층위가 다른 개념**.

| | MVC | 이벤트 버스 |
|---|---|---|
| 답하는 질문 | **누가 무슨 일을 하나?** (역할 분담) | **어떻게 연락하나?** (전달 방식) |
| 종류 | 구조 패턴 (설계도) | 통신 패턴 (연락 수단) |
| 상대를 아는가 | Controller는 Model·View를 앎 (인터페이스로라도) | 서로 전혀 모름 |
| 호출 방식 | **지명 호출** `_view.ShowList()` | **방송** `Publish(evt)` |
| 받는 쪽 수 | 정확히 1 | 0 ~ N |
| 흐름 추적 | 쉬움 | 어려움 |

> - **MVC** = 회사 조직도 (팀별 역할 나누기)
> - **이벤트 버스** = 사내 공지 게시판 (누가 읽을지 모르고 공지만 올림)

**같이 쓰기**: MVC 구조 안에서 연락 수단으로 이벤트 버스 사용 가능

```csharp
public record ScoreChanged(Student Student);   // "점수가 바뀌었다"는 사실만 담은 이벤트

// ── Model ──
public void SetScores(int kor, int eng)
{
    if (kor < 0 || kor > 100 || eng < 0 || eng > 100)
        throw new ArgumentException("점수는 0~100 사이여야 합니다.");   // 규칙 검사는 여전히 Model
    Kor = kor; Eng = eng;
    EventBus.Publish(new ScoreChanged(this));   // 화면이 있는지 몇 개인지 모른 채 방송만
}

// ── View ──
public ConsoleView()
{
    // "점수 변경" 방송을 구독 → 오면 스스로 화면 갱신
    EventBus.Subscribe<ScoreChanged>(e =>
        Console.WriteLine($"{e.Student.Name} 평균 {e.Student.Average}"));
}

// ── Controller ──
student.SetScores(kor, eng);   // 요청만 하면 끝, _view.ShowList(...) 호출 불필요
```

→ "점수 바뀌면 로그도 남기자" → 로그 클래스가 `Subscribe`만 하면 됨. M·V·C 어디도 수정 없음.
→ 단, 작은 프로그램은 직접 호출이 **흐름이 한눈에 보여서** 더 나음. 반응할 쪽이 여럿이거나 계속 늘어날 때 사용.

### 주의할 점

- **흐름 추적 어려움**: `Publish` 한 줄로는 누가 반응하는지 안 보임. 남용하면 디버깅 지옥
- **구독 해제 필수**: 사라진 객체의 구독이 남으면 메모리 누수 / 파괴된 객체 접근 오류 (Unity: `OnEnable` 구독, `OnDisable` 해제)
- **실행 순서 보장 없음**: 구독자끼리 순서에 의존하면 안 됨

---

## try (예외 처리)

### 기본 구조

```csharp
try
{
    int n = int.Parse(input);          // 예외가 날 수 있는 코드
}
catch (FormatException e)              // 구체적인 예외 먼저
{
    Console.WriteLine("숫자가 아님");
}
catch (Exception e)                    // 일반적인 예외는 마지막에
{
    Console.WriteLine($"알 수 없는 오류: {e.Message}");
}
finally
{
    Console.WriteLine("정리 작업");    // 예외가 나든 안 나든, return을 해도 실행
}
```

- **catch 순서**: 위에서부터 매칭. `Exception`을 맨 위에 두면 아래 catch는 도달 불가 → 컴파일 에러

### throw: 예외를 던지기

**"문제가 생겼다"고 예외를 던지는 명령어.** 만나는 즉시 메서드 중단 → 호출한 쪽으로 거슬러 올라가며 `catch`를 찾음.

```csharp
public void SetScores(int kor, int eng)
{
    if (kor < 0 || kor > 100)
        throw new ArgumentException("점수는 0~100 사이여야 합니다.");
        // ↑ 예외 객체를 만들어(new) 던짐(throw). 이 줄 이후는 실행 안 됨
    Kor = kor;
}
```

| | `return` | `throw` |
|---|---|---|
| 의미 | 정상 종료, 결과는 이거 | 비정상, 더 진행 못 함 |
| 이동 | 바로 위 호출자에게만 | `catch`를 만날 때까지 **여러 단계를 건너뛰며** 올라감 |
| 무시 | 반환값 무시 가능 | 무시 불가 (안 잡으면 프로그램 종료) |

- `int.Parse("abc")`의 `FormatException`도 .NET 내부에서 `throw`한 것
- **throw는 출력이 아님**: 메시지는 예외 객체 안에 **저장만** 됨 (쪽지를 봉투에 넣어 던지는 것). 받는 쪽이 `e.Message`로 꺼내야 화면에 보임

### 예외 전파: 누군가 잡으면 계속, 아무도 안 잡으면 종료

```mermaid
flowchart TD
    A[예외 발생] --> B{현재 메서드에<br/>맞는 catch?}
    B -- 예 --> OK[처리 후 계속 실행 ✅]
    B -- 아니오 --> C[finally 실행 후<br/>호출자로 이동]
    C --> D{호출자에<br/>맞는 catch?}
    D -- 예 --> OK
    D -- "아니오 (계속 위로)" --> E[Main까지 아무도 안 잡음]
    E --> F[프로그램 종료 💥]
```

```csharp
static void Main()
{
    try
    {
        A();
    }
    catch (Exception e)                                  // ③ 여기서 잡힘 → 전파 끝
    {
        Console.WriteLine($"Main에서 잡음: {e.Message}"); //    봉투를 열어 "B에서 문제"를 처음 꺼냄
    }
    Console.WriteLine("프로그램 계속 실행");              // ④ 정상 진행
}

static void A()
{
    try   { B(); }
    finally { Console.WriteLine("A의 finally"); }        // ② catch는 없지만 finally는 실행 → 예외는 계속 위로
    Console.WriteLine("A 나머지");                       // 실행 안 됨 (예외가 지나가는 중)
}

static void B()
{
    throw new InvalidOperationException("B에서 문제");   // ① 예외 발생 (출력 없음, 메시지만 저장)
}
```

| 순서 | 실행되는 코드 | 화면 출력 |
|---|---|---|
| ① | B의 `throw` | (없음) |
| ② | A의 `finally` | `A의 finally` |
| ③ | Main의 `catch` | `Main에서 잡음: B에서 문제` |
| ④ | Main의 다음 줄 | `프로그램 계속 실행` |

**Main의 try-catch를 없애면** → 아무도 안 잡음 → 강제 종료

```
Unhandled exception. System.InvalidOperationException: B에서 문제
   at Program.B() in Program.cs:line 20      ← 스택 트레이스 = 예외가 거쳐 온 경로
   at Program.A() in Program.cs:line 10
   at Program.Main() in Program.cs:line 3
```

> ⚠️ 끝까지 **아무도 안 잡으면 finally 실행이 보장되지 않음** (.NET이 바로 종료할 수 있음). finally에 중요한 정리를 맡기려면 어딘가에서 반드시 catch해야 함.

**환경별 "끝까지 안 잡혔을 때"**

| 환경 | 반응 |
|---|---|
| 콘솔 앱 | 프로그램 종료 |
| WinForms | 오류 대화상자 (계속 / 끝내기) |
| Unity | 에러 로그 + **그 메서드만** 중단, 게임은 계속 |
| ASP.NET Core | 그 요청만 500 응답, 서버는 유지 |

→ Unity·웹 서버는 **프레임워크가 맨 바깥에서 대신 catch**해 주기 때문

### when: 조건부로 잡기

**`bool`이 나오는 식이면 무엇이든** 가능. 조건이 `false`면 그 catch는 **없는 셈** 치고 다음 catch로.

```csharp
catch (ArgumentException e) when (e.ParamName == "kor") { }       // 예외 객체 속성
catch (TimeoutException) when (retryCount < 3) { retryCount++; }  // 바깥 변수
catch (IOException e) when (IsDiskFull(e)) { }                    // 메서드 호출
catch (HttpRequestException e)
    when (e.StatusCode == HttpStatusCode.NotFound || isOfflineMode) { }   // 조합
```

```csharp
// Model: 문제가 된 매개변수 이름을 같이 던짐
throw new ArgumentException("국어 점수는 0~100", nameof(kor));   // nameof(kor) → "kor"

// Controller: 어떤 점수가 잘못됐는지에 따라 다르게 처리
catch (ArgumentException e) when (e.ParamName == "kor") { _view.ShowMessage("국어 점수를 다시 입력하세요"); }
catch (ArgumentException e) when (e.ParamName == "eng") { _view.ShowMessage("영어 점수를 다시 입력하세요"); }
```

**사용 위치**: 단독 사용 불가. *이미 골라낸 것에 조건을 추가*하는 용도

| 위치 | 예시 |
|---|---|
| `catch` 뒤 | `catch (IOException e) when (조건)` |
| `switch` 패턴 뒤 | `case int n when n > 100:` |

**catch 안에서 if + `throw;`와 차이**

| | catch 안 if + `throw;` | `when` |
|---|---|---|
| 동작 | 일단 잡음 → 아니면 다시 던짐 | 조건 안 맞으면 **아예 안 잡음** |
| 디버깅 | 원래 발생 지점 상태 보기 어려움 | 발생 지점 상태 보존 |
| 가독성 | 조건이 본문 안에 숨음 | 첫 줄에서 바로 보임 |

- 조건식 안에서 예외가 나면 **조용히 false** 처리 → 원인 찾기 어려움 (`e.InnerException.Message` 등 null 주의)
- 조건은 **확인만**. 상태 변경(`retryCount++`)은 본문에서

### 빈 catch로 "삼키기" ❌

예외를 잡고 **아무것도 안 하는 것.**

```csharp
try { student.SetScores(kor, eng); }
catch { }   // 예외를 잡았는데 아무 처리도 안 함
```

150 입력 → 점수 변경 실패 → 메시지 없음 → 사용자는 수정된 줄 앎 → 나중에 "왜??"
**오류는 났는데 아무도 모르는 상태.** 원인과 증상이 멀어져 추적 어려움.

```csharp
catch (ArgumentException e)
{
    _view.ShowMessage(e.Message);   // ✅ 최소한 알리거나, 로그를 남기기
}
// ✅ 처리할 방법이 없으면 아예 catch하지 말고 위로 보내기

catch (IOException) { /* 캐시 삭제 실패는 다음 실행 때 재시도하므로 무시 */ }
// 정말 무시해도 될 때는 이유를 주석으로
```

### if vs 예외: 언제 뭘 쓰나

MVC 예시도 둘 다 사용:

```csharp
if (!int.TryParse(_view.Ask("국어: "), out int kor)) { ... }    // Controller: 오타는 흔한 일 → if
throw new ArgumentException("점수는 0~100 사이여야 합니다.");     // Model: 여기서 처리 못 함 → throw
```

**① 발견한 곳 ≠ 처리할 곳**
Model은 "150은 잘못"인 건 알지만 콘솔·MessageBox·HTTP 400 중 어떻게 알릴지 모름 (화면을 몰라야 함).

```csharp
public bool SetScores(int kor, int eng)        // 반환값으로 실패를 알리면
{
    if (kor < 0 || kor > 100) return false;
    ...
}
if (!student.SetScores(kor, eng)) { /* 왜 실패? 국어? 영어? → bool로는 모름 */ }
student.SetScores(150, 80);                    // ❌ 확인 깜빡 → 조용히 실패 (빈 catch와 같은 문제)
```

| 반환값(if) | 예외 |
|---|---|
| 확인 안 해도 컴파일됨 | 안 잡으면 멈춤 → **무시 불가** |
| 실패 이유 담기 어려움 | 메시지·종류·발생 위치까지 담김 |
| 중간마다 `if (!ok) return false;` 반복 | 중간 단계는 **아무것도 안 해도** 전달 |

**② 미리 확인 불가능한 상황**

```csharp
if (File.Exists("save.dat"))                     // 확인할 땐 있었는데
{
    // ← 이 사이에 다른 프로그램이 지우면?
    var data = File.ReadAllText("save.dat");     // 💥
}
```
→ 파일, 네트워크, 디스크 용량 등은 try-catch 필요

**③ 반환값을 못 쓰는 곳**: 생성자·프로퍼티 → `throw`밖에 없음

| 상황 | 선택 | 예시 |
|---|---|---|
| **자주** 일어나는 **예상된** 실패 | if / `TryXxx` | 입력 오타, 딕셔너리 키 없음 |
| 일어나면 안 되는 **비정상** | throw | 규칙 위반, 잘못된 인수 |
| 여기서 **처리 방법을 모름** | throw | Model 검증 실패 |
| 미리 확인 **불가능** | try-catch | 파일, 네트워크, DB |

> 예외는 if보다 **훨씬 느림** → 흔한 상황을 예외로 처리하지 말 것 ("예외를 흐름 제어용으로 쓰지 마라")

### 그 밖에 알아둘 것

- **`throw;` vs `throw e;`**: 다시 던질 땐 `throw;` → 원래 스택 트레이스 유지. `throw e;`는 위치가 여기로 덮어씌워짐
- **`using` = try-finally 축약**
  ```csharp
  using var file = File.OpenRead("a.txt");   // 블록이 끝나면 finally에서 Dispose()한 것과 같음
  ```
- **`TryXxx` 패턴**: 예외 대신 `bool` 반환
  ```csharp
  if (int.TryParse(input, out int n)) { ... }   // 실패해도 예외 없이 false
  ```

---

## 두 키워드가 만나는 지점

`Publish`에서 핸들러를 그냥 실행하면 **구독자 하나의 예외 → 나머지 구독자 실행 안 됨 → 발행자 쪽까지 전파**.
사운드 핸들러 오류 때문에 업적 체크가 날아가고, 아무도 안 잡으면 "플레이어 죽음" 이벤트 하나로 게임 전체가 꺼질 수도 있음.

```csharp
foreach (var h in list.ToArray())
{
    try   { ((Action<T>)h)(evt); }        // 핸들러마다 따로 감싸서
    catch (Exception e) { Log(e); }       // 실패를 그 핸들러 안에 가둠 (삼키지 말고 기록)
}
```

> 이벤트 버스의 장점은 "서로 모른다"인데, 예외가 그대로 전파되면 서로 모르는 구독자들이 **서로의 실패에 영향**을 받게 됨 → try로 그 연결을 끊음
