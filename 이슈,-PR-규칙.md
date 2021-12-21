- 이슈관리
    - 제목에 어떤 이슈인지
    - 내용에 이슈 상세
    - ex) [Feature] 메인페이지 카테고리 기능 구현
- 브랜치
    - 이슈 번호로 파기
    - ex) #12
    
    ```jsx
    git fetch origin && git switch -c 브랜치명 origin/develop
    ```
    
- PR
    - 제목에 이슈번호 + 어떤 내용 구현했는지
    - 내용에 내용 구현 상세 + 캡쳐사진
    - 예시) #12 로그인 페이지 구현
- merge
    - 로테이션 정해서 담당자한테 리뷰 및 머지 요청
- 커밋
    - [협업-협업을-위한-기본적인-git-커밋컨벤션-설정하기](https://overcome-the-limits.tistory.com/entry/%ED%98%91%EC%97%85-%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-git-%EC%BB%A4%EB%B0%8B%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)
    - 한글로
    - 형식 예시) Feat : 로그인 기능 구현
    - 커밋 태그 이름
    
## PR template

```jsx
|이미지 링크|이미지 링크|
|--|--|

## 구현 설명

## PR 포인트 (필수 아님)
```
