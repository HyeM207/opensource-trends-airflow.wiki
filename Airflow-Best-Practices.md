# New 2.7!

https://airflow.apache.org/blog/airflow-2.7.0/

- 클러스터 모니터링 할 수있는 기능 추가됨

# Best Practices

https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html#communication

> 2.7.0 버전 기준
> 

### 커스텀 operator/hook 만들기

- BaseOperators 상속 받아서 하면됨

### 로컬 파일 저장 금지

- Celery나 kubernetes executor같은 경우는 여러 클러스터에 분산되어 있어 로컬 저장하면 불러올 때가 문제임

### Top level Python code 피하기

- Import 는 사용하는 함수 안에서 사용하기
- 만든 함수가 계속 호출되지 않도록 하기
    - 확인하려면 python 명령어로 직접 실행해보면 앎

### Dynamic DAG Generation

- 비슷한 작업을 하는 것이 있을때는 다이나믹 DAG를 만들자

### Variables 불러오는 방식 조심

- Variables.get 방식이 아닌 `{{var.value.<variable_name> }}` 으로 불러오기

### Timetables

- 데이터베이스 연결할 때 **init** 함수의 파라미터가 아닌 그 함수 안에서 Variables.get() 할것

### DAG Trigger 룰 정의

- 표 참고
- 필요에 따라 실패에 따른 작업이 잇따를 수 있으니 설정해주면 좋음

### DAG 복잡성 줄이기

1. DAG 가 빨리 load 되도록하기
    1. Top-level Python code 피하기
    2. DAG Loader Test를 통해 DAG 로딩 시간을 체크하기 (`time`)
2. DAG 생성 구조를 간단하게 하기
3. 파일 마다 DAG 의 수를 작게 하기
4. 파이썬 코드를 효율적으로 작성하기

### DAG Test 하기

1. DAG Loader Test
2. Unit tests
    1. DagBag, HttpSensor, Mocking 등 이용해서 테스트 코드 작성하기

### Upgrades / Downgrades

1. 데이터베이스 백업하기
2. 유지보수 동안 스케줄러 사용 (`[scheduler] > use_job_schedule`) 을 False 로 두기
3. DAG에 통합테스트 두기
4. 업그레이드 하기 전에 data prune하기 

### 충돌 및 복잡한 파이썬 dependencies 핸들링

1. `PythonVirtualenvOperator` 사용하기
2. `ExternalPythonOperator` 사용하기
3. `DockerOperator` 나 `KubernetesPodOperator` 사용하기
4. 여러개의 Docker Images 혹은 Celery Queues이용하기