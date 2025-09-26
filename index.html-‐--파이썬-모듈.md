**브라우저(index.html)**에서 tmPose로 포즈를 분류한 뒤, **JSON**으로 **로컬에서 돌고 있는 파이썬 모듈(예: FastAPI/Flask)**에게 보내는 방법
**HTTP POST 방식(가장 간단)**과 **WebSocket 방식(연속 스트림용)** 두 가지를 모두 “바로 실행 가능한 최소 예제”

---

# A안) HTTP POST (가장 쉬움)

## 1) 정적 페이지 띄우기

학습한 TM 모델 폴더(`my_model/`)와 `index.html`을 같은 폴더에 두고, 로컬에서 열어줍니다.

```bash
# index.html과 my_model/가 있는 폴더에서
python -m http.server 8000
# 브라우저에서 http://localhost:8000 접속 → 카메라 허용
```

> `my_model/` 폴더 안에는 Teachable Machine에서 받은 `model.json / metadata.json / weights.bin`이 있어야 합니다.
> 크롬/엣지는 **localhost**에서 카메라 권한 허용이 됩니다(파일 직접열기 file:// 은 안 됨).

## 2) 파이썬 수신 서버(FastAPI) 만들기

**install**

```bash
pip install fastapi uvicorn "pydantic>=2" python-multipart
```

**server.py**

```python
# server.py
from fastapi import FastAPI
from pydantic import BaseModel, Field
from typing import List, Optional
from fastapi.middleware.cors import CORSMiddleware
from datetime import datetime

app = FastAPI()

# 브라우저에서 http://localhost:8000 → http://127.0.0.1:5000 으로 보낼 수 있게 CORS 허용
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:8000", "http://127.0.0.1:8000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

class Keypoint(BaseModel):
    part: str
    x: float
    y: float
    score: float

class Prediction(BaseModel):
    className: str
    probability: float

class PosePayload(BaseModel):
    ts: str = Field(default_factory=lambda: datetime.utcnow().isoformat())
    source: str = "webcam"           # "webcam" | "image"
    top1: Optional[str] = None
    top1_prob: Optional[float] = None
    predictions: List[Prediction]
    keypoints: List[Keypoint]

@app.post("/ingest")
def ingest(data: PosePayload):
    # 여기에서 원하는 로직 수행: 로그/DB 적재, 이벤트 트리거, 제어 명령 등
    print(f"[{data.ts}] {data.source} top1={data.top1} ({data.top1_prob:.3f})")
    # 예: 확률이 일정 이상일 때만 처리
    return {"ok": True, "received": len(data.predictions)}
```

**실행**

```bash
uvicorn server:app --host 127.0.0.1 --port 5000 --reload
```

## 3) index.html (브라우저에서 tmPose → JSON POST)

아래 파일을 `index.html`로 저장하세요(필요 시 경로 조정).

> 핵심: tmPose로 **estimatePose → predict** 후, `fetch("http://127.0.0.1:5000/ingest", {method:"POST", body: JSON})`

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <title>tmPose → Python(JSON)</title>
  <style>
    body { font-family: system-ui, Arial; padding: 16px; }
    video, canvas { width: 360px; max-width: 100%; border:1px solid #ccc; border-radius:8px; }
    pre { background:#f7f7f7; padding:10px; border-radius:6px; max-height:300px; overflow:auto;}
  </style>
  <!-- TF.js & tmPose (CDN) -->
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.17.0/dist/tf.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/pose@0.8.5/dist/teachablemachine-pose.min.js"></script>
</head>
<body>
  <h2>tmPose → FastAPI(JSON POST)</h2>
  <video id="video" autoplay playsinline muted></video>
  <div>
    <button id="start">Start</button>
    <button id="stop">Stop</button>
  </div>
  <pre id="out"></pre>

<script>
const MODEL_URL = "./my_model/model.json";
const META_URL  = "./my_model/metadata.json";
const PY_ENDPOINT = "http://127.0.0.1:5000/ingest";

let model, webcam, rafId, running=false;

async function init() {
  model = await tmPose.load(MODEL_URL, META_URL);
  webcam = new tmPose.Webcam(320, 240, true); // (w,h,flip)
  await webcam.setup();
  await webcam.play();
  document.getElementById("video").srcObject = webcam.webcam.stream;
}

async function loop() {
  if (!running) return;
  webcam.update();
  const { pose, posenetOutput } = await model.estimatePose(webcam.canvas);
  const predictions = await model.predict(posenetOutput);
  predictions.sort((a,b)=>b.probability-a.probability);
  const top1 = predictions[0];

  // 화면 표시
  const out = document.getElementById("out");
  out.textContent = JSON.stringify(predictions.slice(0,3), null, 2);

  // 5Hz 정도로만 전송(과도한 트래픽 방지)
  if (!loop.lastSend || Date.now()-loop.lastSend > 200) {
    loop.lastSend = Date.now();
    const payload = {
      ts: new Date().toISOString(),
      source: "webcam",
      top1: top1.className,
      top1_prob: Number(top1.probability.toFixed(4)),
      predictions: predictions.map(p => ({
        className: p.className,
        probability: Number(p.probability.toFixed(6))
      })),
      keypoints: (pose?.keypoints || []).map(k=>({
        part: k.part, x: k.position.x, y: k.position.y, score: k.score
      }))
    };
    fetch(PY_ENDPOINT, {
      method: "POST",
      headers: {"Content-Type":"application/json"},
      body: JSON.stringify(payload)
    }).catch(console.warn);
  }

  rafId = requestAnimationFrame(loop);
}

document.getElementById("start").onclick = async () => {
  if (!model) await init();
  running = true;
  loop();
};
document.getElementById("stop").onclick = () => {
  running = false;
  if (rafId) cancelAnimationFrame(rafId);
};

</script>
</body>
</html>
```

### 포인트

* **CORS**: FastAPI에서 `allow_origins=["http://localhost:8000"]`로 허용했습니다.
* **전송 주기 제한**: 5Hz(0.2초)로 제한 → CPU/네트워크 과부하 방지.
* **페이로드 스키마**: `top1`, `predictions[]`, `keypoints[]` 포함. 파이썬 쪽에서 이 구조 그대로 받습니다.

---

# B안) WebSocket (연속 스트리밍/양방향 제어)

## 1) 파이썬 WebSocket 서버

```bash
pip install websockets
```

**ws_server.py**

```python
import asyncio, json
import websockets

CLIENTS = set()

async def handler(websocket):
    CLIENTS.add(websocket)
    try:
        async for msg in websocket:
            data = json.loads(msg)
            # data: {ts, top1, top1_prob, predictions[], keypoints[]}
            print(f"[WS] {data.get('top1')} ({data.get('top1_prob')})")
            # 필요하면 응답/제어 명령 전송
            # await websocket.send(json.dumps({"ack": True}))
    finally:
        CLIENTS.remove(websocket)

async def main():
    async with websockets.serve(handler, "127.0.0.1", 8765, max_size=2**22):
        print("WS listening ws://127.0.0.1:8765")
        await asyncio.Future()

if __name__ == "__main__":
    asyncio.run(main())
```

**실행**

```bash
python ws_server.py
```

## 2) index.html에서 WebSocket 전송 버전(핵심만)

위 A안의 index.html에서, **fetch 부분을 WebSocket 전송**으로 바꿉니다.

```html
<script>
let ws;
async function connectWS() {
  ws = new WebSocket("ws://127.0.0.1:8765");
  ws.onopen = ()=>console.log("WS connected");
  ws.onclose = ()=>console.log("WS closed");
  ws.onerror = (e)=>console.warn("WS error", e);
  ws.onmessage = (e)=>console.log("WS msg", e.data);
}
connectWS();

async function loop() {
  if (!running) return;
  webcam.update();
  const { pose, posenetOutput } = await model.estimatePose(webcam.canvas);
  const predictions = await model.predict(posenetOutput);
  predictions.sort((a,b)=>b.probability-a.probability);
  const top1 = predictions[0];

  if (ws && ws.readyState===1 && (!loop.lastSend || Date.now()-loop.lastSend>150)) {
    loop.lastSend = Date.now();
    ws.send(JSON.stringify({
      ts: new Date().toISOString(),
      source: "webcam",
      top1: top1.className,
      top1_prob: Number(top1.probability.toFixed(4)),
      predictions: predictions.map(p=>({className:p.className, probability:Number(p.probability.toFixed(6))})),
      keypoints: (pose?.keypoints||[]).map(k=>({part:k.part,x:k.position.x,y:k.position.y,score:k.score}))
    }));
  }
  requestAnimationFrame(loop);
}
</script>
```

---

## 언제 어떤 방식을 쓰면 좋나?

* **HTTP POST**: 초당 3~10회 전송(이벤트 기반/간헐적) → **간단한 저장·알림·대시보드 입력**에 적합.
* **WebSocket**: 초당 10~30회 이상 **연속 스트리밍/양방향 제어**가 필요할 때.

## 추가 팁

* **라벨 스무딩**: 브라우저에서 N프레임 다수결로 튐을 줄여 전송(이미 전송 주기를 제한해 과부하도 완화).
* **보안**: 실제 배포 시 인증 토큰/로컬방화벽 적용 권장.
* **성능**: 해상도 낮추기(예: 320×240), 전송 주기 제한, top-k만 보내기.

---

이대로 실행하면 “index.html에서 포즈 인식 → 파이썬 모듈로 JSON 전달”이 바로 됨
