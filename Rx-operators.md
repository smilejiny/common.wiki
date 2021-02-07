### Map 
observable로 받아들인 데이터를 새로운 형태로 변형하는데 쓰임
~~~
String[] names = new String[]{"혜진","혜자","유진"};
Observable.from(names)
          .map(new Func1<String, String>(){
          @Override
          public String call(String s){
                return "김수한무"+ s;
         }
        })
          .subscribe(new Action1<String>(){
           @Override
           public void call(String s){
            Log.d(TAG,"result : " + s);
           }
         }); 

result : 김수한무혜진
result : 김수한무혜자
result : 김수한무유진

~~~

### FlatMap 
Map 이므로 데이터를 다른 형태로 가공할수있다.
FlatMap은 가공한 데이터를 그대로 return 하지 않고
Observable들로 return한 다음 이것들을 merge해서 다시 Observable로 return해 준다.


### concatMap
요소의 순서가 섞이지 않고 Observable의 순서대로 요소를 방출하고 싶을때 사용 

### switchMap
구동중이던 Obasevable이 끝나기전에 새로운 Observable을 구독하게 되면 이전에 구독중이던 Observable의 구독을 취소하고 다음 Observable구독을 시작한다.

### share()
Observable을 두번 subscribe하면 두번 발생한다.
만약 10번 subscribe하면 10번 발생
그래서 그때 Share()를 사용한다.
한번 생성한 시퀀스를 공유한다는 의미 
share()를 사용하면 시퀀스에서 발생한 이벤트가 버퍼에 저장되고 새로운 subscription 은 버퍼에 저장된 이벤트를 전달받게 되는것이다.

### combineLatest
여러 소스중에 단 한가지라도 이벤트를 방출하면 각각 소스의 맨 마지막 값을 뽑아서 새로운 값을 방출한다.



### Schedulers.io()
Schedulers.io() : 동기 I/O를 별도로 처리시켜 비동기 효율을 얻기위한 스케쥴러
자체적인 스레드풀 CachedThreadPool을 사용한다. 
API호출등 네트워크를 사용한 호출시 사용된다.


###AndroidSchedulers.mainThread()
안드로이드 UI스레드에서 동작합니다.

### subscribeOn
