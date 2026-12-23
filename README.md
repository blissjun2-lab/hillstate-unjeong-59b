# 힐스테이트운정 59B 뷰어 (Android)

힐스테이트운정 85.37B㎡(전용 59.98B) 매매 매물 51개와 최근 1개월 실거래 5건을 한 화면에서 보는 Android 앱입니다.
개인정보는 전혀 담지 않았으며, 누구나 볼 수 있는 공개 부동산 시세·매물 정보만 사용합니다.

## 다운로드 (APK)

- 최신 APK: [hillstate-unjeong-59b.apk](https://github.com/blissjun2-lab/hillstate-unjeong-59b/releases/latest/download/hillstate-unjeong-59b.apk)
- 릴리스 페이지: <https://github.com/blissjun2-lab/hillstate-unjeong-59b/releases/latest>
- GitHub Actions 빌드 기록: <https://github.com/blissjun2-lab/hillstate-unjeong-59b/actions>

> 설치 시 Android 설정에서 "출처를 알 수 없는 앱 설치 허용"이 필요합니다. (이 앱은 디버그 서명 APK입니다.)

## 아이폰 웹앱 (GitHub Pages)

- 주소: <https://blissjun2-lab.github.io/hillstate-unjeong-59b/>
- 아이폰 **Safari**에서 열고 **공유 → 홈 화면에 추가**를 누르면 네이티브 앱처럼 전체 화면으로 실행됩니다.
- GitHub Pages는 `docs/` 폴더를 그대로 서빙합니다. 앱과 같은 UI이며, 새로고침 시 같은 출처의 `docs/listings.json` → GitHub raw `data/listings.json` 순서로 최신 데이터를 받아옵니다.

## 기능

- **59B 매물 51개**: 기본 낮은가격순 정렬, 호가 · 동 · 층수 · 향 · 중개사 수 · 확인일 · 변동 배지(↓/↑) · 특징 요약 표시
- **필터 & 검색**:
  - 칩: `전체 (51)` / `세안고 (23)` / `실입주 (25)` / `미기재 (3)` / `가격변동`
  - 정렬: `낮은가격순` / `높은가격순` / `최신확인순`
  - 검색: 동(906, 924 등) · 층 · 향 · 키워드(단독세대, 공실, GTX 등)
  - 카드를 누르면 중개사 설명 요약 펼침
- **최근 1개월 실거래 · 시세 탭**:
  - 실거래 5건 표(계약일 · 동 · 층 · 거래가격 · 등기/배지)
  - 요약 카드: 3개월 평균 · 1개월 평균 · 최근 실거래 · 최고 · 최저 · KB시세 · 한국부동산원 시세
  - 데이터 기준 시각 표시
- **외부 바로가기**: 네이버 페이 부동산, 실거래가 상세 (기본 브라우저로 열림)
- **새로고침**: GitHub raw의 `data/listings.json`을 내려받아 앱 재설치 없이 최신 데이터 표시.
  네트워크가 없거나 실패하면 앱에 내장된 `assets/listings.json` 데이터로 자동 대체됩니다.

## 데이터 업데이트

매물·실거래 데이터는 이 저장소의 [`data/listings.json`](data/listings.json) 하나로 관리합니다.

1. `data/listings.json`을 최신 값으로 수정 (앱의 **새로고침** 버튼이 이 파일을 바로 읽습니다)
2. `main`에 커밋·푸시하면 GitHub Actions가 APK를 다시 빌드하고 `latest` 릴리스의 APK를 자동으로 갱신합니다.

APK에 내장될 데이터와 아이폰 웹앱(`docs/`) 데이터를 함께 맞추려면:

```bash
python3 tools/sync_assets.py
```

이 명령은 `data/listings.json`을 `app/src/main/assets/`와 `docs/`에 동기화하고, `docs/index.html`(iOS PWA 메타 태그 포함)과 `docs/.nojekyll`도 다시 만듭니다.

## 프로젝트 구조

```
data/listings.json                       # 단일 데이터 원본 (앱 새로고침 시 내려받는 파일)
app/src/main/
  AndroidManifest.xml
  java/kr/hillstate/unjeong59b/MainActivity.kt   # WebView 호스트 (외부 링크는 기본 브라우저로)
  assets/index.html                      # 앱 UI (단일 HTML/CSS/JS)
  assets/listings.json                   # 내장 데이터 사본 (sync_assets.py로 생성)
  assets/listings.js                     # 내장 데이터 (script 태그로 로드)
docs/index.html                          # GitHub Pages 아이폰 웹앱 UI (앱 index.html + iOS PWA 메타)
docs/listings.json, docs/listings.js     # 아이폰 웹앱 데이터 사본 (sync_assets.py로 생성)
docs/.nojekyll                           # GitHub Pages Jekyll 건너뛰기
docs/apple-touch-icon.png                # 홈 화면 아이콘
tools/sync_assets.py                     # data/listings.json -> assets + docs 동기화
.github/workflows/build-apk.yml          # APK 빌드 + Release 자동 게시
```

빌드 설정: Java 17 · Gradle 8.7 · Android Gradle Plugin 8.5.2 · Kotlin 1.9.24 · compileSdk/targetSdk 34 · minSdk 24

## 데이터 출처

- 매물·실거래: 네이버 페이 부동산 <https://fin.land.naver.com/complexes/113942>
- 시세: KB시세, 한국부동산원 시세 (네이버 부동산 시세 탭 표시값)
- 데이터 기준: 2026-12-23 13:05 (실거래 14:12 확인)
