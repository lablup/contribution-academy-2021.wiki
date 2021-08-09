## 1주차: 환경설정 및 Git/GitHub 을 통한 피드백 및 PR 규칙 익히기   

### 수행 기간: 8/7/2021 ~ 8/11/2021

### 내용: 
> **목차**  
> 1. [GitHub 계정 만들기](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:1%EC%A3%BC%EC%B0%A8#GitHub-%EA%B3%84%EC%A0%95-%EB%A7%8C%EB%93%A4%EA%B8%B0)   
> 2. [로컬 환경에 git 설치하기](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:1%EC%A3%BC%EC%B0%A8#%EB%A1%9C%EC%BB%AC-%ED%99%98%EA%B2%BD%EC%97%90-git-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0--%EC%A3%BC%EC%9D%98-github-desktop-%EC%95%84%EB%8B%98)  
> 3. [lablup/contribution-academy-2021 저장소 fork 하기](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:1%EC%A3%BC%EC%B0%A8#lablupcontribution-academy-2021-%EC%A0%80%EC%9E%A5%EC%86%8C-fork-%ED%95%98%EA%B8%B0)  
> 4. [각 팀 별로 branch 만들고 team-[A/B/C/D]-description.md 파일 추가하고 커밋 올리기](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:1%EC%A3%BC%EC%B0%A8#%EA%B0%81-%ED%8C%80-%EB%B3%84%EB%A1%9C-branch-%EB%A7%8C%EB%93%A4%EA%B3%A0-team-abcd-descriptionmd-%ED%8C%8C%EC%9D%BC-%EC%B6%94%EA%B0%80%ED%95%98%EA%B3%A0-%EC%BB%A4%EB%B0%8B-%EC%98%AC%EB%A6%AC%EA%B8%B0)  
>     * [공통 할 일[필수]](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:1%EC%A3%BC%EC%B0%A8#%EA%B3%B5%ED%86%B5-%ED%95%A0-%EC%9D%BC%ED%95%84%EC%88%98)
>     * [팀장이 할 일](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:1%EC%A3%BC%EC%B0%A8#%ED%8C%80%EC%9E%A5%EC%9D%B4-%ED%95%A0-%EC%9D%BC)
>     * [팀원이 할 일](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:1%EC%A3%BC%EC%B0%A8#%ED%8C%80%EC%9B%90%EC%9D%B4-%ED%95%A0-%EC%9D%BC%EC%9E%A0%EA%B9%90--%ED%8C%80%EC%9E%A5-%EC%A7%80%EC%8B%9C-%ED%9B%84-%EC%A7%84%ED%96%89%ED%95%98%EA%B8%B0)

1. #### GitHub 계정 만들기   

   GitHub 계정이 이미 있으면 Skip, 없으면 [gitHub 홈페이지](https://github.com) 에 들어가서 가장 먼저 보이는 페이지에서   
   계정에 사용할 이메일 주소 입력후 `Sign up for GitHub` 버튼 클릭해서 회원가입 진행

2. #### 로컬 환경에 [git](https://git-scm.com/downloads) 설치하기 (🚨 주의: github desktop 아님!)   

   본인 컴퓨터의 로컬 환경에 해당하는 운영체제(`Windows`, `Mac OS`, `Linux`, ...)에 해당하는 git 설치

   > 🎯 Hint: Mac OS 의 경우 git이 기본으로 설치되어 있습니다. 단, 최신버전으로 설치를 원할 경우 위 링크에서 git 을 설치하시면 됩니다.   

3. #### `lablup/contribution-academy-2021` 저장소 fork 하기   

   1. [lablup/contribution-academy-2021 저장소](https://github.com/lablup/contribution-academy-2021) 방문하기  

   2. 우측 상단의 Fork 버튼 클릭   

      ![fork-step-1](https://i.ibb.co/HzGkBvp/fork-1.png)

   3. Fork 진행 모달에서 본인 계정 선택   

      ![fork-step-2](https://i.ibb.co/drXbD85/fork-2.png)

   4. Fork 진행 중...   

      ![fork-step-3](https://i.ibb.co/SdYwBKq/fork-3.png)

   5. Fork 완료 확인

      > 🚨 주의: 주소가 `본인계정/contribution-academy-2021` 로 끝나야 함!   

      ![fork-step-4](https://i.ibb.co/T8rtDR0/fork-4.png)

> ✋ 잠깐! 여기서 부터 팀 별로 진행해주세요.

4. #### 각 팀 별로 branch 만들고 `team-[A/B/C/D]-description.md` 파일 추가하고 커밋 올리기

   * #### 공통 할 일[**필수**]:

     1. Fork 한 저장소(`본인계정/contribution-academy-2021`)를 ttyd 명령어 입력 쉘에 git clone 명령으로 받기

        > 🚨 주의: 반드시 git clone 다음에 추가되는 저장소가 `본인계정/contribution-academy-2021.git` 로 끝나야 함!   

        ![git-clone-1](https://i.ibb.co/8PsbQ6h/git-clone-1.png)   

     2. 해당 저장소로 현재 작업 디렉토리를 이동하고 다음 명령어로 커밋 Author 설정   

        ![git-clone-2](https://i.ibb.co/rGmYdWM/git-clone-2.png)

        * `git config --local user.name <본인 성명>` 명령어 입력
        * `git config --local user.email <본인 GitHub 계정>` 명령어 입력   
          ![git-clone-3](https://i.ibb.co/YkwDs9x/git-clone-3.png)

     3. `git config --list` 명령어로 커밋 Author 설정이 잘 되었는 지 확인

        > 🚨 주의: `user.name` 또는 `user.email` 값이 없을 경우 바로 위의 명령어 다시 입력해서 등록해야 함!   

        ![git-clone-4](https://i.ibb.co/mNWzRQC/git-clone-4.png)

     4. `git remote -v`로 원격 저장소 확인   

        ![git-remote-1](https://i.ibb.co/8DQhZ8Z/git-remote-add-1.png)

     5. `git remote add upstream https://github.com/lablup/contribution-academy-2021.git` 로   

        `upstream` 이라는 이름을 갖는 원본 원격 저장소 추가   
        ![git-remote-2](https://i.ibb.co/0sdvYvF/git-remote-add-2.png)

     6. `git remote -v`로 방금 설정한 `upstream`이 추가되었는지 확인  

        ![git-remote-3](https://i.ibb.co/cCc1VRp/git-remote-add-3.png)   

   * #### 팀장이 할 일:

     1. 팀 브랜치 만들기 (브랜치 명: feature/team-[A/B/C/D])   

        ![create-branch-1](https://i.ibb.co/Y00FjGp/create-branch-1.png)

        > 🎯 Hint: 브랜치 생성이 완료되면 다음과 같이 브랜치가 목록에 보입니다.   

        ![create-branch-2](https://i.ibb.co/RTrhvQh/create-branch-2.png)  

     2. step 1에서 생성한 브랜치로 이동해 내가 속한 팀의 마크다운 파일(`team-[A/B/C/D]-description.md`) 생성하고 본인 정보 기입하고 커밋 올리기.   

        > 🎯 Hint: 앞에서 생성한 브랜치가 안 보일 경우 `git branch -r`로 확인할 수 있음.   
        >       확인되면 `git checkout <branch명>` 으로 이동

        1. `git status` 로 현재 브랜치 확인하고 파일 생성하고 내 정보 작성하기
           ![git-commit-1](https://i.ibb.co/Q8fM59w/git-commit-1.png)   
           📌 작성 예시:   
           ![git-commit-2](https://i.ibb.co/v4Rx3dm/git-commit-2.png)   
        2. `git status`로 변경 내역 확인하고, `git add .`로 변경 내역 반영 후 `git commit -m <message>`로 커밋 올리기   
           ![git-commit-3](https://i.ibb.co/JmFd5rr/git-commit-3.png)   
           ![git-commit-5](https://i.ibb.co/7bmSM3s/git-commit-5.png)
        3. `git push`로 커밋 내용 원격 저장소(`origin` == `본인계정/contribution-academy-2021`)에 반영
           ![git-commit-6](https://i.ibb.co/RCt7CNR/git-commit-6.png)

     3. step b에서 작성한 commit에 대해 lablup/contribution-academy-2021으로 풀 리퀘스트(Pull Request) 생성하기.  

        1. 노란색 섹션 안에 있는 초록색 `Pull Request` 버튼 클릭하기   
           ![git-pull-request-1](https://i.ibb.co/fNcPWgk/git-pull-request-1.png)   
           🚨 HELP! pull request 섹션이 안 보여요: 이 경우 다음 방법으로 Pull Request를 새로 만들 수 있습니다.   
              아래 이미지를 참고해서 Pull Request 를 생성하기 바랍니다.   
           ![git-pull-request-manually-1](https://i.ibb.co/JRYsGg1/git-pull-request-3.png)   
           ![git-pull-request-manually-2](https://i.ibb.co/KyLQXwW/git-pull-request-4.png)   
        2. Pull Request description에 해당하는 내용 채우고 `Create pull request` 클릭해서 PR 생성 완료   
           이 때, 각 항목에 필요한 내용을 채웁니다.    
           (참고: 이번 PR에서 스크린샷은 필수 아님!)   
           ![git-pull-request-2](https://i.ibb.co/jfkdb7D/git-pull-request-2.png)   
        3. Discussions에 알리기   
           ![git-discussion-1](https://i.ibb.co/BKY8pww/git-discussion-1.png)   
           ![git-discussion-2](https://i.ibb.co/KsFxM3P/git-discussion-2.png)   

     4. 브랜치가 머지되면 팀원에게 `upstream` 브랜치를 `git fetch` 명령어로 가져와서 본인 내역 변경하고 PR 날리도록 안내

     5. 모든 팀원 작업이 완료되면 Discussions에 멘토 멘션 걸어서(`@`추가하고 `lizable`추가) 알리기

   * #### 팀원이 할 일[잠깐 ✋! 팀장 지시 후 진행하기]

     1. `git fetch upstream` 명령어로 변경 내역 가져오고, `git checkout main`으로 현재 작업 브랜치를 main으로 변경 후,   

        `git merge upstream/main` 명령어로 현재 fork된 로컬 저장소에 `upstream` 원격 저장소의 main 브랜치 내역 반영   
        ![git-fetch-merge-1](https://i.ibb.co/CnfX9T3/git-fetch-merge-1.png)   

     2. `git push`로 로컬 저장소 변경 내역을 원격 저장소(`origin` == `본인계정/contribution-academy-2021`)에 반영   

        ![git-fetch-merge-2](https://i.ibb.co/SsPNg5z/git-fetch-merge-2.png)   

     3. description 마크다운 파일에 내 정보 추가하기   

        `team-[A/B/C/D]-description.md` 파일에 다음 양식으로 작성

        > 이름: <본인 성명>
        > 관심 컴포넌트: 관심있는 backend.ai 저장소 기입(아래 목록에서 참고)   
        >
        > - [backend.ai-manager](https://github.com/lablup/backend.ai-manager)
        > - [backend.ai-agent](https://github.com/lablup/backend.ai-agent)
        > - [backend.ai-client-py](https://github.com/lablup/backend.ai-client-py)
        > - [backend.ai-common](https://github.com/lablup/backend.ai-common)
        > - [backend.ai-storage-proxy](https://github.com/lablup/backend.ai-storage-proxy)
        > - [backend.ai-kernels](https://github.com/lablup/backend.ai-kernels)
        > - [backend.ai-webui](https://github.com/lablup/backend.ai-webui)
        > - [backend.ai-webserver](https://github.com/lablup/backend.ai-webserver)
        > - [backend.ai-docs](https://github.com/lablup/backend.ai-docs)
        > - [backend.ai-docs-webui](https://github.com/lablup/backend.ai-docs-webui)   

        📌 작성 예시   
        ![git-commit-2](https://i.ibb.co/v4Rx3dm/git-commit-2.png)

     4. 작업 완료 후 PR 올리기   

        **팀장이 할 일-c 단계** 참고   

### 포함 코스:

* [코스 1. Backend.AI 사용해보기](https://github.com/lablup/contribution-academy-2021/wiki/Course-1:-Backend.AI-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0)
* [코스 2. 프로젝트 기본 코딩 가이드 숙지하기](https://github.com/lablup/contribution-academy-2021/wiki/Course-2:-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B8%B0%EB%B3%B8-%EC%BD%94%EB%94%A9-%EA%B0%80%EC%9D%B4%EB%93%9C-%EC%88%99%EC%A7%80%ED%95%98%EA%B8%B0)