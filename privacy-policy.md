# KKOmacro 개인정보처리방침

시행일: 2026년 12월 4일 · 버전 2.0
앱 이름: KKOmacro (MyMacro Studio) · 패키지: `com.KKO.Macro.studio`
개인정보처리자: WOOJOOgames (강경호)
문의: rudggzzi@gmail.com

---

## 1. 요약

- KKOmacro는 **사용자가 만든 매크로(자동 터치)를 기기 안에서 실행**하는 앱입니다.
- 매크로 실행에 필요한 **화면 이미지·좌표·설정은 기기 저장 공간에만 저장**되며,
  개발자나 제3자의 서버로 **전송되지 않습니다**.
- 회원가입이 없고, 이름·전화번호·이메일·주소 같은 개인정보를 수집하지 않습니다.
- 광고·분석(트래픽 추적) SDK를 넣지 않았습니다.

## 2. 수집하지 않는 정보

다음 정보는 수집·저장·전송하지 않습니다.

- 이름, 생년월일, 전화번호, 이메일, 주소, 결제 카드 정보
- 주소록, 통화 기록, 문자 메시지, 사진·동영상 파일
- 위치 정보
- 앱 사용 기록·검색 기록을 외부로 보내는 분석 데이터

## 3. 기기에서만 처리되는 정보

### 3-1. 접근성 서비스 (AccessibilityService)

KKOmacro는 **다른 앱 화면을 읽고 터치·스와이프를 대신 실행**하기 위해 접근성 서비스를
사용합니다. 이 권한은 다음 목적에만 쓰입니다.

- 사용자가 지정한 위치를 누르거나 끌기(스와이프)
- 사용자가 지정한 이미지·픽셀 색을 화면에서 찾기
- 뒤로가기·홈·최근 앱·알림 패널 열기 같은 기기 동작 실행

화면에서 읽은 내용은 **메모리에서 매크로 판단에만 쓰이고 즉시 버려집니다.** 화면 캡처
이미지나 인식 결과를 파일로 저장하지 않고, 외부로 전송하지 않습니다.

### 3-2. 화면 캡처 (MediaProjection)

Android 11 미만이거나 사용자가 직접 켠 경우, 화면 인식을 위해 화면 공유(MediaProjection)
권한을 사용합니다. 캡처한 화면은 같은 목적으로만 메모리에서 쓰이고 저장·전송되지 않습니다.

### 3-3. 기기 안에 저장되는 데이터

- 매크로 작업(액션 목록, 좌표, 대기 시간, 조건, 변수)
- 잘라 둔 이미지 조각(보관함)
- 사용 설정(딜레이·반복·안전 정지·간단/상세 모드 등)
- 실행 로그(최근 실행 기록)
- 무료 체험 사용 횟수와 오늘의 무료 실행 시간

이 데이터는 앱을 삭제하면 함께 삭제됩니다. 다만 **무료 체험 횟수·오늘의 실행 시간**만은
앱 데이터를 삭제해도 초기화되지 않도록, 기기 고유값으로 서명한 작은 상태 파일
(`Download/KKOmacro/device_state.kkotrial`, Android 10 이상)에 함께 저장합니다.
이 파일에는 사용 횟수·사용 시간과 검증용 서명만 들어 있고, **어떤 개인정보도 들어 있지
않으며 외부로 전송되지 않습니다.** (앱을 삭제하면 이 파일도 함께 정리됩니다.)

사용자가 [내보내기]로 만든 `.kkomacro` 파일은 사용자가 고른 위치(기기 저장소·클라우드 앱)에
저장되며, 그 이후 관리는 사용자가 선택한 앱의 정책을 따릅니다.

### 3-4. 기기 인증 코드

지인 테스트 기간에는 허용된 기기인지 확인합니다. 앱은 기기의 `ANDROID_ID` 값을
해시(SHA-256)해 만든 **8자리 기기 코드**를 기기 안에서 계산합니다. 앱은 허용 기기 목록
파일을 내려받아 비교만 하며, **기기 코드나 기기 정보를 서버로 보내지 않습니다.**
허용 목록 파일은 공개 저장소(GitHub)에 있으며, 접속 과정에서 해당 서버가
IP 주소 등 통신에 필요한 기본 정보를 볼 수 있습니다.

### 3-5. 앱 위·변조 확인

앱이 변조되었는지 확인하기 위해 다음 정보를 **기기 안에서만** 확인합니다. 확인 결과는
기기 밖으로 전송되지 않습니다.

- 설치된 앱 중 **정해진 목록의 결제 우회·후킹 도구 패키지 이름**이 있는지
  (Lucky Patcher, Xposed, LSPosed, Magisk 등 16개로 한정하며, 그 밖의 앱 목록은 읽지 않습니다)
- 앱 자신의 서명 인증서 지문, 루팅(su) 파일 존재 여부, 실행 중인 앱 자신의 메모리 맵

변조가 확인되면 Pro 혜택(무제한 실행·결제 복원)만 잠기고, 앱의 나머지 기능은 무료 등급으로
계속 사용할 수 있습니다.

## 4. 제3자 제공 및 처리 위탁

- 개인정보를 제3자에게 판매·제공하지 않습니다.
- 결제가 필요한 유료 기능(Pro 구독)은 **Google Play 인앱 결제**를 통해 처리됩니다.
  결제·환불·구독 관리는 Google Play 정책과 Google의 개인정보처리방침을 따르며,
  KKOmacro는 카드 번호 같은 결제 수단 정보를 받지 않습니다. 앱은 "구독이 유효한지"만
  Play 결제 라이브러리를 통해 확인합니다.
- 앱 업데이트 알림과 허용 기기 목록 확인을 위해 GitHub의 공개 파일을 읽습니다.
  이때 GitHub이 접속 IP 등 통신에 필요한 기본 정보를 볼 수 있습니다.

## 5. 권한 목록과 사용 목적

| 권한 | 목적 |
| --- | --- |
| 접근성 서비스 | 매크로 실행(터치·스와이프·기기 동작), 화면 인식 |
| 다른 앱 위에 표시 | 게임·앱 화면 위에 플로팅 컨트롤러와 마커 표시 |
| 화면 캡처(MediaProjection) | 이미지·픽셀 인식용 화면 읽기 |
| 알림 | 실행 중 상태·자동 정지 안내 표시 |
| 배터리 최적화 제외(선택) | 장시간 실행 시 시스템이 앱을 종료하지 않게 함 |
| 방해금지 접근(선택) | 실행 중 알림 방해 금지, 정지 시 원래 상태로 복원 |
| 인터넷 | 업데이트 알림, 허용 기기 목록 확인, 인앱 결제 |

모든 권한은 사용자가 직접 켜고 끌 수 있고, 끄면 해당 기능만 동작하지 않습니다.

## 6. 아동의 개인정보

KKOmacro는 만 14세 미만 아동을 대상으로 하지 않으며, 아동의 개인정보를 수집하지 않습니다.

## 7. 보관 및 파기

- 기기에 저장된 데이터는 앱 삭제 또는 앱 안의 작업 삭제 기능으로 지워집니다.
- 개발자가 별도로 보관하는 사용자 데이터가 없으므로 파기할 서버 데이터도 없습니다.

## 8. 사용자의 권리

사용자는 언제든지 앱 설정에서 권한을 끄거나, 작업·이미지·로그를 삭제하거나, 앱을
삭제해 저장된 모든 데이터를 지울 수 있습니다.

## 9. 방침의 변경

이 방침이 바뀌면 앱 업데이트 공지와 이 문서의 시행일을 통해 알립니다.

## 10. 문의

- 개인정보처리자: WOOJOOgames (강경호)
- 이메일: rudggzzi@gmail.com
- 앱: KKOmacro (`com.KKO.Macro.studio`)

---

### 참고: Google Play 접근성 API 사용 고지 (심사 제출용 문구)

> KKOmacro는 사용자가 만든 자동화(매크로)를 실행하기 위해서만 접근성 서비스를 사용합니다.
> 앱은 사용자가 지정한 화면 위치를 누르거나 끌고, 사용자가 지정한 이미지·픽셀을 화면에서
> 찾는 데 이 권한을 씁니다. 화면에 표시된 개인 정보나 다른 앱의 내용을 수집·저장·전송하지
> 않으며, 광고나 사용자 추적에 사용하지 않습니다. 접근성 권한은 앱 첫 화면에서 사용 목적을
> 안내한 뒤 사용자가 직접 켜도록 되어 있습니다.

---

## English summary

**KKOmacro (MyMacro Studio)** — package `com.KKO.Macro.studio`
Data controller: WOOJOOgames (Kang Gyeong-ho) · Contact: rudggzzi@gmail.com
Effective date: December 4, 2026 · Version 2.0

- The app runs macros the user creates. Screen images, coordinates, settings, logs, and images
  the user crops are stored **only on the device** and are never sent to us or to third parties.
- We do not collect names, phone numbers, email addresses, addresses, payment details,
  contacts, messages, photos, or location. There is no account and no ad or analytics SDK.
- Accessibility service and screen capture are used only to tap, swipe, and recognize the screen
  as the user configured. Captured content is processed in memory and discarded; it is not stored
  or transmitted.
- Payments for the Pro subscription are handled by Google Play Billing. We never see card details.
- Free-trial usage and today's free run time are stored in a small signed file
  (`Download/KKOmacro/device_state.kkotrial`, Android 10+) as well as in app storage so that
  deleting app data does not reset them. That file contains only counters and a signature.
- To detect tampering, the app checks, on the device only, a fixed list of 16 known patching or
  hooking tool package names, its own signing certificate, root (su) files, and its own process
  memory map. Results never leave the device. If tampering is found, Pro benefits are locked and
  the app keeps working on the free tier.
- The app reads a public GitHub file for update notices and the allowed-device list; GitHub may see
  the connecting IP address as part of normal network communication.
- You can revoke any permission in Android settings, delete your jobs, images, and logs in the app,
  or uninstall the app to remove all locally stored data.
