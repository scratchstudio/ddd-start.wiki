# 표현 영역
표현 영역은 사용자의 요청을 해석.

# 응용 영역
응용 영역은 표현 영역에 의존하지 않음. 사용자가 웹 브라우저를 사용하는지, REST API를 호출하는지, TCP 소켓을 사용하는지 여부를 알 필요 없음. 필요한 입력 값을 전달받고 실행 결과만 리턴 하면 됨.

## 응용 서비스의 역할
응용 서비스의 주요 역할은 도메인 객체를 사용해 사용자 요청을 처리하는 것. 표현 영역 입장에서 봤을 때 응용 서비스는 도메인 영여과 표현 영역을 연결해 주는 창구인 파사드(facade) 역할을 함.

```java
public Result doSomeFunc(SomeReq req) {
   SomeAggregate agg = someAggRepository.findById(req.getId()));
   checkNull(agg);
   
   agg.doFunc(req.getValue());
  
   return createSuccessResult(agg);
}
```

응용 서비스는 주로 도메인 객체 흐름을 제어하기 때문에 위와 같이 단순한 형태를 갖는다. 이것보다 복잡하다면 응용 서비스에서 도메인 로직 일부를 구현하고 있지는 않은지 고민해봐야 한다.

주된 역할 중 또 다른 하나는 트랜잭션 처리다. 응용 서비스는 도메인의 상태 변경을 트랜잭션으로 처리해야 한다.