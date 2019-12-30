Welcome to the mobo-server wiki!

## 회원가입

| 메소드 | 경로                   | 짧은 설명 |
| ------ | ---------------------- | --------- |
| POST |  /user/signUp | 회원가입 |

### 요청 헤더

```json
Content-Type: multipart/form-data
```

### 요청 바디

image는 file 로 바꾼 후 넣어줌
| KEY | VALUE                   | 짧은 설명 |
| ------ | ---------------------- | --------- |
| id |  kyle | 아이디 |
| name | 상윤 | 이름 | 
| password | baboo | 비밀번호 |
| nickname | 서버오빠 | 닉네임 |
| age | 22 | 나이 |
| comment | 영화같이보자 | 한마디 |
| location | 강남구 | 위치 |
| selectGender | 남성 | 원하는성별 |
| selectMinAge | 20 | 원하는최소나이 |
| selectMaxAge | 30 | 원하는최대나이 |
| preferGenre | 공포,호러,스릴러 | 장르 | 
| attractPoint | 누가,봐도,잘생김 | 매력포인트|
| favor | ㅎ,ㅎ,ㅎ | 관심사 |
| school | 국민대학교 | 학교 |
| major | 식품영양학과 | 전공 |
| kakao | sopt | 카카오아이디 |

### 응답 바디

#### 회원가입 성공
```
{
    "status": 200,
    "message": "회원가입 성공"          
}
```

#### 회원가입 실패

파라미터가 없을 때
```json
{
    "status": 400,
    "message": "데이터가 부족합니다",          
}
```

아이디 중복
```json
{
    "status": 400,
    "message": "아이디가 존재합니다"    
}
```

#### 서버 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```