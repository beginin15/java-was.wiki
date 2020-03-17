# 웹 서버 구현

## day01

### HTTP Request

+ request line : 서버가 어떤 동작을 해야하는지 명시되어 있다.
  + 메소드
  + 타겟 요청 (주로 URL)
  + HTTP 버전

+ 헤더 : 요청의 내용을 좀 더 구체화 시키는 역할?

+ 본문 (body) : 특정 요청에 대한 데이터를 서버에 전송할 때 사용한다.

  + 단일 리소스 본문
  + 다중 리소스 본문

  > 무슨 차이?

  

### HTTP Response

+ status line : 응답의 시작줄.

  + 프로토콜 버전
  + 상태 코드 : 요청의 성공 여부를 나타낸다.
  + 상태 텍스트 : 상태 코드에 대한 설명을 간결하게 나타낸다.

  > HTTP/1.1 404 Not Found.

+ 헤더

+ 본문 (body)



### request line과 status line의 차이점

+ request line : HTTP request의 시작 줄

+ status line : HTTP response의 시작 줄

  => 즉, request와 response의 start-line을 나타내는 것

  

### BufferedReader

+ 소켓과 연결된 입력 객체
+ BufferedReader 사용하는 이유
  + InputStream은 데이터를 byte 배열로 읽는다.
  + InputStreamReader는 데이터를 문자열로 읽는다.
  + BufferedReader는 line by line으로 데이터를 읽어올 수 있다.
  + HTTP Request는 라인을 이용하여 Request line / Headers / (empty line) / Body 로 구분하기 때문에 BufferedReader를 이용하는 것이 좀 더 직관적인 코드로 데이터를 읽을 수 있다.

+ try-with-resource
  + 자동으로 입출력 객체의 close를 호출해준다.
  + 입출력 객체가 ```Closeable``` 를 implements해야 한다.



### fabicon.ico

+ 웹 페이지 탭, 즐겨찾기용 아이콘으로 사용되는 이미지

+ 기본적으로 루트 디렉토리의 "fabicon.ico"을 요청한다.

+ Shortcut Icon의 참조 링크를 이용하여 참조할 태그를 명시할 수 있다.

+ 다른 사이트(호스트 주소?)를 요청할 때 자동으로 브라우저에서 요청되는 것

  > when you browse to different domains, your browser is sending requests for http://<your.domain.com>/favicon.ico, behind the scenes



### 읽어온 데이터가 null인 상황

+ 기본적으로 HTTP 메세지의 끝은 빈 문자열 ```""```
+ 네트워크의 패킷을 잘못 인식해서 발생하는 것은 아닐까라는 추측



### 존재하지 않는 리소스를 가져오려고 할 때 어떻게 처리해줘야 할까?



### 요청된 페이지가 없을 경우에 어떻게 처리해줄까?

+ 404 Not Found
