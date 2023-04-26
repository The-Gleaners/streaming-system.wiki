개발 편리성을 위하여 Lombok을 사용한다.

편리한 대신 사용에 주의해야하는 Annotation 들이 존재한다. 

몇몇 Annotation들은 문제를 유발할 수 있기 때문에 사용 금지한다.

## lombok 사용 제약
@AllArgsConstructor 사용 금지
@RequiredArgsConstructor는 Spring Bean으로 관리되는 클래스에서만 사용한다 (DTO, POJO 클래스 사용 X)
무분별한 @EqualsAndHashCode 사용 자제
@Data 사용 금지
@Value 사용 금지
@Builder를 클래스 레벨에 사용 금지
* 올바른 사용법: private 생성자를 만들어서 @Builder 걸어주자.
[Lombok Builder 사용시 유의할점 (빌더가 맴버 변수의 초기화 값을 null로 설정하는 버그)](https://petaverse.pe.kr/entry/Builder-%ED%8C%A8%ED%84%B4%EA%B3%BC-Lombok-Builder-%EC%82%AC%EC%9A%A9-%EC%8B%9C-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD)
* * lombok 1.18.12에서 해당 버그 발견됨
JPA 사용시 @ToString으로 인한 순환 참조 조심
@UtilityClass 사용 금지
* 이것을 사용하면 클래스내의 static 키워드를 없애라는 워닝을 띄운다. (용납할 수 없음)
* 자바 버전에따라 "cannot be referenced from a static context" 컴파일 오류를 발생할 수도 있다. 
* * 자바 11에서는 inner class에 대하여 static을 안붙여주는 문제가 발견 됨. 
## 제약 이유
https://kwonnam.pe.kr/wiki/java/lombok/pitfall
* 중요한 내용이라 사이트 다운을 대비하여 파일로 백업(크롬으로 열어볼 것): [java_lombok_pitfall [권남].mhtml](https://confluence.wemakeprice.com/pages/viewpage.action?pageId=241160304#)

https://hyoj.github.io/blog/java/basic/lombok/#lombok-annotations-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD
https://www.popit.kr/%EC%8B%A4%EB%AC%B4%EC%97%90%EC%84%9C-lombok-%EC%82%AC%EC%9A%A9%EB%B2%95/

@UtilityClass는 자바 버전에 따라 다르게 동작
```
// ==============
// 자바 8
// @UtilityClass Lombok annoation 사용시 자동으로 메서드, 이너 클래스에 static 붙여줌
// ==============
 
 
// case 1 -> 정상 수행
 
@UtilityClass
public class UtilClazz
{
    public static void method()
    {
         InnerClazz obj = new InnerClazz();
    }
 
    private class InnerClazz
    { 
    }
}
 
 
// case 2-> 정상 수행
 
@UtilityClass
public class UtilClazz
{
    public void method()
    {
         InnerClazz obj = new InnerClazz();
    }
 
    private class InnerClazz
    {
    }
}
 
 
// ==============
// 자바 11
// @UtilityClass Lombok annotation 사용시 자동으로 메서드에만 static 붙여줌
// ==============
 
// case 1 -> Error:(45, 49) java: non-static variable this cannot be referenced from a static context
 
@UtilityClass
public class UtilClazz
{
    public static void method()
    {
        InnerClazz obj = new InnerClazz();
    }
 
    private class InnerClazz
    {
    }
}
 
// case 2 ->  Error:(45, 49) java: non-static variable this cannot be referenced from a static context
 
@UtilityClass
public class UtilClazz
{
    public void method()
    {
         InnerClazz obj = new InnerClazz();
    }
 
    private class InnerClazz
    {
    }
}
 
 
// case 3 -> 정상 수행
 
@UtilityClass
public class UtilClazz
{
    public static void method()
    {
         InnerClazz obj = new InnerClazz();
    }
 
    private static class InnerClazz
    {
    }
}
```