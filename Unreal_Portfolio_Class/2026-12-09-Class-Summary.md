# TIL — 언리얼 엔진 GameModeBase와 게임 오버 처리

<br>

## 1. 학습 목표

C++에서 `ARPGGameModeBase`를 만들고 블루프린트와 연결했다.  
월드 설정에서 이 게임 모드를 사용하도록 지정하고, C++의 게임 오버 함수가 블루프린트 이벤트를 호출하는 과정도 확인했다.

<br>

## 2. 블루프린트 클래스 생성 시 확인할 점

![사진 1 — GameModeBase 부모 클래스 확인](assets/2026-12-09/1_GameModeBase_ParentClass.webp)

블루프린트 클래스의 부모 클래스가 `RPGGameModeBase`인지 확인한다. 부모 클래스가 잘못 지정되면 C++에 구현한 `GameOver()`와 블루프린트 이벤트를 사용할 수 없다.

![사진 2 — 블루프린트 클래스 생성](assets/2026-12-09/2_Create_Blueprint.webp)

클래스 생성 메뉴에서 `RPGGameModeBase 기반 블루프린트 클래스 생성`을 선택한다. 생성한 블루프린트는 예를 들어 `BP_GameMode`로 이름을 지정한다.

<br>

## 3. 월드 설정에서 게임 모드 지정

![사진 3 — 월드 설정에서 GameMode 지정](assets/2026-12-09/3_World_Settings_GameMode.webp)

월드 설정의 **Game Mode → 게임 모드 오버라이드**에서 `BP_GameMode`를 선택한다. 이어서 프로젝트에 맞는 `PlayerController`와 `GameState` 블루프린트도 지정한다.

- **게임 모드 오버라이드**: 현재 레벨에서 사용할 게임 모드
- **플레이어 컨트롤러 클래스**: 플레이어 입력과 조작을 관리하는 클래스
- **게임 스테이트 클래스**: 게임 전체 상태를 관리하는 클래스

이 설정을 하지 않으면 현재 레벨에서 만든 게임 모드가 사용되지 않을 수 있다.

<br>

## 4. C++에서 블루프린트 이벤트 호출하기

`BlueprintImplementableEvent`는 C++에 이벤트 함수의 선언을 두고, 실제 동작은 블루프린트에서 구현하도록 하는 기능이다.

![사진 4 — 블루프린트 GameOver 타이머 구성](assets/2026-12-09/4_Blueprint_GameOver_Timer.webp)

블루프린트에서 `Event OnGameOver`를 구현하고, `Print String` 노드를 연결해 게임 오버 호출을 확인할 수 있다. 타이머를 이용해 5초 후 `GameOver()`가 호출되도록 구성했다.

<br>

## 5. `RPGGameModeBase.cpp`

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

// GameModeBase의 기본 기능을 사용하기 위한 헤더
#include "RPGGameModeBase.h"

// 기본 GameState 클래스 관련 헤더
#include "GameFramework/GameStateBase.h"

// 프로젝트에서 만든 GameState와 PlayerController 클래스 헤더
#include "RPGGameStateBase.h"
#include "RPGPlayerController.h"

// ARPGGameModeBase 생성자
ARPGGameModeBase::ARPGGameModeBase()
{
    // 사용자 정의 GameState를 기본 클래스로 지정할 때 사용한다.
    // GameStateClass = ARPGGameStateBase::StaticClass();

    // 사용자 정의 PlayerController를 기본 클래스로 지정할 때 사용한다.
    // PlayerControllerClass = ARPGPlayerControllerBase::StaticClass();

    // 게임 오버 상태가 아닌 상태로 초기화한다.
    bGameOver = false;
}

// 레벨을 초기 상태로 되돌릴 때 호출되는 함수
void ARPGGameModeBase::ResetLevel()
{
    // 블루프린트에서 구현한 DoRestart 이벤트를 호출한다.
    K2_DoRestart();
}

// 현재 매치가 종료되었는지 반환한다.
bool ARPGGameModeBase::HasMatchEnded() const
{
    // GameOver()가 호출되어 bGameOver가 true이면 매치가 종료된 상태다.
    return bGameOver;
}

// 게임 오버 처리를 시작한다.
void ARPGGameModeBase::GameOver()
{
    // 이미 게임 오버 상태라면 중복 실행을 막고 함수를 종료한다.
    if (bGameOver)
    {
        return;
    }

    // 블루프린트에서 구현한 OnGameOver 이벤트를 호출한다.
    // 블루프린트에서 게임 오버 UI 표시, 사운드 재생 등을 구현할 수 있다.
    K2_OnGameOver();

    // 게임 오버 이벤트를 호출한 뒤 게임 오버 상태로 변경한다.
    bGameOver = true;
}
```

### 코드 흐름

1. `GameOver()`가 호출된다.
2. `bGameOver`가 이미 `true`인지 확인한다.
3. 아직 게임 오버가 아니라면 블루프린트의 `K2_OnGameOver()` 이벤트를 호출한다.
4. `bGameOver`를 `true`로 변경한다.
5. 이후 `HasMatchEnded()`는 `true`를 반환한다.

`K2_` 접두사는 언리얼 엔진에서 블루프린트와 연결되는 함수에 흔히 사용된다. 이 코드에서 실제 이벤트 함수 이름은 `K2_OnGameOver()`이고, 블루프린트에서는 `OnGameOver` 이벤트로 구현한다.

<br>

## 6. `RPGGameModeBase.h`

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

// 프로젝트 공통 헤더
#include "RPG.h"

// GameModeBase의 기능을 상속받기 위한 헤더
#include "GameFramework/GameModeBase.h"

// 이 헤더의 마지막에 포함해야 하는 언리얼 Header Tool 생성 헤더
#include "RPGGameModeBase.generated.h"

/**
 * 프로젝트에서 사용할 사용자 정의 GameModeBase 클래스
 */
UCLASS()
class RPG_API ARPGGameModeBase : public AGameModeBase
{
    GENERATED_BODY()

public:
    /** ARPGGameModeBase 객체를 생성하는 생성자 */
    ARPGGameModeBase();

    /**
     * 레벨을 초기 상태로 재설정한다.
     * 기본 ResetLevel 동작 대신 블루프린트의 DoRestart 이벤트를 호출한다.
     */
    virtual void ResetLevel() override;

    /** 게임 오버 여부를 반환한다. */
    virtual bool HasMatchEnded() const override;

    /**
     * 게임 오버 처리를 시작한다.
     * 블루프린트에서도 호출할 수 있다.
     */
    UFUNCTION(BlueprintCallable, Category = Game)
    virtual void GameOver();

protected:
    /**
     * 블루프린트에서 구현하는 재시작 이벤트
     * ResetLevel()에서 호출된다.
     */
    UFUNCTION(BlueprintImplementableEvent, Category = Game,
        meta = (DisplayName = "DoRestart", ScriptName = "DoRestart"))
    void K2_DoRestart();

    /**
     * 블루프린트에서 구현하는 게임 오버 이벤트
     * GameOver()에서 호출된다.
     */
    UFUNCTION(BlueprintImplementableEvent, Category = Game,
        meta = (DisplayName = "OnGameOver", ScriptName = "OnGameOver"))
    void K2_OnGameOver();

    /**
     * 게임 오버 여부를 저장한다.
     * 1비트 비트 필드이므로 true 또는 false 상태를 저장한다.
     * 블루프린트에서 읽을 수 있지만 직접 수정할 수는 없다.
     */
    UPROPERTY(BlueprintReadOnly, Category = Game)
    uint32 bGameOver : 1;
};
```

### 헤더에서 사용한 주요 지정자

- `BlueprintCallable`: 블루프린트에서 해당 C++ 함수를 호출할 수 있게 한다.
- `BlueprintImplementableEvent`: C++에서 호출할 이벤트를 선언하고, 실제 동작은 블루프린트에서 구현하게 한다.
- `BlueprintReadOnly`: 블루프린트에서 값을 읽을 수 있지만 직접 변경할 수는 없게 한다.
- `override`: 부모 클래스에 정의된 가상 함수를 재정의한다.

<br>

## 7. 5초 후 게임 오버 디버깅 결과

![사진 5 — 블루프린트 디버깅으로 GameOver 출력 확인](assets/2026-12-09/5_Blueprint_Debug_GameOver.webp)

플레이 중 블루프린트 디버깅 화면에서 `Event OnGameOver`가 실행되고, 화면에 `Game Over`가 출력되는 것을 확인했다. 타이머 설정에 따라 약 5초 후 게임 오버 이벤트가 호출된 결과다.

이 테스트를 통해 다음 호출 흐름을 확인했다.

```text
5초 타이머 만료
    ↓
C++ GameOver()
    ↓
C++ K2_OnGameOver()
    ↓
블루프린트 Event OnGameOver
    ↓
Print String으로 게임 오버 메시지 출력
```

<br>

## 8. 헷갈린 점과 해결 과정

### 1) C++ 함수와 블루프린트 이벤트의 연결이 헷갈렸다

`GameOver()`와 `K2_OnGameOver()`는 같은 함수가 아니다. `GameOver()`는 게임 오버 상태를 처리하는 C++ 함수이고, `K2_OnGameOver()`는 C++에서 호출해 블루프린트가 구현한 동작을 실행하는 이벤트다.

C++에서 `K2_OnGameOver()`를 호출하고, 블루프린트의 `Event OnGameOver`에 `Print String`을 연결해 두 함수가 이어지는 것을 확인했다.

### 2) 블루프린트 클래스 생성 때 부모 클래스를 확인해야 하는 이유가 헷갈렸다

블루프린트의 부모 클래스가 `RPGGameModeBase`여야 해당 C++ 클래스의 함수와 이벤트를 상속받는다. 부모 클래스가 다른 클래스로 지정되어 있으면 `K2_OnGameOver()` 이벤트를 사용할 수 없다.

따라서 블루프린트를 만들 때 부모 클래스 항목에 `RPGGameModeBase`가 표시되는지 확인했다.

### 3) 월드 설정에서 게임 모드를 지정하는 이유가 헷갈렸다

C++ 클래스를 만들고 블루프린트까지 생성해도, 현재 레벨이 그 블루프린트를 사용하도록 지정하지 않으면 게임에 적용되지 않을 수 있다.

월드 설정의 **게임 모드 오버라이드**에서 `BP_GameMode`를 지정하고, `PlayerController`와 `GameState` 클래스도 프로젝트에 맞게 지정해 해결했다.

### 4) `bGameOver`를 확인하고 설정하는 이유가 궁금했다

`bGameOver`는 게임 오버 함수가 중복 실행되는 것을 막고, 매치가 종료되었는지 확인하기 위한 변수다. `GameOver()`는 이미 게임 오버 상태인지 먼저 검사하고, 이벤트를 호출한 뒤 `bGameOver`를 `true`로 변경한다. `HasMatchEnded()`는 이 값을 반환한다.

<br>

## 9. 정리

- 블루프린트 생성 시 부모 클래스를 `RPGGameModeBase`로 지정한다.
- 월드 설정의 게임 모드 오버라이드에 `BP_GameMode`를 지정한다.
- `BlueprintImplementableEvent`는 블루프린트에서 구현하고 C++에서 호출할 이벤트를 선언한다.
- `GameOver()`에서 `K2_OnGameOver()`를 호출하면 블루프린트의 `Event OnGameOver`가 실행된다.
- `bGameOver`는 게임 오버 상태를 저장하고 중복 호출을 막는다.
- 블루프린트 디버깅으로 약 5초 후 게임 오버 메시지가 출력되는 것을 확인했다.
