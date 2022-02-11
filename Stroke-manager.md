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
> ko : 한글 , 영어는 기본(다운안받아도됨)
```
languageResult = recognitionManager.setActiveLanguageModel(languageList[0])!!
recognitionManager.download()
```

4. 입력화면에 이벤트 추가 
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

5. 필기인식 
```
 recognitionManager.recognize()
```