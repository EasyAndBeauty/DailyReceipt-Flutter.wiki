# Flutter Flavor 설정 가이드

## 목차
1. [Flavor 개요](#1-flavor-개요)
2. [Android 설정](#2-android-설정)
3. [iOS 설정](#3-ios-설정)
4. [Flutter 코드 설정](#4-flutter-코드-설정)
5. [실행 방법](#5-실행-방법)

## 1. Flavor 개요

### 필요성
- 개발/프로덕션 환경 분리
- 서로 다른 앱 아이콘, 앱 이름 사용
- 각 환경별 API 엔드포인트 분리
- Firebase 등 서비스 환경 분리

### 설정할 Flavor
- dev: 개발 환경
- prd: 프로덕션 환경

## 2. Android 설정

### app/build.gradle
```gradle
android {
    namespace "com.easyandbeauty.daily_receipt" // app/src/kotlin 하위 MainActivity랑 같은 pakeage를 사용

    flavorDimensions "environment"

    productFlavors {
        dev {
            dimension "environment"
            resValue "string", "app_name", "DailyReceipt.dev"
            // applicationIdSuffix ".dev" // suffix는 firebase 별로 따로 설정해야하기 때문에 임시적으로 삭제
        }
        prod {
            dimension "environment"
            resValue "string", "app_name", "DailyReceipt.prd"
            // applicationIdSuffix ".prd" // suffix는 firebase 별로 따로 설정해야하기 때문에 임시적으로 삭제
        }
    }

    compileSdkVersion flutter.compileSdkVersion
    ndkVersion flutter.ndkVersion

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }

    kotlinOptions {
        jvmTarget = '1.8'
    }

    defaultConfig {
        applicationId "com.easyandbeauty.daily_receipt"
        minSdkVersion 23 // firebase 설정
        targetSdkVersion flutter.targetSdkVersion
        versionCode flutterVersionCode.toInteger()
        versionName flutterVersionName
    }
}
```

### 프로젝트 구조
```
📦app
 ┣ 📂src
 ┃ ┣ 📂debug
 ┃ ┃ ┗ 📜AndroidManifest.xml
 ┃ ┣ 📂main
 ┃ ┃ ┣ 📂kotlin
 ┃ ┃ ┃ ┗ 📂com
 ┃ ┃ ┃ ┃ ┗ 📂example
 ┃ ┃ ┃ ┃ ┃ ┗ 📂app
 ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MainActivity.kt
 ┃ ┃ ┣ 📂res
 ┃ ┃ ┃ ┣ 📂drawable
 ┃ ┃ ┃ ┣ 📂mipmap-hdpi
 ┃ ┃ ┃ ┣ 📂values
 ┃ ┃ ┃ ┗ 📂values-night
 ┃ ┃ ┗ 📜AndroidManifest.xml
 ┃ ┗ 📂profile
 ┃ ┃ ┗ 📜AndroidManifest.xml
 ┣ 📜build.gradle
 ┗ 📜google-services.json
```

이 구조에서는 flavor별 리소스를 build.gradle의 resValue를 통해 관리합니다. 

## 3. iOS 설정

### Xcode Configuration
1. Project Navigator 열기
2. Runner 프로젝트 선택
3. Info 탭에서 Configurations 설정

#### Configuration 스키마 추가 (target은 같은 Runner)
- Debug-dev
- Debug-prd
- Release-dev
- Release-prd

### dev, prd 스키마에서 스키마 수정
스키마와 Build Configyration이 일치하도록 설정
- dev => Debug-dev, Release-dev
- prd => Debug-prd, Release-prd
 

## 4. Flutter 코드 설정

### config/environment.dart
```dart
enum Environment {
  dev,
  prd,
}
```

### config/app_config.dart
```dart
import 'dart:io' show Platform;
import 'environment.dart';

class AppConfig {
  final String baseUrl;
  final Environment environment;

  const AppConfig._({
    required this.baseUrl,
    required this.environment,
  });

  static late AppConfig instance;

  static String _getDevBaseUrl() => Platform.isAndroid 
    ? 'http://10.0.2.2:8000' 
    : 'http://127.0.0.1:8000';

  static AppConfig _createConfig(Environment env) => AppConfig._(
    baseUrl: env == Environment.dev 
      ? _getDevBaseUrl()
      : 'https://api.example.com',
    environment: env,
  );

  static void initialize(Environment env) {
    instance = _createConfig(env);
  }
}
```

### main.dart

터미널 실행시 사용되는 FLAVOR 변수를 읽어서 enviroment가 분기됨

```dart
const String flavor = String.fromEnvironment('FLAVOR', defaultValue: 'dev');

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // AppConfig 초기화
  AppConfig.initialize(
    flavor == 'prod' ? Environment.prod : Environment.dev,
  );

  print('✅ FLAVOR: $flavor');
  print('✅ AppConfig: ${AppConfig.instance.environment}');

  runApp(MyApp());
}
```

## 5. 실행 방법

### 커맨드라인으로 실행
```bash
# 개발 환경
flutter run --flavor dev -t lib/main.dart --dart-define=FLAVOR=dev

# 프로덕션 환경
flutter run --flavor prod -t lib/main.dart --dart-define=FLAVOR=prod
```


## 주의사항

### 1. Firebase 설정
- 환경별로 다른 Firebase 프로젝트 사용 권장
- firebase_options.dart에서 환경별 설정 분리 (추후 dotenv 추가후 작업)

### 2. 앱 서명
- 개발/프로덕션 환경별 다른 키스토어 사용 고려
- 키스토어 파일은 git에 포함하지 않음

### 3. API 엔드포인트
- 환경별로 다른 서버 주소 사용
- Android 에뮬레이터에서는 localhost 대신 10.0.2.2 사용

### 4. 환경별 구성
```mermaid
graph TB
    A[Flutter App] --> B{Flavor}
    B -->|dev| C[개발 환경]
    B -->|prod| D[프로덕션 환경]
    
    C --> E[개발 서버]
    C --> F[개발용 Firebase]
    C --> G[테스트용 API 키]
    
    D --> H[프로덕션 서버]
    D --> I[프로덕션용 Firebase]
    D --> J[실제 API 키]
```

이 설정을 통해 하나의 코드베이스로 개발 환경과 프로덕션 환경을 완벽하게 분리하여 관리할 수 있습니다.