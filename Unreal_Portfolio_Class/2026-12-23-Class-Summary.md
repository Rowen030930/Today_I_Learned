# TIL — Unreal Engine GAS 초기화 및 Attribute 체력 관리

<br>

## 1. 오늘 배운 내용

- Controller의 개념과 역할
- PlayerController와 AIController의 차이
- PossessedBy(), UnPossessed(), OnRep_Controller()
- AbilitySystemComponent 초기화
- OwnerActor와 AvatarActor의 차이
- AttributeSet을 이용한 현재 체력과 최대 체력 관리
- BaseValue와 CurrentValue의 차이
- SetNumericAttributeBase()를 이용한 체력 변경
- C++ 함수와 블루프린트 연동
- 체력 변경 이벤트를 활용한 UI 처리
- 로그를 활용한 체력 변경 테스트

<br>

## 2. Controller 이해하기

Controller는 Pawn 또는 Character를 제어하는 객체이다.

Character가 실제 게임 월드에서 움직이고 행동하는 객체라면,
Controller는 해당 Character에게 행동을 지시하는 객체이다.

| 종류 | 역할 |
| --- | --- |
| AController | Controller의 기본 클래스 |
| APlayerController | 플레이어가 조작하는 Pawn 관리 |
| AAIController | AI가 조작하는 NPC Pawn 관리 |

### Controller의 구조

```text
                 AController
                      |
          +-----------+-----------+
          |                       |
 APlayerController          AAIController
          |                       |
      Possess                  Possess
          |                       |
 Player Character           Enemy Character
```

플레이어 캐릭터는 PlayerController를 통해 입력을 전달받고,
적 캐릭터는 AIController를 통해 행동을 제어받는다.

### Possess란?

Controller가 특정 Pawn의 제어권을 가지는 것을 의미한다.

예를 들어 플레이어가 캐릭터를 조작하기 시작하거나,
AIController가 적 캐릭터를 제어하기 시작하는 상황이다.

<br>

## 3. Controller 관련 함수

### 3-1. PossessedBy()

```cpp
void ARPGCharacterBase::PossessedBy(AController* NewController)
{
    Super::PossessedBy(NewController);

    if (AbilitySystemComponent)
    {
        AbilitySystemComponent->InitAbilityActorInfo(this, this);
    }
}
```

PossessedBy()는 Pawn이 Controller에 의해 제어되기 시작할 때
서버에서 호출되는 함수이다.

이번 수업에서는 이 시점에 AbilitySystemComponent의
ActorInfo를 초기화하였다.

### Super::PossessedBy()

```cpp
Super::PossessedBy(NewController);
```

부모 클래스의 PossessedBy()를 호출한다.

언리얼 엔진에서 기본적으로 처리하는 Controller 관련 로직을
유지하면서 추가적인 GAS 초기화 로직을 실행하기 위해 사용한다.

<br>

### 3-2. UnPossessed()

```cpp
void ARPGCharacterBase::UnPossessed()
{
    Super::UnPossessed();
}
```

Controller가 Pawn의 제어권을 해제할 때 호출되는 함수이다.

이번 수업에서는 부모 클래스의 함수만 호출하였다.

추후 프로젝트 구조에 따라 다음과 같은 작업을 추가할 수 있다.

- Controller 관련 데이터 정리
- 입력 관련 처리 해제
- GAS 관련 상태 정리
- 캐릭터 제어 상태 초기화

<br>

### 3-3. OnRep_Controller()

```cpp
void ARPGCharacterBase::OnRep_Controller()
{
    Super::OnRep_Controller();

    if (AbilitySystemComponent)
    {
        AbilitySystemComponent->RefreshAbilityActorInfo();
    }
}
```

OnRep_Controller()는 네트워크 복제를 통해 클라이언트의
Controller 정보가 갱신되었을 때 호출되는 함수이다.

Controller 정보가 변경되면 GAS 내부에서 참조하고 있는
ActorInfo도 갱신할 필요가 있다.

```cpp
AbilitySystemComponent->RefreshAbilityActorInfo();
```

기존 ActorInfo를 바탕으로 관련 정보를 다시 갱신한다.

단, RefreshAbilityActorInfo()는 최초 초기화를 대신하는 함수가 아니다.
클라이언트의 최초 GAS 초기화 방식은 ASC의 소유 위치와
프로젝트의 네트워크 구조에 따라 별도로 설계해야 한다.

### 함수 비교

| 함수 | 호출 시점 | 역할 |
| --- | --- | --- |
| PossessedBy() | 서버에서 Pawn의 제어권 획득 | GAS ActorInfo 초기화 |
| UnPossessed() | Pawn의 제어권 해제 | 제어 관련 상태 정리 |
| OnRep_Controller() | 클라이언트에서 Controller 정보 복제 | GAS ActorInfo 갱신 |

<br>

## 4. AbilitySystemComponent 초기화

```cpp
AbilitySystemComponent->InitAbilityActorInfo(this, this);
```

InitAbilityActorInfo()는 GAS에서 사용할 Actor 정보를
초기화하는 함수이다.

### 함수 원형

```cpp
void UAbilitySystemComponent::InitAbilityActorInfo(
    AActor* InOwnerActor,
    AActor* InAvatarActor
);
```

| 매개변수 | 역할 |
| --- | --- |
| InOwnerActor | AbilitySystemComponent를 논리적으로 소유하는 Actor |
| InAvatarActor | 실제 게임 월드에서 Ability를 수행하는 Actor |

### OwnerActor와 AvatarActor

OwnerActor는 GAS의 소유 주체이며,
AvatarActor는 실제로 게임 월드에서 행동하는 객체이다.

체력뿐만 아니라 Gameplay Ability, Gameplay Effect,
Gameplay Tag 등 GAS 시스템 전반에 관련된 개념이다.

이번 수업에서는 Character가 ASC를 소유하고,
Character 자신이 실제 행동도 수행하는 구조이다.

따라서 두 매개변수 모두 this를 전달하였다.

```cpp
InitAbilityActorInfo(this, this);
```

```text
RPGCharacterBase
    |
    +-- OwnerActor  : this
    |
    +-- AvatarActor : this
    |
    +-- AbilitySystemComponent
    |
    +-- AttributeSet
          |
          +-- Health
          +-- MaxHealth
```

### OwnerActor와 AvatarActor가 다른 경우

멀티플레이 게임에서는 ASC를 PlayerState에 두고,
실제 행동을 수행하는 객체를 Character로 설정할 수도 있다.

```cpp
InitAbilityActorInfo(PlayerState, Character);
```

이러한 구조에서는 캐릭터가 사망하거나 교체되어도
PlayerState를 통해 GAS 데이터를 유지하도록 설계할 수 있다.

<br>

## 5. AttributeSet을 이용한 체력 관리

### RPGAttributeSet.h

```cpp
// 현재 체력
UPROPERTY(BlueprintReadOnly, Category = "Health")
FGameplayAttributeData Health;

ATTRIBUTE_ACCESSORS(URPGAttributeSet, Health)

// 최대 체력
UPROPERTY(BlueprintReadOnly, Category = "Health")
FGameplayAttributeData MaxHealth;

ATTRIBUTE_ACCESSORS(URPGAttributeSet, MaxHealth)
```

AttributeSet은 GAS에서 사용하는 게임 속성을 관리하는 클래스이다.

이번 수업에서는 현재 체력과 최대 체력을 관리하였다.

| 속성 | 설명 |
| --- | --- |
| Health | 현재 체력을 나타내는 Attribute |
| MaxHealth | 최대 체력을 나타내는 Attribute |

AttributeSet을 활용하면 체력 외에도 다양한 속성을 관리할 수 있다.

- 공격력
- 방어력
- 이동 속도
- 스태미나
- 마나

<br>

### 5-1. FGameplayAttributeData

```cpp
FGameplayAttributeData Health;
```

일반적인 float 변수와 달리 GAS에서 사용하는
Attribute 전용 데이터 타입이다.

내부적으로 BaseValue와 CurrentValue를 관리한다.

| 종류 | 설명 |
| --- | --- |
| BaseValue | Attribute의 기본값 |
| CurrentValue | 활성화된 Modifier 등의 영향을 반영한 현재 값 |

예를 들어 기본 공격력이 100이고,
일시적인 공격력 증가 효과가 20이라면 다음과 같다.

```text
BaseValue    : 100
Modifier     : +20
CurrentValue : 120
```

```cpp
AttributeSet->Health.GetBaseValue();
AttributeSet->Health.GetCurrentValue();
```

GetBaseValue()는 기본값을 반환하고,
GetCurrentValue()는 현재 적용된 값을 반환한다.

주의할 점은 Health라는 속성의 이름이 현재 체력을 의미하더라도,
해당 Attribute 내부에는 BaseValue와 CurrentValue가
각각 존재한다는 것이다.

<br>

### 5-2. ATTRIBUTE_ACCESSORS

```cpp
ATTRIBUTE_ACCESSORS(URPGAttributeSet, Health)
```

Attribute에 접근하거나 값을 변경하기 위한 함수들을
생성하는 매크로이다.

대표적으로 다음과 같은 함수들이 생성된다.

```cpp
GetHealthAttribute();
GetHealth();
SetHealth();
InitHealth();
```

| 함수 | 역할 |
| --- | --- |
| GetHealthAttribute() | Health Attribute를 식별하는 정보 반환 |
| GetHealth() | 현재 Health 값 반환 |
| SetHealth() | Health의 BaseValue 변경 |
| InitHealth() | Health의 BaseValue와 CurrentValue 초기화 |

직접 Getter와 Setter를 반복해서 작성하지 않아도 된다는
장점이 있다.

<br>

## 6. 블루프린트에서 AttributeSet 확인

![AttributeSet 설정](./assets/2026-12-23/01_AttributeSet.webp)

BP_EnemyCharacter의 디테일 패널에서
RPGAttributeSet이 설정되어 있는 것을 확인하였다.

| 항목 | 설명 |
| --- | --- |
| WB Enemy HPRef | 적 체력 UI 위젯의 참조 변수 |
| Health Percent | 체력 비율을 저장하는 변수 |
| Attribute Set | 캐릭터의 Attribute를 관리하는 객체 |

이미지에서는 WB Enemy HPRef가 None이고,
Health Percent는 0.0으로 설정되어 있다.

이는 해당 화면에서 확인한 기본값이며,
실제 실행 중 위젯 참조와 체력 비율은 별도의 로직으로
설정해야 한다.

<br>

## 7. 체력 변경 테스트 함수 구현

### RPGCharacterBase.h

```cpp
public:

    UFUNCTION(BlueprintCallable, Category = "Health")
    void TestHealthValue();
```

UFUNCTION의 BlueprintCallable을 사용하면
C++에서 구현한 함수를 블루프린트에서 호출할 수 있다.

Category를 Health로 설정하여 블루프린트에서
체력 관련 함수로 분류하였다.

### RPGCharacterBase.cpp

```cpp
void ARPGCharacterBase::TestHealthValue()
{
    if (!IsValid(AttributeSet))
    {
        return;
    }

    const float baseMaxValue =
        AttributeSet->MaxHealth.GetBaseValue();

    const float baseValue =
        AttributeSet->Health.GetBaseValue();

    const FGameplayAttribute HP =
        URPGAttributeSet::GetHealthAttribute();

    MYSCREENLOG("Start0");

    AttributeSet->SetMaxHealth(100.0f);
    AttributeSet->SetHealth(100.0f);

    MYLOG(
        "Value Set Complete %f, %f",
        AttributeSet->Health.GetBaseValue(),
        AttributeSet->MaxHealth.GetBaseValue()
    );

    MYSCREENLOG("Value Set Complete");

    const float changeValue =
        AttributeSet->Health.GetBaseValue() - 30.0f;

    AbilitySystemComponent->SetNumericAttributeBase(
        HP,
        changeValue
    );

    MYLOG(
        "Value Set Complete %f, %f",
        AttributeSet->Health.GetBaseValue(),
        AttributeSet->MaxHealth.GetBaseValue()
    );

    MYSCREENLOG("Complete");
}
```

<br>

## 8. 코드 분석

### 8-1. AttributeSet 유효성 검사

```cpp
if (!IsValid(AttributeSet))
{
    return;
}
```

AttributeSet이 유효한 객체인지 확인한다.

유효하지 않은 객체에 접근하여 발생할 수 있는
오류를 방지하기 위해 사용한다.

<br>

### 8-2. 기존 체력 값 가져오기

```cpp
const float baseMaxValue =
    AttributeSet->MaxHealth.GetBaseValue();

const float baseValue =
    AttributeSet->Health.GetBaseValue();
```

현재 설정된 최대 체력과 체력의 BaseValue를 가져온다.

이번 테스트 코드에서는 값을 가져오기만 하고,
이후 연산에는 사용하지 않았다.

<br>

### 8-3. Health Attribute 가져오기

```cpp
const FGameplayAttribute HP =
    URPGAttributeSet::GetHealthAttribute();
```

Health의 숫자 자체를 가져오는 것이 아니라,
GAS에서 Health라는 속성을 식별할 수 있는 정보를 가져온다.

```text
GetHealth()          → 체력 값
GetHealthAttribute() → 체력 속성의 식별 정보
```

이 정보를 이용하여 AbilitySystemComponent에게
어떤 Attribute를 변경할 것인지 전달할 수 있다.

<br>

### 8-4. 체력 초기값 설정

```cpp
AttributeSet->SetMaxHealth(100.0f);
AttributeSet->SetHealth(100.0f);
```

최대 체력과 현재 체력의 기본값을 100으로 설정하였다.

```text
Health    : 100
MaxHealth : 100
```

<br>

### 8-5. 변경할 체력 계산

```cpp
const float changeValue =
    AttributeSet->Health.GetBaseValue() - 30.0f;
```

기존 체력의 BaseValue에서 30을 감소시킨 값을 계산한다.

```text
100 - 30 = 70
```

아직 실제 Attribute를 변경한 것은 아니며,
변경할 값을 계산하여 변수에 저장한 것이다.

<br>

### 8-6. SetNumericAttributeBase()

```cpp
AbilitySystemComponent->SetNumericAttributeBase(
    HP,
    changeValue
);
```

AbilitySystemComponent를 통해 특정 Attribute의
BaseValue를 변경하는 함수이다.

| 매개변수 | 전달한 값 | 설명 |
| --- | --- | --- |
| Attribute | HP | 변경할 Attribute |
| NewBaseValue | 70 | 새롭게 설정할 기본값 |

주의할 점은 두 번째 매개변수가 감소량이 아니라
변경할 최종 BaseValue라는 것이다.

```cpp
SetNumericAttributeBase(HP, 30.0f);
```

위와 같이 작성하면 체력이 30만큼 감소하는 것이 아니라,
Health의 BaseValue가 30으로 설정된다.

실제 게임에서는 데미지, 회복, 버프 등의 처리를
Gameplay Effect로 구성할 수도 있다.

이번 수업에서는 Attribute 변경 동작을 확인하기 위해
SetNumericAttributeBase()를 사용하였다.

<br>

## 9. 체력 변경 이벤트와 UI 연동

![OnHealthChanged 이벤트](./assets/2026-12-23/02_OnHealthChanged.webp)

BP_EnemyCharacter에서 Event OnHealthChanged가 발생하면
Show Health Bar 함수를 호출하도록 연결하였다.

```text
Event OnHealthChanged
          |
          v
    Show Health Bar
```

OnHealthChanged 이벤트에는 다음과 같은 데이터가 존재한다.

| 항목 | 설명 |
| --- | --- |
| Delta Value | 체력 변경량을 전달하기 위한 값 |
| Event Tags | 이벤트 관련 Gameplay Tag 정보 |

체력이 변경되었을 때 UI 관련 함수를 호출하는
이벤트 기반 구조이다.

다만 OnHealthChanged의 C++ 선언 및 호출 코드와
Show Health Bar의 내부 구현은 이번 수업 자료에
포함되어 있지 않으므로 세부 동작은 추가 확인이 필요하다.

### 이벤트 기반 UI 처리의 장점

매 프레임 Tick에서 체력 변경 여부를 확인하는 대신,
체력이 변경되는 시점에 UI 관련 로직을 실행할 수 있다.

```text
Tick 방식

매 프레임 실행
    |
    v
체력 확인
    |
    v
UI 처리
```

```text
이벤트 기반 방식

체력 변경 발생
    |
    v
OnHealthChanged
    |
    v
UI 처리
```

이벤트 기반 구조를 사용하면 불필요한 반복 확인을 줄이고,
게임 로직과 UI 로직을 분리하는 데 도움이 된다.

### 체력 비율 계산

추후 Progress Bar에 체력을 표시하려면
현재 체력을 최대 체력으로 나누어 비율을 구할 수 있다.

```cpp
HealthPercent = Health / MaxHealth;
```

예를 들어 현재 체력이 70이고 최대 체력이 100이라면,

```text
70 / 100 = 0.7
```

Progress Bar에는 70%의 체력이 표시된다.

실제 구현에서는 MaxHealth가 0인 경우도 고려해야 한다.

<br>

## 10. 블루프린트에서 C++ 함수 호출

![BeginPlay 체력 테스트](./assets/2026-12-23/03_BeginPlay_Test.webp)

레벨 블루프린트의 Event BeginPlay에서
Test Health Value 함수를 호출하도록 연결하였다.

Target에는 레벨에 배치된 BP_EnemyCharacter를 연결하였다.

```text
Event BeginPlay
       |
       v
Test Health Value
       |
       +-- Target : BP_EnemyCharacter
```

게임이 시작되면 해당 적 캐릭터의
TestHealthValue() 함수가 실행된다.

C++에서 구현한 함수를 블루프린트에서 호출할 수 있는 이유는
UFUNCTION에 BlueprintCallable을 지정했기 때문이다.

```cpp
UFUNCTION(BlueprintCallable, Category = "Health")
void TestHealthValue();
```

<br>

## 11. 디버깅 및 실행 결과

![체력 변경 디버깅 결과](./assets/2026-12-23/04_Health_Debug.webp)

### 화면 출력 로그

```text
Start0
Value Set Complete
Complete
```

### Output Log

```text
LogTemp: Warning: Value Set Complete 100.000000, 100.000000

LogTemp: Warning: Value Set Complete 70.000000, 100.000000
```

### 테스트 결과

| 단계 | Health BaseValue | MaxHealth BaseValue |
| --- | --- | --- |
| 초기값 설정 | 100 | 100 |
| 체력 30 감소 | 70 | 100 |

최대 체력은 100으로 유지되면서
Health의 BaseValue가 100에서 70으로 변경된 것을 확인하였다.

이를 통해 AbilitySystemComponent를 이용한
Attribute 변경이 정상적으로 이루어졌음을 확인하였다.

단, 이번 로그에서는 BaseValue를 출력했으므로
CurrentValue와 실제 체력 UI의 표시 결과까지
검증한 것은 아니다.

<br>

## 12. 오늘 수업 핵심 구조

```text
[Controller]
      |
      | Possess
      v
[RPGCharacterBase]
      |
      | PossessedBy()
      v
[AbilitySystemComponent]
      |
      | InitAbilityActorInfo()
      v
[GAS ActorInfo 초기화]


[Level Blueprint]
      |
      | Event BeginPlay
      v
[TestHealthValue()]
      |
      +-- SetMaxHealth(100)
      |
      +-- SetHealth(100)
      |
      +-- 변경할 체력 계산
      |       100 - 30 = 70
      |
      v
[SetNumericAttributeBase()]
      |
      v
[AttributeSet]
      |
      +-- Health BaseValue    : 70
      |
      +-- MaxHealth BaseValue : 100


[체력 변경 이벤트 - UI 연결 구조]
      |
      v
[Event OnHealthChanged]
      |
      v
[Show Health Bar]
```

Controller를 통해 캐릭터의 제어권을 설정하고,
GAS의 ActorInfo를 초기화한다.

이후 AbilitySystemComponent를 통해 Attribute를 변경하고,
체력 변경 이벤트를 UI 처리와 연결하는 구조를 학습하였다.

<br>

## 13. 헷갈린 점과 해결 과정

### 13-1. Controller와 Character의 차이

처음에는 Character가 직접 플레이어의 모든 행동을
제어하는 객체라고 생각하였다.

하지만 Controller와 Character는 역할이 분리되어 있다.

- Controller : 행동을 제어하는 객체
- Character : 실제 게임 월드에서 행동하는 객체

플레이어와 AI 모두 Character를 사용할 수 있지만,
어떤 Controller가 제어하는지에 따라 행동 방식이 달라진다.

<br>

### 13-2. InitAbilityActorInfo()에 this를 두 번 전달하는 이유

```cpp
AbilitySystemComponent->InitAbilityActorInfo(this, this);
```

같은 객체를 두 번 전달하는 이유가 헷갈렸다.

첫 번째 this는 GAS의 소유 주체인 OwnerActor이고,
두 번째 this는 실제 행동을 수행하는 AvatarActor이다.

현재 구조에서는 Character가 두 역할을 모두 담당하므로
같은 객체를 전달한다.

ASC가 PlayerState에 존재하는 구조라면
서로 다른 객체를 전달할 수도 있다.

<br>

### 13-3. PossessedBy()와 OnRep_Controller()의 차이

두 함수 모두 Controller와 관련된 함수이기 때문에
호출 시점이 헷갈렸다.

PossessedBy()는 서버에서 Pawn의 제어권을 획득할 때 호출되고,
OnRep_Controller()는 클라이언트에서 Controller 정보가
복제되었을 때 호출된다.

서버와 클라이언트의 실행 환경을 구분하여
이해할 필요가 있다.

<br>

### 13-4. GetHealth()와 GetHealthAttribute()의 차이

```cpp
AttributeSet->GetHealth();
```

Health의 현재 숫자 값을 반환한다.

```cpp
URPGAttributeSet::GetHealthAttribute();
```

Health라는 Attribute를 식별하기 위한 정보를 반환한다.

SetNumericAttributeBase()에서는 어떤 속성을 변경할지
알아야 하므로 GetHealthAttribute()를 사용한다.

<br>

### 13-5. SetNumericAttributeBase()는 감소량을 전달하는 함수인가?

처음에는 두 번째 매개변수에 감소량을 전달하는
함수라고 생각할 수 있었다.

하지만 실제로는 변경할 최종 BaseValue를 전달한다.

```cpp
const float changeValue =
    AttributeSet->Health.GetBaseValue() - 30.0f;

AbilitySystemComponent->SetNumericAttributeBase(
    HP,
    changeValue
);
```

따라서 기존 체력에서 감소량을 먼저 계산한 후,
계산된 값을 전달해야 한다.

<br>

### 13-6. BaseValue와 CurrentValue의 차이

BaseValue는 Attribute의 기본값이고,
CurrentValue는 Modifier 등의 영향을 반영한 현재 값이다.

두 값이 항상 같은 것은 아니다.

따라서 실제 게임 UI에서 체력을 표시할 때는
어떤 값을 사용해야 하는지 구분해야 한다.

일반적으로 현재 체력 UI에는 CurrentValue에 해당하는
GetHealth()의 반환값을 사용하는 것이 적절하다.

<br>

### 13-7. 체력 UI를 Tick에서 계속 갱신해야 하는가?

매 프레임 체력을 확인하고 UI를 갱신하는 방식은
불필요한 연산을 발생시킬 수 있다.

이번 수업에서는 OnHealthChanged 이벤트를 통해
체력 변경 시 Show Health Bar를 호출하도록 구성하였다.

이를 통해 이벤트 기반으로 게임 로직과 UI를
연결할 수 있다는 것을 이해하였다.

<br>

## 14. 코드 개선 사항

수업에서 작성한 코드를 바탕으로 추가적인
안전성과 가독성을 고려하였다.

### 개선한 TestHealthValue()

```cpp
void ARPGCharacterBase::TestHealthValue()
{
    // GAS 관련 객체의 유효성 검사
    if (!IsValid(AttributeSet) ||
        !IsValid(AbilitySystemComponent))
    {
        return;
    }

    // 변경할 Attribute 정보 가져오기
    const FGameplayAttribute HealthAttribute =
        URPGAttributeSet::GetHealthAttribute();

    // 체력 초기값 설정
    AttributeSet->SetMaxHealth(100.0f);
    AttributeSet->SetHealth(100.0f);

    // 변경할 체력 계산
    const float NewHealth = FMath::Clamp(
        AttributeSet->Health.GetBaseValue() - 30.0f,
        0.0f,
        AttributeSet->MaxHealth.GetBaseValue()
    );

    // Health의 BaseValue 변경
    AbilitySystemComponent->SetNumericAttributeBase(
        HealthAttribute,
        NewHealth
    );

    // 변경 결과 확인
    MYLOG(
        "Health: %f / %f",
        AttributeSet->GetHealth(),
        AttributeSet->GetMaxHealth()
    );
}
```

### 개선한 부분

| 개선 사항 | 이유 |
| --- | --- |
| ASC 유효성 검사 추가 | 유효하지 않은 객체 접근 방지 |
| 사용하지 않는 변수 제거 | 불필요한 코드 제거 |
| HP를 HealthAttribute로 변경 | 변수의 역할을 명확하게 표현 |
| changeValue를 NewHealth로 변경 | 변경할 최종 체력이라는 의미 전달 |
| FMath::Clamp() 사용 | 테스트 체력 기본값의 범위 제한 |
| GetHealth()로 로그 출력 | 현재 적용된 체력 값 확인 |

이번 개선 코드는 수업 코드와 별도로 작성한 예시이며,
실제 프로젝트에서 컴파일 및 실행 검증을 진행하지는 않았다.

또한 실전 GAS에서는 모든 체력 변경 경로에 대한 범위 제한을
AttributeSet의 관련 콜백 등을 통해 일관되게 관리하는
설계가 필요하다.

<br>

## 15. 개인 프로젝트 적용 방향

개인 프로젝트 LAST SIGNAL에서도 GAS를 활용하여
플레이어와 좀비의 체력을 관리할 수 있다.

```text
Character
    |
    +-- AbilitySystemComponent
    |
    +-- AttributeSet
    |      |
    |      +-- Health
    |      +-- MaxHealth
    |      +-- Stamina
    |      +-- AttackPower
    |
    +-- Gameplay Effect
    |      |
    |      +-- Damage
    |      +-- Heal
    |      +-- Buff
    |
    +-- Health Changed Event
           |
           +-- Player HUD
           +-- Enemy Health Bar
```

추후 구현할 기능은 다음과 같다.

- 플레이어 체력 관리
- 좀비 체력 관리
- 총기 공격에 의한 데미지 처리
- Gameplay Effect를 이용한 체력 감소
- 체력 회복 아이템
- 체력 변경 이벤트를 통한 UI 갱신
- 체력이 0일 때 사망 처리

<br>

## 16. 오늘의 핵심 정리

| 개념 | 핵심 내용 |
| --- | --- |
| Controller | Pawn의 행동을 제어하는 객체 |
| Possess | Controller가 Pawn의 제어권을 획득 |
| PossessedBy() | 서버에서 Pawn이 제어권을 부여받을 때 호출 |
| UnPossessed() | Pawn의 제어권이 해제될 때 호출 |
| OnRep_Controller() | 클라이언트의 Controller 복제 정보 갱신 |
| InitAbilityActorInfo() | GAS에서 사용할 ActorInfo 초기화 |
| RefreshAbilityActorInfo() | 기존 ActorInfo 갱신 |
| OwnerActor | GAS의 논리적 소유 주체 |
| AvatarActor | 실제 Ability를 수행하는 Actor |
| AttributeSet | 게임 속성을 관리하는 클래스 |
| BaseValue | Attribute의 기본값 |
| CurrentValue | Modifier 등의 영향을 반영한 현재 값 |
| SetNumericAttributeBase() | Attribute의 BaseValue 변경 |
| BlueprintCallable | 블루프린트에서 C++ 함수 호출 허용 |
| OnHealthChanged | 체력 변경 관련 이벤트 |

<br>

## 17. 정리

오늘은 단순히 float 변수로 체력을 관리하는 방식에서 벗어나,
GAS를 활용하여 캐릭터의 속성을 관리하는 방법을 학습하였다.

특히 Controller의 역할과 GAS 초기화 시점,
OwnerActor와 AvatarActor의 차이를 이해할 수 있었다.

또한 C++에서 Attribute를 변경하고,
블루프린트에서 테스트 함수를 호출하며,
체력 변경 이벤트를 UI와 연결하는 구조를 학습하였다.

앞으로는 Gameplay Effect와 AttributeSet의 콜백 함수를 활용하여
데미지, 회복, 사망 처리까지 구현하고 싶다.

단순히 기능이 동작하는 것뿐만 아니라,
게임 로직과 UI 로직을 분리하고 확장성과 유지보수성을
고려한 구조를 설계하는 것을 목표로 한다.
