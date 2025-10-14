## 링크 : https://github.com/cvdfoundation/kinetics-dataset

## 💾 Kinetics-600 다운로드 과정 기록 및 해결책 요약

이 기록은 **Windows 환경의 구형 `wget`에서 발생한 문제를 해결하고, WSL (Windows Subsystem for Linux, Linux용 Windows 하위 시스템) 환경을 구축하여 데이터 다운로드를 성공적으로 시작**한 과정을 담고 있습니다.

### 1\. 초기 문제 발생: `wget.exe` 명령 인식 오류

  * **문제 1:** `wget.exe`가 현재 PowerShell 경로(`PS G:\>`)에서 인식되지 않음.
      * **해결책:** `wget.exe` 파일을 `G:\` 드라이브로 복사하고 `.\wget.exe` 명령을 사용하여 **현재 디렉터리**에서 직접 실행하도록 조치.

-----

### 2\. 치명적인 문제 발생: TLS/SSL 보안 연결 오류

  * **오류 메시지:** `error:1407742E:SSL routines:SSL23_GET_SERVER_HELLO:tlsv1 alert protocol version`
  * **원인:** Windows에서 사용한 \*\*GnuWin32 버전의 `wget` (1.11.4)\*\*이 너무 오래되어, Amazon S3 서버가 요구하는 **최신 TLSv1.2 이상 보안 프로토콜을 지원하지 못함**.
  * **추가 조치 (선택적):** URL에 포함된 공백 문자를 \*\*`%20`\*\*으로 수정했습니다. (Kinetics 파일 이름에는 공백이 포함되어 있어 Windows `wget` 실행 시 오류를 유발할 수 있음)

-----

### 3\. 최종 해결책: WSL 환경 구축 및 `wget` 재실행

구형 `wget`의 TLS 문제를 해결하기 위해 **최신 `wget`을 사용할 수 있는 Linux 환경(WSL)을 구축**했습니다.

| 단계 | 실행 명령어 (PowerShell) | 실행 명령어 (WSL 터미널) | 결과 |
| :--- | :--- | :--- | :--- |
| **WSL 설치** | `wsl --install -d Ubuntu-24.04` | (실행 불가) | WSL 코어 및 **Ubuntu 24.04 LTS** 설치 완료. |
| **사용자 설정** | `wsl -d Ubuntu-24.04` 실행 후 프롬프트에서<br>\*\*`Enter new UNIX username:`\*\*와 **`New password:`** 설정 | (실행 불가) | 리눅스 사용자 계정 (`dhryu`) 설정 완료. |
| **G 드라이브 이동** | (실행 불가) | `cd /mnt/g/` | **Windows G:\\ 드라이브**로 작업 경로 변경 성공. |
| **다운로드 실행** | (실행 불가) | `wget -c -i k600_val_path.txt` | **TLS 오류 없이** 데이터 다운로드 성공적으로 시작. |

**핵심 결론:** 대용량 파일 다운로드 및 최신 보안 프로토콜을 요구하는 작업에는 **WSL 환경**을 사용하는 것이 Windows 네이티브 환경의 구형 도구보다 훨씬 안정적이며 권장됨