# NPM (Node Package Manager)

## 기본 개념
### global vs. local
유틸리티 같은 공통으로 사용하는 패키지를 설치하는 전역(global) 공간과 버전 충돌을 피하기 위해 프로젝트별로 설치하는 지역 공간(local)을 구분할 수 있다. 별도의 옵션이 없으면 기본으로 local 영역에 적용된다고 보면 된다. 전역(global) 공간에 적용하기 위해서는 옵션으로 -g 혹은 --global을 붙여준다.

## 주요 명령

### init
```bash
$ npm init
```
현재 디렉토리에 package.json 파일을 만든다. 새로 프로젝트를 만들 때 필요하다.
현재 디렉토리 이름이 디퐅트 패키지 이름이 되는데 기존 패키지와 이름이 같으면 에러가 발생하니 주의해야 한다.

### install
```bash
$ npm install
```
package.json 파일의 "dependencies"와 "devDependencies"에 있는 의존 모듈을 node_modules 디렉토리 아래에 설치한다.

```bash
$ npm install <package> --save
```
지정한 package를 node_modules 디렉토리 아래(로컬)에 설치한다. 그리고 package.json의 "dependencies"에 추가한다.

```bash
$ npm -g install <package>
```
지정한 package를 global 영역에 설치한다. 일반적으로 유틸리티를 설치할 때 사용한다. 
Node가 설치된 구성에 따라서 root 권한이 필요한 경우에는 sudo를 통해서 실행해 주어야 한다.

```bash
$ npm install <package> --save-dev
```
--save 옵션과의 차이는 package.json의 "devDependencies"에 추가한다는 것이다.

```bash
$ npm install --production
```
package.json의 "dependencies"에 있는 패키지만 설치한다. 
"devDependencies"에 있는 패키지는 설치하지 않는다.
개발 과정에 필요한 패키지를 제외하고 서비스에 필요한 패키지만 설치한다는 의미다.

### list
```bash
$ npm [-g] list
```
설치된 패키지 목록을 보여준다.

### bin
```bash
$ npm [-g] bin
```
패키지 중에는 실행 파일도 있다. 실행 파일은 일반적으로 PATH 환경 변수에 있는 디렉토리에 설치해야 어디에서나 실행할 수 있다. NPM도 실행 파일은 특정 디렉토리에 심볼릭 링크를 생성하는데 그 디렉토리를 확인할 때 사용하는 명령이다.

로컬로 설치된 실행 파일도 한 곳에 모아놓는데 PATH 환경 변수에는 없기 때문에 쉘에서 바로 실행은 되지 않는다. 그렇지만 npm run을 통해서는 실행된다.

### docs
```bash
$ npm docs <package>
```
지정 package에 대한 웹 페이지로 안내한다.

### run
```bash
$ npm run <command>
```
package.json의 "scripts"에 있는 명령을 지정해서 실행한다. 개발 과정에서 자주 쓰는 명령을 등록해서 사용하면 유용하다. 
