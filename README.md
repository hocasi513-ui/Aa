# 사내 셔틀버스 (Android WebView 앱)

냉장고동 → 한마음 프라자 사내 셔틀버스 운행시간표를 오프라인으로 보여 주는 안드로이드 앱입니다.
`app/src/main/assets/index.html` 단일 파일에 모든 화면과 아이콘이 들어 있어 인터넷 없이 동작합니다.

## 구성

| 항목 | 값 |
|---|---|
| 패키지명 | `com.eodongi.shuttlebus` |
| 앱 이름 | 사내 셔틀버스 |
| minSdk / targetSdk / compileSdk | 24 / 34 / 34 |
| 주요 파일 | `app/src/main/java/com/eodongi/shuttlebus/MainActivity.java` |
| 화면 | `app/src/main/assets/index.html` (WebView) |
| 전화 버튼 | `tel:` 링크 → `Intent.ACTION_DIAL` 로 다이얼러 열기 |

## APK 빌드

`main` 브랜치에 푸시하면 GitHub Actions(`.github/workflows/build-apk.yml`)가
`gradle :app:assembleDebug` 로 Debug APK를 빌드하고,
`shuttle-bus-apk` artifact(안에 `사내셔틀버스-debug.apk`)로 올립니다.
GitHub 저장소의 **Actions** 탭에서 실행을 누르거나(`workflow_dispatch`) 결과를 내려받을 수 있습니다.

- AGP 8.5.2 + Gradle 8.7 + JDK 17
- 외부 라이브러리 의존성 없음 (Android 기본 프레임워크만 사용)
