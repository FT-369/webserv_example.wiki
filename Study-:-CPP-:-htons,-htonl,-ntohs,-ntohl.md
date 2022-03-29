


|항목|내용|
|------|---|
|일자|2022.03.28|
|작성자|jwoo|
|제목|webserv 허용함수 - `htons`, `htonl`, `ntohs`, `ntohl`|
|한줄요약|Convert values between host and network byte order.|

***

<br>

# webserv 허용함수

## Man Page

`htons`, `htonl`, `ntohs`, `ntohl`

<br>

**NAME**

htonl, htons, htonll, ntohl, ntohs, ntohll – convert values between host and network byte order

<br>

**LIBRARY**

Standard C Library (libc, -lc)

<br>

**SYNOPSIS**

```cpp
#include <arpa/inet.h>

uint64_t	htonll(uint64_t hostlonglong);
uint32_t	htonl(uint32_t hostlong);
uint16_t	htons(uint16_t hostshort);
uint64_t	ntohll(uint64_t netlonglong);
uint32_t	ntohl(uint32_t netlong);
uint16_t	ntohs(uint16_t netshort);
```

<br>

**DESCRIPTION**

These routines convert 16 bit, 32 bit, and 64 bit quantities between network byte order and host byte order. (Network byte order is big endian, or most significant byte first.) On machines which have a byte order which is the same as the network order, routines are defined as null macros.

These routines are most often used in conjunction with Internet addresses and ports as returned by gethostbyname(3) and getservent(3).

<br>

**SEE ALSO**

gethostbyname(3), getservent(3)

<br>

**STANDARDS**

The byteorder functions except htonll and ntohll are expected to conform with IEEE Std POSIX.1-200x (“POSIX.1”)

<br>

**HISTORY**

The functions htonl, htons, ntohl, ntohs appeared in 4.2BSD.

The functions htonll and ntohll first appeared in OS X 10.10 (Yosemite).

<br>

**BUGS**

On the VAX bytes are handled backwards from most everyone else in the world. This is not expected to be fixed in the near future.

<br><br>

## 선행 개념

### Endian

1차원의 공간에 여러개의 연속된 대상을 배열하는 방법을 Endian이라고 하며, 배열하는 대상이 바이트일 경우 이를 특별히 Byte Order 라고 한다. Endian은 크게 Little Endian 방식과 Big Endian 방식으로 나뉘게 된다.

1. Little Endian

	큰 단위가 앞에 오는 방식으로, 낮은 주소에 높은 비트의 데이터부터 저장한다.

2. Big Endian

	작은 단위가 앞에 오는 방식으로, 낮은 주소에 낮은 비트의 데이터부터 저장한다.

- [Little Endian과 Big Endian의 비교](https://jhnyang.tistory.com/172)


<br>


### Byte Order

1. Host Byte Order

	host, 즉 시스템 내부(CPU)에서 사용하는 byte order를 의미하며, CPU마다 byte order 방식, Endian이 다르다.

2. Network Byte Order

	CPU마다 사용하는 byte order 방식이 다르므로, 데이터를 전송할 때 문제가 생길 수 있다. 따라서 네트워크 상에서 데이터를 전송할 때는 network btye order를 따르기로 약속했는데, 그 방식이 바로 Big Endian이다. 만약 내 컴퓨터가 Little Endian 이라면 네트워크에 데이터를 전송할때 Big Endian으로 변경해야한다.

- [Network에서의 Endian](https://jhnyang.tistory.com/226)

<br><br>

## 함수 설명

```cpp
// typedef unsigned short	__uint16_t;
// typedef unsigned int  	__uint32_t;

uint16_t	htons(uint16_t hostshort);
uint32_t	htonl(uint32_t hostlong);
uint16_t	ntohs(uint16_t netshort);
uint32_t	ntohl(uint32_t netlong);
```

1. htons

	`short` 자료형(2byte) 데이터에 대해 host byte order를 network byte order로 변경

2. htonl

	`long` 자료형(4byte) 데이터에 대해 host byte order를 network byte order로 변경한다.

3. ntohs

	`short` 자료형(2byte) 데이터에 대해 network byte order를 host byte order로 변경

4. ntohl

	`long` 자료형(2byte) 데이터에 대해 network byte order를 host byte order로 변경

<br>

> byte order를 변경할 때, host byte order가 Little Endian 인지, Big Endian 인지는 컴파일러가 알아서 판단한다.

<br>

- [host byte order와 network byte order 사이의 변환](https://www.joinc.co.kr/w/man/3/htons)

- [HBO 에서 NBO로 변환하는 다양한 방법](https://wonit.tistory.com/544)

<br>

***
// uploaded 220328