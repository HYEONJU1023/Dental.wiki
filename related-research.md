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

# Image segmentation of impacted mesiodens using deep learning
## 연구 목적
3–9세 소아 환자의 파노라마 엑스레이에서 매복된 mesiodens를 자동으로 탐지하고 분할(segmentation)하는 딥러닝 모델을 개발하고, 이 모델의 성능을 사람 전문가와 비교 평가하는 것

## 연구 방법
1. 데이터
- 대상: 3~9세 소아 환자의 파노라마 엑스레이 850장(mesiodens 있음: 830장, 없음: 20장)
- 촬영 장비: OP-100, Rayscan Alpha-P
- 이미지 해상도: 2560 × 1500 픽셀
- 데이터 전처리: ROI(관심영역)를 상악 전치부 중심으로 잘라 학습에 사용

2. 정답 데이터(annotation)
- 2명의 소아치과 전문의가 mesiodens 위치와 윤곽을 직접 표시
- 신뢰도:
- - 관찰자 간 일치도: 0.964
- - 관찰자 내 일치도: 0.973, 0.957

3. 딥러닝 모델
- 구조: U-Net 기반 semantic segmentation 모델
- 인코더(encoder)에 ResNet-18, ResNet-34, ResNet-50 사전학습(pretrained) 모델 적용해 성능 비교
- 학습 환경: Google Colab, GPU 사용
- 학습 횟수: 250 에폭

4. 성능 지표
- Segmentation 성능: Jaccard index, Dice coefficient
- 진단 성능: 정확도(Accuracy), 정밀도(Precision), 재현율(Recall), F1 score, 진단 시간
- 비교 대상: 소아치과 전문의(PS), 일반 치과의사(GP), 치대생(ST)


## 결과
1. Segmentation 성능
<img width="545" height="205" alt="image" src="https://github.com/user-attachments/assets/5cae2dc1-76df-47d6-b332-186ae8798735" />

2. 전문가와 성능 비교(100장의 테스트 이미지 기준)
<img width="579" height="208" alt="image" src="https://github.com/user-attachments/assets/b58e9f70-cd5f-43de-b688-d10024268efa" />

→ 진단 정확도는 소아치과 전문의 > 일반의 ≈ AI > 치대생
→ AI는 진단 속도에서 압도적 우위 (7.5초 vs 수백 초)

3. 일치도(Cohen's Kappa)
- AI와 전문의 간: 0.767 (moderate agreement)
- 전문의와 일반의: 0.852 (almost perfect)
- 전문의와 치대생: 0.571 (fair)

## 논의 및 결론
- AI 모델의 F1-score는 일반 치과의사 수준으로 유사함
- 하지만 전문의를 완전히 대체할 수준은 아님 → 더 많은 데이터와 다양한 병원에서의 훈련 필요
- 진단 속도는 AI가 압도적 → 임상에서 보조 진단 도구로서 매우 유용
- 현재는 상악 중절치 부위 mesiodens에 한정, ROI를 넓히고 다양한 병변으로 확장 가능성 있음

