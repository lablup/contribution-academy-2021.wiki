Backend.AI 는 Python AsyncIO, Docker 및 Go 언어로 구성된 코어부터, node.js 및 WebComponent 등 다양한 기술에 기반을 둔 복잡한 분산처리 프레임워크입니다.   
하지만 사용은 (아마도) 그렇게 어렵지 않습니다. 일단 Backend.AI 의 클라우드 버전을 이용해 간단한 머신 러닝 코드를 돌려보며, 역할 및 동작을 이해합시다.

관련 링크🔗 -[LINK](https://www.youtube.com/playlist?list=PLYkiFpaI5DIJNwFbUCvtwlDg3R1Q9A2D4)

### 내용 :
> **목차**   
> 1. [Backend.AI Cloud 가입](https://github.com/lablup/contribution-academy-2021/wiki/Course-1:-Backend.AI-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0#1-backendai-cloud-%EA%B0%80%EC%9E%85)
> 2. [Backend.AI Cloud 로그인](https://github.com/lablup/contribution-academy-2021/wiki/Course-1:-Backend.AI-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0#2-backendai-cloud-%EB%A1%9C%EA%B7%B8%EC%9D%B8)
> 3. [Tensorflow 라이브러리를 사용하여 Fashion MNIST model 돌려보기](https://github.com/lablup/contribution-academy-2021/wiki/Course-1:-Backend.AI-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0#3-tensorflow-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-fashion-mnist-model-%EB%8F%8C%EB%A0%A4%EB%B3%B4%EA%B8%B0)
> 4. [결과 화면 출력](https://github.com/lablup/contribution-academy-2021/wiki/Course-1:-Backend.AI-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0#4-%EA%B2%B0%EA%B3%BC-%ED%99%94%EB%A9%B4-%EC%B6%9C%EB%A0%A5)


#### 1. Backend.AI Cloud 가입   
> 🎯 Hint: [Backend.AI Cloud(무작정 써보는 Backend.AI) 첫 번째 영상](https://youtu.be/fDjnSPKpZhA?t=97) 참고

#### 2. Backend.AI Cloud 로그인   
[cloud.backend.ai](https://cloud.backend.ai) 사이트를 방문해서 Step 1에서 가입한 계정으로 로그인해 봅시다.

#### 3. TensorFlow 라이브러리를 사용하여 Fashion MNIST model 돌려보기
> 🎯 Hint: [Backend.AI Cloud(무작정 써보는 Backend.AI) 세 번째 영상](https://youtu.be/WiX4Fra5Yy4?t=80) 참고   

TensorFlow 라이브러리를 이용해 Fashion MNIST 데이터를 기반으로 한 분류 학습 모델을 만들어 봅시다.   
🚨 주의: TensorFlow 를 지원하지 않는 실행환경으로 세션을 생성하면 안됩니다!   

#### 4. 결과 화면 출력   
* 공통: 결과 화면에 필요한 자료
   * executed time (for training only)
   * accuracy
   * total allocated resources:

e.g.)   
   * executed time:   
        ![executed-result-image](https://i.ibb.co/gZW0B4H/executed-result-image.png)
   * accuracy:   
        ![accuracy-result-image](https://i.ibb.co/xXL2cDr/accuracy-result-image.png)
   * total allocated resources: 2 CPU core / 6 GiB RAM / 0 FGPU / 1 session   
        ![total-allocated-resources](https://i.ibb.co/xhtCqd4/total-allocated-resources.png)

* 팀장: 위의 정보를 Discussions > `New discussion` 으로 생성 (카테고리: Show and tell) 및 자료 등록
* 팀원: 팀장이 올린 discussion에 본인성명과 함께 자료를 comment로 등록

모든 팀원이 완료되면 해당 discussion에 멘토(`@lizable`)를 멘션 걸어주세요!




 