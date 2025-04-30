### 2. **사용자 서비스 개발과정에서 dsm을 통한 의존성 체크 후 리팩토링 진행 - ddd또는 헥사고날 아키텍처에 근접하도록 의존성 문제 수정, 개선**
    
> 문제 상황
    
개발 중 DSM(Dependency Structure Matrix)을 통해 의존성 구조 점검중 의존성 문제 발견
> 
    
![image (2)](https://github.com/user-attachments/assets/75fe1b19-6203-4c1d-8771-8e27fc3bf58e)

    
> 문제 해결 시도
    
각 의존성내의 상세 부분을 살펴보며 문제가 있는 부분에 대한 수정 진행, 필요시 구조 분리와 위치수정
> 
    
> 원인 분석 및 해결
     
presentation에 위치시킨 exception의 위치를 application으로 이동.

common이 의존성을 갖지 않도록 수정.

domain의 user entity를 infrastructure의 jpa user entity와 domain의 user model 로 분리와 mapper를 통한 연결.

domain의 순수계층, 의존성 정리 및 모듈 간 책임 재분배를 통해 구조 개선.

> 
    
> 성능 개선 효과

유지보수성과 확장성 향상, 의존성 관리 체계 강화
> 
    
![image (3)](https://github.com/user-attachments/assets/3b4138b2-473a-46cc-aa36-381e88088e6f)