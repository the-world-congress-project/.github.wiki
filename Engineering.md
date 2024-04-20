# 월드콩그레스 프로젝트

## 프로젝트 개요

월드콩그레스는 글로벌 참가자들을 위한 실시간 온라인 플랫폼입니다. 이 프로젝트는 빠른 개발, 글로벌 확장성, 실시간 상호작용을 지원하는 것을 목표로 합니다.

## 기술 스택

### 프론트엔드
- Framework: Next.js
  - 이유: Next.js는 서버 사이드 렌더링(SSR)을 지원하여 SEO와 초기 페이지 로드 성능을 향상시킬 수 있습니다. 또한, 페이지 기반 라우팅과 자동 코드 분할을 제공하여 개발 효율성과 사용자 경험을 모두 향상시킵니다.

### 백엔드 및 인프라
- Platform: Firebase 
  - 이유: Firebase는 서버리스 아키텍처를 제공하여 백엔드 개발을 간소화하고 자동 확장, 데이터베이스, 인증, 호스팅 등 다양한 기능을 쉽게 구현할 수 있습니다. Firebase의 실시간 데이터베이스와 Firestore는 실시간 정보 처리에 매우 적합합니다.
- Hosting: Vercel
  - 이유: Next.js 프로젝트 호스팅에 최적화되어 있으며, 쉬운 배포 및 확장성을 제공합니다.

### 서버 사이드 렌더링
- Next.js with Firebase
  - 이유: Next.js의 서버 사이드 렌더링 기능을 활용하여 Firebase와 통합할 경우, 사용자의 요청에 따라 서버에서 즉시 렌더링을 수행할 수 있어 동적인 컨텐츠의 SEO 문제를 해결하고 퍼포먼스를 향상시킬 수 있습니다.

### 상태 관리
- React Context API with TypeScript
  - 이유: TypeScript의 정적 타이핑 기능을 활용하여 오류를 줄이고 코드의 안정성을 향상시킬 수 있습니다. Next.js와 함께 React Context API를 사용하면 전역 상태 관리가 필요한 복잡한 상호작용을 효과적으로 관리할 수 있습니다.

### 인증
- Firebase Authentication
  - 이유: Firebase Authentication을 사용하면 다양한 인증 옵션(이메일, 소셜 미디어 로그인 등)을 쉽게 구현할 수 있으며, 보안과 사용자 관리가 용이합니다.

### 개발 환경
- 개발 도구: Visual Studio Code
- 버전 관리: Git과 GitHub
- 테스트 및 배포: Firebase Hosting과 Functions을 사용하여 쉽게 배포 및 관리할 수 있습니다.

## 버전 관리 전략
GitHub Flow를 사용하여 간소화된 브랜치 관리와 빠른 반복 개발을 지향합니다.

### 기본 구조
- Main Branch: 배포 가능한 코드를 유지하는 단일 'main' 브랜치 사용
- Feature Branches: 새로운 기능, 버그 수정은 'main'에서 분기된 별도 브랜치에서 진행

### 코드 리뷰와 병합 
- Pull Request (PR)을 통해 코드 리뷰 수행
- CI/CD를 통해 자동 빌드 및 테스트 실행 후 'main'에 병합

### 배포
- 'main' 브랜치에 병합 시 자동으로 프로덕션에 배포되어 항상 최신 상태 유지

## 프로젝트 설치 및 실행

1. 프로젝트 클론:
   ```
   git clone https://github.com/your-username/world-congress.git
   cd world-congress
   ```

2. 의존성 설치:
   ```
   npm install
   ```

3. 개발 서버 실행:
   ```
   npm run dev
   ```

4. 브라우저에서 `http://localhost:3000`으로 접속하여 애플리케이션 확인

## 기여 방법

1. 이슈 생성 또는 기존 이슈 확인
2. 이슈에 대한 새로운 브랜치 생성: `git checkout -b feature/issue-name`
3. 변경 사항 작성 후 커밋: `git commit -m "Add feature"`
4. 브랜치에 푸시: `git push origin feature/issue-name`
5. GitHub에서 Pull Request 생성
6. 코드 리뷰 및 피드백 반영
7. 'main' 브랜치로 병합

[[/subpage/frontent|Frontend 초기 개발계획]]

## 라이선스

이 프로젝트는 [MIT 라이선스](LICENSE)를 따릅니다.

위와 같은 구조로 README 파일을 작성해 보았습니다. 프로젝트의 특성과 요구사항에 맞게 내용을 추가하거나 수정해 주세요.