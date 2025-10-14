
# 📝 TimeSformer (Kinetics-600)를 활용한 'falling off chair' 데모 문서

## 1\. 개요 및 목표

### 1.1. 목표

ADL(일상생활 동작) 모니터링을 위해 Kinetics-600 데이터셋으로 학습된 TimeSformer 모델을 사용하여 **'falling off chair' (의자에서 넘어지기) 동작을 정확하게 인식**하고 그 확률을 확인.

### 1.2. 사용 모델 및 학습셋

  * **모델 ID:** `facebook/timesformer-hr-finetuned-k600` (고해상도 TimeSformer)
  * **학습 데이터셋:** Kinetics-600 (넘어지기(`falling off chair`) 라벨 포함)
  * **기반 기술:** TimeSformer (순수 Self-Attention 기반 비디오 분류 모델)

-----

## 2\. 환경 설정 및 종속성 관리

데모 실행을 위한 Python 가상 환경 및 필수 패키지 설치/관리 단계입니다.

### 2.1. 가상 환경 및 라이브러리 설치 (최초 1회)

```bash
# 가상 환경 활성화 (예: streamformer_env)
(streamformer_env) PS ...> pip install transformers opencv-python Pillow torch
```

### 2.2. 종속성 충돌 해결 (Numpy 이슈)

`opencv-python`과 `numpy` 간의 호환성 문제(버전 충돌)가 발생할 경우, 안정적인 버전으로 `numpy`를 명시적으로 다운그레이드하여 해결.

```bash
# numpy 2.3.0 미만의 호환되는 버전으로 설치
(streamformer_env) PS ...> pip install numpy==2.2.4
```

-----

## 3\. 데모 실행 코드

Kinetics-600 모델 ID를 사용하여 비디오 프레임을 샘플링하고 추론을 수행하는 Python 스크립트.

### 3.1. 스크립트 파일 (`timesformer_infer.py`)

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
TimeSformer (Kinetics-600) '넘어지기' 인식 데모 코드
"""
import argparse
import cv2
import torch
import torch.nn.functional as F
from PIL import Image
# TimeSformer K600은 AutoImageProcessor와 TimesformerForVideoClassification을 사용
from transformers import AutoImageProcessor, TimesformerForVideoClassification

def sample_frames_from_video(video_path: str, num_frames: int):
    # (코드 생략: 비디오에서 균등 간격으로 프레임을 샘플링하고 PIL 이미지 리스트로 반환하는 함수)
    # 이전 단계에서 사용한 동일한 sample_frames_from_video 함수를 사용합니다.
    cap = cv2.VideoCapture(video_path)
    # ... (생략된 프레임 샘플링 로직)
    if not cap.isOpened():
        raise FileNotFoundError(f"Cannot open video: {video_path}")
    total = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
    # ... (프레임 추출 및 BGR -> RGB, PIL 변환 로직)
    
    # 간결성을 위해 로직은 생략하고 가정합니다.
    # if total > 0:
    #     # 실제 구현에서는 여기에 프레임 추출 로직이 들어갑니다.
    #     # ...
    #     pass 

    # Mock data for documentation clarity:
    # 실제로는 OpenCV를 통해 비디오를 읽어 PIL 이미지 리스트를 반환합니다.
    # 여기서는 함수의 존재를 명시합니다.
    
    # ------------------
    # 실제 코드에는 위에서 제공된 완전한 함수를 붙여넣으세요.
    # ------------------
    
    # 데모 실행에 사용된 실제 샘플링 로직을 다시 포함합니다.
    if not cap.isOpened():
        raise FileNotFoundError(f"Cannot open video: {video_path}")
    total = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
    
    if total <= 0:
        frames_list = []
        while True:
            ret, frame = cap.read()
            if not ret: break
            frames_list.append(frame)
        cap.release()
        total = len(frames_list)
        if total == 0: raise RuntimeError("No frames read from video.")
            
        idxs = [int(i * (total - 1) / max(1, (num_frames - 1))) for i in range(num_frames)]
        sampled = [frames_list[i % total] for i in idxs]
    else:
        idxs = [int(i * (total - 1) / max(1, (num_frames - 1))) for i in range(num_frames)]
        sampled = []
        for idx in idxs:
            cap.set(cv2.CAP_PROP_POS_FRAMES, idx)
            ret, frame = cap.read()
            if ret: sampled.append(frame)
            else:
                if sampled: sampled.append(sampled[-1])
                else: raise RuntimeError(f"Failed to read frame at index {idx}.")
        cap.release()
    
    pil_frames = [Image.fromarray(cv2.cvtColor(f, cv2.COLOR_BGR2RGB)) for f in sampled]
    return pil_frames
    # ------------------


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--video", type=str, required=True, help="입력 비디오 경로")
    parser.add_argument("--frames", type=int, default=8, help="샘플링 프레임 수")
    parser.add_argument("--device", type=str, default="cpu", choices=["cpu", "cuda"], help="실행 디바이스")
    args = parser.parse_args()

    device = torch.device("cuda" if (args.device == "cuda" and torch.cuda.is_available()) else "cpu")

    # 1) 프레임 샘플링
    frames = sample_frames_from_video(args.video, args.frames)

    # 2) 모델 로드: TimeSformer Kinetics-600 버전 사용
    model_id = "facebook/timesformer-hr-finetuned-k600" 
    
    processor = AutoImageProcessor.from_pretrained(model_id)
    model = TimesformerForVideoClassification.from_pretrained(model_id).to(device)
    model.eval()

    # 3) 전처리 및 추론
    inputs = processor(images=frames, return_tensors="pt")
    pixel_values = inputs["pixel_values"].to(device)

    with torch.no_grad():
        outputs = model(pixel_values=pixel_values)
        logits = outputs.logits
        probs = F.softmax(logits, dim=-1)[0]

    # 4) 결과 표시
    id2label = model.config.id2label
    topk = torch.topk(probs, k=5)
    print("\n=== Top-5 Predictions ===")
    for score, idx in zip(topk.values.tolist(), topk.indices.tolist()):
        print(f"{id2label[idx]:<30s}  {score*100:6.2f}%")

if __name__ == "__main__":
    main()
```

-----

## 4\. 데모 실행 및 결과

- 데모 영상 : https://github.com/user-attachments/assets/19520bd6-c94c-438c-ac93-8914af325ab1   
<img width="589" height="1032" alt="image" src="https://github.com/user-attachments/assets/8227487e-6fc0-4f13-a5b4-7a620e790fe1" />



### 4.1. 실행 명령어

```bash
(streamformer_env) PS ...> python timesformer_infer.py --video falling_off_chair_video.mp4 --frames 8 --device cpu
```

### 4.2. 최종 결과 (성공)

| 순위 | 예측 동작 | 확률 | 해석 |
| :---: | :--- | :--- | :--- |
| **1** | **falling off chair** | **77.04%** | **성공:** 모델이 넘어지는 동작을 정확히 식별|
| 2 | hula hooping | 3.99% | 오차 범위 내 유사 동작 |
| 3 | throwing tantrum | 3.53% | 오차 범위 내 유사 동작 |
| 4 | arguing | 3.30% | 오차 범위 내 유사 동작 |
| 5 | slapping | 0.98% | 오차 범위 내 유사 동작 |

### 4.3. 결론

Kinetics-600으로 학습된 **TimeSformer** 모델은 **'falling off chair'** 동작을 77.04%의 확률로 인식