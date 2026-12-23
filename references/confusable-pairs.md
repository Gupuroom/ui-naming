# 닮았지만 다른 짝

생김새가 비슷해도 하는 일이 다르다. 잘못 고르면 사용자가 기대한 동작과 실제 동작이 어긋난다. 각 줄은 "무엇이 다른가"와 "그래서 언제 쓰는가"를 적었다.

## 목차
1. 선택과 입력
2. 떠오르는 창과 알림
3. 내비게이션과 목록
4. 버튼과 아이콘
5. 기다림과 진행
6. 여백과 위치
7. 저장·공유·관심 표시

## 1. 선택과 입력

| 짝 | 구분 기준 |
|---|---|
| toggle(switch) vs checkbox | 토글은 누르는 즉시 반영되는 설정에, 체크박스는 저장·제출을 눌러야 반영되는 폼에 쓰는 것이 관례다. 즉시 반영되는데 체크박스를 쓰면 사용자가 저장 버튼을 찾는다. |
| radio vs checkbox | 라디오는 여럿 중 하나만, 체크박스는 여러 개. |
| tabs vs segmented control | 탭은 화면(내용)을 바꾸고, 세그먼트는 같은 화면의 보기 방식이나 값을 바꾼다. |
| chip vs tag vs badge | 칩은 눌러서 고르거나 지울 수 있다. 태그는 분류를 보여 주기만 한다. 배지는 개수·상태를 알리는 작은 표시. |
| stepper vs slider | 스테퍼는 정확한 숫자를 하나씩(수량), 슬라이더는 대략의 범위를 밀어서(음량, 가격대). |
| dropdown menu vs select | 드롭다운 메뉴는 고르면 바로 실행되고, 셀렉트는 고른 값이 칸에 남는다. |
| dropdown vs picker | 드롭다운은 아래로 펼쳐지는 목록(데스크톱), 피커는 아래에서 올라와 돌려 고르는 방식(모바일). |
| placeholder vs label | 플레이스홀더는 입력하면 사라진다. 라벨은 남는다. 플레이스홀더만 쓰면 입력 중에 무슨 칸인지 잊는다. 라벨은 항상 둔다. |
| helper text vs error text | 도움말은 미리 알려 주는 흐린 글, 오류 문구는 틀렸을 때 나오는 빨간 글. |
| input vs textarea | 한 줄(이름) vs 여러 줄(후기). |
| autocomplete vs suggest | 자동완성은 치는 동안 채워 주고, 추천 검색어는 치기 전에 보여 준다. |
| password vs OTP | 내가 정한 글자 vs 문자로 받은 숫자. OTP는 칸이 나뉜 숫자 입력과 숫자 키패드를 쓴다. |
| date input vs date picker | 직접 치기(생년월일처럼 먼 날짜) vs 달력에서 고르기(가까운 날짜). |
| counter vs max length | 지금 몇 자인지 보여 주기 vs 몇 자까지인지 제한하기. |
| clear vs show | X는 내용 지우기, 눈 모양은 가린 글자 보기. |
| required vs optional | 둘 중 적은 쪽만 표시한다. |

## 2. 떠오르는 창과 알림

| 짝 | 구분 기준 |
|---|---|
| popup vs modal | 팝업은 화면 위에 뜨는 창을 통칭한다. 모달은 뒤를 막아서 닫기 전에는 다른 것을 못 누르는 창. |
| modal vs bottom sheet | 모달은 화면 가운데, 바텀시트는 아래에서 올라온다. 모바일에서는 엄지가 닿는 바텀시트가 기본. |
| modal vs full screen | 짧은 결정은 모달, 입력이 긴 작업은 전체 화면. |
| bottom sheet vs drawer | 아래에서 올라오는 판 vs 옆에서 밀려 나오는 판(주로 메뉴). |
| alert vs confirm | 알럿은 확인 버튼만, 컨펌은 취소까지. 되돌릴 수 없는 일에는 컨펌. |
| alert vs toast | 알럿은 눌러야 닫힌다. 토스트는 저절로 사라진다. 꼭 읽어야 하는 것만 알럿. |
| toast vs snackbar | 토스트는 알리기만 한다. 스낵바는 되돌리기 같은 행동 버튼이 붙는다. |
| tooltip vs popover | 툴팁은 짧은 도움말(읽기만). 팝오버는 누를 수 있는 내용이 든 작은 창. |
| banner vs push | 배너는 앱 안 화면의 띠, 푸시는 앱 밖에서 오는 알림. |
| banner vs popup | 배너는 화면을 가리지 않는 띠, 팝업은 화면을 가린다. |
| badge vs dot | 숫자가 필요하면 배지, 새 것이 있다는 사실만이면 닷. |
| onboarding vs coach mark | 온보딩은 처음 켰을 때의 소개 화면들, 코치마크는 실제 화면의 버튼을 짚어 주는 안내. |
| dim vs blur | 뒤를 어둡게 덮기 vs 뒤를 흐리게 하기. |

## 3. 내비게이션과 목록

| 짝 | 구분 기준 |
|---|---|
| app bar(top bar) vs tab bar | 맨 위 제목 줄 vs 맨 아래 메뉴 묶음. |
| hamburger vs kebab vs meatballs | 줄 세 개는 전체 메뉴. 세로 점 세 개(케밥)와 가로 점 세 개(미트볼)는 해당 항목의 더 보기. |
| pagination vs infinite scroll vs load more | 쪽 번호는 위치를 기억하고 돌아가야 할 때(검색 결과, 표). 무한 스크롤은 훑어보는 피드. 더보기 버튼은 그 중간: 푸터에 닿을 수 있다. |
| carousel vs horizontal scroll | 캐러셀은 한 장씩 넘기는 배너(페이지 표시 필요), 가로 스크롤은 옆으로 밀어 보는 목록. |
| card vs list(cell) | 카드는 칸으로 나눠 이미지 중심으로, 리스트는 줄로 나눠 훑어보기 좋게. |
| accordion vs more | 접었다 펴는 목록 vs 눌러서 이어 보기. |
| sticky vs fixed | 스티키는 스크롤하다 제자리에 닿으면 붙는다. 픽스드는 처음부터 화면에 고정. |
| avatar vs thumbnail | 사람(원형) vs 콘텐츠(사각형). |
| handle vs scrollbar | 핸들은 시트를 잡아 끄는 손잡이, 스크롤바는 위치 표시. |

## 4. 버튼과 아이콘

| 짝 | 구분 기준 |
|---|---|
| button vs link | 버튼은 실행, 링크는 이동. |
| FAB vs sticky bottom button | FAB는 떠 있는 동그란 주요 동작(새 글), 하단 고정 버튼은 화면의 결론(구매하기). |
| FAB vs icon button | 화면의 주요 동작 하나 vs 작은 보조 동작. |
| text button vs icon button | 뜻이 모호한 아이콘은 글자를 붙인다. |
| close vs back | X는 창을 끈다(모달, 시트). 화살표는 이전 화면으로 간다. |
| refresh vs undo | 다시 불러오기 vs 방금 한 것 취소. |
| search vs zoom in | 둘 다 돋보기지만 +가 있으면 확대. |
| filter vs sort | 필터는 걸러 내고(개수가 변함), 정렬은 순서만 바꾼다. |
| edit vs compose | 있던 것 고치기 vs 새로 쓰기. |
| share vs export | 남에게 보내기 vs 파일로 꺼내기. |

아이콘은 관습을 따른다. 저장 아이콘이 아직도 플로피 디스크인 것처럼, 오래 쓰인 모양은 물건이 아니라 약속이다. 새 모양을 발명하면 약속이 깨진다.

## 5. 기다림과 진행

| 짝 | 구분 기준 |
|---|---|
| spinner vs skeleton | 스피너는 짧고 모양을 모르는 대기, 스켈레톤은 들어올 내용의 모양이 정해진 화면. |
| progress bar vs step indicator | 얼마나 왔는지(연속) vs 몇 단계 중 어디인지(불연속). |
| progress bar vs indeterminate progress | 끝을 알면 채워지는 막대, 모르면 흐르는 막대. |
| page indicator vs step indicator | 캐러셀의 점 vs 절차의 단계. |

## 6. 여백과 위치

| 짝 | 구분 기준 |
|---|---|
| padding vs margin | 패딩은 요소 안쪽(카드 안이 넓어짐), 마진은 요소와 요소 사이. |
| gutter vs margin | 거터는 그리드의 열 사이 간격. |
| line height vs letter spacing | 줄 사이 vs 글자 사이. |
| border vs shadow | 선으로 구분 vs 떠 있는 느낌으로 구분. |
| container width vs section spacing | 내용의 최대 폭 vs 구역 사이의 세로 간격. |

모바일에서는 safe area(노치·홈 인디케이터를 피한 영역)와 touch target(손가락으로 누를 수 있는 최소 범위, 44pt 안팎)을 함께 챙긴다.

## 7. 저장·공유·관심 표시

| 짝 | 구분 기준 |
|---|---|
| like vs wishlist | 좋아요는 남의 글에 대한 공감, 찜은 사고 싶은 것 모아 두기. |
| wishlist vs cart | 찜은 나중에 다시 볼 것, 장바구니는 곧 살 것. |
| like vs bookmark | 마음 표시(상대에게 보임) vs 나중에 다시 보기(나만 봄). |
| like vs reaction | 하나의 표현 vs 여러 감정 중 선택. |
| follow vs notify | 소식 받기 vs 알림까지 받기. |
| save vs download | 앱 안에 보관 vs 기기에 파일로. |
| rating vs review | 숫자(별점) vs 글. |
| share vs copy link | 보낼 곳 고르기(share sheet) vs 주소만 복사. |
