# 2주차

## 구현한 것

- User
    - 회원가입
    - 로그인
    - oauth
- article
    - 게시글 생성 (동영상, 이미지 업로드)
    - 게시글 조회

## 1주차 기능상 부족한 점(수요일에 PR/목요일에 진짜 PR)

- User
    - ~~회원 탈퇴 (고래)~~
    - ~~프론트 페이지 로그아웃 기능 연결 (myFeed.html) (고래)~~
    - ~~header에 로그아웃 연결 (고래)~~
    - ~~oauth 테스트 추가 (고래)~~
    - ~~oauth 비밀번호, 닉네임 null issue (고래)~~
    - 마이페이지 유저 프로필 사진 기능 (올레)
- Article
    - 연관관계 매핑 (버디, 션)
        - ~~수정, 삭제 (버디, 션)~~
        - ~~조회 (이미지랑 비디오만 보여줌) (버디, 션)~~
            - ~~무한스크롤 (버디, 션, 올레)~~
        - CRUD 테스트 (버디, 션)
        - myFeed controller 생성 (버디, 션)
    - ~~ArticleApiControllerTest, FileServiceTest(슬로스)~~
    - ~~파일 저장 폴더 일자별 생성 (슬로스, 올레)~~
    - ~~java system.getProperty 적용(file save path) (올레)~~
    - ~~게시글 공유 (슬로스)~~

- front page
    - article-edit.html 이쁘고 아름답게 보완 (올레)

- ~~문서 (컨벤션, 테스트 관련 등등)~~
    - ~~code convention(고래)~~
    - ~~branch, commit convention (션)~~

## 2주차에 구현할 기능(목요일에 다시 논의)

- 댓글
- 팔로우
    - 메인 페이지가 팔로우 기준 조회
- 해시태그 (올레)
    - 파싱
    - 검색
        - 검색 페이지
        - 무한스크롤  (버디, 션, 올레)

- Jenkins (거의 완성)

### merge

각자 branch를 파서 개발을 한다

각자 branch를 delveop에 pr request를 보낸다 (수요일 6시까지)

피드백 주고 피드백 반영 후 develop에 머지를 한다.(목요일 오전)

목요일 점심 먹고 리뷰어한테 pr 보내기

금요일에 pr 보내기

## [advanced]

- DM
- 게시글 작성시 위치 정보 (GPS)
    - 지도에서 관련 게시글 리스트 보여주기
- 알람