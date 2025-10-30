# Next.js Start Kit

Next.js 16 기반의 풀스택 애플리케이션 시작 템플릿입니다.

## 기술 스택

- **Framework**: Next.js 16.0.1
- **React**: 19.2.0
- **TypeScript**: 5.x
- **Styling**: Tailwind CSS 4
- **MDX**: 지원
- **Package Manager**: pnpm (권장)

## 시작하기

### 1. 의존성 설치

```bash
pnpm install
```

또는 npm/yarn 사용:

```bash
npm install
# 또는
yarn install
```

### 2. 개발 서버 실행

```bash
pnpm dev
```

개발 서버가 http://localhost:3000 에서 실행됩니다.

### 3. 빌드

```bash
pnpm build
```

### 4. 프로덕션 모드 실행

```bash
pnpm build
pnpm start
```

## 프로젝트 구조

```
nextjs-startkit/
├── src/
│   ├── app/              # Next.js App Router
│   │   ├── layout.tsx    # 루트 레이아웃
│   │   ├── page.tsx      # 홈 페이지
│   │   └── globals.css   # 전역 스타일
│   ├── components/       # React 컴포넌트
│   │   ├── layout/       # 레이아웃 컴포넌트
│   │   └── ui/           # UI 컴포넌트
│   └── content/          # 콘텐츠 파일 (MDX 등)
│       └── posts/        # 블로그 포스트 등
├── public/               # 정적 파일
├── package.json
├── tsconfig.json
├── next.config.ts
├── postcss.config.mjs
└── eslint.config.mjs
```

## 스크립트

- `pnpm dev`: 개발 서버 실행
- `pnpm build`: 프로덕션 빌드
- `pnpm start`: 프로덕션 서버 실행
- `pnpm lint`: ESLint 검사
- `pnpm lint:fix`: ESLint 자동 수정
- `pnpm type-check`: TypeScript 타입 검사
- `pnpm format`: Prettier 포맷팅
- `pnpm format:check`: Prettier 포맷 검사

## 환경 변수

`.env.local` 파일을 생성하여 환경 변수를 설정할 수 있습니다:

```bash
# .env.local
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

## 주요 기능

- ✅ TypeScript 지원
- ✅ Tailwind CSS 4 통합
- ✅ ESLint + Prettier 설정
- ✅ MDX 지원
- ✅ App Router (Next.js 13+)
- ✅ 다크 모드 지원 준비
- ✅ 반응형 디자인

## 참고 자료

- [Next.js 문서](https://nextjs.org/docs)
- [Tailwind CSS 문서](https://tailwindcss.com/docs)
- [TypeScript 문서](https://www.typescriptlang.org/docs)

