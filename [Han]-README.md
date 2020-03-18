## 1단계

### step1

##### request line이 null 값으로 넘어오는 경우?

- 아마도 네트워크 패킷을 잘못 인식해서 발생하는 경우..
- 확실하진 않다.



##### BufferedReader ReadLine

- Buffer라는 공간을 이용해서 입력을 받음.
  - 그 다음 읽을 문자들을 미리 저장해놓는 공간.
  - 좀 더 효율적 `InputStreamReader` 보다
- BufferedReader에서 `readLine()` 메서드를 사용할 때는 inputStream에 반드시 `개행문자("\r\n")` 가 반드시 포함되어야 한다.
- 왜냐면 개행문자를 기준으로 끊어서 읽기 때문에



#####  fabicon.ico는 브라우저 기본 요청일까?

- ㅇㅇ 브라우저에서 자동적으로 요청함. 
- 있으면 아이콘이 표시가 되고, 없으면 특수한 아이콘을 사용.
- 이 요청의 성공 여부가 서버- 브라우저 통신간 성공, 실패를 결정하지는 않음.
- 즉 브라우저가 서버에 하는 탐색에 영향을 미치지 않는다.
- 참고
  - https://www.cisco.com/c/en/us/support/docs/security/web-security-appliance/117995-qna-wsa-00.html



##### 서버를 처음 실행했을 때 sessionId가 존재하는 이유

- session 은 서버쪽에서 관리하는 자원.
- 현재 실행된 서버에서 사용하는 세션이라기 보다는, 다른 행위에 대한 캐시 기록일 가능성이 높음.
- 어떻게 만료시간을 정하지?
  - 서버에서 쿠키에 만료시간을 0으로 주면 될듯.
  - 쿠키에 세션이 담겨져서 가니까.

### 2,3,4 step

- BufferedReader.readLine() 은 `\r\n`를 기준으로 그 전까지의 문자열을 읽어서 반환한다.
- 즉 `\r\n`이 표시 되지 않음.

#### Content-Type Header

- 기본적으로 Html data를 server에 보내는 3가지 방법 `mutipart/form-data`, `x-www-form-urlencoded` , `application/json`
- 헤더에 선언된 대로, request body에서 encoding되어 보내지는 듯.



##### application/json

- header에 명시해주면 body에 담긴 data는 json타입이라고 서버에 알려주는 방식

- json Type

  ![](https://i.stack.imgur.com/LvvXi.jpg)



##### x-www-form-urlencoded

- 일반적으로 서버로 요청할 때 사용하는 방식
- 키와 값을 `=` 로 연결하고, `&` 를 통해서 여러 쌍의 키,값들을 묶는다
- 예시 : `say=Hi&to=Mom`



##### form-data

- 보통 이미지나 오디오 파일들을 보낼 때 사용하는 방식
- 하나의 덩어리로 데이터가 전송됨.



##### 참고

- https://medium.com/@rajajawahar77/content-type-x-www-form-urlencoded-form-data-and-json-e17c15926c69
