# Android 프로젝트 관리
## Andorid 로컬 구동 및 준비
### 로컬 환경의 자바 버전 확인
#### 공통
- 설치되어있는 JDK 버전 확인
  - 11 혹은 17 버전 사용권장
- Android Studio의 SDK 버전 확인
  - 34 버전 사용 
  - `메뉴 - Tools - Languages & Frameworks - Android SDK` 에서 다음 항목들이 체크되어있고 설치 되어있는지 확인
![image](https://github.com/user-attachments/assets/cd240f97-4fbb-4f5b-bb55-f2f1acdd09cf)
![image](https://github.com/user-attachments/assets/fe913237-5610-408e-9365-70ddcb251955)

## 버전 관리
- versionCode : Play Store용 내부 버전 번호. 이전에 업로드 한 버전 보다 반드시 더 높은 숫자여야함.
- versionName : 사용자에게 표시되는 버전. versionCode와 일치하지 않아도 됨.

## 수동 빌드 방법
- pubspec.yml 파일과 `build.gradle.kts`파일의 다음 항목을 수정
```
// pubspec.yml
version: 1.0.0+_이전 숫자보다 하나 더 높은 숫자로 수정_
```
```kts
// build.gradle.kts
android {
 // ...
    defaultConfig {
        // ...
        minSdk = flutter.minSdkVersion
        targetSdk = flutter.targetSdkVersion
        versionCode = _이전 숫자보다 하나 더 높은 숫자로 수정_
        versionName = flutter.versionName
    }
}
```
- 팀 디코에서 jks 파일 다운로드
- 메뉴 - Build - Generate Signed App Bundle or APK 선택
- Android App Bundle 선택
- 패스워드, jks 위치 설정
- Build Variants : release 선택
- `Create`