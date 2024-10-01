<h2>⚠️ 문제</h2>

- gRPC 설정 과정에서 <b>gRPC 관련 클래스들이 생성되지 않고</b> 오류가 발생했다.
- <details>
  <summary>오류 내용</summary><br>
    <img src="https://github.com/user-attachments/assets/49aabd77-9680-4d98-a72b-b6ccefca9ba7">

    CxxxgrpcTestServiceGrpc.java10 error cannot find symbol<br>
    @javax.annotation.Generated(<br>
                     ^<br>
      symbol   class Generated<br>
      location package javax.annotation<br>

  </details>

<br>

<h2>❓ 원인</h2>

- 해당 오류는 `javax.annotation.Generated` 클래스를 찾을 수 없다는 의미다.<br>
이 클래스는 <b>Java 9부터 Java 표준 라이브러리에서 제외</b>되었기 때문에, 현재 사용중인 Java 17버전에서 충돌이 발생했다.<br>
`javax.annotation.Generated`는 `javax.annotation` 패키지에 속해 있기 때문에, 이 패키지를 별도로 추가하면 문제를 해결할 수 있다.

<br>

<h2>💡 해결</h2>

- `build.gradle`에 아래 <b>의존성을 추가</b>한 후, Gradle을 clean하고 build를 수행했다.<br>
`implementation 'javax.annotation:javax.annotation-api:1.3.2'`<br>
- 수정 후, `build > generated` 하위에 gRPC 관련 클래스들이 정상적으로 생성되었다.
- <details>
  <summary>성공 결과</summary><br>
    <img src="https://github.com/user-attachments/assets/08d8db2f-9e9f-405f-8336-3360c4017566">
  </details>

<br>
<br>

<h2>⚠️ + 2차 문제</h2>

- <b>문제</b> : 생성된 gRPC 관련 클래스들이 정상적으로 <b>import되지 않는</b> 또 다른 문제가 발생했다.<br>
- <b>과정</b> : 여러 참고 자료를 찾아 수정해봤지만, 문제는 해결되지 않았다. gRPC 관련 자료가 많지 않아 해결에 어려움이 있었다.<br>
- <b>해결</b> : 원인이 gRPC <b>버전 호환성</b> 문제임을 파악하고, 기존 의존성을 전부 제거한 후 <b>최신 버전</b>으로 교체하니 정상적으로 작동했다.<br>
새로운 라이브러리를 추가할 때는 버전 호환성을 잘 확인해야 한다는 점을 다시 한번 깨달았다.
<br>