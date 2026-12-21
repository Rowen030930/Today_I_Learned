# TIL — 언리얼 엔진 적 캐릭터 HP Bar 구현 및 C++과 블루프린트 연동

- 학습 날짜: 2026-12-21
- 학습 주제: UMG, Widget Component, HP Bar, GAS, Pure Function
- 개발 환경: Unreal Engine 5, C++, Blueprint

<br>

## 1. 오늘 배운 내용

- UI 전용 텍스처 설정
- Widget Blueprint를 활용한 적 캐릭터 HP Bar 제작
- Widget Component를 활용한 캐릭터 머리 위 UI 표시
- 타겟 표시용 Widget 제작
- C++ 함수를 블루프린트에서 호출하는 방법
- Get User Widget Object와 Cast를 활용한 위젯 참조 저장
- 현재 체력과 최대 체력을 이용한 체력 비율 계산
- BlueprintImplementableEvent를 활용한 이벤트 구현
- GameplayTags 모듈 추가
- IAbilitySystemInterface와 GAS 연동 준비
- Do Once를 활용한 중복 실행 방지
- Pure Function을 활용한 생존 여부 판단

<br>

## 2. UI 텍스처 설정

![UI 텍스처 설정](assets/2026-12-16/01_UI_Texture_Settings.webp)

UI에 사용할 텍스처는 일반적인 캐릭터 및 환경 텍스처와
사용 목적이 다르므로 UI에 적합한 설정을 적용한다.

### 텍스처 설정

| 설정 | 설정값 | 설명 |
|---|---|---|
| Mip Gen Settings | NoMipmaps | 밉맵을 생성하지 않는다. |
| LOD Bias | 0 | 밉 레벨에 대한 추가적인 보정을 하지 않는다. |
| Texture Group | UI | UI 전용 텍스처 그룹으로 설정한다. |
| Compress Without Alpha | False | 알파 채널을 제거하지 않는다. |
| Editor Show Final Encode | True | 최종 인코딩 결과를 에디터에서 확인한다. |
| Compression Settings | Default | 기본 텍스처 압축 방식을 사용한다. |

### Mipmap이란?

원본 텍스처를 여러 단계의 작은 해상도로 만들어
화면에서 표시되는 크기에 따라 적절한 텍스처를 사용하는 기술이다.

예를 들어 256 x 256 텍스처는 다음과 같이 구성될 수 있다.

- 256 x 256
- 128 x 128
- 64 x 64
- 32 x 32
- 16 x 16

3D 오브젝트에서는 카메라와의 거리에 따라 적절한 밉맵을
사용하여 렌더링 품질과 성능을 관리한다.

이번 강의에서는 화면에 표시되는 UI 텍스처에
NoMipmaps를 적용하였다.

단, 모든 UI에서 반드시 밉맵을 제거해야 하는 것은 아니며
UI의 크기 변화와 렌더링 방식에 따라 설정할 수 있다.

<br>

## 3. 적 캐릭터 HP Bar Widget 제작

![적 캐릭터 HP Bar 제작](assets/2026-12-16/02_Enemy_HP_Widget.webp)

Widget Blueprint를 생성하고 이름을 `WB_EnemyHP`로 설정하였다.

### 위젯 계층 구조

```text
WB_EnemyHP
└── Overlay
    └── Border
        └── HP_Progress_Bar
```

### 위젯 화면 크기 설정

디자이너 상단의 Screen Size를 Custom으로 설정한다.

| 항목 | 설정값 |
|---|---|
| Screen Size | Custom |
| Width | 100 |
| Height | 16 |

적 캐릭터 머리 위에 표시할 가로 형태의 HP Bar를 제작하기 위해
100 x 16 크기로 설정하였다.

이 값은 디자이너의 미리보기 크기이며,
실제 게임에서 표시되는 크기는 Widget Component의
Draw Size 등에도 영향을 받는다.

### Overlay

여러 위젯을 동일한 영역에 겹쳐서 배치할 수 있는 패널이다.

HP Bar뿐만 아니라 추후 다음과 같은 UI를 추가할 때 활용할 수 있다.

- 체력 감소 효과
- 보호막 표시
- 상태 이상 아이콘
- 체력 수치 표시

### Border

자식 위젯을 감싸는 컨테이너로 배경이나 테두리를 표현할 수 있다.

이번 실습에서는 HP Bar의 테두리를 표현하기 위해 사용하였다.

| 설정 | 설정값 |
|---|---|
| Brush Image | T_UI_Border_01_PNG |
| Image Size | 256 x 256 |
| Draw As | Box |
| Margin | 0.05 |
| Padding | 4.0 |

### Draw As — Box

이미지를 단순하게 늘리는 것이 아니라
9-Slice 방식으로 모서리와 중앙 영역을 나누어 그린다.

이를 통해 위젯의 크기가 변경되어도
테두리와 모서리의 형태가 과도하게 늘어나는 것을 줄일 수 있다.

Margin은 이미지에서 모서리와 테두리 영역을
어느 정도로 나눌 것인지 결정하는 비율이다.

### Progress Bar

특정 수치의 진행 정도를 시각적으로 표시하는 위젯이다.

이번 강의에서는 적 캐릭터의 현재 체력을 표시하기 위해 사용하였다.

Progress Bar의 Percent는 0.0 ~ 1.0 사이의 값을 사용한다.

| Percent | 체력 상태 |
|---|---|
| 1.0 | 100% |
| 0.75 | 75% |
| 0.5 | 50% |
| 0.25 | 25% |
| 0.0 | 0% |

블루프린트 그래프에서 Progress Bar를 참조하기 위해
Is Variable(변수 여부)을 활성화한다.

<br>

## 4. Widget Component를 활용한 캐릭터 UI 표시

![Widget Component 디테일 설정](assets/2026-12-16/03_Widget_Component_Settings.webp)

`BP_EnemyCharacter`에 Widget Component를 추가하고
이름을 `HP_Widget`으로 설정하였다.

Widget Component는 Widget Blueprint를
액터에 부착하여 게임 화면에 표시할 수 있도록 해주는 컴포넌트이다.

일반적인 HUD와 달리 캐릭터의 위치를 따라 이동하는
UI를 구현할 수 있다.

### 컴포넌트 구조

```text
BP_EnemyCharacter
├── Capsule Component
│   ├── HP_Widget
│   ├── ArrowBackward
│   ├── ArrowFloat
│   └── Mesh
├── AbilitySystem
└── CharacterMovement
```

Widget Component의 위치를 캐릭터 머리 위로 이동시켜
체력바 또는 타겟 아이콘을 표시할 수 있도록 한다.

### Widget Component 디테일 설정

#### 1) Space — Screen

Widget을 어떤 공간에서 렌더링할지 결정한다.

| 구분 | 설명 |
|---|---|
| World | 3D 월드 공간에서 위젯을 렌더링한다. |
| Screen | 화면 공간에서 위젯을 렌더링한다. |

World 방식은 월드에 존재하는 오브젝트처럼 표시되므로
카메라의 거리와 방향에 영향을 받으며 다른 오브젝트에 가려질 수 있다.

Screen 방식은 캐릭터의 월드 위치를 화면 좌표로 변환하여
UI를 표시한다.

따라서 카메라를 향하도록 위젯을 직접 회전시키지 않아도
화면에서 확인할 수 있다.

이번 강의에서는 적 캐릭터 머리 위에 UI를 표시하기 위해
Screen 방식으로 설정하였다.

#### 2) Timing Policy — Real Time

위젯의 시간 계산 방식을 결정한다.

- Real Time: 실제 경과 시간을 기준으로 처리한다.
- Game Time: 게임 시간의 영향을 받는다.

#### 3) Widget Class

Widget Component에서 사용할 Widget Blueprint 클래스를 지정한다.

이미지에서는 `WB_Target`이 지정되어 있다.

타겟 표시를 테스트할 때는 `WB_Target`을 사용하고,
HP Bar를 표시할 때는 `WB_EnemyHP`를 지정해야 한다.

Widget Class가 올바르게 설정되지 않으면
이후 Cast To WB_EnemyHP가 실패할 수 있다.

#### 4) Draw Size

위젯이 그려지는 영역의 크기를 설정한다.

이미지에서는 타겟 아이콘을 표시하기 위해
48 x 48로 설정되어 있다.

HP Bar를 표시할 경우에는 앞서 제작한
100 x 16 크기에 맞추어 설정할 수 있다.

#### 5) Manually Redraw

위젯을 수동으로 다시 그릴 것인지 결정한다.

주로 World Space 위젯의 렌더 타깃 갱신을 제어할 때 사용한다.

이번 실습에서는 비활성화하였다.

#### 6) Redraw Time

위젯을 다시 그리는 시간 간격을 설정한다.

- 0.0: 갱신 간격을 별도로 제한하지 않는다.
- 1.0: 다시 그리는 간격을 1초로 제한한다.

주로 World Space 위젯의 렌더링 비용을 관리할 때 활용한다.

#### 7) Draw at Desired Size

위젯이 원하는 크기에 맞추어 렌더 타깃 크기를 설정하는 옵션이다.

이번 실습에서는 비활성화되어 있으며
Draw Size를 직접 지정하였다.

#### 8) Pivot

위젯의 기준점을 설정한다.

| Pivot | 기준점 |
|---|---|
| (0.0, 0.0) | 왼쪽 상단 |
| (0.5, 0.5) | 중앙 |
| (1.0, 1.0) | 오른쪽 하단 |

이번 강의에서는 (0.5, 0.5)로 설정하여
위젯의 중앙을 기준점으로 사용하였다.

#### 9) Geometry Mode

World Space 위젯의 렌더링 형태를 결정한다.

- Plane: 평면 형태
- Cylinder: 원통형으로 휘어진 형태

이미지에서는 Plane으로 설정되어 있다.

#### 10) Cylinder Arc Angle

Geometry Mode가 Cylinder일 때
위젯이 휘어지는 각도를 설정한다.

이미지에서는 180도로 설정되어 있지만
현재 Plane 모드에서는 해당 설정이 적용되지 않는다.

#### 11) Tick Mode — Enabled

Widget Component의 Tick 동작을 제어하는 설정이다.

Enabled로 설정하면 컴포넌트의 Tick이 활성화된다.

다만 체력바의 Percent를 변경하기 위해
매 프레임 체력을 계산할 필요는 없다.

체력이 변경되는 이벤트가 발생했을 때만
HP Bar를 갱신하는 구조로 구현할 수 있다.

<br>

## 5. 타겟 표시용 Widget 제작

![타겟 표시 Widget 제작](assets/2026-12-16/04_Target_Widget.webp)

적 캐릭터의 위치나 타겟 상태를 시각적으로 표시하기 위해
`WB_Target` Widget Blueprint를 생성하였다.

### 위젯 계층 구조

```text
WB_Target
└── Border
```

### 위젯 설정

| 설정 | 설정값 |
|---|---|
| Custom Width | 64 |
| Custom Height | 64 |
| Brush Image | T_UI_TargetIcon_01_PNG |
| Image Size | 128 x 128 |
| Tint | Red |
| Draw As | Image |
| Tiling | No Tile |
| Padding | Left/Right 4, Top/Bottom 2 |

### Draw As — Image

텍스처를 일반적인 이미지 형태로 그린다.

HP Bar의 테두리처럼 모서리를 유지해야 하는 경우에는
Box 방식을 사용하고,
타겟 아이콘처럼 하나의 이미지를 표시하는 경우에는
Image 방식을 사용할 수 있다.

### Tint

원본 이미지에 색상을 곱하여 표현하는 설정이다.

흰색 타겟 아이콘에 빨간색 Tint를 적용하여
빨간색 타겟 아이콘을 제작하였다.

동일한 텍스처를 사용하면서 색상만 변경할 수 있기 때문에
추후 다양한 타겟 상태를 표현할 때 활용할 수 있다.

<br>

## 6. HP Bar의 SetProgress 이벤트 구현

![SetProgress 이벤트 구현](assets/2026-12-16/05_SetProgress.webp)

`WB_EnemyHP`의 Event Graph에서
`SetProgress`라는 Custom Event를 생성하였다.

### 입력 매개변수

| 이름 | 자료형 | 설명 |
|---|---|---|
| Health Percent | Float | 현재 체력 비율 |

### 블루프린트 실행 흐름

```text
SetProgress (Custom Event)
    │
    │ Health Percent
    ▼
Set Percent
    ├── Target: HP_Progress_Bar
    └── In Percent: Health Percent
```

외부에서 전달받은 체력 비율을
Progress Bar의 Set Percent 함수에 전달한다.

C++ 코드로 표현하면 다음과 같은 구조이다.

```cpp
void SetProgress(float HealthPercent)
{
    HP_Progress_Bar->SetPercent(HealthPercent);
}
```

위 코드는 블루프린트 동작을 이해하기 위한 예시이다.

### Custom Event를 사용하는 이유

HP Bar의 내부 구현을 캐릭터가 직접 관리하지 않고
위젯에 체력 비율만 전달하도록 만들 수 있다.

```text
Enemy Character
       │
       │ Health Percent 전달
       ▼
WB_EnemyHP
       │
       │ SetProgress
       ▼
HP_Progress_Bar
```

캐릭터는 체력 데이터를 관리하고,
위젯은 전달받은 데이터를 화면에 표현한다.

이를 통해 게임 로직과 UI 로직의 역할을 분리할 수 있다.

<br>

## 7. C++에서 체력 조회 함수 구현

### RPGCharacterBase.h

```cpp
#pragma region Widget

    UFUNCTION(BlueprintCallable)
    virtual float GetMaxHealth() const;

    UFUNCTION(BlueprintCallable)
    virtual float GetHealth() const;

#pragma endregion
```

### RPGCharacterBase.cpp

```cpp
float ARPGCharacterBase::GetMaxHealth() const
{
    MYLOGTRACE("ARPGCharacterBase::GetMaxHealth");

    // GAS 시스템에 있는 데이터를 사용
    return 100.0f;
}

float ARPGCharacterBase::GetHealth() const
{
    MYLOGTRACE("ARPGCharacterBase::GetHealth");

    // GAS 시스템에 있는 데이터를 사용
    return 50.0f;
}
```

### GetMaxHealth()

캐릭터의 최대 체력을 반환하는 함수이다.

현재는 UI 테스트를 위해 100.0f를 반환한다.

### GetHealth()

캐릭터의 현재 체력을 반환하는 함수이다.

현재는 UI 테스트를 위해 50.0f를 반환한다.

추후 GAS의 AttributeSet에 저장된 실제 체력 데이터를
반환하도록 구현할 예정이다.

### UFUNCTION(BlueprintCallable)

C++에서 선언한 함수를 블루프린트에서
호출할 수 있도록 노출하는 지정자이다.

```cpp
UFUNCTION(BlueprintCallable)
float GetHealth() const;
```

C++에서 구현한 체력 조회 기능을
블루프린트에서 활용할 수 있다.

### virtual

자식 클래스에서 부모 클래스의 함수를
재정의(Override)할 수 있도록 한다.

플레이어와 적 캐릭터가 서로 다른 체력 조회 방식을
사용해야 할 경우 활용할 수 있다.

### const

해당 멤버 함수가 일반적인 멤버 변수의 상태를
변경하지 않는다는 의미이다.

GetHealth()는 체력을 변경하는 것이 아니라
현재 체력을 조회하는 함수이므로 const를 사용하였다.

또한 언리얼에서는 const UFUNCTION이 기본적으로
블루프린트에서 Pure 노드로 노출될 수 있다.

### #pragma region

관련된 코드를 하나의 영역으로 묶어
IDE에서 접거나 펼칠 수 있도록 하는 기능이다.

```cpp
#pragma region Widget

// Widget 관련 함수

#pragma endregion
```

프로그램의 실행 동작에는 영향을 주지 않으며
코드의 가독성과 유지보수성을 높이기 위해 사용한다.

### MYLOGTRACE

함수의 호출 여부를 확인하기 위해 사용한
프로젝트의 로그 매크로이다.

언리얼 엔진의 기본 매크로가 아니라
프로젝트에서 정의한 사용자 매크로이다.

<br>

## 8. BeginPlay에서 Widget 참조 저장

![BeginPlay Widget 참조 저장](assets/2026-12-16/06_BeginPlay_Widget_Reference.webp)

캐릭터의 체력이 변경될 때마다 HP Bar를 갱신하기 위해
Widget 객체의 참조를 변수에 저장하였다.

### 블루프린트 실행 흐름

```text
Event BeginPlay
    │
    ▼
HP_Widget
    │
    ▼
Get User Widget Object
    │
    ▼
Cast To WB_EnemyHP
    │
    ▼
Set WB_EnemyHPRef
```

### Get User Widget Object

Widget Component가 내부적으로 생성하여 관리하는
실제 User Widget 객체를 반환하는 함수이다.

Widget Component와 Widget Blueprint 객체는 서로 다르다.

```text
HP_Widget
(UWidgetComponent)
        │
        │ 내부 Widget 객체 관리
        ▼
WB_EnemyHP
(UUserWidget)
        │
        ▼
HP_Progress_Bar
(UProgressBar)
```

Widget Component는 위젯의 위치와 표시 방식을 관리하고,
User Widget은 실제 UI의 구성과 동작을 관리한다.

따라서 WB_EnemyHP 내부의 SetProgress를 호출하려면
Get User Widget Object를 통해 실제 위젯 객체를 가져와야 한다.

### Cast To WB_EnemyHP

Get User Widget Object의 반환값은
일반적인 User Widget 객체이다.

해당 객체가 실제로 WB_EnemyHP 타입인지 확인하고,
WB_EnemyHP에 정의된 기능을 사용하기 위해 Cast를 수행한다.

### WB_EnemyHPRef

Cast에 성공한 Widget 객체의 참조를 저장하는 변수이다.

BeginPlay에서 한 번 참조를 저장하면
체력이 변경될 때마다 Get User Widget Object와
Cast를 반복할 필요가 없다.

이러한 방식을 참조 캐싱(Reference Caching)이라고 한다.

<br>

## 9. ShowHealthBar 이벤트 구현

![ShowHealthBar 이벤트 구현](assets/2026-12-16/07_ShowHealthBar.webp)

적 캐릭터의 현재 체력을 계산하고
HP Bar를 갱신하는 `ShowHealthBar` Custom Event를 구현하였다.

### 블루프린트 실행 흐름

```text
ShowHealthBar
    │
    ▼
Get Health / Get Max Health
    │
    ▼
Set Health Percent
    │
    ▼
WB_EnemyHPRef Validated Get
    │
    ├── Is Not Valid → 실행하지 않음
    │
    └── Is Valid
            │
            ▼
        Set Progress
            │
            ▼
          Do Once
            │
            ▼
       Set Visibility
```

### 체력 비율 계산

Progress Bar는 실제 체력 수치가 아니라
0.0 ~ 1.0 사이의 비율을 사용한다.

따라서 현재 체력을 최대 체력으로 나누어 계산한다.

```cpp
HealthPercent = GetHealth() / GetMaxHealth();
```

현재 테스트 코드에서는 다음과 같이 계산된다.

```text
현재 체력: 50
최대 체력: 100

HealthPercent = 50 / 100
              = 0.5
```

따라서 HP Bar에는 50%의 체력이 표시된다.

### 체력 비율 계산 예시

| 현재 체력 | 최대 체력 | Health Percent |
|---|---|---|
| 100 | 100 | 1.0 |
| 75 | 100 | 0.75 |
| 50 | 100 | 0.5 |
| 25 | 100 | 0.25 |
| 0 | 100 | 0.0 |

실제 게임에서는 최대 체력이 0인 경우와
체력 비율이 범위를 벗어나는 경우도 고려해야 한다.

보완 코드 예시:

```cpp
const float MaxHealth = GetMaxHealth();

const float HealthPercent =
    MaxHealth > 0.0f
        ? FMath::Clamp(GetHealth() / MaxHealth, 0.0f, 1.0f)
        : 0.0f;
```

### Validated Get

참조하고 있는 Widget 객체가 유효한지 확인하는 노드이다.

일반적인 Get 노드와 달리 객체의 유효성에 따라
실행 흐름을 분리할 수 있다.

```text
WB_EnemyHPRef
    │
    ├── Is Valid     → Set Progress
    └── Is Not Valid → 실행하지 않음
```

객체가 생성되지 않았거나 유효하지 않은 상태에서
함수를 호출하는 문제를 방지할 수 있다.

### Do Once

입력된 실행 흐름을 최초 한 번만 통과시키는 노드이다.

```text
첫 번째 호출 → 실행
두 번째 호출 → 실행하지 않음
세 번째 호출 → 실행하지 않음
Reset 호출   → 다시 실행 가능
```

이번 강의에서는 HP Bar의 표시 상태를 설정하는 로직이
반복 실행되지 않도록 사용하였다.

Set Progress는 Do Once 앞에 배치되어 있으므로
체력이 변경될 때마다 계속 실행된다.

### Set Visibility

위젯의 표시 여부를 변경하는 함수이다.

| Visibility | 설명 |
|---|---|
| Visible | 화면에 표시한다. |
| Hidden | 화면에 표시하지 않지만 배치 공간은 유지한다. |
| Collapsed | 화면에 표시하지 않고 배치 공간도 제거한다. |
| Not Hit-Testable | 화면에는 표시하지만 설정에 따라 입력 감지를 제한한다. |

### Select 노드

조건에 따라 서로 다른 값을 선택하여 반환하는 노드이다.

이번 강의에서는 Health Percent가 1.0 이하인지 비교하고
그 결과에 따라 Visibility 값을 선택하도록 구성하였다.

다만 현재 강의 이미지에서는 False와 True가
모두 Visible로 설정되어 있다.

따라서 현재 상태에서는 조건에 관계없이
Visible이 반환된다.

추후 체력이 감소했을 때만 HP Bar를 표시하려면
다음과 같이 수정할 수 있다.

```text
Health Percent < 1.0
    │
    ▼
Select
    ├── False: Hidden
    └── True: Visible
```

이 경우 체력 회복에 따라 표시 상태도 변경해야 한다면
Set Visibility 앞의 Do Once를 제거하거나
적절한 시점에 Reset해야 한다.

<br>

## 10. BlueprintImplementableEvent 활용

### RPGCharacterBase.h

```cpp
#pragma region BlueprintImplementableEvent

    // FGameplayTagContainer 추가 후 에러 발생
    // RPG.Build.cs에 GameplayTags 모듈 추가

    UFUNCTION(BlueprintImplementableEvent)
    void OnHealthChanged(
        float DeltaValue,
        const struct FGameplayTagContainer& EventTags
    );

#pragma endregion
```

### BlueprintImplementableEvent란?

C++에서 이벤트를 선언하고
실제 동작은 블루프린트에서 구현할 수 있도록 하는 지정자이다.

```text
C++
 └── OnHealthChanged 이벤트 선언
            │
            ▼
Blueprint
 └── Event OnHealthChanged 구현
```

C++에서 해당 이벤트를 호출하면
블루프린트에서 구현한 이벤트 로직이 실행된다.

### 매개변수 설명

| 매개변수 | 자료형 | 설명 |
|---|---|---|
| DeltaValue | float | 체력 변화량을 전달하기 위한 값 |
| EventTags | FGameplayTagContainer | 이벤트와 관련된 Gameplay Tag 정보 |

DeltaValue의 부호와 정확한 의미는
이벤트를 호출하는 쪽의 구현에 따라 결정된다.

EventTags를 활용하면 체력 변경의 원인이나
관련 상태 정보를 전달하도록 설계할 수 있다.

예를 들어 추후 다음과 같은 태그를 사용할 수 있다.

```text
Damage.Fire
Damage.Poison
Effect.Heal
State.Dead
```

위 태그는 활용 방법을 이해하기 위한 예시이며
이번 강의에서 실제 등록한 태그는 아니다.

### const 참조를 사용하는 이유

```cpp
const FGameplayTagContainer& EventTags
```

- 객체를 복사하지 않고 참조로 전달한다.
- 불필요한 복사 비용을 줄인다.
- 함수 내부에서 해당 참조를 통해 원본을 수정하지 않는다.

### BlueprintCallable과 BlueprintImplementableEvent 비교

| 구분 | BlueprintCallable | BlueprintImplementableEvent |
|---|---|---|
| 선언 위치 | C++ | C++ |
| 구현 위치 | 일반적으로 C++ | Blueprint |
| 사용 목적 | BP에서 C++ 함수 호출 | C++에서 BP 이벤트 호출 |

BlueprintCallable은 블루프린트에서 C++ 기능을 사용하기 위한 것이고,
BlueprintImplementableEvent는 블루프린트에서
이벤트의 동작을 구현하기 위한 것이다.

<br>

## 11. GameplayTags 모듈 추가

FGameplayTagContainer를 추가한 이후
관련 모듈 의존성 문제로 에러가 발생하였다.

이를 해결하기 위해 RPG.Build.cs에
GameplayTags 모듈을 추가하였다.

### RPG.Build.cs

```csharp
// Copyright Epic Games, Inc. All Rights Reserved.

using System.IO;
using UnrealBuildTool;

public class RPG : ModuleRules
{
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

            // FGameplayTagContainer 사용을 위한 모듈
            "GameplayTags",
        });
    }
}
```

위 코드는 강의에서 제공된 부분을 중심으로 정리한 예시이다.
기존 프로젝트에 설정된 다른 모듈은 그대로 유지해야 한다.

### GameplayTags란?

게임 내 상태, 능력, 이벤트 등의 정보를
계층적인 이름으로 관리할 수 있도록 제공하는 시스템이다.

문자열을 직접 비교하는 방식보다
게임플레이 상태를 체계적으로 관리할 수 있다.

### FGameplayTag와 FGameplayTagContainer

| 자료형 | 설명 |
|---|---|
| FGameplayTag | 하나의 Gameplay Tag를 저장한다. |
| FGameplayTagContainer | 여러 Gameplay Tag를 저장하고 관리한다. |

### Build.cs에 모듈을 추가하는 이유

언리얼 엔진은 여러 기능을 모듈 단위로 관리한다.

특정 모듈에서 제공하는 자료형이나 기능을 사용하려면
프로젝트에 해당 모듈의 의존성을 설정해야 한다.

필요에 따라 관련 헤더도 포함해야 한다.

```cpp
#include "GameplayTagContainer.h"
```

모듈 의존성과 헤더 파일은 서로 다른 역할을 수행한다.

- Build.cs: 모듈 간 빌드 의존성 설정
- Include: 소스 코드에서 필요한 선언 및 정의를 가져옴

<br>

## 12. GAS 인터페이스 연동 준비

### RPGCharacterBase.h

```cpp
// IAbilitySystemInterface을(를) 통해 상속됨
UAbilitySystemComponent* GetAbilitySystemComponent() const override;
```

### RPGCharacterBase.cpp

```cpp
UAbilitySystemComponent*
ARPGCharacterBase::GetAbilitySystemComponent() const
{
    return nullptr;
}
```

### GAS란?

GAS(Gameplay Ability System)는 언리얼 엔진에서
캐릭터의 능력, 체력, 피해, 버프, 디버프 등의
게임플레이 요소를 체계적으로 관리할 수 있도록 제공하는 시스템이다.

### GAS의 주요 구성 요소

| 구성 요소 | 설명 |
|---|---|
| Ability System Component | 능력과 효과 등을 관리하는 핵심 컴포넌트 |
| Attribute Set | 체력, 공격력 등의 속성을 관리 |
| Gameplay Ability | 공격, 스킬 등의 능력을 구현 |
| Gameplay Effect | 피해, 회복, 버프 등의 효과를 적용 |
| Gameplay Tag | 게임플레이 상태 및 이벤트 정보를 표현 |

### IAbilitySystemInterface

외부에서 액터의 Ability System Component에
접근할 수 있도록 제공하는 인터페이스이다.

해당 인터페이스를 구현한 클래스는
GetAbilitySystemComponent() 함수를 재정의한다.

```text
IAbilitySystemInterface
        │
        │ 인터페이스 구현
        ▼
ARPGCharacterBase
        │
        ▼
GetAbilitySystemComponent()
        │
        ▼
UAbilitySystemComponent*
```

### override

부모 클래스 또는 인터페이스에서 선언한
가상 함수를 재정의한다는 의미이다.

함수의 선언이 부모의 가상 함수와 일치하지 않으면
컴파일 단계에서 오류를 확인할 수 있다.

### 현재 nullptr을 반환하는 이유

현재는 GAS 연동을 준비하는 단계이므로
실제 Ability System Component를 반환하는 로직이
아직 구현되지 않은 상태이다.

```cpp
return nullptr;
```

추후 실제 컴포넌트와 연결되면
해당 컴포넌트의 포인터를 반환하도록 수정할 수 있다.

```cpp
// 추후 구현 예시
return AbilitySystemComponent;
```

현재 상태에서는 이 함수를 통해
실제 GAS 컴포넌트에 접근할 수 없다.

GAS 기능을 본격적으로 사용할 때는
GameplayAbilities 모듈 등의 의존성도 확인해야 한다.

<br>

## 13. OnHealthChanged 이벤트 구현

![OnHealthChanged 이벤트 구현](assets/2026-12-16/08_OnHealthChanged.webp)

C++에서 선언한 OnHealthChanged 이벤트를
BP_EnemyCharacter의 Event Graph에서 구현하였다.

### 블루프린트 실행 흐름

```text
Event OnHealthChanged
    │
    ▼
Show Health Bar
    │
    ▼
Branch
    │
    ├── Condition: IsAlive
    │
    ├── True  → 생존 상태
    │
    └── False → Do Once
                    │
                    ▼
                사망 처리 예정
```

### Event OnHealthChanged

체력 변경 이벤트를 전달받았을 때
실행할 로직을 구현하는 이벤트이다.

단순히 BlueprintImplementableEvent를 선언하는 것만으로
체력 변경을 자동으로 감지하는 것은 아니다.

C++ 또는 GAS의 체력 변경 처리 과정에서
OnHealthChanged를 호출해야 해당 이벤트가 실행된다.

### Show Health Bar

체력 변경 이벤트가 호출되면
현재 체력 비율을 다시 계산하고 HP Bar를 갱신한다.

### Branch

조건에 따라 실행 흐름을 분리하는 노드이다.

C++의 if문과 유사하다.

```cpp
if (IsAlive())
{
    // 생존 상태
}
else
{
    // 사망 상태
}
```

### 사망 처리에 Do Once를 사용하는 이유

체력이 0 이하인 상태에서 추가적인 체력 변경 이벤트가
발생하더라도 사망 처리가 반복되지 않도록 하기 위해서이다.

추후 다음과 같은 로직을 연결할 수 있다.

- 사망 애니메이션 재생
- 캐릭터 이동 중지
- 충돌 비활성화
- HP Bar 숨기기
- 경험치 및 보상 지급

현재 강의 이미지에서는 Do Once까지만 연결되어 있으며
실제 사망 처리 로직은 아직 구현되지 않았다.

<br>

## 14. IsAlive Pure Function 구현

![IsAlive Pure Function 구현](assets/2026-12-16/09_IsAlive_Pure_Function.webp)

캐릭터의 현재 체력을 기준으로
생존 여부를 판단하는 IsAlive 함수를 구현하였다.

### 함수 구성

| 항목 | 내용 |
|---|---|
| 함수 이름 | IsAlive |
| 반환값 | Is Alive |
| 반환 자료형 | Boolean |
| 판단 조건 | GetHealth() > 0.0 |
| 함수 종류 | Pure Function |

### 블루프린트 내부 구조

```text
Get Health
    │
    ▼
Health > 0.0
    │
    ▼
Return Node
    └── Is Alive
```

### C++으로 표현한 예시

```cpp
bool ARPGCharacterBase::IsAlive() const
{
    return GetHealth() > 0.0f;
}
```

### 생존 여부 판단

| 현재 체력 | 반환값 | 상태 |
|---|---|---|
| 100 | True | 생존 |
| 50 | True | 생존 |
| 1 | True | 생존 |
| 0 | False | 사망 |
| -10 | False | 사망 |

### Pure Function이란?

객체의 상태를 변경하지 않고
필요한 데이터를 조회하거나 계산 결과를 반환하는 함수이다.

블루프린트에서 Pure Function은 호출 노드에
흰색 실행 핀(Execution Pin)이 존재하지 않는다.

다른 노드가 해당 함수의 반환값을 필요로 할 때 평가된다.

이번 강의의 IsAlive는 캐릭터의 체력을 변경하지 않고
현재 체력이 0보다 큰지만 판단하므로
Pure Function으로 구현하기 적합하다.

### Pure Function 설정 방법

1. My Blueprint에서 Function을 생성한다.
2. 함수 이름을 IsAlive로 설정한다.
3. Outputs에 Boolean 자료형의 Is Alive를 추가한다.
4. Get Health의 반환값과 0.0을 비교한다.
5. 비교 결과를 Return Node에 연결한다.
6. 함수의 Details에서 Pure 옵션을 활성화한다.
7. Compile 및 Save를 진행한다.

강의 이미지에서는 함수 내부의 Entry Node와 Return Node가
흰색 실행선으로 연결되어 있다.

Pure 설정이 적용되었는지는 함수 내부의 실행선보다
외부에서 호출하는 IsAlive 노드에 실행 핀이 없는지
확인하는 것이 중요하다.

### Pure Function과 일반 함수 비교

| 구분 | Pure Function | 일반 함수 |
|---|---|---|
| 호출 노드 실행 핀 | 없음 | 있음 |
| 주요 목적 | 조회 및 계산 | 명시적인 동작 실행 |
| 실행 방식 | 반환값이 필요할 때 평가 | 실행 흐름에 따라 호출 |
| 사용 예시 | GetHealth, IsAlive | ApplyDamage, Reload |

### C++에서 BlueprintPure 사용하기

C++에서도 BlueprintPure 지정자를 사용하여
블루프린트에 Pure Function으로 노출할 수 있다.

```cpp
UFUNCTION(BlueprintPure)
bool IsAlive() const;
```

Pure Function은 반환값이 필요한 상황에 따라
여러 번 평가될 수 있다.

따라서 내부에 무거운 연산이나 반복적으로 실행되면
문제가 발생하는 로직을 작성하지 않도록 주의해야 한다.

<br>

## 15. 전체 시스템 실행 흐름

### 초기화 단계

```text
BP_EnemyCharacter 생성
          │
          ▼
       BeginPlay
          │
          ▼
Get User Widget Object
          │
          ▼
Cast To WB_EnemyHP
          │
          ▼
WB_EnemyHPRef 저장
```

### 체력 변경 단계

```text
체력 변경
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
HealthPercent 계산
    │
    ▼
Widget 참조 유효성 검사
    │
    ▼
WB_EnemyHP::SetProgress
    │
    ▼
Progress Bar 갱신
    │
    ▼
IsAlive 확인
    │
    ├── True  → 생존
    │
    └── False → Do Once
                    │
                    ▼
                사망 처리 예정
```

현재는 GetHealth()와 GetMaxHealth()가 고정된 값을 반환하므로
실제 체력 변경 시스템과 연결된 상태는 아니다.

추후 GAS AttributeSet의 실제 체력 데이터와 연결하고
체력 변경 시 OnHealthChanged를 호출하도록 구현해야 한다.

<br>

## 16. 헷갈린 점과 해결 과정

### 1) Widget Component와 Widget Blueprint의 차이

#### 헷갈린 점

Widget Component를 추가했는데 왜 다시
Get User Widget Object를 사용해야 하는지 이해하기 어려웠다.

#### 해결 과정

Widget Component는 위젯을 액터에 부착하고
표시 위치와 렌더링 방식을 관리하는 컴포넌트이다.

Widget Blueprint는 실제 UI의 구성과 기능을 담당한다.

따라서 Widget Blueprint 내부의 함수를 호출하기 위해서는
Widget Component가 관리하는 실제 Widget 객체를 가져와야 한다.

<br>

### 2) Progress Bar에 실제 체력 수치를 전달하면 안 되는 이유

#### 헷갈린 점

현재 체력이 50이라면 Set Percent에
50을 전달하면 되는 것이 아닌지 헷갈렸다.

#### 해결 과정

Progress Bar는 0.0 ~ 1.0 사이의 비율을 사용한다.

현재 체력이 50이고 최대 체력이 100이라면
50 / 100 = 0.5를 전달해야 한다.

이를 통해 최대 체력이 서로 다른 캐릭터도
동일한 HP Bar 구조를 사용할 수 있다.

<br>

### 3) BeginPlay에서 Cast 결과를 저장하는 이유

#### 헷갈린 점

체력이 변경될 때마다 Cast를 실행해도 되는데
왜 BeginPlay에서 변수에 저장하는지 궁금했다.

#### 해결 과정

초기화 시점에 Widget 참조를 저장해두면
이후에는 저장된 참조를 재사용할 수 있다.

불필요한 객체 조회와 타입 변환을 줄이고
블루프린트 구조를 단순하게 유지할 수 있다.

다만 Widget이 재생성되는 구조라면
저장된 참조도 다시 갱신해야 한다.

<br>

### 4) BlueprintImplementableEvent의 역할

#### 헷갈린 점

C++에서 함수를 선언했는데
왜 CPP 파일에서 구현하지 않는지 헷갈렸다.

#### 해결 과정

BlueprintImplementableEvent는 C++에서 이벤트를 선언하고
블루프린트에서 해당 이벤트의 동작을 구현하도록 하는 기능이다.

따라서 일반적인 C++ 멤버 함수처럼
CPP 파일에서 본문을 작성할 필요가 없다.

C++은 체력 변경과 같은 게임플레이 이벤트를 전달하고,
블루프린트는 UI 갱신이나 연출을 담당하도록 역할을 분리할 수 있다.

<br>

### 5) GameplayTagContainer 추가 후 에러 발생

#### 헷갈린 점

FGameplayTagContainer를 사용하자
관련 모듈 의존성 문제가 발생하였다.

#### 해결 과정

RPG.Build.cs에 GameplayTags 모듈을 추가하였다.

```csharp
"GameplayTags",
```

필요한 헤더 파일과 모듈 의존성을 모두 확인해야 한다는 것을 배웠다.

<br>

### 6) Do Once를 사용하는 이유

#### 헷갈린 점

Branch에서 체력이 0인지 확인하는데
왜 Do Once까지 추가하는지 궁금했다.

#### 해결 과정

캐릭터가 사망한 이후에도 체력 변경 이벤트가
여러 번 발생할 수 있다.

Branch만 사용하면 사망 조건이 충족될 때마다
사망 처리 로직이 반복 실행될 수 있다.

Do Once를 사용하면 Reset하기 전까지
해당 로직을 한 번만 실행하도록 제한할 수 있다.

<br>

### 7) Pure Function에 실행 핀이 없는 이유

#### 헷갈린 점

IsAlive 함수에 흰색 실행 핀이 없는데
어떤 시점에 실행되는지 이해하기 어려웠다.

#### 해결 과정

Pure Function은 다른 노드에서 반환값을 필요로 할 때 평가된다.

Branch의 Condition에 IsAlive를 연결하면
Branch가 조건을 판단하는 과정에서 IsAlive가 평가된다.

체력을 변경하는 것이 아니라
현재 상태만 확인하는 함수이기 때문에
별도의 실행 흐름 없이 사용할 수 있다.

<br>

## 17. 이벤트 기반 UI 갱신의 장점

체력바를 구현하는 방법은 크게
Tick 기반 방식과 이벤트 기반 방식으로 나눌 수 있다.

### Tick 기반 방식

```text
Event Tick
    │
    ▼
현재 체력 조회
    │
    ▼
체력 비율 계산
    │
    ▼
HP Bar 갱신
```

매 프레임 체력을 조회하고 HP Bar를 갱신하는 방식이다.

체력이 변경되지 않아도 동일한 계산을 반복할 수 있다.

### 이벤트 기반 방식

```text
체력 변경
    │
    ▼
OnHealthChanged
    │
    ▼
HP Bar 갱신
```

체력이 변경되는 시점에만
필요한 UI 갱신 로직을 실행하는 방식이다.

| 구분 | Tick 기반 | 이벤트 기반 |
|---|---|---|
| 갱신 시점 | 매 프레임 | 데이터 변경 시 |
| 불필요한 체력 계산 | 발생 가능 | 줄일 수 있음 |
| 구현 방식 | 지속적인 상태 확인 | 이벤트 전달 |
| 다수의 적 캐릭터 | 비용 증가 가능 | 불필요한 갱신 감소 |

이번 강의에서는 OnHealthChanged를 활용하여
이벤트 기반으로 HP Bar를 갱신하는 구조를 구성하였다.

적 캐릭터가 많이 등장하는 게임에서는
불필요한 UI 갱신을 줄이는 것이 중요하다.

다만 이벤트 기반으로 체력 데이터를 갱신하더라도
Widget 자체의 렌더링 및 Tick 비용이
모두 제거되는 것은 아니다.

<br>

## 18. 오늘 배운 핵심 개념 정리

| 개념 | 설명 |
|---|---|
| UMG | 언리얼 엔진의 UI 제작 시스템 |
| Widget Blueprint | UI의 외형과 동작을 구현하는 블루프린트 |
| Widget Component | 액터에 위젯을 부착하여 표시하는 컴포넌트 |
| Overlay | 여러 위젯을 겹쳐서 배치하는 패널 |
| Border | 배경과 테두리를 표현하는 컨테이너 |
| Progress Bar | 수치의 진행 정도를 시각적으로 표현 |
| Set Percent | Progress Bar의 비율을 변경 |
| Get User Widget Object | 실제 User Widget 객체를 반환 |
| Reference Caching | 객체 참조를 저장하여 재사용 |
| Validated Get | 객체의 유효성을 확인 |
| BlueprintCallable | BP에서 C++ 함수를 호출 |
| BlueprintImplementableEvent | C++ 이벤트를 BP에서 구현 |
| BlueprintPure | BP에 Pure Function으로 노출 |
| GameplayTags | 게임플레이 상태 및 이벤트 정보 관리 |
| GAS | 능력, 속성, 효과 등을 관리하는 시스템 |
| Do Once | 실행 흐름을 한 번만 통과시킴 |
| Pure Function | 상태 조회 및 계산 결과 반환 |
| Event-Driven | 이벤트가 발생했을 때 필요한 로직 실행 |

<br>

## 19. 추후 학습 및 구현할 내용

- [ ] GAS AttributeSet을 활용한 실제 체력 데이터 관리
- [ ] GetHealth와 GetMaxHealth를 실제 GAS 데이터에 연결
- [ ] GetAbilitySystemComponent의 실제 반환값 구현
- [ ] 체력 변경 시 OnHealthChanged 이벤트 호출
- [ ] 캐릭터 생성 시 HP Bar 초기화
- [ ] 피해를 받았을 때 HP Bar 표시
- [ ] 체력 회복 시 HP Bar 표시 상태 갱신
- [ ] 캐릭터 사망 시 HP Bar 숨기기
- [ ] 사망 애니메이션 및 충돌 처리
- [ ] 타겟 선택 상태에 따른 WB_Target 표시
- [ ] 다수의 적 캐릭터에 대한 UI 성능 최적화

<br>

## 20. 오늘 학습 정리 및 느낀 점

오늘은 UMG를 활용하여 적 캐릭터의 HP Bar와
타겟 표시 UI를 제작하고,
Widget Component를 통해 캐릭터에 부착하는 방법을 학습하였다.

단순히 UI의 외형을 제작하는 것뿐만 아니라
C++에서 체력 데이터를 조회하고,
블루프린트에서 해당 데이터를 활용하여
Progress Bar를 갱신하는 구조를 이해할 수 있었다.

특히 BeginPlay에서 Widget 객체의 참조를 저장하고,
체력이 변경되었을 때만 HP Bar를 갱신하도록 구성하면서
참조 캐싱과 이벤트 기반 프로그래밍의 개념을 학습하였다.

BlueprintImplementableEvent를 활용하면
C++의 게임플레이 로직과 블루프린트의 UI 및 연출 로직을
분리하여 관리할 수 있다는 점도 이해하였다.

또한 IsAlive를 Pure Function으로 구현하면서
객체의 상태를 변경하는 함수와
단순히 상태를 조회하는 함수의 차이를 학습하였다.

현재 체력 조회 함수는 테스트용 고정값을 반환하고 있으며,
GAS 인터페이스도 연동을 준비하는 단계이다.

추후 GAS를 활용하여 실제 체력 데이터와 UI를 연결하고,
피해 처리, 회복, 사망 처리까지 확장할 예정이다.

이번 학습을 통해 단순히 동작하는 기능을 구현하는 것뿐만 아니라
각 클래스와 컴포넌트의 책임을 분리하고,
불필요한 연산을 줄이는 구조를 설계하는 것이
게임 클라이언트 프로그래밍에서 중요하다는 것을 배웠다.
