# Robolectric
테스트를 더 빠르게 실행해야 하고 실제 기기에서 테스트를 실행함으로써 얻는 충실도와 신뢰도가 필요하지 않는 경우 
로컬 단위 테스트를 사용하여 앱로직을 평가할수있다.
주로 Robolectric또는 모의 프레임워크 (Mockito)를 사용하여 종속성 관계를 처리한다.

- Android 프레임워크 종속 항목 특히 프레임워크와의 복잡한 상호작용을 만드는 종속 항목이 있으면 Robolectric을 사용하여 프레임워크 종속 항목을 포함하는것이 좋다
- 테스트에 최소한의 Android 프레임워크 종속 항목이 있거나 테스트가 고유한 객체에만 종속되어있다면 Mockito와 같은 모의 프레임 워크를 사용하여 모의 종속 항목을 포함하는 것이 좋다.

### build.gradle 라이브러리 종속성 추가
`
       dependencies {
        // Required -- JUnit 4 framework
        testImplementation 'junit:junit:4.12'
        // Optional -- Robolectric environment
        testImplementation 'androidx.test:core:1.0.0'
        // Optional -- Mockito framework
        testImplementation 'org.mockito:mockito-core:1.10.19'
    }
`
