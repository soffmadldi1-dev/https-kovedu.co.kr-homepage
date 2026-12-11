# 한국직업능력개발교육원 홈페이지 (kovedu.co.kr)

한 장짜리 정적 홈페이지입니다. 별도 빌드 없이 `index.html`과 `images/` 폴더로 동작합니다.

## 📁 파일 구성

| 파일 | 용도 | 상태 |
|---|---|---|
| `index.html` | 홈페이지 본문 (디자인·내용·문의 기능 모두 포함) | ✅ 저장소에 있음 |
| `images/` 폴더 | 배경·사진 이미지 7장 (WebP) — **index.html과 함께 꼭 올려야 함** | ✅ 저장소에 있음 |
| `logos/` 폴더 | 파트너 기관 로고 (선택) — 받으면 추가 | ⬜ 필요 시 |
| `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | 브라우저 탭·홈 화면 아이콘 | ⬜ 데스크탑 폴더에서 업로드 필요 |
| `og-image.png` | 카카오톡·SNS 공유 미리보기 이미지 | ⬜ 업로드 필요 |
| `site.webmanifest`, `robots.txt`, `sitemap.xml` | 검색엔진·앱 설정 | ⬜ 업로드 필요 |
| `google….html`, `naver….html` | 구글·네이버 사이트 소유 확인 | ⬜ 업로드 필요 (지우면 검색 등록이 풀릴 수 있음) |
| `영문버전/` 폴더 | 영문 페이지 | ⬜ 업로드 필요 |

> ⚠️ 위 ⬜ 파일을 올리기 전에 Netlify를 이 저장소와 연결하면, 아이콘·공유 이미지·검색 인증이 사이트에서 사라집니다. **파일 업로드 → Netlify 연결** 순서를 지켜 주세요.

## ✏️ 자주 하는 수정 — 어디를 고치나요?

`index.html` 아래쪽 `<script>` 안에 **데이터 블록**이 모여 있습니다. 대부분의 수정은 여기서 한 줄 추가·변경으로 끝납니다.

| 바꾸고 싶은 것 | 검색어 (Ctrl+F) | 예시 |
|---|---|---|
| 오픈채팅 주소 / 문의 메일 | `KAKAO_OPENCHAT_URL`, `INQUIRY_EMAIL` | 주소만 교체 |
| 인스타그램·블로그·유튜브 주소와 설명 | `CHANNELS` | `url`, `handle`, `desc` 수정 (상단·채널 섹션·푸터에 자동 반영) |
| 문의 유형 버튼 | `INQUIRY_TYPES` | `{id:'edu', label:'교육·강의', hint:'…', ph:'…'}` |
| 자체 교육과정 표 | `PROGRAMS` | `{name:'과정명', tag:'guide', target:'대상', date:'2027.3.2', dur:'1일', start:'2027-03-02', end:'2027-03-02', cap:20}` |
| 수행실적 | `RECORDS` | `{y:'2027', g:'2027', c:'edu', t:'실적명', star:true}` |
| 주요 사업 파트너 | `PARTNERS` | 글자: `'한국관광공사'` / 로고: `{name:'한국관광공사', logo:'logos/kto.png'}` |
| 사진 교체 | `images/` | 같은 파일명으로 덮어쓰기 (가로형, 200KB 이하 권장) |
| 색·좌우 여백·최대 폭·섹션 간격 | `:root{` (CSS 맨 위) | `--gutter`, `--maxw`, `--sec` 값 조절 |
| 숫자 지표(150+, 9 등) | `data-count=` | 숫자만 변경 (회전 애니메이션 자동 적용, 태그 안 숫자도 같이 변경) |
| 기관 개요·핵심가치·경쟁력(WHY) 문구 | 해당 문구로 직접 검색 | 문장 그대로 수정 |

- **수행실적 분류 `c`**: `edu` 교육·운영 / `evt` 행사·평가 / `res` 연구용역 / `pr` 홍보용역
- **`star:true`** 를 붙이면 '주요 실적' 탭에 노출됩니다.
- **새 연도 탭 추가** (예: 2027): `RECORDS`에 `g:'2027'` 항목을 넣고, `id="recordTabs"` 안에 `<button class="tab" data-filter="2027">2027</button>`을 한 줄 추가합니다.
- **교육과정 `tag`**: `guide` 관광통역안내사 / `pro` 전문가 과정 / `intl` 외국인 유학생 / `hotel` 호텔 재직자
- **줄바꿈**: `<br>`은 항상 줄바꿈, `<br class="d">`는 PC에서만 줄바꿈(모바일은 자연스럽게 이어짐)입니다.
- 교육과정은 날짜 순으로 자동 정렬되고, 60일 이내면 `D-n`, 종료일이 지나면 `운영 완료`로 자동 표시됩니다.

## 🌐 GitHub에서 바로 고치는 방법 (설치 불필요)

1. 저장소에서 `index.html` 클릭 → 오른쪽 위 ✏️(Edit) 클릭
2. Ctrl+F로 위 검색어를 찾아 수정
3. 아래 **Commit changes** → 메시지에 "2027 실적 추가"처럼 한 줄 적고 저장
4. Netlify가 연결돼 있으면 1~2분 뒤 kovedu.co.kr에 자동 반영됩니다.

## 🚀 지금 당장 반영하기 (Netlify Drop)

Netlify Drop은 **올린 폴더로 사이트 전체를 교체**합니다. `index.html` 하나만 올리면 아이콘·이미지·영문버전이 사라지니, 반드시 **폴더째** 올려 주세요.

1. GitHub 저장소 → 초록색 **Code → Download ZIP** → 압축 해제
2. 받은 `index.html`과 `images/` 폴더를 데스크탑 `한능원_홈페이지` 폴더에 덮어쓰기 (기존 아이콘·인증 파일·영문버전은 그대로 둠)
3. app.netlify.com → kovedu 프로젝트 → 왼쪽 **Deploys** → 화면의 점선 박스(*Drag and drop your project folder here*)에 `한능원_홈페이지` **폴더 전체**를 끌어다 놓기
4. 1분 내 `Published` 표시 → kovedu.co.kr 새로고침(Ctrl+F5)

## 🔗 Netlify 자동 배포 연결 (최초 1회, 권장)

현재 사이트는 **Netlify Drop(파일 끌어다 놓기)** 방식으로 배포되고 있습니다. 아래처럼 연결하면, 앞으로는 GitHub에서 저장만 하면 자동 배포됩니다.

1. 위 ⬜ 파일들을 저장소에 모두 업로드 (GitHub 저장소 화면 → **Add file → Upload files** → 데스크탑 `한능원_홈페이지` 폴더 안 파일 전체를 끌어다 놓기)
2. Netlify → kovedu 프로젝트 → **Project configuration → Build & deploy → Continuous deployment → Link repository**
3. GitHub 선택 → 이 저장소 선택 → 배포할 브랜치 선택
4. Build command는 **비워 두고**, Publish directory는 **비워 두거나 `.`** 으로 설정 → Deploy

## 💬 문의 기능 동작 방식

1. 페이지 맨 아래 **문의서(Partnership Inquiry)** 에 바로 입력 — 상단·플로팅·과정별 문의 버튼을 누르면 이 문의서로 이동하고, 과정 문의는 분야·과정명이 자동 입력됩니다
2. 문의 분야(중복 선택) + 일시·대상·장소·주요 내용 입력
3. 미리보기에서 내용 확인 → **복사하고 카카오톡 오픈채팅 열기** 클릭
4. 문의 내용이 자동 복사되고 이현주 원장 오픈채팅방이 열림 → 방문자가 붙여넣어 전송

- 카카오 오픈채팅은 외부에서 메시지를 미리 채워 넣는 기능을 제공하지 않아, **자동 복사 → 붙여넣기** 방식을 사용합니다.
- 입력 내용은 서버에 저장되지 않습니다(개인정보 수집 없음). 이메일로 보내기 버튼도 함께 제공됩니다.

## 🖼 사진 출처

`images/` 폴더 사진은 모두 [Unsplash](https://unsplash.com/license) 무료 이미지입니다(상업적 이용 가능, 출처 표기 의무 없음 — 푸터에 'Photos: Unsplash'로 표기).

| 파일 | 위치 | Unsplash 사진 ID |
|---|---|---|
| `hero-seoul-night.webp` | 첫 화면 배경 | photo-1546874177-9e664107314e |
| `about-lecture.webp` | 기관소개 | photo-1544531586-fde5298cdd40 |
| `model-b2g-conference.webp` | 사업방식 B2G | photo-1560523159-4a9692d222ef |
| `model-b2b-meeting.webp` | 사업방식 B2B | photo-1551836022-d5d88e9218df |
| `model-b2c-classroom.webp` | 사업방식 B2C | photo-1524178232363-1fb2b075b655 |
| `programs-seoul-skyline.webp` | 교육과정 '상시 운영' 배너 | photo-1534274867514-d5b47ef89ed7 |
| `contact-conference-hall.webp` | 문의 섹션 배경 | photo-1587825140708-dfaf72ae4b04 |

> 실제 교육·행사 현장 사진이 있으면 같은 파일명으로 교체하는 것이 신뢰도에 가장 좋습니다. (참여자 얼굴이 나온 사진은 게시 동의 확인)
