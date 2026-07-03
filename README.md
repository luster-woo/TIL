# 📚 SSAFY 1학기 TIL (Today I Learned)

> 비전공자로 시작한 삼성 청년 SW·AI 아카데미(SSAFY) 1학기 학습 기록입니다.
> Python 기초부터 알고리즘, 웹 백엔드(Django/DRF), 프론트엔드(Vue.js), 생성형 AI/LLM 이론까지
> 매일 학습한 내용을 정리하고, 실습 과정에서 마주친 문제와 해결 과정을 기록했습니다.

![Total](https://img.shields.io/badge/Total%20Records-95-blue?style=flat-square)
![Period](https://img.shields.io/badge/Period-2026.01~2026.06-lightgrey?style=flat-square)
![Track](https://img.shields.io/badge/Track-비전공-orange?style=flat-square)

<br>

## 🛠 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![DjangoREST](https://img.shields.io/badge/Django%20REST%20Framework-ff1709?style=flat-square&logo=django&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)

<br>

## 🧭 About

- **과정**: 삼성 청년 SW·AI 아카데미(SSAFY) 15기 · 비전공 트랙
- **기간**: 2026.01 ~ 2026.06 (1학기)
- **기록 방식**: Notion에 매일 수업 내용을 정리한 뒤, 이 저장소로 옮겨 Git으로 버전 관리
- **작성 원칙**
  - 하루도 빠짐없이 그날 배운 핵심 개념과 실습 코드를 정리
  - 강의 자료의 스크린샷/다이어그램은 가능한 한 실제 코드 블록·표·텍스트로 재구성하여 가독성과 재사용성을 높임
  - 같은 날 여러 주제를 학습한 경우 `##` 소제목으로 구분하여 하나의 파일에 통합 정리

<br>

## 🗂 Curriculum Roadmap

| 기간 | 구분 | 주요 내용 |
| --- | --- | --- |
| 01.12 ~ 01.16 | OT & 특강 | SSAFY 입과, 커리큘럼 소개, 삼성 임직원 멘토 특강, AI 아이디어톤 |
| 01.19 ~ 01.30 | Python 기초 | 변수/자료형, 연산자, 함수, 모듈, 제어문, 클래스와 상속, 예외 처리, Git |
| 02.02 ~ 02.20 | 알고리즘 기초 | 배열, 완전 탐색, 탐욕 알고리즘, 검색·정렬, 문자열, 스택, 큐, 트리 |
| 02.24 ~ 02.27 | 웹 & AI 도구 | HTML/CSS, Bootstrap, 프롬프트 엔지니어링, AI Agent·오케스트레이션 |
| 03.03 ~ 03.12 | 알고리즘 심화 | 컴퓨팅 사고력, 복잡도 분석, 완전탐색/그리디, 분할정복, 백트래킹, 트리·힙 |
| 03.16 ~ 03.20 | 머신러닝 기초 | 회귀 분석, EDA, Scikit-learn, CNN 기반 이미지 모델, Fine-tuning |
| 03.23 ~ 03.31 | 딥러닝 & LLM | 워드 임베딩, RNN/LSTM, Transformer, 사전학습 언어모델, 데이터 생성, AI Agent, LangGraph, PEFT/LoRA |
| 04.01 ~ 04.09 | AI 모델 경량화 & 알고리즘 | 양자화, Pruning, 그래프 이론(탐색/최소비용), 디자인 패턴 |
| 04.14 ~ 04.30 | Django 웹 백엔드 | Model/ORM, Form, Git Branch 전략, 정적 파일, 인증(Authentication), SQL, 모델 관계(N:1), 데이터 크롤링 |
| 05.04 ~ 05.15 | Django 심화 | 모델 관계(M:N), 실전 프로젝트(PJT), DRF 기초, DB 모델링·정규화 |
| 05.13 ~ 05.22 | JavaScript & FastAPI | DOM, 이벤트, 비동기(AJAX), Django 연동, FastAPI |
| 05.26 ~ 06.05 | Vue.js 기초 | SPA/CSR, Template Syntax, Computed/Watch, 컴포넌트, 데이터 시각화 |
| 06.01 ~ 06.12 | Vue + DRF 연동 | Props/Emit, Router, Pinia(상태관리), Vue-DRF 인증 연동, JWT |

<br>

## 📁 Folder Structure

```
TIL/
├── 2026-01/   Python 기초 문법
├── 2026-02/   알고리즘 & 웹 기초
├── 2026-03/   알고리즘 심화 & 딥러닝/LLM 이론
├── 2026-04/   Django 웹 백엔드
├── 2026-05/   Django 심화 & DRF & Vue.js 입문
└── 2026-06/   Vue.js + DRF 연동, 인증
```

각 폴더에는 날짜별 `YYYY-MM-DD.md` 파일이 있으며, 하루에 두 개 이상의 주제를 학습한 경우 하나의 파일 안에 `## 주제명`으로 구분되어 있습니다.

<br>

## 📖 목차 (Table of Contents)

<details>
<summary><b>2026년 1월 (15일) — Python 기초</b></summary>

| 날짜 | 주요 학습 내용 |
| --- | --- |
| [01-12](./2026-01/2026-01-12.md) | SSAFY 입과 OT, 삼성 임직원 멘토 특강 |
| [01-13](./2026-01/2026-01-13.md) | AI 아이디어톤 |
| [01-14](./2026-01/2026-01-14.md) | AI·스마트팩토리 로봇 퀘스트 |
| [01-15](./2026-01/2026-01-15.md) | 삼성 임직원 멘토 특강 Ⅱ, CLUE SSAFY |
| [01-16](./2026-01/2026-01-16.md) | SSAFY 커리큘럼 개요, Vibe Coding 실습 |
| [01-19](./2026-01/2026-01-19.md) | 프로그래밍 기초, 표현식과 값, 변수와 메모리, CLI, Git |
| [01-20](./2026-01/2026-01-20.md) | list/tuple/dict/set, 연산자, 원격 저장소 |
| [01-21](./2026-01/2026-01-21.md) | 함수 호출, 매개변수와 인자, 재귀 함수 |
| [01-22](./2026-01/2026-01-22.md) | 모듈과 패키지, 제어문·반복문 |
| [01-23](./2026-01/2026-01-23.md) | API, JSON, OpenWeatherMap API 실습 |
| [01-26](./2026-01/2026-01-26.md) | 시퀀스 메서드, 문자열 조작, 메서드 체이닝 |
| [01-27](./2026-01/2026-01-27.md) | 딕셔너리, 세트, 해시 테이블 |
| [01-28](./2026-01/2026-01-28.md) | 객체와 클래스, 인스턴스, 클래스/인스턴스 변수 |
| [01-29](./2026-01/2026-01-29.md) | 상속, 메서드 오버라이딩, 예외 처리 |
| [01-30](./2026-01/2026-01-30.md) | 데이터 사이언스 기초 |

</details>

<details>
<summary><b>2026년 2월 (16일) — 알고리즘 & 웹 기초</b></summary>

| 날짜 | 주요 학습 내용 |
| --- | --- |
| [02-02](./2026-02/2026-02-02.md) | 알고리즘, 배열, 정렬 |
| [02-03](./2026-02/2026-02-03.md) | 완전 탐색, 탐욕 알고리즘 |
| [02-04](./2026-02/2026-02-04.md) | 2차원 배열, 델타, 부분 집합 |
| [02-05](./2026-02/2026-02-05.md) | 순차/이진 검색, 선택 정렬 |
| [02-06](./2026-02/2026-02-06.md) | 문자열, 패턴 매칭, KMP·보이어-무어 알고리즘 |
| [02-09](./2026-02/2026-02-09.md) | 스택 1-1 |
| [02-10](./2026-02/2026-02-10.md) | 스택 1-2 |
| [02-11](./2026-02/2026-02-11.md) | 스택 2-1 |
| [02-12](./2026-02/2026-02-12.md) | 스택 2-2 |
| [02-13](./2026-02/2026-02-13.md) | 큐(Queue) |
| [02-19](./2026-02/2026-02-19.md) | 트리 1-1 |
| [02-20](./2026-02/2026-02-20.md) | 트리 1-2 |
| [02-24](./2026-02/2026-02-24.md) | HTML & CSS, 웹 구조화 |
| [02-25](./2026-02/2026-02-25.md) | AI 코딩 어시스턴트, 프롬프트 엔지니어링, AI Agent 개요 |
| [02-26](./2026-02/2026-02-26.md) | Bootstrap |
| [02-27](./2026-02/2026-02-27.md) | AI 오케스트레이션 |

</details>

<details>
<summary><b>2026년 3월 (19일) — 알고리즘 심화 & 딥러닝/LLM</b></summary>

| 날짜 | 주요 학습 내용 |
| --- | --- |
| [03-03](./2026-03/2026-03-03.md) | 컴퓨팅 사고력, 논리와 증명, 집합과 조합론 |
| [03-04](./2026-03/2026-03-04.md) | SW 문제해결, 복잡도 분석, 진법과 연산 |
| [03-05](./2026-03/2026-03-05.md) | 비트 연산, 실수 표현(IEEE 754) |
| [03-06](./2026-03/2026-03-06.md) | 반응형 웹 페이지 구성 |
| [03-09](./2026-03/2026-03-09.md) | 완전 탐색, 순열, 브루트포스 |
| [03-10](./2026-03/2026-03-10.md) | 조합, 탐욕 알고리즘, Knapsack 문제 |
| [03-11](./2026-03/2026-03-11.md) | 분할 정복, 병합/퀵 정렬, 이진 검색 |
| [03-12](./2026-03/2026-03-12.md) | 백트래킹, 트리, 이진 트리, 힙 |
| [03-16](./2026-03/2026-03-16.md) | AI 실습, Python 기본/컬렉션 자료형 |
| [03-17](./2026-03/2026-03-17.md) | 머신러닝 기초, 선형회귀·로지스틱회귀 |
| [03-18](./2026-03/2026-03-18.md) | EDA, Scikit-learn |
| [03-19](./2026-03/2026-03-19.md) | 딥러닝, CNN 기반 이미지 모델 |
| [03-20](./2026-03/2026-03-20.md) | CNN 동작 원리, Fine-tuning |
| [03-23](./2026-03/2026-03-23.md) | 워드 임베딩, RNN/LSTM, Transformer, 파운데이션 모델·멀티모달 |
| [03-24](./2026-03/2026-03-24.md) | 거대 언어 모델의 학습·추론·평가, 토큰화·임베딩 |
| [03-25](./2026-03/2026-03-25.md) | AI 데이터 생성법, Post-training(Instruction-tuning, RLHF) |
| [03-27](./2026-03/2026-03-27.md) | AI Agent, LangGraph 개요 |
| [03-30](./2026-03/2026-03-30.md) | AI 모델 활용(양자화), LangGraph 기본 |
| [03-31](./2026-03/2026-03-31.md) | Fine-tuning/PEFT(LoRA, QLoRA), LangGraph 응용 |

</details>

<details>
<summary><b>2026년 4월 (18일) — Django 웹 백엔드</b></summary>

| 날짜 | 주요 학습 내용 |
| --- | --- |
| [04-01](./2026-04/2026-04-01.md) | 리소스 효율적 AI 모델(양자화), 양자화 모델 성능 측정 |
| [04-06](./2026-04/2026-04-06.md) | 그래프의 기본과 탐색 |
| [04-07](./2026-04/2026-04-07.md) | 그래프의 최소 비용 문제 |
| [04-08](./2026-04/2026-04-08.md) | 알고리즘 문제풀이 |
| [04-09](./2026-04/2026-04-09.md) | Intro & Design Pattern |
| [04-14](./2026-04/2026-04-14.md) | Django Model, ORM 기초 |
| [04-15](./2026-04/2026-04-15.md) | ORM with View, HTTP |
| [04-16](./2026-04/2026-04-16.md) | Django Form |
| [04-17](./2026-04/2026-04-17.md) | Git Branch, Merge, Git Workflow |
| [04-20](./2026-04/2026-04-20.md) | Static Files |
| [04-21](./2026-04/2026-04-21.md) | Authentication-1 |
| [04-22](./2026-04/2026-04-22.md) | Authentication-2 |
| [04-23](./2026-04/2026-04-23.md) | Authentication-3 |
| [04-24](./2026-04/2026-04-24.md) | 프로젝트(PJT-05), AbstractUser 커스터마이징 |
| [04-27](./2026-04/2026-04-27.md) | SQL-01 |
| [04-28](./2026-04/2026-04-28.md) | SQL-02 |
| [04-29](./2026-04/2026-04-29.md) | Many to One Relationships |
| [04-30](./2026-04/2026-04-30.md) | 데이터 크롤링 프로젝트(Selenium) |

</details>

<details>
<summary><b>2026년 5월 (18일) — Django 심화, DRF, JS, Vue 입문</b></summary>

| 날짜 | 주요 학습 내용 |
| --- | --- |
| [05-04](./2026-05/2026-05-04.md) | Many To One Relationships 02 |
| [05-06](./2026-05/2026-05-06.md) | Many To Many Relationships 01 |
| [05-07](./2026-05/2026-05-07.md) | Many To Many Relationships 02, N+1 문제 |
| [05-08](./2026-05/2026-05-08.md) | 프로젝트(PJT-07) 기획과 설계 |
| [05-11](./2026-05/2026-05-11.md) | REST API, DRF 기초(DRF-1) |
| [05-12](./2026-05/2026-05-12.md) | DRF with N:1 Relation(DRF-2) |
| [05-13](./2026-05/2026-05-13.md) | JavaScript DOM |
| [05-14](./2026-05/2026-05-14.md) | JS 데이터 타입, 반복문 |
| [05-15](./2026-05/2026-05-15.md) | DB 모델링, 정규화(1NF~BCNF) |
| [05-18](./2026-05/2026-05-18.md) | JS Object, Method |
| [05-19](./2026-05/2026-05-19.md) | 이벤트, 이벤트 버블링/캡처링 |
| [05-20](./2026-05/2026-05-20.md) | 비동기(AJAX), Callback, Promise |
| [05-21](./2026-05/2026-05-21.md) | Ajax with Django |
| [05-22](./2026-05/2026-05-22.md) | FastAPI(PJT-09) |
| [05-26](./2026-05/2026-05-26.md) | Vue.js 소개, SPA/CSR |
| [05-27](./2026-05/2026-05-27.md) | Vue Template Syntax, Directive, v-bind |
| [05-28](./2026-05/2026-05-28.md) | Computed, Conditional/List Rendering, Watch |
| [05-29](./2026-05/2026-05-29.md) | 문서 유사도(PJT-10), Word2Vec, Doc2Vec |

</details>

<details>
<summary><b>2026년 6월 (9일) — Vue.js + DRF 연동</b></summary>

| 날짜 | 주요 학습 내용 |
| --- | --- |
| [06-01](./2026-06/2026-06-01.md) | Single File Components(SFC) |
| [06-02](./2026-06/2026-06-02.md) | Component State Flow, Props |
| [06-04](./2026-06/2026-06-04.md) | Vue Router, Navigation Guard |
| [06-05](./2026-06/2026-06-05.md) | 데이터 시각화(PJT-10) |
| [06-08](./2026-06/2026-06-08.md) | State Management(Pinia), Local Storage |
| [06-09](./2026-06/2026-06-09.md) | Vue with DRF-01, CORS Policy |
| [06-10](./2026-06/2026-06-10.md) | Vue with DRF-02, Token 인증 |
| [06-11](./2026-06/2026-06-11.md) | Vue with DRF-03, 회원가입·로그인 |
| [06-12](./2026-06/2026-06-12.md) | JWT(JSON Web Token) |

</details>

<br>

## 🌱 배운 점

- **비전공자로서의 기초 다지기**: Python 문법조차 낯설었던 1월을 지나, 알고리즘 문제 풀이와 웹 개발(Django, DRF, Vue.js)까지 스스로 실습하며 코드로 구현할 수 있는 범위를 넓혀갔습니다.
- **꾸준한 기록의 힘**: 매일 배운 내용을 그날 정리하는 습관을 들이면서, 이후 프로젝트에서 막히는 부분을 다시 찾아볼 때 TIL이 실질적인 레퍼런스 역할을 했습니다.
- **AI 도구 활용**: 알고리즘·웹 개발 커리큘럼과 별도로 생성형 AI/LLM 이론(Transformer, Fine-tuning, LangGraph 등)을 함께 학습하며, AI 시대의 개발자로서 필요한 이해도를 넓혔습니다.

<br>
