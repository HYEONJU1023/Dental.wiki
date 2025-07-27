# Comparison of Faster R-CNN, YOLO, and SSD for Third Molar Angle Detection in Dental Panoramic X-rays
## 연구 목적
- AI 기술을 활용해 치과 파노라마 영상에서 사랑니의 각도(수직, 수평, 근심, 원심) 를 자동으로 탐지
- Winter’s 분류 기준을 사용하여 각도 4종 분류
- 객체 탐지 모델 3종 비교: Faster R-CNN, YOLO v2, SSD
- 세 가지 ResNet 기반 특성 추출기 비교: ResNet-18, ResNet-50, ResNet-101

## 데이터 및 실험 구성
- 총 322장의 파노라마 엑스레이 영상을 수집하여 라벨링
- 데이터 증강 후 644장으로 확장
- 각 이미지에서 총 1604개의 사랑니를 수동 라벨링
- 라벨은 치과 전문가 2인이 수행 (Winter’s classification 기반)
- 각 모델에 대해 학습, 검증, 테스트 진행
- 분류 대상 (4개 각도): Vertical (수직), Horizontal (수평), Mesioangular (근심각), Distoangular (원심각)

## 사용된 딥러닝 모델 설명
**Faster R-CNN** | 2단계 방식. Region Proposal Network(RPN)으로 후보영역 추출 후 분류

**YOLO v2** | 단일단계 객체 탐지. 빠르고 효율적

**SSD** | 다중 스케일 특징맵을 이용한 단일단계 탐지. 빠른 추론 속도

- 각 모델은 ResNet-18/50/101을 백본으로 사용해 실험 진행.

## 성능 평가 방법
- Precision-Recall 곡선 및 mean Average Precision (mAP) 사용
- Training / Validation / Test 세트에서의 성능 비교
- Bias, Variance, Overfitting, Underfitting 분석 포함
- 하이퍼파라미터 튜닝: epoch 수, learning rate, optimizer(Ada, SGD, RMSProp)

## 주요 결과 요약
- YOLO v2 + ResNet-18 조합이 전체적으로 가장 뛰어난 성능을 보임
- 최고 mAP 99%
- 테스트셋에서도 96% 이상 정확도
- SSD도 비교적 좋은 성능을 보임
- Faster R-CNN은 일부 실험에서 underfitting 경향을 보여 상대적으로 낮은 정확도

## 의의 및 기여
- Winter’s 기준을 기반으로 라벨링된 치과 엑스레이 데이터셋 구성 및 공개
- 다양한 탐지 모델과 백본을 조합해 정량적 비교
- 의료영상에서 YOLO v2의 가능성을 실증적으로 입증
- 객체 탐지 모델을 통한 비침습적 진단 보조 도구 개발 가능성 제시

## 결론
- YOLO v2가 파노라마 엑스레이에서 제3대구치 각도 탐지에 매우 효과적이며, 실시간 진단 보조 시스템에 유용
- 향후에는 더 다양한 병변 및 이상치 탐지로 연구 확장 가능

## Link
https://www.mdpi.com/2961782


# Automatic detection of mesiodens on panoramic radiographs using artificial intelligence
## 연구 목적
- 딥러닝 기반 객체 탐지 모델을 활용해서 Mesiodens의 존재 여부와 위치를 자동으로 감지하는 모델을 개발하는 것
- 그리고 그 모델이 실제 임상에 적용될 수 있을 정도로 정확한지 내부 및 외부 데이터를 통해 검증하는 것

## 데이터와 실험 방법
- 유치기 (3–6세): train 267, val 29, total 296
- 혼합치열기 (7–13세): train 186, val 21, total 207
- 영구치기 (14세 이상): train 98, val 11, total 109

**테스트 데이터**
- 내부 테스트 (연세치대): 130장 (Mesiodens 있음/없음 각 65장)
- 외부 테스트 (강남세브란스): 118장 (Mesiodens 있음 58장 / 없음 60장)

## 모델 구성 및 학습 방식
- 기반 모델: YOLOv3 (darknet-53 백본, COCO 데이터셋 사전학습)
- 입력 크기: 512 × 256 픽셀
- 라벨링 툴: LabelImg (20년 경력 구강방사선과 전문의가 수동 박스 라벨링)
### 학습 전략
- 300 epoch
- 전반부 150 epoch: 마지막 3개 layer만 학습
- 후반부 150 epoch: 전체 네트워크 학습

## 성능 평가
- 전체: 내부 테스트 96.2%, 외부 테스트 89.8%
- 유치기: 내부 테스트 96.7%, 외부 테스트 86.7%
- 혼합치열기: 내부 테스트 97.5%, 외부 테스트 95.3%
- 영구치기: 내부 테스트 93.3%, 외부 테스트 86.7%

## 결론 
- YOLOv3 기반 탐지 모델은 mesiodens 탐지에 매우 효과적이다.
- CLAHE 전처리는 유의미한 성능 향상을 제공하지 않음.
- 내부/외부 테스트 모두에서 높은 성능을 보여 임상 적용 가능성이 높다.
- 기존 연구들은 대부분 영구치기나 단일 기관 중심이었다면, 이 연구는 모든 치열기 + 다기관 데이터를 사용했다는 점에서 의의 있음.
- 단점은 데이터 양이 적고, 복수의 mesiodens 케이스는 포함되지 않음.

## Link
https://www.nature.com/articles/s41598-021-02571-x
