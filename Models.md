# Task 소개
* 인공지능 부분의 핵심적인 task는, 헤어스타일, 앞머리 유무, 안경 유무, 머리 색, 피부 색 등 얼굴의 특징을 파악하고, 미리 정한 분류 기준을 적용했을 때 어떻게 분류되는지 확인하는 것.

| Task | 분류 기준 |
|--|--|
| 헤어 스타일 | 11((웨이브)긴머리, (웨이브)단발머리, (웨이브)숏컷, 포니테일, 양갈래, 양갈래, 땋은머리, 대머리)  |
| 앞머리 스타일 | 4(덮은 머리, 깐머리, 반깐머리, 가르마 머리) |
| 안경 | 2(O, X) |
| 표정 | 5(기본, 슬픔, 기쁨, 무표정, 신남) |
| 얼굴 비율 | 3 |
| 색상 | 얼굴: 9, 헤어: 추출된 색상 |

* 여기서 헤어스타일, 앞머리 스타일, 안경 유무 분류는 인공지능 분류 모델을 직접 학습시켜 사용하였으며, 표정, 얼굴 비율, 색상같은 경우는 네이버 api를 이용하였다.

# 모델 소개
## Resnet
* 일반적인 cnn 구조에 skip connection을 활용한 residual block을 도입한 모델.
* Residual block을 활용하여 깊은 모델 구조에서 발생할 수 있는 gradient vanishing 문제를 해결할 수 있으며, 안정적으로 깊은 모델을 만들어 성능향상에 기여할 수 있음.

## Mobilenet
* convolution 구조를 depthwise separable convolution 구조로 대체하여 파라미터 수를 줄인 모델.
* 더 적은 파라미터로도 좋은 성능을 낼 수 있음.

## Shufflenet
* mobilenet의 구조를 바탕으로, 1x1 pointwise convolution의 연산량을 줄이기 위해 pointwise group convolution을 사용.
* pointwise group convolution에서 채널간 정보 교환이 없다는 점을 극복하기 위해 채널을 섞어주는 channel shuffle을 도입.
* 더 적은 파라미터로도 좋은 성능을 낼 수 있음.

## Efficientnet
* 모델의 깊이, 너비, input image의 해상도의 최적의 조합을 효율적으로 만들 수 있는 compound scaling 방법을 사용.
* 기존 경량화 모델들 보다 더 작은 크기의 모델로도 더 나은 성능을 보여줄 수 있는 모델.

# Augmentation

## transforms.RandomHorizontalFlip()
```python
transforms.RandomHorizontalFlip(p=0.5)
```
* 이미지를 좌우반전한다.
* 확률의 기본값은 50%로, p 옵션으로 확률을 조정할 수 있다.

## transforms.RandomRotation()
```python
transform = transforms.RandomRotation(30)
```
* 주어진 각도(degree)에 랜덤하게 회전시킨다. 
* 각도는 (-degree, +degree) 사이만큼 회전한다.
* center 옵션으로 회전의 중심점을 지정할 수 있다.

## transforms.Normalize()
```python
transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
```
* 주어진 각도(degree)에 랜덤하게 회전시킨다. 
* 각도는 (-degree, +degree) 사이만큼 회전한다.
* center 옵션으로 회전의 중심점을 지정할 수 있다.

## transforms.RandomAffine()
```python
transform = transforms.RandomAffine(180, shear=20)
```
* Affine 공간에서 RandomRotation과 같이 degrees를 받아서 회전시킨다.
* shear같이 기울이는 옵션도 있다.

## transforms.RandomCrop()
```python
transform = transforms.RandomCrop((210, 280))
```
* (width, height)의 잘라낼 크기를 설정하면, 그 크기만큼 랜덤으로 잘라낸다.
* crop의 크기가 이미지의 크기보다 크면 에러가 난다.

## transforms.RandomErasing()
```python
transform = transforms.RandomErasing()
```
* 랜덤한 부분을 박스 모양으로 지운다.
* 확률에 따라서는 지우는 부분이 없을수도 있다.
* 이 함수는 PIL image에 바로 적용할 수가 없기 때문에, 반드시 tensor로 변환해서 써야한다.
* scale 옵션으로 지울 크기를 조정할 수 있고, ratio 옵션으로 박스의 비율 범위를 조정한다.
* value 옵션은 RandomPerspective 함수의 fill과 같다.

## transforms.AutoAugment()
```python
transform = transforms.AutoAugment(transforms.AutoAugmentPolicy.IMAGENET)
```
* 파이토치 내부적으로 정의하고 있는 정책(IMAGENET 등)을 사용해서 자동으로 Augmentation 할 수 있다.

# 성능 비교
## 1. 앞머리 분류모델 선정
<img width="603" alt="스크린샷 2023-03-01 오전 11 34 56" src="https://user-images.githubusercontent.com/46258521/222030547-108d09c8-a11f-4035-aec3-f2fbcd983e0d.png">

* efficientnet, mobilenet, resnet, shufflenet을 앞머리 분류 task에 적용.
* 실험 결과, 선정한 네 모델 중 가장 정확도가 높고 loss가 낮은 모델은 shufflenet으로, 97.9%의 정확도와 0.03의 loss값을 보임.
* 따라서 앞머리 분류 task에서 shufflenet을 선정

## 2. 헤어스타일 분류모델 선정
<img width="600" alt="스크린샷 2023-03-01 오전 10 22 26" src="https://user-images.githubusercontent.com/46258521/222030436-0f4e95c8-96e9-400d-97ff-05e694dd2789.png">

* efficientnet, mobilenet, resnet, shufflenet을 헤어스타일 분류 task에 적용.
* 실험 결과, 선정한 네 모델 중 가장 정확도가 높고 loss가 낮은 모델은 efficientnet으로, 97.6%의 정확도와 0.0의 loss값을 보임.
* 따라서 헤어스타일 분류 task에서 efficientnet을 선정

## 3. augmentation을 통한 헤어스타일 분류모델 일반화
### 분류모델 일반화 방법
* 기존 데이터셋은 4:3으로 손크롭하여 수집하였다.
* 일반화 성능을 측정하기 위해, 사진을 수집한 이후, 실제 서비스 파이프 라인에서 적용되는 것과 같이 네이버 api를 통해 자동 크롭한 사진을 test dataset으로 만들었다.
* 이 test dataset을 이용하여, 헤어스타일 분류모델의 일반화 성능이 어떻게 되는지 측정한다.

### augmentation 추가 적용 이전
![image](https://user-images.githubusercontent.com/46258521/222032173-ae95c12b-f1e1-4859-815d-a6c3828c4a7e.png)
* Input Data 2배 증가시킴
* 각각의 Data에 좌우반전, 30도 회전, 정규화 적용함
* 일반화 성능은 정확도 61%, loss값은 1.71

### augmentaion 추가 적용 이후
![다운로드](https://user-images.githubusercontent.com/46258521/222032266-23afd8c8-e9b8-4d2d-9167-3f842ce13667.png)
* Input Data 3배 증가시킴
* 각각의 Dataset에 (좌우반전, 아핀 변환, 정규화), (랜덤크롭, 좌우반전, 30도 회전, 부분 지우기, 정규화), (autoaugment, 정규화) augmentation 적용
* 일반화 성능은 정확도 73%, loss값은 1.05

# 결과
* 결과적으로 다음과 같은 분류모델, api를 사용하여 얼굴의 특징을 잡아내었다.

| 기준 | 모델 | 분류 |
|--|--|--|
| 헤어 스타일 | EfficientNet | 11((웨이브)긴머리, (웨이브)단발머리, (웨이브)숏컷, 포니테일, 양갈래, 양갈래, 땋은머리, 대머리)  |
| 앞머리 스타일 | shufflenet v2 | 4(덮은 머리, 깐머리, 반깐머리, 가르마 머리) |
| 안경 | Mobilenet v2 | 2 |
| 표정 | Naver api(face recognition) | 5(기본, 슬픔, 기쁨, 무표정, 신남) |
| 얼굴 비율 | Naver api(face recognition) | 3 |
| 색상 | Naver api(face recognition) | 얼굴: 9, 헤어: 추출된 색상 |

* 헤어스타일 분류의 경우, 위에서 실험했던 augmentation을 적용하여 학습하였다.

# API
* Clova Face Recognition([CFR](https://developers.naver.com/docs/clova/api/CFR/API_Guide.md)) 을 사용하여 표정, 얼굴 비율, 색상을 파악함.
* 사용자가 입력한 이미지의 얼굴 위치와 좌표를 파악한 이후, 4:3 비율로 자동 크롭을 하여 모델에 적용함.
* 얼굴과 머리카락 좌표를 구한 이후 색상을 추출, 이때 얼굴로부터 추출한 색상과 미리 지정해 놓은 9가지의 색상들을 비교하여 가장 가까운 색을 선택함.
* 표정이나 감정을 추출하여, 미리 지정한 기준으로 분류함.
* 얼굴의 너비(width), 길이(height)를 구할 수 있으며, 이를 통해 얼굴 비율을 지정함.