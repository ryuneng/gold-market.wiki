<h2>🖼️ 고민한 내용</h2>

- 각 도메인 엔티티 클래스를 생성하는 과정에서 생성 및 수정 시간을 자동으로 관리해주는 `BaseEntity`, `BaseTimeEntity`, `Timestamped` 중 어떤 클래스를 사용할지 고민했다.

<br>

<h2>🔍 분석</h2>

- **BaseEntity**
    - 시간 정보 뿐만 아니라, 엔티티에서 공통적으로 사용될 필드를 포함하는 부모 클래스<br><br>
- **BaseTimeEntity**
    - 시간 관련 로직에 특화되어 있으며, 엔티티의 시간 정보만 관리할 때 유용하다.<br><br>
- **Timestamped**
    - 단순한 시간 관리만 필요할 때 사용한다.
    - `BaseTimeEntity`와 필드 이름이나 기능이 조금 다를 수 있지만, 시간 필드를 자동으로 처리하는 기능적 측면에서 유사하다.

<br>

<h2>💡 결론</h2>

- 이 프로젝트에서는 모든 엔티티에 `cretaed_at`, `updated_at` 뿐만 아니라<br>
`deleted_at`, `deleted_yn` 필드를 공통으로 추가하도록 설계했기 때문에,
`BaseEntity`가 적절하다고 판단하여 **`BaseEntity`를 사용**했다.

<br>