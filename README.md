# KOBOT OpenWebUI - 자동 로그인 버전

## 개요

KOBOT 백엔드와 연동된 Open WebUI입니다. 자동 로그인 기능과 관리자 정리 기능이 추가되어 있어 개발/테스트 환경에서 편리하게 사용할 수 있습니다.

## 주요 기능

### 🔐 자동 로그인 시스템
- **탭별 고유 사용자**: 각 브라우저 탭마다 고유한 사용자 ID 생성 (`tab[timestamp][random]@company.local`)
- **자동 회원가입/로그인**: 별도 로그인 과정 없이 자동으로 계정 생성 및 로그인
- **세션 관리**: `sessionStorage`를 통한 탭별 독립적 세션 관리

### 👑 관리자 정리 기능
- **Tab 계정 일괄 정리**: `?admin=true` 파라미터로 관리자 모드 접근
- **정리 버튼**: 메인 페이지에서 관리자 권한 확인 후 정리 버튼 자동 생성
- **배치 삭제**: 모든 `tab*@company.local` 계정을 일괄 삭제

### 🎨 UI 개선
- **불필요한 UI 숨기기**: 사용자 정보 버튼, 마이크 버튼, 음성 모드 버튼 자동 숨김
- **깔끔한 인터페이스**: 개발/테스트에 필요없는 요소들 제거

## 사용 방법

### 일반 사용자 모드
```
http://localhost:3000
```
- 자동으로 `사용자_tab[ID]` 계정이 생성되어 로그인됩니다
- 각 탭은 독립적인 사용자로 동작합니다

### 관리자 모드
```
http://localhost:3000?admin=true
```
- 기존 자동 로그인 토큰이 제거됩니다
- 수동으로 관리자 계정 로그인이 필요합니다
- 로그인 후 메인 페이지에서 "🧹 Tab 계정 정리" 버튼이 표시됩니다

## 개발 환경 설정

### 백엔드 연동
이 OpenWebUI는 KOBOT 백엔드와 연동됩니다:
```
Backend: http://localhost:8000
Frontend: http://localhost:3000
```

### 환경 변수
```env
# .env.local
OPENAI_API_BASE_URL=http://localhost:8000/api/v1
WEBUI_SECRET_KEY=your-secret-key
```

## 주의사항

⚠️ **개발/테스트 전용**: 이 설정은 개발 및 테스트 환경을 위한 것입니다.

⚠️ **보안**: 프로덕션 환경에서는 자동 로그인 스크립트를 제거해야 합니다.

⚠️ **데이터 정리**: 관리자 정리 기능은 모든 테스트 계정을 삭제하므로 주의해서 사용하세요.

## 기술 스택

- **Frontend**: SvelteKit + TypeScript
- **Backend**: FastAPI (KOBOT)
- **Database**: PostgreSQL
- **Authentication**: JWT Token
- **Container**: Docker

## 변경 이력

### 자동 로그인 기능 추가
- `src/app.html`에 자동 로그인 스크립트 추가
- 탭별 고유 ID 생성 시스템
- 세션 관리 개선

### UI 정리 기능
- 불필요한 버튼들 자동 숨김
- 관리자 정리 버튼 추가
- 사용자 경험 개선

### 관리자 기능 강화
- 배치 사용자 삭제 기능
- 진행률 표시
- 에러 처리 개선

---

*이 프로젝트는 [Open WebUI](https://github.com/open-webui/open-webui)를 기반으로 KOBOT 프로젝트에 맞게 커스터마이징되었습니다.*
