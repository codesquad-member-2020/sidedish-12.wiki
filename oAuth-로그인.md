# oAuth 로그인 

## 로그인 경로 
`http://54.180.50.220:8080/githubLogin`

## 쿠키 

github으로 로그인 완료 후 서버에서 메인 화면(`/`)으로 리다이렉트 시킵니다. 
서버에서 set-cookie를 한 후 리다이렉트 하기 때문에 cookie에서 jwt 토큰을 확인할 수 있습니다. 

### 응답 예시 
```
Set-Cookie: token=eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJib2h5ZW9uLW4ifQ.QzRAzPzSa9ZaK_AT_2MaSdYoODkk4YnIgDHl8k6gUN6oVHdeUF1Y8KcawwJOyJptIXN4jBwOSXmxcAMngBUzLw
```

## oAuth 구현 과정
1. `/githubLogin`으로 들어온 요청을 서버에서 `github/login/oauth`로 이동하라는 redirect 응답을 반환한다. 
2. 브라우저는 `github/login/oauth` 경로로 이동한다. 
3. 사용자가 로그인한다. 
4. 로그인한 후 `:8080/login`로 리다이렉트 한다. 
5. 서버에서 응답으로 받은 code를 사용하여 github에 accesstoken을 받아온다. 
6. accesstoken으로 github에 사용자 정보를 요청한다. 
7. 요청한 정보로 jwt 토큰을 생성한다. 
8. 생성한 토큰을 쿠키에 담아 메인 페이지로 리다이렉트한다. 
9. 프론트에서는 메인 페이지에서 쿠키를 확인하여 로그인 여부를 확인한다. 
10. 로그인이 필요한 서비스를 요청 시 서버에서는 header에 쿠키를 확인하여 로그인한 사용자인지 아닌지 확인한다. 
