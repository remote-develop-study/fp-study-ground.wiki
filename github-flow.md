![Github Flow](https://github.com/remote-develop-study/fp-study-ground/blob/master/fp-study-github-flow.png)

---

## 초기화 방법

### 개인 정보 (충분히 이해하고 인지한 경우 자유롭게 설정)
`username`: 본인의 깃헙 접속 후 URL의 **github.com/`username`**  <== **뒷 부분 쿼리 확인**

`email`: <https://github.com/settings/profile>에 설정된 `Public email`

### 저장소 정보 (오타 없어야합니다)
`upstream` 저장소: <https://github.com/remote-develop-study/fp-study-ground>

`origin` 저장소: <https://github.com/자신의username/fp-study-ground>


### 1. 오거나이저의 저장소를 자신의 계정으로 저장소로 `Fork`
`upstream` 저장소 URL: <https://github.com/remote-develop-study/fp-study-ground>

=> 자신의 계정에 저장소 복사됨
`origin` 저장소 <https://github.com/자신의username/fp-study-ground>

### 2. 자신의 계정 저장소를 작업 PC 또는 랩탑 로컬로 `git clone`
```bash
$ git clone https://github.com/자신의username/fp-study-ground
```

### 3. 저장소 계정 정보 초기화 ([참고](https://git-scm.com/book/ko/v1/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EC%B5%9C%EC%B4%88-%EC%84%A4%EC%A0%95))
```bash
$ git config user.name "자신의username" 입력
$ git config user.email Public-email 입력
```

=> 제대로된 정보 입력되었는지 확인
```bash
$ git config user.name
$ git config user.email
```

### 4. upstream 저장소 등록
```bash
$ git remote add upstream https://github.com/remote-develop-study/fp-study-ground
```

=> 제대로된 정보 입력되었는지 확인
```bash
$ git remote -v
```

=> 정상 결과
```bash
origin  https://github.com/자신의username/fp-study-ground.git (fetch)
origin  https://github.com/자신의username/fp-study-ground.git (push)
upstream        https://github.com/remote-develop-study/fp-study-ground (fetch)
upstream        https://github.com/remote-develop-study/fp-study-ground (push)
```

### 5. 브랜치 생성
```bash
// 브랜치 변경과 생성을 동시에함 (local)
$ git checkout -b 자신의username 
// 생성된 브랜치를 자신의 저장소에 반영 (origin)
$ git push --set-upstream origin 자신의username
// 생성된 브랜치를 오거나이저 저장소에 반영 (upstream)
$ git push --set-upstream upstream 자신의username
```

---

## Pull
```bash
$ git pull upstream master
```

----

## Push

origin 브랜치에 푸시하는 과정은 TS 스터디와 동일합니다
``` bash
// git add & git commit 완료 후
$ git push origin 자신의닉네임
```

---

## Merge Request

1. 브라우저를 통해 저장소 접속 (origin 또는 upstream 상관없음)

2. `Compare & pull request` 클릭

3. base `자신의 브랜치` <= compare `자신의 브랜치` 선택 
>절대 master 브랜치는 건드리지 않습니다 (본인이 출제할 경우에만 가능)

4. 필히 `diff`(변경사항) 확인 잘못된 코드 입력이 있는지 확인하기 위함

5. pull request `제목`과 `내용` 작성  
필요에 따라 `Reviewers`와 `Assigners`를 설정해서 코드리뷰가 가능합니다(기본적으로는 셀프 수락 가능)  
`Labels`은 상황에 맞게 넣어주세요

>**필수사항: 제목, 내용, Labels**

=> `Create pull request` 클릭

---
## 도움되는 참고 자료
<https://milooy.wordpress.com/2017/06/21/working-together-with-github-tutorial>

<https://wayhome25.github.io/git/2017/07/08/git-first-pull-request-story>

<https://steemit.com/github/@nadongguri/github-repository-push-pull-request>