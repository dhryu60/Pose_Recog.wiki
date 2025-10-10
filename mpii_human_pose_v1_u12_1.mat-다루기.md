MPII 데이터셋의 주석 파일인 **`mpii_human_pose_v1_u12_1.mat`**에서 활동 정보와 이미지 파일명을 추출하여 CSV 파일로 저장하고, 이를 기반으로 특정 활동 카테고리(Home Activities)의 이미지를 분류하는 과정

핵심적인 문제 해결 과정을 포함하여 작업 내용을 상세히 정리해 드립니다.

---

## 1. MPII 주석 파일(`mpii_human_pose_v1_u12_1.mat`)의 구조 이해

MPII(Max Planck Institute for Informatics) 휴먼 포즈 데이터셋의 주석 파일은 MATLAB 구조체(`.mat`) 파일이며, `scipy.io.loadmat`으로 로드됩니다. 이 파일의 최상위 구조체는 주로 **`RELEASE`**이며, 그 아래에 핵심 데이터가 있습니다.

### 주요 구조체 및 역할 (Scipy 로드 시)

| 구조체 필드 | 역할 | 포함된 정보 |
| :--- | :--- | :--- |
| **`RELEASE`** | 전체 데이터셋을 감싸는 최상위 구조체. | `annolist`, `act` 등을 포함합니다. |
| **`RELEASE.annolist`** | **이미지 주석 목록** (Image Annotation List). | 각 이미지의 주석 정보, 파일명, 사람 주석(`annorect`) 등을 포함합니다. |
| **`RELEASE.annolist[idx].image.name`** | 해당 이미지의 **파일 이름** (예: `012345678.jpg`). | |
| **`RELEASE.act`** | **활동 정보 목록** (Activity List). | 활동 이름(`act_name`), 카테고리 이름(`cat_name`), 활동 ID(`act_id`), 그리고 **이미지 연결 인덱스**를 포함합니다. |

### 발생한 주요 문제 (연결 고리 부재)

MPII 주석 파일의 표준 구조는 `RELEASE.annolist[i].annorect[j].act`에 활동 정보가 포함되어야 합니다. 그러나 오늘 사용하신 파일에서는 **`RELEASE.annolist` 내부의 `rect` (사람 주석)에 활동 정보 (`act`) 필드가 없었습니다.**

* **디버깅 결과:** `rect`의 속성은 `['scale', 'objpos']` 등만 포함하고 `act`가 없었습니다.
* **해결 방식:** `RELEASE.annolist`와 **`RELEASE.act`를 별도로 추출한 후 연결**해야 했습니다.

---

## 2. 활동 정보 및 이미지 파일명 추출 (CSV 생성)

가장 큰 난관이었던 **`RELEASE.annolist`**와 **`RELEASE.act`** 구조체 간의 데이터 연결 문제를 해결하여 최종 CSV 파일을 생성했습니다.

### 문제 해결 핵심 로직

1.  **`imgidx` 필드 부재 확인:** `RELEASE.act` 구조체 내부에 `annolist`의 인덱스를 직접 가리키는 `imgidx` 필드도 찾을 수 없었습니다 (디버깅 결과 `-1` 반환).
2.  **최종 해결:** `mpii_human_pose_v1_u12_1.mat` 파일 구조가 **`RELEASE.act` 배열의 순서(Index)**가 **`RELEASE.annolist` 배열의 순서(Index)**와 1:1로 정확하게 대응한다는 가정을 세우고 코드를 수정했습니다.
3.  **데이터 추출 결과:** 이 가정을 통해 **24,987개의 활동 주석 항목**이 **24,987개의 이미지 파일명**과 순서대로 성공적으로 연결되었습니다.

### 생성된 파일

| 파일명 | 내용 | 주요 열 |
| :--- | :--- | :--- |
| **`mpii_activities_with_images.csv`** | 추출된 모든 활동 주석과 연결된 이미지 파일명 | **`image_filename`**, `activity_name`, `category_name`, `activity_id` |

---

## 3. 특정 활동 이미지 분류 및 저장

생성된 CSV 파일을 활용하여 특정 목표에 맞는 이미지 분류 작업을 진행하셨습니다.

### 분류 목표

* **대상 카테고리:** **`home activities`**
* **분류 기준:** `activity_id`별 디렉토리 생성
* **원본 경로:** `C:\Users\HANSEI\Desktop\CMPark\PoseRecog\MPII\mpii_human_pose_v1\images`
* **저장 경로:** 현재 실행 폴더 내 **`home_activities_images`** 하위에 `activity_id` 폴더 생성

### 작업 요약

1.  **CSV 로드 및 필터링:** `mpii_activities_with_images.csv`를 로드하고, `category_name`이 **'home activities'**인 행만 필터링했습니다.
2.  **디렉토리 생성:** `OUTPUT_BASE_DIR` (`home_activities_images`) 아래에 각 고유한 `activity_id` 이름을 가진 하위 디렉토리를 생성했습니다.
3.  **파일 복사:** 필터링된 이미지 파일명과 `activity_id`를 기반으로, 원본 디렉토리에서 해당 이미지를 찾아 **`activity_id` 폴더**로 복사했습니다. (중복 복사 방지를 위해 고유 파일만 처리)

---

오늘 작업은 MPII 데이터셋의 까다로운 구조 문제를 해결하고, 활동 정보와 이미지 파일명을 성공적으로 결합한 후, 이를 바탕으로 데이터 분류 및 파일 정리 자동화까지 완료.

mpii_activities_with_images.csv :  

<img width="1586" height="1342" alt="image" src="https://github.com/user-attachments/assets/d80ab264-c650-4869-9ce9-d4da22380782" />

**'home activities'**인 행만 필터링 : 

<img width="1023" height="1236" alt="image" src="https://github.com/user-attachments/assets/0a246903-5f98-4ec8-a3b9-a8e7f9c20493" />

<img width="1128" height="1052" alt="image" src="https://github.com/user-attachments/assets/c1e57cc0-9c0e-41c8-8ea4-ed6f94a833aa" />








