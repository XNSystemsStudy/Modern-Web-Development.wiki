# 특징
## JavaScript와 호환
* CoffeeScript와 같은 별도의 문법이 아니라 기존의 JavaScript와 동일 문법을 사용한다. JavaScript의 super set이다.

## Type annotation
* 변수, 함수의 인자, 리턴값 등에 명확한 타입 지정이 가능하다.
* 타입 불일치로 인한 문제를 런타임이 아닌 컴파일 타임에 미리 발견할 수 있다.
* 자동 완성과 같은 도구의 지원을 받을 수 있다. 
* 함수에 대한 문서화가 상당 부분 필요 없어진다.

## 최신 EcmaScript 기능 지원
* ES3, ES2016, ES2017 등의 다양한 JavaScript 버전에 맞는 코드로 컴파일 가능하다.
* class, arrow function, module 등의 최신 문법 사용이 가능핟.

## 자동화 도구 이용 가능
* 자동 완성 등의 기능을 에디터에서 사용할 수 있다.
* 리팩토링이 쉬어 진다.

# 에디터
## Visual Studio Code
MicroSoft에서 제공하며 [electron](http://electron.atom.io)을 이용해서 만들었다. 별도의 플러그인 설치없이 TypeScript에 대해 지원하며 주요 OS를 모두 지원한다. 
Node에 대한 디버깅도 지원하다.

### typescript 버전 맞추기
다음의 3가지 버전의 typescript가 존재할 수 있다.

1. Code에 포함된 built-in 버전
2. 프로젝트에 로컬로 설치된 project 버전
3. 전역으로 설치된 global 버전

위의 버전이 서로 맞지 않을 경우에 잠재적인 문제가 발생할 수 있어서 관련 경고를 보는 경우가 있다. 이런 경고를 피하고 잠재적인 문제를 없애는 방법은 project 버전에 typescript를 설치하고 이 버전을 Code가 사용하게 하는 것이다.
Code의 설정으로 가능하다. 

다음 절차를 따른다.

1. Command Palette(F1 혹은 Shift+Cmd+P)에서 user를 입력해서 '사용자 설정 열기'를 선택한다.
2. 다음과 같이 설정을 추가한다.

    `"typescript.tsdk": "./node_modules/typescript/lib"`

3. 로컬 버전에 typescript가 없을 경우에는 설치한다.

    `$ npm install typescript --save-dev`

자세한 설명은 [공식 사이트](https://code.visualstudio.com/docs/languages/typescript#_using-newer-typescript-versions)를 참고한다.
