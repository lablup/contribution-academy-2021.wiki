# [Backend.AI](http://Backend.AI) 기여하기-문서화

## Task 1. [Backend.AI](http://Backend.AI) Documentation 내용 업데이트 및 국문 번역추가

현재 [Backend.AI API Documentation](https://docs.backend.ai/en/latest/)은  20.09 를 마지막으로 버전 릴리즈에 대한 내용이 아직 업데이트 전이며, 모든 버전은 **영문**으로만 제공하고 있습니다.   
따라서 다음과 같은 하위 작업으로 문서화 작업에 기여하실 수 있습니다.

> 📌  참고: 각 Sub task는 독립적으로 진행할 수 있으나, 가급적 순서대로 진행하는 것을 권장합니다.
> 
1. 21.03 (21.09 릴리즈 시 21.09도 함께)에 대한 문서화 작업
    - 21.03의 릴리즈 노트([링크🔗](https://github.com/lablup/backend.ai/releases/tag/21.03.0))를 참고하여 Documentation 작성하기
        - 작성 방법에 대한 안내는 backend.ai 메타 저장소의 README([링크 🔗](https://github.com/lablup/backend.ai/tree/main/docs))를 참고해주세요.
    - WSL2 설치 과정에 대한 섹션 추가*
        - 단, 이경우는 WSL2 에 [Backend.AI](http://Backend.AI) 설치를 직접 완료한 경우에만 작성하기
2. 기존 릴리즈 된 버전에 대한 국문 번역 완료하기
    - 국문번역에 해당하는 PR merge 완료하기 ([backend.ai#274](https://github.com/lablup/backend.ai/pull/274))
        - 국문 번역 안된 부분 모두 찾아서 PR에 커밋 올리기 ([링크 🔗](https://github.com/lablup/backend.ai/tree/main/docs/locales/ko_KR/LC_MESSAGES))
        - 컨트리뷰션아카데미 GitHub 저장소 Wiki > Challengers:2주차 참고하기 ([링크 🔗](https://github.com/lablup/contribution-academy-2021/wiki/Challengers:2%EC%A3%BC%EC%B0%A8))
        - (중요) 기술 용어의 통일*
            - 차후 논의를 통해 일원화 후 진행 예정

## Task 2. [Backend.AI](http://Backend.AI) WebUI 톤앤매너 설정 및 메시지 업데이트

[Backend.AI](http://Backend.AI) WebUI는 현재 **영어를 기본 언어**로 하여 한국어, 영어, 러시아어, 프랑스어, 몽골어, 인도네시아어를 지원하고 있습니다.   
이 때, 기본언어인 영어와 한국어에 한해 톤 앤 매너를 정해서, Backend.AI를 접하는 사용자가 편안함을 느끼고, 특정 상황에 대해 보다 더 쉽게 이해할 수 있게 도울 수 있습니다. 톤 앤 매너는 우선 RiDi 디자인 시스템의 텍스트 작성 원칙([링크🔗](https://ridi.design/writings/#ui-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1-%EA%B8%B0%EB%B3%B8-%EC%9B%90%EC%B9%99))을 지향하되, Backend.AI 특성상 약간의 커스터마이징이 수반될 수 있습니다.
다음과 같은 하위 작업들을 진행해주시면 됩니다.

> 📌  참고: 각 Sub task는 독립적으로 진행할 수 있으나, 가급적 순서대로 진행하는 것을 권장합니다.
> 
1. WebUI 자체 메시지 수정 (국문만)
    - 기본 언어인 영어에 대응하는 한국어 메시지를 위의 톤 앤 매너에 맞게 수정하기
    - (중요) 기술 용어의 통일*
    - 독자 수준(최소): 개발 지식이 전무한 연구자*
    - 참고링크: [`backend.ai-webui/resources/i18n/ko.json`](https://github.com/lablup/backend.ai-webui/blob/main/resources/i18n/ko.json)
2. WebUI User Guide Documentation 메시지 수정 (국문만)
    - 기본 언어인 영어에 대응하는 사용자 가이드를 위의 톤 앤 매너에 맞게 수정하기
    - (중요) 기술 용어의 통일*
    - 독자 수준(최소): 주니어 개발자, 또는 개발지식이 약간 있는 연구자
    - 참고링크: [`backend.ai-docs-webui`](https://github.com/lablup/backend.ai-docs-webui)