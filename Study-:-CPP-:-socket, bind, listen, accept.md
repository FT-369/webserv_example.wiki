


|항목|내용|
|------|---|
|일자|220330|
|작성자|jekim|
|제목|socket, bind, listen, accept|
|한줄요약|socket(), bind(), listen(), connect() 함수를 알아보고 그 동작이 서로 어떻게 연계되는 지 알아보자|

***

### socket()

#### prototype

    int socket(int domain, int type, int protocol)
    {
        error return -1;
        normal return fd; // 소켓 정상 생성
    };

socket() 함수는 통신의 엔드포인트를 생성하는 함수이며, 동작시 엔드포인트에 해당하는 fd를 반환합니다. 일반적으로 open()에서와 같이, socket() 함수의 호출 성공시 반환하는 fd는 현재 사용하지 않는 fd의 가장 낮은 값을 할당받습니다.

domain 매개변수는 통신 영역을 설정합니다. 이를 통해 통신에 사용될 주소 체계를 설정할 수 있습니다. 여기에서 활용되는 주소 체계는 <sys/socket.h>에 정의되어 있습니다. 이에 관한 스펙은 [링크](https://man7.org/linux/man-pages/man7/address_families.7.html)를 참고하길 바랍니다. 프로토콜 체계를 의미하는 PF_* 와 주소 체계를 의미하는 AF_* 모두 사용이 가능하고, 이 둘은 동일한 값으로 define 되어있지만, 의미상 AF_\*를 사용해야 할 부분인 주소 체계 설정시 PF_\*를 사용하는 것은 혼동의 여지를 줄 수 있습니다.

주로 쓰이는 AF_* flag는 아래와 같습니다.

|플래그|내용|
|--|--|
|AF_UNIX|컴퓨터 내부 통신용으로, file을 이용해 통신함|
|AF_LOCAL|AF_UNIX와 동일|
|AF_INET|IPv4 기반의 인터넷 프로토콜을 지원|
|AF_INET6|IPv6 기반의 인터넷 프로토콜을 지원|
|AF_IPX|novell 프로토콜을 지원합니다|

type 매개변수는 생성되는 소켓의 유형을 결정합니다. 이는 아래와 같습니다.
도메인마다 아래의 타입을 모두 지원하는 것은 아니란 걸 유념하세요!

|플래그|내용|
|--|--|
|SOCK_STREAM|데이터 전송 순서와 신뢰성을 보장하는 connection base 방식, 수신 쪽에서는 데이터의 보내진 횟수가 아닌 길이만 신경 쓰고 처리하면 됨. [Out-of-band 데이터]() 전송 가능.|
|SOCK_DGRAM|데이터의 전송 순서와 신뢰성 모두 보장하지 않는 connection less 방식. 순서 및 신뢰성 체크가 빠져서 성능이 좋음|
|SOCK_STREAM|데이터 전송 순서와 신뢰성을 보장하는 connection base 방식, 보낸 데이터의 크기를 한 번에 읽어야 함|
|SOCK_RAW| [raw internet access](https://mangkyu.tistory.com/16)를 제공함. 응용/전송/네트워크 계층 모두에서 해당 패킷에 접근이 가능하며, 네트웤/전송 계층 헤더와 모든 패킷에 대해 접근과 모니터링이 가능하다. 즉, 응용계층에서 헤더를 구현하거나 모니터링이 가능하다.|
|SOCK_PACKET|데이터링크 계층에 접근이 가능하며, raw data를 전송할 수 있다.|

protocol에서는 도메인과 타입으로 결정이 되기 때문에 별도의 값을 넣지 않고 0을 넣어주어도 된다.

사실상 주요 프로토콜 별로 소켓의 생성은 아래와 같이 설정이 가능하다.
|유형|도메인|타입|프로토콜|
|--|--|--|--|
|UDP|AF_INET (IPv4)|SOCK_DGRAM|0|
|UDP|AF_INET6 (IPv6)|SOCK_DGRAM|0|
|TCP|AF_INET (IPv4)|SOCK_STREAM|0|
|TCP|AF_INET (IPv6)|SOCK_STREAM|0|
|LOCAL|AF_LOCAL|SOCK_STREAM|0|
|LOCAL|AF_UNIX|SOCK_STREAM|0|


***

### bind()

#### prototype

    int bind(int socket_fd, const struct sockaddr *addr, socklen_t addrlen)
    {
        error return -1;
        normal return integer; // 주소 바인딩 완료
    }

socket() 으로 생성한 socket의 fd에 주소를 설정합니다. server 코드에서 이를 주로 사용하며, 이를 통해 client가 접속할 수 있는 주소를 설정합니다. client의 소스 코드에서도 이를 주소 설정용으로 사용할 수 있습니다.

두 번째 파라미터인 sockaddr 구조체는 AF마다 다르게 설정되어 있습니다. 설정할 때엔 외부에서 별도의 통신 환경에 맞는 구조체(ex. sockaddr_in)의 타입으로 변수를 선언한 이후, (const sockadd*)로 캐스팅하여 진입하면 됩니다.

구조체마다 다른 sockaddr의 형태나 유형은 [다음 링크]()를 참고해주세요.

***

### listen()

#### prototype

    int listen(int sockfd, int backlog)
    {
        error return -1;
        normal return integer; // 소켓 활성화 완료
    }

인자로 넣어준 sockfd가 SOCK_STREAM, SOCK_SEQPACKET과 같은 연결지향형 타입 소켓일 때에 소켓을 활성화 시킵니다. 활성화된 소켓은 client 의 요청을 받을 수 있는 상태가 됩니다. 활성화된 소켓은 client 의 요청에 대해 accept()로 연결을 하고, 연결되지 못한 요청에 대해서는 두 번째 인자인 backlog만큼 큐에 쌓이게 됩니다.

만약 받지 못한 요청이 쌓인 갯수가 backlog를 넘어간다면, client에서 ECONNREFUSED 에러를 발생시킵니다.

***

### accept()

#### prototype

    int accept(int sockfd, struct sockaddr* addr, socklen_l *len)
    {
        error return -1;
        normal return fd; // connection_fd 생성 완료
    }
    
    int accept4(int sockfd, struct sockaddr* addr, socklen_l *len, int flag)
    {
        error return -1;
        normal return fd; // connection_fd 생성 완료
    }

client 의 connect() 요청을 받아들이고 새로운 fd 를 생성합니다. 해당 fd를 통해서 클라이언트와 연결이 유지되며 데이터를 주고 받을 수 있습니다. (!파이프처럼 동작합니다!, 즉 client 쪽에서 생성된 connection_fd는 파이프의 입력 fd, 서버에서 생성된 connection_fd는 파이프의 출력 fd라고 생각하셔도 됩니다.)

이 함수를 호출시 인자로 넣어주는 socket_fd의 소켓 타입은 SOCK_STREAM, SOCK_SEQPACKET와 같이 연결지향적 소켓이어야 합니다. 그렇지 않다면 EOPNOTSUPP 에러를 발생시킵니다.

***
// uploaded 220328