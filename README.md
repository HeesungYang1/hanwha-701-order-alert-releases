# 701 주문 알림 배포

이 공개 저장소에는 앱 설치 파일과 해당 버전의 변경 내용·SHA-256 정보만 게시합니다. 앱 소스와 개발 기록은 포함하지 않습니다.

## 현재 권장 버전

- Android [v1.0.18 APK](https://github.com/HeesungYang1/hanwha-701-order-alert-releases/releases/tag/v1.0.18): 준비 완료 화면이나 알림의 음료 수령 완료 버튼을 누르면 해당 주문의 남은 리마인드가 취소됩니다. 다음 실행에도 수령 상태가 표시됩니다. 에뮬레이터에서 앱과 알림창 버튼, 반복 중단, 재실행, 이전 버전 위 설치를 확인했습니다. 기존 서명을 유지했습니다. Windows 환경에서 물리 기기의 잠금 화면·소리·진동은 미검증입니다.
- iPhone [iOS v1.0.12](https://github.com/HeesungYang1/hanwha-701-order-alert-releases/releases/tag/ios-v1.0.12): 준비 완료 화면과 알림에 음료 수령 완료 버튼을 추가했습니다. 누르면 해당 주문의 남은 알림을 취소하고 수령 완료 상태를 저장합니다. 한국어 설명서를 갱신했습니다. iOS 시뮬레이터에서 수령·재실행·새 주문 화면을 검증했습니다. 미서명 IPA는 개인 서명이 필요합니다. 물리 iPhone의 잠금 화면 버튼 및 설치·소리·진 서명되지 않은 IPA이며 설치하려면 별도로 서명해야 합니다.
- 각 릴리스의 `SHA256SUMS`에서 내려받은 설치 파일의 SHA-256을 확인하세요.
- Samsung의 설치 보안 알림 발생 원인은 확인되지 않았습니다. 이 버전이 해당 경고를 해결한다고 보장할 수 없습니다. 경고를 우회하지 말고 Galaxy Store에서 보안 정책 업데이트를 확인한 뒤, 계속 나타나면 Samsung 공식 앱 검토를 요청하세요.

## 설치와 업데이트

Android 앱 안에서 새 버전이 표시되면 업데이트를 누르세요. 앱이 APK의 SHA-256, 앱 ID, 버전, 호환성 및 기존 서명을 확인한 뒤 Android 시스템 설치 화면을 엽니다. Android가 요청하면 이 앱의 ‘알 수 없는 앱 설치’를 허용하고 시스템 설치 확인에서 직접 승인해야 합니다.

iPhone용 IPA는 서명되지 않았으므로 파일을 눌러 바로 설치할 수 없습니다. Windows의 Sideloadly 등 도구와 본인의 Apple 계정으로 직접 서명·설치해야 합니다. 도구가 앱 ID를 바꾸면 화면 밖 감시가 제한될 수 있으므로 설치 후 앱의 설치 진단을 확인하세요.

<!-- CAFE701_RELEASE_MANIFEST_START -->
```json
{
  "schema": 1,
  "android": {
    "version": "1.0.18",
    "tag": "v1.0.18",
    "notes": "준비 완료 화면이나 알림의 음료 수령 완료 버튼을 누르면 해당 주문의 남은 리마인드가 취소됩니다. 다음 실행에도 수령 상태가 표시됩니다. 에뮬레이터에서 앱과 알림창 버튼, 반복 중단, 재실행, 이전 버전 위 설치를 확인했습니다. 기존 서명을 유지했습니다. Windows 환경에서 물리 기기의 잠금 화면·소리·진동은 미검증입니다.",
    "page": "https://github.com/HeesungYang1/hanwha-701-order-alert-releases/releases/tag/v1.0.18",
    "asset": {
      "name": "hanwha-701-order-alert-v1.0.18.apk",
      "url": "https://github.com/HeesungYang1/hanwha-701-order-alert-releases/releases/download/v1.0.18/hanwha-701-order-alert-v1.0.18.apk",
      "sha256": "fc0ab66d0b6102a34b63ae0be5d260842d9f98a95706f5d82148916d83609ebd"
    }
  },
  "ios": {
    "version": "1.0.12",
    "tag": "ios-v1.0.12",
    "notes": "준비 완료 화면과 알림에 음료 수령 완료 버튼을 추가했습니다. 누르면 해당 주문의 남은 알림을 취소하고 수령 완료 상태를 저장합니다. 한국어 설명서를 갱신했습니다. iOS 시뮬레이터에서 수령·재실행·새 주문 화면을 검증했습니다. 미서명 IPA는 개인 서명이 필요합니다. 물리 iPhone의 잠금 화면 버튼 및 설치·소리·진동은 Windows 시험 환경에서 미검증입니다.",
    "page": "https://github.com/HeesungYang1/hanwha-701-order-alert-releases/releases/tag/ios-v1.0.12",
    "asset": {
      "name": "hanwha-701-order-alert-ios-UNSIGNED.ipa",
      "url": "https://github.com/HeesungYang1/hanwha-701-order-alert-releases/releases/download/ios-v1.0.12/hanwha-701-order-alert-ios-UNSIGNED.ipa",
      "sha256": "cabb3e3f9be6fd876064f7f0b397dd81d4e0cdb60ec41c7cac6b11f26b42543c"
    }
  }
}
```
<!-- CAFE701_RELEASE_MANIFEST_END -->
