# API Document
# User API
- 회원가입 : POST - https://Udada/users/signup
- 로그인 : POST - https://Udada/users/login
- 로그아웃 : POST - https://Udada/users/logout

- 카카오 로그인 : GET - https://Udada/user/login/kakao
- 구글 로그인 : GET - https://Udada/user/login/google
- kakao callback : GET - https://Udada/user/google/callback
- google callback : GET - https://Udada/user/google/callback

- 유저 정보 요청 : GET - https://Udada/user

# POST API
- 구직 게시물 쓰기 : POST - https://Udada/jobserachpost
- 구인 게시물 쓰기 : POST - https://Udada/jobofferpost

- 최근 5개 구직 게시물 조회 : GET - https://Udada/jobserachpost/query=jobsearch_content&display=5
- 최근 5개 구인 게시물 조회 : GET - https://Udada/jobofferpost/query=joboffer_content&display=5

# REVIEW API
- 후기 조회 : GET - https://Udada/review => database 후기 테이블에서 데이터 가져와서 렌더링