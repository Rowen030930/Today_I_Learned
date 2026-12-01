# TIL - 언리얼 카메라, 로그, CDO와 클래스 타입 확인

<br>

## 오늘 배운 내용

- CameraActor의 Auto Player Activation 설정
- check, checkf, ensure, ensureMsgf의 차이
- Class Default Object(CDO)의 역할
- 커스텀 로그 매크로와 GameInstance 생명주기 로그
- StaticClass(), GetClass(), GetName()의 차이
- IsA()와 정확한 클래스 비교의 차이
- 헷갈린 점과 해결 과정

---

<br>

## 1. CameraActor 자동 활성화

CameraActor의 Auto Player Activation은 플레이가 시작될 때 해당 카메라를 지정한 플레이어의 카메라로 자동 활성화하는 설정입니다.

Player 0으로 지정하면 싱글 플레이에서 첫 번째 플레이어가 이 CameraActor를 사용합니다.

![CameraActor Auto Player Activation 설정](assets/2027-11-30/01_CameraActor_AutoPlayerActivation.png)

플레이어 캐릭터나 다른 블루프린트가 실행 중에 카메라를 다시 지정하면, 그 카메라가 이후 뷰를 차지할 수 있습니다. 원하는 카메라로 전환하려면 PlayerController에서 Set View Target with Blend 노드를 사용해 CameraActor를 지정합니다.

---

<br>

## 2. 로그 출력 제어: check와 ensure

check와 ensure는 조건이 예상대로 참인지 확인하는 매크로입니다.

### check와 checkf

check의 조건이 거짓이면 오류를 발생시키고 실행을 중단합니다. 실행 중인 게임이나 에디터가 크래시할 수 있습니다.

    check(GameInstance != nullptr);

오류 메시지를 함께 출력하려면 checkf를 사용합니다.

    checkf(
        GameInstance != nullptr,
        TEXT("GameInstance is invalid.")
    );

값을 오류 메시지에 넣을 수도 있습니다.

    int32 Num = 999;
    FString Msg = FString::Printf(TEXT("Num: %d"), Num);

    checkf(
        GameInstance != nullptr,
        TEXT("%s"),
        *Msg
    );

### ensure와 ensureMsgf

ensure의 조건이 거짓이면 오류를 기록하지만, 일반적으로 실행은 계속됩니다.

    ensure(GameInstance != nullptr);

메시지를 함께 기록하려면 ensureMsgf를 사용합니다.

    ensureMsgf(
        GameInstance != nullptr,
        TEXT("GameInstance is invalid.")
    );

값을 메시지에 포함하는 예시입니다.

    int32 Num = 999;
    FString Msg = FString::Printf(TEXT("Num: %d"), Num);

    ensureMsgf(
        GameInstance != nullptr,
        TEXT("%s"),
        *Msg
    );

### 비교

| 매크로 | 조건이 거짓일 때 | 주 용도 |
|---|---|---|
| check | 오류를 발생시키고 실행 중단 | 반드시 참이어야 하는 조건 검사 |
| checkf | 메시지를 포함해 오류를 발생시키고 실행 중단 | 중단 원인을 자세히 확인 |
| ensure | 오류를 기록하고 일반적으로 실행 계속 | 문제를 기록하되 실행은 이어감 |
| ensureMsgf | 메시지를 기록하고 일반적으로 실행 계속 | 추가 설명과 함께 문제 기록 |

check가 실패했다고 해서 코드 수정 없이 다시 빌드해야 하는 것은 아닙니다. 코드를 수정했다면 변경 사항을 적용하기 위해 빌드해야 합니다. ensure도 재빌드 여부는 코드 변경 여부에 달려 있습니다.

---

<br>

## 3. Class Default Object (CDO)

CDO는 언리얼 엔진이 클래스마다 만드는 기본 객체입니다. 클래스의 기본 속성값을 보관하고, 객체를 만들거나 에디터에서 기본값을 표시할 때 기준으로 사용합니다.

각 인스턴스는 별도의 객체입니다. 모든 인스턴스가 CDO 객체 하나를 그대로 공유하는 것은 아닙니다. 새 인스턴스는 CDO의 기본값을 바탕으로 초기화됩니다.

### CDO의 주요 역할

- **기본값 보관:** 새 객체를 초기화할 때 사용할 기본 속성값을 제공합니다.
- **에디터 기본값 기준:** 클래스의 기본값을 에디터에서 표시하고 수정할 때 기준이 됩니다.
- **직렬화 기준:** 기본값과 저장된 속성값을 비교하고 관리하는 데 활용됩니다.

---

<br>

## 4. 커스텀 로그 매크로

자주 쓰는 로그 코드를 매크로로 묶으면 호출할 때 짧게 쓸 수 있습니다. 아래는 실습에서 사용한 커스텀 로그 매크로입니다.

    // Copyright Epic Games, Inc. All Rights Reserved.

    #pragma once

    #include "CoreMinimal.h"

    #define MYLOG(format, ...) \
    { \
        UE_LOG(LogTemp, Warning, TEXT(format), ##__VA_ARGS__); \
    }

    #define MYLOG_ERROR(format, ...) \
    { \
        UE_LOG(LogTemp, Error, TEXT(format), ##__VA_ARGS__); \
    }

    #define MYSCREENLOG(format, ...) \
    { \
        if (GEngine != nullptr) \
        { \
            FString msg = FString::Printf(TEXT(format), ##__VA_ARGS__); \
            GEngine->AddOnScreenDebugMessage(-1, 5.0f, FColor::Blue, msg); \
        } \
    }

    #define MYSCREENLOG_ERROR(format, ...) \
    { \
        if (GEngine != nullptr) \
        { \
            FString msg = FString::Printf(TEXT(format), ##__VA_ARGS__); \
            GEngine->AddOnScreenDebugMessage(-1, 5.0f, FColor::Red, msg); \
        } \
    }

    #define MYGLOG(format, ...) \
    { \
        if (GLog != nullptr) \
        { \
            FString msg = FString::Printf(TEXT(format), ##__VA_ARGS__); \
            GLog->Log(*msg); \
        } \
    }

    #define MYLOGTRACE(format, ...) \
    { \
        UE_LOG(LogTemp, Warning, TEXT("[%s:%d] " format), \
            TEXT(__FILE__), __LINE__, ##__VA_ARGS__); \
    }

### 각 매크로의 용도

| 매크로 | 출력 위치 | 표시 방식 |
|---|---|---|
| MYLOG | Output Log | Warning |
| MYLOG_ERROR | Output Log | Error |
| MYSCREENLOG | 게임 화면 | 파란색, 5초간 표시 |
| MYSCREENLOG_ERROR | 게임 화면 | 빨간색, 5초간 표시 |
| MYGLOG | 언리얼 로그 출력 장치 | 문자열 로그 |
| MYLOGTRACE | Output Log | 파일명과 코드 줄 번호 포함 |

MYSCREENLOG의 -1은 고정 키를 사용하지 않는다는 뜻이고, 5.0f는 화면에 표시할 시간(초)입니다. MYLOGTRACE의 __FILE__은 현재 파일명, __LINE__은 현재 코드 줄 번호를 나타냅니다.

### 로그 사용 예시

    int32 HP = 80;

    MYLOG("HP: %d", HP);
    MYLOG_ERROR("HP가 0 이하입니다.");

    MYSCREENLOG("현재 HP: %d", HP);
    MYSCREENLOG_ERROR("피격되었습니다!");

    MYLOGTRACE("현재 HP: %d", HP);

%d는 정수 값을 출력할 자리를 나타냅니다. FString을 %s에 넣을 때는 TCHAR*로 전달하기 위해 앞에 *를 붙입니다.

    FString CharacterName = TEXT("Marin");
    MYLOG("캐릭터 이름: %s", *CharacterName);

---

<br>

## 5. GameInstance 생명주기 로그

URPGMyGameInstanceBase의 생성자, Init(), Shutdown()에서 로그를 출력했습니다.

    #include "RPGMyGameInstanceBase.h"
    #include "RPG.h"

    URPGMyGameInstanceBase::URPGMyGameInstanceBase()
    {
        MYLOG("URPGMyGameInstanceBase::URPGMyGameInstanceBase() %d", 10);
        MYSCREENLOG("URPGMyGameInstanceBase::URPGMyGameInstanceBase() %d", 10);
    }

    void URPGMyGameInstanceBase::Init()
    {
        Super::Init();

        MYLOG("URPGMyGameInstanceBase::Init()");
        MYSCREENLOG("URPGMyGameInstanceBase::Init()");
    }

    void URPGMyGameInstanceBase::Shutdown()
    {
        // 종료 전 정리 코드

        Super::Shutdown();

        MYLOG("URPGMyGameInstanceBase::Shutdown()");
        MYSCREENLOG("URPGMyGameInstanceBase::Shutdown()");
    }

- **생성자:** GameInstance 객체가 만들어질 때 호출됩니다.
- **Init():** GameInstance가 초기화될 때 호출됩니다.
- **Shutdown():** GameInstance가 종료되기 전에 정리 작업을 하는 함수입니다.

Output Log에서 다음 로그를 확인했습니다.

    URPGMyGameInstanceBase::URPGMyGameInstanceBase() 10
    URPGMyGameInstanceBase::Init()
    URPGMyGameInstanceBase::Shutdown()

![GameInstance 화면 로그](assets/2027-11-30/02_GameInstance_OnScreenLog.webp)

![GameInstance Output Log](assets/2027-11-30/03_GameInstance_OutputLog.png)

생성자 로그는 CDO를 만들거나 에디터에서 객체를 준비하는 과정에서도 출력될 수 있습니다. 생성자가 게임 시작 때 단 한 번만 호출된다고 생각하면 안 됩니다. GameInstance 초기화 시점을 확인하려면 Init() 로그도 함께 봅니다.

생성자에서는 기본값 설정을 중심으로 하고, 초기화 작업은 Init()에서 하는 편이 안전합니다. 생성자 시점에는 화면 로그에 필요한 엔진 객체가 아직 준비되지 않았을 수도 있습니다.

---

<br>

## 6. 클래스 선언과 상속 관계

실습의 클래스 구조는 부모 클래스 AMarin과 자식 클래스 ATank입니다.

    UCLASS()
    class AMarin : public APawn
    {
        GENERATED_BODY()

    public:
        UPROPERTY(EditAnywhere)
        FString Name = "Marin";

        UFUNCTION(CallInEditor, Category = "Call")
        void TestClass();
    };

    UCLASS()
    class ATank : public AMarin
    {
        GENERATED_BODY()

    public:
        UPROPERTY(EditAnywhere)
        FString NameT = "Tank";
    };

상속 관계는 다음과 같습니다.

    ATank
      └─ AMarin
           └─ APawn
                └─ AActor

따라서 ATank 객체는 ATank 자신뿐 아니라 부모 클래스인 AMarin, APawn, AActor에도 해당합니다.

UFUNCTION(CallInEditor)를 붙이면 에디터에서 액터를 선택했을 때 Details 패널에 TestClass 실행 버튼을 표시할 수 있습니다.

![에디터의 TestClass 버튼](assets/2027-11-30/04_CallInEditor_TestClass.webp)

---

<br>

## 7. GetDefault와 CDO 확인

GetDefault<ATank>()는 ATank 클래스의 CDO를 가져옵니다.

    void AMarin::TestClass()
    {
        const AMarin* Tank = GetDefault<ATank>();

        if (!IsValid(Tank))
        {
            return;
        }

        MYSCREENLOG("StaticClass: %s", *Tank->StaticClass()->GetName());
        MYSCREENLOG("GetClass: %s", *Tank->GetClass()->GetName());
        MYSCREENLOG("GetName: %s", *Tank->GetName());
    }

GetDefault<ATank>()의 반환 객체는 월드에 배치된 탱크 액터가 아니라 ATank 클래스의 기본 객체입니다. 반환 타입은 const ATank*이며, 부모 타입인 const AMarin* 변수에 담을 수 있습니다.

변수 이름이 실제 월드 액터처럼 보이지 않도록 TankCDO라고 쓰면 의미가 더 분명합니다.

    const AMarin* TankCDO = GetDefault<ATank>();

    if (!IsValid(TankCDO))
    {
        return;
    }

    MYSCREENLOG("StaticClass: %s", *TankCDO->StaticClass()->GetName());
    MYSCREENLOG("GetClass: %s", *TankCDO->GetClass()->GetName());
    MYSCREENLOG("GetName: %s", *TankCDO->GetName());

---

<br>

## 8. StaticClass(), GetClass(), GetName()

### StaticClass()

StaticClass()는 코드에 지정했거나 포인터에 선언된 클래스의 정보를 가져옵니다.

    AMarin::StaticClass();
    ATank::StaticClass();

TankCDO의 선언 타입이 const AMarin*이라면 다음 표현은 AMarin 클래스 정보를 가져옵니다.

    TankCDO->StaticClass()->GetName(); // Marin

StaticClass()는 정적 함수이므로 객체가 실제로 어떤 자식 클래스인지에 따라 바뀌지 않습니다.

### GetClass()

GetClass()는 실행 중인 객체가 실제로 어떤 클래스인지 가져옵니다.

    TankCDO->GetClass()->GetName(); // Tank

이번에는 실제 객체가 ATank의 CDO이므로 Tank가 출력됩니다.

### GetName()

GetName()은 클래스 이름이 아니라 객체 인스턴스 이름을 반환합니다.

    TankCDO->GetName(); // Default__Tank처럼 표시될 수 있음

Default__Tank와 같은 값은 이상한 결과가 아닙니다. TankCDO가 ATank의 CDO이기 때문에 CDO에 붙은 이름이 출력된 것입니다.

| 표현식 | 확인하는 정보 | 이번 실습의 결과 |
|---|---|---|
| TankCDO->StaticClass()->GetName() | 포인터 선언 타입인 AMarin의 클래스명 | Marin |
| TankCDO->GetClass()->GetName() | 실제 객체의 클래스명 | Tank |
| TankCDO->GetName() | 객체 인스턴스명 | Default__Tank 형태 |

![클래스 타입 테스트 결과](assets/2027-11-30/05_ClassType_TestResults.webp)

---

<br>

## 9. IsA와 정확한 클래스 비교

### IsA(): 부모 클래스까지 검사

    if (Tank->IsA(AMarin::StaticClass()))
    {
        MYSCREENLOG("Tank->IsA(AMarin::StaticClass())");
    }

    if (Tank->IsA(ATank::StaticClass()))
    {
        MYSCREENLOG("Tank->IsA(ATank::StaticClass())");
    }

    if (Tank->IsA(AActor::StaticClass()))
    {
        MYSCREENLOG("Tank->IsA(AActor::StaticClass())");
    }

    if (Tank->IsA(APawn::StaticClass()))
    {
        MYSCREENLOG("Tank->IsA(APawn::StaticClass())");
    }

ATank이 AMarin을 상속하고 AMarin이 APawn을 상속한다면, IsA()는 ATank 자신과 모든 부모 클래스에 대해 참을 반환합니다.

- IsA(ATank::StaticClass()) → 참
- IsA(AMarin::StaticClass()) → 참
- IsA(APawn::StaticClass()) → 참
- IsA(AActor::StaticClass()) → 참

### GetClass() == ...: 정확히 같은 클래스인지 검사

    if (Tank->GetClass() == ATank::StaticClass())
    {
        MYSCREENLOG("Tank->GetClass() == ATank::StaticClass()");
    }

    if (Tank->GetClass() == AMarin::StaticClass())
    {
        MYSCREENLOG("Tank->GetClass() == AMarin::StaticClass()");
    }

실제 객체의 클래스가 ATank이라면 ATank과의 비교만 참입니다.

- GetClass() == ATank::StaticClass() → 참
- GetClass() == AMarin::StaticClass() → 거짓
- GetClass() == AActor::StaticClass() → 거짓

| 방법 | 부모 클래스도 인정하나요? | ATank 객체를 AMarin으로 판단하나요? |
|---|---:|---:|
| IsA(AMarin::StaticClass()) | 예 | 예 |
| GetClass() == AMarin::StaticClass() | 아니요 | 아니요 |

ATank과 정확히 같은 클래스만 처리하려면 GetClass() 비교를 사용합니다. ATank의 하위 클래스도 포함하려면 IsA()를 사용합니다.

![IsA와 정확한 클래스 비교 결과](assets/2027-11-30/05_ClassType_TestResults.webp)

---

<br>

## 10. TestClass 함수 선언과 정의

헤더에 함수를 선언했다면 .cpp 파일에 같은 함수의 정의를 작성해야 합니다.

헤더 파일:

    UFUNCTION(CallInEditor, Category = "Call")
    void TestClass();

소스 파일:

    void AMarin::TestClass()
    {
        UE_LOG(LogTemp, Warning, TEXT("TestClass 호출됨"));
    }

함수 이름, 매개변수, 소속 클래스가 선언과 정의에서 일치해야 합니다. 예를 들어 헤더는 매개변수 없는 void TestClass()인데, .cpp에서 void TestClass(UWorld* World)로 작성하면 서로 다른 함수가 됩니다. 클래스 밖의 멤버 함수 정의에는 AMarin::도 붙여야 합니다.

![TestClass 링커 오류](assets/2027-11-30/06_TestClass_LinkError.webp)

이전 오류에서 링커가 AMarin::TestClass()를 찾지 못했다고 표시한 이유는 선언과 정의가 일치하지 않았기 때문입니다. LNK2019는 함수 구현을 찾지 못했다는 오류이고, LNK1120은 해결되지 않은 외부 기호가 남았다는 후속 오류입니다.

---

<br>

## 11. 언리얼 C++ 빌드 흐름

언리얼은 UCLASS, UFUNCTION, UPROPERTY 같은 매크로가 있는 코드를 처리하기 위해 Unreal Header Tool(UHT)을 사용합니다.

![Unreal 빌드 흐름](assets/2027-11-30/07_Unreal_Build_Flow.webp)

    C++ 헤더 파일
        ↓
    Unreal Header Tool (UHT)
        ↓
    .generated.h 생성
        ↓
    C++ 컴파일러
        ↓
    실행 파일 또는 게임 바이너리

UHT가 언리얼 매크로를 분석하고 리플렉션 관련 코드를 생성합니다. 이후 C++ 컴파일러가 원래 코드와 생성된 코드를 함께 컴파일합니다.

---

<br>

## 헷갈린 점과 해결 과정

### 1. CameraActor를 Player 0으로 설정했는데 다른 카메라가 보일 수 있는 이유

처음에는 Auto Player Activation을 Player 0으로 설정하면 플레이 중 계속 그 카메라만 사용한다고 생각했습니다.

Auto Player Activation은 시작 시 해당 플레이어의 카메라로 자동 활성화하는 설정입니다. 이후 플레이어 캐릭터나 다른 블루프린트가 뷰 타깃을 변경하면 화면에 다른 카메라가 보일 수 있습니다.

원하는 카메라가 유지되지 않으면 PlayerController의 Set View Target with Blend 호출 여부를 확인합니다.

### 2. check가 실패하면 무조건 다시 빌드해야 하는지

check가 실패하면 실행이 중단될 수 있어서, 크래시한 뒤에는 항상 다시 빌드해야 한다고 생각했습니다.

크래시 자체가 재빌드를 요구하는 것은 아닙니다. 코드를 수정했을 때만 변경 사항 적용을 위해 다시 빌드합니다. ensure는 보통 실행을 계속하지만, 이 역시 코드 수정 여부에 따라 빌드가 필요합니다.

### 3. CDO와 일반 객체가 같은 객체인지

CDO가 기본값을 보관하므로 모든 인스턴스가 CDO 하나를 공유한다고 생각하기 쉬웠습니다.

CDO는 클래스별 기본 객체이고, 월드에 생성된 각 인스턴스는 별도의 객체입니다. 새 인스턴스는 CDO의 기본값을 바탕으로 초기화됩니다. GetDefault<ATank>()는 월드에 놓인 액터가 아니라 ATank의 CDO를 반환합니다.

### 4. GetName()에서 Default__Tank가 나온 이유

GetName()은 클래스 이름을 돌려주는 함수라고 생각했지만, Default__Tank처럼 예상하지 못한 값이 나왔습니다.

GetName()은 클래스명이 아니라 해당 객체의 이름을 반환합니다. 이번 코드에서 Tank는 GetDefault<ATank>()로 가져온 CDO이므로 CDO 이름이 나온 것입니다. 클래스 이름을 확인하려면 GetClass()->GetName()을 사용합니다.

### 5. StaticClass()는 Marin인데 GetClass()는 Tank인 이유

Tank라는 객체를 가져왔으니 두 함수 모두 Tank를 반환할 것이라고 생각했습니다.

변수는 const AMarin* 타입이고 실제 객체는 ATank의 CDO입니다. StaticClass()는 선언된 타입인 AMarin 기준으로 클래스 정보를 가져오며, GetClass()는 실제 객체를 확인해 ATank을 반환합니다.

- StaticClass() → 변수에 선언된 클래스 기준
- GetClass() → 실제 객체의 클래스 기준

### 6. IsA()와 GetClass() 비교의 차이

ATank이 AMarin을 상속하므로 두 비교 방법이 모두 참일 것이라고 생각했습니다.

IsA()는 부모 클래스도 포함해 확인합니다. GetClass() == AMarin::StaticClass()는 실제 클래스가 AMarin과 정확히 같은지 확인하므로, 실제 클래스가 ATank이면 거짓입니다.

- 상속 계열인지 확인: IsA()
- 정확히 같은 클래스인지 확인: GetClass() == Class::StaticClass()

### 7. TestClass 함수가 선언됐는데 링커 오류가 난 이유

헤더에 TestClass()를 선언했는데도 LNK2019 오류가 발생했습니다.

헤더 선언과 .cpp 정의의 함수 모양이 달랐거나, 정의에 AMarin::이 빠지면 선언된 AMarin 멤버 함수의 구현으로 연결되지 않습니다. 함수명과 매개변수를 똑같이 맞추고, 클래스 밖 정의에는 AMarin::을 붙여 해결합니다.

---

<br>

## 오늘 배운 내용 정리

1. Auto Player Activation은 지정한 플레이어가 카메라를 시작 시 사용하도록 자동 활성화하는 설정입니다.
2. check는 조건 실패 시 실행을 중단하고, ensure는 오류를 기록한 뒤 보통 실행을 이어갑니다.
3. CDO는 클래스의 기본값을 보관하는 기본 객체이며, 각 인스턴스는 별도로 생성됩니다.
4. 커스텀 로그 매크로로 Output Log와 게임 화면에 로그를 출력할 수 있습니다.
5. GameInstance의 생성자, Init(), Shutdown() 로그로 초기화 및 종료 흐름을 확인할 수 있습니다.
6. GetDefault<ATank>()는 월드 액터가 아니라 ATank의 CDO를 반환합니다.
7. StaticClass()는 선언된 타입 기준, GetClass()는 실제 객체 기준으로 클래스 정보를 반환합니다.
8. GetName()은 클래스명이 아니라 객체 인스턴스 이름을 반환합니다.
9. IsA()는 부모 클래스까지 확인하고, GetClass() 비교는 정확히 같은 클래스인지 확인합니다.
10. 헤더의 함수 선언과 .cpp의 정의는 이름, 매개변수, 클래스 소속이 일치해야 합니다.

### 한 문장 요약

> StaticClass()는 선언된 타입, GetClass()는 실제 객체 타입, GetName()은 객체 이름을 확인합니다. 상속까지 검사할 때는 IsA()를 사용합니다.
