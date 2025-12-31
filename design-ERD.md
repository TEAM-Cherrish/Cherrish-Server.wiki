# ERD

https://dbdiagram.io/d/6954e82d39fa3db27bdeb888

<img width="2498" height="1156" alt="image" src="https://github.com/user-attachments/assets/8be18cc4-1616-4c12-8b53-4599b61def21" />


```
// 1. 사용자 관리
Table users {
  id bigint [pk, increment]
  name varchar(50) [not null]
  age int [not null, note: '한국 나이']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

// 2. 시술 관리
Table procedures {
  id bigint [pk, increment]
  name varchar(100) [not null, note: '레이저 토닝 등']
  category varchar(50) [not null, note: '레이저, 보톡스/필러, 리프팅, 필링, 스킨케어']
  min_downtime_days int [not null, default: 0]
  max_downtime_days int [not null, default: 0]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table worries {
  id bigint [pk, increment]
  content varchar(100) [not null, note: '여드름/트러블, 색소/잡티 등']
}

Table procedure_worries {
  id bigint [pk, increment]
  procedure_id bigint [not null, ref: > procedures.id]
  worry_id bigint [not null, ref: > worries.id]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table user_procedures {
  id bigint [pk, increment]
  user_id bigint [not null, ref: > users.id]
  procedure_id bigint [not null, ref: > procedures.id]
  scheduled_at datetime [not null, note: '예약 날짜/시간']
  downtime_days int [null, note: '개인 다운타임 (일)']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table care_messages {
  id bigint [pk, increment]
  date int [not null, note: '시술 후 날짜']
  care_message varchar(100) [not null]
}

// 3. 캘린더 관리
Table important_events {
  id bigint [pk, increment]
  user_id bigint [not null, ref: > users.id]
  title varchar(100) [not null, note: '웨딩 촬영, 여행, 면접 등']
  scheduled_date date [not null]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

// 4. 챌린지 관리
Table challenges {
  id bigint [pk, increment]
  user_id bigint [not null, ref: > users.id]
  homecare_routines_id bigint [not null, ref: > homecare_routines.id]
  title varchar(100) [not null, note: '챌린지 제목']
  is_active boolean [not null, default: true]
  total_days int [not null, default: 7]
  start_date date [not null]
  end_date date [not null]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table challenge_statistics {
  id bigint [pk, increment]
  challenge_id bigint [not null, ref: > challenges.id]
  completed_count int [not null, default: 0, note: '완료한 루틴 개수']
  total_routine_count int [not null, note: '전체 루틴 개수']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table beauty_directions {
  id bigint [pk, increment]
  content varchar(100) [not null, note: '전체적으로 밝아보이게, 톤 개선 등']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table challenge_beauty_directions {
  id bigint [pk, increment]
  challenge_id bigint [not null, ref: > challenges.id]
  direction_id bigint [not null, ref: > beauty_directions.id]
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table homecare_routines {
  id bigint [pk, increment]
  content varchar(100) [not null, note: '피부 컨디션, 회복·다운타임 케어 등']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}

Table challenge_routines {
  id bigint [pk, increment]
  challenge_id bigint [not null, ref: > challenges.id]
  name varchar(100) [not null, note: '루틴명']
  scheduled_date date [not null, note: '루틴 예정일']
  is_complete boolean [not null, default: false, note: '완료 여부']
  created_at datetime [not null, default: `CURRENT_TIMESTAMP`]
  updated_at datetime [not null, default: `CURRENT_TIMESTAMP`]
}
```