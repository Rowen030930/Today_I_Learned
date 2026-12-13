# RPGCharacterBase와 블루프린트 데이터 설계

## 1. 오늘 배운 내용

- C++에서 캐릭터의 공통 기능을 담당하는 기본 클래스를 만들 수 있다.
- 블루프린트는 C++ 클래스를 부모 클래스로 지정해 상속할 수 있다.
- C++ 코드에 게임 데이터를 직접 하드코딩하면 값을 바꾸거나 조정할 때 불편해질 수 있다.
- 구조체와 DataTable을 활용하면 적 종류, 웨이브 시간 같은 데이터를 코드와 분리해 관리할 수 있다.
- 블루프린트 액터에서는 컴포넌트와 속성을 에디터에서 조정할 수 있다.

## 2. C++ 캐릭터 기본 클래스

`ARPGCharacterBase`는 언리얼의 `ACharacter`를 상속하는 C++ 캐릭터 클래스다. 여러 캐릭터가 공유할 기본 동작을 이 클래스에 모아 두고, 블루프린트 캐릭터가 이를 상속해 외형이나 세부 설정을 추가할 수 있다.

### 헤더 파일: `RPGCharacterBase.h`

```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "RPGCharacterBase.generated.h"

UCLASS()
class RPG_API ARPGCharacterBase : public ACharacter
{
    GENERATED_BODY()

public:
    // 캐릭터 객체가 생성될 때 호출되는 생성자
    ARPGCharacterBase();

    // 컨트롤러가 이 캐릭터를 Possess했을 때 호출
    virtual void PossessedBy(AController* NewController) override;

    // 컨트롤러가 이 캐릭터의 Possess를 해제했을 때 호출
    virtual void UnPossessed() override;

protected:
    // 게임이 시작된 뒤 한 번 호출
    virtual void BeginPlay() override;

public:
    // Tick이 활성화되어 있으면 매 프레임 호출
    virtual void Tick(float DeltaTime) override;

    // 플레이어 입력을 캐릭터에 연결할 때 호출
    virtual void SetupPlayerInputComponent(
        class UInputComponent* PlayerInputComponent
    ) override;
};
```

### 소스 파일: `RPGCharacterBase.cpp`

```cpp
#include "RPGCharacterBase.h"

// 캐릭터의 기본 설정을 지정하는 생성자
ARPGCharacterBase::ARPGCharacterBase()
{
    // 이 액터가 Tick 함수를 사용할 수 있도록 허용한다.
    // 매 프레임 처리할 내용이 없다면 Tick을 비활성화할 수 있다.
    PrimaryActorTick.bCanEverTick = true;
}

// 컨트롤러가 이 캐릭터를 Possess했을 때 호출된다.
void ARPGCharacterBase::PossessedBy(AController* NewController)
{
    // 부모 클래스의 PossessedBy 동작을 실행한다.
    Super::PossessedBy(NewController);
}

// 컨트롤러가 이 캐릭터의 Possess를 해제했을 때 호출된다.
void ARPGCharacterBase::UnPossessed()
{
    // 부모 클래스의 UnPossessed 동작을 실행한다.
    Super::UnPossessed();
}

// 게임이 시작된 뒤 한 번 호출된다.
void ARPGCharacterBase::BeginPlay()
{
    // 부모 클래스의 BeginPlay 동작을 먼저 실행한다.
    Super::BeginPlay();
}

// Tick이 활성화된 경우 매 프레임 호출된다.
// DeltaTime은 이전 프레임부터 현재 프레임까지 걸린 시간이다.
void ARPGCharacterBase::Tick(float DeltaTime)
{
    // 부모 클래스의 Tick 동작을 실행한다.
    Super::Tick(DeltaTime);
}

// 플레이어 입력을 바인딩하는 함수다.
void ARPGCharacterBase::SetupPlayerInputComponent(
    UInputComponent* PlayerInputComponent
)
{
    // 부모 클래스의 입력 설정을 실행한다.
    Super::SetupPlayerInputComponent(PlayerInputComponent);

    // 이 클래스에는 아직 입력 바인딩을 추가하지 않았다.
}
```

## 3. 주요 함수의 호출 시점

| 함수 | 호출 시점 | 주로 하는 일 |
|---|---|---|
| 생성자 `ARPGCharacterBase()` | 캐릭터 객체가 생성될 때 | 기본값과 컴포넌트 설정 |
| `BeginPlay()` | 게임이 시작될 때 | 시작 시 한 번 필요한 초기화 |
| `Tick()` | Tick이 활성화된 동안 매 프레임 | 매 프레임 갱신이 필요한 작업 |
| `SetupPlayerInputComponent()` | 플레이어 입력을 설정할 때 | 입력 액션과 함수 연결 |
| `PossessedBy()` | 컨트롤러가 캐릭터를 Possess할 때 | Possess 시 필요한 처리 |
| `UnPossessed()` | 컨트롤러가 Possess를 해제할 때 | 해제 시 필요한 처리 |

`Super::함수이름()`은 부모 클래스에 정의된 같은 함수를 호출한다. 부모 클래스의 기본 동작을 유지하면서 자식 클래스의 기능을 추가하고 싶을 때 사용한다.

현재 `PossessedBy`, `UnPossessed`, `BeginPlay`, `Tick`, `SetupPlayerInputComponent`는 부모 함수만 호출하고 있다. 이후 필요한 동작을 함수 안에 추가할 수 있다.

## 4. C++ 클래스를 부모로 하는 블루프린트

C++에서 만든 `RPGCharacterBase`를 블루프린트의 부모 클래스로 지정하면, 블루프린트는 C++ 기본 기능을 상속받는다. 이후 블루프린트에서 캐릭터의 외형, 기본 속성, 컴포넌트 등을 설정할 수 있다.

```text
ACharacter
└─ ARPGCharacterBase (C++)
   └─ BP_Character (블루프린트)
```

첫 번째 화면은 `BP Character`를 부모 클래스로 지정한 예시이고, 두 번째 화면은 `RPGCharacterBase`를 부모 클래스로 지정한 예시다.

![BP Character 부모 클래스 설정](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/03_Blueprint_Parent_BPCharacter.webp)

![RPGCharacterBase 부모 클래스 설정](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/04_Blueprint_Parent_RPGCharacterBase.webp)

## 5. 블루프린트 액터와 컴포넌트

`BP_SpawnBox` 화면에는 액터의 컴포넌트 계층이 보인다.

```text
BP_SpawnBox
├─ DefaultSceneRoot
├─ Box
└─ Billboard
```

- `DefaultSceneRoot`: 다른 컴포넌트의 기준이 되는 루트 컴포넌트
- `Box`: 스폰 영역이나 충돌 범위 등을 표현할 수 있는 박스 컴포넌트
- `Billboard`: 에디터에서 액터 위치를 알아보기 쉽게 표시하는 컴포넌트

블루프린트 액터는 컴포넌트를 조합하고, 각 컴포넌트의 위치나 크기 등을 에디터에서 설정할 수 있다.

![BP_SpawnBox의 컴포넌트와 디테일 패널](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/01_BP_SpawnBox_Components.webp)

## 6. 하드코딩과 데이터 분리

하드코딩은 게임에 사용할 값을 코드 안에 직접 입력하는 방식이다.

```cpp
// 예: 코드 안에서 적 종류와 수를 직접 고정
// 스폰할 적 종류나 수를 바꾸려면 코드를 수정해야 할 수 있다.
SpawnEnemy(BP_EnemyCharacterClass, 5);
```

값이 적고 고정되어 있을 때는 간단하지만, 웨이브마다 적 종류와 수가 달라지는 게임에서는 코드가 복잡해질 수 있다. 값 하나를 바꿀 때마다 코드를 수정하고 다시 컴파일해야 할 수도 있다.

수업에서 다룬 방식은 **데이터를 구조체와 DataTable에 정리하고, 게임 로직이 그 데이터를 읽도록 분리하는 것**이다.

```text
C++ / 블루프린트 로직
        ↓ 데이터를 읽음
DataTable의 웨이브 데이터
        ↓
스폰할 적 종류, 수, 웨이브 시간
```

이렇게 구성하면 웨이브의 숫자나 적 구성을 바꿀 때 코드 대신 에디터의 데이터 값을 수정할 수 있다.

## 7. 구조체와 DataTable

구조체는 함께 다루는 여러 데이터를 하나의 묶음으로 표현한다. 예를 들어 스폰 그룹에는 여러 적 클래스와 관련 설정을 넣을 수 있다.

DataTable은 구조체를 행의 형식으로 사용해 여러 데이터를 표처럼 관리한다. 화면에서는 웨이브 진행 데이터와 구조체, 적 배열 등을 편집하고 있다.

![SpawnGroupStruct 에디터 화면](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/02_SpawnGroupStruct_Editor.webp)

![WavesProgression DataTable 화면](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/05_WavesProgression_DataTable.webp)

![웨이브 데이터 편집 화면 1](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/06_WaveData_RowEditor_01.webp)

![웨이브 데이터 편집 화면 2](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/07_WaveData_RowEditor_02.webp)

![WaveStruct 필드 정의 화면](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/08_WaveStruct_FieldDefinitions.webp)

## 8. 에디터에서 수정할 수 있도록 변수 노출하기

C++ 변수라고 해서 모두 블루프린트나 에디터에서 바로 수정할 수 있는 것은 아니다. 언리얼 리플렉션 시스템에 등록하려면 `UPROPERTY`를 붙인다.

예를 들어 캐릭터의 공격 범위를 블루프린트 기본값에서 조정하고 싶다면 다음처럼 작성할 수 있다.

```cpp
UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Character")
float AttackRange = 300.0f;
```

- `UPROPERTY`: 언리얼 엔진이 이 변수를 인식하도록 등록한다.
- `EditDefaultsOnly`: 블루프린트의 기본값에서 수정할 수 있게 한다.
- `BlueprintReadOnly`: 블루프린트 그래프에서 읽을 수 있게 한다.
- `Category`: 디테일 패널에서 변수를 분류해 보여준다.

이렇게 하면 기본 로직은 C++에 두면서, 캐릭터별 값은 블루프린트에서 조정할 수 있다. 실제 프로젝트에서는 수정 권한을 `EditDefaultsOnly`, `EditAnywhere` 등 중에서 필요한 범위에 맞게 선택한다.

## 9. 적 캐릭터의 블루프린트 설정 화면

적 캐릭터 블루프린트 화면에서는 캡슐, 메시, 위젯, 화살표 등 컴포넌트를 확인할 수 있다. 상세 설정 화면에서는 충돌, 자동 Possess, 회전, 회피, Tick 최적화 같은 액터 속성을 에디터에서 조정할 수 있다.

![BP_EnemyCharacter 컴포넌트와 화살표](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/09_BP_EnemyCharacter_Components.webp)

![충돌 프리셋과 채널 설정](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/10_Collision_Settings.webp)

![AI 자동 Possess 설정](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/11_AI_AutoPossess.webp)

![캐릭터 무브먼트 회전 설정](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/12_CharacterMovement_Rotation.webp)

![캐릭터 무브먼트 RVO 회피 설정](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/13_CharacterMovement_RVO.webp)

![Tick 및 뼈대 갱신 최적화 설정](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/14_Tick_Optimization.webp)

## 10. 레벨에 배치한 블루프린트 액터

마지막 화면은 레벨에 여러 액터를 배치한 모습이다. 블루프린트 액터를 만들어 두면 같은 클래스를 여러 위치에 배치하고, 각 액터의 설정을 에디터에서 조정할 수 있다.

![레벨에 배치한 블루프린트 액터](https://raw.githubusercontent.com/Rowen030930/Today_I_Learned/main/Unreal_Portfolio_Class/assets/2026-12-11/15_BlueprintActors_Level.webp)

## 11. 헷갈리는 점과 해결 과정

### `Super::`를 호출하는 이유

**헷갈린 점:** `PossessedBy()`나 `BeginPlay()` 안에서 왜 `Super::PossessedBy()`와 `Super::BeginPlay()`를 호출하는지 헷갈렸다.

**해결 과정:** `ARPGCharacterBase`는 `ACharacter`를 상속한다. `Super`는 부모 클래스를 가리키므로, 부모가 제공하는 기본 동작을 실행한다. 그 뒤 자식 클래스의 코드를 추가할 수 있다.

### `Tick`은 항상 필요한가?

**헷갈린 점:** Tick이 매 프레임 호출된다면 항상 켜야 하는지 궁금했다.

**해결 과정:** Tick은 매 프레임 실행할 작업이 있을 때 사용한다. 현재 코드의 `PrimaryActorTick.bCanEverTick = true`는 Tick을 사용할 수 있게 설정한다. 매 프레임 작업이 필요 없는 액터라면 Tick을 비활성화해 불필요한 처리를 줄일 수 있다.

### C++ 클래스가 있는데 블루프린트를 만드는 이유

**헷갈린 점:** C++ 캐릭터 클래스가 있는데 블루프린트 캐릭터를 따로 만드는 이유가 궁금했다.

**해결 과정:** C++ 기본 클래스에는 공통 기능을 작성한다. 블루프린트는 이를 상속받아 외형, 컴포넌트, 에디터에서 조정할 값을 설정한다. 이렇게 하면 공통 로직과 에디터 작업을 함께 활용할 수 있다.

### 하드코딩과 DataTable의 차이

**헷갈린 점:** 값을 C++ 코드에 넣는 것과 DataTable에서 관리하는 것의 차이가 헷갈렸다.

**해결 과정:** 하드코딩된 값은 변경할 때 코드 수정과 빌드가 필요할 수 있다. DataTable에 웨이브별 적 종류, 수, 시간 등을 저장하면 게임 로직은 데이터를 읽어 실행하고, 데이터는 에디터에서 조정할 수 있다.

### C++ 변수를 블루프린트에서 바로 편집할 수 있는가?

**헷갈린 점:** C++에 변수를 선언하기만 하면 블루프린트 디테일 패널에서 수정할 수 있는지 궁금했다.

**해결 과정:** 블루프린트와 에디터에서 사용할 변수는 `UPROPERTY`로 등록하고 `EditDefaultsOnly` 같은 지정자로 편집 범위를 정한다. `BlueprintReadOnly` 등으로 블루프린트에서 읽을 수 있는지도 설정한다.

### `PossessedBy()`와 `UnPossessed()`의 차이

**헷갈린 점:** 두 함수가 언제 호출되는지 헷갈렸다.

**해결 과정:** `PossessedBy()`는 컨트롤러가 캐릭터를 조종하기 시작할 때, `UnPossessed()`는 조종을 해제할 때 호출된다. 각각의 상태 변화에 필요한 처리를 넣을 수 있다.

## 12. 오늘 배운 점

- C++ 기본 클래스에 캐릭터의 공통 기능을 작성할 수 있다.
- 블루프린트는 C++ 클래스를 부모로 지정해 공통 기능을 상속받을 수 있다.
- `BeginPlay()`는 게임 시작 후 초기화할 때 사용한다.
- `Tick()`은 매 프레임 실행되므로 필요한 경우에만 활성화하는 것이 좋다.
- `PossessedBy()`와 `UnPossessed()`는 컨트롤러의 Possess 상태가 바뀔 때 사용할 수 있다.
- `Super::`는 부모 클래스의 구현을 호출한다.
- 블루프린트 액터는 컴포넌트와 속성을 에디터에서 설정할 수 있다.
- 구조체와 DataTable을 이용하면 게임 데이터와 로직을 분리할 수 있다.
- 하드코딩된 값을 에디터 데이터로 관리하면 밸런스나 웨이브 구성을 수정하기 쉬워진다.
