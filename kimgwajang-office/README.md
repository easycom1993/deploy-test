# 김과장 오피스

대표님의 채널·일정·할 일을 한 화면에 모은 **모바일 라이브 현황판(PWA)** 입니다.
정적 파일만으로 동작하며, 매일 정산 후 **`status.json` 하나만 갱신**하면 화면 전체가 새 값으로 바뀝니다.

- 열기: https://easycom1993.github.io/deploy-test/kimgwajang-office/
- 폰에 앱처럼: 안드로이드 크롬으로 접속 → 우측 상단 메뉴 → **홈 화면에 추가**

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면 전체 (HTML + CSS + JS, 외부 라이브러리 0개) |
| `status.json` | 모든 지표·카드·일정·체크 데이터 (여기만 고치면 됨) |
| `manifest.json` | PWA 설정 (이름, 아이콘, 테마색) |
| `sw.js` | 오프라인 캐시 (화면·`status.json`은 네트워크 우선, 나머지는 캐시 우선) |
| `banner.jpg` · `banner.png` | 상단 3D 배너 (16:9, 화면에는 가벼운 jpg 사용) |
| `icon-*.png` | 홈 화면 아이콘 (192 / 512 / maskable / apple-touch) |

## 데이터 갱신 방법

1. `status.json`에서 `updated_at`·`updated_label`과 각 항목 값을 수정합니다.
2. `kpis[]` — 상단 4칸. `value`, `unit`, `sub`, `tone`(red/blue/green/amber/violet), (선택) `progress`
3. `cards[]` — 하단 채널 카드. `rows[]`는 `{label, value, note}`, `next`는 상세 시트의 "다음 액션"
4. `schedule[]` — 일정 탭. `date`, `day`, `time`(없으면 `""`), `title`, `detail`, `tag`, `tone`
5. `checks[]` — 체크 탭. `id`가 바뀌면 이전 체크 상태는 초기화됩니다.
6. 커밋 후 푸시하면 GitHub Pages가 반영합니다(보통 1분 내, 길면 몇 분).

```bash
git add kimgwajang-office/status.json
git commit -m "status: 12/01 정산 반영"
git push
```

## 저장소 위치

- 현재는 `easycom1993/deploy-test` 저장소의 **`kimgwajang-office/` 폴더**에 들어 있습니다. (Pages가 이미 켜져 있는 public 저장소를 사용)
- 전용 주소(`https://easycom1993.github.io/kimgwajang-office/`)로 옮기려면 이름이 `kimgwajang-office`인 빈 public 저장소를 만든 뒤 **이 폴더의 파일만** 새 저장소 루트로 옮기고 Settings → Pages에서 `main` / `/ (root)`를 지정하면 됩니다.
- 저장소를 비공개로 두려면 Netlify·Vercel에 이 폴더를 그대로 올리면 됩니다. 빌드 설정이 필요 없습니다.

## 원칙

- 이 페이지는 **public** 입니다. 실명·근무 기관·연락처·상세 주소 등 민감 정보는 넣지 않습니다.
- 외부 CDN·폰트·스크립트를 쓰지 않아 오프라인에서도 동일하게 보입니다.
- 체크 상태는 서버가 아니라 **보는 기기의 브라우저(localStorage)** 에만 저장됩니다.
