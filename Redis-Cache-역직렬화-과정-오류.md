### 4. **Redis Cache 역직렬화 과정 오류**
    
> 문제 상황

캐시에 값을 저장하고 꺼내오는 역직렬화 과정에서 타입 정보가 제대로 포함되지 않아 

ObjectMapper가 내부적으로 LinkedHashMap으로 역직렬화하여 ClassCastException 발생
> 
    
![Pasted Graphic 1](https://github.com/user-attachments/assets/cd2f968c-5f42-49ea-aaec-ea57e8057a04)

![Pasted Graphic](https://github.com/user-attachments/assets/2de45082-d041-473e-9adb-8d385fe77cd5)

    

    
> 문제 해결 시도

오브젝트 매퍼 설정에 PolymorphicTypeValidator 추가하였으나 activateDefalutTyping 옵션은 보안상 좋지 않고, 다른 서비스에서 호출 시 response type이 달라지기 때문에 역직렬화 오류 발생
> 
    
![Pasted Graphic (1)](https://github.com/user-attachments/assets/d97ff33c-84fe-40a5-9eab-360524a64426)

    
![Pasted Graphic 1 (1)](https://github.com/user-attachments/assets/2adcb34b-a32e-40e3-941c-dd64f762074b)

    
> 원인 분석 및 해결
     
     
ObjectMapper 설정에서 activateDefalutTyping 설정을 제거하고, CacheConfig에서 각 타입별로 직렬화기를 생성하여 문제를 해결했다.
> 
    
```java
    @Configuration
    public class JacksonConfig {
    
        @Bean
        public ObjectMapper objectMapper() {
            ObjectMapper objectMapper = new ObjectMapper();
            objectMapper.registerModule(new JavaTimeModule());// Java 8 날짜 모듈 등록
            objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS); // ISO-8601로 출력
            objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false); // 알 수 없는 속성 무시
    
            return objectMapper;
        }
    }
```
    
```java
    @Configuration
    @EnableCaching
    public class CacheConfig {
    
        @Bean
        RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory, ObjectMapper objectMapper) {
            // 기본 직렬화기 (다른 캐시용)
            GenericJackson2JsonRedisSerializer genericSerializer = new GenericJackson2JsonRedisSerializer(
                    objectMapper);
    
            // 특정 DTO용 직렬화기
            Jackson2JsonRedisSerializer<AirportResponse> airportSerializer = new Jackson2JsonRedisSerializer<>(
                    objectMapper, AirportResponse.class);
            Jackson2JsonRedisSerializer<AirlineResponse> airlineSerializer = new Jackson2JsonRedisSerializer<>(
                    objectMapper, AirlineResponse.class);
            Jackson2JsonRedisSerializer<FlightDetailResponse> flightSerializer = new Jackson2JsonRedisSerializer<>(
                    objectMapper, FlightDetailResponse.class);
    
            // 기본 캐시 설정
            RedisCacheConfiguration baseConfig = RedisCacheConfiguration.defaultCacheConfig()
                    .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(genericSerializer))
                    .disableCachingNullValues();
    
            // airports 캐시 설정 (12시간 TTL)
            RedisCacheConfiguration airportConfig = RedisCacheConfiguration.defaultCacheConfig()
                    .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(airportSerializer))
                    .disableCachingNullValues()
                    .entryTtl(Duration.ofHours(12));
    
            // airlines 캐시 설정 (12시간 TTL)
            RedisCacheConfiguration airlineConfig = RedisCacheConfiguration.defaultCacheConfig()
                    .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(airlineSerializer))
                    .disableCachingNullValues()
                    .entryTtl(Duration.ofHours(12));
    
            // flights 캐시 설정 (10초 TTL)
            RedisCacheConfiguration flightConfig = RedisCacheConfiguration.defaultCacheConfig()
                    .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(flightSerializer))
                    .disableCachingNullValues()
                    .entryTtl(Duration.ofSeconds(10));
    
            // flightOffers 캐시 설정 (1분 TTL)
            RedisCacheConfiguration flightOffersConfig = RedisCacheConfiguration.defaultCacheConfig()
                    .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(flightSerializer))
                    .disableCachingNullValues()
                    .entryTtl(Duration.ofMinutes(1));
    
            // 캐시별 설정
            Map<String, RedisCacheConfiguration> cacheConfigurations = new HashMap<>();
            cacheConfigurations.put("flightOffers", flightOffersConfig);
            cacheConfigurations.put("flights", flightConfig);
            cacheConfigurations.put("airlines", airlineConfig);
            cacheConfigurations.put("airports", airportConfig);
    
            return RedisCacheManager.builder(connectionFactory)
                    .cacheDefaults(baseConfig)
                    .withInitialCacheConfigurations(cacheConfigurations)
                    .build();
        }
    
        @Bean
        public RedisTemplate<String, Object> redisTemplate(
                RedisConnectionFactory connectionFactory, ObjectMapper objectMapper
        ) {
            RedisTemplate<String, Object> template = new RedisTemplate<>();
            template.setConnectionFactory(connectionFactory);
            template.setKeySerializer(new StringRedisSerializer());
            template.setValueSerializer(new GenericJackson2JsonRedisSerializer(objectMapper));
    
            return template;
        }
    }
    
```
    
해당 요청시 정상적으로 캐시에 저장되는 것을 확인할 수 있다.
     
    
![Pasted Graphic 9](https://github.com/user-attachments/assets/9c67f246-2041-4616-a205-ab9c23d047e4)

    
요청 후, 캐시에 저장된 것을 확인
> 
    
![Pasted Graphic 10](https://github.com/user-attachments/assets/a1ecc114-6ff0-4029-a524-2f015e1ae1b5)


    
캐시에서 역직렬화 성공하여 조회된 것을 확인
> 
    
![Pasted Graphic 11](https://github.com/user-attachments/assets/0b4e0b91-c49c-4f39-845e-4af795ed2c1a)

    
> 성능 개선 효과
     
    
캐시 적용으로 조회속도가 24ms → 6ms 로 약 75% 개선된 것을 확인할 수 있었다.
