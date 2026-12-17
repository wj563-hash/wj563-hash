<div align="center">

## 박우준 · AI 서비스 기획자 / PM

**사용자의 문제를 이해하고, 데이터 기반의 판단과 AI 활용으로 실질적인 가치를 만드는 서비스 기획자**

[![Portfolio](https://img.shields.io/badge/Portfolio-Notion-000000?style=flat-square&logo=notion&logoColor=white)](https://app.notion.com/p/438be1135d3d8177bbcdc5bb99253e74)
[![KT AIVLE School](https://img.shields.io/badge/KT_AIVLE_School-10기-E4002B?style=flat-square)](#)

</div>

<br>

### 🙋 About me

세 가지 프로젝트를 통해 **문제 정의부터 서비스 기획·구현·검증·배포까지** 기획 역량을 확장했습니다.  
문제를 기능과 정책으로 구체화하고, 품질 기준을 검증하며 개발팀과 함께 실행까지 연결합니다.

| 프로젝트 | 내 역할 | PM 역량 |
| --- | --- | --- |
| 쇼핑라운지 AI 상담원 | 상담 흐름 설계 · 기능 테스트 · 문서화 | 사용자 요구 분석 및 서비스 정책 수립 |
| AI 강사 Agent | Agent 구현·고도화 참여 및 발표 | 품질·시간·비용 서비스 실현 가능성 검증 |
| 작가의 산책 | 6인 팀 PM · 기획 · 명세 · 이슈 추적 | 비즈니스 전략 수립 및 프로젝트 실행 관리 |

| 상담 품질 검증 | 약 90초 · 153원 | BM 설계 · 서비스 기획 |
| :---: | :---: | :---: |
| FAQ·상품·약관 기반 RAG 검색<br>CRAG 관련성 평가 · Self-RAG 근거 검증 | GPT Script · TTS 음성 · FFmpeg 영상 자동 생성<br>LangGraph 파이프라인 · PyMuPDF PDF 분석 | 요구사항 정의·기능 명세·IA·ERD·API 명세 작성<br>Vercel · Cloudflare · Railway · PostgreSQL 배포 |



<br>

### 📂 Projects

#### PROJECT-01 · 쇼핑라운지 AI 상담원 - 고객 상담 품질·예외 대응 고도화
`2차 미니프로젝트` `5인` `Agent 설계·테스트` `2026.10.28–30` &nbsp; [![repo](https://img.shields.io/badge/repo-shoppinglounge--ai--agent-181717?style=flat-square&logo=github)](https://github.com/wj563-hash/shoppinglounge-ai-agent)

- **요구사항**: 입점 브랜드 문의 급증, 반복 FAQ 문의로 응대 지연·상담원 부담, 정책·상품 정보가 섞인 문의에 정확한 안내 필요
- **해결**: FAQ·상품·약관 3종 유형별 검색, 근거 검증 후 재작성(최대 2회), 미해결 질문은 1:1 연결·DB 기록
- **내 역할**: 상담 워크플로우 설계 · Agent 고도화 · 기능 테스트 · 상세설계서 작성
- **결과(팀)**: 참고 자료 1→3종(FAQ 70건·상품 30종·약관 청크 18개), 처리 노드 10개·조건 분기 4개, 질문 유형 4종 시나리오 검증
- `LangChain` `LangGraph` `OpenAI` `ChromaDB` `Tavily` `SQLite` `Gradio`

#### PROJECT-02 · AI 강사 Agent - 교육자료를 맞춤형 강의 영상으로 전환
`3차 미니프로젝트` `6인` `Agent 구현·고도화·발표` `2026.11.09–11` &nbsp; [![repo](https://img.shields.io/badge/repo-ai--instructor--agent-181717?style=flat-square&logo=github)](https://github.com/wj563-hash/ai-instructor-agent)

- **요구사항**: PDF·PPT 사내 자료의 영상화에 녹화·편집·자막까지 수일 소요, 편집 인력·외주 비용, 발표자별 톤 편차
- **해결**: PDF 분석부터 대본·음성·영상·자막·퀴즈까지 자동 생성, 원문 대조 검토로 품질 표준화
- **내 역할**: AI Agent 구현·고도화 참여, 발표
- **결과(팀 실측)**: 3페이지 PDF 강의 영상 생성 약 90초 · 약 153원, 검색 결과 9건 중 관련 결과 8건 유지, 분기 테스트 3건 정상
- `LangGraph` `OpenAI` `Tavily` `PyMuPDF` `FFmpeg` `Gradio` `LangSmith`

#### PROJECT-03 · 작가의 산책 - AI 표지 생성 창작 플랫폼 (v1.0 → v2.0)
`4·5차 미니프로젝트` `6인` `PM·기획` &nbsp; [![repo](https://img.shields.io/badge/repo-author--walk--pm-181717?style=flat-square&logo=github)](https://github.com/wj563-hash/author-walk-pm)

- **요구사항**: 텍스트 중심 도서 관리는 직관성이 떨어지고, 표지 이미지를 직접 찾아 등록하는 작업이 번거로움
- **해결**: 도서 CRUD와 내용 기반 AI 표지 자동 생성 구현, v2.0에서 Spring Boot 백엔드로 전환 후 배포
- **내 역할**: 요구사항·기능 명세·IA·ERD·API 정의·README·발표·통합 이슈 추적·Vercel/Cloudflare/Railway 배포
- **결과**: 독립 화면 5개·흐름 5개 정의, DB 테이블 4개·API 16개 명세(구현 코드와 대조), 웹·서버·DB 직접 배포
- `React` `Spring Boot` `JPA` `PostgreSQL` `Figma` `Vercel` `Cloudflare` `Railway`

> 각 저장소에 코드 · README · 기획.md가 있고, 흐름도와 SPARK 정리는 [노션 포트폴리오](https://app.notion.com/p/438be1135d3d8177bbcdc5bb99253e74)에 있습니다.

<br>

### 🛠 Skills

**기획·문서** &nbsp; 요구사항 정의서 · 기능 명세 · IA(화면 ID·사용자 흐름) · ERD · API 명세 · README

**AI** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)

**서비스 구현** &nbsp;
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**배포** &nbsp;
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

**개발 도구** &nbsp;
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)

**협업** &nbsp;
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)

<br>

> **사용자 이해에서 서비스 실현까지, 기획과 개발을 연결하는 PM으로 성장하겠습니다.**

<sub>수치는 팀 결과와 개인 역할을 구분해 표기했습니다.</sub>
