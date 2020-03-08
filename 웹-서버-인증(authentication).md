## 웹 서버 인증(authentication)

### 1. 계정정보를 요청 헤더에 넣는 방식

가장 보안이 낮은 방식으로 계정 정보를 요청에 담아 보내는 방식

(장점)
1. 인증을 테스트 할 때 빠르게 시도해볼 수 있다.

(단점)
1. 보안에 매우 취약하다.
2. 서버에서는 신호가 올때마다 Id,Pw를 통해 유저가 맞는지 인증해야 한다. 이는 비효율적이다.



### 2. Session / Cookie 방식

![Session_Cookie](https://github.com/lcb707/doc/blob/master/authentication/Session_Cookie.png)  
 
1. 사용자가 로그인을 한다.
2. 서버에서는 계정정보를 읽어 사용자를 확인한 후, 사용자의 고유한 ID값을 부여하여 세션 저장소에 저장한 후, 이와 연결되는
세션ID를 발행합니다.  
3. 사용자는 서버에서 해당 세션ID를 받아 쿠키에 저장을 한 후, 인증이 필요한 요청마다 쿠키를 헤더에 실어 보냅니다.  
4. 서버에서는 쿠키를 받아 세션 저장소에서 대조를 한 후 대응되는 정보를 가져옵니다.  
5. 인증이 완료되고 서버는 사용자에 맞는 데이터를 보내줍니다.  

(장점)
1. 세션/쿠키 방식은 기본적으로 쿠키를 매개로 인증을 거친다. 따라서 쿠키가 담긴 HTTP 요청이 도중에 노출되더라도 쿠키 자체(세션ID)는 유의미한 값을 갖고있지 않기 때문에 안전하다. 
2. 사용자는 고유의 ID값을 발급받게 된다. 따라서 서버에서는 어떤 회원인지를 바로 확인할 수 있어 서버의 자원에 접근하기 용이하다.

(단점)
1. HTTP 요청을 가로챘다면 그 안에 들어있는 쿠키를 이용해 HTTP 요청을 보내면 사용자를 오인해 정보를 잘못 뿌려주게 된다(세션 하이재킹)  
 > 해결책
 > * HTTPS를 사용해 안의 정보 암호화. 
 > * 세션의 유효시간을 둠  

### 3. JWT(Json Web Token)  

JSON Web Token(JWT)은 인증에 필요한 정보들을 암호화시킨 토큰을 뜻한다.

![JWT](https://github.com/lcb707/doc/blob/master/authentication/jwt.png)  
![JWT](https://github.com/lcb707/doc/blob/master/authentication/jwt3.png)  

- Header : 정보를 암호화할 방식(alg), 타입(type) 등이 들어간다.
- Payload : 서버에서 보낼 데이터. 일반적으로 유저의 고유 ID값, 유효기간이 들어간다.
- Verify Signature :  Base64 방식으로 인코딩한 Header,payload 그리고 SECRET KEY를 더한 후 서명한다.

![JWT](https://github.com/lcb707/doc/blob/master/authentication/jwt2.png)
1. 사용자가 로그인을 한다.
2. 서버에서는 계정정보를 읽어 사용자를 확인 후, 사용자의 고유한 ID값을 부여한 후, 기타 정보와 함께 Payload에 넣습니다.
3. JWT 토큰의 유효기간을 설정합니다.
4. 암호화할 SECRET KEY를 이용해 ACCESS TOKEN을 발급합니다.
5. 사용자는 Access Token을 받아 저장한 후, 인증이 필요한 요청마다 토큰을 헤더에 실어 보냅니다.
6. 서버에서는 해당 토큰의 Verify Signature를 SECRET KEY로 복호화한 후, 조작 여부, 유효기간을 확인합니다.
7. 검증이 완료된다면, Payload를 디코딩하여 사용자의 ID에 맞는 데이터를 가져옵니다.  

(장점)

1. JWT는 발급한 후 검증만 하면 되기 때문에 추가 저장소가 필요 없기 때문에 간단하다.. 
2. 확장성이 뛰어나 토큰 기반으로 하는 다른 인증 시스템에 접근이 가능하다.

(단점)
1. JWT는 한 번 발급되면 유효기간이 완료될 때 까지는 계속 사용이 가능하다. 따라서 악의적인 사용자가 유효기간이 지나기 전까지 계속해서 접근 가능하다. 
> 해결책  
> - 기존의 Access Token의 유효기간을 짧게 하고 Refresh Token이라는 새로운 토큰을 발급합니다. 

2. Payload는 따로 암호화되지 않기 때문에 디코딩하면 누구나 정보를 확인할 수 있어 Payload 정보가 제한적이다. 
3. 세션/쿠키 방식에 비해 JWT의 길이가 길다. 따라서 인증이 필요한 요청이 많아질 수록 서버의 자원낭비가 발생하게 된다.


### 4. Refresh Token?
Access Token(JWT)를 통한 인증 방식의 문제는 유효기간이 완료될 때 까지는 계속 사용히여 만일 제 3자에게 탈취당할 경우 보안에 취약하다. 이를 해결하기 위해 처음에 로그인을 완료했을 때 Access Token과 동시에 발급되는 Refresh Token은 긴 유효기간을 가지면서, Access Token이 만료됐을 때 새로 발급해주는 역활을 한다.
![refresh_token](https://github.com/lcb707/doc/blob/master/authentication/refresh_token.png)

1. 사용자가 ID , PW를 통해 로그인합니다.
2. 서버에서는 회원 DB에서 값을 비교합니다(보통 PW는 일반적으로 암호화해서 들어갑니다)
3~4. 로그인이 완료되면 Access Token, Refresh Token을 발급합니다. 이때 일반적으로 회원DB에 Refresh Token을 저장해둡니다.
5. 사용자는 Refresh Token은 안전한 저장소에 저장 후, Access Token을 헤더에 실어 요청을 보냅니다.
6~7. Access Token을 검증하여 이에 맞는 데이터를 보냅니다.
8. 시간이 지나 Access Token이 만료됐다고 보겠습니다.
9. 사용자는 이전과 동일하게 Access Token을 헤더에 실어 요청을 보냅니다.
10~11. 서버는 Access Token이 만료됨을 확인하고 권한없음을 신호로 보냅니다.
12. 사용자는 Refresh Token과 Access Token을 함께 서버로 보냅니다.
13. 서버는 받은 Access Token이 조작되지 않았는지 확인한후, Refresh Token과 사용자의 DB에 저장되어 있던 Refresh Token을 비교합니다. Token이 동일하고 유효기간도 지나지 않았다면 새로운 Access Token을 발급해줍니다.
14. 서버는 새로운 Access Token을 헤더에 실어 다시 API 요청을 진행합니다. 

(장점)
1. 기존의 Access Token만 있을 때보다 안전하다.  

(단점)
1. 검증 프로세스가 길기 때문에 자연스레 구현하기 힘들어졌다.
2. Access Token이 만료될 때마다 새롭게 발급하는 과정에서 생기는 HTTP 요청 횟수가 많아 서버의 자원 낭비로 귀결된다. 

#### 5. Oauth
Oauth 는 외부서비스의 인증 및 권한부여를 관리하는 범용적인 프로토콜

#### OAuth 2.0

OAuth 2.0의 인증 방식 	

- Authorization Code Grant Type : 권한 부여 코드 승인 타입
클라이언트가 다른 사용자 대신 특정 리소스에 접근을 요청할 때 사용됩니다. 리스소 접근을 위한 사용자 명과 비밀번호, 권한 서버에 요청해서 받은 권한 코드를 함께 활용하여 리소스에 대한 엑세스 토큰을 받는 방식입니다.
- Implicit Grant Type : 암시적 승인
권한 부여 코드 승인 타입과 다르게 권한 코드 교환 단계 없이 엑세스 토큰을 즉시 반환받아 이를 인증에 이용하는 방식입니다.
- Resource Owner Password Credentials Grant Type : 리소스 소유자 암호 자격 증명 타입
클라이언트가 암호를 사용하여 엑세스 토큰에 대한 사용자의 자격 증명을 교환하는 때입니다.
- Client Credentials Grant Type : 클라이언트 자격 증명 타입
클라이언트가 컨텍스트 외부에서 액세스 토큰을 얻어 특정 리소스에 접근을 요청할 때 사용하는 방식입니다.

### Authorization Code Grant Type 방식

![outh](https://github.com/lcb707/doc/blob/master/authentication/outh.png  ) 
Resource Owner : User, 즉 일반 사용자  
Client : 어플리케이션 서버  
Authorization Server : 권한을 관리하는 서버입니다. Access Token, Refresh Token을 발급, 재발급 해주는 역할  
Resource Server : OAuth2.0을 관리하는 서버(Google, Facebook, Naver 등) 의 자원을 관리하는 서버  

![outh](https://github.com/lcb707/doc/blob/master/authentication/Authorization_Code_Grant_Type.png)
1. Resource Owner(사용자)가 Client(우리 서버)에게 인증 요청을 합니다.
2. Client는 Authorization Request를 통해 Resource Owner에게 인증할 수단(ex Facebook, Google 로그인 url)을 보냅니다.
3. Resource Owner는 해당 Request를 통해 인증을 진행하고 인증을 완료했다는 신호로 Authorization Grant를 url에 실어 Client에게 보냅니다.
4. Client는 해당 권한증서(Authorization Grant)를 Authorization Server에 보냅니다.
5. Authorization Server는 권한증서를 확인 후, 유저가 맞다면 Client에게 Access Token, Refresh Token, 그리고 유저의 프로필 정보(id 포함) 등을 발급해줍니다. 
6. Client는 해당 Access Token을 DB에 저장하거나 Resource Owner에게 넘깁니다.
7. Resource Owner(사용자)가 Resource Server에 자원이 필요하면, Client는 Access Token을 담아 Resource Server에 요청합니다.
8. Resource Server는 Access Token이 유효한지 확인 후, Client에게 자원을 보냅니다.
9. 만일 Access Token이 만료됐거나 위조되었다면, Client는 Authorization Server에 Refresh Token을 보내 Access Token을 재발급 받습니다. 
10. 그 후 다시 Resource Server에 자원을 요청합니다.
11. 만일 Refresh token도 만료되었을 경우, Resource Owner는 새로운 Authorization Grant를 Client에게 넘겨야합니다.


#### Implicit Grant 방식
![outh](https://github.com/lcb707/doc/blob/master/authentication/Implicit_Grant.png)
1. 클라이언트가 파리미터러 클라이언트 ID, 리다이렉트 URI, 응답 타입을 code로 지정하여 권한 서버에 전달합니다. 정상적으로 인증이 되면 권한 코드 부여 코드를 클라이언트에게 보냅니다.
 - 응답 타입은 code, token 이 사용 가능합니다.
 - 응답 타입이 token 일 경우 암시적 승인 타입에 해당합니다.
2. 응답 해준 Access Token 이 유효한지 검증 요청을 합니다.
3. 요청 받은 Access Token 정보에 대한 검증에 대한 응답값을 돌려줍니다.
4. 유효한 Access Token 기반으로 Resource Server와 통신합니다.

#### Resource Owner Password Credentials Grant 방식
![outh](https://github.com/lcb707/doc/blob/master/authentication/Resource_Owner_Password_Credentials_Grant.png)
1. 인증을 진행합니다. 대부분 ID, Password를 통해서 자격 증명이 진행됩니다.
2. 넘겨 받은 정보기반으로 권한 서버에 Access Token 정보를 요청합니다.
3. Access Token 정보를 응답 받습니다. 이때 Refresh Token 정보도 넘겨 줄 수도 있습니다.
4. Access Token 기반으로 Resource Server와 통신합니다.

#### Client Credentials Grant Type 방식  
![outh](https://github.com/lcb707/doc/blob/master/authentication/Client_Credentials_Grant_Type.png)  
1. Access Token 정보를 요청합니다.
2. Access Token 정보를 응답합니다. 이때 Refresh Token 정보는 응답하지 않는 것을 권장합니다. 별다른 인증 절차가 없기 때문에 Refresh Token 까지 넘기지 않는 것이라고 생각합니다.
3. Access Token 기반으로 Resource Server와 통신합니다.

### 6.SNS 로그인 (페이스북)
SNS 로그인은 간단하게 봤을 때 OAuth2.0 + 서버 인증(세션/쿠키 , 토큰기반 인증)으로 구성된다.  
![sns](https://github.com/lcb707/doc/blob/master/authentication/sns.png)
1. 사용자(Resource Owner)가 서버에게 로그인을 요청합니다.
2. 서버는 사용자에게 특정 쿼리들을 붙인 페이스북 로그인 URL을 사용자에게 보냅니다.
3. 사용자는 해당 URL로 접근하여 로그인을 진행한 후 권한증서(code)를 담아 서버에게 보냅니다.
4. 서버는 해당 권한 증서를 Facebook의 Authorization Server로 요청합니다.
5. 서버는 권한 증서를 확인 후, Access Token, Refresh Token, 유저의 정보(고유 id 포함) 등을 돌려줍니다.
6. 받은 고유 id를 key값으로 해서 DB에 유저가 있다면 로그인, 없다면 회원가입을 진행합니다.
7. 로그인이 완료되었다면 세션/쿠키 , 토큰기반 인증 방식을 통해 사용자의 인증을 처리합니다.

#### SNS 로그인의 장점

1. 회원가입이라는 귀찮은 절차를 없애고, 사용자가 빠르게 회원가입을 할 수 있다.
2. 접근하고 싶은 정보들은 사용자들이 미리 권한 내용을 확인하고 허락하기에 쉽게 접근할 수 있다.
