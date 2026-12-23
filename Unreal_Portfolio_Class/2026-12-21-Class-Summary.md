# TIL — Unreal Engine GAS : AttributeSet 생성 및 캐릭터 능력치 연동

<br>

## 1. 오늘 배운 내용

- GAS 관련 모듈 의존성 설정
- IAbilitySystemInterface 인터페이스 검증
- AbilitySystemComponent 유효성 검사
- UAttributeSet을 상속한 능력치 클래스 생성
- FGameplayAttributeData 자료형의 역할
- ATTRIBUTE_ACCESSORS 매크로 사용
- 생성자 초기화 리스트를 활용한 능력치 초기화
- CharacterBase와 AttributeSet 연결
- BlueprintCallable을 활용한 능력치 접근 함수 구현
- ASC 복제와 Attribute 복제의 차이

<br>

## 2. GAS(Gameplay Ability System)란?

GAS는 언리얼 엔진에서 캐릭터의 능력치, 스킬,
버프, 디버프, 상태 효과 등을 체계적으로 관리하기 위한 시스템이다.

### GAS의 주요 구성 요소

| 구성 요소 | 역할 |
| --- | --- |
| AbilitySystemComponent | 어빌리티, 능력치, 효과 등을 관리하는 핵심 컴포넌트 |
| AttributeSet | 체력, 마나, 공격력 등의 능력치를 정의하고 저장 |
| GameplayAbility | 공격, 스킬, 달리기 등의 행동 정의 |
| GameplayEffect | 피해, 회복, 버프 등의 효과 적용 |
| GameplayTag | 캐릭터의 상태 및 게임플레이 조건 관리 |
| IAbilitySystemInterface | ASC에 접근하기 위한 공통 인터페이스 |

<br>

## 3. 오늘 수업 핵심 구조

```mermaid
flowchart TD
    A["ARPGCharacterBase<br/>캐릭터 기본 클래스"]

    I["IAbilitySystemInterface<br/>ASC 접근 인터페이스"]

    B["URPGAbilitySystemComponent<br/>GAS 관리 시스템"]

    C["URPGAttributeSet<br/>캐릭터 능력치 집합"]

    A -->|인터페이스 구현| I
    I -->|GetAbilitySystemComponent| B

    A -->|CreateDefaultSubobject| B
    A -->|CreateDefaultSubobject| C

    B -.->|능력치 관리| C

    B --> D[GameplayAbility]
    B --> E[GameplayEffect]
    B --> F[GameplayTag]

    C --> G["Health<br/>현재 체력"]
    C --> H["MaxHealth<br/>최대 체력"]

    G --> G1[BaseValue]
    G --> G2[CurrentValue]

    H --> H1[BaseValue]
    H --> H2[CurrentValue]

    classDef character fill:#263238,stroke:#607d8b,color:#fff
    classDef interface fill:#6a1b9a,stroke:#ab47bc,color:#fff
    classDef component fill:#1565c0,stroke:#42a5f5,color:#fff
    classDef attribute fill:#2e7d32,stroke:#66bb6a,color:#fff
    classDef value fill:#37474f,stroke:#78909c,color:#fff

    class A character
    class I interface
    class B,D,E,F component
    class C,G,H attribute
    class G1,G2,H1,H2 value
```

ARPGCharacterBase는 AbilitySystemComponent와 AttributeSet을
생성하고 소유한다.

IAbilitySystemInterface를 구현하여 외부에서도
AbilitySystemComponent에 접근할 수 있도록 구성한다.

- ASC는 GAS의 전반적인 기능을 관리한다.
- AttributeSet은 캐릭터의 실제 능력치를 정의하고 저장한다.
- Health와 MaxHealth는 각각 독립적인 Attribute이다.

GameplayAbility와 GameplayEffect 등은 GAS의 전체 구조를
이해하기 위해 표시한 것이며, 이번 수업에서 실제로 구현한 것은 아니다.

<br>

## 4. GAS 모듈 의존성 추가

GAS 관련 클래스와 기능을 사용하기 위해
RPG.Build.cs 파일에 필요한 모듈을 추가하였다.

### RPG.Build.cs

```csharp
PublicDependencyModuleNames.AddRange(new string[]
{
    "Core",
    "CoreUObject",
    "Engine",
    "InputCore",
    "EnhancedInput",

    // GameplayTag 및 GameplayTagContainer 사용
    "GameplayTags",

    // Gameplay Ability System의 핵심 기능
    "GameplayAbilities",

    // GameplayTask 및 AbilityTask 관련 기능
    "GameplayTasks",
});
```

### 추가한 모듈의 역할

| 모듈 | 역할 |
| --- | --- |
| GameplayTags | 게임플레이 태그 및 태그 컨테이너 관리 |
| GameplayAbilities | ASC, AttributeSet, GameplayAbility, GameplayEffect 사용 |
| GameplayTasks | 어빌리티 관련 작업 및 비동기 처리 지원 |

FGameplayTagContainer를 사용하는 과정에서 오류가 발생하여
GameplayTags 모듈을 추가하였다.

언리얼 엔진에서는 헤더 파일을 include하는 것뿐만 아니라
Build.cs에 필요한 모듈 의존성을 설정해야 한다.

<br>

## 5. IAbilitySystemInterface 인터페이스 검증

캐릭터가 IAbilitySystemInterface를 정상적으로 구현하고 있는지,
AbilitySystemComponent에 접근할 수 있는지 확인하였다.

### RPGCharacterBase.cpp — BeginPlay()

```cpp
void ARPGCharacterBase::BeginPlay()
{
    Super::BeginPlay();

    // 현재 캐릭터를 AActor 포인터로 참조한다.
    AActor* testActor = this;

    // 해당 액터가 IAbilitySystemInterface를 구현했는지 확인한다.
    IAbilitySystemInterface* AbilitySystemInterface =
        Cast<IAbilitySystemInterface>(testActor);

    // 인터페이스 캐스팅에 실패한 경우
    if (AbilitySystemInterface == nullptr)
    {
        MYSCREENLOG_ERROR(
            "[GAS] ARPGCharacterBase::AbilitySystemInterface is NULL"
        );

        return;
    }

    // 인터페이스 캐스팅 성공
    MYSCREENLOG(
        "[GAS] ARPGCharacterBase::AbilitySystemInterface Succed"
    );

    // 인터페이스를 통해 ASC에 접근한다.
    UAbilitySystemComponent* ASC =
        AbilitySystemInterface->GetAbilitySystemComponent();

    // ASC가 유효한 객체인지 확인한다.
    if (!IsValid(ASC))
    {
        MYSCREENLOG_ERROR("[GAS] ASC Null");

        return;
    }

    // ASC 접근 성공
    MYSCREENLOG("[GAS] ASC Sucess");
}
```

### 5-1. IAbilitySystemInterface란?

AbilitySystemComponent에 접근하기 위한 공통 인터페이스이다.

캐릭터마다 ASC를 저장하는 위치나 방식이 다르더라도
인터페이스를 구현하면 동일한 방식으로 ASC에 접근할 수 있다.

```cpp
IAbilitySystemInterface* AbilitySystemInterface =
    Cast<IAbilitySystemInterface>(testActor);
```

해당 액터가 IAbilitySystemInterface를 구현하고 있는지 확인한다.

구현하고 있다면 인터페이스 포인터를 반환하고,
구현하고 있지 않다면 nullptr을 반환한다.

```cpp
UAbilitySystemComponent* ASC =
    AbilitySystemInterface->GetAbilitySystemComponent();
```

인터페이스에서 제공하는 함수를 통해 ASC에 접근한다.

### 5-2. IsValid()란?

```cpp
if (!IsValid(ASC))
{
    return;
}
```

언리얼 엔진에서 UObject가 유효한 객체인지 확인하는 함수이다.

단순히 nullptr인지 확인하는 것뿐만 아니라
객체가 유효하지 않은 생명주기 상태인지도 확인한다.

| 검사 방식 | 역할 |
| --- | --- |
| Pointer == nullptr | 포인터가 객체를 가리키고 있는지 확인 |
| IsValid(Pointer) | UObject가 nullptr이 아니며 유효한 상태인지 확인 |

<br>

## 6. GAS 인터페이스 및 ASC 디버깅 결과

![GAS 인터페이스 및 ASC 접근 성공](assets/2026-12-21/01_GAS_ASC_Debug.webp)

언리얼 에디터에서 PIE(Play In Editor)를 실행한 결과,
화면 왼쪽 상단에 다음과 같은 디버깅 메시지가 출력되었다.

```text
UpdatePlayTime
[GAS] ASC Sucess
[GAS] ARPGCharacterBase::AbilitySystemInterface Succed
```

### 디버깅 결과 분석

| 디버깅 메시지 | 의미 |
| --- | --- |
| AbilitySystemInterface Succed | 인터페이스 캐스팅 성공 |
| ASC Sucess | ASC 접근 및 유효성 검사 성공 |
| UpdatePlayTime | 기존 플레이 시간 관련 로그 |

이번 테스트를 통해 다음 내용을 확인하였다.

- IAbilitySystemInterface 캐스팅 성공
- GetAbilitySystemComponent() 호출 성공
- AbilitySystemComponent 유효성 검사 성공

단, 해당 로그는 인터페이스와 ASC에 정상적으로 접근했다는 의미이다.

InitAbilityActorInfo(), GameplayEffect 적용,
Attribute 복제까지 검증한 것은 아니다.

### 디버깅 플로우 차트

```mermaid
flowchart TD
    A([BeginPlay 호출]) --> B[Super BeginPlay 호출]
    B --> C[현재 캐릭터를 AActor로 참조]
    C --> D[IAbilitySystemInterface 캐스팅]
    D --> E{캐스팅 성공?}

    E -->|아니오| F[인터페이스 오류 로그]
    F --> G([return])

    E -->|예| H[인터페이스 성공 로그]
    H --> I[GetAbilitySystemComponent 호출]
    I --> J{ASC가 유효한가?}

    J -->|아니오| K[ASC 오류 로그]
    K --> G

    J -->|예| L[ASC 성공 로그]
    L --> M([검증 종료])
```

<br>

## 7. AttributeSet이란?

AttributeSet은 GAS에서 캐릭터의 능력치를 정의하고
저장하기 위한 클래스이다.

캐릭터의 여러 능력치를 하나의 집합으로 관리할 수 있다.

```text
AttributeSet
├── Health
├── MaxHealth
├── Mana
├── MaxMana
├── Stamina
├── MaxStamina
├── AttackPower
└── Defense
```

| 능력치 | 설명 |
| --- | --- |
| Health | 현재 체력 |
| MaxHealth | 최대 체력 |
| Mana | 현재 마나 |
| MaxMana | 최대 마나 |
| Stamina | 현재 스태미나 |
| MaxStamina | 최대 스태미나 |
| AttackPower | 공격력 |
| Defense | 방어력 |

이번 수업에서는 Health와 MaxHealth를 구현하였다.

### 일반적인 능력치 관리 방식

```cpp
float Health = 100.0f;
float MaxHealth = 100.0f;
```

### GAS 기반 능력치 관리 방식

```cpp
FGameplayAttributeData Health;
FGameplayAttributeData MaxHealth;
```

GAS에서 제공하는 자료형을 사용하면 GameplayEffect와 연동하여
피해, 회복, 버프, 디버프 등의 능력치 변경을 관리할 수 있다.

<br>

## 8. URPGAttributeSet 클래스 생성

UAttributeSet을 상속하는 URPGAttributeSet 클래스를 생성하였다.

### RPGAttributeSet.h

```cpp
#pragma once

#include "CoreMinimal.h"
#include "AttributeSet.h"
#include "AbilitySystemComponent.h"
#include "RPGAttributeSet.generated.h"

// 능력치 접근 함수를 한 번에 생성하는 매크로
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

UCLASS()
class RPG_API URPGAttributeSet : public UAttributeSet
{
    GENERATED_BODY()

public:

    // 생성자
    URPGAttributeSet();

    // 현재 체력
    UPROPERTY(BlueprintReadOnly, Category = "Health")
    FGameplayAttributeData Health;

    // Health 관련 접근 함수 생성
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, Health)

    // 최대 체력
    UPROPERTY(BlueprintReadOnly, Category = "Health")
    FGameplayAttributeData MaxHealth;

    // MaxHealth 관련 접근 함수 생성
    ATTRIBUTE_ACCESSORS(URPGAttributeSet, MaxHealth)
};
```

### 주요 헤더 파일

| 헤더 파일 | 역할 |
| --- | --- |
| CoreMinimal.h | 언리얼 엔진의 기본 자료형 및 기능 |
| AttributeSet.h | UAttributeSet 및 Attribute 관련 기능 |
| AbilitySystemComponent.h | ASC 및 능력치 접근 함수 관련 기능 |
| RPGAttributeSet.generated.h | 언리얼 리플렉션 시스템에서 생성하는 헤더 |

generated.h는 해당 헤더 파일의 include문 중
가장 마지막에 위치해야 한다.

<br>

## 9. FGameplayAttributeData 자료형

FGameplayAttributeData는 GAS에서 능력치의 값을
관리하기 위해 사용하는 구조체이다.

일반적인 float 자료형과 달리 BaseValue와 CurrentValue를 관리한다.

| 변수 | 설명 |
| --- | --- |
| BaseValue | 능력치의 기본값 |
| CurrentValue | 현재 적용된 효과가 반영된 능력치 값 |

### BaseValue와 CurrentValue 구조

```mermaid
flowchart TD
    A[FGameplayAttributeData]
    A --> B["BaseValue<br/>기본값"]
    A --> C["CurrentValue<br/>현재값"]

    B --> D[기본 능력치]
    C --> E[GameplayEffect 등이 반영된 능력치]
```

### 공격력 증가 버프 예시

기본 공격력이 100인 캐릭터가
일시적으로 공격력 20 증가 버프를 받았다고 가정한다.

| 상태 | BaseValue | CurrentValue |
| --- | --- | --- |
| 버프 적용 전 | 100 | 100 |
| 버프 적용 중 | 100 | 120 |
| 버프 종료 후 | 100 | 100 |

```mermaid
flowchart LR
    A["기본 공격력<br/>100"]
    B["일시적 버프<br/>+20"]
    C["현재 공격력<br/>120"]
    D[버프 종료]
    E["현재 공격력<br/>100"]

    A --> B --> C --> D --> E
```

지속형 GameplayEffect를 활용한 일시적인 버프의 예시이다.

즉시 적용되는 GameplayEffect는 BaseValue 자체를
변경할 수도 있다.

### 주의할 점

BaseValue가 MaxHealth를 의미하는 것은 아니다.

Health와 MaxHealth는 각각 독립적인 Attribute이며,
각 Attribute는 자신의 BaseValue와 CurrentValue를 가진다.

```text
URPGAttributeSet
│
├── Health
│   ├── BaseValue
│   └── CurrentValue
│
└── MaxHealth
    ├── BaseValue
    └── CurrentValue
```

<br>

## 10. ATTRIBUTE_ACCESSORS 매크로

능력치에 접근하기 위한 함수들을 한 번에 생성하기 위해
ATTRIBUTE_ACCESSORS 매크로를 사용하였다.

```cpp
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)
```

매크로는 C++ 전처리 과정에서 정의된 코드로 치환된다.

능력치마다 동일한 형태의 접근 함수를
반복적으로 작성하는 것을 방지할 수 있다.

### 매크로별 역할

| 매크로 | 생성되는 함수 | 역할 |
| --- | --- | --- |
| GAMEPLAYATTRIBUTE_PROPERTY_GETTER | GetHealthAttribute() | Health 속성 정보 반환 |
| GAMEPLAYATTRIBUTE_VALUE_GETTER | GetHealth() | 현재 능력치 값 반환 |
| GAMEPLAYATTRIBUTE_VALUE_SETTER | SetHealth() | ASC를 통해 능력치 기본값 설정 |
| GAMEPLAYATTRIBUTE_VALUE_INITTER | InitHealth() | 기본값과 현재값 초기화 |

### Health에 매크로 적용

```cpp
ATTRIBUTE_ACCESSORS(URPGAttributeSet, Health)
```

위 매크로를 사용하면 다음과 같은 함수들이 생성된다.

```cpp
// Health의 속성 정보 반환
GetHealthAttribute();

// Health의 현재값 반환
GetHealth();

// ASC를 통해 Health의 기본값 설정
SetHealth(100.0f);

// Health의 기본값과 현재값 초기화
InitHealth(100.0f);
```

### MaxHealth에 매크로 적용

```cpp
ATTRIBUTE_ACCESSORS(URPGAttributeSet, MaxHealth)
```

```cpp
GetMaxHealthAttribute();

GetMaxHealth();

SetMaxHealth(100.0f);

InitMaxHealth(100.0f);
```

### 매크로를 사용하는 이유

능력치가 많아질수록 각각의 Getter, Setter,
초기화 함수 등을 반복해서 작성해야 한다.

매크로를 활용하면 반복적인 코드 작성을 줄이고
일관된 형태로 능력치에 접근할 수 있다.

<br>

## 11. AttributeSet 생성자 및 초기화 리스트

### RPGAttributeSet.cpp

```cpp
#include "RPGAttributeSet.h"

URPGAttributeSet::URPGAttributeSet()
    : Health(1.0f)
    , MaxHealth(1.0f)
{
}
```

생성자 초기화 리스트를 활용하여
Health와 MaxHealth의 초기값을 설정하였다.

### 생성자 초기화 리스트란?

생성자의 본문이 실행되기 전에
멤버 변수를 초기화하는 C++ 문법이다.

```cpp
ClassName::ClassName()
    : VariableA(10)
    , VariableB(20)
{
}
```

이번 수업에서는 현재 체력과 최대 체력을
각각 1.0f로 초기화하였다.

```text
Health
├── BaseValue    = 1.0
└── CurrentValue = 1.0

MaxHealth
├── BaseValue    = 1.0
└── CurrentValue = 1.0
```

FGameplayAttributeData의 초기값 생성자를 사용하면
BaseValue와 CurrentValue가 해당 값으로 초기화된다.

<br>

## 12. CharacterBase와 AttributeSet 연결

캐릭터가 AttributeSet에 접근할 수 있도록
ARPGCharacterBase의 생성자에서 객체를 생성하였다.

### RPGCharacterBase.cpp — 생성자

```cpp
#include "RPGAttributeSet.h"
#include "RPGAbilitySystemComponent.h"

ARPGCharacterBase::ARPGCharacterBase()
{
    // 매 프레임 Tick 함수 호출 활성화
    PrimaryActorTick.bCanEverTick = true;

    // GAS의 핵심 컴포넌트 생성
    AbilitySystemComponent =
        CreateDefaultSubobject<URPGAbilitySystemComponent>(
            TEXT("AbilitySystemComponent")
        );

    // AbilitySystemComponent의 네트워크 복제 활성화
    AbilitySystemComponent->SetIsReplicated(true);

    // 캐릭터의 능력치를 관리하는 AttributeSet 생성
    AttributeSet =
        CreateDefaultSubobject<URPGAttributeSet>(
            TEXT("URPGAttributeSet")
        );
}
```

### 12-1. CreateDefaultSubobject()

액터 또는 UObject의 생성자에서
기본 서브오브젝트를 생성하기 위해 사용하는 함수이다.

```cpp
AttributeSet =
    CreateDefaultSubobject<URPGAttributeSet>(
        TEXT("URPGAttributeSet")
    );
```

| 코드 | 역할 |
| --- | --- |
| URPGAttributeSet | 생성할 객체의 클래스 |
| TEXT("URPGAttributeSet") | 생성할 서브오브젝트의 이름 |
| AttributeSet | 생성된 객체를 참조하는 포인터 |

AttributeSet은 ActorComponent가 아닌 UObject 기반 클래스이지만,
캐릭터의 기본 서브오브젝트로 생성할 수 있다.

### 12-2. SetIsReplicated()

```cpp
AbilitySystemComponent->SetIsReplicated(true);
```

AbilitySystemComponent의 네트워크 복제를 활성화한다.

멀티플레이 환경에서 GAS 관련 정보를
서버와 클라이언트 사이에 동기화하기 위한 설정이다.

```mermaid
flowchart LR
    A["Server<br/>AbilitySystemComponent"]
    B["Client<br/>AbilitySystemComponent"]

    A -->|Replication| B
```

단, ASC의 복제를 활성화한다고 해서
모든 Attribute 값이 자동으로 복제되는 것은 아니다.

Health와 MaxHealth의 네트워크 복제를 위해서는
별도의 Attribute 복제 설정이 필요하다.

<br>

## 13. CharacterBase 헤더 파일 구성

### RPGCharacterBase.h — GAS 관련 코드

```cpp
#pragma region IAbilitySystemComponent

// GAS의 핵심 컴포넌트
UPROPERTY()
URPGAbilitySystemComponent* AbilitySystemComponent;

// IAbilitySystemInterface에서 상속받은 함수
UAbilitySystemComponent* GetAbilitySystemComponent() const override;

// 캐릭터의 능력치 집합
UPROPERTY()
URPGAttributeSet* AttributeSet;

// 현재 체력 반환 함수
UFUNCTION(BlueprintCallable, Category = "Health")
virtual float GetHealth() const;

// 최대 체력 반환 함수
UFUNCTION(BlueprintCallable, Category = "Health")
virtual float GetMaxHealth() const;

#pragma endregion
```

### 13-1. UPROPERTY()

언리얼 엔진의 리플렉션 시스템에
멤버 변수를 등록하는 매크로이다.

UObject 포인터를 UPROPERTY로 관리하면
가비지 컬렉션 시스템에서 해당 참조를 추적할 수 있다.

```cpp
UPROPERTY()
URPGAttributeSet* AttributeSet;
```

### 13-2. UFUNCTION(BlueprintCallable)

C++ 함수를 블루프린트에서 호출할 수 있도록 한다.

```cpp
UFUNCTION(BlueprintCallable, Category = "Health")
virtual float GetHealth() const;
```

추후 체력 UI를 구현할 때 블루프린트에서도
캐릭터의 체력을 조회할 수 있다.

### 13-3. virtual

자식 클래스에서 해당 함수를 재정의할 수 있도록 한다.

```cpp
virtual float GetHealth() const;
```

### 13-4. const

해당 함수가 일반적인 멤버 변수의 상태를
변경하지 않는다는 의미이다.

```cpp
float GetHealth() const;
```

GetHealth()는 능력치를 조회하는 함수이므로
const를 사용하는 것이 적절하다.

### 13-5. override

부모 클래스 또는 인터페이스에서 선언된
가상 함수를 재정의한다는 것을 명시한다.

```cpp
UAbilitySystemComponent*
GetAbilitySystemComponent() const override;
```

### 13-6. pragma region

```cpp
#pragma region IAbilitySystemComponent

// 관련 코드

#pragma endregion
```

IDE에서 관련 코드를 하나의 영역으로 묶어
접거나 펼칠 수 있도록 하는 코드 정리 기능이다.

게임플레이 동작 자체에는 영향을 주지 않는다.

<br>

## 14. 캐릭터 능력치 접근 함수 구현

캐릭터 외부에서도 AttributeSet에 저장된
현재 체력과 최대 체력을 조회할 수 있도록 함수를 구현하였다.

### GetHealth()

```cpp
float ARPGCharacterBase::GetHealth() const
{
    // AttributeSet이 존재하지 않는 경우
    if (!AttributeSet)
    {
        return 1.0f;
    }

    // AttributeSet의 현재 체력을 반환한다.
    return AttributeSet->GetHealth();
}
```

### GetMaxHealth() — 기존 수업 코드

```cpp
float ARPGCharacterBase::GetMaxHealth() const
{
    if (!AttributeSet)
    {
        return 1.0f;
    }

    // 문제점 : 최대 체력이 아닌 현재 체력을 반환한다.
    return AttributeSet->GetHealth();
}
```

### GetMaxHealth() — 수정 코드

```cpp
float ARPGCharacterBase::GetMaxHealth() const
{
    // AttributeSet이 존재하지 않는 경우
    if (!AttributeSet)
    {
        return 1.0f;
    }

    // AttributeSet의 최대 체력을 반환한다.
    return AttributeSet->GetMaxHealth();
}
```

### 캐릭터 능력치 접근 구조

```mermaid
flowchart TD
    A["외부 클래스 또는 Blueprint"]
    A --> B[ARPGCharacterBase]

    B --> C["GetHealth()"]
    B --> D["GetMaxHealth()"]

    C --> E["AttributeSet->GetHealth()"]
    D --> F["AttributeSet->GetMaxHealth()"]

    E --> G["Health.CurrentValue"]
    F --> H["MaxHealth.CurrentValue"]

    G --> I[현재 체력 반환]
    H --> J[최대 체력 반환]

    classDef character fill:#263238,stroke:#607d8b,color:#fff
    classDef function fill:#1565c0,stroke:#42a5f5,color:#fff
    classDef health fill:#2e7d32,stroke:#66bb6a,color:#fff
    classDef maxhealth fill:#6a1b9a,stroke:#ab47bc,color:#fff

    class A,B character
    class C,D,E,F function
    class G,I health
    class H,J maxhealth
```

외부 클래스는 캐릭터 내부의 AttributeSet에 직접 접근하지 않고
캐릭터에서 제공하는 함수를 통해 능력치를 조회할 수 있다.

이러한 구조는 객체지향 프로그래밍의 캡슐화 개념과 관련이 있다.

<br>

## 15. 전체 실행 흐름

```mermaid
flowchart TD
    A([캐릭터 객체 생성])
    A --> B[ARPGCharacterBase 생성자 호출]
    B --> C[AbilitySystemComponent 생성]
    C --> D[ASC 네트워크 복제 활성화]
    D --> E[AttributeSet 생성]
    E --> F[Health 및 MaxHealth 초기화]
    F --> G[BeginPlay 실행]

    G --> H[IAbilitySystemInterface 캐스팅]
    H --> I{인터페이스 유효?}

    I -->|아니오| J[오류 로그 및 반환]
    I -->|예| K[GetAbilitySystemComponent 호출]

    K --> L{ASC 유효?}
    L -->|아니오| J
    L -->|예| M[ASC 성공 로그]

    M -.->|이후 능력치 조회 시| N[GetHealth 또는 GetMaxHealth]
    N --> O{AttributeSet 존재?}

    O -->|아니오| P[기본값 1.0 반환]
    O -->|예| Q[해당 능력치 반환]
```

### 실행 순서 정리

```text
캐릭터 객체 생성
    ↓
ARPGCharacterBase 생성자 호출
    ↓
AbilitySystemComponent 생성
    ↓
ASC 복제 활성화
    ↓
AttributeSet 생성
    ↓
Health와 MaxHealth 초기화
    ↓
BeginPlay 호출
    ↓
인터페이스 캐스팅 검사
    ↓
ASC 유효성 검사
    ↓
디버깅 성공 로그 출력
```

이후 외부 클래스나 블루프린트에서 필요할 때
GetHealth() 또는 GetMaxHealth()를 호출하여 능력치를 조회한다.

<br>

## 16. 디버깅 및 오류 해결 과정

### 16-1. GameplayTags 모듈 의존성 문제

**문제**

FGameplayTagContainer를 사용하는 과정에서 오류가 발생하였다.

**해결 방법**

RPG.Build.cs에 필요한 모듈 의존성을 추가하였다.

```csharp
"GameplayTags",
"GameplayAbilities",
"GameplayTasks",
```

언리얼 엔진에서는 새로운 모듈의 기능을 사용할 때
헤더 파일과 모듈 의존성을 함께 확인해야 한다.

<br>

### 16-2. 인터페이스 캐스팅 실패 가능성

**문제**

인터페이스를 구현하지 않은 액터에 접근하면
캐스팅 결과가 nullptr일 수 있다.

```cpp
IAbilitySystemInterface* AbilitySystemInterface =
    Cast<IAbilitySystemInterface>(testActor);
```

**해결 방법**

인터페이스에 접근하기 전에 nullptr 검사를 수행하였다.

```cpp
if (AbilitySystemInterface == nullptr)
{
    MYSCREENLOG_ERROR(
        "[GAS] ARPGCharacterBase::AbilitySystemInterface is NULL"
    );

    return;
}
```

PIE 실행 결과 인터페이스 접근 성공 로그를 확인하였다.

<br>

### 16-3. ASC 유효성 검사

**문제**

인터페이스 캐스팅에 성공하더라도
ASC가 정상적으로 존재한다는 보장은 없다.

**해결 방법**

```cpp
UAbilitySystemComponent* ASC =
    AbilitySystemInterface->GetAbilitySystemComponent();

if (!IsValid(ASC))
{
    MYSCREENLOG_ERROR("[GAS] ASC Null");

    return;
}
```

IsValid()를 통해 ASC의 유효성을 검사하였다.

PIE 실행 결과 ASC 접근 성공 로그를 확인하였다.

<br>

### 16-4. AttributeSet nullptr 검사

**문제**

AttributeSet이 존재하지 않는 상태에서
멤버 함수에 접근하면 프로그램이 비정상적으로 종료될 수 있다.

**해결 방법**

```cpp
if (!AttributeSet)
{
    return 1.0f;
}
```

AttributeSet이 존재하는지 확인한 후 능력치에 접근하도록 구성하였다.

현재 수업에서는 기본 반환값으로 1.0f를 사용하였다.

실제 프로젝트에서는 설계 정책에 따라
오류 로그를 추가하거나 다른 기본값을 반환할 수도 있다.

<br>

### 16-5. GetMaxHealth() 반환값 오류

**기존 코드**

```cpp
return AttributeSet->GetHealth();
```

**수정 코드**

```cpp
return AttributeSet->GetMaxHealth();
```

GetMaxHealth()에서 현재 체력을 반환하고 있었으므로
최대 체력을 반환하도록 수정하는 방법을 정리하였다.

현재 체력이 30이고 최대 체력이 100이라고 가정한다.

| 함수 | 기존 코드 반환값 | 수정 코드 반환값 |
| --- | --- | --- |
| GetHealth() | 30 | 30 |
| GetMaxHealth() | 30 | 100 |

기존 코드로 체력 UI 비율을 계산하면 다음과 같다.

```cpp
float HealthPercent = GetHealth() / GetMaxHealth();

// 30 / 30 = 1.0
```

실제 체력이 감소했더라도 체력 UI에는 100%로 표시될 수 있다.

수정 코드에서는 다음과 같이 계산된다.

```cpp
float HealthPercent = GetHealth() / GetMaxHealth();

// 30 / 100 = 0.3
```

### 체력 UI 비교

```text
실제 체력 : 30 / 100

기존 코드
[██████████] 100%

수정 코드
[███░░░░░░░] 30%
```

실제 UI를 구현할 때는 최대 체력이 0인지 확인하여
0으로 나누는 문제도 방지해야 한다.

```cpp
const float MaxHealth = GetMaxHealth();

const float HealthPercent =
    MaxHealth > 0.0f
        ? FMath::Clamp(GetHealth() / MaxHealth, 0.0f, 1.0f)
        : 0.0f;
```

위 UI 계산 코드는 이해를 돕기 위한 추가 예시이며,
이번 수업에서 실제로 구현하거나 테스트한 코드는 아니다.

### 디버깅 정리

| 문제 | 원인 | 해결 방법 |
| --- | --- | --- |
| GameplayTag 관련 오류 | 모듈 의존성 설정 부족 | Build.cs에 GameplayTags 추가 |
| 인터페이스 접근 실패 가능성 | 인터페이스 미구현 | Cast 및 nullptr 검사 |
| ASC 접근 실패 가능성 | 유효하지 않은 ASC | IsValid() 검사 |
| AttributeSet 접근 오류 가능성 | nullptr 접근 | AttributeSet 존재 여부 검사 |
| 최대 체력 반환 오류 | GetHealth()를 잘못 호출 | GetMaxHealth() 호출로 수정 |

<br>

## 17. 헷갈린 점과 해결 과정

### 17-1. ASC와 AttributeSet의 역할 차이

**헷갈린 점**

AbilitySystemComponent와 AttributeSet 모두 캐릭터의 능력치를
관리하는 것처럼 보여 두 클래스의 역할을 구분하기 어려웠다.

**해결 과정**

각 클래스가 담당하는 역할을 구분하여 이해하였다.

- AbilitySystemComponent : 어빌리티, 효과, 태그, 능력치 등을 관리하는 핵심 시스템
- AttributeSet : 체력, 마나, 공격력 등의 능력치를 정의하고 저장하는 클래스

```text
AbilitySystemComponent
    └── AttributeSet 관리
          ├── Health
          ├── MaxHealth
          └── 기타 능력치
```

ASC는 능력치를 관리하는 시스템이고,
AttributeSet은 실제 능력치의 집합이라는 것을 이해하였다.

<br>

### 17-2. IAbilitySystemInterface를 사용하는 이유

**헷갈린 점**

캐릭터가 AbilitySystemComponent를 직접 가지고 있는데
왜 별도의 인터페이스를 통해 접근하는지 궁금하였다.

**해결 과정**

인터페이스를 사용하면 외부 클래스에서 캐릭터의 구체적인 클래스나
ASC의 저장 위치를 알지 못하더라도 동일한 방식으로 접근할 수 있다.

```cpp
IAbilitySystemInterface* AbilitySystemInterface =
    Cast<IAbilitySystemInterface>(testActor);

UAbilitySystemComponent* ASC =
    AbilitySystemInterface->GetAbilitySystemComponent();
```

예를 들어 플레이어의 ASC는 PlayerState에 존재하고,
몬스터의 ASC는 Character에 존재할 수도 있다.

```mermaid
flowchart TD
    A[외부 클래스]
    A --> B[IAbilitySystemInterface]

    B --> C[PlayerCharacter]
    B --> D[EnemyCharacter]

    C --> E[PlayerState]
    E --> F[Player ASC]

    D --> G[Enemy ASC]
```

외부 클래스에서는 ASC가 어디에 저장되어 있는지 알 필요 없이
인터페이스를 통해 접근할 수 있다.

이를 통해 클래스 간의 의존성을 줄일 수 있다는 것을 이해하였다.

위 구조는 인터페이스의 활용을 설명하기 위한 예시이며,
현재 수업 프로젝트에서는 CharacterBase가 ASC를 소유한다.

<br>

### 17-3. FGameplayAttributeData를 사용하는 이유

**헷갈린 점**

체력은 단순한 숫자인데 일반적인 float 자료형 대신
FGameplayAttributeData를 사용하는 이유가 궁금하였다.

**해결 과정**

FGameplayAttributeData는 GAS에서 능력치의 기본값과
현재값을 구분하여 관리하는 구조체이다.

- BaseValue : 능력치의 기본값
- CurrentValue : 현재 적용된 효과가 반영된 능력치 값

```text
버프 적용 전
BaseValue    = 100
CurrentValue = 100

버프 적용 중
BaseValue    = 100
CurrentValue = 120

버프 종료 후
BaseValue    = 100
CurrentValue = 100
```

단순히 숫자를 저장하는 것이 아니라 GameplayEffect와 연동하여
능력치를 관리하기 위한 자료형이라는 것을 이해하였다.

<br>

### 17-4. ATTRIBUTE_ACCESSORS 매크로의 역할

**헷갈린 점**

ATTRIBUTE_ACCESSORS 매크로를 선언하면
실제로 어떤 기능이 추가되는지 이해하기 어려웠다.

**해결 과정**

매크로 내부에 정의된 네 가지 매크로의 역할을 확인하였다.

```cpp
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)
```

Health에 매크로를 적용하면 다음과 같은 함수가 생성된다.

```cpp
ATTRIBUTE_ACCESSORS(URPGAttributeSet, Health)
```

| 함수 | 역할 |
| --- | --- |
| GetHealthAttribute() | Health 속성 정보 반환 |
| GetHealth() | 현재 체력 반환 |
| SetHealth() | ASC를 통해 체력 기본값 설정 |
| InitHealth() | 체력의 기본값과 현재값 초기화 |

매크로를 사용하면 능력치마다 반복적으로 접근 함수를
작성할 필요가 없다는 것을 이해하였다.

<br>

### 17-5. AttributeSet과 CharacterBase에 GetHealth()가 존재하는 이유

**헷갈린 점**

ATTRIBUTE_ACCESSORS를 통해 이미 GetHealth()가 생성되었는데,
CharacterBase에서도 동일한 이름의 함수를 만드는 이유가 궁금하였다.

**해결 과정**

두 함수는 서로 다른 클래스에 존재하며 역할도 다르다.

```cpp
float ARPGCharacterBase::GetHealth() const
{
    if (!AttributeSet)
    {
        return 1.0f;
    }

    return AttributeSet->GetHealth();
}
```

실제 호출 구조는 다음과 같다.

```text
외부 클래스 또는 블루프린트
            ↓
ARPGCharacterBase::GetHealth()
            ↓
URPGAttributeSet::GetHealth()
            ↓
Health의 CurrentValue 반환
```

CharacterBase의 GetHealth()는 외부에 제공하는 접근 함수이고,
AttributeSet의 GetHealth()는 실제 능력치 값을 반환하는 함수이다.

외부 클래스에서 AttributeSet의 내부 구조를 직접 알 필요가 없도록
캡슐화하는 방식이라는 것을 이해하였다.

<br>

### 17-6. Health와 MaxHealth는 자동으로 연동되는가?

**헷갈린 점**

MaxHealth를 정의하면 Health가 자동으로
최대 체력을 넘지 않도록 제한되는지 궁금하였다.

**해결 과정**

Health와 MaxHealth는 각각 독립적으로 정의된 Attribute이다.

```cpp
FGameplayAttributeData Health;
FGameplayAttributeData MaxHealth;
```

MaxHealth가 감소한다고 해서 Health가 자동으로
최대 체력 이하로 제한되는 것은 아니다.

```text
Health    = 100
MaxHealth = 80
```

위와 같은 상태가 발생할 수도 있다.

이를 방지하려면 추후 능력치 변경 과정에서
Clamp 등의 제한 로직을 구현해야 한다.

대표적으로 다음과 같은 함수를 활용할 수 있다.

```cpp
PreAttributeChange()

PostGameplayEffectExecute()
```

이번 수업에서는 능력치 정의까지만 진행하였으며,
능력치 제한 로직은 추가 학습이 필요한 부분이다.

<br>

### 17-7. Health와 MaxHealth의 반환값 오류

**헷갈린 점**

현재 체력과 최대 체력을 반환하는 함수의 구조가 비슷하여
반환값을 잘못 작성할 수 있다는 것을 확인하였다.

기존 코드에서는 GetMaxHealth()가 현재 체력을 반환하고 있었다.

```cpp
float ARPGCharacterBase::GetMaxHealth() const
{
    if (!AttributeSet)
    {
        return 1.0f;
    }

    return AttributeSet->GetHealth();
}
```

**해결 과정**

최대 체력을 반환하도록 수정하는 방법을 정리하였다.

```cpp
float ARPGCharacterBase::GetMaxHealth() const
{
    if (!AttributeSet)
    {
        return 1.0f;
    }

    return AttributeSet->GetMaxHealth();
}
```

예를 들어 현재 체력이 30이고 최대 체력이 100이라면,

```text
기존 코드 : 30 / 30  = 1.0 (100%)
수정 코드 : 30 / 100 = 0.3 (30%)
```

추후 체력 UI를 구현할 때 잘못된 반환값으로 인해
체력 비율이 정상적으로 표시되지 않을 수 있다.

코드 검토를 통해 발견한 오류이며 실제 UI 테스트는 진행하지 않았다.

<br>

### 17-8. ASC의 네트워크 복제와 Attribute 복제의 차이

**헷갈린 점**

ASC의 네트워크 복제를 활성화하면
AttributeSet에 존재하는 모든 능력치도 자동으로 복제되는지 궁금하였다.

```cpp
AbilitySystemComponent->SetIsReplicated(true);
```

**해결 과정**

위 코드는 AbilitySystemComponent의 네트워크 복제를
활성화하는 설정이다.

Health와 MaxHealth 같은 Attribute를 서버와 클라이언트 사이에서
동기화하려면 별도의 복제 설정이 필요하다.

대표적으로 다음과 같은 기능을 사용한다.

- ReplicatedUsing
- OnRep 함수
- GetLifetimeReplicatedProps()
- DOREPLIFETIME_CONDITION_NOTIFY()
- GAMEPLAYATTRIBUTE_REPNOTIFY()

```mermaid
flowchart TD
    A[GAS 네트워크 복제]

    A --> B[ASC 복제 설정]
    A --> C[Attribute 복제 설정]

    B --> D["SetIsReplicated(true)"]

    C --> E[ReplicatedUsing]
    C --> F[OnRep 함수]
    C --> G[GetLifetimeReplicatedProps]
    C --> H[GAMEPLAYATTRIBUTE_REPNOTIFY]
```

ASC의 복제 설정과 Attribute의 복제 설정은
구분해서 관리해야 한다는 것을 이해하였다.

이번 수업에서는 ASC 복제 활성화까지만 진행하였다.

<br>

### 17-9. 헤더 파일과 Build.cs 모듈 의존성의 차이

**헷갈린 점**

FGameplayTagContainer를 사용하는 과정에서 오류가 발생하였다.

헤더 파일을 추가하는 것만으로는 해결되지 않을 수 있다는 점이
일반적인 C++ 프로젝트와 달라 헷갈렸다.

**해결 과정**

RPG.Build.cs에 필요한 GAS 관련 모듈을 추가하였다.

```csharp
"GameplayTags",
"GameplayAbilities",
"GameplayTasks",
```

| 구분 | 역할 |
| --- | --- |
| include | 필요한 클래스와 함수 등의 선언을 가져온다. |
| Build.cs | 언리얼 빌드 시스템에 모듈 간의 의존성을 설정한다. |

언리얼 엔진에서 새로운 기능을 사용할 때는
헤더 파일뿐만 아니라 Build.cs의 모듈 의존성도
함께 확인해야 한다는 것을 이해하였다.

<br>

### 17-10. ASC 접근 성공과 GAS 초기화 완료는 같은 의미인가?

**헷갈린 점**

PIE 실행 결과 ASC Success 로그가 출력되었기 때문에
GAS의 모든 초기화가 완료된 것인지 궁금하였다.

**해결 과정**

이번 테스트에서는 다음 두 가지를 확인하였다.

```cpp
Cast<IAbilitySystemInterface>(testActor);

IsValid(ASC);
```

인터페이스와 ASC가 정상적으로 존재한다는 것을 확인한 것이다.

GAS에서 OwnerActor와 AvatarActor를 설정하려면
InitAbilityActorInfo()를 통한 초기화 과정도 필요하다.

```cpp
AbilitySystemComponent->InitAbilityActorInfo(
    OwnerActor,
    AvatarActor
);
```

| 구분 | 역할 |
| --- | --- |
| OwnerActor | ASC를 논리적으로 소유하는 액터 |
| AvatarActor | 실제 게임 월드에서 어빌리티를 수행하는 액터 |

ASC 객체 생성 및 접근 확인과
AbilityActorInfo 초기화는 서로 다른 과정이라는 것을 이해하였다.

제공된 수업 코드에서는 InitAbilityActorInfo() 호출 여부를
확인할 수 없으므로 초기화가 완료되었다고 단정하지 않았다.

<br>

## 18. 오늘 구현한 내용 체크리스트

- [x] GAS 관련 모듈 의존성 추가
- [x] IAbilitySystemInterface 캐스팅 검사
- [x] AbilitySystemComponent 유효성 검사
- [x] PIE 디버깅 로그 확인
- [x] URPGAttributeSet 클래스 생성
- [x] Health 및 MaxHealth 선언
- [x] ATTRIBUTE_ACCESSORS 매크로 적용
- [x] 생성자 초기화 리스트 작성
- [x] CharacterBase에서 AttributeSet 생성
- [x] BlueprintCallable 능력치 접근 함수 구현
- [ ] GetMaxHealth() 반환값 수정 및 실행 검증

<br>

## 19. 추가 학습 내용

- [ ] InitAbilityActorInfo() 초기화 과정 확인
- [ ] GameplayEffect를 활용한 피해 및 회복 처리
- [ ] Attribute 값 변경 및 Clamp 처리
- [ ] Attribute 네트워크 복제
- [ ] Attribute 변경 델리게이트 학습
- [ ] 체력 UI와 AttributeSet 연동

<br>

## 20. 오늘 배운 내용 정리

이번 수업에서는 GAS의 핵심 구성 요소인
AbilitySystemComponent와 AttributeSet을 연결하였다.

IAbilitySystemInterface를 통해 ASC에 접근할 수 있는지
확인하였으며, PIE 실행을 통해 정상적인 접근을 검증하였다.

또한 UAttributeSet을 상속하는 URPGAttributeSet 클래스를
생성하여 현재 체력과 최대 체력을 정의하였다.

FGameplayAttributeData를 활용하여 능력치의 기본값과
현재값을 관리하는 구조를 학습하였다.

ATTRIBUTE_ACCESSORS 매크로를 사용하면
반복적인 능력치 접근 함수 작성을 줄일 수 있다.

CharacterBase에서는 AttributeSet을 생성하고
GetHealth()와 GetMaxHealth()를 제공하여
외부 클래스 및 블루프린트에서 능력치에 접근할 수 있도록 하였다.

### 핵심 개념 정리

| 개념 | 핵심 내용 |
| --- | --- |
| ASC | GAS의 전반적인 기능을 관리하는 시스템 |
| AttributeSet | 캐릭터의 능력치를 정의하고 저장하는 클래스 |
| IAbilitySystemInterface | ASC에 접근하기 위한 공통 인터페이스 |
| FGameplayAttributeData | 능력치의 기본값과 현재값을 관리하는 구조체 |
| ATTRIBUTE_ACCESSORS | 능력치 접근 함수를 생성하는 매크로 |
| CreateDefaultSubobject | 생성자에서 기본 서브오브젝트를 생성하는 함수 |
| SetIsReplicated | 컴포넌트의 네트워크 복제를 활성화하는 함수 |
| BlueprintCallable | C++ 함수를 블루프린트에서 호출할 수 있도록 설정 |
| IsValid | UObject의 유효성을 확인하는 함수 |
| 캡슐화 | 외부에서 내부 구조를 직접 알지 않고 기능을 사용할 수 있도록 구성 |

### 최종 구조

```mermaid
flowchart TD
    A[ARPGCharacterBase]

    A --> B[IAbilitySystemInterface]
    A --> C[AbilitySystemComponent]
    A --> D[AttributeSet]

    B -->|ASC 접근| C

    C -.->|능력치 관리| D

    C --> E[GameplayAbility]
    C --> F[GameplayEffect]
    C --> G[GameplayTag]

    D --> H[Health]
    D --> I[MaxHealth]

    H --> J["GetHealth()"]
    I --> K["GetMaxHealth()"]

    J -.-> L[Health UI]
    K -.-> L
```

Health UI는 추후 구현할 기능이며,
이번 수업에서 작성한 능력치 접근 구조를 활용할 수 있다.

이번 학습을 통해 GAS에서 캐릭터의 능력치를 관리하는
기본적인 클래스 구조와 각 구성 요소의 관계를 이해하였다.

앞으로 GameplayEffect를 활용한 피해 및 회복 처리,
능력치 변경 델리게이트, 체력 UI, 네트워크 복제 등을 구현할 때
오늘 작성한 AttributeSet 구조를 기반으로 기능을 확장할 수 있다.

<br>

---

※ GAS 구조 다이어그램은 현재 구현된 기능과
향후 확장할 수 있는 GAS 구성 요소를 함께 표현하였다.
