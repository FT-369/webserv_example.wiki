


|항목|내용|
|------|---|
|일자|2022.04.04|
|작성자|jwoo|
|제목|webserv 허용함수 - `setsockopt`, `getsockname`|
|한줄요약|소켓의 옵션을 설정하는 함수와, 소켓의 정보를 얻어오는 함수|

***

<br>

# webserv 허용함수

## setsockopt

- [setsockopt(2) - socket의 속성을 설정하는 함수](https://www.it-note.kr/122?category=1068194)

<br>

**NAME**

set options on sockets

<br>

**SYNOPSIS**

```cpp
#include <sys/socket.h>

int	getsockopt(int socket, int level, int option_name, void *restrict option_value, socklen_t *restrict option_len);

int	setsockopt(int socket, int level, int option_name, const void *option_value, socklen_t option_len);
```

<br>

**DESCRIPTION**

getsockopt() 및 setsockopt()는 소켓과 관련된 옵션을 조작합니다. 옵션은 여러 프로토콜 `level` 에 존재할 수 있습니다. 항상 최상위 "소켓" 수준에 있습니다.

`level` 매개변수는 `option_name` 이 어느 `level` 에서 설정하는지 결정하는 매개변수 입니다. socket level에서 옵션을 조작하고 싶다면 `level`을 `SOL_SOCKET`으로 지정합니다. `level` 은 특정한 프로토콜로 지정할 수도 있습니다. 예를 들어, 옵션이 TCP 프로토콜에 의해 해석됨을 나타내려면 수준을 TCP의 프로토콜 번호로 설정해야 합니다.

`option_name` 은 `level` 에 따라 상이하며, `option_name` 을 포함한 모든 옵션은 해석을 위해 프로토콜 모듈에 해석되지 않고 전달됩니다. 포함 파일 ⟨sys/socket.h⟩에는 아래에 설명된 socket level 옵션에 대한 정의가 포함되어 있습니다. socket level 이 아닌 protocol level의 옵션은 형식과 이름이 다릅니다.

```
SO_DEBUG        enables recording of debugging information
SO_REUSEADDR    enables local address reuse
SO_REUSEPORT    enables duplicate address and port bindings
SO_KEEPALIVE    enables keep connections alive
SO_DONTROUTE    enables routing bypass for outgoing messages
SO_LINGER       linger on close if data present
SO_BROADCAST    enables permission to transmit broadcast messages
SO_OOBINLINE    enables reception of out-of-band data in band
SO_SNDBUF       set buffer size for output
SO_RCVBUF       set buffer size for input
SO_SNDLOWAT     set minimum count for output
SO_RCVLOWAT     set minimum count for input
SO_SNDTIMEO     set timeout value for output
SO_RCVTIMEO     set timeout value for input
SO_NOSIGPIPE    do not generate SIGPIPE, instead return EPIPE
SO_LINGER_SEC   linger on close if data present with timeout in seconds
```

setsockopt()에서 매개변수 `option_value` 는 `option_name` 에 설정할 값을 의미하고, `option_len` 은 `option_value` 의 크기입니다. 옵션 값이 제공되거나 반환되지 않으면 `option_value`는 NULL일 수 있습니다.

Most socket-level options utilize an int parameter for option_value.  For setsockopt(), the parameter should be non-zero to enable a boolean option, or zero if the option is to be disabled.  SO_LINGER uses a struct linger parameter, defined in ⟨sys/socket.h⟩, which specifies the desired state of the option and the linger interval (see below). SO_SNDTIMEO and SO_RCVTIMEO use a struct timeval parameter, defined in ⟨sys/time.h⟩.

대부분의 socket-level 옵션은 option_value의 자료형이 int형 이지만, linger 또는 timeval 구조체를 사용할 수 있습니다. setsockopt()의 옵션을 비활성화 하고 싶다면, 0을 넣어주면 됩니다.

<br>

**RETURN VALUES**

Upon successful completion, the value 0 is returned; otherwise the value -1 is returned and the global variable
errno is set to indicate the error.

<br>

**BUGS**

Several of the socket options should be handled at lower levels of the system.

<br><br>

## getsockname

- [getsockname(2) - who am I? (나는 누구일까?)](https://www.it-note.kr/120)


<br>

**NAME**

get socket name

<br>

**SYNOPSIS**

```cpp
#include <sys/socket.h>

int	getsockname(int socket, struct sockaddr *restrict address, socklen_t *restrict address_len);
```

<br>

**DESCRIPTION**

getsockname() 함수는 지정된 소켓의 현재 주소를 얻습니다.

socket에 자신의 주소가 할당되는 시점이 있습니다. client socket에서는 bind(2)를 하지 않는 이상 connect(2)시에 자동으로 할당되며, server socket도 자신의 주소는 port번호만 설정하는 것이 일반적이라 accept(2)시에 할당됩니다. 따라서 getsockname() 함수는 대체로 connect(2), accept(2) 후의 socket fd에 사용합니다.

`address_len` 매개변수는 `address` 가 가리키고 있는 공간의 크기로 초기화되어야 합니다. 함수 반환 시 `address` 에 저장된 실제 크기(바이트 단위)가 `address_len` 저장됩니다. 만약 제공된 버퍼가 너무 작으면 주소가 잘립니다.

참고: UNIX의 경우 반환된 주소 길이, `address_len` 는 [bind(2)](https://github.com/FT-369/webserv/wiki/Study-:-CPP-:-socket,-bind,-listen,-accept)에 전달된 두번째 매개변수 `struct addr` 의 `sa_len` 필드가 아니라 bind(2) 시스템 호출에 전달된 세번째 매개변수, `address_len` 입니다.


<br>

**RETURN VALUES**

getsockname() 함수는 성공시에 0을 반환합니다. 그렇지 않으면 -1이 반환되고 전역 변수 errno가 오류를 나타내도록 설정됩니다.

<br>

**BUGS**

UNIX 도메인의 소켓에 바인딩된 이름은 액세스할 수 없습니다.

***
// uploaded 220404