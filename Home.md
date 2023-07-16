섹션 0. 강좌 소개
4 강 ∙ 21분
서론
미리보기
01:22
목차 / 개발 환경 및 선수 지식
미리보기
20:30
[수업 자료](https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B0%B0%EC%B9%98/unit/136186)
[소스 코드](https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B0%B0%EC%B9%98/unit/136188)
섹션 1. 스프링 배치 소개
1 강 ∙ 17분
개요 및 아키텍처
미리보기
17:59
섹션 2. 스프링 배치 시작
5 강 ∙ 1시간 43분
목차 소개
미리보기
01:07
프로젝트 구성 및 의존성 설정
미리보기
27:07
Hello Spring Batch 시작하기
미리보기
23:27
DB 스키마 생성 및 이해 (1)
32:16
DB 스키마 생성 및 이해 (2)
19:08
섹션 3. 스프링 배치 도메인 이해
11 강 ∙ 5시간 4분
목차 소개
미리보기
03:14
Job
미리보기
25:36
JobInstance
미리보기
30:47
JobParameter
32:31
JobExecution
25:10
Step
31:08
StepExecution
25:47
StepContribution
16:48
ExecutionContext
43:17
JobRepository
30:24
JobLauncher
39:51
섹션 4. 스프링 배치 실행 - Job
10 강 ∙ 3시간 17분
목차 소개
미리보기
01:03
배치 초기화 설정
미리보기
30:57
Job and Step 소개
04:57
JobBuilderFactory
39:12
SimpleJob - 개념 및 API 소개
31:55
SimpleJob - start() / next()
10:12
SimpleJob - validator()
30:04
SimpleJob - preventRestart()
13:59
SimpleJob - incrementer()
17:06
SimpleJob 아키텍처
18:12
섹션 5. 스프링 배치 실행 - Step
6 강 ∙ 2시간 24분
StepBuilderFactory
23:23
TaskletStep - 개념 및 API 소개
35:47
TaskletStep - tasklet()
13:16
TaskletStep - startLimit() / allowStartIfComplete()
17:22
TaskletStep 아키텍처
19:11
JobStep
35:16
섹션 6. 스프링 배치 실행 - Flow
13 강 ∙ 6시간 8분
FlowJob - 개념 및 API 소개
33:28
FlowJob - start() / next()
12:50
Transition - 배치상태 유형 (BatchStatus / ExitStatus / FlowExecutionStatus)
34:29
Transition - on() / to() / stop(), fail(), end(), stopAndRestart()
46:05
사용자 정의 ExitStatus
25:36
JobExecutionDecider
26:53
FlowJob 아키텍처
18:22
SimpleFlow - 개념 및 API 소개
24:28
SimpleFlow 예제
16:15
SimpleFlow 아키텍처
48:37
FlowStep
13:44
@JobScope / @StepScope - 기본개념 및 설정
31:27
@JobScope / @StepScope 아키텍처
36:19
섹션 7. 스프링 배치 청크 프로세스 이해
7 강 ∙ 3시간 38분
목차 소개
02:28
Chunk
29:32
ChunkOrientedTasklet - 개념 및 API 소개
41:11
ChunkOrientedTasklet - ChunkProvider / ChunkProcessor
44:40
ItemReader / ItemWriter / ItemProcessor 이해
44:12
ItemStream
38:19
Chunk Process 아키텍처
18:05
섹션 8. 스프링 배치 청크 프로세스 활용 - ItemReader
14 강 ∙ 4시간 32분
목차 소개
02:23
FlatFileItemReader - 개념 및 API 소개
54:53
FlatFileItemReader - delimetedlinetokenizer
15:58
FlatFileItemReader - fixedlengthtokenizer
16:43
FlatFileItemReader - Exception Handling
09:56
XML StaxEventItemReader - 개념 및 API 소개
13:56
XML StaxEventItemReader -예제
15:17
JsonItemReader
08:39
DB - Cursor & Paging 이해
13:47
DB - JdbcCursorItemReader
30:37
DB - JpaCursorItemReader
18:46
DB - JdbcPagingItemReader
33:54
DB - JpaPagingItemReader
25:38
ItemReaderAdapter
12:32
섹션 9. 스프링 배치 청크 프로세스 활용 - ItemWriter
8 강 ∙ 1시간 48분
FlatFileItemWriter - 개념 및 API 소개
12:51
FlatFileItemWriter - delimeted
21:09
FlatFileItemWriter - format
06:20
XML StaxEventItemWriter
15:34
JsonFileItemWriter
05:57
DB - JdbcBatchItemWriter
19:12
DB - JpaItemWriter
15:31
ItemWriterAdapter
11:30
섹션 10. 스프링 배치 청크 프로세스 활용 - ItemProcessor
2 강 ∙ 39분
CompositeItemProcessor
13:43
ClassifierCompositeItemProcessor
25:47
섹션 11. 스프링 배치 반복 및 오류 제어
8 강 ∙ 4시간 32분
목차 소개
02:32
Repeat
49:04
FaultTolerant
31:50
Skip
56:05
Retry (1)
57:02
Retry (2)
25:18
Retry (3)
35:57
Skip & Retry 아키텍처
14:56
섹션 12. 스프링 배치 멀티 스레드 프로세싱
7 강 ∙ 4시간 34분
기본 개념
22:49
AsyncItemProcessor / AsyncItemWriter
48:59
Multi-threaded Step
53:28
Parallel Steps
42:33
Partitioning (1)
37:45
Partitioning (2)
51:21
SynchronizedItemStreamReader
17:40
섹션 13. 스프링 배치 이벤트 리스너
4 강 ∙ 1시간 30분
기본개념
10:33
JobExecutionListener / StepExecutionListener
23:00
ChunkListener / ItemReadListener /ItemProcessListener /ItemWriteListener
21:16
SkipListener & RetryListener
36:07
섹션 14. 스프링 배치 테스트 및 운영
2 강 ∙ 1시간 9분
Spring Batch Test
26:11
JobExplorer / JobRegistry / JobOperator
43:16
섹션 15. 실전! 스프링 배치 어플리케이션 개발
7 강 ∙ 3시간 16분
어플리케이션 예제 (1)
07:24
어플리케이션 예제 (2)
27:16
어플리케이션 예제 (3)
30:28
어플리케이션 예제 (4)
59:04
어플리케이션 예제 (5)
20:20
어플리케이션 예제 (6)
27:23
어플리케이션 예제 (7)
24:47
섹션 16. 강좌 마무리
1 강 ∙ 13분
정리
13:16
