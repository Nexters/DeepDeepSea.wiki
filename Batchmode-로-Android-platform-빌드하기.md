Unity Editor 상에서 빌드하는것이 번거로운 경우가 있어서 command line 으로 빌드하는 것이 좀 더 편리한 경우가 있다.

먼저 Unity Editor 상에서 Android 와 관련된 빌드 설정을 완료해야 한다.

그리고 아래의 명령어를 입력한다

`<Unity Editr 실행경로> -quit -batchmode -projectPath <빌드할 유니티 프로젝트 위치> -excuteMethod BuildScript.BuildAndroid -logfile <로그 파일 경로> <apk 파일 생성 경로>`

* 여기서 `-logfile <로그 파일 경로>` 는 생략해도 가능하다.
  * 생략시, Unity Editor 의 기본 로그파일 저장경로에 기록된다 ( 위치는 사용자에 따라 상이 )

windows 환경에서 실행 예제
```
"C:\Program Files\Unity\Editor\Unity" -quit -batchmode -projectPath=D:\UnityProject\DeepDeepSea -executeMethod BuildScript.BuildAndroid -logfile build.log D:\UnityBuild\DeepDeepSea\deepdeepsea.apk
```

위 명령어는 Background 에서 Unity Process 가 실행되고, 해당 명령어 처리 결과는 즉시 반환하게 된다.
사용자에 따라서 Unity Process 가 완료될 때까지 명령어 처리가 blocking 되는 걸 원할 수도 있는데, 이때는 배치파일 과 같은 별도의 스크립트 를 작성해서 실행하면 된다.

```
# 예시 - 아래 내용으로 build.bat 작성
"C:\Program Files\Unity\Editor\Unity" -quit -batchmode -projectPath=D:\UnityProject\DeepDeepSea -executeMethod BuildScript.BuildAndroid -logfile build.log D:\UnityBuild\DeepDeepSea\deepdeepsea.apk

> build.bat
```

 