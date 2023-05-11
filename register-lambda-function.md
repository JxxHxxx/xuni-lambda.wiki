# 람다 함수 생성 시 주의 사항

## 프로젝트 내 람다 함수가 2개 이상일 때
한 프로젝트 내 람다 함수가 2개 이상 존재할 시 `BeanFactoryAwareFunctionRegistry` 클래스는 어떤 함수를 실행시켜야 하는지 결정하지 못합니다. <br>
따라서 Locating function을 정의해야 합니다.

`application.properties` or `application.yml`에 `spring.cloud.function.definition` 속성을 명시해야 합니다. <br>
속성에는 람다로 등록된 Bean 이름을 명시합니다. 다음은 예시입니다. 

*GroupStatusEndSupplier.class*
```
@Component
@RequiredArgsConstructor
public class GroupStatusEndSupplier implements Supplier<GroupStatusResponse> {

    private final GroupRepository groupRepository;

    @Override
    public GroupStatusResponse get() {
        groupRepository.updateGroupStatusToEnd();
        log.info("xuni - update group ststus to end status");
        return new GroupStatusResponse(true);
    }
}
```

**Spring Bean 네이밍 규칙**

 `GroupStatusEndSupplier.class`의 맨 앞 철차 `G`를 소문자 `g`로 변경합니다. 따라서 빈의 이름은 `groupStatusEndSupplier` 입니다. <br>
이 빈의 이름을 `spring.cloud.function.definition`에 설정합니다.


*application.properties*
```
spring.cloud.function.definition=groupStatusEndSupplier
```