# TIL - C++ 함수의 반환문, 기본 인자, 함수 오버로딩

<br>

## 1. 오늘 배운 내용

- `return` 문을 이용한 값 반환과 함수 종료
- `void` 함수의 특징
- 기본 인자(Default Parameter) 사용법
- 기본 인자를 선언할 때 지켜야 하는 규칙
- 함수 오버로딩(Function Overloading)의 개념
- 컴파일러가 함수를 구분하는 기준
- 헷갈렸던 부분과 해결 과정

---

<br>

## 2. 반환문(Return Statement)

`return`은 함수의 실행을 종료하고 호출한 곳으로 값을 돌려주는 역할을 한다.

### 기본 예제

```cpp
int Add(int A, int B)
{
    return A + B;
}

int main()
{
    int Result = Add(10, 20);

    std::cout << Result << std::endl;

    return 0;
}
```

### 실행 결과

```text
30
```

### 동작 과정

1. `Add(10, 20)` 함수를 호출한다.
2. 매개변수 `A`에 10, `B`에 20이 전달된다.
3. `A + B`를 계산한다.
4. `return`을 통해 30을 반환한다.
5. 반환된 값이 `Result`에 저장된다.

### 반환형

함수 이름 앞에는 반환할 값의 자료형을 작성한다.

```cpp
int GetNumber()
{
    return 10;
}

double GetRate()
{
    return 3.14;
}
```

| 반환형 | 설명 |
| --- | --- |
| `int` | 정수 반환 |
| `float` | 실수 반환 |
| `double` | 실수 반환 |
| `bool` | 참 또는 거짓 반환 |
| `void` | 반환값 없음 |

---

<br>

## 3. return을 만나면 함수가 종료된다

`return`은 함수의 마지막에 자주 작성하지만 함수 내부의 다른 위치에서도 사용할 수 있다.

```cpp
int CheckNumber(int Number)
{
    if (Number < 0)
    {
        return 0;
    }

    return Number;
}
```

```cpp
CheckNumber(-5); // 0 반환
CheckNumber(10); // 10 반환
```

### 주의할 점

```cpp
int Test()
{
    return 10;

    std::cout << "Hello" << std::endl;
}
```

`return 10;`을 실행하면 함수가 종료되므로 아래의 출력문은 실행되지 않는다.

### void 함수에서도 return 사용 가능

```cpp
void PrintNumber(int Number)
{
    if (Number < 0)
    {
        return;
    }

    std::cout << Number << std::endl;
}
```

`void` 함수에서도 `return;`을 사용해 함수를 중간에 종료할 수 있다.

---

<br>

## 4. 기본 인자(Default Parameter)

함수를 호출할 때 인자를 생략하면 미리 지정한 기본값을 사용하는 기능이다.

### 기본 인자가 없는 경우

```cpp
int Add(int A, int B)
{
    return A + B;
}

Add(10, 20); // 정상
Add(10);     // 컴파일 오류
```

### 기본 인자가 있는 경우

```cpp
int Add(int A, int B = 5)
{
    return A + B;
}

Add(10, 20); // 30
Add(10);     // 15
```

두 번째 인자를 전달하지 않으면 `B`는 기본값인 5를 사용한다.

### 기본 인자를 사용하는 이유

- 자주 사용하는 값을 반복해서 작성하지 않아도 된다.
- 필요한 경우에만 다른 값을 전달할 수 있다.
- 함수 호출 코드가 간결해진다.

---

<br>

## 5. 기본 인자 예제

상품 가격에 세금과 배송비를 적용하는 함수를 만들어 보았다.

```cpp
double CalcCost(
    double BaseCost,
    double TaxRate = 0.06,
    double ShippingCost = 3500.0)
{
    return BaseCost * (1.0 + TaxRate) + ShippingCost;
}
```

### 모든 인자를 전달하는 경우

```cpp
CalcCost(10000.0, 0.1, 4500.0);
```

| 매개변수 | 적용값 |
| --- | --- |
| BaseCost | 10000.0 |
| TaxRate | 0.1 |
| ShippingCost | 4500.0 |

계산 결과는 15500이다.

### 일부 인자만 전달하는 경우

```cpp
CalcCost(10000.0, 0.1);
```

| 매개변수 | 적용값 |
| --- | --- |
| BaseCost | 10000.0 |
| TaxRate | 0.1 |
| ShippingCost | 3500.0 |

배송비를 전달하지 않았으므로 기본값을 사용한다.

### 첫 번째 인자만 전달하는 경우

```cpp
CalcCost(10000.0);
```

| 매개변수 | 적용값 |
| --- | --- |
| BaseCost | 10000.0 |
| TaxRate | 0.06 |
| ShippingCost | 3500.0 |

계산 결과는 14100이다.

---

<br>

## 6. 기본 인자는 오른쪽부터 설정한다

일반적인 함수 선언에서 기본 인자는 오른쪽 매개변수부터 지정해야 한다.

### 올바른 코드

```cpp
void Test(int A, int B = 10, int C = 20);
```

```cpp
Test(1);         // A=1, B=10, C=20
Test(1, 2);      // A=1, B=2, C=20
Test(1, 2, 3);   // A=1, B=2, C=3
```

### 잘못된 코드

```cpp
void Test(int A = 10, int B, int C = 20);
```

`A`에는 기본값이 있지만 그 뒤에 있는 `B`에는 기본값이 없어 컴파일 오류가 발생한다.

### 오른쪽부터 설정해야 하는 이유

```cpp
void Test(int A, int B = 10, int C = 20);

Test(1, 2);
```

전달한 인자는 왼쪽부터 순서대로 대응한다.

- `A`는 1
- `B`는 2
- `C`는 기본값 20

일반적인 함수 호출에서는 중간 인자만 건너뛰고 뒤쪽 인자에 값을 전달할 수 없다.

---

<br>

## 7. 함수 선언과 기본 인자

함수의 선언과 정의를 분리하는 경우 기본값은 보통 함수 선언에 작성한다.

```cpp
#include <iostream>

// 함수 선언
int Add(int A, int B = 5);

int main()
{
    std::cout << Add(10) << std::endl;
    std::cout << Add(10, 20) << std::endl;

    return 0;
}

// 함수 정의
int Add(int A, int B)
{
    return A + B;
}
```

### 실행 결과

```text
15
30
```

### 주의할 점

같은 범위에서 이미 지정한 기본값을 다시 지정하면 오류가 발생한다.

```cpp
int Add(int A, int B = 5);

int Add(int A, int B = 5)
{
    return A + B;
}
```

위 코드는 기본값을 중복 지정했기 때문에 컴파일 오류가 발생한다.

### 올바른 작성 방법

```cpp
int Add(int A, int B = 5);

int Add(int A, int B)
{
    return A + B;
}
```

함수 선언이 따로 없는 경우에는 함수 정의에 기본값을 지정할 수도 있다.

---

<br>

## 8. 함수 오버로딩(Function Overloading)

함수 오버로딩은 같은 이름을 가진 함수를 여러 개 정의하는 기능이다.

각 함수는 매개변수의 개수나 자료형 등이 달라야 한다.

### 매개변수 자료형이 다른 경우

```cpp
int AddNumber(int A, int B)
{
    return A + B;
}

double AddNumber(double A, double B)
{
    return A + B;
}
```

```cpp
AddNumber(10, 20);
AddNumber(10.12, 20.23);
```

### 동작 과정

```cpp
AddNumber(10, 20);
```

정수 인자를 전달했으므로 `int` 매개변수를 받는 함수를 선택한다.

```cpp
AddNumber(10.12, 20.23);
```

실수 리터럴은 기본적으로 `double` 자료형이므로 `double` 매개변수를 받는 함수를 선택한다.

### 매개변수 개수가 다른 경우

```cpp
int Add(int A, int B)
{
    return A + B;
}

int Add(int A, int B, int C)
{
    return A + B + C;
}
```

```cpp
Add(10, 20);     // 30
Add(10, 20, 30); // 60
```

컴파일러는 전달된 인자에 맞는 함수를 선택한다.

---

<br>

## 9. 함수 오버로딩의 구분 기준

| 구분 기준 | 오버로딩 가능 여부 |
| --- | --- |
| 매개변수 개수가 다름 | 가능 |
| 매개변수 자료형이 다름 | 가능 |
| 매개변수 자료형의 순서가 다름 | 가능 |
| 반환형만 다름 | 불가능 |
| 매개변수 이름만 다름 | 불가능 |

### 반환형만 다른 경우

```cpp
int GetValue()
{
    return 10;
}

double GetValue()
{
    return 10.5;
}
```

위 코드는 컴파일 오류가 발생한다.

함수 이름과 매개변수가 동일하므로 반환형만으로는 일반적인 함수 호출에서 오버로딩을 구분할 수 없다.

### 매개변수 이름만 다른 경우

```cpp
int Add(int A, int B)
{
    return A + B;
}

int Add(int X, int Y)
{
    return X + Y;
}
```

매개변수 이름이 달라도 자료형과 개수가 같으므로 같은 함수로 판단한다.

---

<br>

## 10. 기본 인자와 오버로딩을 함께 사용할 때

기본 인자를 사용하면 여러 함수가 같은 호출에 대응하여 모호성이 발생할 수 있다.

```cpp
void Print(int A)
{
    std::cout << A << std::endl;
}

void Print(int A, int B = 10)
{
    std::cout << A + B << std::endl;
}
```

```cpp
Print(5); // 컴파일 오류
```

### 오류가 발생하는 이유

`Print(5)`를 호출하면 두 함수가 모두 호출 가능한 후보가 된다.

- `Print(int A)`
- `Print(int A, int B = 10)`

컴파일러가 어느 함수를 선택해야 할지 결정할 수 없어 모호성 오류가 발생한다.

### 해결 방법

```cpp
void Print(int A)
{
    std::cout << A << std::endl;
}

void Print(int A, int B)
{
    std::cout << A + B << std::endl;
}
```

```cpp
Print(5);
Print(5, 10);
```

두 번째 함수의 기본 인자를 제거하여 호출이 명확하게 구분되도록 했다.

---

<br>

## 11. 헷갈렸던 점과 해결 과정

### 1) return을 함수 마지막에만 작성해야 할까?

처음에는 `return`을 함수 마지막에만 작성할 수 있다고 생각했다.

하지만 조건문 안에서도 `return`을 사용할 수 있다는 것을 배웠다.

```cpp
int GetPositiveNumber(int Number)
{
    if (Number < 0)
    {
        return 0;
    }

    return Number;
}
```

`return`을 만나면 함수가 즉시 종료된다는 점을 이해했다.

### 2) 기본값이 있는 매개변수는 아무 위치에나 작성해도 될까?

처음에는 다음과 같이 작성해도 될 것 같았다.

```cpp
void Test(int A = 10, int B);
```

하지만 일반적인 함수 선언에서는 기본값이 없는 매개변수가 기본값이 있는 매개변수 뒤에 올 수 없다.

오른쪽부터 기본값을 지정하도록 수정했다.

```cpp
void Test(int A, int B = 10);
```

### 3) 기본값을 선언과 정의에 모두 작성하면 어떻게 될까?

함수 선언과 정의 모두에 같은 기본값을 넣으면 중복 지정 오류가 발생한다.

```cpp
int Add(int A, int B = 5);

int Add(int A, int B)
{
    return A + B;
}
```

기본값을 선언에만 지정하여 해결했다.

### 4) 반환형만 다르면 오버로딩이 가능할까?

```cpp
int GetNumber();
double GetNumber();
```

처음에는 반환형이 다르므로 서로 다른 함수로 구분할 수 있다고 생각했다.

하지만 일반적인 함수 오버로딩에서는 반환형만으로 함수를 구분할 수 없다.

매개변수의 자료형이나 개수를 다르게 설정하여 해결할 수 있다.

### 5) 기본 인자와 오버로딩의 차이는 무엇일까?

기본 인자는 전달하지 않은 인자에 기본값을 적용하는 기능이다.

함수 오버로딩은 같은 이름으로 여러 함수를 정의하는 기능이다.

```cpp
// 기본 인자
void Test(int A, int B = 10);
```

```cpp
// 함수 오버로딩
void Test(int A);
void Test(int A, int B);
```

두 방식 모두 인자 하나로 호출할 수 있는 구조를 만들 수 있지만 함수의 개수와 동작 방식에 차이가 있다는 것을 이해했다.

---

<br>

## 12. Unreal Engine에서 활용할 수 있는 부분

언리얼 엔진에서도 C++ 함수를 작성할 때 기본 인자와 오버로딩을 활용할 수 있다.

### 기본 인자 활용 예제

```cpp
void PrintDebugMessage(
    const FString& Message,
    float Duration = 2.0f)
{
    if (GEngine)
    {
        GEngine->AddOnScreenDebugMessage(
            -1,
            Duration,
            FColor::Green,
            Message
        );
    }
}
```

```cpp
PrintDebugMessage(TEXT("Ready"));

PrintDebugMessage(TEXT("Completed"), 5.0f);
```

기본 표시 시간은 2초이며 필요한 경우 호출할 때 시간을 변경할 수 있다.

### 반환형 활용 예제

```cpp
bool HasEnoughMana(float CurrentMana, float RequiredMana)
{
    return CurrentMana >= RequiredMana;
}
```

```cpp
if (HasEnoughMana(50.0f, 20.0f))
{
    UE_LOG(LogTemp, Log, TEXT("마나가 충분합니다."));
}
```

`bool` 반환값을 조건문에서 활용할 수 있다.

---

<br>

## 13. 오늘 배운 내용 정리

| 개념 | 핵심 내용 |
| --- | --- |
| return | 함수 실행을 종료하고 값을 반환한다. |
| void | 반환값이 없음을 나타낸다. |
| 기본 인자 | 인자를 생략하면 지정된 기본값을 사용한다. |
| 기본 인자 규칙 | 일반적인 함수 선언에서 오른쪽부터 기본값을 지정한다. |
| 함수 오버로딩 | 같은 이름의 함수를 서로 다른 매개변수 목록으로 정의한다. |
| 반환형 | 반환형만 다르게 설정해서는 오버로딩할 수 없다. |
| 모호성 | 여러 함수가 동일한 호출에 대응하면 오류가 발생할 수 있다. |

---

<br>

## 14. 느낀 점

오늘은 C++ 함수의 반환문과 기본 인자, 함수 오버로딩에 대해 공부했다.

특히 기본 인자를 오른쪽부터 설정해야 하는 이유와 컴파일러가 함수를 구분하는 기준을 이해하는 데 시간이 걸렸다.

예제 코드를 통해 직접 인자를 바꾸어 보면서 함수 호출 시 어떤 값이 사용되는지 이해할 수 있었다.

앞으로 언리얼 엔진에서 함수를 작성할 때도 반환형과 기본 인자를 적절하게 사용하고, 오버로딩으로 인해 호출이 모호해지는 상황을 주의해야겠다.
