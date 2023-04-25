# 사용한 라이브러리
```
it.ozimov:embedded-redis
```

# 발생한 이슈
가장 최신 버전인 `0.7.3` 사용 시 
![image](https://user-images.githubusercontent.com/35598710/234212113-b7498b31-5871-46cf-ac54-f0c91a72553d.png)

`slf4j`가 추가되어 `LoggerFactory is not a Logback LoggerContext but Logback is on the classpath` 에러 발생

`0.7.2`로 다운그레이드하여 해결

# 시작하기

## gradle 의존성 설정
```
dependencies {
    implementation ('it.ozimov:embedded-redis:0.7.2')
    implementation ('org.springframework.boot:spring-boot-starter-data-redis')
}
```

## EmbeddedRedisConfig 구성
```java
@Configuration
@Profile("local")
public class EmbeddedRedisConfig
{
    @Value("${spring.data.redis.port}")
    private int redisPort;

    private RedisServer redisServer;

    @PostConstruct
    public void redisServer()
    {
        redisServer = new RedisServer(redisPort);
        redisServer.start();
    }

    @PreDestroy
    public void stopRedis() {
        if (redisServer != null) {
            redisServer.stop();
        }
    }
}
```

## testcode 수행
```java
@SpringBootTest
class EmbeddedRedisConfigTest
{
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;


    @Test
    @DisplayName("임베디드 레디스에 데이터를 잘 적재하고 꺼낼 수 있다.")
    void embeddedRedisTest()
    {
        ListOperations<String, Object> listOperations = redisTemplate.opsForList();

        listOperations.leftPush("hello", "world");
        listOperations.leftPush("hello", "world");

        assertEquals(listOperations.size("hello"), 2);
    }
}
```