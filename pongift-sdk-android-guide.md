# PongiftSDK 가이드 - 안드로이드
 
## 1. 기본 설정 (Android stuidio)

1) SDK를 다운로드 후 Project의 libs 폴더에 다음과 같이 복사합니다.

![enter image description here](https://lh3.googleusercontent.com/-gEvUoyLmGWk/WMtK74zG3-I/AAAAAAAAAAM/QLPOoX4kmUkk9wEuikAANLo4RFYJpqnUQCLcB/s0/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA+2016-11-21+%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE+6.43.59.png "스크린샷 2016-11-21 오후 6.43.59.png")

2.1)  app의 build.gradle 파일로 이동하여 다음과 같이 스크립트를 추가합니다.
```javascript
  repositories{
                      flatDir{
                                   dir 'libs' }
                      }
```
2.2) dependencies 아래 다음과 같이 추가합니다.
```javascript
 compile(name:'pongiftsdk', ext:'aar')  
 compile('com.android.volley:volley:1.0.0’)
```

3) AndroidMenifest.xml 에 퍼미션을 다음과 같이 추가합니다.
```javascript
  < uses-permission android:name="android.permission.INTERNET"/>  
  < uses-permission android:name="android.permission.READ_CONTACTS"/>
```
## 2. 선물 하기

1) 폰기프트 초기설정을 요청하는 코드를  MainActivity.java 에 다음과 같이 작성합니다.
```javascript

public class MainActivity extends AppCompatActivity {

    private static final String LOG_TAG = MainActivity.class.getSimpleName();

    private PongiftAgent mPongiftAgent = PongiftAgent.getInstance();
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        initializePongift();
        setUpActions();

    }

    private void initializePongift() {

        mPongiftAgent.setAccessKey("발급받은 액세스키");
        mPongiftAgent.initializePongift(MainActivity.this, new PongiftAgent.ResponseListener() {
            @Override
            public void onFinish(boolean complete) {

                if (complete) {

                    Log.i(LOG_TAG, "Initialize success");
                }
            }
        });
    }
}
```


2) 선물하기 액티비티를 열고하자는 부분에 다음과 같이 코드를 추가합니다.,
```javascript
// 액티비티의 컨텍스트를 파라미터로 입력
PongiftAgent.getInstance().openPongiftActivity(MainActivity.this); 
```

## 3. 기념일 알림 (선택)

* 기념일 알림은 사용자의 연락처에 저장된 기념일 데이터를 로컬알림으로 등록하여 사용자 휴대폰에 알림을 전송합니다. 따라서 사용자가 연락처 접근권한에 동의를 하였을경우에만 알림이 전송됩니다.
M버전이상의 안드로이드 디바이스에서는 기념일 알림 스케줄링 전 연락처접근 권한에 대한 런타임 퍼미션에대한 코드를 추가해야합니다.

1) 기념일 알림 등록전 M버전 이상 퍼미션을 확인하는 코드 입니다. 연락처 접근 권한 동의, 또는 거부를 눌러 팝업이 닫혔을경우 아래 onRequestPermissionResult를 override 하여 로컬노티피케이션을 등록하는 코드를 작성합니다. 

```javascript

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {

        if (!PongiftUtils.isPermissionGranted(MainActivity.this, Manifest.permission.READ_CONTACTS)) {

            requestPermissions(new String[]{Manifest.permission.READ_CONTACTS}, 0);
        }
    }


  @Override
  public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
    super.onRequestPermissionsResult(requestCode, permissions, grantResults);
    
    if (requestCode == 0) PongiftAgent.getInstance().scheduleLocalNotification(this);
}
```