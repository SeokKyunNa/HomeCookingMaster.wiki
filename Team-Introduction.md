# 🐣 `집밥 꼬꼬선생` contributors
|[<img src="https://avatars.githubusercontent.com/u/87285070?v=4" width="100" height="100">](https://github.com/hanstar20)<br>[hanstar20](https://github.com/hanstar20) | [<img src="https://avatars.githubusercontent.com/u/45279118?v=4" width="100" height="100">](https://github.com/rhdfydrlal06)<br>[rhdfydrlal06](https://github.com/rhdfydrlal06) | [<img src="https://avatars.githubusercontent.com/u/35352948?v=4" width="100" height="100">](https://github.com/SeokKyunNa)<br>[SeokKyunNa](https://github.com/SeokKyunNa)| [<img src="https://avatars.githubusercontent.com/u/88446465?v=4" width="100" height="100">](https://github.com/keongmini)<br>[keongmini](https://github.com/keongmini)| [<img src="https://avatars.githubusercontent.com/u/49974956?v=4" width="100" height="100">](https://github.com/jihohub)<br>[jihohub](https://github.com/jihohub)| [<img src="https://avatars.githubusercontent.com/u/46869980?v=4" width="100" height="100">](https://github.com/Choseungheee)<br>[Seunghee](https://github.com/Choseungheee) |
|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|
| Hanbyul | Heejae | Seokkyun | Keongmin | Jiho | Seunghee |

## Hanbyul
- **Role:** Team Leader
- **Position:** BE(Back-End)
- **Stack:** Python, MySql, Flask, restx, NGINX, gunicorn, Sqlalchemy, Selenium, Docker, pandas, jupyter,
<details markdown="1">
<summary>🧑🏻‍💻 Contribution</summary>

### Common
- 협업을 위한 git setup(git issue 작성 규칙 정리, issue template 작성)
- Docker 도입을 위한 Docker 개발환경 세팅

### AI
- AI 서버 구현
- AI 서버 Docker 컨테이너화


### Data Preprocessing
- 학습용 데이터 전처리 프로그램 구현 (이미지 용량 이슈로 인한 이미지 크롭 & 리사이징)
- 레시피 데이터 선정 및 레시피 데이터 정리
- 세부 레시피 정보 크롤링 프로그램 구현

### DB
- DB Schema 설계
- ERD 작성
- 레시피 데이터 DB에 seeding

### Server
- 백엔드 개발환경 세팅 (디렉토리 구조 설계, DB migrate 세팅)
- API 구현
   - 회원가입 API 구현
   - JWT를 이용한 로그인, 로그아웃 API 구현
   - 마이페이지 API 구현
   - 사진 검색 API 구현
- Swagger를 이용한 API 문서화


</details>

## Heejae
- **Role:** Team Member
- **Position:** BE(Back-End)
- **Stack:** Python, MySql, Flask, restx, Sqlalchemy, boto3, S3
<details markdown="1">
<summary>🧑🏻‍💻 Contribution</summary>

### Common
- 페이지 별 API 문서 작성
- 프론트엔드와의 협업 시 발생한 버그 수정
- 와이어프레임 제작
- 웹 페이지 디자인 총괄

### DB
- DB Schema 설계
- DB Model 생성
- Model을 dictionary 형태로 반환하는 함수 구현

### Server
- **Ranking**
  > SqlAlchemy를 활용하여 현재의 랭킹을 1위~12위까지 반환 함수 구현

- **Search**
  > 사용자의 검색어와 일치하는 음식 및 레시피 반환 함수 구현

- **Like**
  > 사용자의 좋아요 클릭 여부에 따라 좋아요 수 변경(관련 함수 구현)

- **Post**
  > 사용자의 댓글 및 사진 저장 및 댓글 리스트 반환 함수 구현
  > 사용자의 댓글 삭제 기능 구현

- **Mypage**
  > 해당 사용자의 전보, 스크랩 레시피, 작성한 댓글 리스트 반환 함수 구현

  > boto3를 활용하여 S3에 사용자의 이전 프로필 사진 삭제 및 현재 프로필 업로드 함수 구현

</details>

## Seokkyun
- **Role:** Team Member
- **Position:** BE(Back-End), AI
- **Stack:** Docker, MySql, Flask, Flask-restx, Tensorflow, Keras, Numpy
<details markdown="1">
<summary>🧑🏻‍💻 Contribution</summary>

### AI
- 딥러닝 환경 설정 (linux)
  - GPU 사용을 위한 라이브러리 호환성 확인 및 설치 (CUDA, cuDNN)
- 학습용 데이터 선정 및 전처리
  - AI hub 데이터 활용
  - Image crop & resize
- 인공지능 모델
  - Image Classification 모델 선정
  - 모델 학습 및 테스트

### Back-end
- DB Schema 설계
- Docker 배포 환경 설정
- 인공지능 모델 서빙
  - Flask 서버에 모델 서빙
  - 이미지 전처리, 추론을 하나의 class 파일로 작성
  - 위의 class 파일을 활용하여 이미지를 추론하고 Back-end에 전달
- 기타
  - 사용자들이 업로드한 이미지를 삭제하는 스케쥴러 적용

</details>

## Keongmin
- **Role:** Team Member
- **Position:** FE(Front-End)
- **Stack:** Type script, Redux toolkit, emotion, mui
<details markdown="1">
<summary>🧑🏻‍💻 Contribution</summary>

### Common
- 와이어프레임 제작
- 프로젝트 디렉토리 구조 설계
- 로그인 및 회원가입 구현
- 검색결과 페이지 구현
- 마이페이지 구현
- 소개페이지 구현

### Client
- __Register / Login page__
  - 회원가입 약관인증 구현
  - 이메일, 비밀번호 유효성 검사
  - 이메일 및 닉네임 중복확인 get 요청
  - 회원가입 post 요청
  - 로그인 post 요청
  - 로그인시 local storage 및 session storage에 token 저장
- __Result page__
  - 텍스트 검색으로 접속시, 랜덤 추천 검색어 구현
  - 검색시, 쿼리스트링으로 검색 결과페이지 이동
  - 검색결과 post 요청
  - 검색어가 하나의 결과를 반환할 때만 레시피 리스트 뜨도록 구현
  - 검색어가 여러 개의 결과를 반환할 경우 음식 리스트 뜨도록 구현
  - 이미지 검색시, 검색할 때 사용한 이미지와 검색결과, 일치율 보여주기
  - 이미지 검색시, 일치하는 결과가 없을 경우 유사 검색어 출력
- __My page__
  - Access token 유효성 검사(get 요청)
  - 개인정보 post 요청 및 출력
  - 스크랩 및 댓글 단 리스트 이미지 리스트로 출력
- __About page__
  - 팀 소개 페이지 구현
  - 팀원 소개 페이지 구현
- __Additional work__
  - 메인페이지 상단 캐로셀 구현
  - 메인페이지 레시피 랭킹 디자인 적용 작업
  - Footer 구현

</details>

## Jiho
- **Role:** Team Member
- **Position:** FE(Front-End)
- **Stack:** TypeScript, React, Redux, Emotion
<details markdown="1">
<summary>🧑🏻‍💻 Contribution</summary>

### Common
- 와이어프레임 제작
- Redux 상태관리 체계 구축
- 디렉토리 구조 및 react-router를 통한 라우팅 구조 구축
- 메인페이지 구현
- 레시피페이지 구현
### Client
- __Main page__
  - 드래그앤드롭으로 이미지를 업로드해서 이미지검색하는 기능 구현
- __Recipe page__
  - 레시피의 제목, 메인사진, 소요시간, 난이도 등을 보여주도록 구현
  - 레시피의 조리과정을 보여주도록 구현
  - 로그인했을 경우, 해당 유저가 레시피에 스크랩(좋아요) 버튼을 눌렀는지 여부룰 시각적으로 확인할 수 있게 구현
  - 로그인한 유저가 스크랩(좋아요)를 누를 경우 그에 반응하여 스크랩(좋아요) 버튼이 실시간으로 바뀌도록 구현
  - 로그인하지 않은 유저가 스크랩(좋아요)를 누를 경우 회원가입 유도
  - 다른 레시피 보기 영역 구현
  - 레시피에 작성된 리뷰를 페이지 이동없이 펼치고 접을 수 있는 간단한 게시판 형식으로 구현
  - 리뷰에 이미지 파일이 첨부돼있을 경우 사진 아이콘으로 이미지 첨부 여부를 알 수 있도록 구현
  - 로그인한 유저가 리뷰를 작성하면 FormData에 user_id, 내용, 이미지파일(선택)을 담아서 post 요청하는 기능 구현
  - 로그인하지 않았을 경우에 리뷰를 작성할 수 없도록 구현하고 회원가입 유도
- __Additional work__
  - 상단 내비게이션바 구현
  - 페이지 이동시 화면 최상단으로 이동하는 기능 구현
  - 아래로 스크롤할 시 내비게이션바를 숨기는 기능 구현
  - 클릭시 최상단으로 이동하는 Top Scroll 버튼 구현

</details>

## Seunghee
- **Role:** Team Member
- **Position:** AI
- **Stack:** 
<details markdown="1">
<summary>🧑🏻‍💻 Contribution</summary>

### Common

</details>

