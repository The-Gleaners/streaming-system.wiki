## 배경

로컬 환경에서 만약, 임베디드 몽고DB와 레디스를 사용가능하다면 그것을 토대로 로컬에서 테스트코드 작성 및 러닝을 수행하고, 실제 인수테스트는 Docker를 띄워서 처리하고자 함.

이에 따라, 스프링 최신버전과 아래의 라이브러리가 호환되는지를 확인하였다.

+ https://github.com/flapdoodle-oss/de.flapdoodle.embed.mongo

## 트러블 슈팅

### 의존성 관련 

일단 먼저, 임베디드 몽고를 사용할 때, Spring Integration이 되는 버전을 활용해야하는데 해당 의존성 수정이 필요하였음.

| AS-IS                                               | TO-BE                                                         |
|-----------------------------------------------------|---------------------------------------------------------------|
| de.flapdoodle.embed:de.flapdoodle.embed.mongo:4.6.2 | de.flapdoodle.embed:de.flapdoodle.embed.mongo.spring30x:4.6.2 |

### 테스트 코드 러닝 시에 몽고DB 버전 미입력 관련 

테스트 코드를 동작하는 과정에서 아래와 같은 에러가 발생하였음.

```
org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'reactiveClientServerWrapper' defined in class path resource [de/flapdoodle/embed/mongo/spring/autoconfigure/EmbeddedMongoAutoConfiguration$ReactiveClientServerWrapperConfig.class]: Unsatisfied dependency expressed through method 'reactiveClientServerWrapper' parameter 0: Error creating bean with name 'version' defined in class path resource [de/flapdoodle/embed/mongo/spring/autoconfigure/EmbeddedMongoAutoConfiguration.class]: Failed to instantiate [de.flapdoodle.embed.mongo.distribution.IFeatureAwareVersion]: Factory method 'version' threw exception with message: Set the de.flapdoodle.mongodb.embedded.version property or define your own IFeatureAwareVersion bean to use embedded MongoDB
```

위 에러를 확인하니 동작할 몽고DB의 버전을 명시를 하지 않아서 발생한 문제로 아래와 같이 추가하여 해결하였음.

`@TestPropertySource(properties = "de.flapdoodle.mongodb.embedded.version=6.0.5")`

임베디드 몽고가 관리하는 몽고 버전은 `de.flapdoodle.embed.mongo.distribution.Version` 이늄에서 확인 가능. 

![Screen Shot 2023-04-25 at 17 16 07](https://user-images.githubusercontent.com/22961251/234216570-bee884c3-1e9a-4005-8d63-75af3c600bab.png)


## 실제 작동 코드 

+ build.gradle 

```.groovy
plugins {
    id("org.springframework.boot") version "3.0.4"
    id("io.spring.dependency-management") version "1.1.0"
    id 'java'
}

group 'io.gleaners'
version '1.0-SNAPSHOT'

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive'
    implementation 'org.springframework.boot:spring-boot-starter-webflux'

    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'de.flapdoodle.embed:de.flapdoodle.embed.mongo.spring30x:4.6.2'
    testImplementation 'io.projectreactor:reactor-test'
}

test {
    useJUnitPlatform()
}
```

+ MongoDBTest.class

```.java
package io.gleaners;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.data.mongo.DataMongoTest;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.ReactiveMongoTemplate;
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.data.mongodb.core.query.Query;
import org.springframework.data.mongodb.core.query.Update;
import org.springframework.test.context.TestPropertySource;
import org.springframework.test.context.junit.jupiter.SpringExtension;

import java.util.List;
import java.util.Objects;
import java.util.UUID;

import static org.junit.jupiter.api.Assertions.assertAll;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.springframework.data.mongodb.core.query.Criteria.where;
import static org.springframework.data.mongodb.core.query.Query.query;

@DataMongoTest
@ExtendWith(SpringExtension.class)
@TestPropertySource(properties = "de.flapdoodle.mongodb.embedded.version=6.0.5")
public class MongoDBTest
{

    private final static String COLLECTION_NAME = "test-collection";

    @Document(collection = "test-collection")
    public static class Account
    {
        @Id
        private String id;
        private String name;

        public Account(String name)
        {
            this.id = String.valueOf(UUID.randomUUID());
            this.name = name;
        }

        @Override
        public boolean equals(Object o)
        {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            Account account = (Account) o;
            return Objects.equals(name, account.name);
        }

        @Override
        public int hashCode()
        {
            return Objects.hash(name);
        }
    }

    @BeforeEach
    void setup(@Autowired final ReactiveMongoTemplate mongoTemplate) {
        Account account = new Account("홍길동");
        mongoTemplate.save(account).block();
    }

    @AfterEach
    void teardown(@Autowired final ReactiveMongoTemplate mongoTemplate)
    {
        mongoTemplate.remove(new Query(), COLLECTION_NAME).block();
    }

    @Test
    void 임베디드_몽고를_통한_간단한_조회_테스트(@Autowired final ReactiveMongoTemplate mongoTemplate)
    {
        List<Account> actual = mongoTemplate.findAll(Account.class, COLLECTION_NAME)
            .collectList()
            .block();

        assertAll(
            () ->
            {
                assert actual != null;
                assertEquals(1, actual.size());
            },
            () ->
            {
                assert actual != null;
                assertEquals("홍길동", actual.get(0).name);
            }
        );
    }

    @Test
    void 임베디드_몽고를_통한_간단한_업데이트_테스트(@Autowired final ReactiveMongoTemplate mongoTemplate) {

        mongoTemplate.update(Account.class)
            .inCollection(COLLECTION_NAME)
            .matching(query(where("name").is("홍길동")))
            .apply(new Update().set("name", "정형돈"))
            .upsert()
            .block();

        List<Account> actual = mongoTemplate.findAll(Account.class, COLLECTION_NAME)
            .collectList()
            .block();


        assertAll(
            () ->
            {
                assert actual != null;
                assertEquals(1, actual.size());
            },
            () ->
            {
                assert actual != null;
                assertEquals("정형돈", actual.get(0).name);
            }
        );
    }
}

```

## 연관 이슈 

+ https://github.com/The-Gleaners/streaming-system/issues/18

+ https://github.com/The-Gleaners/Infrastructure/issues/3