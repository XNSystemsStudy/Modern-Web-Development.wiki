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
