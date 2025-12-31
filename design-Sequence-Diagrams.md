# 시퀀스 다이어그램

## 1. 대시보드

### 기능 설명
사용자의 현재 상태를 한눈에 볼 수 있는 대시보드 화면입니다.

### 주요 기능
- **챌린지 현황**: 현재 진행 중인 챌린지의 달성률, 체리 레벨, 진행 일차 표시
- **오늘의 상태**: 최근 시술 후 경과 일수와 현재 케어 단계 (민감기/주의기/회복 중) 표시
- **이번 달 일정**: 예정된 시술 일정 목록 (D-Day 포함)

### 처리 흐름
1. 사용자 기본 정보 조회
2. 활성 챌린지 조회 및 달성률/레벨 계산
3. 최근 시술 정보 조회 및 경과 일수 계산
4. 예정된 시술 목록 조회
5. 시술 경과에 따른 케어 메시지 생성
6. 모든 데이터를 조합하여 응답 생성

### 성능 최적화
- 여러 도메인 데이터를 병렬로 조회 (User, Challenge, Procedure)
- COUNT 쿼리 통합으로 DB 호출 최소화

```mermaid
sequenceDiagram
    actor Client
    participant Controller as DashboardController
    participant Facade as DashboardFacade
    participant UserService as UserService
    participant ChallengeService as ChallengeService
    participant ProcedureService as UserProcedureService
    participant CareMessageRepo as CareMessageRepository
    participant DomainService as DashboardDomainService
    participant UserRepo as UserRepository
    participant ChallengeRepo as ChallengeRepository
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant ProcedureRepo as UserProcedureRepository
    participant DB as Database

    Client->>Controller: GET /api/dashboard
    activate Controller

    Controller->>Facade: getDashboard(userId)
    activate Facade

    Note over Facade: 여러 도메인 데이터를 조합

    par 병렬 처리 (성능 최적화)
        Facade->>UserService: getUser(userId)
        activate UserService
        UserService->>UserRepo: findById(userId)
        activate UserRepo
        UserRepo->>DB: SELECT * FROM users WHERE id = ?
        DB-->>UserRepo: User Entity
        UserRepo-->>UserService: User
        deactivate UserRepo
        UserService-->>Facade: User
        deactivate UserService
    and
        Facade->>ChallengeService: getCurrentChallengeWithStats(userId)
        activate ChallengeService
        ChallengeService->>ChallengeRepo: findActiveByUserId(userId)
        activate ChallengeRepo
        ChallengeRepo->>DB: SELECT * FROM challenges<br/>WHERE user_id = ? AND is_active = true<br/>ORDER BY created_at DESC LIMIT 1
        DB-->>ChallengeRepo: Challenge 또는 null
        ChallengeRepo-->>ChallengeService: Optional<Challenge>
        deactivate ChallengeRepo

        alt Challenge가 존재하는 경우
            Note over ChallengeService: challenge_statistics에서<br/>달성률 조회
            ChallengeService->>StatisticsRepo: findByChallengeId(challengeId)
            activate StatisticsRepo
            StatisticsRepo->>DB: SELECT * FROM challenge_statistics<br/>WHERE challenge_id = ?
            DB-->>StatisticsRepo: ChallengeStatistics
            StatisticsRepo-->>ChallengeService: ChallengeStatistics
            deactivate StatisticsRepo

            ChallengeService->>ChallengeService: challengeRate = (completed_count / total_routine_count) * 100
            ChallengeService->>ChallengeService: cherryLevel = calculateCherryLevel(challengeRate)
        end

        ChallengeService-->>Facade: Optional<ChallengeInfo>
        deactivate ChallengeService
    and
        Facade->>ProcedureService: getRecentProcedure(userId)
        activate ProcedureService
        ProcedureService->>ProcedureRepo: findRecentByUserId(userId)
        activate ProcedureRepo
        ProcedureRepo->>DB: SELECT up.*, p.*<br/>FROM user_procedures up<br/>JOIN procedures p ON up.procedure_id = p.id<br/>WHERE up.user_id = ? AND up.scheduled_at < NOW()<br/>ORDER BY up.scheduled_at DESC LIMIT 1
        DB-->>ProcedureRepo: UserProcedure with Procedure 또는 null
        ProcedureRepo-->>ProcedureService: Optional<UserProcedure>
        deactivate ProcedureRepo
        ProcedureService-->>Facade: Optional<RecentProcedureInfo>
        deactivate ProcedureService
    and
        Facade->>ProcedureService: getUpcomingProcedures(userId)
        activate ProcedureService
        ProcedureService->>ProcedureRepo: findUpcomingByUserId(userId)
        activate ProcedureRepo
        ProcedureRepo->>DB: SELECT up.*, p.*<br/>FROM user_procedures up<br/>JOIN procedures p ON up.procedure_id = p.id<br/>WHERE up.user_id = ? AND up.scheduled_at >= NOW()<br/>ORDER BY up.scheduled_at ASC
        DB-->>ProcedureRepo: List<UserProcedure> with Procedure
        ProcedureRepo-->>ProcedureService: List<UserProcedure>
        deactivate ProcedureRepo
        ProcedureService-->>Facade: List<UpcomingProcedureInfo>
        deactivate ProcedureService
    end

    alt RecentProcedure가 존재하는 경우
        Note over Facade: todayStatus 정보 생성

        Facade->>DomainService: calculateDaysSinceLastTreatment(recentProcedure)
        activate DomainService
        DomainService->>DomainService: DAYS_BETWEEN(scheduledAt, now())
        DomainService-->>Facade: daysSinceLastTreatment
        deactivate DomainService

        Facade->>DomainService: determineStatus(daysSince, downtimeDays)
        activate DomainService
        DomainService->>DomainService: daysSince <= 2 ? "민감기" :<br/>daysSince <= 5 ? "주의기" : "회복 중"
        DomainService-->>Facade: status
        deactivate DomainService

        Facade->>CareMessageRepo: findByDate(daysSinceLastTreatment)
        activate CareMessageRepo
        CareMessageRepo->>DB: SELECT * FROM care_messages<br/>WHERE date = ?
        DB-->>CareMessageRepo: CareMessage 또는 null
        CareMessageRepo-->>Facade: Optional<CareMessage>
        deactivate CareMessageRepo

        Facade->>Facade: careMessage = careMessage.orElse(<br/>procedureName + " 후 케어가 필요해요")
    end

    Note over Facade: 조회된 데이터를 조합하여<br/>DashboardResponse 생성
    Facade->>Facade: buildDashboardResponse(<br/>user, challengeInfo, recentProcedure,<br/>upcomingProcedures, todayStatus)

    Facade-->>Controller: DashboardResponse
    deactivate Facade

    Controller->>Controller: ApiResponse.success(response)
    Controller-->>Client: 200 OK<br/>{"code":"S200", "message":"성공", "data":{...}}
    deactivate Controller
```

## 2. 온보딩

### 기능 설명
신규 사용자의 기본 프로필을 생성합니다.

### 주요 기능
- 사용자 이름과 나이 입력
- 기본 사용자 계정 생성

### 처리 흐름
1. 사용자 입력 검증 (이름 필수, 나이 1-150세)
2. User 엔티티 생성 및 저장
3. 신규 사용자 응답 생성 (챌린지/시술 데이터 없음)

### 검증 사항
- **나이 범위**: 1세 이상 150세 이하
- **필수 필드**: 이름, 나이

### 응답 특징
- 신규 사용자이므로 `weeklyStreak`, `todayStatus`는 null
- `todayCare.routines`는 빈 배열

```mermaid
sequenceDiagram
    actor Client
    participant Controller as OnboardingController
    participant UserService as UserService
    participant UserRepo as UserRepository
    participant DB as Database

    Client->>Controller: POST /api/onboarding/profiles<br/>{name, age}
    activate Controller

    Note over Controller: @Valid로 DTO 검증<br/>(name 필수, age: 1-150)

    Controller->>UserService: createUser(name, age)
    activate UserService

    Note over UserService: 나이 범위 검증
    alt age < 1 또는 age > 150
        UserService-->>Controller: throw InvalidAgeException
        Controller-->>Client: 400 Bad Request<br/>{"code":"E001", "message":"나이는 1세~150세 사이여야 합니다"}
    end

    Note over UserService: User 엔티티 생성
    UserService->>UserService: User.create(name, age)

    UserService->>UserRepo: save(user)
    activate UserRepo
    UserRepo->>DB: INSERT INTO users (name, age)<br/>VALUES (?, ?)
    DB-->>UserRepo: User (with ID)
    UserRepo-->>UserService: User
    deactivate UserRepo

    UserService-->>Controller: User
    deactivate UserService

    Note over Controller: 신규 사용자 응답 생성<br/>빈 데이터 구조 (챌린지/시술 없음)
    Controller->>Controller: buildOnboardingResponse(user)

    Note over Controller: 응답 구조:<br/>- name, date<br/>- weeklyStreak: null<br/>- todayStatus: null<br/>- todayCare.routines: []

    Controller-->>Client: 201 Created<br/>{"code":"S200", "message":"성공",<br/>"data": {name, date, weeklyStreak: null, todayStatus: null, todayCare: {routines: []}}}
    deactivate Controller
```

## 3. 시술 일정 추가

### 기능 설명
사용자가 받을 시술 일정을 등록합니다. 여러 시술을 같은 날짜/시간에 일괄 등록할 수 있습니다.

### 주요 기능
- 여러 시술을 동시에 예약 (예: 보톡스 + 레이저 토닝)
- 각 시술별 개인 다운타임 설정 가능
- 시술 유효성 및 다운타임 범위 검증

### 처리 흐름
1. 시술 존재 여부 Batch 조회
2. 각 시술의 다운타임 범위 검증
3. 여러 시술을 Batch Insert로 일괄 저장
4. 저장된 시술 정보 응답

### 성능 최적화
- **N+1 문제 해결**: 시술 존재 여부를 `findAllById`로 Batch 조회
- **Batch Insert**: `saveAll()`로 여러 시술을 한 번에 저장

### 검증 사항
- **시술 존재**: 요청한 시술 ID가 모두 존재하는지 확인
- **다운타임 범위**: 각 시술의 min/max 다운타임 범위 내인지 확인

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ProcedureController
    participant Service as UserProcedureService
    participant ProcedureRepo as ProcedureRepository
    participant UserProcedureRepo as UserProcedureRepository
    participant DB as Database

    Client->>Controller: POST /api/procedures<br/>{scheduledAt, procedures: [{procedureId, downtimeDays}]}
    activate Controller

    Note over Controller: @Valid로 DTO 검증<br/>(scheduledAt, procedures 필수)

    Controller->>Service: createUserProcedures(userId, request)
    activate Service

    Note over Service: @Transactional<br/>여러 시술을 같은 시간에 일괄 생성

    Note over Service: Batch 조회로 N+1 문제 해결
    Service->>Service: procedureIds = extract(request.procedures)

    Service->>ProcedureRepo: findAllById(procedureIds)
    activate ProcedureRepo
    ProcedureRepo->>DB: SELECT * FROM procedures<br/>WHERE id IN (?, ?, ...)
    DB-->>ProcedureRepo: List<Procedure>
    ProcedureRepo-->>Service: Map<Long, Procedure>
    deactivate ProcedureRepo

    Note over Service: 존재하지 않는 시술 검증
    Service->>Service: notFoundIds = procedureIds - foundIds

    alt 존재하지 않는 시술이 있는 경우
        Service-->>Controller: throw ProceduresNotFoundException(notFoundIds)
        Note over Service: @Transactional 롤백
        Controller-->>Client: 404 Not Found<br/>{"code":"E404", "message":"시술을 찾을 수 없습니다: [ids]"}
    end

    Note over Service: 다운타임 범위 검증
    loop 각 procedure에 대해
        Service->>Service: validateDowntimeDays(procedure, downtimeDays)

        alt downtimeDays가 범위 밖인 경우
            Service-->>Controller: throw InvalidDowntimeException
            Controller-->>Client: 400 Bad Request<br/>{"code":"E001", "message":"다운타임은 N일~M일 사이여야 합니다"}
        end

        Note over Service: UserProcedure 엔티티 생성
        Service->>Service: userProcedures.add(<br/>UserProcedure.create(userId, procedureId, scheduledAt, downtimeDays))
    end

    Note over Service: Batch Insert
    Service->>UserProcedureRepo: saveAll(userProcedures)
    activate UserProcedureRepo
    UserProcedureRepo->>DB: INSERT INTO user_procedures<br/>(user_id, procedure_id, scheduled_at, downtime_days)<br/>VALUES (?, ?, ?, ?), (?, ?, ?, ?), ...
    DB-->>UserProcedureRepo: List<UserProcedure> (with IDs)
    UserProcedureRepo-->>Service: List<UserProcedure>
    deactivate UserProcedureRepo

    Note over Service: 응답 DTO 생성 (재조회 불필요)
    Service->>Service: toUserProcedureResponses(userProcedures, procedureMap)

    Service-->>Controller: UserProcedureResponses
    deactivate Service

    Controller-->>Client: 201 Created<br/>{"code":"S200", "message":"시술 일정이 추가되었습니다", "data":{...}}
    deactivate Controller
```

## 4. 챌린지 조회

### 기능 설명
현재 진행 중인 챌린지의 상세 정보와 오늘의 루틴 목록을 조회합니다.

### 주요 기능
- 챌린지 진행 상황 표시 (현재 일차, 달성률, 체리 레벨)
- 오늘의 루틴 목록과 완료 여부
- 응원 메시지 생성

### 처리 흐름
1. 활성 챌린지 조회
2. 오늘 날짜의 루틴 목록 조회
3. 현재 진행 일차 계산 (시작일부터 경과 일수)
4. 전체 달성률 계산 (완료 루틴 / 전체 루틴)
5. 달성률 기반 체리 레벨 계산
6. 진행 일차 기반 응원 메시지 생성

### 성능 최적화
- COUNT 쿼리 통합: 완료/전체 루틴 수를 한 번에 조회

### 비즈니스 로직
- **체리 레벨**: 달성률에 따라 1-3 레벨 (0-33%: 1, 34-66%: 2, 67-100%: 3)
- **응원 메시지**: "N일차 루틴입니다. 오늘도 피부를 위해 힘내봐요!"

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeController
    participant Service as ChallengeService
    participant DomainService as ChallengeStatusDomainService
    participant Repo as ChallengeRepository
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant DB as Database

    Client->>Controller: GET /api/challenges
    activate Controller

    Controller->>Service: getCurrentChallenge(userId)
    activate Service

    Service->>Repo: findActiveByUserId(userId)
    activate Repo
    Repo->>DB: SELECT * FROM challenges<br/>WHERE user_id = ? AND is_active = true<br/>ORDER BY created_at DESC LIMIT 1
    DB-->>Repo: Challenge 또는 null
    Repo-->>Service: Optional<Challenge>
    deactivate Repo

    alt 활성 챌린지가 없음
        Service-->>Controller: null
        Controller->>Controller: ApiResponse.success(null)
        Controller-->>Client: 200 OK<br/>{"code":"S200", "message":"성공", "data": null}
    end

    Note over Service: 오늘의 루틴 조회
    Service->>RoutineRepo: findByChallengeIdAndScheduledDate(challengeId, today)
    activate RoutineRepo
    RoutineRepo->>DB: SELECT * FROM challenge_routines<br/>WHERE challenge_id = ? AND scheduled_date = ?
    DB-->>RoutineRepo: List<ChallengeRoutine>
    RoutineRepo-->>Service: List<ChallengeRoutine>
    deactivate RoutineRepo

    Note over Service: 현재 진행 일차 계산
    Service->>DomainService: calculateCurrentDay(challenge)
    activate DomainService
    DomainService->>DomainService: DAYS_BETWEEN(startDate, today) + 1
    DomainService-->>Service: currentDay
    deactivate DomainService

    Note over Service: challenge_statistics에서<br/>달성률 조회
    Service->>StatisticsRepo: findByChallengeId(challengeId)
    activate StatisticsRepo
    StatisticsRepo->>DB: SELECT * FROM challenge_statistics<br/>WHERE challenge_id = ?
    DB-->>StatisticsRepo: ChallengeStatistics
    StatisticsRepo-->>Service: ChallengeStatistics
    deactivate StatisticsRepo

    Service->>Service: challengeRate = (completed_count / total_routine_count) * 100

    Note over Service: 체리 레벨 계산
    Service->>DomainService: calculateCherryLevel(challengeRate)
    activate DomainService
    DomainService->>DomainService: challengeRate에 따른 레벨 계산<br/>(예: 0-33%=1, 34-66%=2, 67-100%=3)
    DomainService-->>Service: cherryLevel
    deactivate DomainService

    Note over Service: 응원 메시지 생성
    Service->>DomainService: generateCheeringMessage(currentDay)
    activate DomainService
    DomainService->>DomainService: "N일차 루틴입니다. 오늘도 피부를 위해 힘내봐요!"
    DomainService-->>Service: cheeringMessage
    deactivate DomainService

    Note over Service: 응답 DTO 생성
    Service->>Service: toChallengeResponse(<br/>challenge, currentDay, challengeRate,<br/>successRate, cherryLevel, cheeringMessage,<br/>todayRoutines)

    Note over Service: 응답 구조:<br/>- challengeRate: 전체 달성률<br/>- successRate: challengeRate와 동일<br/>- routines: 오늘의 루틴 목록

    Service-->>Controller: ChallengeResponse
    deactivate Service

    Controller->>Controller: ApiResponse.success(response)
    Controller-->>Client: 200 OK<br/>{"code":"S200", "message":"성공", "data":{...}}
    deactivate Controller
```

## 5. 루틴 완료 체크

### 기능 설명
오늘의 루틴 완료 여부를 업데이트합니다.

### 주요 기능
- 루틴 완료/미완료 상태 토글
- 권한 검증으로 다른 사용자의 루틴 수정 방지

### 처리 흐름
1. 루틴 조회 (Challenge와 JOIN으로 소유자 확인)
2. 권한 검증 (요청 사용자 = 챌린지 소유자)
3. 완료 상태 업데이트
4. 업데이트된 루틴 정보 응답

### 보안
- **권한 검증**: 다른 사용자의 루틴을 수정할 수 없도록 방지

### 검증 사항
- 루틴 존재 여부
- 소유자 일치 여부

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeController
    participant Service as ChallengeRoutineService
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant ChallengeRepo as ChallengeRepository
    participant DB as Database

    Client->>Controller: PATCH /api/challenges/routines/{routineId}<br/>{isCompleted: true}
    activate Controller

    Controller->>Service: updateRoutineStatus(userId, routineId, isCompleted)
    activate Service

    Note over Service: @Transactional

    Note over Service: 루틴 + 챌린지 조회로 권한 검증
    Service->>RoutineRepo: findByIdWithChallenge(routineId)
    activate RoutineRepo
    RoutineRepo->>DB: SELECT cr.*, c.*<br/>FROM challenge_routines cr<br/>JOIN challenges c ON cr.challenge_id = c.id<br/>WHERE cr.id = ?
    DB-->>RoutineRepo: ChallengeRoutine with Challenge 또는 null
    RoutineRepo-->>Service: Optional<ChallengeRoutine>
    deactivate RoutineRepo

    alt 루틴이 존재하지 않음
        Service-->>Controller: throw RoutineNotFoundException
        Controller-->>Client: 404 Not Found<br/>{"code":"E404", "message":"루틴을 찾을 수 없습니다"}
    end

    Note over Service: 권한 검증 (보안 중요!)
    Service->>Service: validateOwnership(routine.challenge.userId, userId)

    alt 다른 사용자의 루틴인 경우
        Service-->>Controller: throw UnauthorizedException
        Controller-->>Client: 403 Forbidden<br/>{"code":"E403", "message":"권한이 없습니다"}
    end

    Note over Service: 루틴 상태 업데이트
    Service->>Service: routine.updateCompletionStatus(isCompleted)

    Service->>RoutineRepo: save(routine)
    activate RoutineRepo
    RoutineRepo->>DB: UPDATE challenge_routines<br/>SET is_complete = ?, updated_at = NOW()<br/>WHERE id = ?
    DB-->>RoutineRepo: Updated ChallengeRoutine
    RoutineRepo-->>Service: ChallengeRoutine
    deactivate RoutineRepo

    Note over Service: challenge_statistics 업데이트<br/>(completed_count 증감)
    Service->>StatisticsRepo: findByChallengeId(challengeId)
    activate StatisticsRepo
    StatisticsRepo->>DB: SELECT * FROM challenge_statistics<br/>WHERE challenge_id = ?
    DB-->>StatisticsRepo: ChallengeStatistics
    StatisticsRepo-->>Service: ChallengeStatistics
    deactivate StatisticsRepo

    alt isCompleted = true
        Service->>Service: statistics.incrementCompletedCount()
    else isCompleted = false
        Service->>Service: statistics.decrementCompletedCount()
    end

    Service->>StatisticsRepo: save(statistics)
    activate StatisticsRepo
    StatisticsRepo->>DB: UPDATE challenge_statistics<br/>SET completed_count = ?, updated_at = NOW()<br/>WHERE id = ?
    DB-->>StatisticsRepo: Updated ChallengeStatistics
    StatisticsRepo-->>Service: ChallengeStatistics
    deactivate StatisticsRepo

    Service->>Service: toRoutineResponse(routine)
    Service-->>Controller: RoutineResponse
    deactivate Service

    Controller->>Controller: ApiResponse.success(response)
    Controller-->>Client: 200 OK<br/>{"code":"S200", "message":"루틴 상태가 업데이트되었습니다", "data":{...}}
    deactivate Controller
```

## 6. 캘린더 조회

### 기능 설명
특정 월의 시술 일정과 중요 일정을 캘린더 형식으로 조회합니다.

### 주요 기능
- 월별 시술 일정 표시 (다운타임 기간 포함)
- 중요 일정 표시 (D-Day 포함)
- 날짜별 이벤트 그룹핑

### 처리 흐름
1. 월 범위 검증 (1-12)
2. 해당 월의 시작일/종료일 계산
3. 시술 일정과 중요 일정 병렬 조회
4. 각 시술의 다운타임 기간 계산 (민감기/주의기/회복기)
5. 중요 일정까지 남은 일수 계산
6. 날짜별로 이벤트 그룹핑하여 응답

### 다운타임 계산
- **민감기 (sensitiveDays)**: 시술일 포함 1-2일
- **주의기 (cautionDays)**: 시술 후 3-5일
- **회복기 (recoveryDays)**: 전체 다운타임 기간

### 성능 최적화
- 시술과 중요 일정을 병렬로 조회

```mermaid
sequenceDiagram
    actor Client
    participant Controller as CalendarController
    participant Facade as CalendarFacade
    participant ProcedureService as UserProcedureService
    participant EventService as EventService
    participant DomainService as DowntimeDomainService
    participant ProcedureRepo as UserProcedureRepository
    participant EventRepo as EventRepository
    participant DB as Database

    Client->>Controller: GET /api/calendar?year=2025&month=1
    activate Controller

    Note over Controller: @Valid로 파라미터 검증<br/>(year, month 필수, month: 1-12)

    alt month < 1 또는 month > 12
        Controller-->>Client: 400 Bad Request<br/>{"code":"E001", "message":"월은 1~12 사이여야 합니다"}
    end

    Controller->>Facade: getCalendar(userId, year, month)
    activate Facade

    Note over Facade: 해당 월의 시작일/종료일 계산<br/>startDate = 2025-01-01<br/>endDate = 2025-01-31
    Facade->>Facade: calculateMonthRange(year, month)

    par 시술 일정과 중요 일정 병렬 조회
        Facade->>ProcedureService: getUserProcedures(userId, startDate, endDate)
        activate ProcedureService

        ProcedureService->>ProcedureRepo: findByUserIdAndDateRange(userId, startDate, endDate)
        activate ProcedureRepo
        ProcedureRepo->>DB: SELECT up.*, p.*<br/>FROM user_procedures up<br/>JOIN procedures p ON up.procedure_id = p.id<br/>WHERE up.user_id = ?<br/>AND up.scheduled_at BETWEEN ? AND ?
        DB-->>ProcedureRepo: List<UserProcedure> with Procedure
        ProcedureRepo-->>ProcedureService: List<UserProcedure>
        deactivate ProcedureRepo

        ProcedureService-->>Facade: List<UserProcedure>
        deactivate ProcedureService
    and
        Facade->>EventService: getEvents(userId, startDate, endDate)
        activate EventService

        EventService->>EventRepo: findByUserIdAndDateRange(userId, startDate, endDate)
        activate EventRepo
        EventRepo->>DB: SELECT * FROM important_events<br/>WHERE user_id = ?<br/>AND scheduled_date BETWEEN ? AND ?
        DB-->>EventRepo: List<Event>
        EventRepo-->>EventService: List<Event>
        deactivate EventRepo

        EventService-->>Facade: List<Event>
        deactivate EventService
    end

    Note over Facade: 시술별 다운타임 기간 계산

    loop 각 UserProcedure에 대해
        Facade->>DomainService: calculateDowntimePeriods(scheduledAt, downtimeDays)
        activate DomainService

        Note over DomainService: 다운타임 기간 계산 로직<br/>sensitiveDays: 시술일 포함 1-2일<br/>cautionDays: 3-5일<br/>recoveryDays: 전체 다운타임 기간

        DomainService->>DomainService: calculateSensitiveDays()
        DomainService->>DomainService: calculateCautionDays()
        DomainService->>DomainService: calculateRecoveryDays()

        DomainService-->>Facade: DowntimePeriods<br/>(sensitiveDays, cautionDays, recoveryDays)
        deactivate DomainService
    end

    Note over Facade: 이벤트별 remainingDays 계산

    loop 각 Event에 대해
        Facade->>Facade: calculateRemainingDays(scheduledDate, today)
    end

    Note over Facade: 날짜별로 그룹핑<br/>Map<LocalDate, List<CalendarEvent>>

    Facade->>Facade: groupByDate(procedures, events)

    Note over Facade: CalendarResponse 생성<br/>날짜 순으로 정렬

    Facade->>Facade: buildCalendarResponse()

    Facade-->>Controller: CalendarResponse
    deactivate Facade

    Controller->>Controller: ApiResponse.success(response)
    Controller-->>Client: 200 OK<br/>{"code":"S200", "message":"성공", "data":{...}}
    deactivate Controller
```

## 7. 챌린지 생성

### 기능 설명
7일간의 스킨케어 루틴 챌린지를 생성합니다.

### 주요 기능
- 관리 방향(beautyDirection) 선택
- AI 추천 루틴 또는 커스텀 루틴 설정
- 7일간의 일일 루틴 자동 생성

### 처리 흐름
1. 루틴 개수 검증 (1-10개)
2. 활성 챌린지 중복 확인 (동시에 1개만 가능)
3. 챌린지 기간 계산 (오늘부터 7일)
4. Challenge 엔티티 생성 (title은 beautyDirection 기반)
5. beautyDirection 관계 저장
6. 루틴 21개 메모리 생성 (루틴 수 × 7일)
7. Batch Insert로 루틴 일괄 저장
8. 응답 생성 (type: "AI_RECOMMENDED" 포함)

### 성능 최적화
- **Batch Insert**: 21개 루틴을 `saveAll()`로 한 번에 저장 (21번 쿼리 → 1번 쿼리)

### ERD 연관
- `challenges` 테이블에 챌린지 저장
- `challenge_beauty_directions` 관계 테이블로 관리 방향 저장
- `challenge_routines` 테이블에 21개 루틴 저장 (3개 × 7일)

### 검증 사항
- 활성 챌린지 1개만 허용
- 루틴 개수 1-10개 제한
- 각 루틴명 100자 이하

```mermaid
sequenceDiagram
    actor Client
    participant Controller as ChallengeController
    participant Facade as ChallengeFacade
    participant ChallengeService as ChallengeService
    participant RoutineService as ChallengeRoutineService
    participant BeautyDirectionRepo as BeautyDirectionRepository
    participant ChallengeBeautyDirectionRepo as ChallengeBeautyDirectionRepository
    participant HomecareRoutineRepo as HomecareRoutineRepository
    participant ChallengeRepo as ChallengeRepository
    participant RoutineRepo as ChallengeRoutineRepository
    participant StatisticsRepo as ChallengeStatisticsRepository
    participant DB as Database

    Client->>Controller: POST /api/challenges<br/>{homecareRoutineId: 1,<br/>beautyDirection: "전체적으로 밝아보이게",<br/>routineNames: ["진정 토너", "선크림 바르기", "충분한 수분 섭취"]}
    activate Controller

    Note over Controller: @Valid로 DTO 검증<br/>(homecareRoutineId, beautyDirection, routineNames 필수<br/>routineNames: 1~10개, 각 100자 이하)

    alt routineNames가 10개 초과인 경우
        Controller-->>Client: 400 Bad Request<br/>{"code":"E001", "message":"루틴은 최대 10개까지 가능합니다"}
    end

    Controller->>Facade: createChallenge(userId, request)
    activate Facade

    Note over Facade: @Transactional<br/>챌린지 + 루틴들 일괄 생성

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

    alt 이미 활성 챌린지가 존재
        Facade-->>Controller: throw ActiveChallengeExistsException
        Controller-->>Client: 400 Bad Request<br/>{"code":"E001", "message":"이미 진행 중인 챌린지가 있습니다"}
    end

    Note over Facade: homecare_routines 조회 및 검증
    Facade->>HomecareRoutineRepo: findById(homecareRoutineId)
    activate HomecareRoutineRepo
    HomecareRoutineRepo->>DB: SELECT * FROM homecare_routines<br/>WHERE id = ?
    DB-->>HomecareRoutineRepo: HomecareRoutine 또는 null
    HomecareRoutineRepo-->>Facade: Optional<HomecareRoutine>
    deactivate HomecareRoutineRepo

    alt homecare_routines가 존재하지 않음
        Facade-->>Controller: throw HomecareRoutineNotFoundException
        Controller-->>Client: 404 Not Found<br/>{"code":"E404", "message":"홈케어 루틴 타입을 찾을 수 없습니다"}
    end

    Note over Facade: 기간 계산<br/>startDate = today<br/>endDate = today + 6일 (7일 챌린지)
    Facade->>Facade: calculateChallengePeriod()

    Note over Facade: Challenge 엔티티 생성<br/>(title은 beautyDirection 기반 또는 고정값)
    Facade->>ChallengeService: createChallenge(userId, homecareRoutineId, beautyDirection, startDate, endDate)
    activate ChallengeService

    ChallengeService->>ChallengeService: Challenge.create(<br/>userId, homecareRoutineId, title, startDate, endDate)

    ChallengeService->>ChallengeRepo: save(challenge)
    activate ChallengeRepo
    ChallengeRepo->>DB: INSERT INTO challenges<br/>(user_id, homecare_routines_id, title, start_date, end_date, is_active, total_days)<br/>VALUES (?, ?, ?, ?, ?, true, 7)
    DB-->>ChallengeRepo: Challenge (with ID)
    ChallengeRepo-->>ChallengeService: Challenge
    deactivate ChallengeRepo

    ChallengeService-->>Facade: Challenge
    deactivate ChallengeService

    Note over Facade: beautyDirection 저장
    Facade->>BeautyDirectionRepo: findByContent(beautyDirection)
    activate BeautyDirectionRepo
    BeautyDirectionRepo->>DB: SELECT * FROM beauty_directions<br/>WHERE content = ?
    DB-->>BeautyDirectionRepo: BeautyDirection 또는 null
    BeautyDirectionRepo-->>Facade: Optional<BeautyDirection>
    deactivate BeautyDirectionRepo

    alt beautyDirection이 존재하는 경우
        Note over Facade: challenge_beauty_directions 관계 생성
        Facade->>ChallengeBeautyDirectionRepo: save(challengeId, directionId)
        activate ChallengeBeautyDirectionRepo
        ChallengeBeautyDirectionRepo->>DB: INSERT INTO challenge_beauty_directions<br/>(challenge_id, direction_id)<br/>VALUES (?, ?)
        DB-->>ChallengeBeautyDirectionRepo: ChallengeBeautyDirection
        ChallengeBeautyDirectionRepo-->>Facade: ChallengeBeautyDirection
        deactivate ChallengeBeautyDirectionRepo
    end

    Note over Facade: 루틴 21개를 메모리에 생성<br/>(3개 루틴 * 7일 = 21개)

    Facade->>Facade: routines = []

    loop 각 routineName에 대해
        loop 7일 (day 0 to 6)
            Facade->>Facade: scheduledDate = startDate + day
            Facade->>Facade: routines.add(<br/>ChallengeRoutine.create(challengeId, name, scheduledDate))
        end
    end

    Note over Facade: Batch Insert로 성능 최적화
    Facade->>RoutineService: createRoutinesInBatch(challengeId, routines)
    activate RoutineService

    RoutineService->>RoutineRepo: saveAll(routines)
    activate RoutineRepo
    RoutineRepo->>DB: INSERT INTO challenge_routines<br/>(challenge_id, name, scheduled_date, is_complete)<br/>VALUES (?, ?, ?, false), ..., (?, ?, ?, false) -- 21개
    DB-->>RoutineRepo: List<ChallengeRoutine> (with IDs)
    RoutineRepo-->>RoutineService: List<ChallengeRoutine>
    deactivate RoutineRepo

    RoutineService-->>Facade: List<ChallengeRoutine>
    deactivate RoutineService

    Note over Facade: challenge_statistics 초기화<br/>(completed_count=0, total_routine_count=21)
    Facade->>ChallengeService: initializeChallengeStatistics(challengeId, totalRoutineCount)
    activate ChallengeService

    ChallengeService->>StatisticsRepo: save(statistics)
    activate StatisticsRepo
    StatisticsRepo->>DB: INSERT INTO challenge_statistics<br/>(challenge_id, completed_count, total_routine_count)<br/>VALUES (?, 0, 21)
    DB-->>StatisticsRepo: ChallengeStatistics (with ID)
    StatisticsRepo-->>ChallengeService: ChallengeStatistics
    deactivate StatisticsRepo

    ChallengeService-->>Facade: ChallengeStatistics
    deactivate ChallengeService

    Note over Facade: 응답 생성 (재조회 불필요)<br/>각 루틴에 type 추가
    Facade->>Facade: buildChallengeCreationResponse(<br/>challenge, routineNames, type="AI_RECOMMENDED")

    Facade-->>Controller: ChallengeCreationResponse
    deactivate Facade

    Controller->>Controller: ApiResponse.success(response)
    Controller-->>Client: 201 Created<br/>{"code":"S200", "message":"챌린지가 생성되었습니다", "data":{...}}
    deactivate Controller
```