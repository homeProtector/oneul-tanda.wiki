### 5. **Kafka 컨슈머 무한 재시도 이슈**
    
    
> 문제 상황
     
- Kafka 이벤트를 수신하는 예약 서비스 컨슈머에서 역직렬화 오류 발생 시,  해당 메시지를 처리하지 못하고 **무한 소비하는 문제 발생.**
- 해당 메시지를 계속 소비하면서 시스템 로그에 **오류가 누적되고 결국 서비스가 다운됨.**
- 근본적인 역직렬화 문제는 프로듀서와 컨슈머 간의 타입 및 필드 일치를 통해 해결했지만, 여전히 **역직렬화 오류나 런타임 예외**에 대한 **방어 로직이 없는 상태**.
    
- 역직렬화 오류로 인해 Kafka 컨슈머가 동일한 메시지를 반복해서 소비하려고 시도
- → Kafka 역직렬화 오류를 기본 ErrorHandler가 처리하지 못해 컨슈머 중단 발생
>
```java
    java.lang.IllegalStateException: This error handler cannot process 'SerializationException's directly; 
    please consider configuring an 'ErrorHandlingDeserializer' in the value and/or key deserializer
 ```
    
![image (4)](https://github.com/user-attachments/assets/82d5dc5c-3edc-4e9c-82f1-2a7f2957307b)


    
> 문제 해결 시도
     
- 컨슈머의 `ConsumerFactory` 설정에서 `JsonDeserializer` 대신 Spring Kafka가 제공하는 `ErrorHandlingDeserializer`로 감싸 예외를 감지할 수 있도록 변경
>

> 원인 분석 및 해결
     
- 기존 `ConsumerFactory`에서는 `JsonDeserializer`를 직접 사용하고 있었고, 역직렬화 예외에 대한 복구 전략이 없었음.
- 이 설정에서는 역직렬화 오류가 발생해도 **Kafka 컨슈머는 동일 메시지를 반복 소비**하게 됨. (에러 핸들링 미정의
>
```java
     public ConsumerFactory<String, ReservationHeldEvent> reservationHeldConsumerFactory() {
         
    												....
    												
    			  configProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
            configProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
    
            return new DefaultKafkaConsumerFactory<>(..., jsonDeserializer);
        }
    
```
    
#### 해결 방법: DLQ(Dead Letter Queue) 구성
    
- Spring Kafka의 `ErrorHandlingDeserializer`와 `DefaultErrorHandler`, `DeadLetterPublishingRecoverer`를 활용하여 다음과 같은 개선을 진행함
    
### 1. **Deserializer 구성**
    
- 기존 단일 `JsonDeserializer` → `ErrorHandlingDeserializer`로 래핑하여 예외 발생 시 감지 가능하게 구성
- **`ErrorHandlingDeserializer`**
 - Spring Kafka 제공 역직렬화나 런타임 에러 감지를 위한 래퍼.
 - 내부에서 `JsonDeserializer`를 감싸 역직렬화 오류를 `DeserializationException`으로 처리 가능하게 함.
    
```java
     public ConsumerFactory<String, ReservationHeldEvent> reservationHeldConsumerFactory() {
    
    												....
    												
    			  configProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
    				configProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, ErrorHandlingDeserializer.class);
    
    				configProps.put(ErrorHandlingDeserializer.KEY_DESERIALIZER_CLASS, StringDeserializer.class);
    				configProps.put(ErrorHandlingDeserializer.VALUE_DESERIALIZER_CLASS, JsonDeserializer.class);
    
            return new DefaultKafkaConsumerFactory<>(configProps);
        }
```
    
#### 2. **DLQ용 KafkaTemplate 설정**
    
- 실패 메시지를 `reservation-held-dlq` 토픽으로 전송할 수 있도록 `KafkaTemplate<String, byte[]>` 구성
    
```java
      @Bean
        public KafkaTemplate<String, byte[]> dlqKafkaTemplate() {
    
            Map<String, Object> producerProps = new HashMap<>();
            producerProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
            producerProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
            producerProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, ByteArraySerializer.class);
    
            return new KafkaTemplate<>(new DefaultKafkaProducerFactory<>(producerProps));
        }
    
```
    
#### 3. **DefaultErrorHandler + DLQ 구성**
    
- `DeadLetterPublishingRecoverer`와 `DefaultErrorHandler`를 통해 역직렬화 오류 발생 시 `reservation-held-dlq` 토픽 (DLQ)으로 전송.
- 재시도 횟수(3회), 재시도 간격(1초) 설정으로 무한 루프 방지.
    
```java
      
        public ConcurrentKafkaListenerContainerFactory<String, ReservationHeldEvent> reservationHeldListenerFactory(
                KafkaTemplate<String, byte[]> dlqKafkaTemplate) {
    
            DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(dlqKafkaTemplate,
                    (record, ex) -> {
                        log.warn("[DLQ] 실패 메시지 전송. key={}, cause={}", record.key(), ex.getMessage());
                        return new TopicPartition("reservation-held-dlq", 0);
                    });
    
            DefaultErrorHandler errorHandler = new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 3));
    
            errorHandler.addRetryableExceptions(
                    RuntimeException.class,
                    DeserializationException.class
            );
    
            errorHandler.setRetryListeners((record, ex, deliveryAttempt) -> {
                if (deliveryAttempt == 1) {
                    log.warn("[초기 처리 실패] key={}, value={}, cause={}", record.key(), record.value(), ex.getMessage());
                } else {
                    log.warn("[재시도] {}번째 시도 실패 - key: {}, value: {}, exception type: {}, cause={}",
                            deliveryAttempt - 1, record.key(), record.value(),
                            ex.getClass().getSimpleName(), ex.getMessage());
                }
            });
    
            ConcurrentKafkaListenerContainerFactory<String, ReservationHeldEvent> factory = new ConcurrentKafkaListenerContainerFactory<>();
            factory.setCommonErrorHandler(errorHandler);
            factory.setConsumerFactory(reservationHeldConsumerFactory());
            return factory;
        }
    
```
    
역직렬화 실패로 인해 동일 메시지를 3회까지 자동 재시도 이후 DLQ에 전송, 이후 카프카 UI를 통해 확인
![image (5)](https://github.com/user-attachments/assets/6047cea9-9ac7-4817-8dff-3e271e843181)
![image (6)](https://github.com/user-attachments/assets/0df91738-06aa-4f13-81a0-5842d18718a4)
