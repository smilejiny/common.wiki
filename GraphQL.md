GraphQL이란?
gql이라고 불린다 Structed Query Language (이하 Sql) 과 마찬가지로 쿼리 언어이다.
두개는 실전에서 쓰이는 방식의 차이가 크다
gql과 sql의 언어적 구조차이가 활용측면에서 차이가 있다.
sql은 데이터 베이스 시스템에 저장된 데이터를 효율적으로 가져오는 것이 목적이고 
gql은 웹클라이언트가 데이터를 서버로부터 효율적으로 가져오는것이 목적이다.
sql의 문장은 주로 백엔드 시스템에서 작성하고 호출하는 방면,
gql의 문장은 주로 클라이언트 시스템에서 작성하고 호출한다.
서버사이드 gql어플리케이션은 gql로 작성된 쿼리를 입력으로 받아 쿼리를 처리한 결과를 다시 클라이언트로 돌려준다.

HTTP API 자체가 특정 데이터베이스나 츨랫폼에 종속적이지 않은것 처럼 마찬가지로 gql역시 어떠한 특정 데이터베이스나 플랫폼에 종속적이지 않다.
REST API는 URL,METHOD등을 조합하기 때문에 다양한 endPoint가 존재한다.
반면 Gql은 단하나의 EndPoint가 존재한다.
gqlAPI에서는 불러오는 데이터의 종류를 쿼리 조합을 통해서 결정한다.
REST API는 각 EndPoint마다 데이터 베이스 SQL쿼리가 달라지는 반면
gqlAPI는 gql 스키마의 타입마다 데이터베이스 SQL쿼리가 달라진다.(?)
Apollo는 GraphQL을 편하게 사용할수 있도록 도와주는 라이브러리이다.

# GraphQL의 구조
Query : 데이터를 읽는데 사용 (R)
Mutation : 데이터를 변조하는데 사용(CUD)

~~~
{
  human(id: "1000") {
    name
    height
  }
}

query HeroNameAndFriends($episode: Episode) {
  hero(episode: $episode) {
    name
    friends {
      name
    }
  }
}
~~~


to be...

gql은 퍼포먼스적인 장점이 분명이 존재한다.
생산성 향상에도 큰 장점이 된다고들하는데 나는 아직 익숙하지 않아서 잘모르겠다.
프론트엔드쪽에 할일이 많아지고 힘이 실리는 느낌이다.

