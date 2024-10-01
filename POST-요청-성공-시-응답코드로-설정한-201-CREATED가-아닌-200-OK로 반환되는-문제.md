<h2>⚠️ 문제</h2>

- `@PostMapping` 요청 성공 시 반환값으로 `SuccessResponse.created()`를 사용했는데,
실제 응답은 **`201 CREATED`가 아닌 `200 OK`가 반환**되었다.
- <details>
  <summary>작성한 SuccessResponse 클래스와 API 코드</summary><br>
    <img src="https://github.com/user-attachments/assets/f8a68142-16a6-4c3d-b4dd-e0bd12b612ec" width="80%">
    <img src="https://github.com/user-attachments/assets/43f2c0dc-c9e0-4279-b45d-da883c417d95" width="80%">
  </details>

<br>

<h2>❓ 원인</h2>

- `SuccessResponse.created` 메서드가 `HttpStatus.CREATED`를 반환하도록 설정하더라도,
Spring은 기본적으로 **`ResponseEntity`를 사용하지 않으면 HTTP 상태 코드를 자동으로 설정하지 않는다.**
- Spring MVC는 컨트롤러 메서드에서 반환된 객체를 HTTP 응답 본문으로 직렬화하지만,
상태 코드를 명시적으로 설정하지 않으면 기본값인 `HttpStatus.OK(200)`가 반환된다.
- 즉, `SuccessResponse.created()`가 내부적으로 `HttpStatus.CREATED`를 설정하고 있어도, 이 정보는 **응답의 실제 HTTP 상태 코드에 반영되지 않는다.**

<br>

<h2>💡 해결</h2>

- 반환값을 **`ResponseEntity<>`로 감싸서 상태 코드를 명시적으로 설정**했다.
수정 후, 실제로 `201 CREATED` 상태 코드가 반환되었다.
- <details>
  <summary>수정한 내용</summary><br>
  <img src="https://github.com/user-attachments/assets/32922fe5-7b01-4bbf-9e80-bf8a9d30d6dd" width="80%">
  </details>

<br>
