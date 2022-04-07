# API Document
# User API
- 펫유저 회원가입 : POST - https://Udada/petUser/signup
- 펫시터 회원가입 : POST - https://Udada/petSitter/signup
- 로그인 : POST - https://Udada/user/login 
- 로그아웃 : POST - https://Udada/user/logout

- 카카오 로그인 : GET - https://Udada/user/login/kakao
- 네이버 로그인 : GET - https://Udada/user/login/naver
- kakao callback : GET - https://Udada/user/kakao/callback
- naver callback : GET - https://Udada/user/naver/callback

- 펫유저 정보 요청 : GET - https://Udada/petUser => 모든 사용자(user) 조회
- 펫시터 정보 요청 : GET - https://Udada/petSitter => 모든 사용자(user) 조회
- 특정 유저 정보 요청 : GET - https://Udada/users/{id} => 특정 사용자(user) 조회

# POST API
- 구직 게시물 쓰기 : POST - https://Udada/jobserachpost
- 구인 게시물 쓰기 : POST - https://Udada/jobofferpost

- 최근 5개 구직 게시물 조회 : GET - https://Udada/jobserachpost/q=jobsearch_content&display=5
- 최근 5개 구인 게시물 조회 : GET - https://Udada/jobofferpost/q=joboffer_content&display=5

# REVIEW API
- 후기 조회 : GET - https://Udada/review => database 후기 테이블에서 데이터 가져와서 렌더링