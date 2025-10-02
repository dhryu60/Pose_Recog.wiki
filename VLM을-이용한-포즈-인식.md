
## 1. Gemini VLM 데모 (클라우드 기반)

이 과정은 **Google 클라우드 서버**에 있는 고성능 Gemini 모델을 API를 통해 활용하여, 복잡한 사용자 정의 기준에 따라 이미지를 분석하는 능력을 테스트했습니다.

### 📌 목적
Gemini 2.5 Flash 모델의 **정교한 문맥 이해 능력**과 **복잡한 논리적 추론 능력**을 활용하여, 사용자 정의된 10가지 포즈 분류 기준에 따라 이미지를 분석합니다.

### 🛠️ 주요 단계
1.  **가상환경 설정:** 로컬 PC에 `vlm_env` 가상환경을 생성 및 활성화하여 프로젝트 환경을 격리했습니다. (Windows PowerShell의 실행 정책 오류 해결 포함)
2.  **API 키 설정 및 라이브러리 설치:** `google-genai` 라이브러리를 설치하고, API 키를 설정하여 Gemini 클라이언트를 초기화했습니다.
3.  **파일 업로드 및 코드 실행:**
    * 분석할 이미지 파일(`my_pose.jpg`)을 프로젝트 폴더에 저장하고, 파일 경로를 `vlm_demo.py` 코드에 지정했습니다.
    * 코드 실행 시, Gemini 서버로 이미지와 **10가지 포즈 정의**라는 긴 텍스트 문맥을 함께 전송했습니다.
4.  **결과:** Gemini는 이미지의 시각적 특징을 정확히 분석하고, **"5. 허리 숙임 포즈"**를 선택하는 등 사용자 정의 기준에 따른 **정확하고 논리적인 추론**을 성공적으로 수행했습니다.

<img src="https://github.com/user-attachments/assets/34add5de-e668-4d3e-a7fa-65970dae9f76" width="60%">


<img width="1698" height="644" alt="image" src="https://github.com/user-attachments/assets/b6256841-c04e-445a-b92d-8a5bb625dd6d" />


---

## 2. Ollama를 이용한 로컬 VLM 실행 (오픈소스 기반)

이 과정은 인터넷 연결 없이도 로컬 PC의 자원을 활용하여 VLM을 실행하기 위해, 오픈소스 플랫폼인 Ollama와 LLaVA 모델을 설치하고 테스트했습니다.

### 📌 목적
로컬 PC의 CPU/GPU 자원을 사용하여 **오픈소스 VLM 모델(LLaVA)**을 실행하고, Gemini와 비교하여 성능 및 제약 사항을 확인합니다.

### 🛠️ 주요 단계
1.  **Ollama 설치:** 로컬 PC 운영체제에 Ollama 엔진을 독립적으로 설치했습니다.
2.  **LLaVA 모델 다운로드:** 터미널에서 `ollama run llava` 명령어를 사용하여 멀티모달 모델인 **LLaVA**를 로컬에 다운로드하고 실행했습니다.
3.  **경로 및 프롬프트 문제 해결:**
    * 처음에 `ollama` 명령어가 인식되지 않아, `ollama.exe` 파일의 **절대 경로**를 직접 지정하여 실행하는 방식으로 문제를 해결했습니다.
    * **LLaVA는 복잡한 문맥(10가지 포즈 정의)을 따르는 데 실패**하고 단순 묘사에 머물렀습니다. 이는 모델의 추론 능력 및 긴 문맥 처리의 한계로 확인되었습니다.
4.  **성공적인 묘사:** 질문을 **"What pose?"**와 같이 단순하게 변경하고, 이미지 경로를 정확히 입력했을 때, LLaVA는 **이미지 속 인물의 동작("walking down the street", "holding a guitar case")을 성공적으로 묘사**했습니다.
5.  **성능 향상:** GPU를 사용할 경우 로컬 모델의 추론 속도를 획기적으로 높일 수 있음을 확인했습니다.

![gettyimages_working](https://github.com/user-attachments/assets/5399b9b0-7fa7-435c-a89e-a318df1f86d0)


<img width="1660" height="251" alt="image" src="https://github.com/user-attachments/assets/ffbc6516-e6ff-42ae-87cb-a7fe61044f64" />


---

## 💡 결론적 비교
| 구분 | Gemini VLM (클라우드) | LLaVA VLM (로컬, Ollama) |
| :--- | :--- | :--- |
| **추론 능력** | **탁월함** (복잡한 논리와 문맥 준수) | **제한적** (단순 묘사에는 좋으나, 복잡한 분류에 취약) |
| **실행 환경** | 인터넷 연결 필수, Google 서버 사용 | 인터넷 연결 불필요 (다운로드 후), 로컬 PC 자원 사용 |
| **속도 요인** | API 서버 부하 및 파일 크기 | 로컬 PC의 **GPU 가속** 여부 |