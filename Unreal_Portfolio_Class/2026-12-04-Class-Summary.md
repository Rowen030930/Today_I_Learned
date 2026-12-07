# TIL: 언리얼 문자열과 컨테이너

<br>

## 1. 언리얼 문자열의 종류

언리얼에서는 문자열을 용도에 따라 주로 `FString`, `FName`, `FText`로 구분해서 사용한다.

| 자료형 | 주된 용도 | 특징 |
|---|---|---|
| `FString` | 문자열을 저장하고 검색·수정 | 일반적인 문자열 작업에 적합 |
| `FName` | 오브젝트 이름, 식별자, 본 이름 | 이름 비교와 조회에 효율적이며 대소문자를 구분하지 않음 |
| `FText` | 화면에 표시할 사용자용 문장 | 현지화(다국어 지원)에 적합 |

<br>

## 2. 문자열 인코딩과 `TEXT()`

문자열 인코딩은 문자를 컴퓨터가 저장하는 방식이다. ASCII, ANSI, EUC-KR, UTF-8 등 여러 인코딩이 있으며, 소스 파일 인코딩과 프로그램 내부 문자열 표현은 서로 다른 개념이다.

언리얼은 문자열 리터럴을 `TCHAR` 형식으로 다루며, `TEXT()` 매크로를 사용하면 문자열 리터럴을 언리얼에서 사용하는 문자 형식에 맞춰 작성할 수 있다.

```cpp
FString Message = TEXT("Hello, Unreal!");
UE_LOG(LogTemp, Log, TEXT("메시지: %s"), *Message);
```

문자열 리터럴에는 `TEXT()`를 사용하는 습관을 들이는 것이 좋다. `TEXT()` 없이 작성한 일반 문자열 리터럴은 ANSI 문자열로 처리될 수 있어 문자 변환이 필요하거나 일부 문자가 올바르게 처리되지 않을 수 있다.

C++ 소스 파일은 UTF-8로 저장하는 것이 한글 주석이나 문자열을 다룰 때 도움이 된다. 파일 인코딩과 `TEXT()`의 역할은 서로 다르다.

<br>

## 3. 이미지 속 `TCHAR`와 `FString` 코드

`TCHAR`는 언리얼의 문자 자료형이다. `TCHAR` 배열을 직접 사용할 수도 있고, 문자열을 편하게 다루기 위해 `FString`을 사용할 수도 있다.

```cpp
UE_LOG(LogTemp, Log, TEXT("헬로, 언리얼!"));

TCHAR ArrayOfTChar[] = TEXT("Hello, Unreal!");

// TCHAR 배열을 FString으로 복사
FString String0 = ArrayOfTChar;

// FString 생성
FString String1 = FString(TEXT("Hello, Unreal!"));

// String0과 String1에는 같은 문자열이 들어 있다.
UE_LOG(LogTemp, Log, TEXT("String1: %s"), *String1);

// FString에서 TCHAR 포인터를 얻는 방법
const TCHAR* PtrToTChar = *String1;

// 내부 문자 배열의 데이터 포인터를 얻는 방법
TCHAR* RawPtrToTChar = String1.GetCharArray().GetData();
```

`UE_LOG`의 `%s` 자리에 `FString`을 넣을 때는 보통 `*String1`처럼 `*` 연산자를 붙인다. 이 연산자는 `FString`의 문자 데이터에 접근할 수 있는 `TCHAR*` 포인터를 반환한다.

`GetCharArray().GetData()`로 얻은 포인터는 문자열 내부 데이터에 직접 접근한다. 문자열을 수정하거나 재할당하면 포인터가 더 이상 유효하지 않을 수 있으므로, 특별한 이유가 없다면 일반적인 `FString` 함수를 사용하는 편이 안전하다.

### 문자열 검색과 일부 추출

`Contains()`로 문자열에 특정 단어가 있는지 확인하고, `Find()`로 그 단어의 위치를 찾을 수 있다. `Mid()`는 지정한 위치부터 문자열 끝까지를 잘라낸다.

```cpp
if (String1.Contains(TEXT("unreal"), ESearchCase::IgnoreCase))
{
    const int32 Index =
        String1.Find(TEXT("unreal"), ESearchCase::IgnoreCase);

    if (Index != INDEX_NONE)
    {
        const FString FoundedString = String1.Mid(Index);

        UE_LOG(
            LogTemp,
            Log,
            TEXT("Founded string: %s"),
            *FoundedString
        );
    }
}
```

`ESearchCase::IgnoreCase`를 사용하면 대소문자를 구분하지 않고 검색한다. `Find()`는 찾지 못하면 `INDEX_NONE`을 반환한다.

<br>

## 4. `FName`

`FName`은 오브젝트 이름, 식별자, 본 이름처럼 자주 비교하거나 조회하는 이름에 적합하다.

언리얼은 고유한 이름을 전역 이름 테이블에서 관리한다. `FName`은 이 테이블의 이름을 빠르게 찾을 수 있도록 인덱스 등의 정보를 보관한다. 따라서 매번 긴 문자열을 직접 비교하는 것보다 이름 비교와 조회에 효율적이다.

예를 들어 스켈레탈 메시에서 `"pelvis"`라는 소켓을 조회할 때 사용할 수 있다.

```cpp
// Tick이 호출될 때마다 FName을 만들고 이름을 조회한다.
void AMyActor::Tick(float DeltaTime)
{
    const FName SocketName(TEXT("pelvis"));
    const FVector SocketLocation = Mesh->GetSocketLocation(SocketName);
}
```

같은 이름을 반복해서 사용할 때는 `static` 지역 변수를 사용할 수 있다. 이 변수는 처음 초기화된 뒤 계속 유지된다.

```cpp
void AMyActor::Tick(float DeltaTime)
{
    static const FName SocketName(TEXT("pelvis"));

    const FVector SocketLocation = Mesh->GetSocketLocation(SocketName);
}
```

`static`을 사용하면 매번 같은 이름을 다시 구성하는 일을 줄일 수 있다. 다만 `FName` 자체도 이름 테이블과 해시 시스템을 사용하므로, 핵심은 반복해서 사용할 이름을 명확하게 재사용하는 것이다.

<br>

## 5. `FText`

`FText`는 플레이어에게 보여줄 문장이나 UI 텍스트에 사용하는 자료형이다. 현지화 시스템과 연결할 수 있어 게임에서 여러 언어를 지원할 때 적합하다.

`FText`가 문자열을 자동 번역하는 것은 아니다. 번역문을 등록하고 현지화 데이터를 준비한 뒤, 현지화 빌드와 설정을 통해 언어별 텍스트를 제공한다.

```cpp
// 코드에 표시용 텍스트를 작성하는 예시
FText DisplayName = NSLOCTEXT(
    "Item",
    "HealthPotionName",
    "체력 물약"
);
```

`NSLOCTEXT`의 namespace와 key는 현지화 시스템이 텍스트를 식별하는 데 사용된다. 큰 프로젝트에서는 문자열 테이블을 사용하는 방법도 있다.

<br>

## 6. 게임 데이터에서 문자열 자료형 선택하기

아이템 ID처럼 비교와 식별에 사용하는 값은 `FName`, 화면에 표시할 이름과 설명은 `FText`, 경로처럼 문자열 조작이 필요한 값은 `FString`을 사용할 수 있다.

```cpp
USTRUCT()
struct FItemData
{
    GENERATED_BODY()

    UPROPERTY()
    FName ItemId;

    UPROPERTY()
    FString IconPath;

    UPROPERTY()
    FText ItemName;

    UPROPERTY()
    FText Description;
};
```

- `ItemId`: 아이템을 구분하는 식별자
- `IconPath`: 아이콘 경로처럼 문자열로 다룰 값
- `ItemName`: 플레이어에게 표시할 아이템 이름
- `Description`: 플레이어에게 표시할 설명

`FString`에서 `FName`이나 `FText`로 변환할 수 있지만, 변환한 문자열이 자동으로 현지화되는 것은 아니다. 특히 현지화가 필요한 화면 문장은 처음부터 `FText`와 현지화 데이터를 사용하는 것이 좋다.

<br>

## 7. 언리얼 컨테이너 라이브러리

언리얼은 `TArray`, `TSet`, `TMap` 같은 컨테이너를 제공한다. C++ 표준 라이브러리(STL)도 사용할 수 있지만, 언리얼의 리플렉션·에디터·엔진 API와 함께 사용할 데이터에는 언리얼 컨테이너가 잘 맞는 경우가 많다.

| 컨테이너 | 용도 | 주요 특징 |
|---|---|---|
| `TArray` | 순서가 있는 배열 | 인덱스로 접근, 원소 순서 유지 |
| `TSet` | 중복 없는 값 모음 | 값의 존재 여부 확인에 적합 |
| `TMap` | 키와 값의 쌍 | 키로 값을 조회, 키는 중복될 수 없음 |

`TSet`과 `TMap`은 해시를 사용하는 컨테이너다. 일반적으로 검색과 삽입은 평균적으로 빠르지만, 원소의 순서를 유지하는 용도로 사용하지 않는다.

### `TArray`: `Add()`와 `Emplace()`

`Add()`는 이미 만들어진 원소를 배열에 추가할 때 자주 사용한다. `Emplace()`는 생성자에 전달할 인자를 직접 넘겨 배열 안에서 원소를 만들 때 유용하다.

```cpp
TArray<FString> Names;

// 임시 FString을 만들어 추가
Names.Add(TEXT("Slime"));

// 배열 안에서 FString을 직접 생성
Names.Emplace(TEXT("Dragon"));
```

사용자 정의 자료형에서도 생성자 인자를 직접 넘길 수 있다.

```cpp
struct FMyMonster
{
    FString Name;
    int32 Level;

    FMyMonster(const FString& InName, int32 InLevel)
        : Name(InName), Level(InLevel)
    {
    }
};

TArray<FMyMonster> MonsterArray;

// 이미 만든 객체를 추가
FMyMonster MyMonster(TEXT("Slime"), 1);
MonsterArray.Add(MyMonster);

// 생성자 인자를 넘겨 배열 안에서 직접 생성
MonsterArray.Emplace(TEXT("Dragon"), 50);
```

이미 만들어 둔 객체를 `Emplace(MyMonster)`처럼 전달하는 경우에는 생성자 인자를 직접 전달하는 장점이 크게 드러나지 않는다. `Emplace()`의 장점은 원소를 만들 생성자 인자를 바로 전달할 때 잘 나타난다.

<br>

## 8. `TArray`의 시간 복잡도

일반적인 동적 배열의 특성을 기준으로 보면 다음과 같이 정리할 수 있다.

- 인덱스로 원소에 접근: `O(1)`
- 배열 끝에 원소 추가: 평균적으로 `O(1)`
- 배열 중간에 원소 삽입 또는 삭제: 뒤의 원소들을 이동해야 하므로 `O(N)`
- 전체 원소 순회: `O(N)`

배열의 크기가 커져 메모리를 다시 확보해야 하는 경우에는 원소 이동이 발생할 수 있다. 따라서 원소를 많이 추가할 것이 예상되면 필요한 크기를 미리 예약하는 `Reserve()`를 고려할 수 있다.

<br>

## 9. 게임 모드 클래스 예시

아래 코드는 `AGameModeBase`를 상속하는 `ARPGGameModeBase`의 선언 예시다.

```cpp
// Copyright Epic Games, Inc. All Rights Reserved.

#pragma once

#include "ActionRPG.h"
#include "GameFramework/GameModeBase.h"
#include "RPGGameModeBase.generated.h"

/** 게임 모드의 기본 클래스로 블루프린트에서 확장하여 사용 */
UCLASS()
class ACTIONRPG_API ARPGGameModeBase : public AGameModeBase
{
    GENERATED_BODY()

public:
    /** 생성자 */
    ARPGGameModeBase();

    /**
     * 레벨을 초기 상태로 재설정
     * 일반적인 게임 플레이에서는 호출되지 않으며 자동화 테스트 등
     * 개발 과정의 편의성을 위해 재정의한 함수
     * 기본 ResetLevel 함수가 ActionRPG의 게임 구조에 적합하지 않아
     * 프로젝트에 맞게 동작하도록 재정의함
     */
    virtual void ResetLevel() override;

    /** GameOver() 호출 여부를 반환 */
    virtual bool HasMatchEnded() const override;

    /** 플레이어 사망, 제한 시간 초과, 게임 종료 시 호출 */
    UFUNCTION(BlueprintCallable, Category=Game)
    virtual void GameOver();

protected:
    /** 블루프린트에서 구현하는 게임 재시작 이벤트 */
    UFUNCTION(
        BlueprintImplementableEvent,
        Category=Game,
        meta=(DisplayName="DoRestart", ScriptName="DoRestart")
    )
    void K2_DoRestart();

    /** 블루프린트에서 구현하는 게임 종료 이벤트 */
    UFUNCTION(
        BlueprintImplementableEvent,
        Category=Game,
        meta=(DisplayName="OnGameOver", ScriptName="OnGameOver")
    )
    void K2_OnGameOver();

    /** 게임 종료 여부를 저장하는 1비트 비트 필드 */
    UPROPERTY(BlueprintReadOnly, Category=Game)
    uint32 bGameOver : 1;
};
```

- `UCLASS()`는 언리얼 리플렉션 시스템이 클래스를 인식하도록 한다.
- `GENERATED_BODY()`는 언리얼 코드 생성에 필요한 선언을 추가한다.
- `UFUNCTION()`은 함수를 블루프린트에서 호출하거나 구현할 수 있도록 지정한다.
- `UPROPERTY()`는 변수를 언리얼의 리플렉션 시스템에 등록한다.
- `BlueprintImplementableEvent` 함수는 C++에서 선언하고 블루프린트에서 구현할 수 있다.
- `uint32 bGameOver : 1`은 1비트 크기의 비트 필드다.

<br>

## 헷갈린 점과 해결 과정

1. **`TEXT()`와 UTF-8의 차이**

   처음에는 `TEXT()`가 소스 파일을 UTF-8로 바꾸는 기능이라고 생각했다. 둘은 역할이 다르다.

   - UTF-8은 C++ 소스 파일을 저장하는 인코딩이다.
   - `TEXT()`는 문자열 리터럴을 언리얼의 `TCHAR` 형식으로 처리하도록 돕는 매크로다.

   따라서 한글이 깨지지 않도록 소스 파일은 UTF-8로 저장하고, 코드의 문자열 리터럴에는 `TEXT()`를 사용한다.

2. **`FString`, `FName`, `FText`의 차이**

   세 자료형 모두 문자열처럼 보여서 헷갈렸지만, 사용하는 목적이 다르다.

   - `FString`: 문자열을 검색하거나 수정할 때 사용한다.
   - `FName`: 오브젝트 이름이나 ID처럼 자주 비교하는 이름에 사용한다.
   - `FText`: UI에 표시하고 현지화할 텍스트에 사용한다.

   그래서 아이템 ID에는 `FName`, 아이템 이름과 설명에는 `FText`, 문자열 조작이 필요한 경로에는 `FString`을 사용한다.

3. **`FName`에 `static`을 사용하는 이유**

   `FName`은 전역 이름 테이블을 통해 이름을 관리한다. 같은 이름을 반복해서 사용할 때 `static` 지역 변수로 만들어 재사용하면 매번 다시 선언하는 일을 줄일 수 있다.

   ```cpp
   void AMyActor::Tick(float DeltaTime)
   {
       static const FName SocketName(TEXT("pelvis"));
       Mesh->GetSocketLocation(SocketName);
   }

4. **`FString` 앞에 `*`를 붙이는 이유**

   `UE_LOG`의 `%s`에는 `FString` 객체 자체가 아니라 문자열 데이터의 포인터가 필요하다. `*String1`은 `FString`의 `TCHAR*` 문자 데이터에 접근하게 해 준다.

   ```
   UE_LOG(LogTemp, Log, TEXT("String1: %s"), *String1);
   ```

5. **`TArray`의 `Add()`와 `Emplace()` 차이**

   둘 다 배열에 원소를 추가하지만, 원소를 만드는 방식이 다르다.

   - 이미 만든 객체를 추가할 때는 `Add()`를 사용한다.
   - 생성자에 전달할 인자를 넘겨 배열 안에서 원소를 만들 때는 `Emplace()`를 사용할 수 있다.

   ```
   FMyMonster Monster(TEXT("Slime"), 1);
   MonsterArray.Add(Monster);

   MonsterArray.Emplace(TEXT("Dragon"), 50);
   ```

6. **`TArray`의 시간 복잡도**

   배열은 인덱스로 원소를 찾는 것은 빠르지만, 중간에 원소를 추가하거나 삭제하면 뒤의 원소들을 이동해야 한다.

   - 인덱스 접근: `O(1)`
   - 배열 끝에 추가: 평균 `O(1)`
   - 중간 삽입·삭제: `O(N)`

   따라서 순서와 인덱스 접근이 중요할 때는 `TArray`를 사용하고, 중복 없는 값이나 키로 빠르게 찾는 자료가 필요할 때는 `TSet`이나 `TMap`을 고려한다.

<br>

## 정리

언리얼 문자열은 용도에 따라 자료형을 선택해야 한다. 문자열을 검색하고 수정할 때는 `FString`, 이름을 식별하거나 자주 비교할 때는 `FName`, 플레이어에게 보여주고 현지화할 텍스트에는 `FText`를 사용한다.

문자열 리터럴에는 `TEXT()`를 사용하는 것이 좋고, 배열 데이터를 저장하고 검색할 때는 목적에 맞춰 `TArray`, `TSet`, `TMap`을 선택한다.

<br>

## 참고 자료

- [언리얼 엔진 문자열 처리](https://dev.epicgames.com/documentation/unreal-engine/string-handling-in-unreal-engine)
- [언리얼 엔진 문자 인코딩](https://dev.epicgames.com/documentation/unreal-engine/character-encoding-in-unreal-engine)
- [언리얼 엔진 배열 컨테이너](https://dev.epicgames.com/documentation/unreal-engine/array-containers-in-unreal-engine)
- [언리얼 엔진 집합 컨테이너](https://dev.epicgames.com/documentation/unreal-engine/set-containers-in-unreal-engine)
- [언리얼 엔진 맵 컨테이너](https://dev.epicgames.com/documentation/unreal-engine/map-containers-in-unreal-engine)
