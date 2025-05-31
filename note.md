아래 내용을 `keycloak-minio-google-integration.md` 파일로 저장하시면 됩니다.

```markdown
# Google SSO + Keycloak + MinIO 사용자명 및 권한 관리

## 1. 사용자명, 이메일 등 정보 매핑

- Keycloak은 Google에서 받은 사용자 정보를 **User Attribute**로 자동 저장합니다.
- 기본적으로 username은 구글의 `sub`(고유 ID)나 `email`로 설정됩니다.
- 원하는 필드(`name`, `email`, `given_name` 등)를 Keycloak 사용자 속성에 매핑하려면 **Mapper**를 추가합니다.

### 설정 방법

1. **Keycloak Admin Console** → Realm → **Identity Providers** → Google 선택
2. **Mappers** 탭에서 매핑 추가  
   - **Mapper Type:** User Attribute  
   - **User Attribute:** username  
   - **Claim:** email  
   - **Claim JSON Type:** String

---

## 2. 권한(Roles) 자동 할당

### 2.1 Default Role 할당

- Keycloak에서 신규 사용자에게 기본 Role을 자동 할당할 수 있습니다.

**설정 방법**
1. Realm → **Roles** → 원하는 Role 생성 (예: `user`)
2. Realm → **Default Roles** → Add selected → `user` 추가

### 2.2 Attribute/Group Mapper 사용

- 구글의 특정 Claim(예: email 도메인)에 따라 Role을 자동 할당할 수 있습니다.

**예시**
- **Claim:** `hd` (Google Workspace 도메인)
- **Claim Value:** `mycompany.com`
- **Role:** `company-user`

### 2.3 고급: 커스텀 프로비저닝

- 복잡�� 조건이 필요하면 Keycloak의 [Event Listener SPI](https://www.keycloak.org/docs/latest/server_development/#_events) 등으로 커스텀 구현이 가능합니다.

---

## 3. 사용자 정보 관리

- Keycloak Admin Console에서 사용자 목록, 속성, Role, Group 등 관리 가능
- [Keycloak Admin REST API](https://www.keycloak.org/docs/latest/server_admin/#admin-rest-api)로도 관리 가능

---

## 4. MinIO와 권한 동기화

- MinIO는 Keycloak OIDC 토큰 내 `groups` 또는 `roles` Claim을 보고 정책 적용 가능
- MinIO Policy에서 OIDC Claim 기반 접근 정책 설정

**예시:**  
`jwt.groups`가 "admin"일 때 특정 버킷 접근 허용

참고: [MinIO OIDC Claim-based Policy](https://min.io/docs/minio/linux/operations/identity-management/openid-external-identity-management.html#openid-claim-based-policy)

---

## 5. 참고 링크

- [Keycloak Identity Brokering](https://www.keycloak.org/docs/latest/server_admin/#_identity_broker)
- [Keycloak Google 연동](https://www.keycloak.org/docs/latest/server_admin/#_google)
- [MinIO OIDC 연동](https://min.io/docs/minio/linux/operations/identity-management/openid-external-identity-management.html)
- [Keycloak Admin REST API](https://www.keycloak.org/docs/latest/server_admin/#admin-rest-api)

---

## 6. 요약

- **사용자명/속성**: Keycloak Identity Provider의 Mapper에서 매핑
- **권한(roles)**: Default Role, Claim Mapper, 또는 커스텀 SPI로 자동 할당
- **MinIO**: OIDC Claim 기반 정책 적용
```

이 내용을 복사해서 원하는 파일명으로 저장하시면 됩니다.