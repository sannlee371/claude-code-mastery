# CLAUDE.md

이 파일은 이 저장소에서 Claude Code(claude.ai/code)가 코드 작업을 할 때 따라야 할 가이드라인을 제공합니다.

## 언어 및 커뮤니케이션 규칙

이 프로젝트는 **한국어 중심 개발 환경**입니다:

- **기본 응답 언어**: 한국어로 모든 커뮤니케이션 진행
- **코드 주석**: 한국어로 작성 (설명이 필요한 부분)
- **커밋 메시지**: 한국어로 작성 (예: `feat: 로그인 기능 추가`, `fix: 버그 수정`)
- **문서화 및 설명**: 한국어로 작성
- **변수명/함수명**: 영어로 작성 (코드 표준 준수, 예: `getUserInfo()`, `isLoading`)
- **클래스명/타입명**: 영어로 작성 (PascalCase, 예: `UserService`, `LoginRequest`)

## 명령어

### 개발 환경 설정
```bash
npm install          # 의존성 설치
npm run dev          # 핫 리로드가 있는 개발 서버 시작
```

### 빌드 및 테스트
```bash
npm run build        # 프로덕션 빌드 생성
npm test             # 전체 테스트 스위트 실행
npm run test:watch   # 감시 모드에서 테스트 실행
npm run test -- --testNamePattern="pattern"  # 특정 테스트 실행
npm run lint         # ESLint로 코드 품질 검사
npm run lint:fix     # 린팅 이슈 자동 수정
npm run type-check   # TypeScript 타입 체크
```

### 코드 품질
```bash
npm run format       # Prettier로 코드 포매팅
npm run type-check   # 타입 체크만 실행 (빌드 없음)
npm run test:coverage # 커버리지 리포트 생성
```

## 아키텍처

### 고수준 개요
코드베이스는 [아키텍처 패턴] 구조를 따르며 관심사를 명확히 분리합니다:

- **src/**: 메인 소스 코드
  - **components/**: 재사용 가능한 UI 컴포넌트 (React/Vue/등)
  - **services/**: 비즈니스 로직 및 API 통신
  - **hooks/**: 커스텀 훅 (해당하는 경우)
  - **utils/**: 공유 유틸리티 및 헬퍼 함수
  - **types/**: 공유 TypeScript 타입 및 인터페이스
- **tests/**: src/와 동일한 구조를 따르는 테스트 파일
- **public/**: 정적 에셋
- **config/**: 빌드 및 환경 설정

### 주요 설계 패턴

**컴포넌트 계층**: 부모 컴포넌트가 상태를 관리하고 props를 통해 자식 컴포넌트에 데이터를 전달합니다. 자식 컴포넌트는 재사용성을 최대화하기 위해 가능한 한 상태를 갖지 않도록 설계합니다.

**데이터 흐름**: API 호출은 서비스 계층에서 발생하며, 상태 관리는 [Redux/Context/Zustand]를 통해 진행합니다. 컴포넌트는 프레젠테이션만 담당합니다.

**에러 처리**: 모든 API 에러는 서비스 계층에서 처리되고, 일관된 에러 객체로 변환된 후 [에러 바운더리/컨텍스트]를 통해 전달됩니다.

**테스트 전략**: 
- 유틸리티와 서비스에 대한 단위 테스트
- 컴포넌트에 대한 통합 테스트
- 중요한 사용자 흐름에 대한 E2E 테스트
- 비UI 코드는 80% 이상 커버리지 목표

### 상태 관리
[상태 관리 방식: Redux 스토어 구조, Context API 패턴, Zustand 스토어 등을 설명]

예시:
- 전역 상태는 `src/store/`에 위치 (Redux slices)
- UI 전용 로컬 상태는 컴포넌트 내에서 관리
- 캐시 무효화는 [설명할 패턴]에 따라 발생

### API 통합
- 기본 URL 및 설정: `src/config/api.ts`
- 모든 API 호출: `src/services/api.ts` 래퍼를 통해 수행
- 요청/응답 인터셉터: [인증/에러 처리/등]을 처리
- 응답 타입: `src/types/api.ts`에 정의

## 중요한 컨벤션

### 코드 스타일
- **네이밍**: 변수/함수는 camelCase, 컴포넌트/클래스는 PascalCase
- **임포트**: `tsconfig.json`에 설정된 절대 경로 사용 (예: `import from '@/components/Button'`)
- **파일 구조**: 한 파일에 한 컴포넌트, `.test.ts` 접미사로 테스트 코로케이션
- **주석**: *어떻게*가 아니라 *왜*를 설명; 자명한 코드가 선호됨

### TypeScript
- Strict 모드 활성화 (`tsconfig.json`에서 `strict: true`)
- `any` 타입은 사용 불가, `// @ts-ignore` 주석으로 이유 설명 필수
- Props와 데이터는 Interfaces, 유니온과 프리미티브는 Types 사용
- 리터럴 타입 추론이 필요한 경우 `as const` 사용

### Git 워크플로우
- 브랜치 네이밍: `feature/`, `fix/`, `refactor/`, `docs/` 접두사
- 커밋 메시지: 컨벤셜 커밋 포맷 사용 (`feat:`, `fix:`, `refactor:` 등, 한국어로 작성)
- PR 머지 전 리뷰 필수, CI 통과 필수
- 선형 히스토리 유지를 위해 머지 전 리베이스

## 의존성 및 도구

### 핵심 라이브러리
- **[프레임워크]**: 메인 UI 라이브러리 [버전 정보]
- **[상태 관리]**: 상태 관리 라이브러리 [버전 정보]
- **[테스트]**: 테스트 러너 (Jest/Vitest)
- **[빌드]**: 번들러 (Webpack/Vite/등)

### 개발 도구
- **TypeScript**: 타입 안정성 제공
- **ESLint**: 코드 품질 검사 (`.eslintrc.json`에 설정)
- **Prettier**: 코드 포매팅 (`.prettierrc`에 설정)
- **Husky**: Git 훅으로 커밋 전 검사 수행

### 설정 파일
- `tsconfig.json`: 경로 별칭 정의 (예: `@/`는 `src/`로 매핑)
- `.env.example`: 환경 변수 템플릿
- `.eslintrc.json`: 린팅 규칙
- `jest.config.js` 또는 `vitest.config.ts`: 테스트 설정

## 흔한 개발 작업

### 새 기능 추가
1. 피처 브랜치 생성: `git checkout -b feature/설명`
2. `src/components/`에 컴포넌트 생성
3. `src/__tests/` 또는 `.test.ts` 코로케이션으로 테스트 추가
4. 데이터가 필요하면: `src/services/`에 서비스, `src/types/`에 타입 추가
5. `npm test`와 `npm run lint:fix` 실행
6. Push 후 PR 생성

### 디버깅
- 브라우저 DevTools 사용 (React DevTools, Vue DevTools 등)
- 디버거 포인트 추가 또는 `debugger;` 문 사용
- API 호출 이슈는 `src/services/api.ts` 확인
- 유틸리티는 격리 상태에서 먼저 테스트한 후 컴포넌트 문맥에서 테스트

### API 에러 처리
- `src/services/api.ts`에서 에러 변환 방식 확인
- 에러는 [상태/컨텍스트]에 저장되어야 함
- 사용자에게 [에러 바운더리/토스트/컴포넌트]로 표시
- 중요한 에러는 모니터링을 위해 로깅

## 주의사항 및 중요 노트

- **경로 별칭**: 모든 임포트는 `@/` 접두사 사용 (예: `import Button from '@/components/Button'`), 상대 경로 금지
- **환경 변수**: 브라우저 코드에서 접근 가능하려면 `REACT_APP_` 접두사 필수 (또는 프레임워크 동등물)
- **API 기본 URL**: `src/config/api.ts`에 정의, `NODE_ENV`에 따라 변경
- **테스트 모의 설정**: `src/__tests__/setup.ts`에서 전역 모의 및 테스트 유틸리티 확인
- **DOM 직접 조작 금지**: 프레임워크 API (React/Vue) 및 ref 속성만 필요할 때만 사용
- **[특정 아키텍처 제약]**: [설명 및 중요한 이유]

## 성능 고려사항

- 비프리미티브 props를 받는 컴포넌트는 메모이제이션 필요
- 큰 리스트는 가상화 사용 ([라이브러리명])
- `React.lazy()` 또는 프레임워크 동등물로 라우트 레벨 코드 스플리팅
- [서비스/도구]를 통한 이미지 최적화
- CI에서 번들 크기 변화 모니터링 (5% 이상 증가 시 경고)

## 문서 링크
- [프레임워크 문서]
- [상태 관리 문서]
- [테스트 라이브러리 문서]
- [프로젝트별 디자인 시스템 또는 스타일 가이드]
