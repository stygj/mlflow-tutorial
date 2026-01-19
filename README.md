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


# 다음 학습
- mlflow를 활용하여 모델 서빙