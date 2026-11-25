SagarVision을 개발하고 시연하려면 Android 기반 AR 글래스, C++ 서버, Windows 클라이언트를 함께 다뤄야 합니다. 기기 연결, APK 설치, 앱 실행, 화면 확인을 각각의 명령줄 도구로 하던 작업을 하나의 WPF 도구로 모았습니다.

## 기기 연결과 앱 설치

![SagarVision Manager Android 탭](images_videos/sagarvision-manager/android.png)

- ADB로 AR 글래스를 IP로 연결하고, USB로 연결된 기기를 Wi-Fi 연결로 바로 전환할 수 있게 했습니다.
- 지정한 APK 폴더를 읽어 설치할 앱 목록을 만들고, 기기에 설치된 앱의 버전과 비교해 업데이트할 수 있는 앱을 표시했습니다.

## 앱 실행과 미러링

![SagarVision Manager Play 탭](images_videos/sagarvision-manager/play.png)

- 대상 기기별로 실행할 앱을 고르고, SagarVision 서버와 AR 글래스 앱을 한 화면에서 실행하고 종료할 수 있게 했습니다.
- scrcpy 미러링 화면을 앱 안에 넣고, 녹화는 창 없는 두 번째 scrcpy 클라이언트로 처리해 녹화 중에도 미러링이 끊기지 않게 했습니다.
- logcat은 별도 프로세스로 읽어 100ms 단위로 묶어서 화면에 전달해, 로그가 많이 쏟아져도 UI가 멈추지 않게 했습니다.
