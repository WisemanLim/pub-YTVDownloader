# YTVDownloader

YouTube 비디오 다운로드 도구입니다.

## 개요

pytube를 사용하여 YouTube 비디오, 플레이리스트, 채널의 비디오를 다운로드하고 MP3로 변환할 수 있는 도구입니다.

## 주요 기능

- 단일 비디오 다운로드
- 플레이리스트 다운로드
- 채널 전체 비디오 다운로드
- 오디오만 추출 (MP3)
- 비디오만 추출 (MP4, 오디오 제외)
- MP4 to MP3 변환

## 사용 방법

```bash
python YTVDownloader.py
```

실행 후 다음 옵션을 선택하세요:
1. `playlist`: 플레이리스트 다운로드
2. `video`: 단일 비디오 다운로드
3. `channel`: 채널 전체 다운로드
4. `voice`: 오디오만 추출
5. `picture`: 비디오만 추출

## 요구사항

- Python 3.12
- pytube
- moviepy (MP3 변환용)
- ffmpeg (moviepy 의존성)

## 설치

### uv 설치

#### Windows
```powershell
# PowerShell에서 실행
irm https://astral.sh/uv/install.ps1 | iex
```

#### macOS / Linux
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 터미널을 재시작하거나 다음 명령어로 PATH에 추가:
```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

### 가상환경 설정

```bash
# Python 3.12 가상환경 생성
uv venv --python 3.12

# 가상환경 활성화
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 패키지 설치

```bash
# uv를 사용한 패키지 설치
uv pip install -r requirements.txt

# ffmpeg 설치 (macOS)
brew install ffmpeg

# ffmpeg 설치 (Ubuntu/Debian)
sudo apt-get install ffmpeg
```

## 파일 구조

- `YTVDownloader.py`: 메인 다운로드 스크립트
- `mp4Tomp3.py`: MP4 to MP3 변환 유틸리티

## 사용 예제

### 플레이리스트 다운로드
```
Enter 1.playlist to download playlist; 
2.video to download a video 
3.channel to download all videos from a channel 
4.voice for only voice file 
5.picture for picture only 
1
Enter the url for whole playlist : https://www.youtube.com/playlist?list=...
Enter sub directory of target(only name) : my_playlist
Are you want to convert mp4 to mp3(y/[N]) : y
```

## 주의사항

- YouTube의 서비스 약관을 준수하세요.
- 저작권이 있는 콘텐츠의 다운로드는 제한될 수 있습니다.
- pytube는 YouTube API 변경에 따라 작동하지 않을 수 있습니다.

## 문제 해결

### SSL 인증서 오류
SSL 검증은 항상 활성화되어 있습니다. `CERTIFICATE_VERIFY_FAILED` 오류가 발생하면 검증을 끄지 말고 인증서를 설치하세요(macOS python.org 배포판: `Install Certificates.command` 실행).

### pytube 오류
YouTube API 변경으로 인해 pytube가 작동하지 않을 수 있습니다. 최신 버전으로 업데이트하거나 대체 라이브러리를 사용하세요.

---

해당 프로젝트는 Examples-Python의 Private Repository에서 공개 가능한 수준의 소스를 Public Repository로 변환한 것입니다.

