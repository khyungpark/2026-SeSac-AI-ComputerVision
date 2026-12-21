## Day 01. Git-GitHub 기초 및 버전 관리

### 오늘 배운 내용

- **버전 관리**: 파일이 바뀐 과정을 시점별로 기록하고, 필요하면 예전 시점으로 되돌릴 수 있게 하는 것
  - 여러 사람이 같은 파일을 함께 작업해도 헷갈리지 않게 하려고 필요함
- **개발 환경 준비**: Git 설치, GitHub 가입(2단계 인증), VS Code 설치
- **터미널 기본 명령어**
  - `pwd`: 현재 위치 확인
  - `ls`: 폴더 내용 보기 (`ls -a`는 숨김 파일까지)
  - `cd`: 폴더 이동 (`cd ..`는 상위 폴더로, `cd ~`는 홈 폴더로)
  - `mkdir`: 새 폴더 만들기
- **Git 초기 설정**: `git config --global user.name / user.email` (GitHub 가입 이메일과 같게 설정)
- **저장소 만들기**: `git init` → 숨김 폴더 `.git`에 모든 기록이 보관됨
- **Git의 3개 영역**: 작업 폴더 → (`git add`) → 스테이징 영역 → (`git commit`) → 저장소
- **이력 확인**: `git status`, `git log --oneline`, `git diff`
- **좋은 커밋 습관**: 의미 있는 변경 하나마다 커밋하고, "유형: 내용" 형식으로 작성 (feat, fix, docs 등)
- **되돌리기 명령어**
  - `git restore 파일명`: 수정 취소
  - `git restore --staged 파일명`: add 취소
  - `git commit --amend -m "메시지"`: 마지막 커밋 메시지 수정
  - `git reset --soft HEAD~1`: 마지막 커밋 취소 (변경 내용은 유지)
  - `git revert 커밋번호`: 특정 커밋 취소
- **.gitignore**: Git이 무시할 파일 목록 (민감 정보, API 키, 데이터·모델 파일 등)
- **원격 저장소 연결**: `git remote add origin 주소` (origin = GitHub 주소의 별명)
- **GitHub와 주고받기**: `git push origin main` / `git clone 주소` / `git pull origin main`

### 핵심 개념

- **Git**: 내 컴퓨터(로컬)에서 작업 폴더와 파일의 변경 기록을 관리하는 프로그램 (📷 카메라)
- **GitHub**: Git 기록을 온라인에 올려 저장·공유하고, 언제 어디서든 작업할 수 있게 해 주는 웹사이트 (☁️ 클라우드 앨범)
- **git add**: 다음 커밋에 넣을 변경 사항을 골라 담는 것 (스테이징)
- **git commit**: 담아 둔 변경 사항을 하나의 버전(스냅샷)으로 내 컴퓨터에 기록하는 것
- **파일 상태**: Untracked(새 파일) → Staged(add 후) → Unmodified(commit 후) → Modified(수정 후)
- **커밋 메시지는 필수**: 메시지 없이는 커밋이 되지 않음 (빈 메시지면 커밋이 취소됨)
  - 나중에 `git log`로 되돌릴 시점을 찾을 때 메시지만 보고 판단하므로, "무엇을 바꿨는지" 한 줄이라도 꼭 적기
  - 좋은 메시지 규칙: ① 무엇을 했는지 구체적으로 ("수정"이 아니라 "무엇을 수정") ② 짧게 한 줄로 (50자 이내) ③ 6개월 뒤의 나나 처음 보는 팀원도 이해할 수 있게
- **커밋 해시**: 커밋마다 붙는 고유번호 (보통 앞 7자리만 씀)
- **.gitignore**: 올리면 안 되는 파일을 미리 약속해 두는 목록
  - 아직 Git이 모르는 파일에만 효과가 있으므로 저장소를 만들자마자 작성
  - 원칙: 코드·문서는 GitHub에, 데이터·모델은 `data/`, `models/`에 두고 `.gitignore`로 제외
- **git push**: 내 컴퓨터에 쌓인 커밋을 GitHub에 올리는 것 (커밋하지 않은 변경은 안 올라감)
- **git clone**: GitHub 저장소를 기록·연결까지 통째로 내 컴퓨터에 복사하는 것
- **git pull**: GitHub의 최신 커밋을 내 컴퓨터로 가져와 반영하는 것
  - `git fetch`: 최신 커밋 정보를 가져오기만 하고 파일에는 반영하지 않음
  - `git pull`: 최신 커밋을 가져오면서 파일에도 반영함
- **습관**: 작업 시작 전에 pull, push 전에도 pull
  - GitHub에 내가 아직 받지 않은 커밋이 있는데 pull 없이 push하면 push가 거절됨

### 실습 내용

- 터미널로 `sesac/git-practice` 수업용 폴더 만들기
- `about-me.md` 파일을 만들고 조금씩 고치면서 커밋 5개 쌓기
- `git diff`로 두 커밋 사이의 변경 내용 비교하기
- `.gitignore`로 올리면 안 되는 파일(private-memo.txt, data/, *.env) 숨기기
- `git-practice` 저장소를 GitHub에 push
- 강사님이 알려 주신 수업 저장소(https://github.com/unz353nxr/2026-SeSAC-AI-ComputerVision)에 접속해 clone, pull, push 실습
  - 앞으로 이 저장소에 교육 과제, 실습, 요약을 매일 올릴 예정
  - 저장소를 로컬에 clone → README.md에 "앞으로 수업 후 나의 모습" 작성 → 커밋 메시지 "Growth Log Before 수정"으로 commit → GitHub에 다시 push
- GitHub 웹에서 수정한 내용을 pull로 받아오기

### 새롭게 알게 된 점

- Git은 로컬 폴더와 파일 관리, GitHub는 온라인 공유·저장이라는 차이가 있다
- 로컬에서 Git으로 먼저 관리하고, GitHub에는 그다음에 올린다는 순서를 체계적으로 알게 됨
  - 이전 AI 수업에서 GitHub를 버전 관리·공유 도구로 알고 필요한 파일과 정보를 찾아본 적은 있었음
- 커밋을 쌓아 보면서 add → commit → push의 흐름을 이해함
- 커밋 해시와 `git diff`는 상황에 따라 유용한 명령어
- 작업 중간중간 `git status`로 상태를 확인하는 습관이 중요함
- 공개 저장소는 전 세계에 공유되고 봇이 정보를 빠르게 수집하므로 민감 정보는 절대 올리면 안 됨
  - 파일을 지워도 과거 커밋에 남아 있으므로, 처음부터 커밋하지 않는 것이 유일하게 확실한 방법
- VS Code의 Explorer와 터미널 위치는 별개라서, 터미널에서는 `cd`로 직접 이동해야 함
- 수정한 파일을 저장(Ctrl/⌘ + S)하지 않으면 Git이 변경 사항을 인식하지 못해서, `git add`, `git commit` 등을 해도 반영되지 않음
- `git add` 때 뜬 `LF will be replaced by CRLF` 메시지는 오류가 아니라 경고라서 무시해도 됨
  - Windows는 줄바꿈으로 CRLF, Mac·Linux·GitHub는 LF를 씀
  - Git 설치 때 고른 "Checkout Windows-style, commit Unix-style" 설정에 따라 Git이 줄바꿈을 자동으로 바꿔 주면서 알려 주는 것
- 혼자 했으면 AI에게 물어 가며 오래 걸렸을 텐데, 쉽게 설명되어 있어 금방 할 수 있었고 반복할수록 점점 익숙해짐

### 어려웠던 점

- 터미널에서 폴더를 찾아가는 명령어(`cd` 등)와 VS Code 사용법이 익숙하지 않았음
- Git 설치는 쉬웠지만, GitHub 최초 인증 과정에서 헤맸음
  - 이전에 Claude Code를 써 본 경험이 조금 도움이 됨
- clone 후 VS Code Explorer에서 폴더만 열면 되는 줄 알았는데, 터미널에서도 `cd`로 해당 폴더에 이동해야 한다는 것을 몰라서 고생함
- `.gitignore`가 이미 커밋된 파일에는 소용없다는 의미를 이해하기까지 어려웠음
  - `.gitignore`는 아직 Git이 추적하지 않는 파일만 무시하므로, 이미 커밋된 파일은 나중에 추가해도 계속 추적됨
  - 추적을 멈춰도(`git rm --cached`) 과거 커밋에는 남고, push까지 했다면 GitHub 히스토리에서 누구나 볼 수 있음
  - 그래서 `.gitignore`는 첫 커밋 전에 만들어 두어야 한다는 것을 알게 됨

### 추가로 공부할 내용

- 희주 강사님 말씀: 예습보다 복습이 중요하다 → 수업 후 복습 습관 들이기
- 터미널 명령어에 익숙해지기 (매일 써 보기)
- 되돌리기 명령어 실습 (복습 시간에 직접 해 보기)
- VS Code 확장 Git Graph로 커밋 기록을 그림으로 확인해 보기 (시간 관계상 생략)
