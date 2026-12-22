# 열혈철거반 · Yeolhyeol Demolition

**Field Test B09**

- PC에서 ZIP을 풀고 `index.html`을 Chrome 또는 Edge로 여세요. WebGL 2가 필요합니다. 모바일에서 파일을 바로 열면 브라우저 대신 미리보기가 뜰 수 있습니다.
- 기본 계약은 110초 안에 주황색 표시가 있는 목재·벽돌·철골 건물 세 동을 철거하세요. 각 건물의 벽면은 실제로 분리되는 8개 구획입니다. 같은 자리에서 계속 밀거나 사격하면 그 구획만 탈락합니다. 열린 자리로 들어가면 지붕이 투명해져 불도저가 보입니다. 목재·벽돌은 벽면 4개, 철골은 5개가 무너지면 지붕이 붕괴합니다.
- PC: WASD 이동, 마우스 조준·발사, Shift 부스트, Esc 일시정지. 모바일: 왼쪽 이동 스틱, 오른쪽 조준·발사 스틱, 부스트 길게 누르기.
- 보조 창고는 벽면 구획이 무너지고, 컨테이너는 한쪽씩 떨어집니다. 급수탑은 첫 지지부 파손 때 기울고 남은 지지부가 무너지면 떨어집니다. 모두 선택 철거로, 계약 목표 수에 포함되지 않습니다. 발전기는 충돌하거나 사격해도 부서지지 않습니다. 첫 목표 철거 또는 20초 후 경비 드론과 포탑이 작동합니다. 경비기는 정지시키지 않아도 계약을 완료할 수 있습니다.
- 명중한 자리에서 목재는 길쭉한 파편, 벽돌은 붉은 조각과 먼지, 철골은 길게 퍼지는 불꽃이 튑니다. 가볍게 밀 때와 구획이 탈락할 때 효과의 크기가 다릅니다. 소리를 켜면 재질별 타격음이 납니다. 일시정지에서 **효과: 줄임**을 고르면 타격 파편과 카메라 흔들림이 줄고, 운영체제에서 동작 줄이기를 설정했다면 처음부터 적용됩니다.
- 계약 화면의 **현장 선택**에서 `MOBILE`, `X92`처럼 영문·숫자 3~12자로 코드를 입력하거나 **새 현장 추첨**을 누르세요. 같은 코드는 같은 배치로 이어집니다. 기본 야적장을 다시 선택할 수 있으며, 현장별 최단 기록과 공용 차고는 이 브라우저에 남습니다.
- 계약 화면의 **규칙**에서 기본 철거, 급행 철거(62초, 시간 연장 카드 없음, 성공 시 고철 +3), 정밀 철거(110초, 선택 철거물 0개 철거 시 고철 +4)를 고르세요. 정밀 조건을 놓쳐도 기본 계약 보상은 받지만 정밀 보너스와 기록은 받지 않습니다. 기록은 현장과 규칙별로 따로 저장됩니다.
- 첫 두 목표를 철거할 때 각각 이번 계약에서만 쓰는 키트 카드 하나를 고릅니다. 계약을 마치고 고철을 받아 차고에서 블레이드, 냉각, 연료를 강화할 수 있습니다. 강화와 기록은 이 브라우저에 저장되며 기기 간 동기화되지 않습니다.
- B09는 바닥 표시와 그림자를 한꺼번에 그리도록 바꿨습니다. 그래픽 설정과 계약 조작은 그대로이며, 실물 휴대폰의 프레임 속도는 아직 측정하지 않았습니다.
- 계약 화면이나 일시정지에서 해돋이·주간·해질녘·야간을 바꿀 수 있습니다. 실물 iPhone은 아직 테스트하지 않았습니다.

## 에셋과 코드 출처

- **Crawler Bulldozer** 및 **Survey Drone**, Polyfork: https://polyfork.dev/asset/crawler-bulldozer-b851fb 및 https://polyfork.dev/asset/survey-drone-7c71f9 ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). GLB의 배치와 축척을 조정했습니다.
- **City Kit (Industrial)**, Kenney: https://kenney.nl/assets/city-kit-industrial (CC0). 배치, 크기, 일부 색을 조정하고 목표 건물을 벽면과 지붕으로 분할했습니다. [라이선스](Kenney-License.txt)
- **Polygon TD Turret Collection**, Tim Rockk: https://opengameart.org/content/polygon-td-turret-collection-0 (CC0). Electro Tower의 받침과 머리를 조합하고 축척 및 회전을 조정했습니다.
- **Three Lighting Lab**, sigco3111: https://github.com/sigco3111/three-lighting-lab. `pastel-sunrise`, `midday-sun`, `fiery-sunset`, `blue-hour`, `fog-streetlights`의 배치, 각도 및 강도를 현장에 맞게 조정했습니다.
- **Three.js / GLTFLoader / FBXLoader**: [MIT](Three-MIT.txt). **Noto Sans KR** 문구용 서브셋: [SIL OFL 1.1](OFL-NotoSansKR.txt).

위 라이선스 표기는 해당 요소에 적용됩니다. 게임 전체에 별도의 공개 라이선스를 부여하지 않습니다.
