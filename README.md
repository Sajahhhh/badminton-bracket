# Badminton Bracket 🏸

배드민턴 모임의 코트 현황판 · 대진표 웹앱입니다. 브라우저에서 바로 쓰거나, Android APK로 설치해 사용할 수 있습니다.

## 기능

- **코트 현황판**: 3개 코트의 경기 중/입장 대기/비어 있음 상태와 경기 타이머
- **대기줄**: 복식 경기(2 vs 2) 대기 순서 관리, 빈 코트에 자동 배정
- **조 편성**: 참석자 중 4명을 순서대로 탭해 A팀 2명 / B팀 2명 편성
- **자동 음성 안내**: 지정 시간(5~25분)이 지나면 대기 1번 경기를 5초 간격 3회 방송 (기기의 음성 안내 지원 필요, 🔊 소리 테스트 버튼으로 확인)
- **회원 관리 / 참석자 관리**: 회원 등록·수정·삭제, 게스트 추가
- **새 모임 시작**: 코트·대기줄 초기화 및 게임 수 리셋

## 개인정보 안내

이 저장소의 앱은 **회원 명단과 참석자 데이터가 비어 있는 상태**로 시작합니다. 이름·전화번호 같은 입력값은 브라우저 또는 기기의 `localStorage`에만 저장되며, 서버나 저장소로 전송되지 않습니다.

## 폴더 구조

```
badminton-bracket/
├─ www/index.html                 # 앱 본체 (HTML/CSS/JS 단일 파일)
├─ capacitor.config.json          # Capacitor 설정 (appId: com.sajahhhh.badmintonbracket)
├─ package.json                   # Capacitor 의존성
└─ .github/workflows/build-apk.yml # GitHub Actions APK 자동 빌드
```

## 웹에서 바로 사용하기

`www/index.html`을 브라우저로 열면 됩니다. 또는 GitHub Pages 등 정적 호스팅에 `www` 폴더를 올려 사용할 수 있습니다.

## APK 다운로드 및 설치

1. GitHub 저장소의 **Actions** 탭으로 이동합니다.
2. **Build Android APK** 워크플로우의 최신 성공(초록색) 실행을 엽니다.
3. 페이지 아래 **Artifacts**에서 `badminton-bracket-apk`를 다운로드합니다.
4. 압축을 풀면 `app-debug.apk`가 나옵니다. Android 기기에서 설치합니다(출처를 알 수 없는 앱 설치 권한 필요).

## 직접 APK 빌드하기

Node.js 20 이상과 JDK 17, Android SDK가 설치된 환경에서:

```bash
npm install
npx cap add android
cd android
chmod +x gradlew
./gradlew assembleDebug
# 결과: android/app/build/outputs/apk/debug/app-debug.apk
```

- `debug` 빌드이므로 Android SDK 빌드 도구가 포함된 환경이 필요합니다.
- Android Studio에서 `android` 폴더를 열어 실행하거나 릴리스 빌드할 수도 있습니다.

## 기술 스택

- 순수 HTML / CSS / JavaScript (빌드 단계 없는 단일 파일)
- [Capacitor](https://capacitorjs.com/) 6 (Android WebView 래핑)
- GitHub Actions (ubuntu-latest, Node 20, Temurin JDK 17)
