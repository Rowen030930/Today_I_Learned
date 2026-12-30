# TIL — Unreal Engine GAS GameplayEffect를 활용한 체력 감소 구현

<br>

## 1. 오늘 배운 내용

이전 수업에서는 GAS(Gameplay Ability System)를 구성하고 AttributeSet을 통해 캐릭터의 체력과 최대 체력을 관리하는 방법을 학습했다.

오늘은 GameplayEffect를 생성하고 C++에서 해당 GameplayEffect를 적용하여 캐릭터의 체력을 감소시키는 실습을 진행했다.

### 학습 목표

- GameplayEffect의 역할 이해하기
- GAS에서 사용하는 접두사 정리
- GameplayEffect 블루프린트 생성하기
- Modifier를 활용한 Attribute 변경
- FGameplayEffectContextHandle 생성하기
- FGameplayEffectSpecHandle 생성하기
- ApplyGameplayEffectSpecToSelf()를 활용한 효과 적용
- BaseValue와 CurrentValue의 차이 이해하기
- 로그를 통한 체력 변화 확인하기

<br>

## 2. GAS에서 사용하는 접두사

GAS를 사용할 때 클래스와 에셋의 역할을 쉽게 구분하기 위해 일정한 접두사와 약어를 사용한다.

| 접두사 | 클래스 | 역할 |
|---|---|---|
| GA | UGameplayAbility | 캐릭터의 능력 및 행동 구현 |
| ASC | UAbilitySystemComponent | 능력과 효과 및 Attribute 관리 |
| GE | UGameplayEffect | 캐릭터의 능력치 및 상태 변경 |
| AS | UAttributeSet | 체력, 마나 등의 능력치 관리 |
| GC | GameplayCue | 사운드, 파티클 등의 시각 및 청각 효과 |
| GT | GameplayTag | 상태 및 기능을 구분하는 태그 |

프로젝트에 따라 접두사 규칙은 달라질 수 있다.

### 에셋 이름 예시

```text
GA_Attack
GA_Sprint
GA_Reload

GE_Damage
GE_Heal
GE_Test_Damage
GE_StaminaRecovery

GC_Hit
GC_Explosion
```

접두사를 사용하는 이유는 프로젝트의 규모가 커졌을 때 에셋의 이름만 보고도 어떤 역할을 담당하는지 빠르게 파악하기 위해서이다.

<br>

## 3. 오늘 수업 핵심 구조

```mermaid
flowchart TD

    A["ARPGCharacterBase"]
    B["AbilitySystemComponent"]
    C["GE_Test_Damage"]
    D["GameplayEffectContext 생성"]
    E["GameplayEffectSpec 생성"]
    F["GameplayEffect 적용"]
    G["URPGAttributeSet"]
    H["Health 기본값 변경"]
    I["100 → 70"]
    J["체력 변경 로그 확인"]

    A --> B
    B --> D
    D --> E
    C --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

### 전체적인 실행 순서

1. 캐릭터에서 `TestHealthValueEffect()` 함수를 호출한다.
2. AbilitySystemComponent와 AttributeSet의 유효성을 검사한다.
3. 적용할 GameplayEffect가 설정되어 있는지 확인한다.
4. GameplayEffectContext를 생성한다.
5. GameplayEffectSpec을 생성한다.
6. GameplayEffect를 자기 자신에게 적용한다.
7. AttributeSet의 Health 값이 변경된다.
8. 로그를 통해 변경된 값을 확인한다.

<br>

## 4. GameplayEffect란?

GameplayEffect는 GAS에서 캐릭터의 Attribute를 변경하거나 일정 시간 동안 특정 효과를 부여하기 위해 사용하는 시스템이다.

게임을 개발하다 보면 다음과 같은 기능이 필요하다.

- 적에게 공격받았을 때 체력 감소
- 포션을 사용했을 때 체력 회복
- 달리기를 사용할 때 스태미나 감소
- 일정 시간 동안 이동속도 증가
- 독에 걸렸을 때 지속적인 체력 감소
- 일정 시간 동안 공격력 증가

이러한 기능을 GameplayEffect를 통해 관리할 수 있다.

### 일반적인 체력 감소 방식

```cpp
Health -= 30.0f;
```

### GameplayEffect를 활용한 방식

```cpp
AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(
    *specHandle.Data.Get()
);
```

GameplayEffect에 체력 감소량과 적용 방식을 설정해 두고 필요할 때 해당 효과를 적용하는 구조이다.

### GameplayEffect 사용의 장점

- 능력치 변경 로직을 체계적으로 관리할 수 있다.
- 블루프린트에서 수치를 변경할 수 있다.
- C++ 코드를 수정하지 않고 밸런스를 조절할 수 있다.
- 버프와 디버프를 관리할 수 있다.
- 효과의 지속 시간과 중첩을 관리할 수 있다.
- GAS의 네트워크 복제 및 예측 기능과 연동할 수 있다.
- GameplayTag를 활용하여 적용 조건을 설정할 수 있다.

<br>

## 5. GameplayAbility와 GameplayEffect의 차이

| 구분 | GameplayAbility (GA) | GameplayEffect (GE) |
|---|---|---|
| 주요 역할 | 행동 및 능력 실행 | 능력치 및 상태 변경 |
| 공격 | 공격 실행 및 판정 | 체력 감소 |
| 회복 | 포션 사용 | 체력 증가 |
| 달리기 | 달리기 실행 및 종료 | 스태미나 감소 |
| 버프 | 버프 스킬 사용 | 공격력 증가 |
| 재장전 | 재장전 동작 실행 | 필요에 따라 탄약 수치 변경 |

예를 들어 캐릭터가 공격하는 상황이라면 다음과 같이 구성할 수 있다.

```mermaid
flowchart TD

    A["공격 입력"]
    B["GA_Attack 실행"]
    C["공격 애니메이션 및 충돌 판정"]
    D{"적에게 명중했는가?"}
    E["GE_Damage 적용"]
    F["적의 Health 감소"]
    G["공격 종료"]

    A --> B
    B --> C
    C --> D

    D -->|YES| E
    D -->|NO| G

    E --> F
    F --> G
```

- GA는 어떤 행동을 실행할지 담당한다.
- GE는 해당 행동으로 발생하는 능력치 및 상태 변화를 담당한다.
- ASC는 이러한 능력과 효과를 관리하고 적용한다.
- AttributeSet은 변경되는 능력치를 보관한다.

오늘 실습에서는 별도의 GameplayAbility를 생성하지 않고 캐릭터의 테스트 함수에서 GameplayEffect를 직접 적용했다.

<br>

## 6. GameplayEffect 블루프린트 생성

### 6-1. 부모 클래스 설정

GameplayEffect를 생성하기 위해 블루프린트 클래스를 생성하고 부모 클래스를 `GameplayEffect`로 설정했다.

![GameplayEffect 부모 클래스 설정](./assets/2026-12-28/01_GameplayEffect_ParentClass.webp)

### 생성한 블루프린트

```text
GE_Test_Damage
```

### 상속 구조

```cpp
UGameplayEffect
    └── GE_Test_Damage
```

이번 실습에서는 캐릭터의 체력을 30만큼 감소시키는 테스트용 GameplayEffect를 생성했다.

<br>

### 6-2. GE_Test_Damage 설정

![GE_Test_Damage 설정](./assets/2026-12-28/02_GE_Test_Damage_Settings.webp)

블루프린트의 클래스 디폴트(Class Defaults)에서 다음과 같이 설정했다.

| 설정 항목 | 설정값 |
|---|---|
| Parent Class | GameplayEffect |
| Duration Policy | Instant |
| Modifiers | 1개 |
| Attribute | RPGAttributeSet.Health |
| Modifier Op | Add (Base) |
| Magnitude Calculation Type | Scalable Float |
| Scalable Float Magnitude | -30.0 |

위 설정을 통해 GameplayEffect를 적용하면 Health 기본값에 -30이 더해진다.

```text
기존 Health = 100

적용할 수치 = -30

변경된 Health 기본값 = 70
```

<br>

## 7. Duration Policy란?

Duration Policy는 GameplayEffect가 얼마나 오래 유지될 것인지를 결정하는 설정이다.

| 종류 | 의미 | 사용 예시 |
|---|---|---|
| Instant | 즉시 실행 | 공격 데미지, 즉시 회복 |
| Has Duration | 일정 시간 유지 | 이동속도 증가, 공격력 증가 |
| Infinite | 제거할 때까지 유지 | 장비 효과, 패시브 효과 |

### 7-1. Instant

GameplayEffect를 적용하는 순간 효과가 실행된다.

```text
Health = 100

GE_Damage 적용

Health = 70
```

일반적인 즉시 데미지와 회복 효과에 사용할 수 있다.

이번 실습에서 사용한 방식이다.

<br>

### 7-2. Has Duration

설정한 시간 동안 효과가 유지된다.

```text
기본 이동속도 = 500

이동속도 증가 효과 적용

이동속도 = 700

5초 후 효과 종료

이동속도 = 500
```

일정 시간 동안 유지되는 버프와 디버프에 사용할 수 있다.

<br>

### 7-3. Infinite

효과를 직접 제거하기 전까지 유지된다.

```text
기본 공격력 = 50

무기 장착 효과 적용

공격력 = 80

무기 해제 및 효과 제거

공격력 = 50
```

장비 착용 효과나 패시브 효과에 사용할 수 있다.

<br>

## 8. Modifier란?

Modifier는 GameplayEffect가 어떤 Attribute를 어떤 방식으로 변경할 것인지 설정하는 항목이다.

이번 실습에서는 Health를 30만큼 감소시키도록 설정했다.

### Attribute

```text
RPGAttributeSet.Health
```

변경할 대상 능력치를 지정한다.

### Modifier Op

```text
Add (Base)
```

기본값에 지정한 수치를 더하는 연산이다.

### Magnitude

```text
-30.0
```

실제로 적용할 수치를 의미한다.

### 계산 과정

```cpp
Health = 100.0f;

Health = Health + (-30.0f);

Health = 70.0f;
```

음수를 더하는 방식으로 체력을 감소시킨다.

반대로 체력을 회복시키고 싶다면 양수를 설정할 수 있다.

```cpp
Health = Health + 30.0f;
```

<br>

## 9. Scalable Float란?

Scalable Float는 기본 수치와 선택적으로 연결한 Curve Table을 이용하여 레벨에 따른 수치를 설정할 수 있는 자료형이다.

이번 실습에서는 다음과 같이 설정했다.

```text
Scalable Float Magnitude = -30.0
```

별도의 Curve Table을 설정하지 않았기 때문에 고정된 -30의 값을 사용한다.

추후 레벨에 따라 데미지가 달라지는 시스템을 구현할 때 활용할 수 있다.

### 예시

| 레벨 | 데미지 |
|---|---:|
| Level 1 | 30 |
| Level 2 | 40 |
| Level 3 | 50 |
| Level 4 | 60 |
| Level 5 | 70 |

이와 같은 레벨별 변화는 Curve Table 등의 추가 설정이 필요하다.

<br>

## 10. C++에서 GameplayEffect 연결하기

캐릭터 클래스에서 GameplayEffect 블루프린트를 지정할 수 있도록 변수를 선언한다.

### RPGCharacterBase.h

아래는 실습 코드와 에디터 설정을 바탕으로 정리한 헤더 선언 예시이다.

```cpp
// GameplayEffect 전방 선언
class UGameplayEffect;
```

```cpp
// 테스트용 데미지 GameplayEffect
UPROPERTY(EditDefaultsOnly, Category = "GAS|Test")
TSubclassOf<UGameplayEffect> TestDamageEffect;
```

```cpp
// GameplayEffect를 통한 체력 감소 테스트
void TestHealthValueEffect();
```

### TSubclassOf란?

```cpp
TSubclassOf<UGameplayEffect>
```

`UGameplayEffect` 또는 이를 상속받은 클래스만 지정할 수 있도록 제한하는 언리얼의 클래스 참조 자료형이다.

이번에 생성한 `GE_Test_Damage` 역시 `UGameplayEffect`를 상속받았기 때문에 해당 변수에 지정할 수 있다.

<br>

### 블루프린트에서 GameplayEffect 지정

![캐릭터 GameplayEffect 연결](./assets/2026-12-28/03_TestDamageEffect_Assignment.webp)

캐릭터 블루프린트의 디테일 패널에서 다음 항목을 설정했다.

```text
GAS
 └── Test
      └── Test Damage Effect
           └── GE_Test_Damage
```

C++에서 사용할 GameplayEffect 클래스를 에디터에서 직접 지정할 수 있다.

이후 데미지 수치를 변경하고 싶다면 `GE_Test_Damage`의 Modifier 설정을 변경하면 된다.

<br>

## 11. 오늘 작성한 전체 코드

### RPGCharacterBase.cpp

```cpp
void ARPGCharacterBase::TestHealthValueEffect()
{
    // AbilitySystemComponent 유효성 검사
    if (!IsValid(AbilitySystemComponent))
    {
        return;
    }

    // AttributeSet 유효성 검사
    if (!IsValid(AttributeSet))
    {
        return;
    }

    // 테스트용 GameplayEffect 클래스 설정 여부 확인
    if (!TestDamageEffect)
    {
        return;
    }

    // 효과 적용 전 체력 저장
    const float oldHealth = GetHealth();

    // 1. FGameplayEffectContextHandle 생성
    FGameplayEffectContextHandle effectContext =
        AbilitySystemComponent->MakeEffectContext();

    // 2. FGameplayEffectSpecHandle 생성
    FGameplayEffectSpecHandle specHandle =
        AbilitySystemComponent->MakeOutgoingSpec(
            TestDamageEffect,
            1.0f,
            effectContext
        );

    // 생성한 Spec의 유효성 검사
    if (!specHandle.IsValid())
    {
        MYLOG_ERROR("specHandle is not valid");
        return;
    }

    // 3. GameplayEffectSpec을 자기 자신에게 적용
    AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(
        *specHandle.Data.Get()
    );

    // GameplayEffect 적용 이후 체력 확인
    MYLOG(
        "Gameplay effect completed %f, %f",
        AttributeSet->Health.GetBaseValue(),
        AttributeSet->GetHealth()
    );
}
```

<br>

## 12. 코드 상세 분석

### 12-1. AbilitySystemComponent 유효성 검사

```cpp
if (!IsValid(AbilitySystemComponent))
{
    return;
}
```

GameplayEffect를 생성하고 적용하기 위해서는 AbilitySystemComponent가 필요하다.

ASC가 생성되지 않았거나 유효하지 않은 상태에서 접근하면 크래시가 발생할 수 있다.

따라서 함수 실행 전에 유효성을 검사한다.

<br>

### 12-2. AttributeSet 유효성 검사

```cpp
if (!IsValid(AttributeSet))
{
    return;
}
```

GameplayEffect 적용 이후 체력값에 접근하기 위해 AttributeSet의 유효성을 검사한다.

AttributeSet이 유효하지 않다면 함수를 종료한다.

<br>

### 12-3. GameplayEffect 설정 여부 확인

```cpp
if (!TestDamageEffect)
{
    return;
}
```

캐릭터 블루프린트에서 `GE_Test_Damage`를 지정했는지 확인한다.

해당 클래스가 설정되지 않았다면 GameplayEffectSpec을 생성할 수 없으므로 함수를 종료한다.

<br>

### 12-4. 기존 체력 저장

```cpp
const float oldHealth = GetHealth();
```

GameplayEffect 적용 전의 체력값을 저장한다.

```text
oldHealth = 100
```

효과 적용 전후의 체력을 비교하거나 변경량을 계산할 때 사용할 수 있다.

```cpp
const float deltaHealth = GetHealth() - oldHealth;
```

```text
70 - 100 = -30
```

현재 작성한 코드에서는 `oldHealth`를 저장한 후 실제로 사용하지 않고 있다.

추후 체력 변화량을 로그로 출력하거나 체력 변경 이벤트를 처리할 때 활용할 수 있다.

<br>

## 13. FGameplayEffectContextHandle 생성

```cpp
FGameplayEffectContextHandle effectContext =
    AbilitySystemComponent->MakeEffectContext();
```

### GameplayEffectContext란?

GameplayEffect가 어떤 상황에서 발생했는지에 대한 정보를 담을 수 있는 구조이다.

대표적으로 다음과 같은 정보를 관리할 수 있다.

- 효과를 발생시킨 대상(Instigator)
- 실제 효과를 발생시킨 액터(Effect Causer)
- 효과의 원본 객체(Source Object)
- 충돌 정보(Hit Result)
- 효과 발생 위치

### 예시

플레이어가 총을 발사하여 적에게 데미지를 입혔다고 가정한다.

| 정보 | 값 |
|---|---|
| Instigator | 플레이어 |
| Effect Causer | 총기 또는 투사체 |
| Source Object | 무기 관련 객체 |
| Hit Result | 적의 피격 위치 및 충돌 정보 |

필요한 정보는 효과를 생성하는 과정에서 추가로 설정할 수 있다.

```cpp
effectContext.AddSourceObject(this);
```

이번 실습에서는 ASC의 `MakeEffectContext()`를 통해 기본적인 효과 발생 정보를 생성했다.

<br>

## 14. FGameplayEffectSpecHandle 생성

```cpp
FGameplayEffectSpecHandle specHandle =
    AbilitySystemComponent->MakeOutgoingSpec(
        TestDamageEffect,
        1.0f,
        effectContext
    );
```

### GameplayEffectSpec이란?

GameplayEffect의 정의를 바탕으로 실제 적용에 필요한 정보를 구성한 실행용 데이터이다.

예를 들어 `GE_Test_Damage` 블루프린트에는 데미지 설정이 저장되어 있다.

```text
GE_Test_Damage

Health -30
Duration Policy = Instant
```

해당 GameplayEffect를 적용하기 위해 레벨과 발생 상황 등의 정보를 포함한 Spec을 생성한다.

### 매개변수 분석

| 매개변수 | 의미 |
|---|---|
| TestDamageEffect | 적용할 GameplayEffect 클래스 |
| 1.0f | GameplayEffect 레벨 |
| effectContext | 효과 발생 상황에 대한 정보 |

### 첫 번째 매개변수

```cpp
TestDamageEffect
```

캐릭터 블루프린트에서 설정한 `GE_Test_Damage` 클래스이다.

### 두 번째 매개변수

```cpp
1.0f
```

GameplayEffect의 레벨을 의미한다.

현재는 Level 1로 효과를 생성한다.

### 세 번째 매개변수

```cpp
effectContext
```

앞에서 생성한 GameplayEffectContext를 전달한다.

<br>

## 15. GameplayEffectContext와 GameplayEffectSpec의 차이

| 구분 | GameplayEffectContext | GameplayEffectSpec |
|---|---|---|
| 역할 | 효과 발생 상황 관리 | 실제 적용할 효과 데이터 관리 |
| 주요 정보 | 공격자, 원인 액터, 충돌 정보 | GE 정의, 레벨, Modifier 관련 데이터 |
| 생성 함수 | MakeEffectContext() | MakeOutgoingSpec() |
| 자료형 | FGameplayEffectContextHandle | FGameplayEffectSpecHandle |

쉽게 정리하면 다음과 같다.

### GameplayEffect

```text
어떤 효과를 적용할 것인가?

체력을 30 감소시키는 효과
```

### GameplayEffectContext

```text
누가 어떤 상황에서 효과를 발생시켰는가?

플레이어가 총을 발사하여 적에게 명중시켰다.
```

### GameplayEffectSpec

```text
이번에 적용할 구체적인 효과 정보는 무엇인가?

GE_Damage
Level 1
데미지 관련 데이터
효과 발생 정보
```

<br>

## 16. GameplayEffectSpec 유효성 검사

```cpp
if (!specHandle.IsValid())
{
    MYLOG_ERROR("specHandle is not valid");
    return;
}
```

`MakeOutgoingSpec()`을 통해 생성한 GameplayEffectSpec이 유효한지 확인한다.

유효하지 않은 상태에서 내부 데이터에 접근하면 잘못된 포인터 접근이 발생할 수 있다.

따라서 실제 적용 전에 유효성 검사를 진행한다.

<br>

## 17. GameplayEffect 적용

```cpp
AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(
    *specHandle.Data.Get()
);
```

생성한 GameplayEffectSpec을 자기 자신의 AbilitySystemComponent에 적용한다.

이번 실습에서는 자기 자신의 체력을 감소시키는 테스트를 진행했다.

### 적용 과정

```text
현재 Health 기본값 = 100

GE_Test_Damage 적용

Modifier = Add (Base)

Magnitude = -30

변경된 Health 기본값 = 70
```

<br>

### 17-1. specHandle.Data.Get() 분석

```cpp
*specHandle.Data.Get()
```

처음 보면 포인터와 역참조 연산자가 함께 사용되어 이해하기 어려운 부분이다.

각각 분리해서 살펴보았다.

#### specHandle

```cpp
FGameplayEffectSpecHandle specHandle;
```

GameplayEffectSpec 데이터를 관리하는 핸들이다.

#### specHandle.Data

```cpp
specHandle.Data
```

실제 GameplayEffectSpec 데이터를 관리하는 공유 포인터이다.

```cpp
TSharedPtr<FGameplayEffectSpec>
```

#### specHandle.Data.Get()

```cpp
specHandle.Data.Get()
```

공유 포인터가 관리하는 객체의 원시 포인터를 가져온다.

```cpp
FGameplayEffectSpec*
```

#### *specHandle.Data.Get()

```cpp
*specHandle.Data.Get()
```

역참조 연산자 `*`를 사용하여 포인터가 가리키는 실제 GameplayEffectSpec 객체에 접근한다.

### 코드를 분리해서 작성하면

```cpp
FGameplayEffectSpec* spec = specHandle.Data.Get();

AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(*spec);
```

`ApplyGameplayEffectSpecToSelf()`는 GameplayEffectSpec을 참조 형태로 전달받기 때문에 역참조하여 전달한다.

<br>

## 18. 자기 자신과 다른 대상에게 효과 적용하기

### 자기 자신에게 적용

```cpp
AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(
    *specHandle.Data.Get()
);
```

사용 예시

- 체력 회복
- 스태미나 감소
- 자기 버프
- 테스트용 데미지

### 다른 대상에게 적용

```cpp
AbilitySystemComponent->ApplyGameplayEffectSpecToTarget(
    *specHandle.Data.Get(),
    TargetAbilitySystemComponent
);
```

사용 예시

- 적에게 데미지 적용
- 다른 플레이어에게 회복 효과 적용
- 적에게 이동속도 감소 효과 적용
- 아군에게 버프 적용

| 함수 | 적용 대상 |
|---|---|
| ApplyGameplayEffectSpecToSelf() | 자기 자신 |
| ApplyGameplayEffectSpecToTarget() | 다른 ASC를 가진 대상 |

<br>

## 19. BaseValue와 CurrentValue

오늘 실습에서 확인한 중요한 개념 중 하나는 Attribute에 기본값과 현재값이 따로 존재한다는 것이다.

```cpp
AttributeSet->Health.GetBaseValue();

AttributeSet->GetHealth();
```

### BaseValue

```cpp
AttributeSet->Health.GetBaseValue();
```

Attribute의 기본값을 의미한다.

일반적인 Instant GameplayEffect를 통해 기본값을 변경할 수 있다.

### CurrentValue

```cpp
AttributeSet->Health.GetCurrentValue();
```

현재 적용 중인 Modifier 등의 영향을 반영한 최종값을 의미한다.

이전에 작성한 `ATTRIBUTE_ACCESSORS` 매크로를 통해 생성된 Getter도 현재값을 반환한다.

```cpp
AttributeSet->GetHealth();
```

<br>

### BaseValue와 CurrentValue 비교

| 구분 | BaseValue | CurrentValue |
|---|---|---|
| 의미 | 기본 능력치 | 현재 계산된 능력치 |
| 조회 함수 | GetBaseValue() | GetCurrentValue() |
| 지속형 버프 반영 | 일반적으로 미반영 | 반영 |
| 주로 사용하는 곳 | 기본값 확인 | 실제 게임 로직 및 UI |

### 이동속도 버프 예시

| 상황 | BaseValue | CurrentValue |
|---|---:|---:|
| 기본 상태 | 500 | 500 |
| 이동속도 +200 버프 | 500 | 700 |
| 버프 종료 | 500 | 500 |

### 즉시 데미지 예시

다른 지속형 Modifier나 별도의 변경 로직이 없다고 가정한다.

| 상황 | BaseValue | CurrentValue |
|---|---:|---:|
| 데미지 적용 전 | 100 | 100 |
| 데미지 30 적용 후 | 70 | 70 |
| 체력 20 회복 후 | 90 | 90 |

<br>

## 20. 실행 결과 및 로그 분석

### 실제 확인한 로그

```text
LogTemp: Warning: Value Set Complete 100.000000, 100.000000

LogTemp: Warning: Value Set Complete 70.000000, 100.000000

PIE: 서버가 로그인했습니다.
```

### 로그 비교

| 구분 | 첫 번째 값 | 두 번째 값 |
|---|---:|---:|
| 변경 전 | 100 | 100 |
| 변경 후 | 70 | 100 |
| 변화량 | -30 | 0 |

첫 번째 값이 100에서 70으로 변경된 것을 확인했다.

다만 두 번째 값은 여전히 100을 유지하고 있었다.

### 추가 확인이 필요한 부분

현재 작성한 함수의 로그는 다음과 같다.

```cpp
MYLOG(
    "Gameplay effect completed %f, %f",
    AttributeSet->Health.GetBaseValue(),
    AttributeSet->GetHealth()
);
```

실제 출력된 로그의 문자열은 다음과 같다.

```text
Value Set Complete
```

두 로그의 메시지가 다르기 때문에 제공된 실행 결과가 `TestHealthValueEffect()`에서 출력된 것인지는 추가 확인이 필요하다.

또한 두 번째 값이 CurrentValue인지 MaxHealth인지도 해당 로그를 출력한 코드를 확인해야 한다.

만약 두 번째 값이 MaxHealth라면 다음과 같은 정상적인 결과일 수 있다.

```text
Health = 70

MaxHealth = 100
```

반면 두 번째 값이 CurrentValue라면 다른 활성 효과나 값 변경 방식, AttributeSet 초기화 과정 등을 추가로 확인해야 한다.

<br>

## 21. 디버깅을 위한 로그 개선

각각의 값이 무엇을 의미하는지 명확하게 확인하기 위해 로그에 변수명을 추가하는 것이 좋다.

```cpp
MYLOG(
    "BaseHealth: %.2f | CurrentHealth: %.2f | MaxHealth: %.2f",
    AttributeSet->Health.GetBaseValue(),
    AttributeSet->Health.GetCurrentValue(),
    AttributeSet->GetMaxHealth()
);
```

### 효과 적용 전후 로그 개선 코드

```cpp
void ARPGCharacterBase::TestHealthValueEffect()
{
    if (!IsValid(AbilitySystemComponent))
    {
        MYLOG_ERROR("AbilitySystemComponent is not valid");
        return;
    }

    if (!IsValid(AttributeSet))
    {
        MYLOG_ERROR("AttributeSet is not valid");
        return;
    }

    if (!TestDamageEffect)
    {
        MYLOG_ERROR("TestDamageEffect is not assigned");
        return;
    }

    // 효과 적용 전 현재 체력 저장
    const float OldHealth = AttributeSet->GetHealth();

    // 적용 전 로그
    MYLOG(
        "[Before GE] Base: %.2f | Current: %.2f | Max: %.2f",
        AttributeSet->Health.GetBaseValue(),
        AttributeSet->GetHealth(),
        AttributeSet->GetMaxHealth()
    );

    // GameplayEffectContext 생성
    FGameplayEffectContextHandle EffectContext =
        AbilitySystemComponent->MakeEffectContext();

    // GameplayEffectSpec 생성
    FGameplayEffectSpecHandle SpecHandle =
        AbilitySystemComponent->MakeOutgoingSpec(
            TestDamageEffect,
            1.0f,
            EffectContext
        );

    // GameplayEffectSpec 유효성 검사
    if (!SpecHandle.IsValid())
    {
        MYLOG_ERROR("SpecHandle is not valid");
        return;
    }

    // 자기 자신에게 GameplayEffect 적용
    AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(
        *SpecHandle.Data.Get()
    );

    // 적용 후 체력과 변화량 계산
    const float NewHealth = AttributeSet->GetHealth();

    const float DeltaHealth = NewHealth - OldHealth;

    // 적용 후 로그
    MYLOG(
        "[After GE] Base: %.2f | Current: %.2f | Max: %.2f",
        AttributeSet->Health.GetBaseValue(),
        AttributeSet->GetHealth(),
        AttributeSet->GetMaxHealth()
    );

    // 체력 변화량 출력
    MYLOG(
        "Health Changed: %.2f -> %.2f | Delta: %.2f",
        OldHealth,
        NewHealth,
        DeltaHealth
    );
}
```

### 예상 출력 결과

다른 활성 Modifier가 없으며 정상적으로 데미지가 적용되었다고 가정한 결과이다.

```text
[Before GE] Base: 100.00 | Current: 100.00 | Max: 100.00

[After GE] Base: 70.00 | Current: 70.00 | Max: 100.00

Health Changed: 100.00 -> 70.00 | Delta: -30.00
```

<br>

## 22. 헷갈린 점과 해결 과정

### Q1. 체력을 직접 감소시키면 되는데 왜 GameplayEffect를 사용할까?

처음에는 다음과 같이 체력값을 직접 감소시키는 것이 훨씬 간단하다고 생각했다.

```cpp
Health -= 30;
```

하지만 게임의 규모가 커지면 다양한 능력치 변경 상황이 발생한다.

- 일반 공격
- 치명타 공격
- 방어력에 따른 데미지 감소
- 지속 데미지
- 체력 회복
- 무적 상태
- 버프 및 디버프

GameplayEffect를 활용하면 이러한 효과를 일정한 구조로 관리할 수 있다.

또한 효과의 수치와 설정을 블루프린트로 분리하여 관리할 수 있다는 장점이 있다.

<br>

### Q2. GameplayEffect를 만들었는데 왜 Context와 Spec을 추가로 생성할까?

처음에는 GameplayEffect 블루프린트를 생성했다면 바로 적용하면 된다고 생각했다.

하지만 GameplayEffect는 여러 상황에서 재사용할 수 있는 효과의 정의이다.

실제 게임에서는 동일한 공격 효과라도 공격자, 공격 레벨, 충돌 위치 등의 정보가 달라질 수 있다.

이러한 정보를 관리하기 위해 Context와 Spec을 사용한다.

| 구성 요소 | 역할 |
|---|---|
| GameplayEffect | 효과의 기본 설정 |
| GameplayEffectContext | 효과가 발생한 상황 |
| GameplayEffectSpec | 실제 적용할 효과 데이터 |
| AbilitySystemComponent | 효과 생성 및 적용 관리 |

<br>

### Q3. 왜 GameplayEffectSpecHandle을 사용하는가?

```cpp
FGameplayEffectSpecHandle specHandle;
```

Handle은 실제 데이터에 접근하고 관리하기 위한 구조이다.

`FGameplayEffectSpecHandle`은 내부적으로 GameplayEffectSpec을 공유 포인터로 관리한다.

따라서 실제 Spec 데이터의 유효성을 검사하고 여러 코드에서 참조할 수 있다.

```cpp
if (!specHandle.IsValid())
{
    return;
}
```

<br>

### Q4. 왜 Data.Get() 앞에 *를 사용하는가?

```cpp
*specHandle.Data.Get()
```

`Data.Get()`은 포인터를 반환한다.

하지만 GameplayEffect 적용 함수는 실제 객체를 참조로 전달받는다.

따라서 역참조 연산자 `*`를 사용하여 포인터가 가리키는 객체를 전달해야 한다.

기존 C++에서 학습한 포인터와 참조 개념이 언리얼 엔진 코드에서도 사용되는 것을 확인할 수 있었다.

<br>

### Q5. 왜 체력 감소량을 -30으로 설정하는가?

Modifier Op를 `Add (Base)`로 설정했기 때문이다.

```cpp
100 + (-30) = 70;
```

양수를 설정하면 증가하고 음수를 설정하면 감소한다.

같은 연산 방식으로 데미지와 회복을 모두 구현할 수 있다.

<br>

### Q6. BaseValue와 CurrentValue는 왜 따로 존재하는가?

게임에서는 기본 능력치와 일시적으로 변경된 능력치를 구분해야 하는 상황이 많다.

예를 들어 공격력 증가 버프를 사용했을 때 기본 공격력을 유지하면서 일시적으로 공격력을 증가시켜야 한다.

```text
기본 공격력 = 100

버프 효과 = +50

현재 공격력 = 150
```

버프가 종료되면 다시 기존 공격력인 100으로 돌아와야 한다.

BaseValue와 CurrentValue를 분리하면 이러한 효과를 관리하기 편리하다.

<br>

### Q7. -30을 적용했는데 왜 로그에서는 70과 100이 출력될까?

```text
Value Set Complete 70.000000, 100.000000
```

처음에는 GameplayEffect를 적용하면 두 값이 모두 70으로 변경된다고 생각했다.

하지만 로그에 각 값의 이름이 표시되지 않아 정확히 어떤 값이 출력된 것인지 판단하기 어려웠다.

우선 다음 세 가지를 구분해서 확인해야 한다.

```cpp
AttributeSet->Health.GetBaseValue();

AttributeSet->Health.GetCurrentValue();

AttributeSet->GetMaxHealth();
```

각각의 값을 명확하게 출력하면 기본 체력만 변경된 것인지, 현재 체력이 변경된 것인지, 최대 체력이 유지된 것인지 구분할 수 있다.

이번 실습에서는 로그를 통해 첫 번째 값이 30 감소한 것을 확인했으며 CurrentValue의 실제 변경 여부는 추가 검증이 필요하다.

<br>

### Q8. 멀티플레이에서는 GameplayEffect를 어디에서 적용해야 할까?

멀티플레이 게임에서 체력과 데미지처럼 게임 결과에 영향을 주는 값은 일반적으로 서버에서 최종 판정하고 관리한다.

```cpp
if (!HasAuthority())
{
    return;
}
```

서버 권한을 확인한 후 GameplayEffect를 적용하도록 구성할 수 있다.

```mermaid
sequenceDiagram

    participant C as 클라이언트
    participant S as 서버
    participant A as 대상 ASC
    participant H as AttributeSet
    participant U as HUD

    C->>S: 공격 요청
    S->>S: 공격 및 명중 판정
    S->>A: GE_Damage 적용
    A->>H: Health 변경
    H-->>C: 변경된 체력 복제
    C->>U: 체력 UI 갱신
```

이러한 구조를 사용하면 클라이언트마다 서로 다른 체력값을 가지는 문제를 줄이고 서버에서 게임 상태를 관리할 수 있다.

단, AttributeSet의 복제 설정과 체력 변경 이벤트 연결이 별도로 필요하다.

오늘 작성한 테스트 함수 자체에는 서버 권한 검사가 포함되어 있지 않다.

<br>

## 23. 개인 프로젝트에 적용한다면 — LAST SIGNAL

현재 진행 중인 개인 프로젝트에서는 GAS를 활용하여 체력과 스태미나를 관리하고 있다.

이번에 학습한 GameplayEffect 구조를 활용하면 앞으로 구현할 전투 시스템과 연결할 수 있다.

### GameplayAbility 구성 예시

| 에셋 이름 | 역할 |
|---|---|
| GA_Fire | 사격 |
| GA_Aim | 조준 |
| GA_Reload | 재장전 |
| GA_Sprint | 달리기 |
| GA_Heal | 회복 아이템 사용 |

### GameplayEffect 구성 예시

| 에셋 이름 | 역할 |
|---|---|
| GE_WeaponDamage | 총기 데미지 |
| GE_ZombieDamage | 좀비 공격 데미지 |
| GE_Heal | 체력 회복 |
| GE_StaminaDrain | 스태미나 감소 |
| GE_StaminaRecovery | 스태미나 회복 |

### 사격 시스템 적용 구조 예시

```mermaid
flowchart TD

    A["마우스 왼쪽 버튼 입력"]
    B["사격 요청"]
    C["서버 사격 판정"]
    D["LineTrace 실행"]
    E{"좀비 명중?"}
    F["데미지 계산"]
    G["GameplayEffectSpec 생성"]
    H["GE_WeaponDamage 적용"]
    I["좀비 Health 감소"]
    J{"Health가 0 이하인가?"}
    K["좀비 사망 처리"]
    L["피격 처리"]
    M["사격 종료"]

    A --> B
    B --> C
    C --> D
    D --> E

    E -->|YES| F
    E -->|NO| M

    F --> G
    G --> H
    H --> I
    I --> J

    J -->|YES| K
    J -->|NO| L
```

좀비에도 ASC와 AttributeSet을 구성한다면 이러한 방식으로 데미지 시스템을 구현할 수 있다.

추후 무기별 데미지와 부위별 데미지를 구현할 때는 `SetByCaller`를 활용하여 GameplayEffect에 동적으로 데미지 수치를 전달하는 방법도 학습해 볼 예정이다.

<br>

## 24. 오늘 학습한 주요 함수 정리

| 함수 | 역할 |
|---|---|
| IsValid() | UObject 유효성 검사 |
| MakeEffectContext() | 효과 발생 상황 정보 생성 |
| MakeOutgoingSpec() | 적용할 GameplayEffectSpec 생성 |
| IsValid() | SpecHandle 내부 데이터 유효성 확인 |
| Data.Get() | 내부 객체의 원시 포인터 반환 |
| ApplyGameplayEffectSpecToSelf() | 자기 자신에게 효과 적용 |
| ApplyGameplayEffectSpecToTarget() | 다른 대상에게 효과 적용 |
| GetBaseValue() | 기본 Attribute 값 반환 |
| GetCurrentValue() | 현재 Attribute 값 반환 |
| GetHealth() | 현재 체력 반환 |
| GetMaxHealth() | 최대 체력 반환 |

<br>

## 25. 오늘 학습한 내용 체크리스트

- [x] GAS 주요 접두사 이해
- [x] GameplayEffect 개념 이해
- [x] GE_Test_Damage 블루프린트 생성
- [x] Duration Policy 설정
- [x] Modifier 설정
- [x] Health Attribute 연결
- [x] 데미지 -30 설정
- [x] 캐릭터 블루프린트에 GameplayEffect 연결
- [x] GameplayEffectContext 생성
- [x] GameplayEffectSpec 생성
- [x] GameplayEffectSpec 유효성 검사
- [x] ApplyGameplayEffectSpecToSelf 구현
- [x] 로그에서 100 → 70 변화 확인
- [ ] BaseValue와 CurrentValue의 실제 변경 결과 추가 검증
- [ ] GameplayEffect 적용 이후 HUD 갱신 확인
- [ ] 다른 대상에게 GameplayEffect 적용 실습
- [ ] 서버 및 클라이언트 체력 동기화 검증

<br>

## 26. 정리

이전까지는 GAS를 구성하면서 AbilitySystemComponent와 AttributeSet이 어떤 역할을 담당하는지 학습했다면 오늘은 실제로 GameplayEffect를 생성하고 능력치를 변경하는 과정을 학습했다.

처음에는 체력을 30 감소시키기 위해 GameplayEffectContext와 GameplayEffectSpec을 생성하는 과정이 복잡하게 느껴졌다.

하지만 각각의 역할을 분리해서 살펴보니 GameplayEffect는 효과의 설정을 담당하고 Context는 효과가 발생한 상황을 관리하며 Spec은 실제 적용할 데이터를 구성한다는 것을 이해할 수 있었다.

또한 에디터에서 GameplayEffect의 Modifier를 설정함으로써 C++ 코드를 수정하지 않고 데미지 수치를 변경할 수 있다는 점이 인상적이었다.

이번 실습에서는 자기 자신에게 데미지를 적용했지만 추후 다른 캐릭터나 몬스터에게 효과를 적용하면 실제 전투 시스템으로 확장할 수 있을 것 같다.

특히 개인 프로젝트에서 구현할 조준, 사격, 좀비 피격 및 체력 감소 시스템과 연결하여 GAS를 어떻게 활용할 수 있을지 생각해 볼 수 있었다.

다만 로그에서 70과 100이 함께 출력된 부분은 각 값이 무엇을 의미하는지 추가로 확인해야 한다.

앞으로 디버깅 로그를 작성할 때는 단순히 숫자만 출력하기보다 변수의 이름과 변경 전후 값을 함께 출력하는 습관을 가져야겠다.

<br>

## 27. 오늘의 핵심 정리

> GameplayAbility는 캐릭터의 행동을 담당한다.
>
> GameplayEffect는 캐릭터의 능력치와 상태 변화를 담당한다.
>
> AttributeSet은 캐릭터의 능력치를 관리한다.
>
> AbilitySystemComponent는 능력과 효과의 실행 및 적용을 관리한다.
>
> GameplayEffectContext는 효과가 발생한 상황을 관리한다.
>
> GameplayEffectSpec은 실제 적용할 효과 데이터를 구성한다.

### GameplayEffect 적용 핵심 코드

```cpp
// 1. 효과 발생 정보 생성
FGameplayEffectContextHandle Context =
    AbilitySystemComponent->MakeEffectContext();

// 2. 적용할 효과 데이터 생성
FGameplayEffectSpecHandle Spec =
    AbilitySystemComponent->MakeOutgoingSpec(
        TestDamageEffect,
        1.0f,
        Context
    );

// 3. 유효성 검사 후 효과 적용
if (Spec.IsValid())
{
    AbilitySystemComponent->ApplyGameplayEffectSpecToSelf(
        *Spec.Data.Get()
    );
}
```

**GameplayEffect 정의 → Context 생성 → Spec 생성 → 효과 적용 → Attribute 변경**
