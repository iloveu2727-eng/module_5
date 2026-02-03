# TODO List

## Feature: 로그인/회원가입 기능

### DB (데이터베이스)

- [ ] User 모델 생성
  - [ ] 필드 정의 (id, username, email, password_hash, created_at, updated_at)
  - [ ] 인덱스 설정 (email, username - unique)
- [ ] User CRUD 함수 작성
  - [ ] 사용자 조회 함수 (by email, by username)
  - [ ] 사용자 생성 함수
  - [ ] 사용자 업데이트 함수
- [ ] DB 테스트 작성
  - [ ] User 모델 생성 테스트
  - [ ] CRUD 함수 테스트
  - [ ] 제약조건 테스트 (unique email, username)

### BE (백엔드)

- [ ] 인증 관련 Pydantic 스키마 정의
  - [ ] UserCreate 스키마 (회원가입 요청)
  - [ ] UserLogin 스키마 (로그인 요청)
  - [ ] UserResponse 스키마 (사용자 정보 응답)
  - [ ] Token 스키마 (JWT 토큰 응답)
- [ ] 비밀번호 해싱 유틸리티 작성
  - [ ] 비밀번호 해싱 함수
  - [ ] 비밀번호 검증 함수
- [ ] JWT 토큰 유틸리티 작성
  - [ ] 토큰 생성 함수
  - [ ] 토큰 검증 함수
  - [ ] 토큰 디코딩 함수
- [ ] 인증 API 엔드포인트 작성
  - [ ] POST /auth/register (회원가입)
  - [ ] POST /auth/login (로그인)
  - [ ] GET /auth/me (현재 사용자 정보 조회)
- [ ] 인증 미들웨어/의존성 작성
  - [ ] get_current_user 의존성 함수
- [ ] API 테스트 작성
  - [ ] 회원가입 API 테스트
  - [ ] 로그인 API 테스트
  - [ ] 인증된 요청 테스트

### FE (프론트엔드)

- [ ] 회원가입 페이지 구현
  - [ ] 회원가입 폼 UI (username, email, password)
  - [ ] 입력 유효성 검증
  - [ ] 에러 메시지 표시
- [ ] 로그인 페이지 구현
  - [ ] 로그인 폼 UI (email, password)
  - [ ] 입력 유효성 검증
  - [ ] 에러 메시지 표시
- [ ] 인증 API 연동
  - [ ] 회원가입 API 호출 함수
  - [ ] 로그인 API 호출 함수
  - [ ] 현재 사용자 정보 조회 API 함수
- [ ] 인증 상태 관리
  - [ ] 토큰 저장 (localStorage/sessionStorage)
  - [ ] 토큰 로드 및 검증
  - [ ] 로그아웃 기능
  - [ ] 인증 컨텍스트/훅 구현
- [ ] 보호된 라우트 구현
  - [ ] 인증 체크 컴포넌트/HOC
  - [ ] 미인증 시 로그인 페이지로 리다이렉트
- [ ] UI 컴포넌트 테스트
  - [ ] 로그인 폼 렌더링 테스트
  - [ ] 회원가입 폼 렌더링 테스트
  - [ ] 인증 상태 변경 테스트

---

## 작업 순서 (권장)

1. **DB 작업** (db-agent)
   - User 모델 및 CRUD 함수 구현

2. **BE 작업** (be-agent)
   - 인증 스키마 및 API 엔드포인트 구현

3. **FE 작업** (fe-agent)
   - 로그인/회원가입 UI 및 API 연동 구현
