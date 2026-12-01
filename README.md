# 🎄 나의 연말 캐릭터 도감 (내시간.zip)

`index.html` 파일 하나로 동작하는 모바일 웹 심리테스트입니다. 서버·빌드 없이 그대로 올리면 됩니다.

- **12문항 · 2지선다** 스토리형 연말 테스트
- 겉으로는 **16마리 연말 캐릭터**, 속은 **4개 축(축당 3문항)** 채점 → 동점이 나오지 않습니다
- **도감 카드 UI**: 흰 티켓 카드(좌우 반원 노치 + 점선) 안에 `소개` / `TMI` 탭
  - `소개` 탭 — 캐릭터 일러스트 + **특징 2개** + **레벨 3개(Lv.6~9)** + **LIKE 3 / HATE 3**
  - `TMI` 탭 — 겉과 속 스토리 2문단 + 「어? 이거 완전 난데?」 체크 5개 + 「연말 주의보」
- 결과는 캐릭터마다 **고유 팔레트**(포인트 컬러·틴트·진한 글자)가 화면 전체에 적용됩니다
- 결과 화면에서 **도감 카드를 1080×1470 PNG로 생성**해 저장(모바일은 길게 눌러 저장) + 결과 링크 공유
- 결과마다 **찰떡 연말 선물 1개**(쿠팡파트너스 링크)와 **크리스마스 트래블위크 배너** — 도감 카드·한마디 바로 아래에 배치
- `?type=cat` 공유 링크로 같은 도감이 바로 복원됩니다(예전 `?result=cat` 링크도 계속 동작)

> 화면에는 `MBTI` 같은 영문 유형 표기를 쓰지 않습니다. 캐릭터 이름과 한국어 스위치(에너지·보는 눈·판단·준비)로만 보여 줍니다.

## 0. 배포 주소 (2026-12-01)

- 라이브: **https://mytimezip.github.io/yearend-gift-test-/**
- 저장소: https://github.com/mytimezip/yearend-gift-test- (public, `main` 브랜치 루트 → GitHub Pages)
- 이 폴더의 `index.html`을 그대로 올린 상태이고, `og-image.png`(1200×630 공유 썸네일)가 `og:image`로 연결되어 있습니다.
- 수정 후 반영: `index.html` 고친 뒤 같은 저장소 `main`에 push하면 1분 안에 자동 반영됩니다.

---

## 1. 링크 넣는 곳 (가장 중요한 한 군데)

`PRODUCTS` 배열의 상품 48개(캐릭터 16 × 3)마다 `url:''` 자리가 있습니다. 결과 화면에는 **캐릭터당 링크가 채워진 첫 상품 1개**가 나옵니다(`giftsFor`).

```js
{ type:'cat', tier:'small', name:'가죽 A5 6공 바인더 만년 다이어리', band:'1~2만 원대', price:'1만 원대',
  url:'https://link.coupang.com/a/...',   // ← 여기에 쿠팡파트너스·쇼핑커넥트 링크
  why:'계획표 없이는 못 사는 고양이에게…' },
```

- `type` : 캐릭터 id (`cat`, `owl`, `eagle`, `fox`, `swan`, `rabbit`, `bear`, `deer`, `beaver`, `penguin`, `raccoon`, `squirrel`, `hedgehog`, `seal`, `otter`, `dog`)
- `tier` : `small`(1~2만 원대) / `main`(3~5만 원대) / `special`(5~10만 원대)
- `url` : 비워 두면 **상품명으로 네이버 쇼핑 검색**이 열립니다(수수료 없음 · 테스트용)
- 버튼은 `target="_blank" rel="noopener sponsored"`로 열립니다(제휴 고지 요건)
- 현재 16캐릭터 모두 링크 1개씩 연결되어 있습니다(중복 없음).

## 2. 도감 카드 데이터 (`DEX`)

```js
cat: {
  features:['특징 1','특징 2'],                    // 카드 '특징' 박스, 한 줄에 하나
  levels:[['계획력',9],['인내력',8],['표정관리',7]], // 카드 '레벨' 박스, Lv.6~9
  likes:['…','…','…'],                            // LIKE 좋아요 3개
  hates:['…','…','…'],                            // HATE 싫어요 3개
}
```

- 문체: `features`·`likes`·`hates`는 **짧은 구어체 한 줄**(10~22자), 레벨 이름은 명사형 두세 글자.
- 캐릭터 스토리(`story`)·팩폭(`check`)·주의보(`warning`)는 `TYPES`에 그대로 있고 `TMI` 탭에 렌더됩니다.

## 3. 팔레트와 일러스트 (`PAL`, `ART`)

```js
cat:{ a:'#F7872D', t:'#FFF1E3', d:'#B4570D', h:'#DE6817', fur:'#FFF6EC' }
```

| 키 | 쓰임 |
|---|---|
| `a` | 포인트 컬러 — 레벨 박스, 버튼, 배지 배경 |
| `t` | 틴트 — 페이지 배경, 특징·LIKE 박스, 일러스트 판 |
| `d` | 진한 글자 — 특징 제목, 작은 라벨 |
| `h` | 텍스트용 포인트 — 큰 제목의 강조 글자(밝은 파스텔에서도 읽히게) |
| `fur` | 캐릭터 몸색 |

- 일러스트는 `ART`의 인라인 SVG 함수입니다. 공통 헬퍼(`eyeDot`, `cheeks`, `mouth`, `spark`)로 굵은 외곽선·볼터치를 통일했습니다.
- SVG는 CSS 변수를 쓰지 않고 **색을 인자로 받아 문자열에 직접 넣습니다**(이미지 저장용 캔버스에서 그대로 재사용하기 위해서).

## 4. 손볼 수 있는 다른 값

| 위치 | 내용 |
|---|---|
| `TYPES` | 16마리 캐릭터의 이름·이모지·태그·스토리·팩폭·주의보·궁합. `key`(예: `in-imagine-head-plan`)는 채점 축 조합이라 **바꾸지 마세요** |
| `QUESTIONS` | 12문항. `axis`(ei/ns/tf/jp)와 `opts[].p`(고른 쪽)만 맞으면 문구는 자유롭게 교체 가능 |
| `AXES[].label` | 결과 화면 스위치 이름(에너지·보는 눈·판단·준비) |
| `SOCIAL_PROOF.participants` | 실제 참여자 수. `null`이면 "12문항 · 약 1분 · 무료"가 뜹니다 |
| `COUPON_BANNER` | 크리스마스 트래블위크 배너 링크 |
| `buildCardImage()` | 저장 이미지 레이아웃(1080×1470). 문구·좌표를 여기서 조정 |

### 문항을 바꿀 때 지켜야 할 것
- 축마다 **정확히 3문항** (`ei`·`ns`·`tf`·`jp` 각 3개) → 3판 중 2승 이상이라 **동점이 생기지 않습니다**
- 각 문항은 **2지선다**이고, 두 선택지의 `p`가 서로 다른 축 값이어야 합니다 (`out`/`in` 등)

## 5. 배포

- **Netlify Drop** — https://app.netlify.com/drop 에 `projects/gift-finder` 폴더를 끌어다 놓으면 끝
- **Vercel** — 폴더를 올리고 Framework `Other`, Output `.`
- **GitHub Pages** — 저장소에 `index.html`을 올리고 Settings → Pages → Branch `main` / root

공유 링크(`?type=deer`)를 받은 사람은 질문 없이 같은 도감을 바로 보고, 아래 "다시 테스트하기"로 자기 결과를 뽑을 수 있습니다.

## 6. 동작 확인 메모 (2026-12-01, 문항·웃음포인트 문구 수정 + 쿠팡 클릭 개선 후 재검증)

검증 스크립트: `tools/verify_gift_finder_v5.py`
```
# 로컬 파일 검사
LD_LIBRARY_PATH=/workspace/.libs/usr/lib/x86_64-linux-gnu python3 tools/verify_gift_finder_v5.py
# 라이브 검사 (캐시 우회 쿼리)
LD_LIBRARY_PATH=/workspace/.libs/usr/lib/x86_64-linux-gnu python3 tools/verify_gift_finder_v5.py "https://mytimezip.github.io/yearend-gift-test-/?v=1"
```

- 승인안 문구(5문항+Q11 힌트, 16캐릭터 DEX 특징·싫어요, 펭귄 한마디)를 **문자열 단위로 대조** — 코드·라이브 HTML 모두 일치
- 결과 화면 순서: 도감 카드 → 한마디/태그 → **선물 카드 → 트래블위크 배너** → 스위치 → 궁합 → 저장/공유 (390×844 실화면 DOM 순서·좌표로 확인)
- 16캐릭터 쿠팡 단축 링크 16개 고유 + 배너 1개, 17개 모두 HTTP 200 (2026-12-01 확인)
- 2¹² = **4,096조합 완전 탐색 → 16유형 정확히 256조합씩**
- 390×844 실클릭 12문항 → 결과 렌더, **JS 오류 0건**, 16캐릭터 결과 화면 모두 텍스트 잘림·가로 스크롤 없음
- 라이브 HTML이 로컬 `index.html`과 바이트 단위 동일, `?type=` 16개 복원, og:image·og:url·대가성 고지 유지
- 스크린샷: `downloads/gift-finder-v5-start.png`, `gift-finder-v5-q1.png`, `gift-finder-v5-result-top.png`, `gift-finder-v5-result.png`, `gift-finder-v5-card.png`, `gift-finder-v5-penguin.png`, `gift-finder-v5-eagle-top.png`
- 가격은 "가격대"와 "예상 범위"만 적어 두었습니다. 실제 최저가는 링크에서 확인하도록 안내 문구가 들어 있습니다.
