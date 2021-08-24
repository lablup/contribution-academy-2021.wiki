Backend.AI 개발환경 구축은 많은 부분이 자동화되어 있지만, 그런데도 처음 시작할 때 발생할 수 있는 다양한 트러블들에 당황하기 쉽습니다. 개발 환경을 설정하고 자신의 개발 환경에서 첫 머신러닝 코드를 분산처리하는 연습을 해 봅니다. 관심 있는 개발 대상 (코어/SDK/API/CLI/GUI) 에 따라 다양한 환경을 준비해야 합니다.

관련 링크🔗 -[LINK](https://www.youtube.com/playlist?list=PLYkiFpaI5DIJNwFbUCvtwlDg3R1Q9A2D4)

### 내용
> **목차**  
> 1. [개발환경 설치](https://github.com/lablup/contribution-academy-2021/wiki/Course-3:-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#1-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%A4%EC%B9%98)  
> 2. [결과 확인](https://github.com/lablup/contribution-academy-2021/wiki/Course-3:-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#2-%EA%B2%B0%EA%B3%BC-%ED%99%95%EC%9D%B8)  
> 3. [소스 실행해보기](https://github.com/lablup/contribution-academy-2021/wiki/Course-3:-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#3-%EC%86%8C%EC%8A%A4-%EC%8B%A4%ED%96%89%ED%95%B4%EB%B3%B4%EA%B8%B0)  
> 4. [결과 화면 제출](https://github.com/lablup/contribution-academy-2021/wiki/Course-3:-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0#4-%EA%B2%B0%EA%B3%BC-%ED%99%94%EB%A9%B4-%EC%A0%9C%EC%B6%9C)

#### 1. 개발환경 설치
> 🎯 Hint: [백엔드닷에이아이(Backend.AI)로 시작해 보는 AI 오픈소스 소개 및 실습 - 02](https://www.youtube.com/watch?v=jT3SPhF07FU&list=PLYkiFpaI5DIJNwFbUCvtwlDg3R1Q9A2D4&index=7) 를 참고하여 설치를 해봅시다.  

<details>
<summary>자신이 기여하고 싶은 부분을 대상으로 개발 환경을 설정하는 데 도움이 될 만한 링크 모음</summary>
<div markdown="1">

- [소스로부터 설치하기](https://docs.backend.ai/en/latest/install/install-from-source.html)  
- [Backend.AI WebUI (소스)](https://github.com/lablup/backend.ai-webui)  
- [Backend.AI WebUI (문서)](https://console.docs.backend.ai/en/latest/)  
- [Backend.AI CLI (소스)](https://github.com/lablup/backend.ai-client-py)  
- [Backend.AI CLI (문서)](https://client-py.docs.backend.ai/en/latest/index.html)  
- [Backend.AI Webserver (소스)](https://github.com/lablup/backend.ai-webserver)  
- [Backend.AI API (문서)](https://docs.backend.ai/en/latest/index.html) 

</div>
</details>

#### 2. 결과 확인
설치를 완료하셨을 경우, 다음과 같은 안내 메시지가 보여야 합니다.
- [자동 스크립트](https://github.com/lablup/backend.ai/blob/main/scripts/install-dev.sh)로 설치
  ![image](https://user-images.githubusercontent.com/28584164/128795753-4f675e1d-2a12-4baf-a364-6651ae92351d.png)

- [Client 설치](https://client-py.docs.backend.ai/ko/latest/)
  ![image](https://user-images.githubusercontent.com/28584164/128795806-3801a480-23a9-483e-ab8d-621fd5084093.png)  

#### 3. 소스 실행해보기
Backend.AI 코드를 성공적으로 설치하셨다면, 다음 코드를 실행해보세요!  
1. `backend.ai run -c 'print("hello world!")' python`  
2. `backend.ai run`으로 fashion mnist 실행    
  - single_mnist.py
```
import os
import json

import tensorflow as tf
import mnist

batch_size = 64

train_dataset, test_dataset = mnist.mnist_dataset(batch_size)
model = mnist.build_and_compile_cnn_model()
model.fit(train_dataset, epochs=3, steps_per_epoch=1500)

eval_loss, eval_acc = model.evaluate(test_dataset)
print(f"Accuracy: {eval_acc}")
```
- mnist.py
```
import tensorflow as tf
import numpy as np

def mnist_dataset(batch_size):
    (x_train, y_train), (x_test, y_test) = tf.keras.datasets.fashion_mnist.load_data()
    # The `x` arrays are in unit8 and have values in the range [0, 255].
    # You need to convert them to float32 with values in the range [0, 1]
    x_train, x_test = x_train / np.float32(255), x_test / np.float32(255)
    y_train, y_test = y_train.astype(np.int64), y_test.astype(np.int64)
    train_dataset = tf.data.Dataset.from_tensor_slices(
        (x_train, y_train)).shuffle(60000).repeat().batch(batch_size)
    test_dataset = tf.data.Dataset.from_tensor_slices(
        (x_test, y_test)).batch(batch_size)
    return train_dataset, test_dataset


def build_and_compile_cnn_model():
    model = tf.keras.Sequential([
        tf.keras.Input(shape=(28, 28)),
        tf.keras.layers.Reshape(target_shape=(28, 28, 1)),
        tf.keras.layers.Conv2D(32, 3, activation='relu'),
        tf.keras.layers.Flatten(),
        tf.keras.layers.Dense(128, activation='relu'),
        tf.keras.layers.Dense(10)
    ])
    model.compile(
        loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
        optimizer=tf.keras.optimizers.SGD(learning_rate=0.001),
        metrics=['accuracy'])
    return model
```

  
> 🎯 Hint: [백엔드닷에이아이(Backend.AI)로 시작해 보는 AI 오픈소스 소개 및 실습 - 03](https://www.youtube.com/watch?v=fgCLzLpaoQ4&list=PLYkiFpaI5DIJNwFbUCvtwlDg3R1Q9A2D4&index=7),  
>  [백엔드닷에이아이(Backend.AI)로 시작해 보는 AI 오픈소스 소개 및 실습 - 04](https://www.youtube.com/watch?v=steEbO0SG5E&list=PLYkiFpaI5DIJNwFbUCvtwlDg3R1Q9A2D4&index=8) 참고  

> 🎯 Hint: 위의 코드는 참고용일 뿐이니, 간단한 fashion mnist 실습을 완료하셨다면 결과를 공유해주세요. pytorch를 사용해도 됩니다.     

#### 4. 결과 화면 제출
1. `backend.ai run -c 'print("hello world!")' python` 출력 결과   
![image](https://user-images.githubusercontent.com/28584164/128815369-dc3a3392-3d15-46e6-8435-8ba80c62513a.png)  
2. `backend.ai run`으로 fashion mnist 실행  
![image](https://user-images.githubusercontent.com/28584164/128815126-51efd90f-e6a7-4b47-a0b6-e25867eed7c0.png)


모든 팀원이 완료되면 해당 discussion에 멘토를 멘션 걸어주세요!