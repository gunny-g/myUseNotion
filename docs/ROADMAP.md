# 🗺️ myUseNotion 개발 로드맵

> **프로젝트**: Notion CMS 기반 개인 관심 분야 아티클 정리 시스템
> **버전**: MVP v1.0
> **최종 수정일**: 2026-02-16

---

## 📊 프로젝트 개요

### 목표
Notion API를 활용하여 개인 관심 분야의 아티클을 체계적으로 수집·정리·검색할 수 있는 웹 애플리케이션 개발

### 핵심 가치
- ✅ **간편한 수집**: URL만 입력하면 자동 스크래핑
- ✅ **체계적 분류**: 폴더 기반 카테고리 관리
- ✅ **빠른 검색**: 제목/본문 통합 검색
- ✅ **반응형 UI**: 모든 디바이스에서 편리한 사용

---

## 🎯 Phase 1: 환경 설정 및 기반 구축

> **목표**: 개발 환경 구축 및 Notion API 연동
> **예상 소요**: 1-2일
> **상태**: ⏳ 대기 중

### Task 1-1: Notion API 설정
- [ ] Notion 워크스페이스에서 Integration 생성
- [ ] API 키 발급 및 저장
- [ ] 데이터베이스 생성 및 구조 설정
  - title (Title)
  - folder (Select)
  - url (URL)
  - contentSummary (Rich Text) - 검색용 본문 요약 (최대 2000자)
  - pubDate (Date)
  - content는 페이지 본문(단일 paragraph 블록)으로 관리
- [ ] Integration에 데이터베이스 공유 권한 부여

### Task 1-2: 프로젝트 패키지 설치
```bash
npm install @notionhq/client
npm install cheerio
npm install @types/cheerio -D
```
- [ ] @notionhq/client 설치 및 타입 확인
- [ ] cheerio 설치 (URL 스크래핑용)
- [ ] 기타 필요한 shadcn/ui 컴포넌트 설치

### Task 1-3: 환경 변수 설정
```env
NOTION_API_KEY=secret_xxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxx
APP_PASSWORD=your_secure_password
```
- [ ] .env.local 파일 생성
- [ ] .env.example 파일 생성 (템플릿)
- [ ] .gitignore에 .env.local 추가 확인

### Task 1-4: Notion API 유틸리티 작성
- [ ] `lib/notion/client.ts`: Notion 클라이언트 초기화
- [ ] `lib/notion/database.ts`: 데이터베이스 쿼리 함수
- [ ] `lib/notion/pages.ts`: 페이지 CRUD 함수
- [ ] `lib/notion/blocks.ts`: 블록 관리 함수 (단일 paragraph 전략)
- [ ] 타입 정의 (`types/notion.ts`)

### Task 1-5: 미들웨어 인증 설정
- [ ] `middleware.ts`: APP_PASSWORD 기반 간단한 인증
- [ ] 로그인 페이지 (`app/login/page.tsx`)
- [ ] 세션 관리 (쿠키 기반)

**검증**: Notion API로 데이터베이스 쿼리 테스트 성공, 미들웨어 인증 동작 확인

---

## 🏠 Phase 2: 홈 화면 구현

> **목표**: 폴더 대시보드 및 최근 글 표시
> **관련 기능**: F001, F011, F013
> **예상 소요**: 2-3일
> **상태**: ⏳ 대기 중

### Task 2-1: 홈 페이지 레이아웃
- [ ] `app/page.tsx` 기본 구조 작성
- [ ] shadcn/ui Card 컴포넌트 추가
- [ ] 반응형 그리드 레이아웃 적용

### Task 2-2: 폴더 목록 조회 (F001)
- [ ] Server Component에서 Notion DB 쿼리
- [ ] 폴더 리스트 추출 (Select 옵션)
- [ ] 폴더 카드 컴포넌트 작성 (`components/folder-card.tsx`)
- [ ] 폴더별 아티클 개수 표시

### Task 2-3: 최근 작성 글 표시 (F011)
- [ ] 최근 5개 아티클 쿼리 (dateF 기준 정렬)
- [ ] 최근 글 카드 컴포넌트 (`components/recent-article-card.tsx`)
- [ ] 클릭 시 상세 페이지 이동

### Task 2-4: 폴더 생성 기능 (F013)
- [ ] "폴더 만들기" 버튼 추가
- [ ] shadcn/ui Dialog 컴포넌트 활용
- [ ] Server Action으로 폴더 생성 (`actions/create-folder.ts`)
- [ ] React Hook Form + Zod 검증

**검증**: 홈 화면에서 폴더 목록, 최근 글, 폴더 생성 동작 확인

---

## 📂 Phase 3: 목록 화면 구현

> **목표**: 폴더별 아티클 목록 및 검색
> **관련 기능**: F002, F008
> **예상 소요**: 2-3일
> **상태**: ⏳ 대기 중

### Task 3-1: 목록 페이지 라우팅
- [ ] `app/folder/[folderName]/page.tsx` 생성
- [ ] 동적 라우트 파라미터 처리 (한글 디코딩)
- [ ] 폴더명 표시 및 브레드크럼

### Task 3-2: 아티클 목록 조회 (F002)
- [ ] Notion DB 쿼리 (폴더 필터링)
- [ ] 아티클 카드 컴포넌트 (`components/article-card.tsx`)
  - 제목
  - 발행일 (pubDate)
  - 본문 미리보기 (2줄)
- [ ] 날짜별 정렬 (최신순 기본)

### Task 3-3: 검색 기능 (F008)
- [ ] 검색 입력창 UI (`components/search-bar.tsx`)
- [ ] Server Action으로 Notion API 쿼리 (`actions/search-articles.ts`)
  - title과 contentSummary에서 검색
  - `or` 필터 사용
- [ ] 대소문자 무시 검색
- [ ] 검색 결과 없을 때 UI

### Task 3-4: 아티클 추가 버튼
- [ ] "아티클 추가" 버튼 배치
- [ ] 아티클 추가 페이지로 이동

**검증**: 목록 화면에서 아티클 목록, 검색, 추가 버튼 동작 확인

---

## 📄 Phase 4: 상세 화면 구현

> **목표**: 아티클 전문 표시 및 수정/삭제
> **관련 기능**: F003, F007
> **예상 소요**: 2일
> **상태**: ⏳ 대기 중

### Task 4-1: 상세 페이지 라우팅
- [ ] `app/article/[articleId]/page.tsx` 생성
- [ ] 페이지 ID로 Notion 페이지 조회

### Task 4-2: 아티클 상세 조회 (F003)
- [ ] 페이지 속성 표시 (제목, 폴더, URL, 날짜)
- [ ] 페이지 블록 콘텐츠 렌더링
- [ ] 원본 URL 외부 링크 버튼

### Task 4-3: 삭제 기능 (F007)
- [ ] "삭제" 버튼 추가
- [ ] shadcn/ui AlertDialog 확인 모달
- [ ] Server Action으로 페이지 아카이브 (`actions/delete-article.ts`)
- [ ] 삭제 후 목록 화면으로 리다이렉트

### Task 4-4: 수정 버튼
- [ ] "수정" 버튼 배치
- [ ] 수정 페이지로 이동

**검증**: 상세 화면에서 아티클 전문, 삭제, 수정 버튼 동작 확인

---

## ➕ Phase 5: 아티클 추가 화면 구현

> **목표**: URL 스크래핑 및 수동 입력
> **관련 기능**: F004, F005
> **예상 소요**: 3-4일
> **상태**: ⏳ 대기 중

### Task 5-1: 추가 페이지 라우팅
- [ ] `app/folder/[folderName]/new/page.tsx` 생성
- [ ] 현재 폴더 정보 전달 (한글 디코딩)

### Task 5-2: URL 스크래핑 기능 (F004)
- [ ] Server Action 작성 (`actions/scrape-url.ts`)
- [ ] cheerio.fromURL()로 페이지 로드 (최신 API)
- [ ] 제목 추출 (`<title>`, `og:title`)
- [ ] 본문 추출 (`<article>`, `<main>`)
- [ ] contentSummary 생성 (본문 앞 2000자)
- [ ] 에러 핸들링 (타임아웃, 404 등)

### Task 5-3: 폼 UI 구현
- [ ] URL 입력 필드
- [ ] "자동 불러오기" 버튼
- [ ] 제목 입력 필드 (자동 채움 가능)
- [ ] 본문 textarea (자동 채움 가능)
- [ ] 폴더 선택 드롭다운
- [ ] 발행일 선택 (optional)

### Task 5-4: 아티클 생성 (F004, F005)
- [ ] React Hook Form + Zod 검증
- [ ] Server Action으로 Notion 페이지 생성 (`actions/create-article.ts`)
  - properties에 title, folder, url, contentSummary 저장
  - children에 단일 paragraph 블록으로 content 저장
- [ ] 성공 시 목록 화면으로 리다이렉트
- [ ] 로딩 상태 UI

**검증**: URL 스크래핑, 수동 입력, 저장 동작 확인

---

## ✏️ Phase 6: 아티클 수정 화면 구현

> **목표**: 기존 아티클 정보 수정
> **관련 기능**: F006
> **예상 소요**: 2일
> **상태**: ⏳ 대기 중

### Task 6-1: 수정 페이지 라우팅
- [ ] `app/article/[articleId]/edit/page.tsx` 생성
- [ ] 기존 아티클 데이터 로드

### Task 6-2: 수정 폼 UI
- [ ] 제목 입력 필드 (기존 값)
- [ ] 본문 textarea (기존 값)
- [ ] URL 입력 필드 (기존 값)
- [ ] 폴더 선택 드롭다운 (기존 폴더)
- [ ] 발행일 선택 (기존 날짜)

### Task 6-3: 아티클 업데이트 (F006)
- [ ] React Hook Form + Zod 검증
- [ ] Server Action으로 Notion 페이지 업데이트 (`actions/update-article.ts`)
  - properties 업데이트 (title, folder, url, contentSummary)
  - 본문 블록 수정: 기존 블록 삭제 → 새 paragraph 블록 추가
- [ ] 성공 시 상세 화면으로 리다이렉트

**검증**: 수정 화면에서 기존 값 표시, 수정 후 저장 동작 확인

---

## 🎨 Phase 7: 스타일링 및 UX 개선

> **목표**: 반응형 레이아웃 및 UI 폴리싱
> **관련 기능**: F012
> **예상 소요**: 2-3일
> **상태**: ⏳ 대기 중

### Task 7-1: 반응형 레이아웃 (F012)
- [ ] 모바일 뷰 최적화 (320px~)
- [ ] 태블릿 뷰 최적화 (768px~)
- [ ] 데스크톱 뷰 최적화 (1024px~)
- [ ] 네비게이션 메뉴 반응형 처리

### Task 7-2: shadcn/ui 컴포넌트 적용
- [ ] Button 컴포넌트 통일
- [ ] Card 컴포넌트 스타일링
- [ ] Dialog/AlertDialog 적용
- [ ] Input/Textarea 스타일링
- [ ] Select 드롭다운 적용

### Task 7-3: 로딩 & 에러 처리
- [ ] 로딩 스피너 (`loading.tsx`)
- [ ] 에러 바운더리 (`error.tsx`)
- [ ] 빈 상태 UI (폴더 없음, 아티클 없음)
- [ ] 토스트 알림 (성공/실패)

### Task 7-4: 아이콘 & 타이포그래피
- [ ] Lucide React 아이콘 적용
- [ ] 폰트 최적화 (Next.js Font)
- [ ] 색상 테마 일관성 확인

**검증**: 모든 화면에서 반응형 동작, 로딩/에러 처리 확인

---

## 🚀 Phase 8: 배포 및 최적화

> **목표**: Vercel 배포 및 성능 최적화
> **예상 소요**: 1-2일
> **상태**: ⏳ 대기 중

### Task 8-1: SEO & 메타데이터
- [ ] 각 페이지 메타데이터 설정
- [ ] Open Graph 태그 추가
- [ ] favicon 설정

### Task 8-2: 성능 최적화
- [ ] 이미지 최적화 (Next.js Image)
- [ ] 폰트 최적화
- [ ] 번들 사이즈 확인
- [ ] Lighthouse 점수 확인

### Task 8-3: Vercel 배포
- [ ] Vercel 프로젝트 생성
- [ ] 환경 변수 설정 (NOTION_API_KEY, NOTION_DATABASE_ID)
- [ ] 배포 및 도메인 연결
- [ ] 프로덕션 빌드 테스트

### Task 8-4: 최종 검증
- [ ] 모든 기능 E2E 테스트
- [ ] 모바일/데스크톱 크로스 브라우저 테스트
- [ ] Notion API 연동 확인
- [ ] 에러 핸들링 동작 확인

**검증**: 배포된 앱에서 모든 기능 정상 동작 확인

---

## 📋 Phase별 체크리스트 요약

| Phase | 상태 | 진행률 | 주요 산출물 |
|-------|------|--------|------------|
| **Phase 1**: 환경 설정 | ⏳ 대기 중 | 0% | Notion API 연동, 환경 변수 |
| **Phase 2**: 홈 화면 | ⏳ 대기 중 | 0% | 폴더 목록, 최근 글, 폴더 생성 |
| **Phase 3**: 목록 화면 | ⏳ 대기 중 | 0% | 아티클 목록, 검색 기능 |
| **Phase 4**: 상세 화면 | ⏳ 대기 중 | 0% | 아티클 전문, 삭제 기능 |
| **Phase 5**: 추가 화면 | ⏳ 대기 중 | 0% | URL 스크래핑, 아티클 생성 |
| **Phase 6**: 수정 화면 | ⏳ 대기 중 | 0% | 아티클 수정 기능 |
| **Phase 7**: 스타일링 | ⏳ 대기 중 | 0% | 반응형 레이아웃, UI 폴리싱 |
| **Phase 8**: 배포 | ⏳ 대기 중 | 0% | Vercel 배포, 성능 최적화 |

---

## 🎯 MVP 완료 기준

### 필수 기능 (11개)
- ✅ F001: 폴더 목록 조회
- ✅ F002: 폴더별 아티클 목록 조회
- ✅ F003: 아티클 상세 조회
- ✅ F004: 아티클 생성 (URL 자동 불러오기)
- ✅ F005: 아티클 생성 (수동 입력)
- ✅ F006: 아티클 수정
- ✅ F007: 아티클 삭제
- ✅ F008: 검색 기능
- ✅ F010: Notion API 연동
- ✅ F011: 최근 작성 글 표시
- ✅ F012: 반응형 레이아웃
- ✅ F013: 폴더 생성

### 화면 구성 (5개)
- ✅ 홈 화면 (폴더 대시보드)
- ✅ 목록 화면 (아티클 목록)
- ✅ 상세 화면 (아티클 전문)
- ✅ 아티클 추가 화면
- ✅ 아티클 수정 화면

### 배포
- ✅ Vercel 프로덕션 배포
- ✅ 모든 기능 정상 동작

---

## 📝 개발 가이드

### 작업 시작 전 체크리스트
- [ ] CLAUDE.md 프로젝트 지침 확인
- [ ] PRD.md 기능 명세 확인
- [ ] 현재 Phase의 Task 목록 확인

### 작업 완료 후 체크리스트
```bash
npm run check-all   # 린트, 타입 체크, 빌드 검증
npm run dev         # 로컬 동작 확인
```

### 커밋 컨벤션
```
feat: 새로운 기능 추가
fix: 버그 수정
refactor: 코드 리팩토링
style: 스타일 수정
docs: 문서 수정
```

---

**🎉 MVP 개발 완료 후**: 사용자 피드백 수집 → MVP 이후 기능 우선순위 결정 → 다음 버전 계획
