# UI 이름 사전

필요한 절만 찾아 읽는다. 각 항목은 `이름 (영문) — 한 줄 설명` 형식이다. 설명이 뻔한 것은 생략했다.

## 목차
1. 레이아웃과 첫 화면
2. 내비게이션
3. 목록 보기
4. 카드
5. 탭
6. 입력 폼
7. 검색
8. 날짜 고르기
9. 알림과 피드백
10. 화면 상태와 빈 화면
11. 기다림과 진행 표시
12. 완료 표시
13. 간격
14. 모션: 속도 곡선
15. 모션: 등장과 전환
16. 모션: 스크롤, 호버, 커서 (데스크톱)
17. 모션: 아이콘과 마이크로인터랙션
18. 제스처
19. 데이터 표시
20. 도메인별 화면 (쇼핑, 로그인, 권한, 온보딩, 지도, AI 채팅, 평점, 앱 밖 화면)
21. 리서치와 심리 (설계 근거)

## 1. 레이아웃과 첫 화면

화면 배치
- 히어로 (hero section) — 맨 위에 크게 자리 잡는 제목·이미지·버튼 영역
- 벤토 그리드 (bento grid) — 크기가 다른 칸을 도시락처럼 짜 맞춘 격자
- 스플릿 (split screen) — 좌우 분할
- 카드 그리드 (card grid) — 같은 카드를 여러 열로
- 사이드바 레이아웃 (sidebar layout)
- 매거진 (magazine layout) — 큰 이미지와 글 중심의 편집형
- 대시보드 (dashboard) — 숫자 카드와 그래프 모음
- Z 패턴 (Z-pattern) — 시선이 Z자로 흐르도록 좌우 번갈아 배치
- 풀블리드 (full bleed) — 화면 끝까지 꽉 채운 이미지

히어로 종류: full-bleed hero, split hero, centered hero, search hero(검색창 중심), video hero, carousel banner, scroll expand hero(내릴수록 그림이 커짐)

## 2. 내비게이션

앱: tab bar(하단 탭바), top tabs, navigation drawer, FAB(floating action button), back navigation, sticky header, breadcrumb, pagination, infinite scroll

웹 상단 메뉴: mega menu(큰 판으로 펼쳐지는 메뉴), dropdown menu, sticky header, hide on scroll(내리면 숨고 올리면 나타남), side drawer, breadcrumb, expandable search, utility icons(장바구니·계정 등), progress header(읽기 진행 표시)

메뉴 아이콘: hamburger(줄 셋), kebab(세로 점 셋), meatballs(가로 점 셋), waffle(점 아홉), bento(네모 아홉). 실무에서는 앞의 둘 정도만 통한다.

## 3. 목록 보기

list view, grid view, card, feed view, masonry(높이가 들쭉날쭉한 격자), carousel, table, comparison table, timeline, accordion, filter sidebar, sort dropdown, pagination, load more, infinite scroll

## 4. 카드

product card, list card, overlay card(사진 위에 글자), carousel card(가로 스크롤), expandable card(누르면 펼쳐짐), swipe card, flip card, stat card(숫자 강조), selectable card

카드 움직임: card flip, swipe deck(넘겨 고르기), like toggle, fly-to animation(담기 누르면 장바구니로 날아감), shared element(카드가 커져서 상세가 됨), quick view sheet, number transition

## 5. 탭

underline tabs, pill tabs, segmented control, bottom tab bar, scrollable tabs, sticky tabs, tab with badge, filter chips, vertical tabs

## 6. 입력 폼

text field (상태: 기본, 포커스, 입력됨, 오류, 비활성), select, segmented control, switch, checkbox, radio button, slider, stepper, date picker

부속: label, placeholder, helper text, inline error, character counter, clear button, show/hide password, strength meter(비밀번호 강도 표시), numpad

버튼 상태: default, hover, pressed, focus, disabled, loading, success, error, selected

## 7. 검색

search bar, autocomplete, recent searches, trending(인기 검색어), filter, sort, highlight(친 글자만 진하게), no results, scope tabs(전체·상품·브랜드처럼 범위 나누기)

## 8. 날짜 고르기

calendar, wheel picker, date range, quick chips(오늘·내일·이번 주말), time slots, month picker, date input, check-in/check-out, recurrence(반복 설정)

## 9. 알림과 피드백

toast, snackbar, banner, modal dialog, alert, confirm, bottom sheet, inline error, tooltip, popover, coach mark, badge, dot, push banner

고르는 기준은 SKILL.md의 "알림·피드백" 표를 따른다.

## 10. 화면 상태와 빈 화면

화면 상태: first use, loading, partial(일부만 불러옴), empty, error, offline, no permission, success, update required

빈 화면 종류: first use, no search results, no filter results, offline, permission needed, all caught up(다 봤음), emptied(삭제 직후), error state, locked content

빈 화면의 원칙: 다음에 무엇을 누르면 되는지 하나를 알려 준다.

## 11. 기다림과 진행 표시

기다림: spinner, skeleton screen, shimmer(스켈레톤 위로 흐르는 반짝임), progress bar, indeterminate progress, progress ring, blur-up image, optimistic UI, streaming text, loading button, typing indicator(점 셋), dot loading, pull to refresh

진행 상황: step indicator, timeline, checklist, page dots, percentage, time left(남은 시간), success state

인디케이터: page indicator, story progress(조각 막대), scroll progress, strength meter, tab indicator, home indicator

## 12. 완료 표시

작은 일: check animation(check draw), strikethrough(할 일 줄긋기), button morph(버튼이 체크로 변함)
중간: progress complete, send animation, stamp
큰 일: badge unlock, confetti, success screen

## 13. 간격

padding, margin, gutter, line height, letter spacing, section spacing, container width, safe area, touch target

## 14. 모션: 속도 곡선

- linear — 일정한 속도. 로딩 회전 외에는 기계적으로 보인다
- ease-in — 천천히 출발. 화면 밖으로 나가는 것에
- ease-out — 천천히 멈춤. 화면에 들어오는 것의 기본값
- ease-in-out — 화면 안에서 위치를 옮기는 것에
- spring — 살짝 넘쳤다가 튕기며 멈춤. 손으로 끌어서 놓는 것에
- bounce, overshoot, anticipation(반대로 살짝 갔다가 출발), elastic, steps(뚝뚝 끊김), cubic-bezier(직접 지정)

조합: stagger(차례로 하나씩), delay, loop, yoyo(갔다가 되돌아옴)

## 15. 모션: 등장과 전환

등장: fade in, fade up(아래에서 떠오름), slide up, scale in, zoom in, blur in, mask reveal, wipe, flip, rotate

텍스트 등장: typewriter, letter stagger, count up(숫자가 올라감), scramble(섞였다가 맞춰짐), mask reveal, highlight, word rotate(단어 교체), text fill(읽는 만큼 진해짐), blur in

화면 전환: push(옆에서 밀고 들어옴), modal present(아래에서 올라와 덮음), fade through, shared element, card expand, zoom, stagger in, tab switch, sheet expand, crossfade, morph

기타: parallax, squash & stretch, follow through, arc path, shake(오류), pulse(주의 끌기), float, draw on(선이 그려짐), ripple(누른 자리에서 퍼짐), wiggle, shimmer

## 16. 모션: 스크롤, 호버, 커서 (데스크톱)

스크롤: parallax, sticky section(고정 후 넘기기), scroll snap(한 칸씩 딱 맞춰 넘어감), reveal on scroll, horizontal scroll, count up, text fill/text reveal, stagger, scroll progress, back to top, infinite scroll

호버: image zoom, image swap, tilt card(마우스 쪽으로 기울어짐), overlay reveal, fill button(배경이 채워짐), icon slide, dim others(나머지 흐리게), magnifier lens, row hover, hover lift, underline hover(밑줄이 그려짐), hover preview

커서: magnetic button(버튼이 커서에 끌려옴), cursor label, spotlight(커서 주변만 밝아짐), follower cursor, grab cursor, tooltip

모바일에는 호버가 없다. 호버에만 정보를 두지 않는다.

## 17. 모션: 아이콘과 마이크로인터랙션

아이콘 변신: menu to close(햄버거가 X로), like burst, bell shake, play to pause, check draw, refresh spin, download progress, search to close, add to cart

앱에서 자주 보는 것: double tap like, bookmark, rating, number rolling(rolling numbers), tab indicator 이동, notification badge, live badge

하단 탭바: 수치는 출발점이다. 화면에 맞게 조정한다.
- sliding indicator — 선택 표시가 탭 사이를 미끄러져 이동. 300~400ms, 살짝 튕기는 spring
- gooey effect — 선택 표시가 점액처럼 늘어나며 옮겨 감
- icon morph — 선택하면 선 아이콘이 채워진 아이콘으로. 1.05~1.15배, 200ms
- label reveal — 선택한 탭에만 이름이 펼쳐짐. 너비 전환 250~350ms
- press feedback — 누르는 동안 0.95배로 작아졌다가 150~200ms에 복귀
- glow accent — 선택한 탭 뒤에 옅은 빛. blur 20~32px, 불투명도 30% 이하. 강하면 네온사인이 된다
- safe area padding — 탭바가 홈 인디케이터와 겹치지 않게 아래 여백을 둔다

모바일에서 자주 쓰는 모션 이름:
- origin awareness — 메뉴·popover가 누른 버튼 자리에서 펼쳐져 나옴
- lift and blur — 길게 누른 항목이 떠오르고 배경이 흐려지며 context menu가 붙음
- rubber banding — 스크롤 끝에서 더 당기면 고무줄처럼 늘었다가 돌아옴
- fling — 끝까지 끌지 않아도 튕기는 속도만으로 시트가 닫힘
- card stack — 겹친 카드 묶음이 한 장씩 펼쳐짐
- morph — 사라지고 나타나는 대신 같은 요소가 모양을 바꿈 (결제 버튼 → spinner)
- anticipation — 본 동작 전에 반대쪽으로 살짝 움츠림 (보내기 버튼)
- fly-to — 담은 상품이 장바구니 아이콘으로 날아감. 구석에서 조용히 바뀌는 숫자는 사용자가 못 알아챈다(change blindness). 변화를 움직임으로 이어 준다
- controlled parallax — 배경은 천천히, 내용은 빠르게. 과하면 어지럽다
- easter egg — 로고를 길게 누르는 식의 숨은 장면. 찾아낸 사람에게 주는 작은 재미

토글 변형: tactile switch, rocker switch, dial knob, power button, lock toggle, day-night toggle. 이런 변형을 쓸 때는 이름과 함께 "켜질 때 무슨 일이 일어나는지"를 한 줄로 정한다.

## 18. 제스처

tap, long press, double tap, swipe, swipe to delete(swipe action), drag and drop, pinch to zoom, pull to refresh, edge swipe(가장자리에서 밀어 뒤로)

제스처에만 기능을 숨기지 않는다. 밀어서 삭제가 있으면 눈에 보이는 삭제 경로도 둔다.

## 19. 데이터 표시

bar chart, stacked bar, line chart, donut chart, sparkline(숫자 옆의 작은 추세선), gauge, progress ring, heatmap, KPI card

대시보드 차트를 "그림"에서 "도구"로 바꾸는 이름:
- delta indicator — 숫자 옆의 ▲▼와 증감률. 비교 기간("지난주 대비")을 반드시 함께 적는다. 비교 대상이 없는 숫자는 읽을 수 없다
- sparkline — KPI 숫자 아래에 축 없는 작은 추세선 (예: 최근 7일)
- tooltip — 올리면 상세 수치. 값만이 아니라 "전일 대비" 같은 맥락을 붙인다
- crosshair — 커서를 따라 가로·세로 기준선이 생기고 축에 날짜와 값이 표시됨
- legend toggle — 범례를 누르면 그 계열이 켜지고 꺼짐
- brush & zoom — 아래 미니 차트에서 구간을 끌면 본 차트가 그 구간으로 확대
- drill-down — 막대를 누르면 하위 상세로 (월별 → 일별). 돌아갈 breadcrumb을 둔다

## 20. 도메인별 화면

쇼핑 상품 상세: app bar, carousel, page indicator, chip(무료배송 등), 찜 버튼, stepper(수량), sticky CTA(하단 고정 구매 버튼)

할인 보여 주기: strikethrough price(취소선 가격), discount badge, countdown, coupon, bundle deal, low stock, lowest price, reward points, free shipping bar. 모두 사실일 때만 쓴다.

로그인: social login, OTP input, magic link(메일 링크로 바로 로그인), passkey, Face ID, Touch ID, PIN, QR login, remember me

권한 요청: pre-permission(시스템 창 전에 왜 필요한지 먼저 안내), system dialog, limited access(일부만 허용), re-prompt, go to settings(거절했을 때 설정으로 안내), denied state(거절 뒤 화면)

앱 첫 실행: splash, onboarding, permission request, coach mark, social login, terms agreement, profile setup, skeleton, welcome screen

지도: pin, cluster(핀이 모여 숫자로 묶임), my location dot, route line, price marker, map sheet(지도 위 바텀시트), locate button, search this area, radius

AI 채팅: thinking indicator, streaming response, suggested prompts(follow-up chips), regenerate, stop, copy, citations, feedback buttons, edit and resend, file attachment, agent steps

평점: star rating, half-star, NPS(0~10), emoji rating, thumbs up/down, rating slider, rating summary(분포 막대), rating tags(빠른 배송·친절해요 같은 선택형), rating badge

공유: share sheet, copy link, forward, send, repost, QR code, nearby share. 공유 아이콘 모양은 iOS와 Android가 다르다.

앱 밖 화면: widget, lock screen widget, live activity, dynamic island, push banner, quick actions(앱 아이콘 길게 누르기), share sheet, app clip, watch alert

## 21. 리서치와 심리 (설계 근거)

기본 개념: mental model(사용자가 "이렇게 작동하겠지" 하고 예측하는 것), affordance(무엇을 하면 되는지 알아채게 하는 단서), low fidelity / high fidelity(구조만 본 시안 / 완성에 가까운 시안), user flow(화면에서 화면으로의 흐름. 시스템 관점, 기능 정의 때) vs journey map(행동과 감정의 흐름. 사용자 관점, 문제 정의 때)

리서치 방법: user interview, usability test, A/B test, card sorting, tree testing, survey, diary study, heatmap, funnel analysis, 경쟁 앱의 별 1개 리뷰 읽기(사용자가 화내는 지점에 고칠 문제가 있다). 흔한 순서는 퍼널 분석으로 어디서 빠져나가는지 찾고, 인터뷰로 이유를 듣고, A/B 테스트로 고친 화면을 확인하는 것이다.

심리 효과: anchoring(먼저 본 숫자가 기준이 됨), 타협 효과(셋 중 가운데를 고름), loss aversion, default effect(미리 선택된 것을 그대로 고름), social proof, scarcity, framing, choice overload(선택지가 많으면 못 고름), peak-end rule(가장 강한 순간과 끝으로 기억함), Zeigarnik effect(끝내지 못한 일을 기억함)

기본값 효과가 강하다는 것은 기본값을 사용자에게 이로운 쪽으로 정해야 한다는 뜻이다. 속이는 쪽으로 쓰면 다크 패턴이 된다.
