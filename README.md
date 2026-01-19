# 학습목표
우리가 어디가서 Ml을 경험했다고 말하기 위해 mlflow를 잘 써보자
 
# 학습 목차
1. 쿠버네티스를 띄우고, jupyter hub, mlflow를 올린다.
2. 빗버킷에 원격 레파지토리르 만들고 주피터 허브를 띄워서 연결한다.
3. 코드를 커밋히고 푸쉬한다.
4. 모델 실험 결과를 mlflow Tracking에 올린다.
5. 완성된 모델을 model registry에 등록한다.
6. mlflow의 서빙 기능을 활용해서 등록된 모델을 쿠버네티스에 배포한다. 


# Project Initial set (다 해놨음)
~~~shell
# 프로젝트 초기 세팅 
python -m venv .venv
source .venv/bin/activate
pip install uv
uv init
~~~

~~~shell
# 패키지 추가
uv add transformers
uv add mlflow
...
~~~

# Local Set 
- docker
- docker compose
- python
~~~shell
# 가상환경 세팅 & 페키지 설치
python -m venv .venv
source .venv/bin/activate
uv sync

# mlflow 구동
docker-compose up -d

# jupyter notebook kernel 선택
mlflow_tutorial.ipynb # select kernel .venv 어쩌구 선택
~~~

# 학습 순서
1. kcELECTRA-toxic-detector Fine Tunning 및 실험 결과 mlflow에 업로드

   학습 자료 : mlflow_tutorial_expreiment.ipynb, train.csv, test.csv

2. 실험 결과가 좋은 모델을 선정하여 Model Registry에 등록, Production으로 배포

   학습 자료 : mlflow_tutorial_registry.ipynb

3. mlflow에 배포된 모델을 내려받아 추론

   학습 자료 : mlflow_tutorial_registry.ipynb

4. mlflow를 활용하여 모델 서빙
   
   학습 자료 : mlflow_tutorial_serve.ipynb

# MLflow vs AWS SageMaker
| 단계 | MLflow 작업 내용 (학습 내용) | **SageMaker 대응 기능** | 세부 설명 |
| :--- | :--- | :--- | :--- |
| **1단계** | **Experiment Tracking**<br>Fine-Tuning 및 메트릭/파라미터 기록 | **SageMaker Experiments** | 모델 학습 과정에서 발생하는 각종 로그, 지표(Accuracy, Loss), 소스코드를 기록하고 비교 분석하는 단계입니다. |
| **2단계** | **Model Registry**<br>실험 완료된 모델 등록 및 상태 관리 | **SageMaker Model Registry** | 학습된 모델 아티팩트를 중앙에서 버전별로 관리하고, 배포 승인(Approved) 과정을 거치는 모델 저장소 역할을 합니다. |
| **3단계** | **Model Download/Load**<br>Registry에서 모델을 로드하여 추론 | **SageMaker Python SDK<br>(Model Object/Predictor)** | S3에 저장된 특정 버전의 모델을 인스턴스 메모리로 불러와 로컬 테스트나 검증용 추론 객체를 만드는 과정입니다. |
| **4단계** | **Model Serving**<br>REST API 형태의 서빙 서버 구축 | **SageMaker Inference<br>(Endpoints)** | 모델을 실시간 요청에 응답할 수 있는 HTTP API 엔드포인트로 배포하여 실제 서비스 환경을 구축하는 단계입니다. |