# TIL — NBA 농구 (BOJ 2852)

<br>

## 1. 문제 정리

- 문제 번호 : BOJ 2852
- 문제 이름 : NBA 농구
- 사용 언어 : C++
- 핵심 알고리즘 : 구현, 시뮬레이션

### 문제 설명

NBA 농구 경기는 정확히 48분 동안 진행된다.

각 팀의 득점 시간과 팀 번호가 주어졌을 때, 각 팀이 상대 팀보다 높은 점수를 유지한 시간을 구하는 문제다.

- 1번 팀이 이기고 있는 시간은 1번 팀의 승리 시간에 누적한다.
- 2번 팀이 이기고 있는 시간은 2번 팀의 승리 시간에 누적한다.
- 동점인 시간은 어느 팀에도 누적하지 않는다.
- 마지막 득점 이후부터 48:00까지의 시간도 계산해야 한다.

---

<br>

## 2. 핵심 원리

### 시간은 초 단위로 변환한다.

입력 시간은 MM:SS 형식이다.

예를 들어

```text
01:30 = 1분 30초
```

초 단위로 변환하면 다음과 같다.

```cpp
int changeSec = MM * 60 + SS;
```

```text
1 × 60 + 30 = 90초
```

시간을 초 단위로 바꾸면 두 시간 사이의 차이를 쉽게 계산할 수 있다.

### 이기고 있던 시간 계산

현재 득점 시간이 03:20이고 이전 득점 시간이 01:10이라면

```text
03:20 = 200초
01:10 = 70초

200 - 70 = 130초
```

이전 득점 이후 현재 득점 직전까지 이기고 있던 팀에 130초를 더한다.

**현재 득점을 반영하기 전에 이전 구간의 시간을 먼저 계산해야 한다.**

---

<br>

## 3. 수정한 코드

기존 코드의 변수명과 반복문 구조를 최대한 유지했다.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    // [수정 1] 점수와 시간을 0으로 초기화
    // f_t_score, s_t_score는 각 팀이 이기고 있던 시간(초)
    int N, f_t_score = 0, s_t_score = 0;
    int MM, SS, teamNum;

    // [추가 1] 각 팀의 실제 득점 점수
    int f_team = 0, s_team = 0;

    // [수정 2] 경기 시작 시간은 00:00이므로 0으로 초기화
    int pre_time = 0;

    // [추가 2] 분과 초 사이의 ':'를 입력받을 문자
    char c;

    // [추가 3] 반복문 실행 전에 득점 횟수 입력
    cin >> N;

    for (int i = 0; i < N; i++) {

        // [수정 3] 입력 연산자 >> 사용
        cin >> teamNum >> MM >> c >> SS;

        int changeSec = MM * 60 + SS;

        // [수정 4] 이전 시간부터 현재 시간까지의 차이 계산
        int elapsed = changeSec - pre_time;

        // [수정 5] 첫 번째 득점 여부와 관계없이
        // 현재 이기고 있는 팀을 확인
        if (f_team > s_team) {
            f_t_score += elapsed;
        }
        else if (s_team > f_team) {
            s_t_score += elapsed;
        }

        // [추가 4] 이전 시간 계산이 끝난 후 득점 반영
        if (teamNum == 1) {
            f_team++;
        }
        else {
            s_team++;
        }

        // [추가 5] 현재 시간을 다음 계산의 이전 시간으로 저장
        pre_time = changeSec;
    }

    // [추가 6] 마지막 득점 이후 48:00까지 남은 시간 계산
    int remain_time = 48 * 60 - pre_time;

    if (f_team > s_team) {
        f_t_score += remain_time;
    }
    else if (s_team > f_team) {
        s_t_score += remain_time;
    }

    // [추가 7] 초 단위를 MM:SS 형식으로 출력
    cout << setfill('0');

    cout << setw(2) << f_t_score / 60
         << ":" << setw(2) << f_t_score % 60 << '\n';

    cout << setw(2) << s_t_score / 60
         << ":" << setw(2) << s_t_score % 60 << '\n';

    return 0;
}
```

---

<br>

## 4. 변수 설명

| 변수 | 자료형 | 설명 |
|---|---|---|
| N | int | 전체 득점 횟수 |
| f_t_score | int | 1번 팀이 이기고 있던 시간(초) |
| s_t_score | int | 2번 팀이 이기고 있던 시간(초) |
| f_team | int | 1번 팀의 실제 점수 |
| s_team | int | 2번 팀의 실제 점수 |
| MM | int | 입력 시간의 분 |
| SS | int | 입력 시간의 초 |
| teamNum | int | 득점한 팀 번호 |
| pre_time | int | 이전 득점 시간(초) |
| changeSec | int | 현재 득점 시간(초) |
| elapsed | int | 이전 득점부터 현재 득점까지의 시간 |
| remain_time | int | 마지막 득점 이후 남은 시간 |
| c | char | 시간 구분 문자 ':' |

### 점수와 시간을 구분해야 하는 이유

예를 들어 1번 팀이 3점, 2번 팀이 2점이라면

```cpp
f_team = 3;
s_team = 2;
```

1번 팀이 이기고 있다.

이 상태가 30초 동안 유지되면

```cpp
f_t_score += 30;
```

실제 점수와 이기고 있던 시간을 각각 저장해야 한다.

---

<br>

## 5. 기존 코드에서 잘못된 부분

### 1) 변수 초기화 오류

기존 코드

```cpp
int N, f_t_score, s_t_score = , MM, SS, teamNum;
```

초기값이 빠져 있어 컴파일 오류가 발생한다.

수정 코드

```cpp
int N, f_t_score = 0, s_t_score = 0;
int MM, SS, teamNum;
```

시간을 누적할 변수는 처음에 0으로 설정한다.

### 2) 시작 시간 설정 오류

기존 코드

```cpp
int pre_time = 48 * 60;
```

경기는 00:00부터 시작한다.

수정 코드

```cpp
int pre_time = 0;
```

48 * 60은 전체 경기 시간인 2880초를 의미한다.

### 3) N 입력이 빠져 있었다.

기존 코드

```cpp
for (int i = 0; i < N; i++) {
```

N에 입력값을 저장하지 않은 상태에서 반복문을 실행하려고 했다.

수정 코드

```cpp
cin >> N;

for (int i = 0; i < N; i++) {
```

### 4) 입력 연산자 오류

기존 코드

```cpp
cin >> teamNum >> MM << c << SS;
```

cin으로 입력받을 때는 >> 연산자를 사용한다.

수정 코드

```cpp
char c;

cin >> teamNum >> MM >> c >> SS;
```

예를 들어

```text
1 12:35
```

입력하면 다음과 같이 저장된다.

```text
teamNum = 1
MM = 12
c = ':'
SS = 35
```

### 5) 비교 연산자 오류

기존 코드

```cpp
if (i = 0) {
```

=는 값을 대입하는 연산자다.

==는 두 값이 같은지 비교하는 연산자다.

수정 코드

```cpp
if (i == 0) {
```

이번 문제의 수정 코드에서는 매번 현재 점수를 확인하므로 첫 번째 반복만 따로 처리할 필요가 없다.

### 6) 득점한 팀과 이기고 있는 팀의 차이

기존 코드

```cpp
if (teamNum == 1) {
```

teamNum은 방금 득점한 팀이다.

예를 들어

```text
현재 점수 1번 팀 3점, 2번 팀 1점

2번 팀이 득점

변경 점수 1번 팀 3점, 2번 팀 2점
```

2번 팀이 득점했어도 여전히 1번 팀이 이기고 있다.

수정 코드

```cpp
if (f_team > s_team) {
    f_t_score += elapsed;
}
else if (s_team > f_team) {
    s_t_score += elapsed;
}
```

두 팀의 실제 점수를 비교해서 이기고 있는 팀을 판단한다.

### 7) 시간 차이 계산 순서

수정 코드

```cpp
int elapsed = changeSec - pre_time;

if (f_team > s_team) {
    f_t_score += elapsed;
}
else if (s_team > f_team) {
    s_t_score += elapsed;
}

if (teamNum == 1) {
    f_team++;
}
else {
    s_team++;
}

pre_time = changeSec;
```

이전 득점부터 현재 득점까지 누가 이기고 있었는지 먼저 계산한다.

이후 현재 득점을 반영한다.

### 8) 마지막 경기 시간 계산 누락

마지막 득점 시간이 40:00이라면 경기 종료까지 8분이 남는다.

수정 코드

```cpp
int remain_time = 48 * 60 - pre_time;

if (f_team > s_team) {
    f_t_score += remain_time;
}
else if (s_team > f_team) {
    s_t_score += remain_time;
}
```

반복문이 끝난 뒤 남은 시간을 계산한다.

---

<br>

## 6. 플로우 차트

### 전체 프로그램 실행 흐름

```mermaid
flowchart TD
    A([시작]) --> B[/N 입력/]
    B --> C["팀 점수와 시간 초기화"]
    C --> D{"남은 득점 입력이 있는가?"}
    D -- 예 --> E[/팀 번호와 시간 입력/]
    E --> F["현재 시간 초 단위 변환"]
    F --> G["이전 시간과의 차이 계산"]
    G --> H{"현재 점수 비교"}
    H -- "1번 팀 우세" --> I["1번 팀 시간 누적"]
    H -- "2번 팀 우세" --> J["2번 팀 시간 누적"]
    H -- 동점 --> K["시간 누적 안 함"]
    I --> L["득점 팀 점수 증가"]
    J --> L
    K --> L
    L --> M["이전 시간 갱신"]
    M --> D
    D -- 아니오 --> O["48:00까지 남은 시간 계산"]
    O --> P["이기고 있는 팀에 남은 시간 누적"]
    P --> Q[/결과 출력/]
    Q --> R([종료])
```

### 점수 비교 과정

```mermaid
flowchart TD
    A["시간 차이 계산"] --> B{"1번 팀 점수가 높은가?"}
    B -- 예 --> C["1번 팀 시간 누적"]
    B -- 아니오 --> D{"2번 팀 점수가 높은가?"}
    D -- 예 --> E["2번 팀 시간 누적"]
    D -- 아니오 --> F["동점이므로 누적 생략"]
    C --> G["득점 반영"]
    E --> G
    F --> G
```

---

<br>

## 7. 예제 입력과 실행 과정

### 예제 입력

```text
5
1 01:10
2 02:20
2 03:00
1 04:00
1 05:00
```

### 경기 시작

```text
시간 = 00:00

1번 팀 점수 = 0
2번 팀 점수 = 0

f_t_score = 0
s_t_score = 0
pre_time = 0
```

### 1번째 득점

```text
1 01:10
```

현재 시간을 초로 변환한다.

```text
changeSec = 1 * 60 + 10
          = 70

elapsed = 70 - 0
        = 70
```

현재 점수는 0 : 0이므로 시간을 누적하지 않는다.

1번 팀 득점을 반영한다.

```text
1번 팀 점수 = 1
2번 팀 점수 = 0

f_t_score = 0
s_t_score = 0
pre_time = 70
```

### 2번째 득점

```text
2 02:20
```

현재 시간과 이전 시간의 차이를 계산한다.

```text
changeSec = 2 * 60 + 20
          = 140

elapsed = 140 - 70
        = 70
```

이전 점수는 1 : 0이므로 1번 팀이 70초 동안 이기고 있었다.

```cpp
f_t_score += 70;
```

이후 2번 팀의 득점을 반영한다.

```text
1번 팀 점수 = 1
2번 팀 점수 = 1

f_t_score = 70
s_t_score = 0
pre_time = 140
```

### 3번째 득점

```text
2 03:00
```

```text
changeSec = 180

elapsed = 180 - 140
        = 40
```

이전 점수는 1 : 1이므로 시간을 누적하지 않는다.

2번 팀 득점을 반영한다.

```text
1번 팀 점수 = 1
2번 팀 점수 = 2

f_t_score = 70
s_t_score = 0
pre_time = 180
```

### 4번째 득점

```text
1 04:00
```

```text
changeSec = 240

elapsed = 240 - 180
        = 60
```

이전 점수는 1 : 2이므로 2번 팀이 60초 동안 이기고 있었다.

```cpp
s_t_score += 60;
```

이후 1번 팀 득점을 반영한다.

```text
1번 팀 점수 = 2
2번 팀 점수 = 2

f_t_score = 70
s_t_score = 60
pre_time = 240
```

### 5번째 득점

```text
1 05:00
```

```text
changeSec = 300

elapsed = 300 - 240
        = 60
```

이전 점수는 2 : 2이므로 시간을 누적하지 않는다.

1번 팀 득점을 반영한다.

```text
1번 팀 점수 = 3
2번 팀 점수 = 2

f_t_score = 70
s_t_score = 60
pre_time = 300
```

### 마지막 남은 시간 계산

```text
전체 경기 시간 = 48 * 60
               = 2880초

남은 시간 = 2880 - 300
          = 2580초
```

현재 1번 팀이 이기고 있으므로

```cpp
f_t_score += 2580;
```

최종 결과

```text
f_t_score = 70 + 2580
          = 2650초

s_t_score = 60초
```

---

<br>

## 8. 디버깅 코드

변수의 변화와 시간 누적 과정을 확인하기 위해 cerr를 추가했다.

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int N, f_t_score = 0, s_t_score = 0;
    int MM, SS, teamNum;
    int f_team = 0, s_team = 0;
    int pre_time = 0;

    char c;

    cin >> N;

    for (int i = 0; i < N; i++) {
        cin >> teamNum >> MM >> c >> SS;

        int changeSec = MM * 60 + SS;
        int elapsed = changeSec - pre_time;

        // [디버깅] 현재 입력과 이전 시간 확인
        cerr << "\n[득점 번호] " << i + 1 << '\n';
        cerr << "[득점 팀] " << teamNum << '\n';
        cerr << "[이전 시간] " << pre_time << '\n';
        cerr << "[현재 시간] " << changeSec << '\n';
        cerr << "[경과 시간] " << elapsed << '\n';

        // [디버깅] 득점 반영 전 점수 확인
        cerr << "[현재 점수] "
             << f_team << " : " << s_team << '\n';

        if (f_team > s_team) {
            f_t_score += elapsed;

            cerr << "[시간 누적] 1번 팀 +"
                 << elapsed << "초\n";
        }
        else if (s_team > f_team) {
            s_t_score += elapsed;

            cerr << "[시간 누적] 2번 팀 +"
                 << elapsed << "초\n";
        }
        else {
            cerr << "[동점] 시간 누적 안 함\n";
        }

        if (teamNum == 1) {
            f_team++;
        }
        else {
            s_team++;
        }

        pre_time = changeSec;

        // [디버깅] 득점 반영 후 점수와 누적 시간 확인
        cerr << "[득점 반영 후] "
             << f_team << " : " << s_team << '\n';

        cerr << "[1번 팀 누적 시간] "
             << f_t_score << '\n';

        cerr << "[2번 팀 누적 시간] "
             << s_t_score << '\n';
    }

    int remain_time = 48 * 60 - pre_time;

    // [디버깅] 남은 시간 확인
    cerr << "\n[남은 시간] "
         << remain_time << "초\n";

    if (f_team > s_team) {
        f_t_score += remain_time;
        cerr << "[마지막 우세 팀] 1번 팀\n";
    }
    else if (s_team > f_team) {
        s_t_score += remain_time;
        cerr << "[마지막 우세 팀] 2번 팀\n";
    }
    else {
        cerr << "[마지막 상태] 동점\n";
    }

    // [디버깅] 최종 누적 시간 확인
    cerr << "[최종 1번 팀] "
         << f_t_score << "초\n";

    cerr << "[최종 2번 팀] "
         << s_t_score << "초\n";

    cout << setfill('0');

    cout << setw(2) << f_t_score / 60
         << ":" << setw(2) << f_t_score % 60 << '\n';

    cout << setw(2) << s_t_score / 60
         << ":" << setw(2) << s_t_score % 60 << '\n';

    return 0;
}
```

---

<br>

## 9. 디버깅 결과

아래는 예제 입력에 따른 예상 디버깅 출력이다.

### 입력

```text
5
1 01:10
2 02:20
2 03:00
1 04:00
1 05:00
```

### 1번째 득점

```text
[득점 번호] 1
[득점 팀] 1
[이전 시간] 0
[현재 시간] 70
[경과 시간] 70
[현재 점수] 0 : 0
[동점] 시간 누적 안 함
[득점 반영 후] 1 : 0
[1번 팀 누적 시간] 0
[2번 팀 누적 시간] 0
```

### 2번째 득점

```text
[득점 번호] 2
[득점 팀] 2
[이전 시간] 70
[현재 시간] 140
[경과 시간] 70
[현재 점수] 1 : 0
[시간 누적] 1번 팀 +70초
[득점 반영 후] 1 : 1
[1번 팀 누적 시간] 70
[2번 팀 누적 시간] 0
```

### 3번째 득점

```text
[득점 번호] 3
[득점 팀] 2
[이전 시간] 140
[현재 시간] 180
[경과 시간] 40
[현재 점수] 1 : 1
[동점] 시간 누적 안 함
[득점 반영 후] 1 : 2
[1번 팀 누적 시간] 70
[2번 팀 누적 시간] 0
```

### 4번째 득점

```text
[득점 번호] 4
[득점 팀] 1
[이전 시간] 180
[현재 시간] 240
[경과 시간] 60
[현재 점수] 1 : 2
[시간 누적] 2번 팀 +60초
[득점 반영 후] 2 : 2
[1번 팀 누적 시간] 70
[2번 팀 누적 시간] 60
```

### 5번째 득점

```text
[득점 번호] 5
[득점 팀] 1
[이전 시간] 240
[현재 시간] 300
[경과 시간] 60
[현재 점수] 2 : 2
[동점] 시간 누적 안 함
[득점 반영 후] 3 : 2
[1번 팀 누적 시간] 70
[2번 팀 누적 시간] 60
```

### 경기 종료

```text
[남은 시간] 2580초
[마지막 우세 팀] 1번 팀
[최종 1번 팀] 2650초
[최종 2번 팀] 60초
```

### 최종 정답 출력

```text
44:10
01:00
```

cerr와 cout의 출력은 실행 환경에 따라 섞여 보일 수 있다.

---

<br>

## 10. 변수 변화 추적

| 득점 | 시간 | 득점 전 점수 | 경과 시간 | 누적 팀 | 득점 후 점수 |
|---|---|---|---:|---|---|
| 1 | 01:10 | 0 : 0 | 70초 | 없음 | 1 : 0 |
| 2 | 02:20 | 1 : 0 | 70초 | 1번 팀 | 1 : 1 |
| 3 | 03:00 | 1 : 1 | 40초 | 없음 | 1 : 2 |
| 4 | 04:00 | 1 : 2 | 60초 | 2번 팀 | 2 : 2 |
| 5 | 05:00 | 2 : 2 | 60초 | 없음 | 3 : 2 |
| 종료 | 48:00 | 3 : 2 | 2580초 | 1번 팀 | 3 : 2 |

### 시간 누적 결과

| 구분 | 1번 팀 | 2번 팀 |
|---|---:|---:|
| 마지막 득점 전까지 | 70초 | 60초 |
| 마지막 득점 이후 | 2580초 | 0초 |
| 최종 시간 | 2650초 | 60초 |
| 출력 형식 | 44:10 | 01:00 |

---

<br>

## 11. 시간 흐름 시각화

```mermaid
flowchart TD
    A["00:00~01:10<br/>동점 70초"] --> B["01:10~02:20<br/>1번 팀 우세 70초"]
    B --> C["02:20~03:00<br/>동점 40초"]
    C --> D["03:00~04:00<br/>2번 팀 우세 60초"]
    D --> E["04:00~05:00<br/>동점 60초"]
    E --> F["05:00~48:00<br/>1번 팀 우세 2580초"]
```

1번 팀

```text
70초 + 2580초 = 2650초
```

2번 팀

```text
60초
```

동점 시간은 두 팀 모두 누적하지 않는다.

---

<br>

## 12. 초를 MM:SS 형식으로 출력하는 방법

### 분 계산

```cpp
f_t_score / 60
```

### 초 계산

```cpp
f_t_score % 60
```

예를 들어 2650초라면

```text
2650 / 60 = 44분
2650 % 60 = 10초
```

출력 결과

```text
44:10
```

### setw와 setfill 사용

```cpp
cout << setfill('0');

cout << setw(2) << f_t_score / 60
     << ":" << setw(2) << f_t_score % 60 << '\n';
```

- setw(2)는 최소 출력 폭을 2칸으로 설정한다.
- setfill('0')은 빈칸을 0으로 채운다.
- setw(2)는 바로 다음에 출력하는 값에 적용된다.
- setfill('0')은 다시 변경할 때까지 유지된다.

예를 들어

```text
1분 5초
```

일반 출력

```text
1:5
```

setw와 setfill 적용

```text
01:05
```

---

<br>

## 13. 강사님 코드 분석

```cpp
#include <bits/stdc++.h>
using namespace std;

#define prev kundol

int n, o, A, B, asum, bsum;
string s, prev;

string print(int a) {
    string d = "00" + to_string(a / 60);
    string e = "00" + to_string(a % 60);

    return d.substr(d.size() - 2, 2)
         + ":"
         + e.substr(e.size() - 2, 2);
}

int changeToInt(string a) {
    return atoi(a.substr(0, 2).c_str()) * 60
         + atoi(a.substr(3, 2).c_str());
}

void go(int &sum, string s) {
    sum += changeToInt(s) - changeToInt(prev);
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);

    cin >> n;

    for (int i = 0; i < n; i++) {
        cin >> o >> s;

        if (A > B) go(asum, s);
        else if (B > A) go(bsum, s);

        o == 1 ? A++ : B++;

        prev = s;
    }

    if (A > B) go(asum, "48:00");
    else if (B > A) go(bsum, "48:00");

    cout << print(asum) << "\n";
    cout << print(bsum) << "\n";
}
```

### 1) changeToInt 함수

```cpp
int changeToInt(string a) {
    return atoi(a.substr(0, 2).c_str()) * 60
         + atoi(a.substr(3, 2).c_str());
}
```

문자열 시간을 초 단위 정수로 변환한다.

예를 들어

```text
a = "12:35"
```

문자 위치는 다음과 같다.

| 인덱스 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 문자 | 1 | 2 | : | 3 | 5 |

```cpp
a.substr(0, 2)
```

결과

```text
"12"
```

```cpp
a.substr(3, 2)
```

결과

```text
"35"
```

atoi로 정수로 변환한 후 계산한다.

```text
12 * 60 + 35 = 755초
```

### 2) go 함수

```cpp
void go(int &sum, string s) {
    sum += changeToInt(s) - changeToInt(prev);
}
```

현재 시간과 이전 시간의 차이를 sum에 누적한다.

```cpp
int &sum
```

참조 매개변수이므로 전달받은 원본 변수의 값을 변경할 수 있다.

예를 들어

```cpp
go(asum, s);
```

asum에 시간 차이가 누적된다.

```cpp
go(bsum, s);
```

bsum에 시간 차이가 누적된다.

### 3) 삼항 연산자

```cpp
o == 1 ? A++ : B++;
```

다음 코드와 같은 동작을 한다.

```cpp
if (o == 1) {
    A++;
}
else {
    B++;
}
```

득점 팀의 실제 점수를 1 증가시킨다.

### 4) prev 저장

```cpp
prev = s;
```

현재 득점 시간을 다음 반복문의 이전 시간으로 저장한다.

강사님 코드에서 prev는 전역 문자열이므로 처음에는 빈 문자열이다.

첫 득점 전에는 A와 B가 모두 0이므로 go 함수가 호출되지 않는다.

따라서 첫 득점에서 빈 prev를 변환하는 상황은 발생하지 않는다.

### 5) print 함수

```cpp
string print(int a) {
    string d = "00" + to_string(a / 60);
    string e = "00" + to_string(a % 60);

    return d.substr(d.size() - 2, 2)
         + ":"
         + e.substr(e.size() - 2, 2);
}
```

초 단위 시간을 MM:SS 형식의 문자열로 변환한다.

예를 들어 a = 65라면

```text
a / 60 = 1
a % 60 = 5
```

```text
d = "001"
e = "005"
```

뒤에서 두 글자씩 추출한다.

```text
d = "01"
e = "05"
```

최종 결과

```text
01:05
```

### 6) #define prev kundol

```cpp
#define prev kundol
```

전처리 과정에서 prev라는 토큰을 kundol로 치환한다.

강사님 코드에서는 전역 문자열 변수 이름에 이 매크로가 적용된다.

이번 문제의 시간 계산에는 해당 매크로가 필요하지 않다.

---

<br>

## 14. 내가 수정한 코드와 강사님 코드 비교

| 구분 | 내가 수정한 코드 | 강사님 코드 |
|---|---|---|
| 시간 입력 | MM, SS 정수 | string |
| 시간 변환 | MM * 60 + SS | changeToInt() |
| 이전 시간 | int pre_time | string prev |
| 1번 팀 점수 | f_team | A |
| 2번 팀 점수 | s_team | B |
| 1번 팀 우세 시간 | f_t_score | asum |
| 2번 팀 우세 시간 | s_t_score | bsum |
| 시간 누적 | 직접 계산 | go() |
| 결과 출력 | setw, setfill | print() |
| 시간 복잡도 | O(N) | O(N) |
| 공간 복잡도 | O(1) | O(1) |

두 코드 모두 득점 횟수만큼 반복한다.

내가 수정한 코드는 입력할 때 분과 초를 정수로 분리한다.

강사님 코드는 시간을 문자열로 입력받고 필요한 시점에 정수로 변환한다.

---

<br>

## 15. 헷갈렸던 점과 해결 과정

### 헷갈렸던 점 1 — 득점한 팀이 이기고 있는 팀인가?

처음에는 teamNum을 기준으로 시간을 누적하려고 했다.

하지만 상대 팀이 득점해도 기존에 앞서 있던 팀이 계속 이기고 있을 수 있다.

#### 해결 과정

각 팀의 실제 점수를 별도로 저장했다.

```cpp
int f_team = 0, s_team = 0;
```

두 점수를 비교해서 우세 팀을 확인했다.

```cpp
if (f_team > s_team) {
    f_t_score += elapsed;
}
else if (s_team > f_team) {
    s_t_score += elapsed;
}
```

### 헷갈렸던 점 2 — 득점을 먼저 반영해야 할까?

현재 득점을 먼저 반영하면 이전 시간 구간의 우세 팀을 잘못 판단할 수 있다.

#### 해결 과정

다음 순서로 코드를 작성했다.

1. 현재 득점 시간을 입력받는다.
2. 이전 시간과 현재 시간의 차이를 계산한다.
3. 기존 점수를 비교한다.
4. 이기고 있던 팀에 시간을 누적한다.
5. 현재 득점을 반영한다.
6. 이전 시간을 갱신한다.

### 헷갈렸던 점 3 — 동점일 때는 어떻게 할까?

동점인 경우에는 어느 팀도 이기고 있지 않다.

#### 해결 과정

두 조건 중 하나가 참일 때만 시간을 누적한다.

```cpp
if (f_team > s_team) {
    f_t_score += elapsed;
}
else if (s_team > f_team) {
    s_t_score += elapsed;
}
```

동점이면 두 조건이 모두 거짓이므로 시간을 누적하지 않는다.

### 헷갈렸던 점 4 — 왜 반복문이 끝난 뒤 시간을 더할까?

마지막 득점 이후에도 경기는 48:00까지 계속된다.

#### 해결 과정

```cpp
int remain_time = 48 * 60 - pre_time;
```

남은 시간을 구하고 마지막으로 이기고 있는 팀에 누적했다.

### 헷갈렸던 점 5 — 시간을 왜 초로 바꿀까?

MM:SS 형식 그대로는 시간 차이를 계산하기 불편하다.

#### 해결 과정

```cpp
int changeSec = MM * 60 + SS;
```

모든 시간을 초 단위로 변환했다.

예를 들어

```text
02:10 = 130초
01:50 = 110초

130 - 110 = 20초
```

초 단위로 계산한 뒤 출력할 때 다시 분과 초로 나눴다.

### 헷갈렸던 점 6 — 왜 pre_time을 갱신할까?

pre_time을 갱신하지 않으면 매번 경기 시작 시간부터 계산하게 된다.

#### 해결 과정

```cpp
pre_time = changeSec;
```

현재 득점 시간을 저장해서 다음 득점 시간과의 차이를 구할 수 있도록 했다.

---

<br>

## 16. 시간 복잡도

### 시간 복잡도

```cpp
for (int i = 0; i < N; i++) {
```

득점 횟수 N만큼 반복한다.

반복문 안에서는 시간 계산과 점수 비교를 수행한다.

- 시간 복잡도 : O(N)

### 공간 복잡도

점수와 시간을 저장하는 변수만 사용한다.

- 공간 복잡도 : O(1)

---

<br>

## 17. 추가 테스트

### 테스트 1 — 1번 팀만 득점

입력

```text
1
1 10:00
```

계산

```text
48:00 - 10:00 = 38:00
```

예상 출력

```text
38:00
00:00
```

### 테스트 2 — 2번 팀만 득점

입력

```text
1
2 20:30
```

계산

```text
48:00 - 20:30 = 27:30
```

예상 출력

```text
00:00
27:30
```

### 테스트 3 — 마지막에 동점

입력

```text
2
1 10:00
2 20:00
```

계산

```text
1번 팀은 10:00부터 20:00까지 우세

20:00 이후 동점
```

예상 출력

```text
10:00
00:00
```

### 테스트 4 — 경기 시작과 동시에 득점

입력

```text
1
1 00:00
```

계산

```text
48:00 - 00:00 = 48:00
```

예상 출력

```text
48:00
00:00
```

### 테스트 5 — 경기 종료 직전 득점

입력

```text
1
2 47:59
```

계산

```text
48:00 - 47:59 = 00:01
```

예상 출력

```text
00:00
00:01
```

---

<br>

## 18. 정리

- 시간은 초 단위로 변환하면 계산하기 쉽다.
- 실제 득점 점수와 우세 시간을 구분해서 저장한다.
- 현재 득점을 반영하기 전에 이전 구간의 우세 시간을 계산한다.
- 동점인 시간은 누적하지 않는다.
- 현재 득점 시간을 pre_time에 저장한다.
- 마지막 득점 이후 48:00까지의 시간을 계산한다.
- setw와 setfill을 사용하면 MM:SS 형식으로 출력할 수 있다.
- 시간 복잡도는 O(N), 공간 복잡도는 O(1)이다.
