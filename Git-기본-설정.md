### 전역 유저 이름 및 이메일 설정
```bash
$ git config --global user.name [유저 이름]
$ git config --global user.email [유저 이메일]
```
<br>

### 윈도우즈 개행문자 통일
```bash
$ git config --global core.autocrlf true
```

<br>

### 파일 내부에 여러종류의 개행문자가 혼재해 있을경우 의도적인 것으로 판단해서 core.autocrlf설정에 의해서 변환을 수행하지 않도록 하는 설정
```bash
$ git config --global core.safecrlf false
```
<br>

### vscode에서 git diff 사용할 수 있도록 추가 설정하기
```bash
$ git config --global core.editor "code --wait"
```
<br>

### 깃 설정 확인
```bash
$ cat ~/.gitconfig
```

---

### 깃 단축기 설정 (.gitconfig)
```bash
[alias]
	last = log -1
	cf = config
	cfg = config --global
	ci = commit
	co = checkout
	br = branch
	st = status
	sts = status -s
	sh = show
	sw = switch

	lg = log
	lg1 = log --oneline
	lgg = log --graph
	lgg1 = log --graph --oneline
	lga = log --all
	lg1a = log --oneline --all
	lgga = log --graph --all
	lgg1a = lgg1 --all
```