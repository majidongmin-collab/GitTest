# ScriptableObject 이벤트 채널 · finally

## 1. ScriptableObject 이벤트 채널로 시스템 간 결합 제거

> 발행자와 구독자 사이에 **ScriptableObject 에셋(채널)** 을 두고, 양쪽 모두 **채널만 참조**하게 해서 서로를 모르게 만드는 방식

- 비유: 라디오 주파수. 방송국(발행자)은 주파수로 송출만 하고, 청취자(구독자)는 같은 주파수에 맞추기만 함
- `(Unity)` 연결은 코드가 아니라 **인스펙터에서 에셋 드래그**로

### 왜 필요한가 (복습: 기존 방법의 한계)

| 방법 | Player 코드 | 남는 문제 |
|------|-------------|-----------|
| 직접 참조 | `hpBar.UpdateBar(hp); sound.Play();` | Player가 UI·사운드·카메라를 **모두 알아야 함** |
| 싱글톤 | `AudioManager.Instance.Play()` | 전역 결합, 테스트 어려움 |
| C# `event` (옵저버) | `OnHpChanged?.Invoke(hp)` | 발행자는 구독자를 모르지만, **구독자는 `player.OnHpChanged += ...`를 위해 Player를 찾아야 함** |
| **SO 이벤트 채널** | `channel.RaiseEvent(hp)` | 양쪽 모두 **채널 에셋만** 앎 → 결합이 **양방향으로** 끊김 |

```mermaid
flowchart LR
    P["Player<br/>RaiseEvent(dmg)"] --> CH[("OnPlayerDamaged<br/>IntEventChannelSO 에셋")]
    CH --> UI["HpBarUI<br/>체력바 갱신"]
    CH --> SD["SoundPlayer<br/>피격음 재생"]
    CH --> CAM["CameraShake<br/>화면 흔들림"]
```

### 왜 ScriptableObject인가

- 씬이 아니라 **프로젝트 에셋** → 다른 씬·프리팹끼리도 같은 채널을 참조 가능
- `Instance` 찾기 불필요, 에셋은 씬보다 먼저 존재 → **초기화 순서 문제 없음**
- 기획자도 인스펙터에서 배선 변경 가능
- 테스트: 채널에서 `RaiseEvent`만 호출해도 구독자 동작 확인 가능

### 구현

```csharp
using UnityEngine;
using UnityEngine.Events;

// 제네릭 베이스: 어떤 타입이든 실어 나르는 채널
public abstract class EventChannelSO<T> : ScriptableObject
{
    // 구독자 목록 (UnityAction = Action과 같은 역할의 Unity 델리게이트)
    public event UnityAction<T> OnEventRaised;

    // 발행자가 호출
    public void RaiseEvent(T value)
    {
        OnEventRaised?.Invoke(value);   // 구독자가 없으면 아무 일도 없음
    }
}

// ⚠️ Unity는 제네릭 SO를 에셋으로 바로 만들 수 없음 → 타입을 확정한 자식 클래스 필요
[CreateAssetMenu(menuName = "Events/Int Event Channel")]
public class IntEventChannelSO : EventChannelSO<int> { }
// Project 창 우클릭 → Create → Events → Int Event Channel → "OnPlayerDamaged" 에셋 생성
```

```csharp
// 발행자
public class Player : MonoBehaviour
{
    [SerializeField] private IntEventChannelSO onPlayerDamaged;   // 인스펙터에서 에셋 연결

    private int hp = 100;

    public void TakeDamage(int dmg)
    {
        hp -= dmg;
        onPlayerDamaged.RaiseEvent(hp);   // 누가 듣는지 전혀 모름
    }
}
```

```csharp
// 구독자
public class HpBarUI : MonoBehaviour
{
    [SerializeField] private IntEventChannelSO onPlayerDamaged;   // 같은 에셋 연결, Player는 참조 X

    private void OnEnable()  => onPlayerDamaged.OnEventRaised += UpdateBar;   // 활성화 시 구독
    private void OnDisable() => onPlayerDamaged.OnEventRaised -= UpdateBar;   // 반드시 해제 (안 하면 파괴된 객체 호출 → MissingReferenceException)

    private void UpdateBar(int hp) => Debug.Log($"HP 바 갱신: {hp}");
}
```

- 새 반응 추가 = 새 구독자 추가만, Player 코드 수정 없음 → **OCP**
- Player는 구체 클래스가 아니라 중간 추상(채널)에 의존 → **DIP**와 같은 발상

### 서비스 로케이터와 비교

| 구분 | 서비스 로케이터 | SO 이벤트 채널 |
|------|----------------|----------------|
| 연결 방법 | 코드에서 `Get<T>()`로 **꺼내옴** | 인스펙터에서 **에셋 할당** |
| 통신 방향 | 호출자 → 서비스 (1:1 요청) | 발행자 → 구독자들 (1:N 알림) |
| 결과 반환 | ✅ 반환값 있음 | ❌ 알리고 끝 (fire and forget) |
| 등록 누락 시 | 런타임 예외 | 구독자가 없을 뿐 에러 없음 |

> 💡 **"해줘"(요청)** → 서비스 로케이터 / DI, **"일어났어"(알림)** → 이벤트 채널

### 단점과 주의점

| 문제 | 설명 |
|------|------|
| 흐름 추적 어려움 | 코드만 봐서는 누가 듣는지 안 보임 → 구독자 목록 디버그 표시를 붙이기도 함 |
| 해제 누락 | `OnDisable`에서 `-=` 빠지면 메모리 누수, 파괴된 객체 호출 |
| 예외 전파 | 구독자 하나가 예외를 던지면 **뒤 구독자들은 호출 안 됨** (→ 아래 finally 예제) |
| 에셋 남발 | 이벤트마다 에셋 생성 → 폴더·이름 규칙 필요 |
| 호출 순서 | 구독자 호출 순서에 의존하지 않는 게 안전 |

## 2. finally

> `try`가 **정상 종료되든, 예외가 나든, 중간에 `return`하든** 마지막에 **반드시 실행되는** 블록

- 용도: **뒷정리** (파일·스트림 닫기, 락 해제, 바꿔둔 상태 되돌리기)
- `catch` 없이 `try-finally`만도 가능 → 예외는 위로 올려보내고 정리만 수행

```csharp
FileStream fs = null;
try
{
    fs = new FileStream("save.dat", FileMode.Open);
    // ... 읽기 작업 (예외 발생 가능)
}
catch (IOException e)
{
    Console.WriteLine($"읽기 실패: {e.Message}");   // 예외 처리
}
finally
{
    fs?.Dispose();   // 성공하든 실패하든 파일은 반드시 닫음
}
```

### 실행 순서

```csharp
int Test()
{
    try
    {
        Console.WriteLine("1. try");
        return 10;                       // return을 만나도
    }
    finally
    {
        Console.WriteLine("2. finally"); // 메서드를 나가기 전에 먼저 실행
    }
}
// 출력: 1. try → 2. finally, 반환값 10
```

### finally에서 값을 바꾸면?

```csharp
int Get()
{
    int x = 1;
    try
    {
        return x;      // 이 시점에 반환값 1이 이미 복사되어 확정
    }
    finally
    {
        x = 99;        // 지역변수 x는 바뀌지만 확정된 반환값에는 영향 없음
    }
}
// Get() → 1
```

- **값 형식**의 복사 개념 그대로. 참조 형식이면 finally에서 객체 **내용**을 바꾸면 반영됨 (같은 객체를 가리키므로)
- `finally` 안에서 `return` 불가 (컴파일 에러 CS0157) → 정리 블록이 반환값을 바꾸지 못하게 막음

### "반드시"의 예외

| 상황 | 실행? |
|------|:---:|
| 정상 종료 / `return` / `break` | ✅ |
| 예외 발생 (어딘가에서 catch됨) | ✅ |
| 예외를 아무도 catch하지 않아 프로그램 종료 | ⚠️ 보장 안 됨 |
| `Environment.FailFast()`, 프로세스 강제 종료 | ❌ |
| `StackOverflowException` | ❌ |
| `try` 안 무한 루프 | ❌ |

### 복습: `using`과 `lock`은 사실 try-finally

```csharp
using (var reader = new BinaryReader(stream))   // ByteStream에서 쓴 using
{
    reader.ReadInt32();
}

// ↓ 컴파일러가 만드는 코드 (개념)
var reader = new BinaryReader(stream);
try
{
    reader.ReadInt32();
}
finally
{
    reader?.Dispose();   // 예외가 나도 반드시 Dispose
}
```

- `lock(obj) { }` = `try { Monitor.Enter } finally { Monitor.Exit }` → 예외가 나도 락이 반드시 풀림

## 3. 연결: finally로 안전한 이벤트 채널 만들기

> 구독자 예외로 나머지가 호출 안 되는 문제 → 개별 `try-catch`, 상태 복구 → `finally`

```csharp
public abstract class EventChannelSO<T> : ScriptableObject
{
    public event UnityAction<T> OnEventRaised;
    private bool isRaising;   // 처리 중 같은 이벤트가 재발행되는 것(재귀) 방지 플래그

    public void RaiseEvent(T value)
    {
        if (isRaising || OnEventRaised == null) return;

        isRaising = true;
        try
        {
            // 구독자를 하나씩 꺼내 개별 호출 → 하나가 터져도 나머지는 계속 실행
            foreach (UnityAction<T> listener in OnEventRaised.GetInvocationList())
            {
                try   { listener(value); }
                catch (Exception e) { Debug.LogException(e); }   // 로그만 남기고 다음 구독자로
            }
        }
        finally
        {
            isRaising = false;   // 무슨 일이 있어도 원상복구 → 채널이 영영 잠기는 사고 방지
        }
    }
}
```

> ⚠️ `finally`가 없으면 예외 하나로 `isRaising`이 `true`로 남아 이 채널은 **다시는 발행되지 않음**
>
> 💡 구독 쪽 `OnEnable`(+=) / `OnDisable`(-=) 짝도 "열었으면 반드시 닫는다"는 try-finally와 같은 사고방식
