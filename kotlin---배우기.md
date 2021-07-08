## 특징
### 표현력이 높고 간결함 
더 적은 노력으로 더 많은 작업을 할 수 있다.
상용구 코드를 적게 사용

### 더안전한 코드 
null 포인터 예외와 같은 일반적인 프로그래밍 실수를 방지하는데 도움이 되는 기능이 있다
앱이 다운될 가능성이 20% 낮다

### 호환성 
자바기반 코드를 호출하거나 자바 기반 코드에서 kotlin을 호출 가능

### 구조화된 동시 실행
kotlin 코루틴을 사용하면 비동기 코드를 차단코드처럼 쉽게 사용할수 있다.
코루틴은 네트워크 호출부터 로컬 데이터 엑서스에이르기까지 백그라운드 작업 관리를 크게 단순화함

### 변수선언
kotlin은 두 키워드 (val 및 var)를 사용하여 변수를 선언한다
- 값이 변경되지 않는 변수에 val을 사용함 , val을 사용하여 선언된 변수에 값을 재할당할수 없다.
- 값이 변경될수 있는 변수에 var를 사용함

아래 예는 count는 10의 초기값이 할당되는 Int유형의 변수이다.
~~~
var count:Int = 10
~~~

Int는 정수를 나타내는 유형이며 kotiln에서 표현 될수 있는 많은 숫자 유형중 하나이다.
다른언어와 마찬가지로 수치 데이터에 따라 Byte , short,Long,Float , Double을 사용할수 있다.

var 키워드는 필요에 따라 count에 값을 재할당 할수 있음을 의미한다.
예를들면 count 값을 10에서 15로 변경할수 있다.

~~~
var count:Int = 10
count = 15
~~~
하지만 일부 값은 변경되지 않는다.
languageName 이라는 String을 고려합니다. languageName에서 'kotlin'의 값이 항상 유지 되도록 하려면
val 키워드를 사용하여 languageName 을 선언합니다

~~~
val languageName : String = "kotlin"
~~~
이러한 키워드를 사용하면 변경 가능한 항목ㅇㄹ 명시할 수 있습니다. 필요에따라 키워드를 유용하게 사용하세요
변수 참조를 재할당할수 있어야하는 경우 var로 선언합니다. 그렇지 않을 경우는 val을 사용합니다.

##유형추론
이전 예에서 languageName에 초기값을 할당할때 kotlin컴파일러는 할당된 값의 유형을 기반으로 유형을 추론할수 있습니다.

"kotlin"값이 String유형이므로 컴파일러는 languageName또한 String이라고 추론합니다.

kotlin은 정적으로 입력되는 언어 입니다.  즉 컴파일시간에 유형이 결정되고 절대 변경되지 않습니다.

다음예에서 languageName이 String으로 추론되므로 String 클래스의 일부가 아닌 함수를 호출할수 없습니다.

~~~
val languageName = "Kotlin"
val upperCaseName = languageName.toUpperCase()

//Fail to compile 
languageName.inc();
~~~

toUpperCase()는 String 유형의 변수에서만 호출 할수있는 함수입니다. kotlin컴파일러가 languageName을 String으로 추론했으므로 toUpperCase()를 안전하게 호출할수 있었다
하지만 inc()는 Int연산자 함수이므로 String에서 호출할수가 없다. Kotlin의 유형 추론 방식은 간결성과 유형 안전성을 모두 보장한다.

##Null안전
일부 언어에서는 초기값을 명시적으로 제공하지 않고 참조 유형 변수를 선언할수 있다.
이런경우 변수에는 일반적으로null값이 포함된다.
kotlin변수는 기본적으로 null값을 보유할 수 없다. 다름 스니펫은 유효하지 않다.

~~~
//Fails to compile
val languageName : String = null 
~~~

null값을 포함하는 변수는 nullable유형이어야 한다. 아래와 같이 ?을 변수의 유형의 접미사로 지정하여 변수를 nullable로 지정할수 있다.

~~~
val lanaguage : String? = null
~~~
String? 유형을 사용하여 String 값 또는 null을  languageName에 할당할수 있다.
nullable변수는 신중하게 처리해야한다. 아니면 심각한 NullPointException이 발상할 위험이 있다.
예를 들어 자바에서 null값에 관해 메서드를 호출하려고 하면 프로그램이 비정상 종료 됩니다.

kotlin은 nullable 변수로 안전하게 작업하기 위한 많은 메커니즘을 제공한다.

##조건부 
kotlin은 조건부 논리를 구현하기 위한 몇가지 메커니즘을 제공한다. 가장일반적인것을 if- else문이다.
if 키워드 옆의 괄호안에 포함된 표현식이 true로 평가 되는경우 해당 분기내 코드 (즉 중괄호 안에 포함된 바로 다음 코드) 가 실행된다.
그렇지 않은경우 else분기 내 코드가 실행된다.

~~~
if(count == 42){
println("i have the answer")
}else {
println("the answer elides me")
}
~~~
else if를 사용하여 여러가지 조건을 나타낼수 있다. 즉 다음예와 같이 단일 조건문 내에서 보다 상세하고 복잡한 논리를 표현할수있다.

~~~
if (count == 42){
println("i have the answer")
}else if(count > 35){
pirntln("the answer is close")
}else{
println("the answer  eludes me")
}
~~~
조건문은 스에티르 풀(stateful)논리를 나타내는 데 유용하지만 작성시 반복 될 수 있습니다. 위 예에서는 각 분기에 String을 인쇄합니다 이반복을 피하기 위해 kotlin은 조건식을 제공합니다. 마지막예는 다음과 같이 작성될수있다.

~~~
val answerString :String = if(count==42){
"i have the answer"
}else if( count>35){
"the answer is close"
}else {
"the answer eludes me"
} 
println(answerString)
~~~

암시적으로 각 조건부 분기는 마지막줄에 표현식의 결과를 반환하므로 return 키워드를 사용할 필요가 없습니다.
세분기의 결과는 모두 String유형이므로 if-else 표현식의 결과도 String유형입니다 . 이 예에서 answerString에는 if-else표현식의 결과에서 초기값이 할당됩니다. 
유형추론을 사용하여 answerString에 명시적 유형 선언을 생략할수 있지만 명확히 하기위해 유형 선언을 포함하는것이 좋다.

* kotlin에는 기존 3항 연산자가 없어서 조건식이 대신 사용된다.
아래예와 같이 조건문의 복잡도가 증가하면 if-else 표현식을 when표현식으로 교체할것을 고려할수 있다.

~~~
val answerString = when {
count == 42 -> "i have the answer"
count > 35 -> "the answer is close"
else -> "the answer eludes me"
}
println(answerString)
~~~
when 표현식의 각분기는 조건, 화살표(->)및 결과로 표시됩니다. 화살표의 왼쪽 조건이 true로 평가되면 오른쪽에 있는 표현식의 결과가 반환됩니다. 한분기에서 다음분기로 실행되지 않습니다.
when 표현식예의 코드는 이전 예의 코드와 기능적으로 동일하지만 쉽게 읽을수 있습니다.

 kotlin조건부는 이언어의 강력한 기능중 하나인 스마트 변환을 강조합니다. 안전 호출 연산자 또는 null이 아닌 어셜션 연산자를 사용하여 nullable 값을 처리하는 대신 아리 예와 같이 조건물은 사용하여 변수에null값 참조가 있는지 확인 할수 있습니다.

~~~
val languageName: String?=null
if(languageName != null){
println(languageName.toUpperCase())
}
~~~
조건부 분기 내에서 languageName은 nullable이 아닌것으로 간주 될수 있습니다. kotlin에서는 분기 실행 조건에 따라 lanaguageName은 null 값을 보유할수 없으므로 분기 내에서 languageName을 nullable로 처리할 필요가 없습니다. 이 스마트 변환은 null검사 , 유형검사 , 컨트랙트 를 충족하는 모든 조건에 적용됩니다.

##함수
하나 이상의 표현식을 함수로 그룹화 할 수 있습니다. 결과가 필요할때마다 동일한 일련의 표현식을 반복하는 대신
함수에 표현식을 포함한 다음 함수를 호출할수 있습니다.
함수를 선언하려면 fun 키워드 뒤에 함수 이름이 오도록 사용합니다. 그런다음 함수에 사용되는 입력 유형(있는경우) 정의 하고 함수에서 반환하는 출력 유형을 선언합니다.
함수의 본문에서는 함수를 호출할때 호출되는 표현식을 정의합니다.
이전 예를 기반으로 완성된 kotlin함수는 다음과 같습니다.

~~~
fun generateAnswerString():String{
val answerString = if(count == 42){
"i have the answer"
}else {
"the answer cludes me"
}
return answerString
}
~~~
위 예에서 함수의 이름은 generateAnswerString 입니다. 입력값은 받지 않았으며 String 유형의 결과를 출력합니다. 함수를 호출 하려면 이름뒤에 호출 연산자()를 사용합니다. 아래예에서 answerString 변수는 generateAnswerString()의 결과에 따라 초기화됩니다.

~~~
val answerString = generateAnswerString()
~~~
아래 예와 같이 함수에서는 인수를 입력으로 사용할수 있다.

~~~
fun generateAnswerString(countThreshold:Int):String{
val answerString = if(count > countThreshold){
"i have the answer"
}else { 
"the answer eludes me"
}
return answerString
}
~~~
함수를 선언할때 인수의 개수와 유형을 지정할수 있습니다. 위예에서 generate AnswerString()은Int 유형의 countThreshold인수 한개를 사용합니다. 함수 내에서 이름을 사용하여 인수를 참조할수 있습니다.
이함수를 호출할때 함수 호출 괄호 안에 인수를 포함해야 합니다.
~~~
val answerString = generateAnswerString(42)
~~~

## 함수선언 단순화
generateAnswerString()은 매우 간단한 함수입니다. 이함수는 변수를 선언한 다음 즉시 반환합니다. 아래예와 같이 단일 표현식의 결과가 함수에서 반환되는경우
함수에 포함된 if-else 식의 결과를 직접 반환하여 로컬 변수 선언을 건너 뛸수 있습니다.

~~~
fun generateAnswerString(countThreshold :Int ):String{
return if( count >countThreshold){
"i have the anwer"
}else{
"the answer eludes me"
}
}
~~~
반환 키워드를 할당 연산자로 바꿀수도 있습니다.
 fun generateAnswerString(countThreshold:Int ) : String = if(count > countThreshold){
"i have the answer"
}else {
"the answer eludes me"
}
~~~

##익명함수
모든 함수에 이름이 필요하진 않습니다. 일부 함수는 입력과 출력에 의해 더 직접적으로 식별됩니다. 이러한 함수를 익명 함수라고 합니다. 이참조를 사용하여
나중에 익명함수를 호출하면 익명 함수 참조를 유지할수 있습니다. 다른 참조 유형과 마찬가지로 애플리케이션에서 참조를 전달할수도 있습니다.

~~~
val stringLengthFunc : (String) -> Int = {input -> 
input.length}
~~~

이름이 지정된 함수와 마찬가지로 익명함수는 표현식을 제한없이 포함할수 있습니다. 함수의 변환 값은 최종 표현식의 결과입니다.
위 예에서 stringLengthFunc는 String을 입력으로 사용하고 String 입력길이를 Int유형의 출력으로 반환하는 익명 함수 참조를 포함합니다.
따라서 함수의 유형은 (String) -> Int로 표시됩니다. 하지만 이코드는 함수를 호출하지 않습니다. 함수의 결과를 가져오려면 이름이 지정된 함수처럼 호출해야합니다.
아래 예와 같이 stringLengthFunc를 호출 할때 String을 공급해야합니다.

~~~
val stringLengthFunc : (String) -> Int ={ input ->
input.length
}
val stringLength : Int = stringLengthFunc("Android")
~~~

## 고차함수
함수는 다른 함수를 인수로 취할수 있습니다. 다른 함ㅅ를 인수로 사용하는함수를 고차함수라고 합니다. 이패턴은 자바에 콜백 인터페이스를 사용할때와
동일한 방식으로 구성요소간에 통신하는데 유용합니다.
다음은 고차함수의 예입니다.

~~~
fun strinMapper(Str:String,mapper:(String) -> Int) : Int{
return mapper(str)
}
~~~
StringMapper()함수는 전달된 String에서 Int값을 파생하는 함수와 함께 Stringdmf 가져옵니다.
아래 예와 같이 다른 입력 매개변수를 충족하는 함수 즉 String을 입력으로 사용하고 Int를 출력하는 함수와 String 을 전달하여 StringMapper를 호출할수 있습니다.

~~~
stringMapper("Android",{input ->
input.lenth})
~~~

아래 예와 같이 익명 함수가 함수에 정의된 마지막 매개변수인 경우 함수를 호출하는데 사용된 괄호 밖에서 함수를 전달할수 있습니다.

~~~
stringMapper("Android"){input ->
input.length
}
~~~
익명함수는 kotlin표준 라이브러리 전체에서 찾을수 있습니다.

#클래스
지금까지 언급된 모든 유형은 kotlin플그래밍 언에서 내장되어 있습니다. 아래예와 같이 맞춤 유형을 추가하려는 경우 class 키워드를 사용하여 클래스를 정의할수 있습니다.

~~~
class Car
~~~

## 속성
클래스는 속성을 사용하여 상태를 나타냅니다. 속성은 getter,setter및 backing필드를 포함할수있는 클래스 수준 변수입니다. 아래 예와 같이 자동차를 운전하려면 바퀴가 필요하므로 wheel객체 목록을 Car의 속성으로 추가할수 있습니다.

~~~
Class Car{
val wheels = listOf<Wheel>()
}
~~~
wheels는 public val입니다. 즉 Car 클래스 외부에서 wheels에 엑세스 할수 있지ㅏㄴ 재할당할수는 없습니다.
Car의 인시턴스를 가져오려면 먼저 생성자를 호출해야합니다. 그러면 엑서스 가능한 모든 속성에 엑세스 할수 있습니다.

~~~
val car = Car()
val wheels = car.wheels
~~~

바퀴를 맞춤 설정 하려면 클래스 속성을 초기화하는 방법을 지정하는 맞춤 생성자를 정의하면 됩니다.
~~~
class Car(val wheels:List<Wheel>)
~~~
위 예에서 클래스 생성자는 List<Wheel>을 상성자 인수로 취하고 인수를 사용하여 wheels속성을 초기화 합니다.

## 클래스 함수 및 캡슐화
클래스는 함수를 사용하여 동작을 모델링합니다. 함수는 상태를 수정할수 있으므로 노출하려는 데이터만 노출할수 있습니다.
이 액세스 제어는 캡슐화라는 더 큰 객체 지향 개념의 일부입니다.
다음예에서 doorLock속성은 Car클래스 외부의 모든 항목에서 비공개로 유지됩니다. 아래예와 같이 자동차를 잠금 해제하려면 유효한 키를 전달하는 unlockDoor()함수를 호출해야합니다.

~~~
class Car(val wheels :List<Wheel>){
private val doorLock: DoorLock = ...
fun unlockDoor(key:Key):Boolean{
return ture if key is valid for door lock, false otherwise

}
~~~

속성을 참조하는 방법을 맞추 설정하려면 맞춤 getter및 setter를 제공하면 됩니다. 예를 들어 속성의 setter에 엑세스하는것을 제한하면서 속성의getter를 노출하려면 setter를 private로 지정합니다.
~~~
class Car(val wheels:List<Wheel>){
private val doorLock:DoorLock = ...
var gallonsOfFuelInTank : Int = 15
private set
 fun unlockDoor(key:Key):Boolean{
}
}
~~~
속성과 함수를 조합하여 모든 유형의 객체를 모델링하는 클래스를 만들수 있습니다.

## 상호운용성
kotiln의 가장 중요한 기능중 하나는 자바와의 유연한 상호 윤용성입니다. kotlin코드는 JVM바이트 코드로 컴파일되기 때문에 kotiln코드는 자바 코드로 직접 호출될수 있으며 그반대의 경우도 마찬가지입니다. 즉 기존 자바 라이브러리를 kotiln에서 직접 활용할수 있습니다.
또한 대부분의 Android API는 자바로 작성되어 kotlin에서 바로 호출 할수 있습니다.
