# 비트 필드와 GameModeBase

<br>

## 1. 비트 필드(Bit Field)

비트 필드는 정수형 변수에서 사용할 비트 수를 지정하는 문법입니다.

```cpp
uint32 bGameOver : 1;
```

`: 1`은 이 변수에 1비트만 사용하도록 지정합니다. 1비트에는 `0` 또는 `1`을 저장할 수 있으므로, 게임 종료 여부처럼 참·거짓 상태를 표현할 수 있습니다.

```cpp
UPROPERTY(BlueprintReadOnly, Category = Game)
uint32 bGameOver : 1;
```

`UPROPERTY`를 붙이면 언리얼의 리플렉션 시스템이 변수를 인식합니다. `BlueprintReadOnly`는 블루프린트에서 값을 읽을 수 있게 합니다.

### `bool`과 비교할 때

- 일반적으로 `bool`은 1바이트를 사용합니다.
- 비트 필드는 여러 참·거짓 상태를 묶어 저장할 때 메모리를 아낄 수 있습니다.
- 비트 필드가 언제나 메모리에서 정확히 1비트만 차지하거나, `bool`보다 항상 빠른 것은 아닙니다. 실제 크기와 성능은 컴파일러와 메모리 정렬 방식에 영향을 받습니다.

```cpp
UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "State")
uint8 bIsDead : 1;

UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "State")
uint8 bIsAttacking : 1;

UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "State")
uint8 bIsMoving : 1;
```

`UPROPERTY`가 적용되어 있으므로 에디터에서 체크박스로 확인하고 설정할 수 있습니다.

---

<br>

## 2. 비트마스크로 여러 옵션 관리하기

각 옵션에 서로 다른 비트 값을 지정하면 여러 옵션 상태를 하나의 정수 변수에 저장할 수 있습니다.

```cpp
enum EOption : uint32
{
    OPTION_NONE    = 0,
    OPTION_BGM     = 1u << 0,
    OPTION_SFX     = 1u << 1,
    OPTION_VOICE   = 1u << 2,
    OPTION_VIBRATE = 1u << 3,
    OPTION_SHADOW  = 1u << 4,
};

uint32 Option = OPTION_NONE;
```

`1u << 0`은 첫 번째 비트, `1u << 1`은 두 번째 비트처럼 서로 다른 비트 위치를 사용합니다. `uint32`는 32비트이므로 최대 32개의 켜짐·꺼짐 상태를 표현할 수 있습니다.

```cpp
// BGM 켜기
Option |= OPTION_BGM;

// BGM 끄기
Option &= ~OPTION_BGM;

// BGM 상태 반전
Option ^= OPTION_BGM;

// BGM이 켜져 있는지 확인
if ((Option & OPTION_BGM) != 0)
{
    // BGM이 켜져 있음
}

// BGM과 효과음 함께 켜기
Option |= OPTION_BGM | OPTION_SFX;

// 모든 옵션 끄기
Option = OPTION_NONE;
```

---

<br>

## 3. `GameModeBase`에서 게임 종료 상태 관리하기

`ARPGGameModeBase`는 `AGameModeBase`를 상속해 프로젝트의 게임 규칙을 정의합니다.

```cpp
UCLASS()
class RPG_API ARPGGameModeBase : public AGameModeBase
{
    GENERATED_BODY()

public:
    ARPGGameModeBase();

    virtual void ResetLevel() override;
    virtual bool HasMatchEnded() const override;

    UFUNCTION(BlueprintCallable, Category = Game)
    virtual void GameOver();

protected:
    UFUNCTION(BlueprintImplementableEvent, Category = Game)
    void K2_DoRestart();

    UFUNCTION(BlueprintImplementableEvent, Category = Game)
    void K2_OnGameOver();

    UPROPERTY(BlueprintReadOnly, Category = Game)
    uint32 bGameOver : 1;
};
```

### 생성자에서 상태 초기화

```cpp
ARPGGameModeBase::ARPGGameModeBase()
{
    bGameOver = false;
}
```

게임이 시작될 때 게임 종료 상태를 `false`로 초기화합니다.

### 레벨 재시작

```cpp
void ARPGGameModeBase::ResetLevel()
{
    K2_DoRestart();
}
```

`ResetLevel()`이 호출되면 `K2_DoRestart()`를 실행합니다. 이 함수는 블루프린트에서 동작을 구현할 수 있도록 선언한 이벤트입니다.

### 게임 종료 여부 확인

```cpp
bool ARPGGameModeBase::HasMatchEnded() const
{
    return bGameOver;
}
```

게임 종료 상태인 `bGameOver` 값을 반환합니다. `true`이면 게임이 종료된 상태입니다.

### 게임 종료 처리

```cpp
void ARPGGameModeBase::GameOver()
{
    if (bGameOver)
    {
        return;
    }

    K2_OnGameOver();
    bGameOver = true;
}
```

이미 게임이 끝났다면 함수를 종료합니다. 아직 끝나지 않았다면 블루프린트 이벤트 `K2_OnGameOver()`를 호출한 뒤 `bGameOver`를 `true`로 설정합니다.

---

<br>

## 4. 블루프린트 이벤트

`BlueprintImplementableEvent`는 C++에서 이벤트를 선언하고 실제 동작은 블루프린트에서 구현할 수 있게 합니다.

```cpp
UFUNCTION(BlueprintImplementableEvent, Category = Game)
void K2_OnGameOver();
```

C++ 코드에서 다음과 같이 호출하면 블루프린트에 구현한 `K2_OnGameOver` 이벤트가 실행됩니다.

```cpp
K2_OnGameOver();
```

이 방식으로 C++의 게임 상태 처리와 블루프린트의 UI·화면 연출을 연결할 수 있습니다.

---

<br>

## 5. `GameInstance` 블루프린트 만들고 설정하기

`GameInstance`는 레벨이 바뀌어도 유지되는 정보를 관리할 때 사용합니다. C++에서 만든 `RPGGameInstanceBase`를 부모 클래스로 삼아 블루프린트 클래스를 만들고, 프로젝트 설정에서 해당 블루프린트를 지정합니다.

### 1) 블루프린트 클래스 생성

![GameInstance 블루프린트 클래스 생성](assets/2027-12-07/01_GameInstance_블루프린트_생성.webp)

### 2) 부모 클래스로 `RPGGameInstanceBase` 지정

![GameInstance 블루프린트의 부모 클래스 설정](assets/2027-12-07/02_GameInstance_부모클래스_설정.webp)

### 3) 프로젝트 설정에서 사용할 GameInstance 지정

![프로젝트 설정에서 GameInstance 클래스 지정](assets/2027-12-07/03_ProjectSettings_GameInstance_지정.webp)

---

<br>

## 오늘 이해한 점

비트 필드는 참·거짓 상태를 비트 단위로 표현하는 문법이고, 비트마스크는 여러 옵션을 하나의 정수 값에 조합해 저장하는 방식입니다. `GameModeBase`에서는 게임 종료 상태를 관리하고, 블루프린트 이벤트를 호출해 종료 연출 같은 동작을 연결할 수 있습니다. `GameInstance`는 레벨이 바뀌어도 유지되는 정보를 관리하며, 프로젝트 설정에서 사용할 클래스를 지정합니다.

<br>

## 헷갈린 점과 해결 과정

### 1. 비트 필드는 `bool`보다 항상 빠르고 메모리를 적게 사용할까?

처음에는 `bool`이 1바이트이고 비트 필드는 1비트이므로, 비트 필드가 항상 더 빠르고 메모리도 정확히 1비트만 쓴다고 생각했다.

비트 필드는 여러 참·거짓 상태를 묶어 저장할 때 메모리를 아낄 수 있지만, 실제 크기와 성능은 컴파일러와 메모리 정렬 방식에 따라 달라질 수 있다는 점을 알게 됐다. 따라서 비트 필드의 핵심은 여러 상태를 비트 단위로 표현하는 것이고, 항상 더 빠르다고 단정할 수는 없다.

### 2. 비트 필드와 비트마스크는 같은 기능일까?

둘 다 비트를 사용하지만 쓰임이 다르다.

- `uint32 bGameOver : 1;`처럼 쓰는 **비트 필드**는 한 변수의 비트 수를 제한해 참·거짓 상태를 표현한다.
- `Option |= OPTION_BGM;`처럼 쓰는 **비트마스크**는 정수의 각 비트를 서로 다른 옵션에 할당해 여러 상태를 한 변수에서 관리한다.

### 3. `GameMode`와 `GameInstance`는 어떤 차이가 있을까?

둘 다 게임에 필요한 정보를 관리하지만 유지되는 범위가 다르다.

- `GameMode`는 현재 레벨의 게임 규칙과 진행 상태를 관리한다.
- `GameInstance`는 레벨이 바뀌어도 유지되어야 하는 정보를 관리한다.

그래서 게임 종료 여부나 승패 규칙은 `GameMode`에서 다루고, 레벨 전환 후에도 유지할 데이터는 `GameInstance`에 둘 수 있다.

### 4. `K2_OnGameOver()`는 C++ 함수인데 왜 블루프린트에서 구현할까?

`BlueprintImplementableEvent`는 C++에서 함수의 선언과 호출 지점을 만들고, 실제 동작은 블루프린트에서 작성하도록 해준다. 따라서 C++의 `GameOver()`가 이벤트를 호출하면 블루프린트에 작성한 종료 UI나 화면 연출을 실행할 수 있다.

### 5. GameInstance 블루프린트는 어떻게 사용하도록 설정할까?

C++ 기반 클래스만 만드는 것으로 끝나지 않는다. 그 클래스를 부모로 하는 블루프린트 클래스를 만들고, 프로젝트 설정의 Game Instance Class 항목에서 해당 블루프린트를 지정해야 게임에서 사용된다.

---

<br>

##  정리

오늘은 비트 필드와 비트마스크의 차이, `GameModeBase`에서 게임 종료 상태를 관리하는 방법, 그리고 C++과 블루프린트 이벤트를 연결하는 방법을 배웠다.

`bGameOver : 1`은 게임 종료 여부처럼 참·거짓 상태를 표현하는 비트 필드다. 비트마스크는 정수의 각 비트에 옵션을 할당해 여러 설정을 한 변수로 관리한다. `GameModeBase`의 `GameOver()`는 종료 이벤트를 호출하고 종료 상태를 기록하며, `HasMatchEnded()`는 그 상태를 반환한다. 레벨 전환 후에도 유지할 데이터는 `GameInstance`에서 관리하고, 프로젝트 설정에서 사용할 GameInstance 블루프린트를 지정한다.
