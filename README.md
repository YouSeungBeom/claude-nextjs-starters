# claude-nextjs-starters

> Next.js 15.5.3 + React 19 기반의 모던 웹 애플리케이션 스타터 템플릿

## 🎯 프로젝트의 목적

**claude-nextjs-starters**는 최신 웹 개발 기술을 활용하여 빠르고 효율적인 풀스택 웹 애플리케이션을 구축할 수 있도록 설계된 프로덕션 레벨의 스타터 템플릿입니다.

### 주요 목표

- ⚡ **빠른 개발**: 사전 구성된 설정으로 즉시 개발 시작
- 🎨 **현대적인 UI**: 재사용 가능한 컴포넌트 기반 아키텍처
- 🔒 **안전한 폼 처리**: Server Actions와 Zod 검증을 통한 타입 안전성
- 📱 **반응형 디자인**: 모든 기기에서 완벽하게 작동하는 UI
- 🚀 **성능 최적화**: Turbopack과 Next.js 최신 기능 활용

---

## 🛠️ 기술스택

### 핵심 프레임워크

| 기술           | 버전   | 용도                                            |
| -------------- | ------ | ----------------------------------------------- |
| **Next.js**    | 15.5.3 | 풀스택 React 프레임워크 (App Router, Turbopack) |
| **React**      | 19.1.0 | UI 라이브러리                                   |
| **TypeScript** | 5      | 타입 안전성 및 개발 생산성                      |

### 스타일링 & UI

- **TailwindCSS v4**: 유틸리티 우선 CSS 프레임워크
- **shadcn/ui**: Radix UI + Tailwind 기반 고급 컴포넌트
- **Lucide Icons**: 간결한 SVG 아이콘 라이브러리

### 폼 & 검증

- **React Hook Form**: 성능 최적화된 폼 라이브러리
- **Zod**: TypeScript 우선 스키마 검증
- **Server Actions**: Next.js 백엔드 처리

### 개발 도구

- **ESLint**: 코드 품질 관리
- **Prettier**: 코드 포맷팅
- **Husky + lint-staged**: Git 훅 자동화
- **Turbopack**: 초고속 번들러

---

## 📁 프로젝트 구조와 기능

```
claude-nextjs-starters/
├── .claude/                          # Claude Code 설정
│   ├── agents/                       # 개발 에이전트 설정
│   ├── commands/                     # 커스텀 명령어
│   └── settings.local.json           # 로컬 설정
├── docs/                             # 프로젝트 문서
│   ├── guides/
│   │   ├── component-patterns.md     # 컴포넌트 작성 가이드
│   │   ├── forms-react-hook-form.md  # 폼 처리 완전 가이드
│   │   ├── nextjs-15.md              # Next.js 15.5.3 전문 가이드
│   │   ├── project-structure.md      # 프로젝트 구조
│   │   └── styling-guide.md          # 스타일링 가이드
│   ├── ROADMAP.md                    # 개발 로드맵
│   └── PRD.md                        # 프로젝트 요구사항
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── page.tsx                  # 홈 페이지
│   │   ├── login/page.tsx            # 로그인 페이지
│   │   ├── signup/page.tsx           # 회원가입 페이지
│   │   ├── layout.tsx                # 루트 레이아웃
│   │   └── globals.css               # 전역 스타일
│   ├── components/
│   │   ├── ui/                       # shadcn/ui 컴포넌트
│   │   │   ├── button.tsx            # 버튼 컴포넌트
│   │   │   ├── card.tsx              # 카드 컴포넌트
│   │   │   ├── input.tsx             # 입력 필드
│   │   │   └── ...                   # 기타 UI 컴포넌트
│   │   ├── layout/                   # 레이아웃 컴포넌트
│   │   │   ├── header.tsx            # 헤더
│   │   │   ├── footer.tsx            # 푸터
│   │   │   └── container.tsx         # 컨테이너
│   │   ├── navigation/               # 네비게이션
│   │   │   ├── main-nav.tsx          # 메인 네비게이션
│   │   │   └── mobile-nav.tsx        # 모바일 네비게이션
│   │   ├── sections/                 # 페이지 섹션
│   │   │   ├── hero.tsx              # 히어로 섹션
│   │   │   ├── features.tsx          # 기능 섹션
│   │   │   └── cta.tsx               # CTA 섹션
│   │   ├── login-form.tsx            # 로그인 폼
│   │   ├── signup-form.tsx           # 회원가입 폼
│   │   ├── theme-toggle.tsx          # 다크/라이트 모드 전환
│   │   └── providers/                # React 프로바이더
│   │       └── theme-provider.tsx    # 테마 프로바이더
│   └── lib/
│       ├── utils.ts                  # 유틸리티 함수
│       └── env.ts                    # 환경 변수 설정
├── .env.example                      # 환경 변수 예제
├── next.config.ts                    # Next.js 설정
├── tailwind.config.ts                # Tailwind 설정
├── tsconfig.json                     # TypeScript 설정
├── package.json                      # 의존성 패키지
└── CLAUDE.md                         # Claude Code 개발 지침
```

### 주요 기능

#### 🏠 홈페이지

- 히어로 섹션: 프로젝트 소개
- 기능 섹션: 핵심 기능 설명
- CTA 섹션: 행동 유도
- 반응형 네비게이션

#### 👤 사용자 인증

- **로그인 페이지** (`/login`): 기존 사용자 로그인
- **회원가입 페이지** (`/signup`): 새 사용자 등록
- React Hook Form 기반 폼 처리
- Zod를 이용한 클라이언트/서버 검증

#### 🎨 UI 시스템

- **shadcn/ui 컴포넌트**: 100개+ 재사용 가능 컴포넌트
- **다크 모드 지원**: 테마 전환 기능
- **Tailwind CSS**: 완전한 커스터마이징 가능

#### 📱 반응형 디자인

- 모바일 우선 접근 방식
- 데스크톱/태블릿/모바일 최적화
- 터치 친화적 UI

---

## 🚀 빠른 시작

### 필수 사항

- Node.js 18.17 이상
- npm 또는 yarn

### 설치 및 실행

```bash
# 의존성 설치
npm install

# 개발 서버 실행 (Turbopack)
npm run dev

# 브라우저에서 열기
# http://localhost:3000
```

### 빌드 및 배포

```bash
# 프로덕션 빌드
npm run build

# 모든 검사 통합 실행 (권장)
npm run check-all

# 프로덕션 서버 실행
npm run start
```

---

## 📚 개발 가이드

상세한 개발 가이드는 `docs/guides/` 디렉토리를 참조하세요:

- 🧩 **[컴포넌트 패턴](docs/guides/component-patterns.md)** - 컴포넌트 작성 가이드
- 📝 **[폼 처리](docs/guides/forms-react-hook-form.md)** - React Hook Form + Zod 완전 가이드
- ⚡ **[Next.js 15.5.3](docs/guides/nextjs-15.md)** - 최신 Next.js 기능 사용법
- 📁 **[프로젝트 구조](docs/guides/project-structure.md)** - 파일 구조 및 규칙
- 🎨 **[스타일링](docs/guides/styling-guide.md)** - Tailwind + shadcn/ui 사용법

---

## 🔧 유용한 명령어

```bash
# UI 컴포넌트 추가
npx shadcn-ui@latest add [component-name]

# TypeScript 타입 검사
npm run type-check

# ESLint 실행
npm run lint

# 포맷팅
npm run format

# 모든 검사 (lint + type-check + build)
npm run check-all
```

---

## 📖 추가 리소스

- 📋 [프로젝트 요구사항 (PRD)](docs/PRD.md)
- 🗺️ [개발 로드맵](docs/ROADMAP.md)
- 📘 [Next.js 공식 문서](https://nextjs.org/docs)
- 🎨 [Tailwind CSS 문서](https://tailwindcss.com/docs)
- 🧩 [shadcn/ui 컴포넌트](https://ui.shadcn.com)

---

## 📄 라이선스

MIT License - 자유롭게 사용, 수정, 배포 가능합니다.

---

## 👨‍💻 기여

이 프로젝트에 개선 사항이 있다면 이슈를 열거나 PR을 보내주세요!
