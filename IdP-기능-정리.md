# IdP 기능 정리   
##  개발 Skill 정리
|key|val|
|---|---|
|개발언어|TypeScript|
|FrameWork|Nest.js|
|Runtime Environment|Node.js|
|Database Access|Prisma|
|Database|MySQL, Redis|
|API|OAuth2(Naver)|
|Security|JasonWebToken(JWT)|



##  필요 기능 정리  
### 로그인 : 
1.  OAuth2 API 기반의 SSO 로그인 진행 
2.  Client에서 연계받은 code 및 status 정보를 기반으로 플랫폼 OAuth 서버에 접근해서 유저 정보 취득 
  2-1.  취득한 유저 정보가 회원 테이블에 존재하면 로그인 처리 (200 반환)
  2-2.  취득한 유저 정보가 회원 테이블에 존재하지 않으면 회원가입 처리 (201 반환)

### 유저 인증 및 인가 :  
#### 유저 인증 :
1.  httpsOnly Cookie에 accessToken 및 refreshToken 적재해서 client에 제공 
  1-1.  refreshToken의 경우, redis에 hash 형태로 적재 

#### 유저 인가 : 
※)  전제 : 유저 인증이 완료된 상태일 것 
1.  Client에서 Server로 접근할 때 마다 accessToken 및 refreshToken 만료 여부 검증 
2.  둘 다 만료 되지 않으면 인증 OK 반환 
3.  accessToken이 만료된 경우 refreshToken 만료여부 체크 
  3-1.  refreshToken이 유효하면 accessToken 갱신 진행 
  3-2.  refreshToken이 유효하되, refreshToken의 유효 시간이 50% 미만이면 refreshToken 갱신 후 accessToken 갱신 
  3-3.  refreshToken도 만료된 경우 client에 인증 NG 반환 