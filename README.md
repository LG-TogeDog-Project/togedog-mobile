# TogeDog Mobile

시각·청각장애인 보호자가 반려견과 안전하게 산책하고 건강 데이터를 확인할 수 있도록 설계한 Flutter 모바일 앱입니다.

## Implemented Screens

- ThinQ 전환 및 서비스 인트로
- 접근성 안내 방식 선택
- 약관·권한·반려견 프로필·웨어러블 연결 온보딩
- 홈 대시보드와 산책 캘린더
- 산책 시작·진행·종료 흐름
- 실시간 객체 탐지와 위험 배너
- TTS·진동·텍스트 알림
- 일간·주간·월간 리포트
- 알림 목록과 마이페이지

## Accessibility

- 음성 안내: `flutter_tts`
- 촉각 안내: `vibration`
- 텍스트 위험 배너
- 사용자 안내 모드와 동의 상태 로컬 저장
- 접근성 라벨 및 화면 읽기 흐름을 고려한 UI 구조

## Architecture

```mermaid
flowchart LR
    UI[Flutter Screens] --> Store[Local Stores]
    UI --> Service[App Services]
    Service --> AI[On-device Detection]
    Service --> API[FastAPI Client]
    Service --> Alert[TTS · Vibration · Text]
    API --> Report[Walk / Danger / Report Data]
```

## Run

```bash
flutter pub get
flutter run --dart-define=TOGEDOG_API_BASE_URL=http://127.0.0.1:8000
```

Android Emulator에서는 일반적으로 `http://10.0.2.2:8000`을 사용합니다.

```bash
flutter run --dart-define=TOGEDOG_API_BASE_URL=http://10.0.2.2:8000
```

## Model Asset

공개 저장소에는 대용량 TFLite 모델을 포함하지 않습니다. 로컬 실행 시 승인된 모델 파일을 아래 경로에 배치합니다.

```text
assets/deep_learning/best_v3_float16.tflite
```

모델 파일의 라이선스와 배포 권한을 확인한 뒤 Release 또는 별도 모델 저장소로 제공하는 방식을 권장합니다.

환경음 분석 서비스는 확장 실험 코드이며, MVP와 공개 모델 배포 범위에는 포함하지 않습니다. 해당 실험을 활성화하려면 별도로 승인된 YAMNet 모델이 필요합니다.

```text
assets/deep_learning/yamnet.tflite
```

## Main Structure

```text
lib/
├── services/
├── widgets/
├── main_onboarding_00.dart ... main_onboarding_14.dart
├── home_01.dart
├── walk_01.dart ... walk_04.dart
├── report_01.dart ... report_03.dart
├── mypage_01.dart ... mypage_03.dart
├── walk_ai_manager.dart
├── walk_session.dart
└── togedog_accessibility.dart
```

## Security

API 주소는 소스에 고정하지 않고 `--dart-define`으로 주입합니다. Firebase 설정 파일, 토큰, 인증서와 서명 키는 커밋하지 않습니다. 화면 예시 계정은 `example.com` 도메인의 명시적인 더미 값만 사용하며, iOS 개발팀 서명 설정은 각 개발자의 로컬 환경에서 지정합니다.
