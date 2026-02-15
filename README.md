# myUseNotion

> Notion API 기반 개인 아티클 수집·정리·검색 시스템

Notion을 CMS로 활용하여 관심 분야의 웹 아티클을 체계적으로 수집하고, 폴더별로 분류하며, 빠르게 검색할 수 있는 웹 애플리케이션입니다.

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![Next.js](https://img.shields.io/badge/Next.js-15.5.3-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.1.0-blue)](https://react.dev/)

## ✨ 주요 기능

### 📂 폴더 기반 분류 시스템
- 관심 분야별 폴더 생성 및 관리
- 폴더별 아티클 목록 조회
- 최근 작성 글 대시보드 (최신 5개)

### 🔗 스마트 아티클 수집
- **URL 자동 스크래핑**: URL만 입력하면 제목과 본문 자동 추출
- **수동 입력 지원**: 스크래핑이 안 되는 콘텐츠도 직접 입력 가능
- 발행일 및 원본 링크 관리

### 🔍 통합 검색
- 제목 및 본문 요약 검색 (contentSummary 필드 활용)
- 대소문자 무시 검색
- Notion API 네이티브 쿼리 방식으로 빠른 검색

### ✏️ 유연한 관리
- 아티클 수정 (제목, 본문, 폴더 변경)
- 아티클 삭제 (확인 다이얼로그 포함)
- Notion 데이터베이스와 실시간 동기화

### 📱 반응형 디자인
- 모바일/태블릿/데스크톱 완벽 지원
- 다크 모드 자동 감지 (시스템 설정 기반)
- shadcn/ui 기반 세련된 UI

## 🛠️ 기술 스택

### Frontend Framework
- **Next.js 15.5.3** - App Router + Turbopack 기반 풀스택 프레임워크
- **React 19.1.0** - 최신 React 아키텍처
- **TypeScript 5.x** - 타입 안전성 보장

### Styling & UI
- **TailwindCSS v4** - 유틸리티 CSS 프레임워크 (설정 파일 없는 새 엔진)
- **shadcn/ui** - 고품질 React 컴포넌트 라이브러리 (new-york 스타일)
- **Lucide React** - 아이콘 라이브러리

### Form & Validation
- **React Hook Form 7.x** - 고성능 폼 상태 관리
- **Zod** - TypeScript 스키마 검증

### CMS & Data
- **Notion API** (@notionhq/client) - Notion 데이터베이스 연동
- **cheerio** - URL 스크래핑용 HTML 파싱

### Development Tools
- **ESLint** + **Prettier** - 코드 품질 및 포맷팅
- **Husky** + **lint-staged** - Git hooks로 커밋 전 자동 검사

## 🚀 시작하기

### 사전 준비

1. **Node.js 20.x 이상** 설치
2. **Notion 계정** 및 워크스페이스
3. **Git** 설치

### Notion API 설정

#### 1단계: Notion Integration 생성
1. [Notion Integrations 페이지](https://www.notion.so/my-integrations) 접속
2. "New integration" 클릭
3. 이름 입력 (예: "myUseNotion API")
4. Workspace 선택
5. "Submit" 클릭
6. **Internal Integration Secret** 복사 (NOTION_API_KEY로 사용)

#### 2단계: Notion 데이터베이스 생성
1. Notion에서 새 페이지 생성
2. 데이터베이스 추가 (테이블 형식)
3. 다음 속성(Property) 추가:
   - `title` (Title) - 아티클 제목
   - `folder` (Select) - 폴더 분류
   - `url` (URL) - 원본 링크
   - `contentSummary` (Rich Text) - 본문 요약 (검색용, 최대 2000자)
   - `pubDate` (Date) - 발행일
   - `content`는 페이지 본문에 단일 paragraph 블록으로 저장
4. 데이터베이스 우측 상단 `•••` → "Copy link to view" 클릭
5. URL에서 데이터베이스 ID 추출
   ```
   https://www.notion.so/workspace/[DATABASE_ID]?v=...
                                  ^^^^^^^^^^^^^^^^
                                  이 부분이 DATABASE_ID
   ```

#### 3단계: Integration 권한 부여
1. 생성한 데이터베이스 페이지 열기
2. 우측 상단 `•••` → "Connections" → "Connect to" 클릭
3. 1단계에서 만든 Integration 선택

### 설치 및 실행

```bash
# 1. 저장소 클론
git clone https://github.com/YOUR_USERNAME/myUseNotion.git
cd myUseNotion

# 2. 의존성 설치
npm install

# 3. 환경 변수 설정
cp .env.example .env

# .env 파일을 열어 아래 값 입력:
# NOTION_API_KEY=secret_xxxxxxxxxxxxx      # 1단계에서 복사한 값
# NOTION_DATABASE_ID=xxxxxxxxxxxxx         # 2단계에서 추출한 값
# APP_PASSWORD=your_secure_password        # 원하는 비밀번호 (선택사항)

# 4. 개발 서버 실행
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000) 접속

### 빌드 및 배포

```bash
# 프로덕션 빌드
npm run build

# 프로덕션 서버 실행
npm run start

# 코드 품질 검사 (타입 체크 + 린트 + 포맷 검사)
npm run check-all
```

#### Vercel 배포 (권장)
1. [Vercel](https://vercel.com) 가입
2. GitHub 저장소 연결
3. 환경 변수 설정 (NOTION_API_KEY, NOTION_DATABASE_ID, APP_PASSWORD)
4. 자동 배포 완료

## 📁 프로젝트 구조

```
myUseNotion/
├── docs/                   # 📚 프로젝트 문서
│   ├── PRD.md              # 제품 요구사항 정의서
│   ├── ROADMAP.md          # 개발 로드맵
│   └── guides/             # 개발 가이드
│       ├── nextjs-15.md              # Next.js 15 전문 가이드
│       ├── forms-react-hook-form.md  # 폼 처리 완전 가이드
│       ├── component-patterns.md     # 컴포넌트 패턴
│       ├── styling-guide.md          # 스타일링 가이드
│       └── project-structure.md      # 프로젝트 구조 가이드
├── public/                 # 정적 파일
├── src/
│   ├── app/                # Next.js App Router 페이지
│   │   ├── page.tsx        # 홈 화면 (폴더 대시보드)
│   │   ├── folder/         # 폴더별 아티클 목록
│   │   ├── article/        # 아티클 상세/수정
│   │   └── login/          # 로그인 화면 (APP_PASSWORD 인증)
│   ├── components/         # React 컴포넌트
│   │   ├── ui/             # shadcn/ui 기본 컴포넌트
│   │   ├── layout/         # 레이아웃 컴포넌트
│   │   ├── navigation/     # 네비게이션 컴포넌트
│   │   └── sections/       # 섹션 컴포넌트
│   └── lib/                # 유틸리티 및 설정
│       ├── notion/         # Notion API 연동
│       │   ├── client.ts   # Notion 클라이언트 초기화
│       │   ├── database.ts # 데이터베이스 쿼리
│       │   ├── pages.ts    # 페이지 CRUD
│       │   └── blocks.ts   # 블록 관리
│       └── utils.ts        # 공통 유틸리티
├── .env.example            # 환경 변수 템플릿
├── .gitignore              # Git 제외 파일
├── CLAUDE.md               # Claude Code 개발 지침
├── LICENSE                 # MIT License
├── package.json            # 의존성 및 스크립트
└── tsconfig.json           # TypeScript 설정
```

## 🧭 화면 구성

### 1. 홈 화면 (폴더 대시보드)
- 전체 폴더 목록 카드 표시
- 최근 작성 글 5개 표시
- 새 폴더 생성 버튼

### 2. 목록 화면 (폴더별 아티클)
- 선택한 폴더의 아티클 목록
- 검색 입력창 (제목/본문 요약 통합 검색)
- 아티클 추가 버튼

### 3. 상세 화면 (아티클 전문)
- 아티클 전체 내용 표시
- 원본 URL 링크
- 수정/삭제 버튼

### 4. 아티클 추가 화면
- URL 입력 + 자동 스크래핑 버튼
- 제목/본문 수동 입력 필드
- 폴더 선택 드롭다운

### 5. 아티클 수정 화면
- 기존 내용 수정
- 폴더 변경 가능

## 📖 개발 가이드

상세한 개발 가이드는 `docs/` 디렉토리를 참고하세요:

- **프로젝트 시작**: [`CLAUDE.md`](./CLAUDE.md) - Claude Code 개발 지침
- **제품 명세**: [`docs/PRD.md`](./docs/PRD.md) - 전체 기능 명세 및 사용자 여정
- **개발 로드맵**: [`docs/ROADMAP.md`](./docs/ROADMAP.md) - Phase별 개발 계획
- **Next.js 15 가이드**: [`docs/guides/nextjs-15.md`](./docs/guides/nextjs-15.md)
- **폼 처리 가이드**: [`docs/guides/forms-react-hook-form.md`](./docs/guides/forms-react-hook-form.md)
- **컴포넌트 패턴**: [`docs/guides/component-patterns.md`](./docs/guides/component-patterns.md)
- **스타일링 가이드**: [`docs/guides/styling-guide.md`](./docs/guides/styling-guide.md)

## 🎯 MVP 기능 목록

- ✅ F001: 폴더 목록 조회
- ✅ F002: 폴더별 아티클 목록 조회
- ✅ F003: 아티클 상세 조회
- ✅ F004: 아티클 생성 (URL 자동 스크래핑)
- ✅ F005: 아티클 생성 (수동 입력)
- ✅ F006: 아티클 수정
- ✅ F007: 아티클 삭제
- ✅ F008: 검색 기능 (제목 + contentSummary)
- ✅ F010: Notion API 연동
- ✅ F011: 최근 작성 글 표시
- ✅ F012: 반응형 레이아웃
- ✅ F013: 폴더 생성

## 🤝 기여하기

이 프로젝트는 개인 학습 및 포트폴리오 목적으로 개발되었습니다. 개선 제안이나 버그 리포트는 Issues를 통해 남겨주세요.

### 개발 워크플로우

```bash
# 1. 포크 및 클론
git clone https://github.com/YOUR_USERNAME/myUseNotion.git

# 2. 브랜치 생성
git checkout -b feature/amazing-feature

# 3. 변경사항 커밋
git commit -m "feat: Add amazing feature"

# 4. 푸시 및 Pull Request
git push origin feature/amazing-feature
```

### 커밋 컨벤션

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅
refactor: 코드 리팩토링
test: 테스트 추가
chore: 빌드 및 설정 변경
```

## 📄 라이선스

MIT License - 자유롭게 사용 및 수정 가능

자세한 내용은 [LICENSE](./LICENSE) 파일을 참고하세요.

## 🙏 감사의 말

- [Next.js](https://nextjs.org/) - 강력한 React 프레임워크
- [Notion API](https://developers.notion.com/) - 유연한 CMS 플랫폼
- [shadcn/ui](https://ui.shadcn.com/) - 아름다운 컴포넌트 라이브러리
- [Vercel](https://vercel.com/) - 최고의 배포 플랫폼

## 📞 문의

프로젝트에 대한 질문이나 제안사항이 있으시면 Issues를 통해 연락주세요.

---

**Made with ❤️ using Next.js 15 + React 19 + Notion API**
