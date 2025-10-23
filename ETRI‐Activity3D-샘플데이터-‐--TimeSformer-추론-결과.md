아래 사이트에서 다운 받은 ETRI-Activity3D 샘플데이터 

https://ai4robot.github.io/etri-activity3d/#


<img width="591" height="263" alt="image" src="https://github.com/user-attachments/assets/53836eba-416c-49b5-90ee-2769f67f98a4" />

NAS -> \\192.168.10.200\nvidia\개인별_ExchangeBox\to유대현 밑에 저장


## 📈 TimeSformer 추론 결과 분석
| 비디오 파일 | TimeSformer 예측 (Top 5) | 핵심 ADL/IADL 카테고리 (가장 적합한 것) | 해석 및 평가 |
| :--- | :--- | :--- | :--- |
| **1\_RGB.mp4** | 1. playing harmonica (21.38%)<br>2. moving furniture (10.71%)<br>3. reading newspaper (5.95%)<br>4. adjusting glasses (3.86%)<br>5. using inhaler (3.22%) | **여가/취미** (1순위)<br>**정리/수리** (2순위)<br>**사무/학습** (3순위) | **낮은 신뢰도, 다중 해석:** 1순위 예측 확률이 낮고, 여러 무관한 클래스(악기 연주, 가구 이동, 독서)가 혼재되어 있습니다. 이는 비디오의 동작이 **모호하거나** Kinetics-600에 직접 대응하는 클래스가 없음을 시사합니다. |
| **10\_RGB.mp4** | **1. cleaning toilet (87.15%)**<br>2. opening door (5.86%)<br>3. washing hands (1.97%)<br>4. washing hair (0.84%)<br>5. brushing teeth (0.61%) | **청소/세탁** | **매우 높은 신뢰도, 명확한 ADL:** 1순위 예측 확률(87.15%)이 압도적으로 높아, 비디오는 확실하게 **'화장실 청소'** 동작을 담고 있으며, 이는 **청소/세탁** 카테고리에 속하는 핵심 IADL입니다. 하위 예측들도 위생/청소 관련 동작으로 연관성이 높습니다. |
| **24\_RGB.mp4** | 1. playing marbles (54.27%)<br>2. laying tiles (12.98%)<br>3. sweeping floor (8.98%)<br>4. installing carpet (7.97%)<br>5. golf chipping (2.03%) | **미세 조작/공예** (1순위)<br>**정리/수리** (2순위)<br>**청소/세탁** (3순위) | **중간 신뢰도, 혼재된 해석:** 1순위는 '구슬치기'로 미세 조작에 해당하지만, 2\~4순위는 모두 \*\*바닥 설치/청소(IADL)\*\*와 관련된 클래스입니다. 비디오의 동작이 '바닥에 앉아서 무언가를 조작하는 행위'라면, `playing marbles`와 `laying tiles` 사이에서 혼동이 일어날 수 있습니다. |
| **29\_RGB.mp4** | **1. ironing (61.86%)**<br>2. packing (12.84%)<br>3. doing laundry (10.06%)<br>4. folding clothes (8.74%)<br>5. making the bed (3.52%) | **의류 관리** | **높은 신뢰도, 명확한 IADL:** 1순위 예측 확률(61.86%)이 높고, 상위 4개 예측 클래스가 모두 \*\*의류 관리(빨래, 다림질, 개기, 포장)\*\*와 관련된 핵심 IADL 동작입니다. 비디오는 **'다림질'** 장면을 담고 있을 가능성이 매우 높습니다. |

-----

## 📊 종합 평가 및 ADL 모니터링 연관성

Kinetics-600으로 학습된 TimeSformer 모델은 **명확한 동적 동작**이나 **특정 배경/객체와 관련된 IADL**을 높은 신뢰도로 인식하는 데 강점을 보였습니다.

### 1\. 성공적인 ADL/IADL 모니터링 (10\_RGB, 29\_RGB)

  * **10\_RGB (`cleaning toilet`):** 이 동작은 **위생 및 청소** 카테고리의 핵심 IADL이며, 모델은 이를 압도적인 확률로 인식했습니다. -> **양치질인데 제대로 인식 못함**
  * **29\_RGB (`ironing`):** 이 동작은 **의류 관리** 카테고리의 핵심 IADL이며, 모델은 이와 관련된 일련의 동작들(`packing`, `doing laundry`, `folding clothes`)과 함께 높은 확률로 인식했습니다.

### 2\. 모호한 동작에서의 한계 (1\_RGB, 24\_RGB)

  * **1\_RGB:** 가장 높은 확률이 21.38%로 낮고, 예측 클래스들이 **주변 환경과 관련 없는**(`playing harmonica`, `moving furniture`, `reading newspaper`) 매우 다양한 동작을 가리킵니다. 이는 **비디오의 동작이 짧거나, 추론에 사용된 8 프레임이 결정적인 움직임을 포착하지 못했거나,** Kinetics-600의 클래스에 직접 대응하지 않는 일상적인 중간 동작일 때 발생하는 전형적인 문제입니다.

이 결과를 통해 TimeSformer 모델이 **실내 환경 모니터링**에 유용하지만, 정확도를 높이기 위해서는 **ADL/IADL에 특화된 추가적인 파인 튜닝**이 필요할 수 있음을 알 수 있습니다.