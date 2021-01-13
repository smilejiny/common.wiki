# 로컬 단위 테스트
테스트를 더 빠르게 실행해야 하고 실제 기기에서 테스트를 실행함으로써 얻는 충실도와 신뢰도가 필요하지 않는 경우 
로컬 단위 테스트를 사용하여 앱로직을 평가할수있다.
주로 Robolectric또는 모의 프레임워크 (Mockito)를 사용하여 종속성 관계를 처리한다.

- Android 프레임워크 종속 항목 특히 프레임워크와의 복잡한 상호작용을 만드는 종속 항목이 있으면 Robolectric을 사용하여 프레임워크 종속 항목을 포함하는것이 좋다
- 테스트에 최소한의 Android 프레임워크 종속 항목이 있거나 테스트가 고유한 객체에만 종속되어있다면 Mockito와 같은 모의 프레임 워크를 사용하여 모의 종속 항목을 포함하는 것이 좋다.

### build.gradle 라이브러리 종속성 추가
```bash
       dependencies {
        // Required -- JUnit 4 framework
        testImplementation 'junit:junit:4.12'
        // Optional -- Robolectric environment
        testImplementation 'androidx.test:core:1.0.0'
        // Optional -- Mockito framework
        testImplementation 'org.mockito:mockito-core:1.10.19'
    }
```

## JUnit
로컬 단위 테스트 클래스는 Jnit4테스트 클래스로 작성해야한다.
Junit은 가장 인기있고 널리 사용되는 자바용 단위 테스트 프레임워크이다.

- junit.framework.TestCase 클래스를 확장
- 테스트 메서드 이름앞에 'test' 키워드를 붙인다
- junit.framework 또는 junit.extensions패키지의 클래스를 사용

기본 Junit4 테스트클래스를 만들려면 하나 이상의 테스트 메서드를 포함하는 클래스를 만드세요
테스트 메서드는 @Test 주석으로 시작하며 테스트할 구성요소의 단일 기능을 사용해보고 확인하기 위한 코드를 포함합니다.

``` bash
 import com.google.common.truth.Truth.assertThat;
    import org.junit.Test;

    public class EmailValidatorTest {
        @Test
        public void emailValidator_CorrectEmailSimple_ReturnsTrue() {
            assertThat(EmailValidator.isValidEmail("name@email.com")).isTrue();
        }
    }
    
```

emailValidator_CorrectEmailSimple_returnsTrue는 테스트중인 앱의 isValideEmail()메서드가 올바른 결과를 반환하는지 확인한다.
앱의 구성요소가 예상결과를 반환하는지 여부 평가하여 읽을수 있는 테스트를 만들려면 위의 예제와 같이 Truth라이브러리및 Android  어설션의 클래스를 사용하는것이 좋다.
그리고 junit.Assert메서드 또는 Hamcrest매처(is() , equalTo() 메서드) 를 사용하여 예상 결과와 실제 결과를 비교하는것이 더 편하면 이것을 사용해도 된다.

***

## 프레임워크 종속 항목 포함
 테스트가 여러 Android 프레임워크 종속성과 상호작용하거나 복잡한 방식으로 이러한 종속성과 상호작용하는 경우 AndroidX테스트에서 제공하는 Robolectric 아티팩트를 사용하자
Robolectric은 로컬 JVM또는 실제 기기에서 실제 Android 프레임워크 코드및 가짜 네이티브 프레임워크 코드를 실행합니다.

사용방법 app/build.gradle
```bash
   android {
        // ...
        testOptions {
            unitTests.includeAndroidResources = true
        }
    }
```

MyLocalUnitTestClass
```bash
 import android.content.Context;
    import androidx.test.core.app.ApplicationProvider;
    import org.junit.Test;

    import static com.google.common.truth.Truth.assertThat;

    public class UnitTestSampleJava {
        private static final String FAKE_STRING = "HELLO_WORLD";
        private Context context = ApplicationProvider.getApplicationContext();

        @Test
        public void readStringFromContext_LocalizedString() {
            // Given a Context object retrieved from Robolectric...
            ClassUnderTest myObjectUnderTest = new ClassUnderTest(context);

            // ...when the string is returned from the object under test...
            String result = myObjectUnderTest.getHelloWorldString();

            // ...then the result should be the expected one.
            assertThat(result).isEqualTo(FAKE_STRING);
        }
    }


```

Android Builder클래스 포함
Robolectric환경 또는 실제 기기에서 실행하는 로컬 단위 테스트를 만드는경우 AndroidX테스트에서 제공하는 빌더를 여러 일반 프레임워크 클래스에서 사용할수 있다.
이러한 빌더를 사용하면 모의 또를 리플렉션을 사용하지 않고도 다음 클래스의 인스턴스를 만들수있다.
- ApplicationInfo
- PackageInfo
- MotionEvent
- MotionEvent.PointerCoords
- MotionEvent.PointerProperties

Parcelable유틸리티 클래스 사용
또한 라이브러리는 Parcelable 객체용 유틸리티 클래스를 제공한다. 이클래스는 Creator 객체를 제공하여 지정된 Parcelable 객체를 언마샬링한후 중복 Parcelable 객체를 마샬링 합니다

## Android 종속 항목 모의
최소 Android 종속 항목이 있는데 앱내에서 구성 요소와 종속 항목 간의 특정 상호 작용을 테스트해야 한다면 모의 프레임워크를 사용하여 코드에서 외부 종속 항목을 스터브하세요
(스터브가 머여?)
이렇게하면 구성요소가 계상대로 종속성과 상호작용하는지 쉽게 테스트 할수있습니다.
Android 종속성을 모의 개체로 대체하여 해당하는 종속성의 올바른 메서드가 호출되는지 확인하는동안 
나머지 Android 시스템에서 단위 테스를 격리할수있다.
자바 (버전 1.9.5 이상)용 Mockito모의 프레임워크는 Android 단위 테스트와의 호환성을 제공한다.
Mockito를 사용하여 호출시 일부 특정 값을 반환하도록 모의 개체를 구성할수있다.

이프레임워크를 사용하여 로컬 단위 테스트에 모의 객체를 추가하려면 다음 프로그래밍 모델을 따르세요
1. 테스트 환경 설정에 설명된 것처럼 Mockito라이브러리 종속 항목을 build.gradle 파일에 포함합니다.
2. 단위 테스트 클래스 정의의 시작부분에 @RunWith(MockitoJunitRunner.class)주석을 추가합니다.
이주석은 프레임워크 사용이 올바르고 모의 객체의 초기화를 단순화하는지 검증하도록 Mockito테스트 실행기에 알립니다.
3. Android 종속 항목의 모의 객체를 만들려면 필드 선언 앞에 @Mock주석을 추가합니다.
4. 종속항목의 동작을 스터브 하기 위해 when()및 thenReturn()메서드를 사용하여 조건 및 조건 충족시 반환 값을 지정할 수 있습니다.

다음예제는 모의 Context객체를 사용하는 단위 테스트를 만드는 방법이다.
``` bash
import android.content.Context;
    import org.junit.Test;
    import org.junit.runner.RunWith;
    import org.mockito.Mock;
    import org.mockito.junit.MockitoJUnitRunner;

    import static com.google.common.truth.Truth.assertThat;
    import static org.mockito.Mockito.when;

    @RunWith(MockitoJUnitRunner.class)
    public class UnitTestSample {

        private static final String FAKE_STRING = "HELLO WORLD";

        @Mock
        Context mockContext;

        @Test
        public void readStringFromContext_LocalizedString() {
            // Given a mocked Context injected into the object under test...
            when(mockContext.getString(R.string.hello_world))
                    .thenReturn(FAKE_STRING);
            ClassUnderTest myObjectUnderTest = new ClassUnderTest(mockContext);

            // ...when the string is returned from the object under test...
            String result = myObjectUnderTest.getHelloWorldString();

            // ...then the result should be the expected one.
            assertThat(result, is(FAKE_STRING));
        }
    }

```

* 오류 : "메서드의 ... 모의 개체가 생성되지 않았습니다."
모의객체를 생성하지 않은 Android SDK의 API를 호출하는 테스트를 실행하면 이메서드의 모의 객체가 생성되지 않았다는 오류가 표시됩니다.
그이유는 단위 테스트를 실행하는데 사용되는 android.jar 파일에 실제코드가 포함되어있지 않기 때문입니다.
(AndroidSDK의 API는 기기의 Android 시스템이미지에서만 제공)

대신, 기본적으로 모든 메서드에서 예외가 발생합니다. 이러한 예외 발생은 단위 테스트가 코드만 테스트하고 Mockito등을 사용하여 명시적으로 모의 객체를 생성하지 않은 
Android플랫폼의 특정 동작에 종속되지 않는지 확인하기 위한 것입니다.
발생한 예외가 테스트에 문제가 되면 프로젝트최상위 수준 build.gradle파일에 다음구성을 추가하여 메서드 대신
null 또는 0을 반환하도록 동작을 변경할수있다. 
``` bash
android {
      ...
      testOptions {
        unitTests.returnDefaultValues = true
      }
    }
    
```

**주의: returnDefaultValues 속성을 true로 설정할 때는 주의해야 합니다. null/0 반환 값은 테스트에서 회귀를 초래할 수 있기 때문입니다. 이러한 회귀는 디버깅하기 어렵고 실패한 테스트를 통과시킬 수 있습니다. 이러한 설정은 최후의 수단으로만 사용하세요.**

## 로컬 단위 테스트 실행
1. 툴바에서 Sync Project 를 클릭하여 프로젝트가 Gradle과 동기화 되도록 합니다.
2. 다음방법중 하나로 테스트를 실행합니다.
     - 단일 테스트를 실행하려면 Project창을 연 후 테스트를 마우스 오른쪽 버튼으로 클릭하고 Run을 클릭합니다.
     - 클래스의 모든 메서드를 테스트하려면 테스트 파일에 있는 클래스 또는 메서드를 마우스 오른쪽 버튼으로 클릭하고 Run을 클릭합니다.
     - 디렉토리에 있는 모든 테스트를 실행하려면 디렉터리를 마우스 오른쪽 버튼으로 클릭하고 Run tests를 선택합니다.

Gradle용 Android 플러그인이 기본 디렉터리(src/test/java/) 에 있는 로컬 단위 테스트 코드를 컴파일하고 테스트 앱을 빌드하여 기본 테스트 실행기 클래스를 사용하여 로컬로 실행합니다.
그러면 Android 스튜디오에서 Run 창에 결과를 표시합니다.


