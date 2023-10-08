# **[Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)**  
## 섹션 0. 강좌 소개
- 서론
- 목차 / 개발 환경 및 선수 지식
- https://github.com/onjsdnjs/spring-batch-lecture

## 섹션 1. 스프링 배치 소개
- 개요 및 아키텍처

## 섹션 2. 스프링 배치 시작
- 목차 소개
- 프로젝트 구성 및 의존성 설정
- Hello Spring Batch 시작하기
- DB 스키마 생성 및 이해 (1)
- DB 스키마 생성 및 이해 (2)

## 섹션 3. 스프링 배치 도메인 이해
- 목차 소개
- Job
- JobInstance
- JobParameter
- JobExecution
- Step
- StepExecution
- StepContribution
- ExecutionContext
- JobRepository
- JobLauncher

## 섹션 4. 스프링 배치 실행 - Job
- 목차 소개
- 배치 초기화 설정
- Job and Step 소개
- JobBuilderFactory
  - JobBuilder
    - SimpleJobBuilder  -> SimpleJob
    - FlowJobBuilder  -> FlowJob
- SimpleJob - 개념 및 API 소개
- SimpleJob - start() / next()
- SimpleJob - validator()
- SimpleJob - preventRestart()
- SimpleJob - incrementer()
- SimpleJob 아키텍처

## 섹션 5. 스프링 배치 실행 - Step
- StepBuilderFactory
  - StepBuilder
    - TaskletStepBuilder -> TaskletStep
    - SimpleStepBuilder  -> TaskletStep
    - PartitionStepBuilder -> PartitionStep
    - JobStepBuilder  -> JobStep
    - FlowStepBuilder  -> FlowStep
- TaskletStep - 개념 및 API 소개
- TaskletStep - tasklet()
- TaskletStep - startLimit() / allowStartIfComplete()
- TaskletStep 아키텍처
- JobStep

## 섹션 6. 스프링 배치 실행 - Flow
- FlowJob - 개념 및 API 소개
- FlowJob - start() / next()
- Transition - 배치 상태 유형
  - BatchStatus (COMPLETED, STARTING, STARTED, STOPPING, STOPPED, FAILED, ABANDONED, UNKNOWN)
  - ExitStatus (UNKNOWN, EXECUTING, COMPLETED, NOOP, FAILED, STOPPED)
  - FlowExecutionStatus (COMPLETED, STOPPED, FAILED, UNKNOWN)
  - SimpleJob
    - BatchStatus: 마지막 Step의 BatchStatus 값을 Job의 최종 BatchStatus 값으로 반영 
    - ExisStatus: 마지막 Step의 ExitStatus 값을 최종 ExitStatus 값으로 반
  - FlowJob
    - BatchStatus: 마지막 Flow의 FlowExecutionStatus 값을 Job의 최종 BatchStatus 값으로 반영
    - ExitStatus: 마지막 Flow의 FlowExecutionStatus 값을 Job의 최종 ExitStatus 값으로 반영
- Transition 
  - on() -> SimpleJob 에서 on() 호출하면 FlowJob으로 전환된다.
  - to()
  - job을 중단하거나 종료하는 Transition API
    - stop()
    - fail()
    - end() -> Step의 ExitStatus가 FAILED 이더라도 Job의 BatchStatus가 COMPLETED로 종료하도록 하며 이 때 Job의 재시작은 불가능함.
    - stopAndRestart()
- 사용자 정의 ExitStatus
  - Step의 최종 결과가 COMPLETED일지라도,
  - Step 결과에 대한 조건부가 정의되지 않은 경우에는 해당 Job을 Failed 처리한다.
- JobExecutionDecider
- FlowJob 아키텍처
- SimpleFlow - 개념 및 API 소개
- SimpleFlow 예제
- SimpleFlow 아키텍처
- FlowStep
- @JobScope / @StepScope - 기본개념 및 설정
- @JobScope / @StepScope 아키텍처

## 섹션 7. 스프링 배치 청크 프로세스 이해
- 목차 소개
- Chunk
  - 여러 개의 아이템을 묶은 하나의 덩어리, 블록을 의미한다.
  - 한번에 하나씩 아이템을 입력 받아 Chunk 단위로 덩어리로 만든 후 Chunk 단위로 트랜잭션을 처리함. 즉, Chunk 단위의 Commit과 Rollback이 이루어짐.
- ChunkOrientedTasklet - 개념 및 API 소개
- ChunkOrientedTasklet - ChunkProvider / ChunkProcessor
- ItemReader
  - 다양한 입력으로부터 데이터를 읽어서 제공하는 인터페이스
    - FlatFile - csv, txt
    - XML, Json
    - Database
    - JMS, RabbitMQ와 같은 Message Queuing 서비스
    - Custom Reader - 구현 시 멀티 스레드 환경에서 스레드에 안전하게 구현할 필요가 있음.
- ItemWriter
  - Chunk 단위로 데이터를 받아 일괄 출력 작업을 위한 인터페이스
  - 아이템 하나가 아닌 아이템 리스트를 전달 받는다. 
- ItemProcessor
  - 데이터를 출력하기 전에 데이터를 가공, 변형, 필터링하는 역할
  - ChunkOrientedTasklet 실행 시 선택적 요소이기 때문에 반드시 필요한 것은 아니다.
- ItemStream
  - ItmReader와 ItemWriter 처리 과정 중 상태를 저장하고 오류가 발생하면 해당 상태를 참조하여 실패한 곳에서 재 시작하도록 지원한다.
- Chunk Process 아키텍처

## 섹션 8. 스프링 배치 청크 프로세스 활용 - ItemReader
- 목차 소개
- FlatFileItemReader - 개념 및 API 소개
- FlatFileItemReader - delimetedlinetokenizer
- FlatFileItemReader - fixedlengthtokenizer
- FlatFileItemReader - Exception Handling
- XML StaxEventItemReader - 개념 및 API 소개
- XML StaxEventItemReader -예제
- JsonItemReader
- DB - Cursor & Paging 이해
- DB - JdbcCursorItemReader
- DB - JpaCursorItemReader
- DB - JdbcPagingItemReader
- DB - JpaPagingItemReader
- ItemReaderAdapter

## 섹션 9. 스프링 배치 청크 프로세스 활용 - ItemWriter
- FlatFileItemWriter - 개념 및 API 소개
- FlatFileItemWriter - delimeted
- FlatFileItemWriter - format
- XML StaxEventItemWriter
- JsonFileItemWriter
- DB - JdbcBatchItemWriter
- DB - JpaItemWriter
- ItemWriterAdapter

## 섹션 10. 스프링 배치 청크 프로세스 활용 - ItemProcessor
- CompositeItemProcessor
- ClassifierCompositeItemProcessor

## 섹션 11. 스프링 배치 반복 및 오류 제어
- 목차 소개
- Repeat
  - RepeatStatus
    - 스프링 배치의 처리가 끝나는지 판별하기 위한 열거형
      - RepeatStatus.CONTINUABLE
      - RepeatStatus.FINISHED
  - CompletionPolicy
    - RepeatTemplate의 iterate 메소드 안에서 반복을 중단할지 결정
    - 실행 횟수 또는 완료 시기, 오류 발생 시 할 작업에 대한 반복 여부 결정
    - 정상 종료를 알리는데 사용된다.
  - ExceptionHandler
    - RepeatCallback 안에서 예외가 발생하면 RepeatTempate가 ExceptionHandler를 참조해서 예외를 다시 던질지 여부 결정
    - 비정상 종료를 알리는데 사용된다.
- FaultTolerant
- Skip
- Retry (1)
- Retry (2)
- Retry (3)
- Skip & Retry 아키텍처

## 섹션 12. 스프링 배치 멀티 스레드 프로세싱
- 기본 개념
  - AsyncItemProcessor / AsyncItemWriter `->하나의 Step 내에서 병렬 처리`
    - ItemProcessor에게 별도의 스레드가 할당되어 작업을 처리하는 방식
  - Multi-threaded Step `->하나의 Step 내에서 병렬 처리`
    - Step 내 Chunk 구조인 ItemReader, ItemProcessor, ItemWriter 마다 스레드가 할당되어 실행하는 방법
  - Remote Chunking `->Spring Integration과 같이 학습 필요`
    - 분산환경처럼 Step 처리가 여러 프로세스로 분할되어 외부의 다른 서버로 전송되어 처리하는 방식
  - Parallel Steps `->여러 Step을 병렬로 실행`
    - Step 마다 스레드가 할당되어 여러개의 Step을 병렬로 실행하는 방법
  - Partitioning `->여러 Step을 병렬로 실행`
    - Master/Slave 방식으로 Master가 데이터를 파티셔닝한 다음 각 파티션에게 스레드를 할당하여 Slave가 독립적으로 작동하는 방식 
- AsyncItemProcessor / AsyncItemWriter
- Multi-threaded Step
- Parallel Steps
- Partitioning (1)
- Partitioning (2)
- SynchronizedItemStreamReader

## 섹션 13. 스프링 배치 이벤트 리스너
- 기본 개념
  - 구현 방법
    - Annoation 방식
    - Interface 방식
  - Listener 등록 시 Object 타입으로도 등록이 가능하다.
- JobExecutionListener
  - Job의 성공 여부와 상관없이 호출된다.
  - 성공/실패 여부는 JobExecution을 통해 알 수 있다.
- StepExecutionListener
  - Job/Step의 성공 여부와 상관없이 호출된다.
  - 성공/실패 여부는 StepExecution을 통해 알 수 있다.
  - ExitStatus를 변경하면 최종 종료 코드로 반영된다.
- ChunkListener / ItemReadListener /ItemProcessListener /ItemWriteListener
- SkipListener & RetryListener

## 섹션 14. 스프링 배치 테스트 및 운영
- @SpringBatchTest
  - 자동으로 ApplicationContext에 테스트에 필요한 여러 유틸 Bean을 등록해 주는 Annotation
    - JobLauncherTestUtils
    - JobRepositoryTestUtils
    - StepScopeTestExecutionListener
    - JobScopeTestExecutionListener
- JobExplorer
  - JobRepository의 readonly 버전
  - 실행 중인 Job의 실행 정보인 JobExecution 또는 Step의 실행 정보인 StepExecution을 조회할 수 있다.
- JobRegistry
  - 생성된 Job을 자동으로 등록, 추적 및 관리하며 여러 곳에서 job을 생성한 경우 ApplicationContext에서 job을 수집해서 사용할 수 있다.
- JobOperator
  - JobExplorer, JobRepository, JobRegistry, JobLauncher를 포함하고 있으며 배치의 중단, 재시작, job 요약 등의 모니터링이 가능하다.

## 섹션 15. 실전! 스프링 배치 어플리케이션 개발
- 어플리케이션 예제 (1)
- 어플리케이션 예제 (2)
- 어플리케이션 예제 (3)
- 어플리케이션 예제 (4)
- 어플리케이션 예제 (5)
- 어플리케이션 예제 (6)
- 어플리케이션 예제 (7)

## 섹션 16. 강좌 마무리