# Go 도구 설치

```shell
$ brew install go
$ go version
go version go1.20.4 darwin/arm64 # mac os arm cpu 아키텍처 사용
```

# Go 작업 공간

- Go는 GOPATH를 명시적으로 설정하고, $GOPATH/bin을 실행 가능한 경로로 환경변수에 추가하기를 권장합니다.
    - Go언어는 GOPATH 환경변수를 사용해 프로젝트와 의존성 패키지를 관리합니다.
    - GOPATH는 Go 프로젝트의 루트 경로를 지정하며, 해당 경로에는 소스 코드, 패키지, 컴파일된 바이너리 등이 저장됩니다.
- zsh은 아래와 같이 설정하면 됩니다.

```shell
$ export GOPATH=$HOME
$ export PATH=$PATH:$GOPATH/bin
```

# go 명령어

## go run과 go build

- go 명령어로 비슷한 명령어 두 가지가 있다.
    - go run과 go build이다.
- 각 명령어는 단일 Go 파일, Go 파일 리스트 혹은 패키지 이름 중 한 가지를 입력 받는다.

### go run

ch1이라는 디렉터리 생성 후, 아래와 같이 hello.go를 저장한다.

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, world!")
}
```

이후 터미널에 해당 명령어를 입력하면 아래와 같이 출력된다.

```shell
$ go run hello.go 
Hello, world!
```

이후 ch1 디렉터리 내부를 보면 바이너리가 없고, hello.go만 존재한다.

이유는 아래와 같다.
- go run 명령어는 컴파일을 하지만, 컴파일된 바이너리는 임시 디렉터리에 만들어진다.
- 임시 디렉터리에 생성된 바이너리를 실행하고, 프로그램 종료 후 삭제한다.
- 따라서 go run 명령어는 작은 프로그램을 테스트하거나 Go를 스크립트 언어처럼 사용할 때 유용하다.

### go build
나중에 사용할 목적으로 바이너리를 빌드해보자.
```shell
$ go build hello.go
```

폴더내에 hello 라는 실행 바이너리가 생성되었다.

![image](https://github.com/HunkiKim/Mantech-Edu/assets/66348135/4a0c0a76-9f9a-4e5f-876d-a0a7dc95e134)

실행하면 Hello, world! 가 출력된다.
```shell
$ ./hello     
Hello, world!
```

응용 프로그램의 이름을 다른 것으로 지정하고 싶거나 다른 위치에 저장하고 싶다면 -o 옵션을 사용하자.

예를 들어, 컴파일된 실행 바이너리를 'hello_world'라는 이름으로 지정하고 싶다면 다음처럼 사용해보자.
```shell
$ go build -o hello_world hello.go
```

### 서드 파티 Go 도구 설치
어떤 사람들은 자신의 Go 프로그램을 미리 컴파일된 바이너리로 배포하기로 선택하지만 Go로 개발된 도구는 go install 명령을 통해 나의 작업 공간에 소스를 받아 빌드하고 설치가 가능하다.

Go가 코드를 게시하는 방법은 다른 대부분의 언어가 게시하는 방식과 다르다. 
다른 언어는 Maven 혹은 NPM 저장소와 같은 중앙에서 관리하고 호스팅하는 서비스에 의존하지 않아도 된다. 
대신, 자신의 코드 저장소를 공유하기만 하면 된다.
go install 명령어는 설치하고자 하는 프로젝트의 소스 코드 저장소의 위치를 인자로 받고, 위치 바로 뒤에 @와 원하는 도구의 버전을 입력하면 된다.
그러면 저장소를 다운로드, 컴파일 뒤 $GOPATH/bin 디렉터리에 설치하게 된다.

HTTP 서버의 부하 테스트를 위한 hey라 불리는 Go 도구를 통해 예제를 보면 다음과 같다. 직접 개발한 응용 프로그램이나 선택한 웹사이트를 지정할 수 있다. hey를 go install로 어떻게 설치하는지 보자.
```shell
$ go install github.com/rakyll/hey@latest
go: downloading github.com/rakyll/hey v0.1.4
go: downloading golang.org/x/net v0.0.0-20181017193950-04a2e542c03f
go: downloading golang.org/x/text v0.3.0
```
```shell
$ hey https://www.golang.org

Summary:
  Total:	2.6482 secs
  Slowest:	0.0000 secs
  Fastest:	0.0000 secs
  Average:	 NaN secs
  Requests/sec:	75.5229


Response time histogram:


Latency distribution:

Details (average, fastest, slowest):
  DNS+dialup:	 NaN secs, 0.0000 secs, 0.0000 secs
  DNS-lookup:	 NaN secs, 0.0000 secs, 0.0000 secs
  req write:	 NaN secs, 0.0000 secs, 0.0000 secs
  resp wait:	 NaN secs, 0.0000 secs, 0.0000 secs
  resp read:	 NaN secs, 0.0000 secs, 0.0000 secs

Status code distribution:

Error distribution:
  [200]	Get "https://go.dev/": EOF
```

만약 도구가 이미 설치되어 잇고, 새 버전으로 업데이트하고 싶다면, go install을 통해 새 버전을 특정하여 인자로 주거나 @latest를 이용하자.

몰론, Go 작업 공간에 Go로 개발된 도구들을 남겨둘 필요가 없다. 도구들은 일반 실행 바이너리로 컴퓨터 내부 어디든 저장 가능하기 때문이다.
마찬가지로 go install을 통해 프로그램을 받을 수 있도록 배포할 필요 없다. 바이너리를 다운로드 받을 수 있게만 하면 된다.
하지만 go install로 설치한다면 매우 편리하게 배포 받을 수 있다.

## 코드 포매팅
Go의 주요 설계 목표 중 하나는 코드 작성이 효율적인 언어를 만드는 것이다. 이는 구문이 단순하고 컴파일러가 빨라야 한다는 의미다.
대부분의 언어는 코드를 구성하는 방법에 상당한 유연성을 제공하지만 Go는 아니다. 표준 포맷을 강제하면 소스 코드를 다루는 도구 개발을 쉽게 할 수 있다.
이는 컴파일러를 단순화하고 코드를 자동 생성하는 도구를 만들도록 한다.

Go는 커니핸&리치 스타일 및 탭과 공백의 선택에 대해 논쟁할 필요가 없다.
Go 프로그램은 탭으로 들여쓰기를 하고, 여는 중괄호가 선언이나 명령과 같은 라인에서 시작하지 않는다면 구문 오류가 발생한다.

Go 개발 도구에는 표준 포맷으로 코드를 자동으로 맞춰주는 go fmt 명령이 포함되어 있다. 이
들여쓰기를 위해 공백 수정, 구조체 항목 정렬, 공백확인등을 해준다.

import 문을 정리하는 goimports라는 향성된 버전의 go fmt도 있다. 
import 라인들을 알파벳순으로 정렬하고 사용되지 않는 import 패키지를 제거한다.

go install golang.org/x/tools/cmd/goimports@latest 명령을 통해 goimports도구를 받을 수 있다.
프로젝트 내에서 실행한다.
```shell
$ goimports -l -w .
```
-l은 포맷 수정이 필요한 파일들을 콘술에 출력하도록 한다. -w는 goimports에게 파일을 직접 수정하도록 지시한다.
. 은 검토해야 하는 파일들을 지정한다. 현재와 하위 디렉터리 모두 검토한다.

- 세미콜론 삽입 규칙
  - Effective Go에 설명된 매우 간단한 규칙을 통해 세미클론을 자동으로 넣는다. 뒤의 규칙 뒤에 보통 넣는다.
    - 식별자(identifier)
    - 숫자 또는 문자열 상수와 같은 기본 리터럴
    - 다음 토큰 중 하나 : 'break', 'continue', 'fallthrough', 'return', '++', '--', ')', '}'
> 코드를 컴파일하기 전에 항상 go fmrt나 goimports를 수해하자.

# 린팅 그리고 배팅
모든 Go 개발자들은 Effective Go와 Go 위키에 있는 코드 리뷰 규칙 페이지를 읽고 관용적인 Go 코드를 어떻게 보이는지 이해해야 한다.

첫 번째 유용한 도구는 golint이다.
```shell
$ go install golang.org/x/lint/golint@latest
```
그리고 아래의 명령어를 실행하면 프로젝트 전체를 대상으로 진행한다.

```shell
$ golint ./...
```

이는 golint를 프로젝트 전체를 대상으로 진행한다는 의미이다.

또 문법적으론 유효하지만 의도한 대로 수행되지 못하는 실수들이 있다. 
포매팅 메서드에 잘못된 수의 파라미터를 전달하거나 절대 사용되지 않는 변수에 값을 할당하는 것이 포함된다. 
go vet은 이러한 오류를 감지한다.

```shell
$ go vet ./...
```

이들을 통합한 것이 golangci-lint이다. 설치 후 아래 명령어를 통해 가능하다.
```shell
$ golangci-lint run
```

# 개발 도구 소개
가장 인기 좋은 도구론 vscode, goland가 있다.

## vscode
무료 환경 중최고의 선택이다. Go 확장을 통해 Go 개발환경을 만들 수 있다.
vscode의 Go지원은 서드 파티 도구에 의존한다. Go 개발 도구, Delve 디버거, Go언어 서버인 gopls가 있다.

## GoLand
GoLand는 젯브레인에서 만든 Go전용 IDE이다. 
인텔리제이와 유사하며, 리팩터링, 구문 강조, 코드 자동완성, 코드 내비게이션, 문서팝업, 디버거, 코드 커버리지와 같은 도구들을 포함하며 Go 언어를 지원한다.
js/html/css 그리고 sql database 같은 도구도 포함한다.

인텔레지에 얼티밋을 구독하고 있다면, 플러그인을 통해 Go 지원을 추가해 사용할 수 있다.

## Go 플레이그라운드
Go를 설치하지 않고 바로 쓸 수 있는 IDE다.

# Makefiles
IDE는 사용하긴 좋지만 자동화하긴 어려운 부분이 잇다.
최신 소프트웨어 개발은 언제, 어디서, 누구나 실행이 가능하고 반복이 가능하며 자동화가 가능한 빌드에 의존한다.
즉 어떤 환경이든 똑같이 동작해야 한다는 말이다.
이를 수행하는 방법은 빌드 단계마다 스크립트를 사용하는 것이다.
이 때 필요한 도구가 make이다. 이는 유닉스 시스템에서 프로그램을 빌드하는데 사용한다.

```
.DEFAULT_GOAL := build

# fmt 타겟: go fmt를 실행하여 소스 코드를 포맷팅합니다.
fmt:
		go fmt ./...

.PHONY: fmt

# lint 타겟: fmt 타겟을 선행으로 실행하고, golangci-lint를 사용하여 코드를 분석합니다.
lint: fmt
		golangci-lint run ./...

.PHONY: lint

# vet 타겟: fmt 타겟을 선행으로 실행하고, go vet를 사용하여 코드를 검사합니다.
vet: fmt
		go vet ./...

.PHONY: vet

# build 타겟: vet 타겟을 선행으로 실행하고, hello.go 파일을 빌드합니다.
build: vet
		go build hello.go

.PHONY: build

```

- 각 가능한 작업을 타깃이라고 부른다. 
- .DEFAULT_GOAL은 어떤 타깃도 지정하지 않을 때, 기본적으로 수행하는 타깃을 정의한다. 
  - 이 경우엔 build 타깃을 수행할 것이다.**":"** 콜론 앞에 있는 단어는 타깃의 이름이 된다. 
  - 타깃 뒤의 모든 단어는 해당 타깃을 실행하기 전에 반드시 실행해야 하는 타깃이다.
- 타깃이 수행하는 작업은 타깃 다음 라인에 들여쓰기로 되어 있다.

위처럼 할 경우 단일 명령어로 포맷이 잘못됐는지, 불분명한 오류가 코드에 있는지 조사하고 컴파일 하며, linter, vet, fmt 등 다양하게 할 수 있다.
즉 빌드전 어떤 것을 확인할지 커스텀 할 수 있다.

하지만 사용하기에 까다로우며, 윈도우는 지원이 안된다. (따로 설치하면 된다.)

# 항상 최선으로 유지
Go 프로그램은 별도의 런타임에 의존하지 않는 네이티브 바이너리이므로 현재 배포된 프로그램이 실패할 수 있다는 걱정 없이 개발 환경을 업데이트 할 수 있다.
여러 버전의 Go로  컴파일 된 프로그램을 동일한 컴퓨터 혹은 가상 머신에서 동시에 실행 가능하다.

여러 버전을 설치하는 방법은 다음과 같다.
```shell
$ go get golang.org/dl/go.1.15.6
$ go1.15.6 download

$ go1.15.6 build# Test
```