## Git 

#### VCS (Version Control System)
버전 관리 시스템은 파일 변화를 시간에 따라 기록했다가 나중에 특정 시점의 버전을 다시 꺼내올 수 있는 시스템이다.

* local VCS

![local VCS](https://git-scm.com/book/en/v2/book/01-introduction/images/local.png)


* centralized VCS

![central VCS](https://git-scm.com/book/en/v2/book/01-introduction/images/centralized.png)

* distributed VCS

![division VCS](https://git-scm.com/book/en/v2/book/01-introduction/images/distributed.png)


#### git 상태

* Committed 
데이터가 로컬 디비에 안전하게 저장됨
* Modified 
수정한 파일이 로컬 디비에 커밋하지 않음
* Staged
현재 수정한 파일을 곧 커밋할 것이라고 표시한 상태

##### 디렉토리

* Git directory
git이 프로젝트의 메타데이터와 객체 데이터베이스를 저장하는 곳. 다른 컴퓨터에 있는 저장소를 Clone할때 git 디렉토리가 생성된다.

* Working directory 
프로젝트의 특정 버전을 Checkout한 것이다. Git 디렉토리는 지금 작업하는 디스크에 있고 그 디렉토리 안에 압축된 데이터베이스에서 파일을 가져와서 워킹 디렉토리르 만든다.

* Staging Area 
Git directory 에 있다. 단순한 파일이고 곧 커밋할 파일에 대한 정보를 저장한다. 

1. 워킹 디렉토리에서 파일을 수정한다.
2. Staging Area에 파일을 Stage 해서 커밋할 스냅샷을 만든다.
3. Staging Area에 있는 파일을 커밋해서 Git 디렉토리에 영구적인 스냅샷으로 저장한다. 

![워킹디렉토리, staging area, .git directory](https://git-scm.com/book/en/v2/book/01-introduction/images/areas.png)




#### git install 
* linux
  * fedora
```
  $ yum install git-core
```
  * ubuntu 
```
 $ apt-get install git
```

* MAC 
```
$ sudo port install git-core +svn +doc +bash_completion +gitweb
```

* Windows
  * https://git-for-windows.github.io/

* [git install site](https://git-scm.com/book/ko/v1/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EC%84%A4%EC%B9%98)


#### git 기본 명령어




#### git client
* https://www.sourcetreeapp.com/download/


* 참고
  * [git 기초](https://git-scm.com/book/ko/v2)
  * [git 간편 안내서](https://rogerdudler.github.io/git-guide/index.ko.html)
  * [누구나 쉽게 이해하는 git](https://backlogtool.com/git-guide/kr/)
  * [try git](https://try.github.io/levels/1/challenges/1)