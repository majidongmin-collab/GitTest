# StringBuilder의 필요성 & null 조건 연산자(?.)

---

## StringBuilder의 필요성

> string은 **불변(immutable)** 이라 이어 붙일 때마다 **새 문자열을 만든다** → 반복문에서 누적하면 할당·복사·GC가 폭증 → **수정 가능한 버퍼**인 StringBuilder로 해결

### 복습: string은 불변

참조 형식 정리 때 *"string은 참조 형식이지만 불변이라 값 형식처럼 동작"* 이라고 했음. 이 불변성이 StringBuilder가 필요한 이유

```csharp
string s = "Hello";
s += " World";   // 기존 "Hello"를 고치는 게 아님!
                 // → "Hello World"라는 새 문자열을 힙에 만들고 s가 그걸 가리키도록 바뀜
                 // → 원래 "Hello"는 아무도 안 가리키는 쓰레기(GC 대상)
```

### 문제: 반복문 안의 `+=`

```csharp
string result = "";
for (int i = 0; i < 5; i++)
{
    result += i;   // 매번 "지금까지의 문자열 전체 + 새 글자"를 새로 만들어 복사
}
```

```
i=0 → "0"       (새로 할당)
i=1 → "01"      (새로 할당, "0" 복사)     → "0" 버려짐
i=2 → "012"     (새로 할당, "01" 복사)    → "01" 버려짐
i=3 → "0123"    (새로 할당, "012" 복사)   → "012" 버려짐
i=4 → "01234"   (새로 할당, "0123" 복사)  → "0123" 버려짐
```

- n번 붙이면 복사량이 대략 **n²** 에 비례해 증가
- 중간 결과가 전부 쓰레기 → GC가 자주 돌아 게임에서는 **프레임 끊김(GC 스파이크)**

### 해결: StringBuilder = 고칠 수 있는 문자 버퍼

```mermaid
flowchart LR
    subgraph STR["string += (매번 새 객체)"]
        A1["0"] --> A2["01"] --> A3["012"] --> A4["0123"] --> A5["01234"]
    end
    subgraph SB["StringBuilder (버퍼에 이어 쓰기)"]
        B1["버퍼: 0 1 2 3 4 _ _ _"] -- "ToString() 1번" --> B2["01234"]
    end
```

- 내부에 **여유 공간이 있는 char 버퍼**를 두고 `Append`하면 그 뒤에 이어 씀
- 버퍼가 차면 공간 확장 (.NET Core 이후는 **새 덩어리(chunk)를 연결**하는 방식이라 기존 내용 재복사 X)
- 최종 string은 `ToString()` 호출 시 **딱 한 번** 생성

```csharp
using System.Text;   // StringBuilder가 들어 있는 네임스페이스

var sb = new StringBuilder();      // 내부 버퍼 생성 (기본 용량 16글자)
for (int i = 0; i < 5; i++)
{
    sb.Append(i);                  // 새 string을 만들지 않고 버퍼 뒤에 이어 씀
}
string result = sb.ToString();     // 이 순간에만 최종 string 1개 생성 → "01234"
```

| 구분 | `string` + `+=` | `StringBuilder` |
|---|---|---|
| 수정 가능? | ❌ 불변 → 매번 새 객체 | ✅ 내부 버퍼를 직접 수정 |
| n번 이어 붙일 때 | 할당 n번, 복사량 ≈ n² | 버퍼 확장 때만 할당 + `ToString` 1번 |
| GC 부담 | 큼 (중간 결과가 전부 쓰레기) | 작음 |
| 적합한 상황 | 몇 개를 **한 번에** 합칠 때 | **반복문**, 몇 번 붙일지 모를 때 |

### 항상 StringBuilder? → 아님

```csharp
string name = "동민";
string a = "이름: " + name + ", 레벨: " + 10;   // 한 줄짜리 연결 → 컴파일러가 String.Concat 1번으로 변환
string b = $"이름: {name}, 레벨: {10}";          // 보간 문자열 → 역시 새 문자열 1개
```

한 문장 안에서 합치는 건 새 문자열이 **1개만** 생김 → StringBuilder 생성 비용이 오히려 더 큼

> 💡 기준: **반복문 안에서 누적하면 StringBuilder**, 한 번에 합치면 string

### 실전 팁

```csharp
// 1) 대략적인 크기를 알면 용량을 미리 지정 → 버퍼 확장 횟수 감소
var sb = new StringBuilder(capacity: 256);

// 2) Append는 자기 자신(StringBuilder)을 반환 → 메서드 체이닝 가능
sb.Append("HP: ").Append(100).Append(" / ").Append(200);

// 3) 매 프레임 쓰는 경우 새로 만들지 말고 재사용 (Unity UI 텍스트 갱신 등)
private readonly StringBuilder _sb = new();
void UpdateHpText(int hp, int max)
{
    _sb.Clear();                                   // 내용만 비우고 버퍼는 그대로 재사용
    _sb.Append("HP ").Append(hp).Append('/').Append(max);
    hpText.text = _sb.ToString();                  // 최종 string만 생성
}
```

### 복습: `Span<T>`과 같은 고민

`Span<T>`에서 `text.Slice(6)`은 `Substring`과 달리 **새 문자열을 만들지 않는다**고 했음.
둘 다 **불변 string 때문에 생기는 불필요한 할당을 줄이는 도구**

| 도구 | 용도 |
|---|---|
| `ReadOnlySpan<char>` | 문자열을 복사 없이 **잘라 읽기** |
| `StringBuilder` | 문자열을 할당 최소로 **이어 쓰기** |

---

## null 조건 연산자 `?.`

> **왼쪽이 null이면 멤버에 접근하지 않고 결과를 null로**, null이 아니면 평소처럼 접근

```csharp
string name = player?.Name;

// 위 한 줄은 아래와 같은 의미
string name = (player != null) ? player.Name : null;
```

`player`가 null일 때 `player.Name` → 💥 `NullReferenceException`, `player?.Name` → 조용히 `null`

### 복습: 이미 써 왔던 `?.`

```csharp
OnHpChanged?.Invoke(hp);   // 옵저버: 구독자가 하나도 없으면 event가 null → 호출 생략
fs?.Dispose();             // finally: try 첫 줄에서 실패해 fs가 아직 null이면 Dispose 생략
```

- `?.Invoke`는 왼쪽을 **딱 한 번만 읽어** 임시 변수에 담고 검사 → `if (OnHpChanged != null) OnHpChanged(hp);`처럼 **검사와 호출 사이에 다른 스레드가 구독 해제해서 null이 되는 문제**가 없음

### 결과 타입: 값 형식은 Nullable이 됨

```csharp
int hp = player.Hp;      // 정상
int hp = player?.Hp;     // ❌ 컴파일 에러: player가 null이면 결과도 null인데 int는 null 불가
int? hp = player?.Hp;    // ✅ int? (Nullable<int>)로 받아야 함
```

> 🔁 복습: 값 형식은 null 불가 → `int?`로 null 허용. `?.`의 결과는 null일 수 있으니 값 형식 멤버를 꺼내면 자동으로 `?` 타입이 됨

### 체이닝과 단락(short-circuit)

```csharp
// player가 null이면 → 뒤의 .Weapon.Name 전체를 건너뛰고 바로 null
string w1 = player?.Weapon.Name;

// player는 있는데 Weapon이 null일 수도 있다면 → 그 자리에도 ?. 필요
string w2 = player?.Weapon?.Name;
```

- `?.`에서 null이면 **뒤의 체인 전체**가 실행되지 않음
- 중간 멤버가 null일 수 있으면 그 자리에도 따로 `?.`

### 짝꿍: `?[]`, `??`

```csharp
int? first = scores?[0];                    // 인덱서 버전 (배열·리스트·딕셔너리)

string name = player?.Name ?? "이름 없음";   // ?? : 왼쪽이 null이면 오른쪽 기본값
int hp = player?.Hp ?? 0;                   // int?에 기본값을 주면 다시 int로 받을 수 있음
```

| 연산자 | 의미 |
|---|---|
| `?.` | null이면 **멈춰** (멤버 접근 생략, 결과 null) |
| `?[]` | 인덱서 버전의 `?.` |
| `??` | null이면 **대신 이걸 써** (기본값) |

### ⚠️ 주의 1: Unity 오브젝트에는 쓰지 말 것

```csharp
Destroy(enemy);          // GameObject 파괴
if (enemy == null) { }   // ✅ true → Unity가 == 를 재정의해서 "파괴됨 = null"로 처리
enemy?.SetActive(false); // ❌ ?.은 재정의된 ==를 안 쓰고 "진짜 null인지"만 확인
                         //    → C# 객체 껍데기는 남아 있어서 통과 → MissingReferenceException
```

`UnityEngine.Object`(GameObject, Component, ScriptableObject 등)는 `?.`, `??` 대신 `if (obj != null)` 또는 `if (obj)`로 검사

### ⚠️ 주의 2: 남용하면 버그를 숨김

```csharp
gameManager?.SaveGame();   // gameManager가 null이면 저장이 "조용히" 안 됨
```

- null이 **정상적인 상황**(구독자 없음, 빈 장비 칸)일 때만 사용
- 절대 null이면 안 되는 곳에서 쓰면 **빈 catch**와 똑같이 *"조용히 실패"* → 차라리 예외가 나야 원인을 찾을 수 있음

> 참고: C# 14(.NET 10)부터 `player?.Hp = 10;`처럼 **대입 왼쪽**에도 사용 가능. Unity는 C# 9 기반이라 미지원

---

## 두 키워드를 같이 쓰면

빈 칸(null)이 정상적으로 존재하는 인벤토리를 텍스트로 만드는 예시

```csharp
var sb = new StringBuilder();                 // 반복문에서 누적 → StringBuilder

for (int i = 0; i < slots.Length; i++)
{
    // slots[i]가 null(빈 칸)이거나 Item이 null이면 → ?.가 null → ??가 "빈 칸"으로 대체
    string itemName = slots[i]?.Item?.Name ?? "빈 칸";

    sb.Append(i + 1).Append(". ").AppendLine(itemName);   // 체이닝으로 버퍼에 이어 쓰기
}

Console.WriteLine(sb.ToString());   // 최종 string은 여기서 한 번만 생성
// 1. 철검
// 2. 빈 칸
// 3. 포션
```
