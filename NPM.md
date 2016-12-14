# NPM (Node Package Manager)

## 주요 명령

### init
```bash
$ npm init
```
현재 디렉토리에 package.json 파일을 만든다. 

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
개발 과정에 필요한 패키지를 제외하고 서비스에 필요한 패키지만 설치한다는 의미가 된다.




### bin