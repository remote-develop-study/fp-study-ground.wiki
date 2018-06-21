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
upstream 저장소 URL: <https://github.com/remote-develop-study/fp-study-ground>

=> 자신의 계정에 저장소 복사됨
origin 저장소 <https://github.com/자신의username/fp-study-ground>

### 2. 자신의 계정 저장소 자신의 작업 PC 또는 랩탑 로컬로 `git clone`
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
$ git config user.name
$ git config user.email
```

=> 정상 결과
```bash
origin  https://github.com/자신의username/fp-study-ground.git (fetch)
origin  https://github.com/자신의username/fp-study-ground.git (push)
upstream        https://github.com/remote-develop-study/fp-study-ground (fetch)
upstream        https://github.com/remote-develop-study/fp-study-ground (push)
```

### 5. 브랜치 생성
// TODO

---

## Pull 프로세스
// TODO

----

## Push 프로세스
// TODO