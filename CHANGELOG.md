## 2026-12-06
1. Flutter 3.50.1 / Dart 3.14.0 SDK 최신화
   - `pubspec.yaml` Dart SDK 제약 조건 변경: `>=3.0.0 <4.0.0` -> `^3.14.0`
   - `analysis_options.yaml`에 빌드 및 플랫폼 디렉터리 제외 규칙 추가
2. 주요 패키지 업데이트 내역
   - `camera`: `^0.11.1` (`0.11.1`) -> `^0.12.2` (`0.12.2`)
   - `google_mlkit_text_recognition`: `^0.15.0` (`0.15.0`) -> `^0.17.1` (`0.17.1`)
   - `image_picker`: `^1.1.2` (`1.1.2` -> `1.2.4`)
   - `path_provider`: `^2.1.5` (`2.1.5` -> `2.1.6`)
   - `path`: `^1.9.1` (`1.9.1` 유지)
   - `flutter_lints`: `^6.0.0` (`6.0.0` 유지)
3. 코드 마이그레이션 및 플랫폼(Android/iOS) 설정 업데이트
   - `lib/camera_view_page.dart`: `super.key` 파라미터 적용 및 `if` 문 중괄호 스타일 정리 (스타터 강의용 스텁 코드 및 import 보존)
   - Android (`android/gradle/wrapper/gradle-wrapper.properties`, `android/settings.gradle.kts`, `android/app/build.gradle.kts`):
     - Gradle Wrapper `8.12` -> `9.5.0`
     - AGP `8.7.3` -> `9.3.1`, Kotlin `2.1.0` -> `2.4.20`
     - AGP 9 내장 Kotlin 지원에 맞춰 `id("kotlin-android")` 제거 및 `JavaVersion.VERSION_17`, `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }` 적용
   - iOS (`ios/Podfile`): `google_mlkit_text_recognition` 0.17.1 요구사항에 맞춰 `platform :ios, '15.5'` 활성화
4. 정적 분석(`flutter analyze`) 결과
   - 에러 0건 (스타터 프로젝트의 미사용 import/스텁 메서드 관련 warning 13건 및 Flutter 3.50.1 `material.dart` deprecation 등 info 6건만 유지)

## 2025-05-31
1. 프로젝트 의존성 최신화
2. 빌드시 win32 오류 관련 수정
3. android 폴더 최신화