# TIL — Gameplay Ability System(GAS) 초기 설정 및 Ability System Component 구현

- 학습 날짜: 2026-12-21
- 학습 주제: GAS, Ability System Component, Interface, Replication
- 개발 환경: Unreal Engine 5, C++

<br>

## 1. 오늘 배운 내용

- Gameplay Ability System(GAS)의 개념과 사용 목적
- Gameplay Abilities 플러그인 활성화
- RPG.Build.cs에 GAS 관련 모듈 추가
- UAbilitySystemComponent를 상속한 사용자 정의 클래스 생성
- IAbilitySystemInterface 인터페이스 상속
- UPROPERTY를 활용한 컴포넌트 참조 관리
- CreateDefaultSubobject를 활용한 컴포넌트 생성
- SetIsReplicated를 활용한 네트워크 복제 설정
- GetAbilitySystemComponent 함수 재정의
- 캐릭터와 GAS 시스템 연결

<br>

## 2. Gameplay Ability System(GAS)이란?

GAS(Gameplay Ability System)는 언리얼 엔진에서
캐릭터의 능력, 능력치, 상태, 효과 등을 체계적으로
관리할 수 있도록 제공하는 프레임워크이다.

게임에서 다음과 같은 기능을 구현할 때 활용할 수 있다.

- 체력 및 최대 체력
- 공격력 및 방어력
- 스태미나
- 공격 및 스킬
- 피해 및 회복
- 버프 및 디버프
- 스킬 쿨타임
- 기절 및 사망 상태
- 멀티플레이어 네트워크 동기화

### GAS를 사용하는 이유

예를 들어 캐릭터가 독에 걸려 5초 동안
1초마다 체력이 10씩 감소하는 기능을 구현한다고 가정한다.

GAS를 사용하지 않는다면 다음 기능을 직접 구현해야 한다.

- 독 상태를 관리하는 변수
- 1초마다 실행되는 타이머
- 체력을 감소시키는 함수
- 5초 후 타이머를 종료하는 기능
- 독 상태를 해제하는 기능

GAS를 사용하면 Gameplay Effect를 생성하고
다음과 같은 값을 설정하여 구현할 수 있다.

| 항목 | 설정값 |
|---|---|
| Gameplay Effect | GE_Poison |
| 지속 시간 | 5초 |
| 적용 주기 | 1초 |
| 변경할 속성 | Health |
| 변경할 수치 | -10 |
| 상태 태그 | State.Poisoned |

GAS가 설정된 지속 시간과 반복 적용을 관리하므로
관련 기능을 처음부터 모두 구현할 필요가 줄어든다.

즉, GAS는 게임플레이 기능을 자동으로 만들어 주는 시스템이 아니라
복잡한 게임플레이 기능을 효율적으로 구현하고 관리할 수 있도록
도와주는 시스템이다.

<br>

## 3. GAS의 주요 구성 요소

| 구성 요소 | 역할 | 예시 |
|---|---|---|
| Ability System Component | GAS 전체 관리 | 능력 실행 및 효과 적용 |
| Attribute Set | 캐릭터 능력치 관리 | 체력, 공격력, 스태미나 |
| Gameplay Ability | 캐릭터 행동 정의 | 사격, 재장전, 구르기 |
| Gameplay Effect | 능력치 및 상태 변화 | 피해, 회복, 독 |
| Gameplay Tag | 상태 및 분류 관리 | 사망, 기절, 재장전 |
| Gameplay Cue | 시각 및 청각 연출 | 피격 이펙트, 사운드 |

### GAS의 기본 구조

```text
Character
    │
    ▼
Ability System Component (ASC)
    │
    ├── Attribute Set
    │   └── 체력, 공격력, 스태미나
    │
    ├── Gameplay Ability
    │   └── 공격, 스킬, 달리기
    │
    ├── Gameplay Effect
    │   └── 피해, 회복, 버프
    │
    ├── Gameplay Tag
    │   └── 사망, 기절, 재장전
    │
    └── Gameplay Cue
        └── 파티클, 사운드
```

이번 강의에서는 GAS의 핵심 관리자인
Ability System Component를 생성하고
캐릭터와 연결하는 작업을 진행하였다.

<br>

## 4. Gameplay Abilities 플러그인 활성화

![Gameplay Abilities 플러그인 활성화](assets/2026-12-18/01_Gameplay_Abilities_Plugin.webp)

언리얼 엔진에서 GAS를 사용하기 위해서는
Gameplay Abilities 플러그인을 활성화해야 한다.

### 활성화 방법

1. 언리얼 에디터 상단의 Edit 메뉴를 선택한다.
2. Plugins 메뉴를 선택한다.
3. Gameplay Abilities를 검색한다.
4. Gameplay Abilities 플러그인을 활성화한다.
5. 재시작 안내가 표시되면 에디터를 재시작한다.

### Gameplay Abilities 플러그인

언리얼 엔진에서 복잡한 게임플레이 상호작용을
처리하기 위한 Gameplay Ability 및 Gameplay Effect
관련 기능을 제공한다.

플러그인을 활성화한 이후 C++에서 GAS를 사용하기 위해서는
프로젝트의 모듈 의존성도 설정해야 한다.

<br>

## 5. RPG.Build.cs 모듈 설정

GAS 관련 클래스를 C++에서 사용하기 위해
RPG.Build.cs에 필요한 모듈을 추가하였다.

### RPG.Build.cs

```csharp
public RPG(ReadOnlyTargetRules Target) : base(Target)
{
    PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

    PublicDependencyModuleNames.AddRange(new string[]
    {
        "Core",
        "CoreUObject",
        "Engine",
        "InputCore",
        "EnhancedInput",

        // Gameplay Tag 관련 기능
        "GameplayTags",

        // Gameplay Ability System 관련 기능
        "GameplayAbilities",

        // Gameplay Task 관련 기능
        "GameplayTasks",
    });
}
```

위 코드는 강의에서 제공된 모듈 설정 부분이며,
기존 Build.cs의 다른 설정은 그대로 유지해야 한다.

### 추가한 모듈 설명

| 모듈 | 역할 |
|---|---|
| GameplayTags | 게임플레이 상태 및 태그 관리 |
| GameplayAbilities | GAS의 능력, 효과, 속성 관리 |
| GameplayTasks | 비동기 게임플레이 작업 관리 |

### GameplayTags

캐릭터의 상태나 게임플레이 정보를
계층적인 이름으로 관리하는 기능을 제공한다.

```text
State.Dead
State.Stunned
State.Reloading

Ability.Combat.Fire
Ability.Combat.Reload

Damage.Fire
Damage.Poison
```

이전 강의에서 FGameplayTagContainer를 사용한 이후
발생한 모듈 의존성 문제를 해결하기 위해 추가하였다.

### GameplayAbilities

GAS의 핵심 기능을 제공하는 모듈이다.

대표적으로 다음과 같은 클래스를 사용할 수 있다.

```cpp
UAbilitySystemComponent
UGameplayAbility
UGameplayEffect
UAttributeSet
```

### GameplayTasks

즉시 종료되지 않고 일정 시간 동안 진행되거나
특정 이벤트를 기다리는 작업을 관리하는 모듈이다.

예를 들어 다음과 같은 작업에 활용할 수 있다.

- 공격 애니메이션이 종료될 때까지 대기
- 일정 시간이 지날 때까지 대기
- 특정 게임플레이 이벤트 대기
- 플레이어 입력 대기

GAS에서 사용하는 Ability Task는 이러한 작업 시스템을 기반으로 한다.

### Build.cs에 모듈을 추가하는 이유

언리얼 엔진은 다양한 기능을 모듈 단위로 관리한다.

특정 모듈에서 제공하는 클래스를 사용하기 위해서는
프로젝트가 해당 모듈에 의존한다는 것을 설정해야 한다.

```text
RPG 프로젝트
    │
    ├── GameplayTags
    ├── GameplayAbilities
    └── GameplayTasks
```

플러그인 활성화와 Build.cs 모듈 설정은
서로 다른 역할을 수행한다.

- 플러그인 활성화: 프로젝트에서 플러그인을 사용할 수 있도록 설정
- Build.cs: C++ 모듈의 빌드 및 링크 의존성 설정
- Include: 소스 코드에서 필요한 클래스 선언 및 정의를 가져옴

<br>

## 6. RPGAbilitySystemComponent 클래스 생성

언리얼 엔진에서 제공하는 UAbilitySystemComponent를
상속받아 프로젝트 전용 Ability System Component를 생성하였다.

### RPGAbilitySystemComponent.h

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

#include "CoreMinimal.h"
#include "AbilitySystemComponent.h"
#include "RPGAbilitySystemComponent.generated.h"

UCLASS()
class RPG_API URPGAbilitySystemComponent
    : public UAbilitySystemComponent
{
    GENERATED_BODY()
};
```

### RPGAbilitySystemComponent.cpp

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#include "RPGAbilitySystemComponent.h"
```

현재는 별도의 변수나 함수를 추가하지 않은 상태이다.

하지만 UAbilitySystemComponent를 상속받았기 때문에
부모 클래스에서 제공하는 GAS 기능을 사용할 수 있다.

### 클래스 상속 구조

```text
UObject
    │
    ▼
UActorComponent
    │
    ▼
UGameplayTasksComponent
    │
    ▼
UAbilitySystemComponent
    │
    ▼
URPGAbilitySystemComponent
```

### UAbilitySystemComponent란?

GAS의 핵심 기능을 관리하는 컴포넌트이다.

줄여서 ASC라고 부른다.

주요 역할은 다음과 같다.

- Gameplay Ability 부여
- Gameplay Ability 실행 및 취소
- Gameplay Effect 적용 및 제거
- Gameplay Tag 관리
- Attribute 변경 관리
- 네트워크 복제 및 예측 지원

쉽게 말하면 캐릭터의 능력과 효과를 관리하는
전투 시스템 관리자라고 생각할 수 있다.

### 왜 기존 UAbilitySystemComponent를 바로 사용하지 않을까?

다음과 같이 기본 클래스를 직접 사용하는 것도 가능하다.

```cpp
UAbilitySystemComponent* AbilitySystemComponent;
```

하지만 프로젝트 전용 클래스를 만들어 상속받으면
추후 게임에 필요한 기능을 추가하기 편리하다.

```cpp
URPGAbilitySystemComponent* AbilitySystemComponent;
```

예를 들어 다음과 같은 기능을 추가할 수 있다.

- 프로젝트 전용 능력 초기화
- 기본 스킬 등록
- 캐릭터별 능력 부여
- 공통 피해 처리 기능
- Gameplay Tag 관련 편의 함수
- 프로젝트 전용 디버깅 기능

현재는 클래스 내부가 비어 있지만
추후 확장할 수 있는 구조를 미리 준비한 것이다.

<br>

## 7. IAbilitySystemInterface 상속

GAS를 캐릭터와 연결하기 위해
ARPGCharacterBase에 IAbilitySystemInterface를 상속하였다.

### RPGCharacterBase.h

```cpp
#include "AbilitySystemInterface.h"
```

```cpp
UCLASS()
class RPG_API ARPGCharacterBase
    : public ACharacter,
      public IAbilitySystemInterface
{
    GENERATED_BODY()
};
```

### IAbilitySystemInterface란?

외부에서 액터가 가지고 있는
Ability System Component에 접근할 수 있도록
제공하는 인터페이스이다.

인터페이스는 특정 기능을 제공하기 위한
공통된 규칙이라고 생각할 수 있다.

예를 들어 플레이어, 좀비, 보스가
각각 다른 클래스라고 가정한다.

```text
PlayerCharacter
EnemyCharacter
BossCharacter
```

외부에서 각 캐릭터의 ASC에 접근하려면
클래스마다 접근하는 방법이 달라질 수 있다.

IAbilitySystemInterface를 사용하면
GetAbilitySystemComponent라는 공통 함수를 통해
ASC에 접근할 수 있다.

```text
외부 시스템
    │
    ▼
IAbilitySystemInterface
    │
    ▼
GetAbilitySystemComponent()
    │
    ├── PlayerCharacter의 ASC
    ├── EnemyCharacter의 ASC
    └── BossCharacter의 ASC
```

### 인터페이스를 사용하는 이유

외부 시스템이 캐릭터의 구체적인 클래스나
ASC의 저장 위치를 자세히 알 필요가 줄어든다.

플레이어, 적, 보스 등 서로 다른 캐릭터를
공통된 방식으로 처리할 수 있다.

이를 통해 클래스 간 결합도를 낮추고
코드의 재사용성을 높일 수 있다.

<br>

## 8. GetAbilitySystemComponent 함수 재정의

IAbilitySystemInterface를 상속한 이후
GetAbilitySystemComponent 함수를 재정의하였다.

### 초기 헤더 코드

```cpp
// IAbilitySystemInterface을 통해 상속된 함수
UAbilitySystemComponent* GetAbilitySystemComponent() const override;
```

### 초기 CPP 코드

```cpp
UAbilitySystemComponent*
ARPGCharacterBase::GetAbilitySystemComponent() const
{
    return nullptr;
}
```

초기에는 실제 Ability System Component를
생성하지 않았기 때문에 nullptr을 반환하였다.

이 상태에서는 인터페이스는 구현되어 있지만
외부에서 실제 ASC에 접근할 수 없다.

### override란?

부모 클래스 또는 인터페이스의 가상 함수를
재정의한다는 의미이다.

```cpp
UAbilitySystemComponent* GetAbilitySystemComponent() const override;
```

함수의 이름, 반환 자료형, 매개변수 등이
재정의할 가상 함수의 규칙과 맞지 않으면
컴파일 단계에서 오류를 확인할 수 있다.

### const를 사용하는 이유

GetAbilitySystemComponent 함수는
캐릭터가 가지고 있는 ASC의 포인터를 반환하는 함수이다.

캐릭터의 상태를 직접 변경하는 함수가 아니므로
const 멤버 함수로 선언되어 있다.

단, 반환되는 ASC 포인터 자체가 const인 것은 아니므로
반환받은 컴포넌트의 기능을 호출하여
컴포넌트 상태를 변경하는 것은 가능하다.

<br>

## 9. Ability System Component 멤버 변수 선언

실제로 캐릭터가 ASC를 가지고 있도록
RPGCharacterBase.h에 멤버 변수를 추가하였다.

```cpp
#include "RPGAbilitySystemComponent.h"
```

```cpp
UPROPERTY()
URPGAbilitySystemComponent* AbilitySystemComponent;
```

### 코드 설명

```cpp
URPGAbilitySystemComponent*
```

프로젝트에서 생성한 Ability System Component 클래스의
객체를 가리키는 포인터 자료형이다.

```cpp
AbilitySystemComponent
```

캐릭터가 사용할 ASC 객체의 참조를 저장하는 변수이다.

```cpp
UPROPERTY()
```

해당 멤버 변수를 언리얼 엔진의 리플렉션 시스템에서
인식할 수 있도록 등록한다.

UObject를 참조하는 멤버 변수에 UPROPERTY를 사용하면
언리얼의 객체 참조 추적 및 가비지 컬렉션 관리에 활용된다.

단, UPROPERTY()를 작성했다고 해서
자동으로 블루프린트에 노출되거나
네트워크 복제가 활성화되는 것은 아니다.

### UPROPERTY가 중요한 이유

언리얼 엔진에서는 UObject의 수명을
가비지 컬렉션 시스템을 통해 관리한다.

UPROPERTY로 등록된 UObject 참조는
언리얼 엔진에서 추적할 수 있다.

이를 통해 객체의 수명과 참조를
엔진의 관리 시스템에 맞게 처리할 수 있다.

<br>

## 10. 생성자에서 Ability System Component 생성

RPGCharacterBase의 생성자에서
실제 Ability System Component를 생성하였다.

### RPGCharacterBase.cpp

```cpp
ARPGCharacterBase::ARPGCharacterBase()
{
    // 매 프레임 Tick 호출 활성화
    PrimaryActorTick.bCanEverTick = true;

    // Ability System Component 생성
    AbilitySystemComponent =
        CreateDefaultSubobject<URPGAbilitySystemComponent>(
            TEXT("AbilitySystemComponent")
        );

    // 네트워크 복제 활성화
    AbilitySystemComponent->SetIsReplicated(true);
}
```

### CreateDefaultSubobject란?

언리얼 엔진의 클래스 생성자에서
기본 서브오브젝트를 생성하기 위해 사용하는 함수이다.

주로 캐릭터가 기본적으로 가지고 있어야 하는
컴포넌트를 생성할 때 사용한다.

```cpp
CreateDefaultSubobject<컴포넌트 자료형>(TEXT("이름"));
```

예를 들어 다음과 같은 컴포넌트를 생성할 수 있다.

```cpp
// 카메라 컴포넌트
CameraComponent =
    CreateDefaultSubobject<UCameraComponent>(
        TEXT("CameraComponent")
    );

// 체력 컴포넌트
HealthComponent =
    CreateDefaultSubobject<UHealthComponent>(
        TEXT("HealthComponent")
    );

// Ability System Component
AbilitySystemComponent =
    CreateDefaultSubobject<URPGAbilitySystemComponent>(
        TEXT("AbilitySystemComponent")
    );
```

위 카메라 및 체력 컴포넌트 코드는
CreateDefaultSubobject의 사용 방법을 이해하기 위한 예시이다.

### 왜 생성자에서 생성할까?

Ability System Component는 캐릭터가
기본적으로 가지고 있어야 하는 컴포넌트이다.

생성자에서 기본 서브오브젝트로 생성하면
캐릭터 인스턴스에 해당 컴포넌트가 구성되고
블루프린트 자식 클래스에서도 상속받을 수 있다.

```text
ARPGCharacterBase
    │
    ├── Capsule Component
    ├── Character Mesh
    ├── Character Movement
    └── Ability System Component
```

Ability System Component는 화면에 직접 표시되는
공간적 컴포넌트가 아니므로
SetupAttachment를 통해 부착할 필요가 없다.

### 멤버 변수 선언과 객체 생성의 차이

다음 코드는 ASC를 가리킬 포인터 변수를 선언한 것이다.

```cpp
UPROPERTY()
URPGAbilitySystemComponent* AbilitySystemComponent;
```

다음 코드는 실제 ASC 객체를 생성하고
해당 객체의 참조를 변수에 저장한 것이다.

```cpp
AbilitySystemComponent =
    CreateDefaultSubobject<URPGAbilitySystemComponent>(
        TEXT("AbilitySystemComponent")
    );
```

포인터 변수를 선언하는 것만으로는
실제 컴포넌트가 생성되지 않는다.

<br>

## 11. SetIsReplicated를 활용한 네트워크 복제 설정

```cpp
AbilitySystemComponent->SetIsReplicated(true);
```

Ability System Component의 네트워크 복제를
활성화하기 위해 사용하였다.

### Replication이란?

멀티플레이어 게임에서 서버의 게임 상태를
클라이언트에 전달하여 동기화하는 기능이다.

예를 들어 서버에서 적 캐릭터의 체력이
100에서 80으로 감소했다고 가정한다.

```text
Server
    │
    │ Enemy Health: 100 → 80
    │
    ├─────────────────────┐
    ▼                     ▼
Client A              Client B

Enemy HP: 80          Enemy HP: 80
```

적절한 속성 복제 설정이 되어 있다면
각 클라이언트에서도 변경된 체력을 확인할 수 있다.

### 네트워크 복제가 필요한 이유

멀티플레이어 게임에서는 여러 플레이어가
동일한 게임 세계를 공유해야 한다.

서버에서 적에게 피해가 적용되었는데
클라이언트마다 서로 다른 체력을 표시하면 문제가 발생한다.

따라서 서버와 클라이언트 사이의
게임 상태 동기화가 필요하다.

### GAS와 네트워크 복제

GAS는 멀티플레이어 게임 개발을 고려하여
설계된 시스템이다.

다음과 같은 기능을 지원한다.

- Gameplay Ability 관련 네트워크 처리
- Gameplay Effect 복제
- Gameplay Tag 복제
- Attribute 복제 지원
- 클라이언트 예측(Prediction)

### 주의할 점

```cpp
SetIsReplicated(true);
```

위 코드만 작성한다고 해서
모든 변수와 게임플레이 기능이 자동으로 복제되는 것은 아니다.

실제 멀티플레이어 환경에서는 다음과 같은 설정도 필요하다.

- 소유 액터의 네트워크 복제 설정
- Attribute Set의 속성별 복제 설정
- ASC의 Replication Mode 설정
- 서버 권한 처리
- Ability Actor Info 초기화
- Gameplay Ability의 실행 정책 설정

이번 강의에서는 ASC의 네트워크 복제를
활성화하는 기본 설정까지만 진행하였다.

<br>

## 12. GetAbilitySystemComponent 반환값 수정

Ability System Component를 생성한 이후
기존에 nullptr을 반환하던 함수를 수정하였다.

### 수정 전

```cpp
UAbilitySystemComponent*
ARPGCharacterBase::GetAbilitySystemComponent() const
{
    return nullptr;
}
```

### 수정 후

```cpp
UAbilitySystemComponent*
ARPGCharacterBase::GetAbilitySystemComponent() const
{
    return AbilitySystemComponent;
}
```

이제 외부에서 GetAbilitySystemComponent를 호출하면
캐릭터가 실제로 가지고 있는 ASC에 접근할 수 있다.

### 실행 흐름

```text
외부 시스템
    │
    ▼
GetAbilitySystemComponent()
    │
    ▼
AbilitySystemComponent 반환
    │
    ▼
캐릭터의 GAS 기능 접근
```

### 반환 자료형이 서로 다른 이유

멤버 변수의 자료형은 다음과 같다.

```cpp
URPGAbilitySystemComponent* AbilitySystemComponent;
```

하지만 함수의 반환 자료형은 다음과 같다.

```cpp
UAbilitySystemComponent*
```

URPGAbilitySystemComponent는
UAbilitySystemComponent를 상속받은 자식 클래스이다.

따라서 자식 클래스 포인터를
부모 클래스 포인터로 반환할 수 있다.

```text
UAbilitySystemComponent
        ▲
        │ 상속
        │
URPGAbilitySystemComponent
```

이를 업캐스팅(Upcasting)이라고 한다.

```cpp
// 자식 클래스 포인터
URPGAbilitySystemComponent* RPGASC;

// 부모 클래스 포인터로 변환
UAbilitySystemComponent* ASC = RPGASC;
```

IAbilitySystemInterface에서 정의한 공통 반환 자료형을
유지하면서 프로젝트 전용 ASC를 사용할 수 있다.

<br>

## 13. RPGCharacterBase 최종 헤더 코드

### RPGCharacterBase.h

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

#include "AbilitySystemInterface.h"
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "GameplayTagContainer.h"
#include "RPGAbilitySystemComponent.h"
#include "RPGCharacterBase.generated.h"

UCLASS()
class RPG_API ARPGCharacterBase
    : public ACharacter,
      public IAbilitySystemInterface
{
    GENERATED_BODY()

public:
    // 캐릭터의 기본값 설정
    ARPGCharacterBase();

public:
    virtual void PossessedBy(
        AController* NewController
    ) override;

    virtual void UnPossessed() override;

protected:
    virtual void BeginPlay() override;

public:
    virtual void Tick(float DeltaTime) override;

    virtual void SetupPlayerInputComponent(
        class UInputComponent* PlayerInputComponent
    ) override;

#pragma region Widget

    // 최대 체력 반환
    UFUNCTION(BlueprintCallable)
    virtual float GetMaxHealth() const;

    // 현재 체력 반환
    UFUNCTION(BlueprintCallable)
    virtual float GetHealth() const;

#pragma endregion

#pragma region BlueprintImplementableEvent

    // 체력 변경 이벤트
    // FGameplayTagContainer 사용을 위해
    // RPG.Build.cs에 GameplayTags 모듈 추가
    UFUNCTION(BlueprintImplementableEvent)
    void OnHealthChanged(
        float DeltaValue,
        const struct FGameplayTagContainer& EventTags
    );

#pragma endregion

    // 프로젝트 전용 Ability System Component
    UPROPERTY()
    URPGAbilitySystemComponent* AbilitySystemComponent;

    // IAbilitySystemInterface에서 상속된 함수
    UAbilitySystemComponent*
    GetAbilitySystemComponent() const override;
};
```

### 헤더 파일 설명

| 헤더 파일 | 역할 |
|---|---|
| CoreMinimal.h | 언리얼 기본 자료형 및 기능 |
| GameFramework/Character.h | ACharacter 클래스 사용 |
| AbilitySystemInterface.h | IAbilitySystemInterface 사용 |
| GameplayTagContainer.h | Gameplay Tag Container 사용 |
| RPGAbilitySystemComponent.h | 프로젝트 전용 ASC 사용 |
| RPGCharacterBase.generated.h | 언리얼 리플렉션 관련 생성 코드 |

generated.h는 해당 헤더 파일의
마지막 include 위치에 작성해야 한다.

<br>

## 14. RPGCharacterBase 최종 CPP 코드

### RPGCharacterBase.cpp

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#include "RPGCharacterBase.h"
#include "RPG.h"

// Sets default values
ARPGCharacterBase::ARPGCharacterBase()
{
    // 매 프레임 Tick 호출 활성화
    PrimaryActorTick.bCanEverTick = true;

    // Ability System Component 생성
    AbilitySystemComponent =
        CreateDefaultSubobject<URPGAbilitySystemComponent>(
            TEXT("AbilitySystemComponent")
        );

    // 네트워크 복제 활성화
    AbilitySystemComponent->SetIsReplicated(true);
}

void ARPGCharacterBase::UnPossessed()
{
    Super::UnPossessed();
}

void ARPGCharacterBase::PossessedBy(
    AController* NewController
)
{
    Super::PossessedBy(NewController);
}

// Called when the game starts or when spawned
void ARPGCharacterBase::BeginPlay()
{
    Super::BeginPlay();
}

// Called every frame
void ARPGCharacterBase::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);
}

// Called to bind functionality to input
void ARPGCharacterBase::SetupPlayerInputComponent(
    UInputComponent* PlayerInputComponent
)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);
}

float ARPGCharacterBase::GetMaxHealth() const
{
    MYLOGTRACE("ARPGCharacterBase::GetMaxHealth");

    // 추후 GAS 시스템의 실제 데이터를 사용
    return 100.0f;
}

float ARPGCharacterBase::GetHealth() const
{
    MYLOGTRACE("ARPGCharacterBase::GetHealth");

    // 추후 GAS 시스템의 실제 데이터를 사용
    return 50.0f;
}

UAbilitySystemComponent*
ARPGCharacterBase::GetAbilitySystemComponent() const
{
    return AbilitySystemComponent;
}
```

<br>

## 15. PossessedBy와 UnPossessed 함수

현재 코드에는 PossessedBy와 UnPossessed 함수가
재정의되어 있다.

### PossessedBy

```cpp
void ARPGCharacterBase::PossessedBy(
    AController* NewController
)
{
    Super::PossessedBy(NewController);
}
```

Controller가 Pawn 또는 Character의 제어권을
가질 때 서버에서 호출되는 함수이다.

```text
PlayerController
        │
        │ Possess
        ▼
Character
        │
        ▼
PossessedBy() 호출
```

추후 GAS의 Ability Actor Info 초기화에
활용할 수 있는 함수이다.

### UnPossessed

```cpp
void ARPGCharacterBase::UnPossessed()
{
    Super::UnPossessed();
}
```

Controller가 Pawn의 제어권을 해제할 때
호출되는 함수이다.

추후 제어권이 해제될 때 필요한 정리 작업을
구현하는 데 활용할 수 있다.

### Super란?

부모 클래스의 함수에 접근하기 위해 사용한다.

```cpp
Super::PossessedBy(NewController);
```

부모 클래스에서 구현한 기본 동작을 유지하면서
자식 클래스에서 추가적인 기능을 구현할 수 있다.

현재 강의 코드에서는 두 함수 모두
부모 클래스의 함수만 호출하고 있다.

아직 GAS 초기화 또는 정리 로직이
추가된 상태는 아니다.

<br>

## 16. 블루프린트에서 Ability System Component 확인

![적 캐릭터 Ability System Component 확인](assets/2026-12-18/02_Ability_System_Component.webp)

C++에서 Ability System Component를 생성한 이후
BP_EnemyCharacter의 Components 패널에서
AbilitySystem 컴포넌트를 확인하였다.

### 컴포넌트 구조

```text
BP_EnemyCharacter
    │
    ├── Capsule Component
    │   ├── HP_Widget
    │   ├── ArrowBackward
    │   ├── ArrowFloat
    │   └── Character Mesh
    │
    ├── Arrow Component
    ├── AbilitySystem
    └── Character Movement
```

ARPGCharacterBase의 생성자에서
기본 서브오브젝트로 생성한 컴포넌트가
블루프린트 자식 클래스에 상속된 것을 확인할 수 있다.

### C++에서 컴포넌트를 생성하는 장점

캐릭터의 공통 기능을 C++ 부모 클래스에서 관리할 수 있다.

예를 들어 다음과 같은 상속 구조를 구성할 수 있다.

```text
ARPGCharacterBase
    │
    │ 공통 Ability System Component
    │
    ├── PlayerCharacter
    │
    ├── EnemyCharacter
    │
    └── BossCharacter
```

부모 클래스에서 ASC를 생성하면
해당 클래스를 상속받는 캐릭터마다
별도로 ASC를 추가할 필요가 줄어든다.

공통 시스템을 부모 클래스에서 관리하고
각 캐릭터의 고유한 기능을 자식 클래스에서
구현할 수 있다는 장점이 있다.

<br>

## 17. 현재 GAS 구현 상태

이번 강의에서는 GAS의 기본 관리자인
Ability System Component를 캐릭터에 추가하였다.

하지만 ASC를 생성했다고 해서
모든 GAS 기능을 사용할 준비가 끝난 것은 아니다.

### 현재까지 구현한 구조

```text
ARPGCharacterBase
    │
    ├── IAbilitySystemInterface
    │
    ├── URPGAbilitySystemComponent
    │   └── 네트워크 복제 활성화
    │
    ├── GetAbilitySystemComponent()
    │   └── 실제 ASC 반환
    │
    ├── GetHealth()
    │   └── 테스트 값 50.0f 반환
    │
    └── GetMaxHealth()
        └── 테스트 값 100.0f 반환
```

### 현재 구현 상태 정리

| 기능 | 상태 |
|---|---|
| Gameplay Abilities 플러그인 활성화 | 완료 |
| Build.cs 모듈 추가 | 완료 |
| 프로젝트 전용 ASC 클래스 생성 | 완료 |
| IAbilitySystemInterface 상속 | 완료 |
| 캐릭터 ASC 생성 | 완료 |
| ASC 복제 활성화 | 완료 |
| ASC 반환 함수 구현 | 완료 |
| 블루프린트 컴포넌트 확인 | 완료 |
| Ability Actor Info 초기화 | 미구현 |
| Attribute Set 구현 | 미구현 |
| 실제 체력 데이터 연결 | 미구현 |
| Gameplay Effect 구현 | 미구현 |
| Gameplay Ability 구현 | 미구현 |
| 체력 변경 이벤트 연결 | 미구현 |

현재까지는 GAS를 활용하기 위한
기본적인 개발 환경과 클래스 구조를 구성한 단계이다.

<br>

## 18. 추후 GAS와 HP Bar 연동 구조

이전 강의에서는 캐릭터의 HP Bar를 구현하고
현재 체력과 최대 체력을 고정된 값으로 반환하였다.

```cpp
float ARPGCharacterBase::GetHealth() const
{
    return 50.0f;
}
```

```cpp
float ARPGCharacterBase::GetMaxHealth() const
{
    return 100.0f;
}
```

따라서 현재 체력 비율은 다음과 같다.

```text
HealthPercent = 50 / 100
              = 0.5
              = 50%
```

추후 Attribute Set을 구현하면
실제 GAS의 체력 데이터를 반환하도록 변경할 수 있다.

### 추후 구현 예시

```cpp
float ARPGCharacterBase::GetHealth() const
{
    return AttributeSet->GetHealth();
}
```

```cpp
float ARPGCharacterBase::GetMaxHealth() const
{
    return AttributeSet->GetMaxHealth();
}
```

위 코드는 추후 Attribute Set과 관련 접근 함수가
구현되었다는 가정하에 작성한 예시이다.

현재 강의에서 실제로 구현된 코드는 아니다.

### 추후 피해 처리 흐름

```text
플레이어가 적을 공격
        │
        ▼
Gameplay Effect 적용
        │
        ▼
Enemy Ability System Component
        │
        ▼
Attribute Set의 Health 변경
        │
        ▼
체력 변경 콜백
        │
        ▼
OnHealthChanged 호출
        │
        ▼
ShowHealthBar
        │
        ▼
GetHealth() / GetMaxHealth()
        │
        ▼
SetProgress
        │
        ▼
HP Bar 갱신
```

GAS는 실제 게임플레이 데이터를 관리하고,
Widget은 전달받은 데이터를 화면에 표현하는 역할을 담당한다.

이를 통해 게임플레이 로직과 UI 로직을
분리하여 관리할 수 있다.

<br>

## 19. 헷갈린 점과 해결 과정

### 1) GAS 플러그인을 활성화했는데 왜 Build.cs에도 추가해야 할까?

#### 헷갈린 점

Gameplay Abilities 플러그인을 활성화했으면
바로 C++에서 관련 클래스를 사용할 수 있는 것이 아닌지 궁금했다.

#### 해결 과정

플러그인 활성화는 프로젝트에서 해당 플러그인을
사용할 수 있도록 설정하는 과정이다.

Build.cs는 C++ 모듈 간의 빌드 의존성을 설정하는 과정이다.

따라서 C++에서 GAS 관련 클래스를 사용하려면
필요한 모듈 의존성도 추가해야 한다.

```csharp
"GameplayTags",
"GameplayAbilities",
"GameplayTasks",
```

<br>

### 2) Ability System Component는 정확히 무엇인가?

#### 헷갈린 점

GAS와 Ability System Component가
같은 의미인지 이해하기 어려웠다.

#### 해결 과정

GAS는 게임플레이 능력과 효과를 관리하는
전체 프레임워크이다.

Ability System Component는 GAS 내부에서
캐릭터의 능력과 효과를 관리하는 핵심 컴포넌트이다.

```text
GAS = 전체 시스템

ASC = 전체 시스템의 핵심 관리자
```

GAS를 사용하기 위해서는 일반적으로
캐릭터 또는 관련 액터가 ASC를 가지고 있어야 한다.

<br>

### 3) 왜 내용이 없는 URPGAbilitySystemComponent를 만들까?

#### 헷갈린 점

별도의 변수와 함수가 없는 클래스를 생성하는 이유가 궁금했다.

#### 해결 과정

부모 클래스인 UAbilitySystemComponent를 상속받았기 때문에
이미 GAS의 기본 기능을 사용할 수 있다.

현재는 별도의 기능을 추가하지 않았지만
추후 프로젝트 전용 기능을 구현할 수 있다.

기존 엔진 클래스를 직접 수정하지 않고
상속을 통해 기능을 확장하기 위한 구조이다.

<br>

### 4) ASC가 있는데 왜 IAbilitySystemInterface도 필요할까?

#### 헷갈린 점

캐릭터에 Ability System Component를 생성했으면
바로 해당 변수에 접근하면 되는 것이 아닌지 궁금했다.

#### 해결 과정

Ability System Component는 실제 기능을 담당하고,
IAbilitySystemInterface는 외부에서 ASC에 접근하기 위한
공통된 규칙을 제공한다.

```text
ASC
    → 실제 능력과 효과를 관리하는 객체

Interface
    → ASC를 가져오기 위한 공통 접근 규칙
```

인터페이스를 활용하면 외부 시스템에서
캐릭터의 구체적인 클래스에 대한 의존성을 줄일 수 있다.

<br>

### 5) UPROPERTY로 선언하면 컴포넌트가 생성되는 것인가?

#### 헷갈린 점

다음 코드를 작성하면 ASC 객체도
자동으로 생성되는 것인지 헷갈렸다.

```cpp
UPROPERTY()
URPGAbilitySystemComponent* AbilitySystemComponent;
```

#### 해결 과정

위 코드는 ASC 객체를 가리킬 포인터 변수를
선언한 것이다.

실제 컴포넌트를 생성하기 위해서는
CreateDefaultSubobject를 사용해야 한다.

```cpp
AbilitySystemComponent =
    CreateDefaultSubobject<URPGAbilitySystemComponent>(
        TEXT("AbilitySystemComponent")
    );
```

변수 선언과 객체 생성은 서로 다른 과정이다.

<br>

### 6) GetAbilitySystemComponent에서 왜 nullptr을 반환했을까?

#### 헷갈린 점

인터페이스를 구현했는데 nullptr을 반환하는 이유가 궁금했다.

#### 해결 과정

초기에는 실제 ASC를 생성하지 않았기 때문에
임시로 nullptr을 반환하였다.

이후 생성자에서 ASC를 생성하고
해당 컴포넌트의 포인터를 반환하도록 수정하였다.

```cpp
// 수정 전
return nullptr;

// 수정 후
return AbilitySystemComponent;
```

이제 외부에서 실제 ASC에 접근할 수 있다.

<br>

### 7) 반환 자료형이 부모 클래스 포인터여도 괜찮을까?

#### 헷갈린 점

AbilitySystemComponent 변수는
URPGAbilitySystemComponent 포인터인데,
함수에서는 UAbilitySystemComponent 포인터를 반환한다.

#### 해결 과정

URPGAbilitySystemComponent가
UAbilitySystemComponent를 상속받았기 때문에
부모 클래스 포인터로 변환할 수 있다.

이러한 변환을 업캐스팅이라고 한다.

공통 인터페이스를 유지하면서
프로젝트 전용 클래스를 사용할 수 있는 구조이다.

<br>

### 8) SetIsReplicated(true)만 작성하면 멀티플레이가 완성될까?

#### 헷갈린 점

ASC의 네트워크 복제를 활성화하면
모든 체력과 스킬이 자동으로 동기화되는 것인지 궁금했다.

#### 해결 과정

SetIsReplicated(true)는 컴포넌트의
네트워크 복제를 활성화하는 설정이다.

실제 게임플레이 데이터를 동기화하려면
속성 복제, 서버 권한, Ability Actor Info 초기화,
능력 실행 정책 등의 추가 설정이 필요하다.

GAS는 멀티플레이어 개발을 지원하지만
모든 네트워크 로직을 자동으로 완성해 주는 것은 아니다.

<br>

### 9) ASC를 추가했는데 왜 GetHealth는 여전히 50을 반환할까?

#### 헷갈린 점

GAS 컴포넌트를 생성했으므로
체력도 자동으로 GAS에서 관리하는 것이 아닌지 궁금했다.

#### 해결 과정

Ability System Component는 능력과 효과를 관리하는 관리자이다.

실제 체력과 공격력 등의 수치는
Attribute Set을 통해 정의하고 관리할 수 있다.

현재는 Attribute Set이 구현되지 않았기 때문에
테스트용 고정값을 반환하고 있다.

추후 Attribute Set을 생성하고
GetHealth와 GetMaxHealth를 연결해야 한다.

<br>

## 20. 오늘 배운 핵심 개념 정리

| 개념 | 설명 |
|---|---|
| GAS | 게임플레이 능력, 속성, 효과 등을 관리하는 프레임워크 |
| ASC | GAS의 핵심 관리 컴포넌트 |
| GameplayTags | 상태 및 게임플레이 정보 관리 |
| GameplayAbilities | GAS 핵심 기능을 제공하는 모듈 |
| GameplayTasks | 비동기 게임플레이 작업 관리 |
| Interface | 공통 기능 및 접근 규칙 정의 |
| IAbilitySystemInterface | ASC에 접근하기 위한 공통 인터페이스 |
| UPROPERTY | 언리얼 리플렉션 및 객체 참조 추적에 활용 |
| CreateDefaultSubobject | 생성자에서 기본 서브오브젝트 생성 |
| SetIsReplicated | 컴포넌트의 네트워크 복제 설정 |
| GetAbilitySystemComponent | 실제 ASC 포인터 반환 |
| override | 부모 클래스의 가상 함수 재정의 |
| Upcasting | 자식 클래스 포인터를 부모 클래스 포인터로 변환 |
| PossessedBy | Controller가 Pawn의 제어권을 가질 때 호출 |
| UnPossessed | Controller가 Pawn의 제어권을 해제할 때 호출 |
| Super | 부모 클래스의 기능에 접근 |
| Attribute Set | 체력, 공격력 등의 실제 속성 데이터 관리 |

<br>

## 21. 추후 학습 및 구현할 내용

- [x] Gameplay Abilities 플러그인 활성화
- [x] GAS 관련 Build.cs 모듈 추가
- [x] RPGAbilitySystemComponent 클래스 생성
- [x] IAbilitySystemInterface 상속
- [x] Ability System Component 생성
- [x] ASC 네트워크 복제 활성화
- [x] GetAbilitySystemComponent 구현
- [x] 블루프린트에서 ASC 확인
- [ ] InitAbilityActorInfo 학습 및 구현
- [ ] Owner Actor와 Avatar Actor 개념 학습
- [ ] ASC Replication Mode 학습
- [ ] RPGAttributeSet 클래스 생성
- [ ] Health 및 MaxHealth 속성 구현
- [ ] 실제 체력 데이터를 GetHealth와 연결
- [ ] Gameplay Effect를 활용한 피해 및 회복 구현
- [ ] Attribute 변경 이벤트 등록
- [ ] OnHealthChanged 이벤트와 GAS 연결
- [ ] 실제 체력 변화에 따른 HP Bar 갱신
- [ ] Gameplay Ability 생성 및 실행
- [ ] Gameplay Tag를 활용한 상태 관리
- [ ] Gameplay Cue를 활용한 전투 연출
- [ ] 멀티플레이어 환경에서 GAS 테스트

<br>

## 22. 오늘 학습 정리 및 느낀 점

오늘은 언리얼 엔진에서 Gameplay Ability System을
사용하기 위한 기본 환경을 설정하였다.

Gameplay Abilities 플러그인을 활성화하고
GameplayTags, GameplayAbilities, GameplayTasks 모듈을
Build.cs에 추가하는 방법을 학습하였다.

또한 UAbilitySystemComponent를 상속받아
프로젝트 전용 RPGAbilitySystemComponent 클래스를 생성하였다.

현재는 클래스 내부에 별도의 기능을 구현하지 않았지만,
상속을 통해 GAS의 기본 기능을 사용하면서
추후 프로젝트에 필요한 기능을 확장할 수 있도록 구성하였다.

ARPGCharacterBase에 IAbilitySystemInterface를 상속하고
GetAbilitySystemComponent를 재정의하면서
인터페이스를 활용한 공통 접근 방식도 이해하였다.

생성자에서 CreateDefaultSubobject를 사용하여
실제 ASC를 생성하고,
SetIsReplicated를 통해 네트워크 복제를 활성화하였다.

이 과정에서 포인터 변수 선언과 실제 객체 생성의 차이,
부모 클래스와 자식 클래스의 관계,
업캐스팅의 개념을 함께 학습할 수 있었다.

GAS는 단순히 캐릭터의 스킬을 구현하기 위한 기능이 아니라
체력, 공격력, 피해, 회복, 상태, 효과, 네트워크 처리 등을
체계적으로 관리하기 위한 시스템이라는 점을 이해하였다.

현재는 GAS의 핵심 컴포넌트를 생성한 단계이며
실제 Attribute Set과 Gameplay Ability는
아직 구현되지 않은 상태이다.

추후 Attribute Set을 생성하여 실제 체력 데이터를 관리하고,
이전 강의에서 구현한 HP Bar와 연결할 예정이다.

이번 학습을 통해 게임 클라이언트 프로그래밍에서는
기능 자체를 구현하는 것뿐만 아니라
공통된 시스템을 설계하고 확장성과 재사용성을
고려하는 것이 중요하다는 것을 배웠다.
