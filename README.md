# 연표 노선도 (안드로이드 앱)

웹앱(`app/src/main/assets/index.html`)을 WebView로 감싼 안드로이드 프로젝트예요.
GitHub Actions가 APK를 만들어 줘요.

## APK 받는 방법
1. GitHub에서 새 저장소를 만들어요.
2. 이 폴더의 **모든 파일(.github 폴더 포함)**을 저장소에 올려요.
3. 저장소의 **Actions** 탭 → **Build APK** → **Run workflow**를 눌러요. (main에 올리면 자동 실행돼요)
4. 끝나면 실행 결과 맨 아래 **Artifacts**의 `timeline-metro-apk`를 내려받아 압축을 풀어요.
5. `app-debug.apk`를 폰으로 옮겨 설치해요. ("출처를 알 수 없는 앱" 허용이 필요할 수 있어요.)

## 웹앱을 고쳤을 때
`app/src/main/assets/index.html` 파일만 새 버전으로 바꿔 올리면 돼요.

## 참고
- 데이터는 앱 안에 자동 저장돼요(앱을 지우면 같이 지워지니, 설정의 내보내기로 백업해 두세요).
- 이 APK는 디버그 서명이에요. 스토어에 올리려면 릴리스 서명이 필요해요.
- 안드로이드 8.0(API 26) 이상에서 설치돼요.
