# 1. 토큰발급 및 갱신
## 1a. 토큰발급 `/token` (ID/PW 인증)
RFC 6749: OAuth 2.0 "Resource Owner Password Credentials" Authorization Grant 유형을 사용한다.

### 요청
```
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded
 
grant_type=password&username=username@example.com&password=hunter2
```
- Method: POST
- Header Field
    - Authorization: 타입은 Basic, 클라이언트ID와 Secret을 :으로 이어 붙인 후 Base-64 인코딩
    - Content-Type: application/x-www-form-urlencoded
- Body
    - grant_type: Literal string "password", 
    - username
    - password

### 응답
RFC 6749: OAuth 2.0 "4.4.3. Access Token Response" 규격 사용

#### 성공응답
```
     HTTP/1.1 200 OK
     Content-Type: application/json;charset=UTF-8
     Cache-Control: no-store
     Pragma: no-cache
 
     {
       "access_token”:”foo”,
       “refresh_token”:”bar”,
       "token_type”:”Bearer”,
       "expires_in":3600
     }
```
- CODE: 200 OK
- Header Field
    - Content-Type: application/json
    - Cache-Control: no-store
    - Pragma: no-cache
- Body
    - access_token
    - refresh_token
    - token_type: "Bearer"
    - expired_in
    - scope

#### 실패응답
```
     HTTP/1.1 400 Bad Request
     Content-Type: application/json; charset=UTF-8
     Cache-Control: no-store
     Pragma: no-cache
 
     {
       "error":"invalid_request"
     }
```
- CODE: 400 Bad Request
- Header Field
    - Content-Type: application/json
    - Cache-Control: no-store
    - Pragma: no-cache
- Body
    - error: 클라이언트가 에러를 인식할 수 있는 문자열
        - "invalid_request" : 필수 파라메터 누락이나 파라메터의 반복, 다수의 credentials 포함 등의 올바르지 않은 요청
        - "invalid_client": 클라이언트 인증 실패 (알수 없는 클라이언트, 클라이언트 인증 정보가 포함되지 않았거나 지원하지 않는 인증 방식), 401 Unauthorized 로 응답할 수도 있는데 이럴 경우 WWW-Authenticate 헤더를 통해 클라이언트가 사용할 수 있는 인증 방식과 함께 돌려줘야 한다. 
        - "invalid_grant" : 요청한 grant 방식이나 refresh_token 이 올바르지 않거나, 만료되었거나, 무효화 된 경우나 인증요청에 대한 redirection uri  가 맞지 않을 경우
        - "unauthorized_client" : 클라이언트에 지원되지 않는 인증 방식 사용
        - "unsupported_grant_type": 인증서버에서 지원하지 않는 grant_type 사용
        - "invalid_scope":  요청한 스코프가 올바르지 않거나, 유해하거나, 알수없거나 자원 소유자가 지원하는 스코프를 초과한 경우
    - error_description 을 통해 추가 정보가 포함될 수 있음

## 1b. 토큰갱신 `/token`
RFC 6749: OAuth 2.0 "6. Refreshing an Access Token" 규격 사용

# 2. 토큰검증 (내부 API)
RFC 7662 "OAuth 2.0 Token Introspection" 규격 사용

### 요청
```
POST /introspect HTTP/1.1
Host: server.example.com
Accept: application/json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer 23410913-abewfq.123483
 
token=2YotnFZFEjr1zCsicMWpAA&token_type_hint=access_token
```
- Method: POST
- Header Field
    - Authorization: 타입은 Basic, 클라이언트ID와 Secret을 :으로 이어 붙인 후 Base-64 인코딩
    - Content-Type: application/x-www-form-urlencoded
- Body
    - token: 토큰 발급 API 에서 반환한 토큰 값 (access_token 또는 refresh_token 필드) 
    - token_type: (선택) 토큰 유형

### 응답
RFC 7662 "OAuth 2.0 Token Introspection "2. Introspection Endpoint > 2.2 Introspection Response 및 2.3 Error Response" 규격 사용

```
# 성공응답
 
     HTTP/1.1 200 OK
     Content-Type: application/json
 
     {
      "active": true,
      "sub": "207109",
      "exp": 1515732595,
      "urn:woowahanfresh:oidc:claims:idp_type": "baeminfresh.com" // "accounts.kakao.com" or "auth.baemin.com"
     }
# 실패응답 (유효한 인증요청)
 
     HTTP/1.1 200 OK
     Content-Type: application/json
     {
      "active": false
     }
 
 
# 비인가응답 (유효하지 않은 인증요청)
     
     HTTP/1.1 401
     WWW-Authenticate
     Content-Type: application/json
     {
        "error": "invalid_request"
     }
```
- CODE: 토큰 유효여부와 무관하게 요청이 정상적이면 200 응답, 비정상적인 요청일 경우 401 응답
- Body
    - active: Boolean. 토큰 유효성 여부

# 3. 토큰 무효화 `/revoke`
https://tools.ietf.org/html/rfc7009 규격 사용

### 요청
```
POST /revoke HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
 
token=45ghiukldjahdnhzdauz&token_type_hint=refresh_token
```

- Method: POST
- Header Field
    - Authorization: 타입은 Basic, 클라이언트ID와 Secret을 :으로 이어 붙인 후 Base-64 인코딩
    - Content-Type: application/x-www-form-urlencoded
- Body
    - token: 토큰 발급 API 에서 반환한 토큰 값 (access_token 또는 refresh_token 필드) 

### 응답

```
HTTP/1.1 200
```
토큰이 유효한지 여부와는 상관없이 200 을 내려준다. 보안상의 헛점을 노출하지 않기 위함. ex) 403 Forbidden 등의 에러를 내려주면 해당 토큰이 다른 클라이언트의 소유임을 은연중에 나타내는 것이 될 수 있다.
