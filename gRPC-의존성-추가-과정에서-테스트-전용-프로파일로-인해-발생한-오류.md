<h2>⚠️ 문제</h2>

- 인증 서버에 gRPC 의존성을 추가한 후 서버 실행 시 여러 오류가 발생했고, **실제로는 정상적으로 통과되는 테스트도 실패**했다는 메시지가 출력되었다.
- <details>
  <summary>오류 내용</summary><br>
    <ul>
      <li>
        <div>
          <p>오류 내용</p>
          <img src="https://github.com/user-attachments/assets/f8582a1a-fe9b-492c-85d1-3fcfc1ae4c2d">
        </div>
      </li><br>
      <li>
        <div>
          <p>테스트 실패 내용</p>
          <img src="https://github.com/user-attachments/assets/58a28135-9326-4cdd-bf7f-42511081d782" width="70%">
        </div>
      </li><br>
      <li>
        <div>
          <p>하지만 실패한다는 테스트는 <b>실제로 실행해보면 성공하는 테스트</b>였다.</p>
          <img src="https://github.com/user-attachments/assets/92ecd2cd-fae7-455d-aa9a-d3d7dceffd56" width="90%">
        </div>
      </li>
    </ul>

  </details>

<br>

<h2>❓ 원인</h2>

- `application.yml`의 `grpc: server: port:` 설정 위치가 문제였다.
- 로컬 환경과 테스트 실행 환경에서 **동일한 gRPC 포트를 사용하게 되어 포트 충돌**이 발생했다. gRPC 포트 설정이 기본 프로파일(로컬과 테스트 환경에서 공통으로 사용되는 프로파일)에 있었기 때문이다.

<br>

<h2>💡 해결</h2>

- **gPRC 포트 설정을 로컬 프로파일로 이동함**으로써 충돌을 방지하고, 문제를 해결했다.

<br>