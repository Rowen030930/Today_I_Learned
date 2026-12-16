# TIL — 언리얼 엔진 적 캐릭터 설정과 체력 UI

<br>

## 1. 오늘 배운 내용

- Actor Tags로 적 캐릭터를 구분하는 방법
- Widget Blueprint에서 Progress Bar로 체력바를 구성하는 방법
- Reference Viewer로 에셋의 참조 관계를 확인하는 방법
- Widget Component의 Draw Size 설정
- Character Movement의 RVO 회피 기능

<br>

## 2. Actor Tags 설정

Actor의 Details에서 Tags 배열에 `Enemy`를 추가했다.

![Actor Tag 설정](assets/2026-12-14/01_actor_tag.webp)

- Actor Tags는 액터를 구분할 때 사용할 수 있는 문자열 이름이다.
- 블루프린트에서 Actor Has Tag 노드로 해당 태그가 있는지 확인할 수 있다.
- Gameplay Tags와는 별개의 기능이다.

<br>

## 3. 체력바 위젯 구성

`WB_EnemyHP`에서 Progress Bar를 사용해 체력바 모양을 설정했다.

![체력바 설정](assets/2026-12-14/02_hp_progress_bar.webp)

- Percent는 0~1 범위로 채워진 비율을 나타낸다.
- 예를 들어 현재 체력이 40이고 최대 체력이 100이면 Percent는 0.4다.
- Fill Color and Opacity로 채워지는 부분의 색상과 투명도를 조절한다.

체력을 연동할 때는 최대 체력이 0보다 큰지 확인하고 `CurrentHP / MaxHP`로 비율을 구할 수 있다.

<br>

## 4. Reference Viewer

Content Browser에서 에셋을 우클릭한 뒤 Reference Viewer를 선택하면 참조 관계를 볼 수 있다.

![Reference Viewer](assets/2026-12-14/03_reference_viewer.webp)

- 왼쪽 Referencers는 선택한 에셋을 참조하는 에셋이다.
- 오른쪽 Dependencies는 선택한 에셋이 참조하는 에셋이다.
- 사진에서는 SpawnGroupStruct와 WavesProgression이 BP_EnemyCharacter를 참조하고, BP_EnemyCharacter는 BP_Character를 참조한다.

<br>

## 5. Widget Component의 Draw Size

위젯 컴포넌트의 Draw Size에서 X와 Y 크기를 설정할 수 있다.

![Widget Draw Size](assets/2026-12-14/04_widget_draw_size.webp)

- 사진의 Draw Size는 48 × 48이다.
- Draw at Desired Size를 켜면 위젯의 원하는 크기에 맞춰 렌더링 크기를 자동 조정한다.
- 월드에 표시되는 최종 크기는 컴포넌트의 Transform Scale에도 영향을 받는다.

<br>

## 6. RVO 회피

Character Movement의 Avoidance 항목에서 Use RVO Avoidance를 활성화했다.

![RVO 회피](assets/2026-12-14/05_rvo_avoidance.webp)

- RVO는 주변 이동 에이전트를 고려해 충돌을 피하도록 속도를 조정하는 기능이다.
- 여러 캐릭터가 좁은 곳에서 이동할 때 서로 피하는 데 도움이 된다.
- 실제 이동 결과는 회피 반경과 주변 환경에 따라 달라진다.

<br>

## 7. 헷갈린 점과 해결 방법

### Actor Tags와 Gameplay Tags의 차이

Actor Tags는 액터의 Tags 배열에 이름을 넣어 검사한다. Gameplay Tags는 별도 태그 체계에서 계층적인 이름 등을 관리한다. 이번 사진의 Enemy는 Actor Tags에 해당한다.

### Percent와 실제 체력의 관계

Progress Bar의 Percent는 비율이다. 현재 체력을 최대 체력으로 나누어 값을 구하고, 최대 체력이 0인 경우를 따로 처리하면 된다.

### 참조 방향 확인

Reference Viewer에서 화살표는 참조되는 에셋을 향한다. 가운데 에셋을 기준으로 왼쪽과 오른쪽을 나누어 읽으면 관계를 파악하기 쉽다.

### RVO와 NavMesh의 역할

NavMesh는 이동 경로를 찾는 데 사용된다. RVO는 주변 에이전트와의 충돌을 피하도록 이동 속도를 조정한다. 회피를 켠 뒤 여러 캐릭터를 배치해 이동을 확인하면 차이를 이해하기 쉽다.

<br>

## 8. 정리

적 캐릭터를 태그로 구분하고 체력바 위젯의 표시 비율을 설정하는 방법을 배웠다. Reference Viewer로 블루프린트와 데이터의 연결을 살펴보고, Widget Component 크기와 RVO 회피 설정도 확인했다.
