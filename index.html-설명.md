이 코드는 **Teachable Machine**으로 학습된 포즈 모델을 웹 브라우저에서 실행하는 HTML 및 JavaScript 코드예요. 사용자의 웹캠 영상을 분석해 특정 자세를 감지하고, 그 결과를 화면에 표시합니다.

---

### 💻 코드의 주요 기능

이 코드는 크게 세 가지 역할을 수행해요.

1.  **모델 로드**: Teachable Machine에서 내보낸 포즈 인식 모델을 웹페이지에 불러옵니다.
2.  **웹캠 연동**: 사용자의 웹캠에 접근해 실시간으로 영상을 가져와요.
3.  **포즈 감지 및 표시**: 웹캠 영상에서 사람의 자세(pose)를 감지하고, 이 자세가 어떤 종류인지 예측한 후 결과를 화면에 보여줍니다.

---

### 📝 코드 상세 해석

#### 1. HTML 구조
* `<div>Teachable Machine Pose Model</div>`: 코드 제목을 표시하는 부분이에요.
* `<button type="button" onclick="init()">Start</button>`: **'Start'** 버튼을 누르면 `init()` 함수가 호출되어 웹캠과 모델이 작동하기 시작합니다.
* `<canvas id="canvas"></canvas>`: 웹캠 영상을 실시간으로 보여주는 **캔버스** 영역이에요. 사람의 주요 관절(keypoints)과 골격(skeleton)도 여기에 그려집니다.
* `<div id="label-container"></div>`: 모델이 예측한 자세의 종류(클래스)와 확률을 텍스트로 표시하는 공간입니다.

#### 2. JavaScript 코드
* **외부 라이브러리**:
    * `<script src=".../tf.min.js">`와 `<script src=".../teachablemachine-pose.min.js">`는 각각 **TensorFlow.js**와 **Teachable Machine Pose** 라이브러리를 불러와요. 이 라이브러리들이 없으면 인공지능 모델을 웹에서 실행할 수 없습니다.

* **전역 변수**:
    * `const URL = "./my_model/";`: Teachable Machine에서 내보낸 모델 파일(`model.json`, `metadata.json`)이 저장된 경로를 지정합니다.
    * `let model, webcam, ...;`: 모델, 웹캠, 캔버스 등 여러 객체를 담을 변수들을 미리 선언해놓습니다.

* **`init()` 함수**:
    * **모델 로드**: `tmPose.load()` 함수를 사용해 지정된 경로에서 모델 파일(`model.json`)과 메타데이터 파일(`metadata.json`)을 비동기적으로 불러옵니다.
    * **웹캠 설정**: `tmPose.Webcam()`을 사용해 웹캠을 초기화하고, `await webcam.setup()`으로 웹캠 접근 권한을 요청합니다.
    * **루프 시작**: `window.requestAnimationFrame(loop)`를 호출해 `loop()` 함수를 지속적으로 실행하도록 요청합니다. 이는 부드러운 애니메이션이나 실시간 처리를 위해 주로 사용됩니다.
    * **DOM 요소 설정**: 캔버스 크기를 설정하고, 모델의 클래스 개수(`maxPredictions`)만큼 결과 표시용 `<div>` 요소를 동적으로 생성해 `label-container`에 추가합니다.

* **`loop()` 함수**:
    * 웹캠 프레임을 업데이트하고 `predict()` 함수를 호출합니다.
    * `window.requestAnimationFrame(loop)`를 다시 호출해 다음 프레임에 또 `loop()` 함수가 실행되도록 합니다.

* **`predict()` 함수**:
    * **포즈 감지**: `model.estimatePose()`를 사용해 웹캠 캔버스에서 사람의 자세를 감지하고, 관절의 위치 정보(posenetOutput)를 가져와요.
    * **클래스 분류**: `model.predict(posenetOutput)`를 사용해 감지된 자세 정보가 어떤 클래스(예: '서기', '앉기' 등)에 해당하는지 예측합니다.
    * **결과 표시**: 예측 결과를 반복문으로 돌면서 각 클래스의 이름과 확률을 `label-container`에 표시합니다.
    * **자세 그리기**: 마지막으로 `drawPose(pose)` 함수를 호출해 웹캠 영상 위에 사람의 골격을 그려줍니다. 

* **`drawPose()` 함수**:
    * 웹캠 영상을 캔버스에 그리고, `tmPose.drawKeypoints()`와 `tmPose.drawSkeleton()` 함수를 사용해 감지된 관절과 골격을 캔버스에 그립니다. 이 과정은 사용자가 웹캠 화면에서 자신의 자세가 어떻게 인식되는지 시각적으로 확인할 수 있게 해줘요.