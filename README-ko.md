Binn
====
[![Build Status](https://github.com/liteserver/binn/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/liteserver/binn/actions)
[![Tests](https://img.shields.io/badge/tests-1815-brightgreen.svg)]()
[![Stable](https://img.shields.io/badge/status-stable-brightgreen.svg)]()

<p align="left"><a href="https://github.com/liteserver/binn/blob/master/README.md">English</a> | <a href="https://github.com/liteserver/binn/blob/master/README-zh.md">中文</a> | <a href="https://github.com/liteserver/binn/blob/master/README-ja.md">日本語</a> | <a href="https://github.com/liteserver/binn/blob/master/README-ru.md">Русский</a></p>

Binn은 **컴팩트**하고 **빠르며** **사용하기 쉬운** 바이너리 데이터 직렬화 포맷입니다.


성능
-----------

읽기 성능을 높이기 위해 요소는 크기와 함께 저장됩니다.

라이브러리는 문자열, 블롭, 컨테이너를 읽을 때 제로 카피를 사용합니다.

문자열은 null 종결되므로, 읽을 때 라이브러리가 버퍼 내부의 문자열 포인터를 반환하여 메모리 할당과 데이터 복사를 피합니다.


데이터 타입
----------

Binn 포맷은 다음을 모두 지원합니다:

기본 데이터 타입:

* null
* 불리언 (`true`와 `false`)
* 정수 (부호 있는/없는 최대 64비트)
* 부동 소수점 수 (IEEE 단정밀도 및 배정밀도)
* 문자열
* 블롭 (바이너리 데이터)
* 사용자 정의

컨테이너:

* 리스트
* 맵 (숫자 키 연관 배열)
* 객체 (텍스트 키 연관 배열)

형식
--------
요소는 다음과 같이 저장됩니다:
<pre>
불리언, null:
[타입]

정수, 실수 (저장: byte, word, dword 또는 qword):
[타입][데이터]

문자열, 블롭:
[타입][크기][데이터]

리스트, 객체, 맵:
[타입][크기][개수][데이터]
</pre>

예제 구조
---------------------
{"hello":"world"}와 같은 json 데이터는 binn에서 다음과 같이 직렬화됩니다:

<pre>
  \xE2           // 타입 = 객체 (컨테이너)
  \x11           // 컨테이너 전체 크기
  \x01           // 키/값 쌍 개수
  \x05hello      // 키
  \xA0           // 타입 = 문자열
  \x05world\x00  // 값 (null 종결)
</pre>

[전체 명세](spec.md)를 확인할 수 있습니다

사용 예제
-------------

쓰기

```c
binn *obj;

// 새 객체 생성
obj = binn_object();

// 값 추가
binn_object_set_int32(obj, "id", 123);
binn_object_set_str(obj, "name", "John");
binn_object_set_double(obj, "total", 2.55);

// 네트워크로 전송하거나 파일에 저장...
send(sock, binn_ptr(obj), binn_size(obj));

// 버퍼 해제
binn_free(obj);
```

읽기

```c
int id;
char *name;
double total;

id = binn_object_int32(obj, "id");
name = binn_object_str(obj, "name");
total = binn_object_double(obj, "total");
```

### 더 많은 예제

[여기](usage.md)와 [examples 폴더](examples)에서 더 많은 사용 예제를 찾을 수 있습니다


## 기타 구현체

 * Javascript: [liteserver/binn.js](https://github.com/liteserver/binn.js)
 * PHP: [et-nik/binn-php](https://github.com/et-nik/binn-php)
 * PHP: [JaredClemence/binn](https://github.com/JaredClemence/binn)
 * Python: [meeron/pybinn](https://github.com/meeron/pybinn)
 * Elixir: [thanos/binn](https://github.com/thanos/binn)
 * Erlang: [tonywallace64/erl_binn](https://github.com/tonywallace64/erl_binn) (부분 구현)
 * F#: [meeron/FSBinn](https://github.com/meeron/FSBinn)
 * Rust: [Binn IR](https://lib.rs/crates/binn-ir)
 * Go: [et-nik/binngo](https://github.com/et-nik/binngo)

선호하는 언어로 래퍼를 만들어 주세요. 알려주시면 여기에 추가하겠습니다.


사용 방법
----------

 1. 프로젝트에 binn.c 파일 포함; 또는
 2. 프로젝트에 정적 라이브러리 포함; 또는
 3. binn 라이브러리에 링크:

### Linux 및 MacOSX에서:
```
gcc myapp.c -lbinn
```

### Windows에서:

MSVC 프로젝트에 `binn-3.0.lib`를 포함하거나 MinGW 사용:
```
gcc myapp.c -lbinn-3.0
```


라이브러리 컴파일
---------------------

### Linux 및 MacOSX에서:

```
git clone https://github.com/liteserver/binn
cd binn
make
sudo make install
```

Linux에서는 `libbinn.so.3.0` 파일이, MacOSX에서는 `libbinn.3.dylib` 파일이 생성됩니다


### Windows에서:

src/win32 폴더의 Visual Studio 프로젝트를 사용하거나 MinGW로 컴파일:

```
git clone https://github.com/liteserver/binn
cd binn
make
```

두 방법 모두 `binn-3.0.dll` 파일이 생성됩니다


### 정적 라이브러리

정적 라이브러리를 생성하려면:

```
make static
```

`libbinn.a` 파일이 생성됩니다


### Android에서:

[android-binn-native](https://github.com/litereplica/android-binn-native) 프로젝트에서 미리 컴파일된 바이너리를 확인하세요


회귀 테스트
----------------

### Linux, MacOSX 및 Windows (MinGW)에서:

```
cd binn
make test
```

### Windows (Visual Studio)에서:

test/win32 폴더의 프로젝트를 사용하세요


신뢰성
-----------

현재 버전(3.0)은 안정적이며 프로덕션에서 사용할 준비가 되어 있습니다

크로스 플랫폼이므로 리틀 엔디안과 빅 엔디안 장치 간에 데이터를 전송할 수 있습니다


보안
--------

성능상의 이유로 읽기 함수는 버퍼 무결성을 완전히 검사하지 않습니다

따라서 네트워크에서 데이터를 수신하거나 파일에서 읽은 후에는 버퍼 무결성을 검사하는 것이 좋습니다

버퍼 크기를 받는 보안 함수를 우선 사용하세요:

* `binn_load_ex`와 `binn_open_ex` - 버퍼를 binn 값으로 로드
* `binn_is_valid_ex` - 저수준 읽기 함수를 사용하기 전에 버퍼 검사

`binn_load`와 `binn_open`은 안전하지 않으며 지원이 중단되었습니다: 버퍼 크기를 알 수 없습니다

유효한 버퍼 검사 외에도, 3바이트 메시지(빈 리스트)가 유효하긴 하지만 4바이트 미만의 메시지는 폐기할 것을 권장합니다. 이는 직렬화를 작게 만들 때 도입된 버그 때문입니다.

검사 사용 예:

```c
void on_new_message(char *msg, int size) {
  /* 유효하지 않은 메시지는 폐기 */
  if (size < 4) return;
  if (binn_is_valid_ex(msg, NULL, NULL, &size) == FALSE) return;
  /* 메시지가 유효함 */
  ...
```


라이선스
-------
Apache 2.0


연락처
-------

질문, 제안, 지원: contact AT litereplica DOT io
