1. WebTestClient를 이용한 Test를 할 때 테스트 클래스에 @WebTestClientWithDbUnitTest 를 붙여주면 됩니다
2. 테스트 데이터는 ```test/resources/META-INF/data.xml```에 추가합니다.  

## 예시)
```
    <shop id="100"
          address="서울특별시 송파구 석촌호수로 262 (송파동)"
          image="https://github.com/eunsukko/TIL/blob/master/201912/caffeine/pictures/starbucks_%EC%84%9D%EC%B4%8C%ED%98%B8%EC%88%98.jpg?raw=true"
          name="석촌호수"
          phone_number="02-758-8693"
    />

    <테이블명 속성="~~" (""안에 입력. Long 타입이라고 100L 이런식으로 입력하면 안됨
              속성="~~"
    />

속성을 입력하지 않았을 때 NULL값이 들어가는 것을 유념하세요.   
```