# Flutter Firebase 설정 가이드

## 목차
1. [사전 준비](#1-사전-준비)
2. [Firebase 프로젝트 생성](#2-firebase-프로젝트-생성)
3. [FlutterFire 설정](#3-flutterfire-설정)
4. [플랫폼별 설정](#4-플랫폼별-설정)
5. [Flutter 코드 설정](#5-flutter-코드-설정)
6. [설정 과정 시퀀스](#6-설정-과정-시퀀스)
7. [문제 해결](#7-문제-해결)

## 1. 사전 준비
### 필요한 도구
- Firebase CLI 설치
```bash
curl -sL https://firebase.tools | bash
```
- FlutterFire CLI 설치
```bash
dart pub global activate flutterfire_cli
```

### 필요성
- Firebase CLI: Firebase 프로젝트 관리 및 설정을 위한 커맨드라인 도구
- FlutterFire CLI: Flutter 앱과 Firebase를 쉽게 연동하기 위한 자동화 도구

## 2. Firebase 프로젝트 생성
### Firebase Console 설정
1. [Firebase Console](https://console.firebase.google.com/) 접속
2. 새 프로젝트 생성
3. 프로젝트 이름 설정 (예: daily-receipt)
4. Google Analytics 설정 (선택사항)

### 필요성
- Firebase 서비스 사용을 위한 기본 프로젝트 환경 구축
- 각 플랫폼별 앱 등록을 위한 기반 마련

## 3. FlutterFire 설정
### 실행 명령어
```bash
flutterfire configure
```

### 진행 과정
1. Firebase 계정 로그인
2. Firebase 프로젝트 선택
3. 플랫폼 선택 (Android/iOS)
4. Firebase 설정 파일 자동 생성

### 생성되는 파일들
1. `lib/firebase_options.dart`
   - Firebase 초기화에 필요한 플랫폼별 설정 정보
   - 환경별(dev/prod) 설정 가능

2. Android 설정 파일들
   - `android/app/google-services.json`
   - Firebase Android 구성 파일
   - 앱 식별자, API 키 등 포함
   - 공개 저장소에 포함해도 안전 (클라이언트용 공개키)

3. iOS 설정 파일들
   - `ios/Runner/GoogleService-Info.plist`
   - Firebase iOS 구성 파일
   - 번들 ID, API 키 등 포함
   - 공개 저장소에 포함해도 안전 (클라이언트용 공개키)

### 필요성
- 플랫폼별 Firebase 설정 자동화
- 수동 설정 시 발생할 수 있는 오류 방지
- 개발/프로덕션 환경 분리 용이

## 4. 플랫폼별 설정
### Android 설정
#### build.gradle (프로젝트 수준)
```gradle
buildscript {
    dependencies {
        classpath 'com.google.gms:google-services:4.3.15'
    }
}
```

#### build.gradle (앱 수준)
```gradle
apply plugin: 'com.google.gms.google-services'
```

### iOS 설정
#### Podfile 설정
```ruby
platform :ios, '12.0'  # 최소 iOS 버전 설정
```

#### Info.plist 설정
- URL Schemes 추가 (소셜 로그인용)
- 필요한 권한 설정

### 필요성
- 플랫폼별 특성에 맞는 필수 설정 구성
- 소셜 로그인 등 추가 기능 사용을 위한 기반 설정

## 5. Flutter 코드 설정
### Firebase 초기화
```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Firebase 초기화 (환경별 설정)
  await Firebase.initializeApp(
    options: flavor == 'prod' 
      ? DefaultFirebaseOptions.currentPlatform  // Production
      : DefaultFirebaseOptions.currentPlatform, // Development
  );
  
  runApp(MyApp());
}
```

### 필요성
- 앱 시작 시 Firebase 서비스 초기화
- 환경(dev/prod)별 적절한 설정 적용

## 6. 설정 과정 시퀀스
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CLI as FlutterFire CLI
    participant FB as Firebase Console
    participant App as Flutter App
    
    Dev->>CLI: flutterfire configure
    CLI->>FB: 프로젝트 정보 요청
    FB-->>CLI: 프로젝트 정보 반환
    CLI->>App: firebase_options.dart 생성
    CLI->>App: 플랫폼별 설정 파일 생성<br>(google-services.json, GoogleService-Info.plist)
    
    Dev->>App: Firebase 패키지 추가<br>(pubspec.yaml)
    Dev->>App: 플랫폼별 설정 추가<br>(build.gradle, Podfile)
    
    App->>FB: Firebase.initializeApp()
    FB-->>App: 초기화 완료
    
    Note over App,FB: 이후 Firebase 서비스 사용 가능
```

## 7. 문제 해결
### 일반적인 문제들
1. SHA 인증서 지문 문제
   - 소셜 로그인 사용 시 필요
   - debug/release 키스토어 각각 등록 필요
   ```bash
   cd android
   ./gradlew signingReport
   ```

2. iOS 빌드 실패
   - Pod 설치 확인: `cd ios && pod install`
   - 최소 iOS 버전 확인
   - 권한 설정 확인 (Info.plist)

3. Android 빌드 실패
   - Gradle 설정 확인
   - 패키지명 일치 확인
   - minSdkVersion 확인

### Firebase 구성 파일 보안
- `google-services.json`과 `GoogleService-Info.plist`는 클라이언트용 공개키 포함
- [Firebase 팀의 공식 입장: 공개 저장소에 포함해도 안전](https://firebase.google.com/docs/projects/api-keys#faq-required-apis-for-restricted-firebase-api-key)
- 실제 보안은 Firebase Console의 Security Rules로 관리
- 추가 보안이 필요한 경우 Firebase App Check 사용 고려