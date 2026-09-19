# ✅ APNs 설정 가이드

- APNs(Apple Push Notification service)는 Apple이 제공하는 푸시 알림 전송 서비스이다.
- iOS 앱이 백그라운드/종료 상태여도, 서버가 APNs를 거쳐 디바이스에 알림을 보낼 수 있게 해준다.
- 절약학개론에서는 **"새로운 할인 매장이 등록되면 사용자에게 알림을 보낸다"** 는 요구사항을 구현하기 위해 도입했다.
- 핵심 흐름은 아래와 같다.
    - 서버(Spring Boot 등)가 `.p8` 키로 서명한 요청을 APNs 서버에 전송한다.
    - APNs가 해당 디바이스 토큰을 가진 기기로 알림을 전달한다.
    - 클라이언트(iOS 앱)는 최초 실행 시 발급받은 디바이스 토큰을 서버에 등록해둬야 한다.

> ⭐ APNs는 키(.p8) 1개로 해당 팀(Team) 소속의 여러 앱에 공통으로 사용할 수 있다. 앱마다 인증서를 새로 만들 필요가 없다는 뜻이다.
> 

## APNs 키 종류

Apple Developer의 `Certificates, Identifiers & Profiles → Keys` 메뉴에서 APNs용 키를 발급받을 수 있다. 이때 **환경(Environment)** 을 어떻게 구성하느냐에 따라 아래처럼 나눌 수 있다.

### 1. Sandbox 전용 키

- 개발 테스트 전용. Xcode에서 **Debug 빌드로 직접 설치한 앱**에서 알림을 테스트할 때 사용한다.
- 실기기에 Xcode로 직접 빌드해서 깔았다면, 그 앱은 Sandbox 환경으로 등록된다.
- 키 이름 예시 : `{프로젝트명}SandboxAPNs`

### 2. Sandbox + Production 겸용 키

- 실제 배포까지 염두에 둔 키. Sandbox와 Production 두 환경 모두에 사용 가능하다.
- 초기 개발 단계에서 "테스트도 하고, 나중에 배포도 이 키로 하고 싶다"면 이 방식을 선택하면 편하다.
- 키 이름 예시 : `{프로젝트명}APNs`

### 3. Production 전용 키

- App Store 또는 TestFlight로 배포된 앱 전용.
- 실제 사용자가 App Store/TestFlight를 통해 설치한 앱은 Production 환경으로 등록된다.
- 키 이름 예시 : `{프로젝트명}ProductionAPNs`

> 💀 주의사항
> 
> 
> Sandbox 키로 서명한 요청을 Production 디바이스 토큰에 보내거나, 반대로 Production 키를 Sandbox 토큰에 보내면 **알림이 전달되지 않는다.**
> 
> "빌드 방식(Xcode 직접 설치 vs TestFlight/App Store)"과 "사용하는 키의 환경"이 반드시 일치해야 한다는 점을 꼭 기억하자.
> 

**키 발급 시 공통으로 확인해야 할 정보**

| 항목 | 설명 |
| --- | --- |
| Key name | 식별을 위한 키 이름 (자유롭게 설정) |
| Key Description | 키에 대한 설명 |
| Key ID | Apple이 발급하는 고유 식별자 (10자리 영숫자) |
| Service | Apple Push Notifications Service (APNs) 체크 |
| File (.p8) | 다운로드되는 개인 키 파일. **딱 1번만 다운로드 가능하므로 즉시 안전한 곳에 백업해둘 것** |

> ⭐ .p8 파일은 재발급이 안 되고, 최초 1회만 다운로드할 수 있다. 분실 시 키를 폐기하고 새로 발급받아야 하므로, 발급 즉시 팀 내 비밀 저장소(1Password, 서버 환경변수 등)에 옮겨두는 습관이 중요하다.
> 

---

## APNs + FCM 연동 구조

절약학개론은 알림 발송 로직 자체는 **FCM(Firebase Cloud Messaging)** 을 경유하도록 구성했다. FCM 콘솔에 APNs 키를 등록해두면, 서버는 FCM API 하나만 호출해도 FCM이 내부적으로 APNs까지 알림을 전달해준다.

**FCM 콘솔에 등록해야 하는 정보**

| 항목 | 설명 |
| --- | --- |
| Bundle Identifier | 앱의 고유 번들 ID (예: `com.example.app`) |
| 업로드할 키 (.p8) | 위에서 발급받은 APNs 키 파일 |
| Key ID | 해당 키의 Key ID |
| Team ID | Apple Developer 계정의 Team ID (10자리) |

> 🤔 Key ID와 Team ID는 어디서 확인하나?
> 
> - Key ID → Apple Developer → Certificates, Identifiers & Profiles → Keys에서 발급한 키 상세 페이지
> - Team ID → Apple Developer → Membership 페이지 상단

이렇게 등록하면 FCM은 내부적으로 아래와 같은 흐름으로 동작한다.

1. 서버가 FCM 서버로 "이 디바이스 토큰에 알림 보내줘" 요청
2. FCM이 등록된 APNs 키로 서명해서 APNs 서버로 전달
3. APNs가 실제 디바이스로 알림 push

**서버 → FCM → APNs → 디바이스** 순서로 이어지는 구조라고 이해하면 된다.

---

## Xcode 프로젝트 설정

APNs를 사용하려면 Xcode 프로젝트에서도 Capability를 추가해줘야 한다.

1. Xcode 프로젝트 선택 → `Signing & Capabilities` 탭 이동
2. `+ Capability` 클릭 후 아래 두 가지 추가
    - **Push Notifications**
    - **Background Modes**
3. 추가된 `Background Modes` 항목에서 **Remote notifications** 체크

```swift
// AppDelegate 또는 App 진입점에서 원격 알림 등록 예시
func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
) -> Bool {
    UNUserNotificationCenter.current().delegate = self
    UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { granted, _ in
        guard granted else { return }
        DispatchQueue.main.async {
            application.registerForRemoteNotifications()
        }
    }
    return true
}

func application(
    _ application: UIApplication,
    didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
) {
    let tokenString = deviceToken.map { String(format: "%02x", $0) }.joined()
    // 이 tokenString을 서버에 전송해서 저장해두어야 함
}
```

> ⭐ didRegisterForRemoteNotificationsWithDeviceToken에서 받은 토큰은 앱을 재설치하거나 기기를 초기화하면 값이 바뀔 수 있다. "앱 최초 실행 시에만 보낸다"가 아니라, 토큰이 갱신될 때마다 서버에 다시 보내주는 것이 안전하다.
> 

---

## 정리하자면

- APNs 키는 **환경(Sandbox / Production / 겸용)** 에 맞춰 발급해야 하며, 앱의 빌드 방식과 반드시 일치시켜야 한다.
- `.p8` 키 파일은 최초 1회만 다운로드되므로 발급 즉시 안전하게 백업해야 한다.
- FCM을 경유하는 구조라면, FCM 콘솔에 `.p8` 키 + Key ID + Team ID + Bundle Identifier를 등록해두면 서버는 FCM API만 호출해도 된다.
- Xcode에서는 `Push Notifications` + `Background Modes(Remote notifications)` Capability를 반드시 추가해야 한다.
- 디바이스 토큰은 고정값이 아니므로, 갱신 시점마다 서버로 전송하는 로직을 함께 고려하자.