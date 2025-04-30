### 1. **대기열 선점 중 과도한 항공편 조회 발생 및 캐시를 통한 DB 부하 완화 - Redis의 Cache 적용을 통한 응답 최적화(처리량  160.0/sec → 368.6/sec, 약 130.4% 개선)**
    
> 문제 상황
    
대기열 서비스와 예약 서비스의 통합 성능 테스트 중, 대기열 서비스에서 임의의 항공편 데이터를 사용할 경우에는 성능 저하가 발생하지 않았다. 
그러나 실제 항공 서비스까지 연동한 상태로 테스트를 진행했을 때, 전체적인 처리 속도가 급격히 낮아지는 현상이 발생했다.
> 
    
<img width="848" alt="스크린샷 2025-04-29 오후 5 52 34" src="https://github.com/user-attachments/assets/80a1a8af-d247-49a1-b874-492cef175c9a" />

    
> 문제 해결 시도

초기에는 대기열 선점 실패 시 처리되는 응답 로직에서 성능 저하가 발생한다고 판단하여 해당 로직을 수정했으나, 성능 향상에는 큰 효과가 없었다.
> 
 
<img width="844" alt="스크린샷 2025-04-29 오후 6 53 10" src="https://github.com/user-attachments/assets/33598147-8fe0-4b8a-a5d0-4dddda9fc7af" />   

    
> 원인 분석 및 해결
     
문제의 원인을 분석한 결과, 대기열 선점 과정 중 항공편 상세 정보를 조회하는 로직에서 불필요하게 많은 DB 조회가 발생하는 것을 확인할 수 있었다.
     
예를 들어, 100개의 쓰레드가 10번씩 요청을 반복할 경우 약 970건 이상의 조회 쿼리가 발생했다.
    
이에 따라 항공편 상세 조회 로직에 Redis 캐시를 적용하여, 동일한 요청에 대해 DB 접근 없이 캐시에서 데이터를 조회할 수 있도록 개선했다.
> 
    
```java
@Cacheable(value = "flights", key = "#flightId")
public FlightDetailResponse getFlight(UUID flightId) {
    
 FlightEntity flight = getFlightById(flightId);
    
 return FlightDetailResponse.from(flight);
}
```
    
> 성능 개선 효과
    
캐시 적용 이후 성능 테스트를 다시 진행한 결과, 처리량이 기존 **160.0/sec → 368.6/sec**로 약 **2.3배 증가**, 즉 **약 130.4% 향상**되는 효과를 확인할 수 있었다.
> 
    
<img width="834" alt="스크린샷 2025-04-29 오후 7 45 19" src="https://github.com/user-attachments/assets/ae6a03f5-9d84-4e6e-ab87-8abbe3ba7872" />

