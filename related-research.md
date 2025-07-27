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
<html>
<body>
<!--StartFragment--><html><head></head><body>
모델 | 특징
-- | --
Faster R-CNN | 2단계 방식. Region Proposal Network(RPN)으로 후보영역 추출 후 분류
YOLO v2 | 단일단계 객체 탐지. 빠르고 효율적
SSD | 다중 스케일 특징맵을 이용한 단일단계 탐지. 빠른 추론 속도

</body></html><!--EndFragment-->
</body>
</html>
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


