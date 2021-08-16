## 3주차: 프로젝트 내부구조 학습 및 멘티 별 개인 주제 확정

### 수행 기간: 8/16/2021 ~ 8/22/2021

### 내용:
> **목차** <br/>
> 1. [코스 3 수행하기](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:3%EC%A3%BC%EC%B0%A8#1-%EC%BD%94%EC%8A%A4-3-%EC%88%98%ED%96%89%ED%95%98%EA%B8%B0)
> 2. [`backend.ai-webui` 설치하기](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:3%EC%A3%BC%EC%B0%A8#2-backendai-webui-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)
> 3. [나만의 문장(한 문장)으로 각 컴포넌트 설명해보기](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:3%EC%A3%BC%EC%B0%A8#3-%EB%82%98%EB%A7%8C%EC%9D%98-%EB%AC%B8%EC%9E%A5%EC%9C%BC%EB%A1%9C-%EA%B0%81-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%84%A4%EB%AA%85%ED%95%B4%EB%B3%B4%EA%B8%B0)


#### 1. 코스 3 수행하기
[Wiki > Course 3:개발 환경 설정하기](https://github.com/lablup/contribution-academy-2021/wiki/Course-3:-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0) 를 참고해서 코스 3을 완료해주세요.   
(참고 자료: [How to execute Backend.AI at your local machine in the right way](https://github.com/lablup/contribution-academy-2021/discussions/52))

#### 2. `backend.ai-webui` 설치하기
Backend.AI WebUI는 코스 3과 별도로 설치해야 하는 저장소입니다.   
[`lizable/backend.ai-webui`](https://github.com/lizable/backend.ai-webui) 저장소를 fork해서 README에 따라 설치를 완료해주세요.   
(⛔️ 주의: `lablup/backend.ai-webui` 를 fork 하시면 안됩니다! 🙅 🙅‍♀️ )   
`backend.ai-webui` 를 제대로 실행하기 위해서는 총 세 개의 프로세스가 실행되어야 합니다.   
이 부분 역시 README에서 확인할 수 있습니다.   


#### 3. 나만의 문장으로 각 컴포넌트 설명해보기
Backend.AI 는 여러가지 컴포넌트가 상호작용하면서 돌아가도록 구현되어 있습니다.   
때문에 이슈를 진행할 때에 어디서부터 어떤 부분을 수정하거나, 추가해야 하는 지 알기 위해서는 각 컴포넌트의 역할에 대한 이해가 필요합니다.   
아래의 컴포넌트에 대해서 설명해주시면 됩니다.   
- [`backend.ai-agent` (Agent)](https://github.com/lablup/backend.ai-agent)
- [`backend.ai-common` (Common)](https://github.com/lablup/backend.ai-common)
- [`backend.ai-client-py` (Client SDK for Python)](https://github.com/lablup/backend.ai-client-py)
- [`backend.ai-kernels` (Kernels)](https://github.com/lablup/backend.ai-kernels)
- [`backend.ai-manager` (Manager)](https://github.com/lablup/backend.ai-manager)
- [`backend.ai-storage-proxy` (Storage Proxy)](https://github.com/lablup/backend.ai-storage-proxy)
- [`backend.ai-webserver` (Web Server)](https://github.com/lablup/backend.ai-webserver)
- [`backend.ai-webui` (Web UI & Desktop App)](https://github.com/lablup/backend.ai-webui).  
단, 컴포넌트 수가 꽤 많기 때문에 혼자서 모든 컴포넌트 코드를 뜯어보기는 어려울 수 있으므로, 팀원들과 나누어 조사를 진행하시면 됩니다.   
**미션: 팀 별로 다음 컴포넌트에 대해 조사하고, 한 문장으로 각 컴포넌트의 역할을 적어서 Discussions에 올려주세요.**   
Discussions에는 팀장이 쓰레드를 올리고 팀원이 자기가 할당 받아 조사한 컴포넌트 역할을 한 문장으로 적어주시면 됩니다.   