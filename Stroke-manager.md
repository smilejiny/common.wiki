# README #

## Stroke Manager
### Recognizing digital ink with ML Kit on Android  
 * Guide : https://developers.google.com/ml-kit/vision/digital-ink-recognition/android
 * sample code : https://github.com/googlesamples/mlkit/tree/master/android/digitalink

### HOW TO USE
1. build.gradle
  >업데이트가 수시로 되는거같아서 수시로 확인후 업데이트 해야함

```
dependencies {
  // ...
  implementation 'com.google.mlkit:digital-ink-recognition:17.0.0'
}
```
2. stroke manager
```
 val recognitionManager = RecognitionManager()
 lateinit var strokeView: StrokeView
 lateinit var strokeInterface : IStroke

```
3. 언어 설정
> ko : 한글 ,  en : 영어   
> 한글 설정, 다운로드 : 한글, 영어 둘다 인식가능   
> 영어 설정, 다운로드 : 영어 인식    
```
languageResult = recognitionManager.setActiveLanguageModel(languageList[0])!!
recognitionManager.download()
```
4. 옵션 , 이벤트 설명 
>
```
//입력이 완료된 후 인식(false)할지 입력을 하면서 인식(true)을 할지 여부
recognitionManager.setTriggerRecognitionAfterInput(false)
//필기 인식되어진 데이터 삭제 할지 (true) 삭제 안할지(false) 여부
recognitionManager.setClearCurrentInkAfterRecognition(false)
//인식 완료 리스너 (필요시 추가)
recognitionManager.setContentRecognitionEndListener(this)
//언어 다운로드 완료 리스너 (필요시 추가)
recognitionManager.setDownloadModelsChangedListener(this)
```

5. 입력화면에 이벤트 추가 
```
strokeView = findViewById(R.id.stroke_view)
strokeView.visibility = View.VISIBLE
strokeView.setRecognitionManager(recognitionManager)
recognitionManager.setDownloadedModelsChangedListener(this)
recognitionManager.setTriggerRecognitionAfterInput(false)
recognitionManager.setContentRecognitionEndListener(this)
strokeInterface = strokeView
strokeInterface.changeStrokeSize(10)
strokeView.setOnStrokeListener(strokeEvent());
```

6. 필기인식시작 하기
```
 recognitionManager.recognize()
```

7. 필기인식 결과 가져오기
```
recognitionManager.getResult().getText()
```

8. 필기인식 지우기 
```
//필기인식 리셋하기
recognitionManager.reset()
//strokeView에 stroke 삭제 
strokeInterface.clearStroke()
```