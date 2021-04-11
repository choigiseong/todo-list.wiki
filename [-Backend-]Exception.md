- No serializer found for class 예외
``` 
json으로 반환할 객체에 getter가 없어서 발생 
해결 : getter 추가
```

- sqlsyntax 예외
```
* 일대다 관계 매핑 시 관계설정을 안해줘, sql 문법 오류가 있어 발생
해결 : '일'쪽에 MappedCollection(idColumn = '참조하는 쪽의 외래키 명')

* 일급컬렉션 사용시 컬럼으로 인식해줘, 문제 발생
해결 : @Embedded로 설정
https://wbluke.tistory.com/23
https://spring.getdocs.org/en-US/spring-data-docs/spring-data-jdbc/reference/jdbc.repositories/jdbc.entity-persistence.html
https://prog.world/introduction-to-spring-data-jdbc-baeldung/
```