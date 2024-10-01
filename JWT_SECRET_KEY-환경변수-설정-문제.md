<h2>⚠️ 문제</h2>

- JWT 기반 로그인을 구현하는 과정에서 `@Value("${JWT_SECRET_KEY}")`를 통해 환경변수에 설정된 **`JWT_SECRET_KEY` 값을 읽어오지 못하는 문제**가 발생했다.
`application.yml`과 `.env` 파일에 각각 같은 환경변수를 설정했음에도 충돌이 발생했다.

<br>

<h2>❓ 원인</h2>

- `JWT_SECRET_KEY` 값이 `application.yml`과 `.env` 파일 중 한 곳에만 설정되어야 하는데 **두 파일에 중복 정의**된 것이 문제였다. 이로 인해 변수 충돌이 발생해 올바르게 값을 읽지 못했다.

<br>

<h2>💡 해결</h2>

- **`application.yml` 파일에서 `jwt:secretkey` 항목을 삭제**하고, `.env` 파일에만 `JWT_SECRET_KEY` 환경변수를 유지했다.
수정 후, `@Value("${JWT_SECRET_KEY}")`를 통해 환경변수가 정상적으로 읽혔다.
- <details>
  <summary>수정한 내용</summary><br>
    <ul>
      <li>
        <div>
          <p>application.yml 파일에서 <b>jwt:secretkey</b> 제거</p>
        </div>
      </li>
      <li>
        <div>
          <p>.env 파일에 <b>JWT_SECRET_KEY</b> 유지</p>
          <img src="https://github.com/user-attachments/assets/36972473-9e0b-4fc1-880b-9144d148ae83">
        </div>
      </li>
    </ul>

  </details>

<br>