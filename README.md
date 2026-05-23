# 최과학 과학전문학원 - 볼록렌즈 상 작도 시뮬레이터 (PWA)

고2 물리학 - 빛과 물질 단원 수업용. 학생들이 휴대폰 홈화면에 앱으로 설치해서 사용 가능.

## 📁 파일 구성

```
convex_lens_app/
├── index.html       (메인 시뮬레이션)
├── manifest.json    (PWA 앱 정보)
├── sw.js            (Service Worker - 오프라인 작동)
├── icon-192.png     (앱 아이콘 작은 크기)
├── icon-512.png     (앱 아이콘 큰 크기)
└── README.md        (이 문서)
```

## 🚀 배포 방법 (3가지 중 택1)

### ① GitHub Pages (가장 추천 · 무료 · 영구)

1. github.com 가입 → 새 저장소 (예: `convex-lens`) 만들기
2. 위 5개 파일을 저장소에 업로드
3. Settings → Pages → Source: `main` 브랜치, 폴더: `/` (root) 선택 → Save
4. 1~2분 후 `https://<유저명>.github.io/convex-lens/` 주소 생성
5. **이 주소를 학생들에게 카톡으로 전달**

### ② Netlify Drop (가장 빠름 · 회원가입 없이 1분)

1. https://app.netlify.com/drop 접속
2. `convex_lens_app` 폴더를 통째로 드래그&드롭
3. 즉시 `https://랜덤이름.netlify.app` 주소 생성

### ③ Vercel (개발자 친화적)

1. vercel.com 가입
2. "Add New Project" → 폴더 업로드

## 📱 학생 사용 안내 문구 예시

> 📲 **볼록렌즈 시뮬레이터 앱 설치 방법**
>
> 1. 아래 링크 접속 → [https://...](#)
> 2. **Android**: 화면 하단 "설치" 버튼 또는 메뉴 → "앱 설치"
> 3. **iPhone**: Safari로 열고 → 공유 버튼(⬆️) → "홈 화면에 추가"
> 4. 홈 화면 아이콘 누르면 앱처럼 실행!

## 🎯 주요 기능

- 물체 드래그 → 상의 위치/크기/종류 실시간 변화
- 3가지 주요 광선 작도 (각각 토글 가능)
- 위치 프리셋 4종 (a>2f, a=2f, f<a<2f, a<f)
- 포토리소그래피 모드 (1:4, 1:5 축소 노광 체험)
- 초점거리·물체크기 슬라이더
- 모바일/태블릿/PC 모두 반응형
- 오프라인 작동 (한 번 접속 후엔 인터넷 없어도 OK)

## ⚙️ 로컬 테스트 방법

배포 전 PC에서 테스트하려면:

```bash
# 폴더로 이동
cd convex_lens_app

# Python 내장 서버 (Python 3 필요)
python -m http.server 8000

# 브라우저에서 http://localhost:8000 접속
```

⚠️ `index.html`을 더블클릭으로 직접 열면 Service Worker가 작동하지 않아.
반드시 서버(또는 배포된 URL)로 접근해야 PWA 기능 활성화돼.
