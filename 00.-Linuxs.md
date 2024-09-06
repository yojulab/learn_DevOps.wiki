### 주요 명령어
1. **`ls`**: 디렉터리의 파일과 폴더 목록을 출력합니다.
```bash
# 현재 디렉터리의 파일과 폴더 목록 보기
ls

# 모든 파일(숨김 파일 포함)과 자세한 정보(권한, 소유자, 크기 등) 보기
ls -la
```
### 2. **`pwd`: 현재 경로 확인**

```bash
pwd
```

- 현재 작업 중인 디렉토리의 절대 경로를 확인.


3. **`cd`**: 현재 작업 디렉터리를 변경합니다.
```bash
# 홈 디렉터리로 이동
cd ~

# 상위 디렉터리로 이동
cd ..

# 특정 디렉터리로 이동
cd /usr/local/bin
```

### 4. **`mkdir`: 디렉토리 생성**

```bash
mkdir new_directory
```

- 새로운 디렉토리를 생성하려면 `mkdir` 명령어를 사용.

### 5. **`cat`: 파일 내용 출력**

```bash
cat file.txt
```

- 파일의 내용을 출력하려면 `cat` 명령어를 사용.

### 6. **`cp`: 파일 복사**

```bash
cp file.txt /path/to/destination
```

- 파일을 다른 위치로 복사하려면 `cp` 명령어를 사용.

```bash
cp -r dir/ /path/to/destination
```

- 디렉토리를 복사하려면 `-r` 옵션을 사용.

### 7. **`mv`: 파일 이동 또는 이름 변경**

```bash
mv file.txt /path/to/destination
```

- 파일을 이동하려면 `mv` 명령어를 사용.

```bash
mv old_name.txt new_name.txt
```

- 파일의 이름을 변경하려면 `mv` 명령어를 사용.


### 시스템 관리 명령어
1. **`sudo`**: 관리자 권한으로 명령을 실행합니다.
```bash
# 관리자 권한으로 패키지 설치
sudo apt install git

# 시스템 파일 수정 (관리자 권한이 필요)
sudo nano /etc/hosts
```
2. **`apt`**: 패키지 설치, 업데이트, 삭제 등 패키지 관리를 수행합니다.
```bash
# 패키지 목록 업데이트
sudo apt update

# 패키지 설치
sudo apt install vim

# 패키지 삭제
sudo apt remove vim
```
### 주요 편집기 : nano, vim, emacs
1. nano
```bash
# 파일 생성 및 열기:
   nano example.txt

# 파일에 텍스트 입력:
   This is a test file.
   Nano is easy to use!

# 파일 저장: Ctrl + O, Enter를 눌러 `example.txt`로 저장.

# Nano 종료:Ctrl + X

# 파일 내용 확인
   cat example.txt
   This is a test file.
   Nano is easy to use!
```
2. vim
```bash
# 파일 생성 및 열기:
vim example.txt
```

```bash
# 입력 모드 진입 (편집 모드):
i
```

```bash
# 파일에 텍스트 입력:
This is a test file.
Vim is powerful!
```

```bash
# 입력 모드 종료 (명령 모드로 복귀):
Esc
```

```bash
# 파일 저장 및 종료:
:wq
```

```bash
# 파일 내용 확인:
cat example.txt
This is a test file.
Vim is powerful!
```

3. emacs
```bash
# 파일 생성 및 열기:
emacs example.txt
```

```bash
# 파일에 텍스트 입력:
This is a test file.
Emacs is versatile!
```

```bash
# 파일 저장: 
Ctrl + X, Ctrl + S
```

```bash
# Emacs 종료:
Ctrl + X, Ctrl + C
```

```bash
# 파일 내용 확인:
cat example.txt
This is a test file.
Emacs is versatile!
```
