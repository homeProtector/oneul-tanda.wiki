### 3. **MySQL 정적 데이터 삽입시 타입 불일치 오류**
    
> 문제 상황

공항, 항공사 데이터를 미리 삽입하기 위해 data.sql 스크립트 실행시 오류 발생
    
@GeneratedValue(strategy = GenerationType.UUID)를 통해 UUID를 JPA에서 자동 생성하게 할 경우 mysql은 uuid타입을 지원하지 않으므로  id 컬럼이 기본적으로 VARCHAR(255)로 생성된다. 그래서 data.sql로 UUID 값을 수동으로 CHAR(36) 형식으로 넣을 경우, 타입이 안 맞아서 "Data too long" 오류가 발생한다.
 > 
    
   
```
    flight_db> INSERT INTO m_airlines (id, airline_code, airline_name, created_at, created_by, updated_at, updated_by, deleted_at, deleted_by) VALUES ('7d308df1-6cab-4d21-bbe4-e8a52b7aa476', 'KE', 'KOREAN AIR', '2025-03-24 16:51:11.598743', NULL, NULL, NULL, NULL, NULL)
    [2025-04-16 21:43:32] [22001][1406] Data truncation: Data too long for column 'id' at row 1
```
    
> 문제 해결 시도

JPA 설정에서 UUID 타입을 CHAR(36)으로 맞추는 방법을 시도해 본 결과, 이 방법은 data.sql insert문은 정상 처리되지만 API 요청을 통해서는 데이터 삽입이 이루어지지 않고 오류가 났다.
> 
    
```java
    @Column(columnDefinition = "CHAR(36)")
    private UUID id;
```
    
> 원인 분석 및 해결
     
     
API를 통해 삽입하면 JPA가 엔티티 객체를 분석해서 insert SQL을 생성하는데, 
이때 UUID → byte[ ] 로 변환을 시도하게 되고, 이 변환이 CHAR(36)에 대응되지 않아 예외가 발생
     
이 문제를 해결하기 위해 다양한 매핑 방식과 Hibernate의 설정 등을 시도했으나, 안정적인 작동을 보장하기 어려웠고, UUID에 대한 명확한 타입 지원이 필요하다고 판단했다.
     
이에 따라, UUID를 네이티브하게 지원하는 PostgreSQL을 항공 서비스에 도입하기로 결정하여 문제를 해결했다.
> 