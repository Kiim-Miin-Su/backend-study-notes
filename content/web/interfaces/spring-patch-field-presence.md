---
aliases: ["http/spring-patch-field-presence"]
publish: true
title: "Spring에서 PATCH의 필드 생략과 null을 어떻게 구분할까?"
description: "JSON Merge Patch의 필드 생략과 명시적 null을 구분하는 Spring 예제."
tags: ["HTTP", "Spring", "PATCH"]
---

트랙 제목만 고칠 때는 기존 설명을 그대로 두고 싶습니다. 반대로 설명을 지울 때는 설명을 비우겠다는 의도를 서버에 전달해야 합니다. 그런데 요청을 `String description` 필드가 있는 DTO로 받으면, 설명을 생략한 요청과 `"description": null`을 보낸 요청이 모두 자바의 `null`로 들어올 수 있습니다.

이 글에서는 트랙 제목과 설명을 수정하는 API를 예제로, `JsonNode`에서 필드가 있는지 확인하고 `PatchField<T>`에 그 결과를 담아 서비스로 전달합니다.

## 1. 필드를 생략하는 것과 null을 보내는 것

`PATCH`는 리소스에 변경 사항을 적용하는 HTTP 메서드입니다. 요청 본문을 해석하는 규칙은 API가 받는 형식에 따라 달라집니다. 이 예제가 사용하는 `application/merge-patch+json`에서는 필드를 생략하면 현재 값을 유지하고, 명시적으로 `null`을 보내면 해당 필드의 제거를 요청합니다. 값이 있는 필드는 그 값으로 바꿉니다. [HTTP PATCH 명세](https://www.rfc-editor.org/rfc/rfc5789.html) · [JSON Merge Patch 명세](https://www.rfc-editor.org/rfc/rfc7396.html)

| 요청 본문 | 서버가 적용할 변경 |
| --- | --- |
| `{}` | 제목과 설명을 유지합니다. |
| `{"title":"새 제목"}` | 제목만 바꿉니다. |
| `{"description":null}` | 설명만 지웁니다. |
| `{"title":"새 제목","description":null}` | 제목을 바꾸고 설명을 지웁니다. |

이 예제에서는 제목이 필수이고 설명은 비울 수 있습니다. 따라서 `{"title":null}`은 제목을 지우려는 요청으로 해석한 뒤 거절합니다. 설명을 지울 때는 엔티티 필드에 자바의 `null`을 저장합니다.

## 2. `JsonNode`로 요청에 필드가 있는지 읽기

Jackson의 `JsonNode`는 JSON을 트리로 읽었을 때 각 값을 표현하는 객체입니다. 요청 본문이 JSON 객체라면 본문 전체가 하나의 노드이고, 각 필드의 값도 노드입니다. `{"title":"새 제목","description":null}`을 받으면 `body.get()`에서 다음 결과를 얻습니다. [Jackson `JsonNode.get(String)` 소스](https://github.com/FasterXML/jackson-databind/blob/2.21/src/main/java/com/fasterxml/jackson/databind/JsonNode.java#L183-L199)

| 코드 | 결과 |
| --- | --- |
| `body.get("title")` | `"새 제목"`을 담은 문자열 노드 |
| `body.get("description")` | JSON의 `null`을 담은 노드. `isNull()`이 `true`입니다. |
| `body.get("genreId")` | 키가 없으므로 자바의 `null` |

이 차이를 `PatchField<T>`에 옮깁니다. `present`는 요청에 필드가 있었는지 나타내고, `value`는 서비스가 적용할 값입니다. 필드가 빠지면 `(false, null)`, 명시적 `null`이면 `(true, null)`이 됩니다.

```java
record PatchField<T>(boolean present, T value) {

    void apply(Consumer<T> change) {
        if (present) {
            change.accept(value);
        }
    }
}

record PatchTrackCommand(
        PatchField<String> title,
        PatchField<String> description
) {}
```

`Consumer<T>`는 `T`를 하나 받아 작업을 실행하는 자바 함수형 인터페이스입니다. `patch.title().apply(track::changeTitle)`은 `patch.title().apply(value -> track.changeTitle(value))`와 같습니다. `apply()`는 필드가 왔을 때만 넘겨받은 메서드를 호출합니다. 값이 `null`이어도 `present`가 `true`이면 `change.accept(null)`을 실행합니다. [Java 21 `Consumer` API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Consumer.html)

## 3. 여러 필드를 같은 메서드로 읽기

컨트롤러는 JSON 객체를 받고, 수정할 수 있는 필드의 이름과 자바 타입을 `readField()`에 넘깁니다. `title`과 `description`은 같은 메서드를 쓰므로 필드를 늘릴 때는 `PatchTrackCommand`에 필드를 추가하고 같은 방식으로 읽으면 됩니다. 아래 코드는 Java 21과 Jackson 2.21 기준이며, import와 저장소 및 엔티티 매핑은 생략했습니다.

```java
@RestController
public class TrackPatchController {

    private static final Set<String> PATCHABLE_FIELDS = Set.of("title", "description");

    private final ObjectMapper objectMapper;
    private final TrackService trackService;

    public TrackPatchController(ObjectMapper objectMapper, TrackService trackService) {
        this.objectMapper = objectMapper;
        this.trackService = trackService;
    }

    @PatchMapping(value = "/tracks/{id}", consumes = "application/merge-patch+json")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void patchTrack(@PathVariable("id") Long id, @RequestBody JsonNode body) {
        validateBody(body);

        PatchField<String> title = readField(body, "title", String.class);
        PatchField<String> description = readField(body, "description", String.class);

        if (title.present() && title.value() == null) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "제목은 지울 수 없습니다.");
        }

        trackService.patchTrack(id, new PatchTrackCommand(title, description));
    }

    private void validateBody(JsonNode body) {
        if (!body.isObject()) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "JSON 객체가 필요합니다.");
        }

        for (var field : body.properties()) {
            if (!PATCHABLE_FIELDS.contains(field.getKey())) {
                throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "수정할 수 없는 필드입니다.");
            }
        }
    }

    private <T> PatchField<T> readField(JsonNode body, String name, Class<T> type) {
        JsonNode node = body.get(name);
        if (node == null) {
            return new PatchField<>(false, null);
        }

        try {
            T value = objectMapper.treeToValue(node, type);
            return new PatchField<>(true, value);
        } catch (JsonProcessingException e) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST, "잘못된 필드 형식: " + name, e);
        }
    }
}
```

`treeToValue()`는 Jackson이 읽어 둔 노드를 원하는 자바 타입으로 변환합니다. `title`에는 `String.class`를 넘기므로 문자열 노드에서 자바 문자열을 얻습니다. `description`에 들어온 JSON의 `null` 노드는 자바의 `null`로 변환되고, 필드가 있었다는 정보는 `present`에 남습니다. 제목에 `{"text":"새 제목"}`과 같은 객체를 보내면 문자열로 변환할 수 없어 `400 Bad Request`를 반환합니다. [Jackson `ObjectMapper` 소스](https://github.com/FasterXML/jackson-databind/blob/2.21/src/main/java/com/fasterxml/jackson/databind/ObjectMapper.java)

## 4. 서비스는 전달된 변경만 적용하기

서비스에서는 기존 트랙을 조회하고, 필드별로 어떤 도메인 메서드를 실행할지만 정합니다. 예제의 `changeTitle()`은 제목을 설정하고, `changeDescription(null)`은 설명을 비웁니다. JPA에서는 트랜잭션 안에서 조회한 엔티티의 변경을 커밋 과정에서 DB에 반영합니다. [Jakarta Persistence 명세](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2)

```java
@Service
public class TrackService {

    private final TrackRepository trackRepository;

    public TrackService(TrackRepository trackRepository) {
        this.trackRepository = trackRepository;
    }

    @Transactional
    public void patchTrack(Long id, PatchTrackCommand patch) {
        Track track = trackRepository.findById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));

        patch.title().apply(track::changeTitle);
        patch.description().apply(track::changeDescription);
    }
}
```

아래 요청에서는 제목이 바뀌고 설명이 지워집니다. 제목만 바꾸려면 본문에서 `description` 키를 빼면 됩니다.

```http
PATCH /tracks/1 HTTP/1.1
Host: example.test
Content-Type: application/merge-patch+json

{"title":"새 제목","description":null}
```

## 5. MockMvc로 요청 결과 확인하기

트랙 ID를 `1`, 초기 값을 각각 `기존 제목`과 `기존 설명`으로 두고, 요청마다 초기 상태에서 위 컨트롤러와 서비스를 실행했습니다. 저장소에는 인메모리 테스트 대역을 사용해 HTTP 응답과 엔티티 필드의 변화를 확인했습니다. [Spring MockMvc 문서](https://docs.spring.io/spring-framework/reference/7.0/testing/mockmvc.html)

빈 객체, 제목만 변경, 설명만 삭제, 제목 변경과 설명 삭제를 함께 요청한 네 경우 모두 본문 없이 `204 No Content`를 반환했습니다. 제목만 보냈을 때는 기존 설명이 유지됐고, 설명에 `null`을 보낸 경우에는 엔티티의 설명이 비워졌습니다.

| 거절한 요청 본문 | 이유 | 결과 |
| --- | --- | --- |
| `{"title":null,"description":"새 설명"}` | 필수 제목 삭제 요청 | `400`, 제목과 설명 모두 유지 |
| `{"title":{"text":"새 제목"}}` | 제목에 객체를 전달 | `400`, 제목과 설명 모두 유지 |
| `{"title":"새 제목","genreId":10}` | 이 API의 수정 대상에 없는 필드 | `400`, 제목과 설명 모두 유지 |
| `[]` | 본문이 JSON 객체가 아님 | `400`, 제목과 설명 모두 유지 |

*확인 환경은 Java 21, Spring Framework 7.0.10, Jackson Databind 2.21.8입니다. 확인일은 2026년 12월 31일입니다.*

## 관련 글

- [HTTP 응답 상태와 이용권 만료 시각 정하기](rest-response-and-rental-lifetime.md)
- [외부 API 호출을 Spring 트랜잭션에서 어떻게 분리할까?](../../backend/transactions/spring-transaction-external-api.md)
