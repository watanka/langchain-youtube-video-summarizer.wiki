# Langchain-Youtube-video-Summarizer
## 개요
[유튜브 보는 것도 지겹다! - 유튜브 영상 요약 인공지능 만들어볼까요?](https://www.youtube.com/watch?v=g77Ob5_hPKE) 본 후, 이를 API로 서빙해봐야겠다라는 생각이 들었습니다. 주피터 노트북도 간편하고 좋지만, **모든 기술은 실제 서비스로 적용되어야 가치가 발생**할 테니까요. 
대략적인 구조는 다음과 같습니다.
<img width="1200" alt="스크린샷 2023-11-04 오후 5 17 51" src="https://github.com/watanka/langchain-youtube-video-summarizer/assets/38347743/103009d1-05a1-4cbb-8a4c-48fd43bca04e">


1. youtube url 링크를 입력하면, url 링크로부터 동영상을 mp3 파일로 다운로드 받습니다. 
2. mp3 파일은 OpenAI의 Whisper 모델의 인풋값으로 들어가서 txt파일로 변환(transcribe)됩니다. (음성 -> 텍스트)
3. 텍스트 파일은 다시 langchain의 summary_chain 중 [MapReduce](https://python.langchain.com/docs/modules/chains/document/map_reduce) 기능을 사용해 텍스트 파일을 요약합니다. (MapReduce에 대한 내용은 아래에서 좀 더 자세히 다루도록 하겠습니다.)
어떻게 하면 효율적이고, 안정적으로 랭체인 모델을 서빙할 수 있을지 고민하면서 프로젝트를 진행했습니다.
---
## 사용방법
---
## 프로젝트 진행과정

### CI/CD
코드가 적을 때는 수동으로 일일이 확인하면 되지만, 프로젝트를 진행할수록 코드의 양과 확인해야하는 부분들이 많아집니다.
한 번 서버를 가동시킬 때 걸리는 시간이 못 해도 1분 이상은 되는 것 같은데, 정말 짜잘한 문법 에러 때문에 다시 서버를 가동해야한다면 그만큼 화나는 일도 없을 겁니다. 
<img width="450" alt="image" src="https://github.com/watanka/langchain-youtube-video-summarizer/assets/38347743/d7761807-0cd3-40cd-b20e-a76f6e436807">
#### linter  
커밋 전에 pre-commit과 pull request 시에 `flake8`을 사용하여 문법 확인했습니다.


#### Test Code
ML 모델에서의 테스트 코드는 어떤 형식일까요? 

#### Deployment
배포는 아마 구성한 CI/CD중 가장 시간이 오래 걸리는 부분이 아닐까 싶습니다. 그만큼 시간을 많이 절약할 수 있다는 뜻이기도 하구요.


---
### 사용자 경험을 개선하기 위한 설계
<img width="1654" alt="스크린샷 2023-11-04 오후 5 27 55" src="https://github.com/watanka/langchain-youtube-video-summarizer/assets/38347743/62bb846f-8f60-4639-b8c1-e6feb99028f2">
처음 설계했을 때는 프록시 서버를 앞에 두고, 동영상의 대사를 읽어오는 transcriber 서버와 transcription을 랭체인을 통해 요약하는 summarizer 서버로 요청을 전달하는 형식이였습니다. 하지만, 각각 서버로의 요청이 생각보다 오래 걸리는 경우, 사용자 경험의 퀄리티가 떨어질 것을 우려해 설계를 바꾸었습니다. 프록시 서버로부터 요청이 들어오면, 우선적으로 요청을 작업큐에 등록하고, 우선 등록했다는 응답을 전해주는 방식으로 교체했습니다. 이를 위해서, 작업큐로 사용할 레디스 서버를 두었고, 레디스 서버를 계속 모니터링하고, 작업큐가 발견될 시, transcriber와 summarizer 서버에 요청을 전달하는 backend 서버를 추가적으로 두었습니다. 설계 자체는 조금 더 복잡해졌지만, 사용자 입장에서 보았을 때는 더 안정적이고, 나은 사용자 경험을 갖을 수 있도록 구성했습니다.

개선을 위한 로그 수집
<img width="534" alt="image" src="https://github.com/watanka/langchain-youtube-video-summarizer/assets/38347743/e4ce545c-bbb9-4abd-8b94-d610abc70388">



A/B 테스트


비용 절감과 속도 개선을 위한 노력

초기 단계에서는 속도가 가장 큰 이슈였습니다.
1분짜리 영상을 요약하는데, 걸리는 추론 속도가 1분 이상이 걸리는 경우가 허다했습니다.

우선 만들어놓은 로그로 각각에 걸리는 시간들을 수집했습니다.

<img width="257" alt="image" src="https://github.com/watanka/langchain-youtube-video-summarizer/assets/38347743/335ad38b-2570-4b40-982d-da450e330448">

langchain openai의 성능은 우수하나, 비용적인 부분이 만만치 않았습니다. 이를 해소하기 위해, langchain의 엔진을 로컬에서 돌아갈만큼 메모리 비용이 작은 Llama-cpp로 대체했습니다.
