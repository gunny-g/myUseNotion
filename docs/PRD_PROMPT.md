프로젝트 개요
- 프로젝트명: myUseNotion
- Notion을 CMS로 활용한 개인 관심 분야 목록 및 개요 정리
- CMS선택 이유: Notion API를 활용하여 비개발자도 콘텐트 관리 가능
주요기능
- Notion 데이터베이스에서 글 목록 가져오기
- 관심 분야별로 별도의 폴더 생성
- 제목(기사명이나 내가 정한 제목 등), 본문 내용, URL 입력
- 관심 분야별 목록 및 내용 수정
- 검색 기능
- 반응형 디자인
- url을 입력하면 그 내용을 불러와 저장할 수 있게한다.
기술 스택:
- Frontend: Next.js 15, TypeScript
- CMS: Notion API (@notionhq/client)
- Styling: Tailwind CSS, shadcn/ui
- Icons: Lucide React
- Deployment: Vercel
Notion 데이터베이스 구조:
- title: 제목(title)
- folder: 폴더(select)
- url : 원본 위치(select)
- content: 내용(page content)
- pubDate: 발행일(date)
- dateF: 최조작성일(YYYYMMDD HH:mm:ss)
- dateC: 수정작성일(YYYYMMDD HH:mm:ss)
- 화면구성
  . 폴더화면: 폴더 전체를 보여주는 화면, 폴더 만들기를 단추가 있다
	   최근 작성 글을 보여준다(일자별로 5건)
  . 목록화면: 폴더화면-->세부목록을 보여준다. 기사 추가 단추 있다.
	   제목, 내용에서 문자열 검색 가능하게
  . 상세화면: 폴더화면-->목록화면-->상세화면. 수정, 삭제 단추가 있다.
- 구현 단계:
	. 개발 및 실행에 필요한 패키지 설치 및 환경 설정(Notion API)
	. Notion 데이터베이스 생성 및 API 키 설정
	. 폴더 화면 구현
	. 목록 화면 구현
	. 상세 화면 구현
	. 스타일링 및 최적화
