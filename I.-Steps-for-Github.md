### 1. Sign Up Github  
[Github] (https://github.com)

### 2. Install Git  
[Git] (https://git-scm.com)

### 3. Setting Git  
> step1 : git 환경설정 변경 (Mac Terminal or Win cmd)  
* `git config --global user.name "사용자 이름"` #username 변경  
* `git config --global user.email "사용자 이메일 주소"` #usermail 변경    
* `git config --list` #변경 내용 확인  

> step2 : 새로운 터미널 생성  
* `vsCode -> Terminal -> New Terminal`  

> step3 : vsCode -> Github로 파일 업로드  
* `git init` #초기화  
* `git add .` #모든 파일 추가 (특정 파일만 추가하길 원하는 경우, `git add 파일이름.확장자`)  
* `git status` #상태 표시 명령 (추가할 내용 확인)  
* `git commit -m "first commit"` #히스토리 생성  
* `git remote add origin https://github.com/**jworkslab/Python**.git` #연결고리 생성  
* `git remote -v` #연결고리 확인 (선택)
* `git push origin master` #보내기  

> step4 : 내용 수정  
(내용 수정시에는 init(초기화) 필요 없음!)  
* `git add .` #모든 파일 추가 (특정 파일만 추가하길 원하는 경우, `git add 파일이름.확장자`)  
* `git status` #상태 표시 명령 (추가할 내용 확인)  
* `git commit -m "second commit"` #히스토리 생성  
* `git remote add origin https://github.com/**jworkslab/Python**.git` #연결고리 생성  
* `git push origin master` #보내기  

> etc : 에러 수정
* `fatal: Remote origin already exists.`  
: 기존에 연결되어 있는 레파지토리가 다시 새로운 레파지토리에 소스코드를 올리려고 하면 발생되는 에러  
[해결]  
1. `git remote remove origin` #기존에 연결되어 있는 원격저장소 연결 끊기  
2. `git remote add origin https://github.com/**jworkslab/Python**.git` #연결고리 생성  


[ref.doc] (https://investechnews.com/2021/06/14/mac-git-setting)  
[ref.youtube] (https://www.youtube.com/watch?v=lelVripbt2M) #noona
