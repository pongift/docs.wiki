# Pongift SDK iOS GUIDE 

## 1. 기본 설정

1)  Project 의 info.plist 에 아래 스크린샷 처럼
App Transport Security Settings 에 Allow Arbitrary Loads 추가 후 YES 로 설정합니다.
.

2) PongiftSDK.framework 파일을 드래그 하여 프로젝트에 추가합니다.
    * PongiftSDK.framework 파일을 다운로드 하실때 시뮬레이터용과 실제 iOS 디바이스용 2가지를 구분하여 사용해주셔야합니다.  
(디바이스용은 시뮬레이터에서 빌드되지 않습니다.)
.

3) PongiftSDK.framework 파일 추가시 아래 스크린샷 처럼 Copy items if needed 를 체크합니다.


4) Project 네비게이터의 -> General탭으로 이동후 Embedded Binaries에 다음과 같이 PongiftSDK.framework를 추가합니다


## 2. 선물 하기 

1) App 의 info.plist 의 LSApplicationQueriesSchemes Array를 추가후 다음과 같이 ISP 결제 앱 스키마를 추가합니다.  
(이 과정은 신용카드, 계좌이체 결제시 필요한 앱 URL 목록입니다.)



2) Target 프로젝트의 Info 탭으로 이동하여 앱의 URL Types에 앱의 App URL Schemes를 설정합니다.  
(이과정은 신용카드결제 앱에서 결제완료후 리턴을 위한 개발앱의 URL 스키마를 설정하는 과정입니다.)
	* 아래 예에서는 데모앱의 BundleId와 앱이름으로  URL Schemes를 설정하였습니다.  
    만약 사용하고 계신 URL Schemes가 있다면 그대로 사용하셔도 무방합니다.



3) PongiftSDK의  기본 설정을 마치신 후 AppDelegate.m 다음과 같이 초기설정 코드를 작성합니다.
```objectivec
	- Objective-C

		#import <PongiftSDK/PongiftSDK.h>

		- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    

		    PongiftAgent *agent = [PongiftAgent sharedInstance];
    
		    // 폰기프트 SDK를 사용하기 위한 초기 설정입니다. (필수)

		    [agent setAccessKey:@"발급받은 액세스키"];
		    [agent setAppUrlScheme:@“2)에서 설정한 URL Schemes“];  // Ex) [agent setAppUrlScheme:@“pongifts2://”]
			[agent initializePongiftWithCompletion:^(bool completion) {
        
			        if (completion) {
            
            				NSLog(@"Initalize success");
	      			}
   			 }];
    
    
		    return YES;
		}
```
---
```swift	
	- Swift

		import PongiftSDK

  		func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        

	        let agent = PongiftAgent.sharedInstance()!

        		// 폰기프트 SDK를 사용하기 위한 초기 설정입니다. (필수)        
	        agent.accessKey = "발급받은 액세스키";
    		    agent.appUrlScheme = "pongiftTest://";
        
	        agent.initializePongift { (complete) in
            		
				if complete {
                
                		Swift.debugPrint("Initialize success")
            		}

    		    }
        
    		    return true
	    }
```
4) 선물하기 기능을 추가할  ViewController에서 선물하기 컨트롤러를 호출하는 코드입니다.
```objectivec
	- Objective-C

		@interface ViewController ()

		@end

		@implementation ViewController

		- (void)viewDidLoad {
	    [super viewDidLoad];
    

		}
		- (IBAction)openPongiftVC:(id)sender {
    
    			// 폰기프트 선물하기기능을 위한 컨트롤러 호출
		    PongiftAgent *agent = [PongiftAgent sharedInstance];
		    [agent openPongiftViewController:self];
		}
```
---
```swift

	- Swift
		
		class ViewController: UIViewController {

		    override func viewDidLoad() {
        		super.viewDidLoad()
        
        
   		 }

   		 @IBAction func openPongiftViewController(_ sender: AnyObject) {
   		     
    			// 폰기프트 선물하기기능을 위한 컨트롤러 호출
    		    PongiftAgent.sharedInstance().openPongiftViewController(self)
    		}

		}
```
## 3. 기념일 알림 (선택)

* 기념일 알림은 사용자의 연락처에 저장된 기념일 데이터를 로컬알림으로 등록하여 사용자 휴대폰에 알림을 전송합니다. 따라서 사용자가 연락처 접근권한과 푸시알림 동의를 모두 허용했을 경우에만
알림이 전송 됩니다.

1) 연락처 접근을 위하여 info.plist에 Privacy - Contacts Usage Description 을 다음과 같이 추가합니다.



2) AppDelegate.m 으로 이동하여 다음과 같이 푸시알림과 연락처 접근 권한을 얻는 코드를 추가합니다. (만약 자체앱에서 권한요청을 따로 관리하고 있다면 추가하지 않으셔도됩니다.)

```objectivec
	- Objective-C

		#import <PongiftSDK/PongiftSDK.h>


		- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    

		    PongiftAgent *agent = [PongiftAgent sharedInstance];
    
		    // 기념일 알림을 사용할 경우 (선택)
		    // 기념일 알림을 사용하기위해 연락처접근과, 알림허용 권한을 요청합니다.
		    [agent requestAccessPermissions];

		    return YES;

		}
```
---

```swift	
	- Swift

		import PongiftSDK

    		func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
	        
	        // 폰기프트 SDK를 사용하기 위한 초기 설정입니다. (필수)
    		    let agent = PongiftAgent.sharedInstance()!
        

        
        		// 기념일 알림을 사용할 경우 (선택)
	        // 기념일 알림을 사용하기위해 연락처접근과, 알림허용 권한을 요청합니다.
    		    agent.requestAccessPermissions()
        
        		return true
    		}
```
3) AppDelegate.m 에 로컬 알림 스케줄과 알림 시 팝업을 추가하는 코드입니다. 
	* 팝업은 기념일 알림에 관한 로컬 알림에 대해서만 호출됩니다. 자체 앱에서 사용하는 로컬 알림에 전혀 영향을 주지 않습니다.

```objectivec
	- Objective-C

	- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings {
    
    		// 사용자가 연락처접근과 푸시알림에 권한에 승인해야하며 승인하지 않았을시 푸시메시지가 스케줄되지 않음
	    // 사용자 휴대폰 연락처의 기념일을 로컬 알림으로 등록합니다. (선택)
    		[[PongiftAgent sharedInstance] schedulePongiftMemorialDayNotifications];
	}

	- (void)application:(UIApplication *)application didReceiveLocalNotification:(UILocalNotification *)notification {
    
    		// 앱이 Foreground 상태일때 사용자 기념일 알림이 왔을시 푸시 팝업 호출. (선택)
	    [[PongiftAgent sharedInstance] showPongiftMemoralPushPopUp:notification];
	}
```

```swift
	- Swift

    func application(_ application: UIApplication, didRegister notificationSettings: UIUserNotificationSettings) {
        
        // 사용자가 연락처접근과 푸시알림에 권한에 승인해야하며 승인하지 않았을시 푸시메시지가 스케줄되지 않음
        // 사용자 휴대폰 연락처의 기념일을 로컬 알림으로 등록합니다. (선택)
        PongiftAgent.sharedInstance()!.schedulePongiftMemorialDayNotifications()
    }
    
    func application(_ application: UIApplication, didReceive notification: UILocalNotification) {
        
        // 앱이 Foreground 상태일때 사용자 기념일 알림이 왔을시 푸시 팝업 호출. (선택)
        PongiftAgent.sharedInstance()!.showPongiftMemorialPushPopUp(notification)
    }
```