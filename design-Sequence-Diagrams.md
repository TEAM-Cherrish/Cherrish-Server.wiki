# 시퀀스 다이어그램

# 1. 온보딩 프로필 생성

## API 정보

- **Method**: POST
- **Path**: `/api/onboarding/profiles`
- **Auth**: Not Required

## 처리 흐름

1. 이름, 나이 입력 검증
2. User 엔티티 생성 및 저장
3. 생성된 사용자 ID 반환

```mermaid
sequenceDiagram
    actor Client
    participant Controller as OnboardingController
    participant Service as OnboardingService
    participant UserRepo as UserRepository
    participant DB as Database

    Client->>Controller: POST /api/onboarding/profiles
    activate Controller

    Note over Controller: @Valid 검증<br/>(name 필수, age: 1-150)

    alt 입력값 오류
        Controller-->>Client: 400 Bad Request (C001)
    end

    Controller->>Service: createProfile(request)
    activate Service

    Note over Service: @Transactional

    alt 나이 범위 오류 (1-150 밖)
        Service-->>Controller: UserException (U003)
        Controller-->>Client: 400 Bad Request (U003)
    end

    Note over Service: User 엔티티 생성
    Service->>Service: User.builder()<br/>.name(name)<br/>.age(age)<br/>.build()

    Service->>UserRepo: save(user)
    activate UserRepo
    UserRepo->>DB: INSERT INTO users<br/>(name, age, created_at, updated_at)
    DB-->>UserRepo: User (with ID)
    UserRepo-->>Service: User
    deactivate UserRepo

    Note over Service: Response DTO 생성
    Service->>Service: OnboardingResponseDto.of(<br/>userId, name, createdAt)

    Service-->>Controller: OnboardingResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

## 검증 사항

- **이름**: 필수, 최대 50자
- **나이**: 1-150세

## 에러 코드

- **C001**: 입력값이 올바르지 않습니다
- **U002**: 유효하지 않은 사용자 이름입니다
- **U003**: 유효하지 않은 나이입니다 (1-150세)

# 2. 메인 대시보드 조회

## API 정보

- **Method**: GET
- **Path**: `/api/main-dashboard`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 사용자 존재 확인
2. 활성 챌린지 조회 (체리 레벨, 달성률 계산)
3. 다운타임 진행 중인 최근 시술 조회 (단계별/시간순 정렬)
4. 예정된 시술 조회 (날짜별 그룹핑, 최대 3개 날짜)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as MainDashboardController
    participant Facade as MainDashboardFacade
    participant UserRepo as UserRepository
    participant ChallengeRepo as ChallengeRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant ProcedureRepo as UserProcedureRepository
    participant DB as Database

    Client->>Controller: GET /api/main-dashboard
    activate Controller
    Note over Controller: X-User-Id Header로 userId 획득

    Controller->>Facade: getMainDashboard(userId)
    activate Facade

    Facade->>UserRepo: findById(userId)
    activate UserRepo
    UserRepo->>DB: SELECT * FROM users WHERE id = ?
    DB-->>UserRepo: User
    UserRepo-->>Facade: Optional<User>
    deactivate UserRepo

    alt User 없음
        Facade-->>Controller: UserException (U001)
        Controller-->>Client: 404 Not Found (U001)
    end

    Note over Facade: 활성 챌린지 조회
    Facade->>ChallengeRepo: findByUserIdAndIsActive(userId, true)
    activate ChallengeRepo
    ChallengeRepo->>DB: SELECT * FROM challenges<br/>WHERE user_id = ? AND is_active = true
    DB-->>ChallengeRepo: Challenge
    ChallengeRepo-->>Facade: Optional<Challenge>
    deactivate ChallengeRepo

    alt Challenge 존재
        Facade->>StatisticsRepo: findByChallengeId(challengeId)
        activate StatisticsRepo
        StatisticsRepo->>DB: SELECT * FROM challenge_statistics
        DB-->>StatisticsRepo: ChallengeStatistics
        StatisticsRepo-->>Facade: Optional<ChallengeStatistics>
        deactivate StatisticsRepo

        Note over Facade: 달성률 및 체리 레벨 계산<br/>challengeRate = (completedCount / totalCount) * 100<br/>cherryLevel = calculateLevel(rate)<br/>- 0-25%: 레벨 1<br/>- 26-50%: 레벨 2<br/>- 51-75%: 레벨 3<br/>- 76-100%: 레벨 4
    end

    Note over Facade: 다운타임 진행 중인 시술 조회
    Facade->>ProcedureRepo: findRecentProceduresInDowntime(userId)
    activate ProcedureRepo
    ProcedureRepo->>DB: SELECT up.*, p.*<br/>FROM user_procedures up<br/>JOIN procedures p ON up.procedure_id = p.id<br/>WHERE up.user_id = ?<br/>AND up.scheduled_at < NOW()<br/>AND DATEDIFF(NOW(), up.scheduled_at) <= up.downtime_days<br/>ORDER BY currentPhase, scheduled_at DESC
    DB-->>ProcedureRepo: List<UserProcedure>
    ProcedureRepo-->>Facade: List<UserProcedure>
    deactivate ProcedureRepo

    Note over Facade: 각 시술의 현재 단계 계산<br/>daysSince = DAYS_BETWEEN(scheduledAt, now) + 1<br/>currentPhase 계산:<br/>- 첫 1/3: SENSITIVE<br/>- 중간 1/3: CAUTION<br/>- 마지막 1/3: RECOVERY

    Note over Facade: 예정된 시술 조회
    Facade->>ProcedureRepo: findUpcomingProcedures(userId)
    activate ProcedureRepo
    ProcedureRepo->>DB: SELECT up.*, p.*<br/>FROM user_procedures up<br/>JOIN procedures p ON up.procedure_id = p.id<br/>WHERE up.user_id = ?<br/>AND up.scheduled_at >= NOW()<br/>ORDER BY up.scheduled_at ASC
    DB-->>ProcedureRepo: List<UserProcedure>
    ProcedureRepo-->>Facade: List<UserProcedure>
    deactivate ProcedureRepo

    Note over Facade: 날짜별 그룹핑 (최대 3개 날짜)<br/>같은 날짜의 시술:<br/>- count: 시술 개수<br/>- name: 가장 긴 다운타임의 시술명<br/>- dDay: DAYS_BETWEEN(today, date)

    Note over Facade: MainDashboardResponse 생성
    Facade->>Facade: MainDashboardResponseDto.of(<br/>date, dayOfWeek, challengeName,<br/>cherryLevel, challengeRate,<br/>recentProcedures, upcomingProcedures)

    Facade-->>Controller: MainDashboardResponseDto
    deactivate Facade

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

## 비즈니스 로직

### 체리 레벨 계산

```
- 0-25%: 레벨 1
- 26-50%: 레벨 2
- 51-75%: 레벨 3
- 76-100%: 레벨 4
- 활성 챌린지 없음: 레벨 0
```

### 다운타임 단계 (currentPhase)

```
다운타임 일수를 3으로 나눈 기간별:
- SENSITIVE: 첫 1/3 기간
- CAUTION: 중간 1/3 기간
- RECOVERY: 마지막 1/3 기간
```

### recentProcedures 정렬

```
1순위: 단계별 (SENSITIVE > CAUTION > RECOVERY)
2순위: 같은 단계 내에서 최근 시술 순
```

## 에러 코드

- **U001**: 사용자를 찾을 수 없습니다

# 3. 월별 캘린더 조회

## API 정보

- **Method**: GET
- **Path**: `/api/calendar/monthly?year={year}&month={month}`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 월 범위 검증 (1-12)
2. 해당 월의 일자별 시술 개수 집계

```mermaid
sequenceDiagram
    actor Client
    participant Controller as CalendarController
    participant Service as CalendarService
    participant UserProcedureRepo as UserProcedureRepository
    participant DB as Database

    Client->>Controller: GET /api/calendar/monthly?year=2026&month=1
    activate Controller
    Note over Controller: X-User-Id Header

    alt month < 1 || month > 12
        Controller-->>Client: 400 Bad Request (C001)
    end

    Controller->>Service: getMonthlyCalendar(userId, year, month)
    activate Service

    Note over Service: 월 범위 계산<br/>startDate = LocalDate.of(year, month, 1)<br/>endDate = startDate.plusMonths(1).minusDays(1)

    Service->>UserProcedureRepo: countProceduresByDateInMonth(userId, startDate, endDate)
    activate UserProcedureRepo
    UserProcedureRepo->>DB: SELECT DAY(scheduled_at) as day,<br/>       COUNT(*) as count<br/>FROM user_procedures<br/>WHERE user_id = ?<br/>AND scheduled_at BETWEEN ? AND ?<br/>GROUP BY DAY(scheduled_at)
    DB-->>UserProcedureRepo: Map<Integer, Long>
    UserProcedureRepo-->>Service: Map<Integer, Long>
    deactivate UserProcedureRepo

    Note over Service: Response 생성<br/>dailyProcedureCounts: {1: 2, 5: 1, 10: 3}

    Service-->>Controller: CalendarMonthlyResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

---

# 4. 일자별 시술 상세 조회

## API 정보

- **Method**: GET
- **Path**: `/api/calendar/daily?date={date}`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 특정 날짜의 시술 목록 조회
2. 시술 정보와 다운타임 포함하여 반환

```mermaid
sequenceDiagram
    actor Client
    participant Controller as CalendarController
    participant Service as CalendarService
    participant UserProcedureRepo as UserProcedureRepository
    participant DB as Database

    Client->>Controller: GET /api/calendar/daily?date=2026-01-15
    activate Controller
    Note over Controller: X-User-Id Header

    Controller->>Service: getDailyCalendar(userId, date)
    activate Service

    Service->>UserProcedureRepo: findByUserIdAndDate(userId, date)
    activate UserProcedureRepo
    UserProcedureRepo->>DB: SELECT up.*, p.*<br/>FROM user_procedures up<br/>JOIN procedures p ON up.procedure_id = p.id<br/>WHERE up.user_id = ?<br/>AND DATE(up.scheduled_at) = ?<br/>ORDER BY up.scheduled_at ASC
    DB-->>UserProcedureRepo: List<UserProcedure>
    UserProcedureRepo-->>Service: List<UserProcedure>
    deactivate UserProcedureRepo

    Note over Service: Response 생성<br/>eventCount: 시술 개수<br/>events: 시술 목록 (type: "PROCEDURE")

    Service-->>Controller: CalendarDailyResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

---

# 5. 시술 다운타임 상세 조회

## API 정보

- **Method**: GET
- **Path**: `/api/calendar/events/{id}/downtime`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 시술 조회 및 권한 확인
2. 다운타임 기간 계산 (민감기/주의기/회복기)

```mermaid
sequenceDiagram
    actor Client
    participant Controller as CalendarController
    participant Service as CalendarService
    participant UserProcedureRepo as UserProcedureRepository
    participant DB as Database

    Client->>Controller: GET /api/calendar/events/123/downtime
    activate Controller
    Note over Controller: X-User-Id Header

    alt id <= 0
        Controller-->>Client: 400 Bad Request (C001)
    end

    Controller->>Service: getProcedureDowntime(userId, userProcedureId)
    activate Service

    Service->>UserProcedureRepo: findById(userProcedureId)
    activate UserProcedureRepo
    UserProcedureRepo->>DB: SELECT up.*, p.*<br/>FROM user_procedures up<br/>JOIN procedures p ON up.procedure_id = p.id<br/>WHERE up.id = ?
    DB-->>UserProcedureRepo: UserProcedure
    UserProcedureRepo-->>Service: Optional<UserProcedure>
    deactivate UserProcedureRepo

    alt UserProcedure 없음
        Service-->>Controller: UserProcedureException (UP002)
        Controller-->>Client: 404 Not Found (UP002)
    end

    Note over Service: 권한 검증
    alt userProcedure.userId != userId
        Service-->>Controller: UserProcedureException (FORBIDDEN)
        Controller-->>Client: 403 Forbidden
    end

    Note over Service: 다운타임 기간 계산<br/><br/>downtimeDays를 3으로 나눔<br/>몫 = period, 나머지 = remainder<br/><br/>sensitiveDays = period + (remainder >= 1 ? 1 : 0)<br/>cautionDays = period + (remainder >= 2 ? 1 : 0)<br/>recoveryDays = period<br/><br/>예: 7일 = 7÷3 = 2...1<br/>- 민감기: 3일 (2+1)<br/>- 주의기: 2일<br/>- 회복기: 2일

    Note over Service: Response 생성<br/>downtimeDays: 다운타임(일)<br/>recoveryTargetDate: 회복 목표일<br/>sensitiveDays: [날짜 배열]<br/>cautionDays: [날짜 배열]<br/>recoveryDays: [날짜 배열]

    Service-->>Controller: ProcedureDowntimeResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

## 다운타임 계산 규칙

```
다운타임 일수를 3으로 나눔:
- 나머지 0: 균등 분할
- 나머지 1: 민감기에 1일 추가
- 나머지 2: 민감기, 주의기에 각 1일 추가

예시:
7일 = 7÷3 = 2...1
→ 민감기 3일, 주의기 2일, 회복기 2일

8일 = 8÷3 = 2...2
→ 민감기 3일, 주의기 3일, 회복기 2일
```

## 에러 코드

- **C001**: 입력값이 올바르지 않습니다 (id가 0 이하)
- **U001**: 사용자를 찾을 수 없습니다
- **UP001**: 다운타임 일수는 0일 이상 30일 이하여야 합니다
- **UP002**: 시술 일정을 찾을 수 없습니다

# 6. 피부 고민 목록 조회

## API 정보

- **Method**: GET
- **Path**: `/api/worries`
- **Auth**: Not Required

## 처리 흐름

1. 전체 피부 고민 목록 조회

```mermaid
sequenceDiagram
    actor Client
    participant Controller as WorryController
    participant Service as WorryService
    participant WorryRepo as WorryRepository
    participant DB as Database

    Client->>Controller: GET /api/worries
    activate Controller

    Controller->>Service: getAllWorries()
    activate Service

    Service->>WorryRepo: findAll()
    activate WorryRepo
    WorryRepo->>DB: SELECT * FROM worries<br/>ORDER BY id ASC
    DB-->>WorryRepo: List<Worry>
    WorryRepo-->>Service: List<Worry>
    deactivate WorryRepo

    Note over Service: DTO 변환<br/>id, content

    Service-->>Controller: List<WorryResponseDto>
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

---

# 7. 시술 목록 조회

## API 정보

- **Method**: GET
- **Path**: `/api/procedures?keyword={keyword}&worryId={worryId}`
- **Auth**: Not Required

## 처리 흐름

1. 키워드 검색 (선택)
2. 피부 고민별 필터링 (선택)
3. 시술 목록 반환

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ProcedureController
    participant Service as ProcedureService
    participant ProcedureRepo as ProcedureRepository
    participant DB as Database

    Client->>Controller: GET /api/procedures?keyword=보톡스&worryId=1
    activate Controller

    Controller->>Service: getProcedures(keyword, worryId)
    activate Service

    alt keyword와 worryId 모두 제공
        Service->>ProcedureRepo: findByKeywordAndWorryId(keyword, worryId)
        activate ProcedureRepo
        ProcedureRepo->>DB: SELECT p.*<br/>FROM procedures p<br/>JOIN procedure_worries pw ON p.id = pw.procedure_id<br/>WHERE p.name LIKE %keyword%<br/>AND pw.worry_id = ?<br/>ORDER BY p.name ASC
        DB-->>ProcedureRepo: List<Procedure>
        ProcedureRepo-->>Service: List<Procedure>
        deactivate ProcedureRepo
    else keyword만 제공
        Service->>ProcedureRepo: findByKeyword(keyword)
        activate ProcedureRepo
        ProcedureRepo->>DB: SELECT * FROM procedures<br/>WHERE name LIKE %keyword%<br/>ORDER BY name ASC
        DB-->>ProcedureRepo: List<Procedure>
        ProcedureRepo-->>Service: List<Procedure>
        deactivate ProcedureRepo
    else worryId만 제공
        Service->>ProcedureRepo: findByWorryId(worryId)
        activate ProcedureRepo
        ProcedureRepo->>DB: SELECT p.*<br/>FROM procedures p<br/>JOIN procedure_worries pw ON p.id = pw.procedure_id<br/>WHERE pw.worry_id = ?<br/>ORDER BY p.name ASC
        DB-->>ProcedureRepo: List<Procedure>
        ProcedureRepo-->>Service: List<Procedure>
        deactivate ProcedureRepo
    else 파라미터 없음
        Service->>ProcedureRepo: findAll()
        activate ProcedureRepo
        ProcedureRepo->>DB: SELECT * FROM procedures<br/>ORDER BY name ASC
        DB-->>ProcedureRepo: List<Procedure>
        ProcedureRepo-->>Service: List<Procedure>
        deactivate ProcedureRepo
    end

    Note over Service: DTO 변환<br/>id, name, category,<br/>minDowntimeDays, maxDowntimeDays

    Service-->>Controller: ProcedureListResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

---

# 8. 시술 일정 추가

## API 정보

- **Method**: POST
- **Path**: `/api/user-procedures`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 시술 존재 여부 Batch 조회
2. 다운타임 범위 검증
3. Batch Insert로 일괄 저장

```mermaid
sequenceDiagram
    actor Client
    participant Controller as UserProcedureController
    participant Service as UserProcedureService
    participant UserRepo as UserRepository
    participant ProcedureRepo as ProcedureRepository
    participant UserProcedureRepo as UserProcedureRepository
    participant DB as Database

    Client->>Controller: POST /api/user-procedures
    activate Controller
    Note over Controller: X-User-Id Header (userId)

    Controller->>Service: createUserProcedures(userId, request)
    activate Service

    Note over Service: @Transactional

    Note over Service: 사용자 조회
    Service->>UserRepo: findById(userId)
    activate UserRepo
    UserRepo->>DB: SELECT * FROM users<br/>WHERE id = ?
    DB-->>UserRepo: User
    UserRepo-->>Service: Optional<User>
    deactivate UserRepo

    alt User 없음
        Service-->>Controller: UserException (U001)
        Controller-->>Client: 404 Not Found (U001)
    end

    Note over Service: procedureIds 추출
    Service->>Service: procedureIds = <br/>request.procedures.map(p -> p.procedureId)

    Note over Service: Batch 조회 (N+1 방지)
    Service->>ProcedureRepo: findAllById(procedureIds)
    activate ProcedureRepo
    ProcedureRepo->>DB: SELECT * FROM procedures<br/>WHERE id IN (?, ?, ...)
    DB-->>ProcedureRepo: List<Procedure>
    ProcedureRepo-->>Service: List<Procedure>
    deactivate ProcedureRepo

    Note over Service: 존재하지 않는 시술 검증
    alt 존재하지 않는 시술
        Service-->>Controller: ProcedureException (P003)
        Controller-->>Client: 404 Not Found (P003)
    end

    Note over Service: Map으로 변환 (ID -> Procedure)
    Service->>Service: procedureMap = toMap(procedures)

    Note over Service: UserProcedure 엔티티 생성
    loop 각 procedure request item
        Service->>Service: procedure = procedureMap.get(procedureId)

        Note over Service: 다운타임 범위 검증
        alt downtimeDays < 0
            Service-->>Controller: ProcedureException (P002)
            Controller-->>Client: 400 Bad Request (P002)
        end

        Service->>Service: userProcedures.add(<br/>UserProcedure.builder()<br/>.user(user)<br/>.procedure(procedure)<br/>.scheduledAt(request.scheduledAt)<br/>.downtimeDays(item.downtimeDays)<br/>.recoveryTargetDate(request.recoveryTargetDate)<br/>.build())
    end

    Note over Service: Batch Insert
    Service->>UserProcedureRepo: saveAll(userProcedures)
    activate UserProcedureRepo
    UserProcedureRepo->>DB: INSERT INTO user_procedures<br/>(user_id, procedure_id, scheduled_at, downtime_days, recovery_target_date)<br/>VALUES (?, ?, ?, ?, ?), (?, ?, ?, ?, ?), ...
    DB-->>UserProcedureRepo: List<UserProcedure>
    UserProcedureRepo-->>Service: List<UserProcedure>
    deactivate UserProcedureRepo

    Note over Service: Response 생성
    Service->>Service: toResponses(userProcedures)

    Service-->>Controller: UserProcedureCreateResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller
```

## 에러 코드

- **C001**: 입력값이 올바르지 않습니다
- **U001**: 사용자를 찾을 수 없습니다
- **P001**: 다운타임 범위가 유효하지 않습니다
- **P002**: 다운타임은 0 이상이어야 합니다
- **P003**: 시술을 찾을 수 없습니다

# 9. 홈케어 루틴 목록 조회

## API 정보

- **Method**: GET
- **Path**: `/api/challenges/homecare-routines`
- **Auth**: Not Required

## 처리 흐름

1. 전체 홈케어 루틴 목록 조회

```mermaid
sequenceDiagram
    actor Client
    participant Controller as HomecareRoutineController
    participant Service as HomecareRoutineService
    participant HomecareRepo as HomecareRoutineRepository
    participant DB as Database

    Client->>Controller: GET /api/challenges/homecare-routines
    activate Controller

    Controller->>Service: getAllHomecareRoutines()
    activate Service

    Service->>HomecareRepo: findAll()
    activate HomecareRepo
    HomecareRepo->>DB: SELECT * FROM homecare_routines<br/>ORDER BY id ASC
    DB-->>HomecareRepo: List<HomecareRoutine>
    HomecareRepo-->>Service: List<HomecareRoutine>
    deactivate HomecareRepo

    Note over Service: DTO 변환<br/>id, name, description

    Service-->>Controller: List<HomecareRoutineResponseDto>
    deactivate Service

    Controller-->>Client: 200 OK (CH008)
    deactivate Controller

```

---

# 10. AI 챌린지 추천

## API 정보

- **Method**: POST
- **Path**: `/api/challenges/ai-recommendations`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 홈케어 루틴 ID 검증
2. OpenAI API 호출하여 루틴 추천
3. 추천 결과 파싱 및 반환

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeRecommendationController
    participant Service as AiChallengeRecommendationService
    participant HomecareRepo as HomecareRoutineRepository
    participant PromptTemplate as ChallengePromptTemplate
    participant OpenAiClient as OpenAiClient
    participant OpenAI as OpenAI API
    participant DB as Database

    Client->>Controller: POST /api/challenges/ai-recommendations
    activate Controller
    Note over Controller: X-User-Id Header

    Controller->>Service: getAiRecommendation(userId, request)
    activate Service

    Note over Service: homecareRoutineId 검증 (1-6)
    alt homecareRoutineId < 1 || > 6
        Service-->>Controller: ChallengeException (CH001)
        Controller-->>Client: 400 Bad Request (CH001)
    end

    Note over Service: 홈케어 루틴 조회
    Service->>HomecareRepo: findById(homecareRoutineId)
    activate HomecareRepo
    HomecareRepo->>DB: SELECT * FROM homecare_routines<br/>WHERE id = ?
    DB-->>HomecareRepo: HomecareRoutine
    HomecareRepo-->>Service: Optional<HomecareRoutine>
    deactivate HomecareRepo

    Note over Service: 프롬프트 생성
    Service->>PromptTemplate: buildPrompt(homecareRoutine)
    activate PromptTemplate
    PromptTemplate-->>Service: prompt
    deactivate PromptTemplate

    Note over Service: OpenAI API 호출
    Service->>OpenAiClient: getChatCompletion(prompt)
    activate OpenAiClient

    OpenAiClient->>OpenAI: POST /v1/chat/completions<br/>{model: "gpt-4", messages: [...]}
    activate OpenAI

    alt API 호출 실패
        OpenAI-->>OpenAiClient: Error
        OpenAiClient-->>Service: AiClientException (AI001)
        Service-->>Controller: AiClientException (AI001)
        Controller-->>Client: 503 Service Unavailable (AI001)
    end

    OpenAI-->>OpenAiClient: AI Response
    deactivate OpenAI

    Note over OpenAiClient: 응답 파싱
    OpenAiClient->>OpenAiClient: parseRoutines(response)

    alt 파싱 실패
        OpenAiClient-->>Service: AiClientException (AI002)
        Service-->>Controller: AiClientException (AI002)
        Controller-->>Client: 500 Internal Server Error (AI002)
    end

    OpenAiClient-->>Service: List<String> routines
    deactivate OpenAiClient

    Note over Service: Response 생성<br/>challengeTitle, routines

    Service-->>Controller: AiRecommendationResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (CH007)
    deactivate Controller

```

---

# 11. 챌린지 생성

## API 정보

- **Method**: POST
- **Path**: `/api/challenges`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 활성 챌린지 중복 확인
2. 홈케어 루틴 검증
3. Challenge 생성
4. 7일간의 루틴 Batch 생성 (루틴 수 × 7일)
5. 통계 초기화

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeLifecycleController
    participant Facade as ChallengeCreationFacade
    participant ChallengeService as ChallengeService
    participant RoutineService as ChallengeRoutineService
    participant StatisticsService as ChallengeStatisticsService
    participant ChallengeRepo as ChallengeRepository
    participant HomecareRepo as HomecareRoutineRepository
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant DB as Database

    Client->>Controller: POST /api/challenges
    activate Controller
    Note over Controller: X-User-Id Header<br/>@Valid (routineNames: 1-10개)

    alt routineNames > 10개
        Controller-->>Client: 400 Bad Request (C001)
    end

    Controller->>Facade: createChallenge(userId, request)
    activate Facade

    Note over Facade: @Transactional

    Note over Facade: 활성 챌린지 중복 확인
    Facade->>ChallengeService: hasActiveChallenge(userId)
    activate ChallengeService
    ChallengeService->>ChallengeRepo: existsByUserIdAndIsActive(userId, true)
    activate ChallengeRepo
    ChallengeRepo->>DB: SELECT EXISTS(SELECT 1 FROM challenges<br/>WHERE user_id = ? AND is_active = true)
    DB-->>ChallengeRepo: boolean
    ChallengeRepo-->>ChallengeService: boolean
    deactivate ChallengeRepo
    ChallengeService-->>Facade: boolean
    deactivate ChallengeService

    alt 활성 챌린지 존재
        Facade-->>Controller: ChallengeException (CH002)
        Controller-->>Client: 409 Conflict (CH002)
    end

    Note over Facade: 홈케어 루틴 검증
    Facade->>HomecareRepo: findById(homecareRoutineId)
    activate HomecareRepo
    HomecareRepo->>DB: SELECT * FROM homecare_routines<br/>WHERE id = ?
    DB-->>HomecareRepo: HomecareRoutine
    HomecareRepo-->>Facade: Optional<HomecareRoutine>
    deactivate HomecareRepo

    alt 홈케어 루틴 없음
        Facade-->>Controller: ChallengeException (NOT_FOUND)
        Controller-->>Client: 404 Not Found
    end

    Note over Facade: 챌린지 기간 계산<br/>startDate = today<br/>endDate = today + 6일<br/>totalDays = 7

    Note over Facade: Challenge 엔티티 생성
    Facade->>ChallengeService: createChallenge(userId, request)
    activate ChallengeService

    ChallengeService->>ChallengeService: Challenge.builder()<br/>.userId(userId)<br/>.homecareRoutineId(id)<br/>.title(title)<br/>.startDate(startDate)<br/>.endDate(endDate)<br/>.isActive(true)<br/>.totalDays(7)<br/>.build()

    ChallengeService->>ChallengeRepo: save(challenge)
    activate ChallengeRepo
    ChallengeRepo->>DB: INSERT INTO challenges<br/>(user_id, homecare_routines_id, title,<br/>start_date, end_date, is_active, total_days)
    DB-->>ChallengeRepo: Challenge (with ID)
    ChallengeRepo-->>ChallengeService: Challenge
    deactivate ChallengeRepo

    ChallengeService-->>Facade: Challenge
    deactivate ChallengeService

    Note over Facade: 루틴 생성 (루틴 수 × 7일)<br/>예: 3개 루틴 → 21개 생성
    Facade->>Facade: routines = []

    loop 각 routineName
        loop 7일 (day 0~6)
            Facade->>Facade: date = startDate + day<br/>routines.add(<br/>  ChallengeRoutine.builder()<br/>    .challengeId(challengeId)<br/>    .name(routineName)<br/>    .scheduledDate(date)<br/>    .isComplete(false)<br/>    .build())
        end
    end

    Note over Facade: Batch Insert
    Facade->>RoutineService: createRoutinesInBatch(routines)
    activate RoutineService

    RoutineService->>RoutineRepo: saveAll(routines)
    activate RoutineRepo
    RoutineRepo->>DB: INSERT INTO challenge_routines<br/>(challenge_id, name, scheduled_date, is_complete)<br/>VALUES (...), (...), ... -- 21개
    DB-->>RoutineRepo: List<ChallengeRoutine>
    RoutineRepo-->>RoutineService: List<ChallengeRoutine>
    deactivate RoutineRepo

    RoutineService-->>Facade: List<ChallengeRoutine>
    deactivate RoutineService

    Note over Facade: 통계 초기화
    Facade->>StatisticsService: initializeStatistics(challengeId, totalCount)
    activate StatisticsService

    StatisticsService->>StatisticsService: ChallengeStatistics.builder()<br/>.challengeId(challengeId)<br/>.completedCount(0)<br/>.totalRoutineCount(21)<br/>.build()

    StatisticsService->>StatisticsRepo: save(statistics)
    activate StatisticsRepo
    StatisticsRepo->>DB: INSERT INTO challenge_statistics<br/>(challenge_id, completed_count, total_routine_count)
    DB-->>StatisticsRepo: ChallengeStatistics
    StatisticsRepo-->>StatisticsService: ChallengeStatistics
    deactivate StatisticsRepo

    StatisticsService-->>Facade: void
    deactivate StatisticsService

    Note over Facade: Response 생성
    Facade-->>Controller: ChallengeCreateResponseDto
    deactivate Facade

    Controller-->>Client: 200 OK (CH_001)
    deactivate Controller

```

---

# 12. 활성 챌린지 조회

## API 정보

- **Method**: GET
- **Path**: `/api/challenges`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 활성 챌린지 조회
2. 통계 조회 (달성률, 체리 레벨)
3. 오늘의 루틴 목록 조회
4. 응원 메시지 생성

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeQueryController
    participant Facade as ChallengeQueryFacade
    participant ChallengeService as ChallengeService
    participant StatisticsService as ChallengeStatisticsService
    participant RoutineService as ChallengeRoutineService
    participant MessageGenerator as CheeringMessageGenerator
    participant ChallengeRepo as ChallengeRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant RoutineRepo as ChallengeRoutineRepository
    participant DB as Database

    Client->>Controller: GET /api/challenges
    activate Controller
    Note over Controller: X-User-Id Header

    Controller->>Facade: getCurrentChallenge(userId)
    activate Facade

    Facade->>ChallengeService: getActiveChallenge(userId)
    activate ChallengeService

    ChallengeService->>ChallengeRepo: findByUserIdAndIsActive(userId, true)
    activate ChallengeRepo
    ChallengeRepo->>DB: SELECT * FROM challenges<br/>WHERE user_id = ? AND is_active = true<br/>ORDER BY created_at DESC LIMIT 1
    DB-->>ChallengeRepo: Challenge
    ChallengeRepo-->>ChallengeService: Optional<Challenge>
    deactivate ChallengeRepo

    alt 활성 챌린지 없음
        ChallengeService-->>Facade: null
        Facade-->>Controller: null
        Controller-->>Client: 200 OK (null data)
    end

    ChallengeService-->>Facade: Challenge
    deactivate ChallengeService

    Note over Facade: 현재 진행 일차 계산<br/>currentDay = DAYS_BETWEEN(startDate, now) + 1

    Facade->>StatisticsService: getStatistics(challengeId)
    activate StatisticsService

    StatisticsService->>StatisticsRepo: findByChallengeId(challengeId)
    activate StatisticsRepo
    StatisticsRepo->>DB: SELECT * FROM challenge_statistics<br/>WHERE challenge_id = ?
    DB-->>StatisticsRepo: ChallengeStatistics
    StatisticsRepo-->>StatisticsService: Optional<ChallengeStatistics>
    deactivate StatisticsRepo

    StatisticsService-->>Facade: ChallengeStatistics
    deactivate StatisticsService

    Note over Facade: 달성률 계산<br/>progressPercentage = <br/>(completedCount / totalCount) * 100

    Note over Facade: 체리 레벨 계산<br/>cherryLevel = calculateLevel(progressPercentage)<br/>- 0-25%: 레벨 1 "새싹 체리"<br/>- 26-50%: 레벨 2 "꽃핀 체리"<br/>- 51-75%: 레벨 3 "열매 체리"<br/>- 76-100%: 레벨 4 "완숙 체리"

    Note over Facade: 다음 레벨까지 진척도 계산<br/>progressToNextLevel = <br/>(progressPercentage % 25) / 25 * 100

    Facade->>RoutineService: getTodayRoutines(challengeId)
    activate RoutineService

    RoutineService->>RoutineRepo: findByChallengeIdAndScheduledDate(challengeId, today)
    activate RoutineRepo
    RoutineRepo->>DB: SELECT * FROM challenge_routines<br/>WHERE challenge_id = ?<br/>AND scheduled_date = ?<br/>ORDER BY id ASC
    DB-->>RoutineRepo: List<ChallengeRoutine>
    RoutineRepo-->>RoutineService: List<ChallengeRoutine>
    deactivate RoutineRepo

    RoutineService-->>Facade: List<ChallengeRoutine>
    deactivate RoutineService

    Facade->>MessageGenerator: generate(currentDay)
    activate MessageGenerator
    MessageGenerator-->>Facade: String cheeringMessage
    deactivate MessageGenerator

    Note over Facade: Response 생성
    Facade-->>Controller: ChallengeDetailResponseDto
    deactivate Facade

    Controller-->>Client: 200 OK (CH002)
    deactivate Controller

```

---

# 13. 루틴 완료 토글

## API 정보

- **Method**: PATCH
- **Path**: `/api/challenges/routines/{routineId}`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 루틴 조회 및 권한 확인
2. 완료 상태 토글
3. 통계 업데이트

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeRoutineController
    participant Service as ChallengeRoutineService
    participant StatisticsService as ChallengeStatisticsService
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant DB as Database

    Client->>Controller: PATCH /api/challenges/routines/{routineId}
    activate Controller
    Note over Controller: X-User-Id Header

    Controller->>Service: toggleRoutineCompletion(userId, routineId)
    activate Service

    Note over Service: @Transactional

    Service->>RoutineRepo: findByIdWithChallenge(routineId)
    activate RoutineRepo
    RoutineRepo->>DB: SELECT cr.*, c.*<br/>FROM challenge_routines cr<br/>JOIN challenges c ON cr.challenge_id = c.id<br/>WHERE cr.id = ?
    DB-->>RoutineRepo: ChallengeRoutine with Challenge
    RoutineRepo-->>Service: Optional<ChallengeRoutine>
    deactivate RoutineRepo

    alt 루틴 없음
        Service-->>Controller: ChallengeException (CH004)
        Controller-->>Client: 404 Not Found (CH004)
    end

    Note over Service: 권한 검증
    alt routine.challenge.userId != userId
        Service-->>Controller: ChallengeException (CH005)
        Controller-->>Client: 403 Forbidden (CH005)
    end

    Note over Service: 이전 상태 저장
    Service->>Service: previousStatus = routine.isComplete

    Note over Service: 상태 토글
    Service->>Service: routine.toggleCompletion()

    Service->>RoutineRepo: save(routine)
    activate RoutineRepo
    RoutineRepo->>DB: UPDATE challenge_routines<br/>SET is_complete = ?, updated_at = NOW()<br/>WHERE id = ?
    DB-->>RoutineRepo: Updated ChallengeRoutine
    RoutineRepo-->>Service: ChallengeRoutine
    deactivate RoutineRepo

    Service->>StatisticsService: updateCompletionCount(challengeId, previousStatus, newStatus)
    activate StatisticsService

    StatisticsService->>StatisticsRepo: findByChallengeId(challengeId)
    activate StatisticsRepo
    StatisticsRepo->>DB: SELECT * FROM challenge_statistics<br/>WHERE challenge_id = ?
    DB-->>StatisticsRepo: ChallengeStatistics
    StatisticsRepo-->>StatisticsService: Optional<ChallengeStatistics>
    deactivate StatisticsRepo

    alt false -> true
        StatisticsService->>StatisticsService: statistics.incrementCompletedCount()
    else true -> false
        StatisticsService->>StatisticsService: statistics.decrementCompletedCount()
    end

    StatisticsService->>StatisticsRepo: save(statistics)
    activate StatisticsRepo
    StatisticsRepo->>DB: UPDATE challenge_statistics<br/>SET completed_count = ?<br/>WHERE id = ?
    DB-->>StatisticsRepo: Updated Statistics
    StatisticsRepo-->>StatisticsService: ChallengeStatistics
    deactivate StatisticsRepo

    StatisticsService-->>Service: void
    deactivate StatisticsService

    Note over Service: Response 생성
    Service-->>Controller: RoutineCompletionResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (CH003)
    deactivate Controller

```

---

# 14. 루틴 일괄 업데이트

## API 정보

- **Method**: PATCH
- **Path**: `/api/challenges/routines`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 루틴 Batch 조회 및 검증
2. 완료 상태 일괄 업데이트
3. 챌린지별 통계 업데이트

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeRoutineController
    participant Service as ChallengeRoutineService
    participant StatisticsService as ChallengeStatisticsService
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant DB as Database

    Client->>Controller: PATCH /api/challenges/routines
    activate Controller
    Note over Controller: X-User-Id Header

    alt routines 개수 > 20
        Controller-->>Client: 400 Bad Request (C001)
    end

    Controller->>Service: batchUpdateRoutines(userId, request)
    activate Service

    Note over Service: @Transactional

    Note over Service: routineIds 추출
    Service->>Service: routineIds = <br/>request.routines.map(r -> r.routineId)

    Note over Service: 중복 검증
    alt 중복된 routineId 존재
        Service-->>Controller: ChallengeException (CH009)
        Controller-->>Client: 400 Bad Request (CH009)
    end

    Note over Service: Batch 조회
    Service->>RoutineRepo: findAllByIdWithChallenge(routineIds)
    activate RoutineRepo
    RoutineRepo->>DB: SELECT cr.*, c.*<br/>FROM challenge_routines cr<br/>JOIN challenges c ON cr.challenge_id = c.id<br/>WHERE cr.id IN (?, ?, ...)
    DB-->>RoutineRepo: List<ChallengeRoutine>
    RoutineRepo-->>Service: List<ChallengeRoutine>
    deactivate RoutineRepo

    alt 루틴 없음
        Service-->>Controller: ChallengeException (CH004)
        Controller-->>Client: 404 Not Found (CH004)
    end

    Note over Service: 권한 검증
    loop 각 routine
        alt routine.challenge.userId != userId
            Service-->>Controller: ChallengeException (CH005)
            Controller-->>Client: 403 Forbidden (CH005)
        end
    end

    Note over Service: 모두 같은 챌린지인지 확인
    alt 서로 다른 챌린지
        Service-->>Controller: ChallengeException (CH008)
        Controller-->>Client: 400 Bad Request (CH008)
    end

    Note over Service: 챌린지별 완료 카운트 변화 계산
    Service->>Service: Map<Long, Integer> deltas = <br/>calculateCompletionDeltas(updates)

    loop 각 update
        Service->>Service: routine.updateCompletionStatus(isComplete)
    end

    Service->>RoutineRepo: saveAll(routines)
    activate RoutineRepo
    RoutineRepo->>DB: UPDATE challenge_routines<br/>SET is_complete = ?, updated_at = NOW()<br/>WHERE id IN (?, ?, ...)
    DB-->>RoutineRepo: Updated Routines
    RoutineRepo-->>Service: List<ChallengeRoutine>
    deactivate RoutineRepo

    loop 각 (challengeId, delta)
        Service->>StatisticsService: updateCompletionCount(challengeId, delta)
        activate StatisticsService

        StatisticsService->>StatisticsRepo: findByChallengeId(challengeId)
        activate StatisticsRepo
        StatisticsRepo->>DB: SELECT * FROM challenge_statistics<br/>WHERE challenge_id = ?
        DB-->>StatisticsRepo: ChallengeStatistics
        StatisticsRepo-->>StatisticsService: Optional<ChallengeStatistics>
        deactivate StatisticsRepo

        alt delta > 0
            StatisticsService->>StatisticsService: statistics.incrementCompletedCount(delta)
        else delta < 0
            StatisticsService->>StatisticsService: statistics.decrementCompletedCount(-delta)
        end

        StatisticsService->>StatisticsRepo: save(statistics)
        activate StatisticsRepo
        StatisticsRepo->>DB: UPDATE challenge_statistics<br/>SET completed_count = completed_count + ?<br/>WHERE id = ?
        DB-->>StatisticsRepo: Updated Statistics
        StatisticsRepo-->>StatisticsService: ChallengeStatistics
        deactivate StatisticsRepo

        StatisticsService-->>Service: void
        deactivate StatisticsService
    end

    Note over Service: Response 생성
    Service-->>Controller: RoutineBatchUpdateResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (CH005)
    deactivate Controller

```

## 에러 코드

- **C001**: 입력값이 올바르지 않습니다
- **U001**: 사용자를 찾을 수 없습니다
- **CH001**: 유효하지 않은 홈케어 루틴 ID (1-6)
- **CH002**: 이미 진행 중인 챌린지가 있습니다
- **CH003**: 챌린지를 찾을 수 없습니다
- **CH004**: 루틴을 찾을 수 없습니다
- **CH005**: 해당 루틴에 대한 권한이 없습니다
- **CH007**: 챌린지 기간 외의 루틴은 수정할 수 없습니다
- **CH008**: 서로 다른 챌린지의 루틴은 함께 업데이트할 수 없습니다
- **CH009**: 중복된 루틴 ID가 포함되어 있습니다
- **AI001**: AI 서비스를 일시적으로 사용할 수 없습니다
- **AI002**: AI 응답 파싱에 실패했습니다
- **AI004**: AI 요청이 잘못되었습니다

# 15. 커스텀 루틴 추가

## API 정보

- **Method**: POST
- **Path**: `/api/challenges/routines`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 활성 챌린지 조회
2. 남은 일수 계산
3. 오늘부터 종료일까지 루틴 생성
4. 통계 업데이트

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeRoutineController
    participant Facade as ChallengeCustomRoutineFacade
    participant ChallengeService as ChallengeService
    participant RoutineService as ChallengeRoutineService
    participant StatisticsService as ChallengeStatisticsService
    participant ChallengeRepo as ChallengeRepository
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant DB as Database

    Client->>Controller: POST /api/challenges/routines
    activate Controller
    Note over Controller: X-User-Id Header

    Controller->>Facade: addCustomRoutine(userId, request)
    activate Facade

    Note over Facade: @Transactional

    Facade->>ChallengeService: getActiveChallenge(userId)
    activate ChallengeService

    ChallengeService->>ChallengeRepo: findByUserIdAndIsActive(userId, true)
    activate ChallengeRepo
    ChallengeRepo->>DB: SELECT * FROM challenges<br/>WHERE user_id = ? AND is_active = true
    DB-->>ChallengeRepo: Challenge
    ChallengeRepo-->>ChallengeService: Optional<Challenge>
    deactivate ChallengeRepo

    alt 활성 챌린지 없음
        ChallengeService-->>Facade: ChallengeException (CH003)
        Facade-->>Controller: ChallengeException (CH003)
        Controller-->>Client: 404 Not Found (CH003)
    end

    ChallengeService-->>Facade: Challenge
    deactivate ChallengeService

    alt Challenge가 비활성
        Facade-->>Controller: ChallengeException (CH010)
        Controller-->>Client: 400 Bad Request (CH010)
    end

    Note over Facade: 남은 일수 계산<br/>today = LocalDate.now()<br/>remainingDays = <br/>DAYS_BETWEEN(today, endDate) + 1

    alt remainingDays <= 0
        Facade-->>Controller: ChallengeException (ENDED)
        Controller-->>Client: 400 Bad Request
    end

    Note over Facade: 루틴 생성 (오늘~종료일)
    Facade->>Facade: routines = []

    loop remainingDays번
        Facade->>Facade: date = today.plusDays(offset)<br/>routines.add(<br/>  ChallengeRoutine.builder()<br/>    .challengeId(challengeId)<br/>    .name(routineName)<br/>    .scheduledDate(date)<br/>    .isComplete(false)<br/>    .build())
    end

    Note over Facade: Batch Insert
    Facade->>RoutineService: createRoutinesInBatch(routines)
    activate RoutineService

    RoutineService->>RoutineRepo: saveAll(routines)
    activate RoutineRepo
    RoutineRepo->>DB: INSERT INTO challenge_routines<br/>(challenge_id, name, scheduled_date, is_complete)<br/>VALUES (...), (...), ...
    DB-->>RoutineRepo: List<ChallengeRoutine>
    RoutineRepo-->>RoutineService: List<ChallengeRoutine>
    deactivate RoutineRepo

    RoutineService-->>Facade: List<ChallengeRoutine>
    deactivate RoutineService

    Note over Facade: 통계 업데이트
    Facade->>StatisticsService: incrementTotalRoutineCount(challengeId, addedCount)
    activate StatisticsService

    StatisticsService->>StatisticsRepo: findByChallengeId(challengeId)
    activate StatisticsRepo
    StatisticsRepo->>DB: SELECT * FROM challenge_statistics<br/>WHERE challenge_id = ?
    DB-->>StatisticsRepo: ChallengeStatistics
    StatisticsRepo-->>StatisticsService: Optional<ChallengeStatistics>
    deactivate StatisticsRepo

    StatisticsService->>StatisticsService: statistics.incrementTotalRoutineCount(addedCount)

    StatisticsService->>StatisticsRepo: save(statistics)
    activate StatisticsRepo
    StatisticsRepo->>DB: UPDATE challenge_statistics<br/>SET total_routine_count = total_routine_count + ?<br/>WHERE id = ?
    DB-->>StatisticsRepo: Updated Statistics
    StatisticsRepo-->>StatisticsService: ChallengeStatistics
    deactivate StatisticsRepo

    StatisticsService-->>Facade: void
    deactivate StatisticsService

    Note over Facade: Response 생성<br/>challengeId, routineName,<br/>addedCount, routines, totalRoutineCount

    Facade-->>Controller: CustomRoutineAddResponseDto
    deactivate Facade

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

## 비즈니스 로직

```
남은 일수 계산:
- 오늘 날짜 포함
- 챌린지 종료일까지

예시:
챌린지 기간: 2026-01-10 ~ 2026-01-16 (7일)
오늘: 2026-01-13 (4일차)
remainingDays = 4일 (1/13, 1/14, 1/15, 1/16)
생성 루틴: 4개
```

## 에러 코드

- **C001**: 입력값이 올바르지 않습니다
- **U001**: 사용자를 찾을 수 없습니다
- **CH003**: 챌린지를 찾을 수 없습니다
- **CH010**: 비활성 챌린지에는 루틴을 추가할 수 없습니다

# 16. 사용자 조회

## API 정보

- **Method**: GET
- **Path**: `/api/users`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 사용자 정보 조회
2. 가입 경과일 계산

```mermaid
sequenceDiagram
    actor Client
    participant Controller as UserController
    participant Service as UserService
    participant UserRepo as UserRepository
    participant DB as Database

    Client->>Controller: GET /api/users
    activate Controller
    Note over Controller: X-User-Id Header

    Controller->>Service: getUser(userId)
    activate Service

    Service->>UserRepo: findById(userId)
    activate UserRepo
    UserRepo->>DB: SELECT * FROM users WHERE id = ?
    DB-->>UserRepo: User
    UserRepo-->>Service: Optional<User>
    deactivate UserRepo

    alt User 없음
        Service-->>Controller: UserException (U001)
        Controller-->>Client: 404 Not Found (U001)
    end

    Note over Service: 가입 경과일 계산<br/>daysSinceSignup = <br/>DAYS_BETWEEN(createdAt, now)

    Note over Service: Response 생성<br/>name, daysSinceSignup

    Service-->>Controller: UserResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

---

# 17. 사용자 정보 수정

## API 정보

- **Method**: PATCH
- **Path**: `/api/users`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 사용자 조회
2. 이름, 나이 선택적 수정
3. 낙관적 락으로 동시성 제어

```mermaid
sequenceDiagram
    actor Client
    participant Controller as UserController
    participant Service as UserService
    participant UserRepo as UserRepository
    participant DB as Database

    Client->>Controller: PATCH /api/users
    activate Controller
    Note over Controller: X-User-Id Header<br/>@Valid (name max=50, age: 1-150)

    Controller->>Service: updateUser(userId, request)
    activate Service

    Note over Service: @Transactional

    Service->>UserRepo: findById(userId)
    activate UserRepo
    UserRepo->>DB: SELECT * FROM users<br/>WHERE id = ?
    DB-->>UserRepo: User
    UserRepo-->>Service: Optional<User>
    deactivate UserRepo

    alt User 없음
        Service-->>Controller: UserException (U001)
        Controller-->>Client: 404 Not Found (U001)
    end

    Note over Service: 필드 선택적 업데이트
    alt name 제공됨
        Service->>Service: user.updateName(name)
    end

    alt age 제공됨
        alt age < 1 || age > 150
            Service-->>Controller: UserException (U003)
            Controller-->>Client: 400 Bad Request (U003)
        end
        Service->>Service: user.updateAge(age)
    end

    Service->>UserRepo: save(user)
    activate UserRepo
    UserRepo->>DB: UPDATE users<br/>SET name = ?, age = ?, <br/>    version = version + 1,<br/>    updated_at = NOW()<br/>WHERE id = ? AND version = ?

    alt 낙관적 락 충돌
        DB-->>UserRepo: OptimisticLockException
        UserRepo-->>Service: OptimisticLockException
        Service-->>Controller: ConcurrentException (C003)
        Controller-->>Client: 409 Conflict (C003)
    end

    DB-->>UserRepo: Updated User
    UserRepo-->>Service: User
    deactivate UserRepo

    Note over Service: Response 생성<br/>id, name, age, createdAt, updatedAt

    Service-->>Controller: UserUpdateResponseDto
    deactivate Service

    Controller-->>Client: 200 OK (S200)
    deactivate Controller

```

---

# 18. 사용자 삭제

## API 정보

- **Method**: DELETE
- **Path**: `/api/users`
- **Auth**: Required (X-User-Id Header)

## 처리 흐름

1. 사용자 존재 확인
2. 연관 데이터 삭제 (CASCADE)
3. 사용자 삭제

```mermaid
sequenceDiagram
    actor Client
    participant Controller as UserController
    participant Service as UserService
    participant UserRepo as UserRepository
    participant DB as Database

    Client->>Controller: DELETE /api/users
    activate Controller
    Note over Controller: X-User-Id Header

    Controller->>Service: deleteUser(userId)
    activate Service

    Note over Service: @Transactional

    Service->>UserRepo: findById(userId)
    activate UserRepo
    UserRepo->>DB: SELECT * FROM users WHERE id = ?
    DB-->>UserRepo: User
    UserRepo-->>Service: Optional<User>
    deactivate UserRepo

    alt User 없음
        Service-->>Controller: UserException (U001)
        Controller-->>Client: 404 Not Found (U001)
    end

    Note over Service: 연관 데이터 CASCADE 삭제<br/>- challenges<br/>- challenge_routines<br/>- challenge_statistics<br/>- user_procedures

    Service->>UserRepo: delete(user)
    activate UserRepo
    UserRepo->>DB: DELETE FROM users WHERE id = ?<br/>(CASCADE로 연관 데이터 자동 삭제)
    DB-->>UserRepo: void
    UserRepo-->>Service: void
    deactivate UserRepo

    Service-->>Controller: void
    deactivate Service

    Controller-->>Client: 200 OK (S200, data: null)
    deactivate Controller

```

## 에러 코드

- **C001**: 입력값이 올바르지 않습니다
- **C003**: 다른 사용자가 동시에 수정했습니다. 다시 시도해주세요
- **U001**: 사용자를 찾을 수 없습니다
- **U002**: 유효하지 않은 사용자 이름입니다
- **U003**: 유효하지 않은 나이입니다 (1-150세)

## 주의사항

- 사용자 삭제는 되돌릴 수 없습니다
- CASCADE로 연관 데이터가 모두 삭제됩니다:
    - 챌린지 (challenges)
    - 루틴 (challenge_routines)
    - 통계 (challenge_statistics)
    - 시술 일정 (user_procedures)