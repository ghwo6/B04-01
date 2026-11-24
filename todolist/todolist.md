# B04-01 To-Do List: 컴퓨터가 알아서 자기 상태를 점검하게 만들기

> **참고 문서**: `pdf/B04-01 컴퓨터가 알아서 자기 상태를 점검하게 만들기 .pdf`  
> **분야/구분**: AI/SW 기초 / Linux와 OS (필수, 40시간)  
> **개발 환경**: Ubuntu 22.04 LTS 또는 동등 리눅스 환경 (컨테이너/VM)

---

## 제출 산출물 요약

- [ ] **1. 요구사항 수행 내역서 (문서 1개)**: 단계별 설정/명령어 기록 + 필수 증거 자료 8종
- [ ] **2. 자동화 스크립트 소스코드**: `monitor.sh` (Bash로만 작성)
- [ ] *(선택)* **보너스 스크립트**: `report.sh` (요약 리포트) 및 시간 기반 로그 보존 스크립트

---

## 전체 진행 흐름 (Roadmap)

```text
[Phase 0] 사전 준비, 필수 패키지 및 제약 사항 확인
   ↓
[Phase 1] 기본 보안 및 네트워크 설정 (SSH 20022, Root 차단, 방화벽)
   ↓
[Phase 2] 계정 / 그룹 / 권한 및 디렉토리 구조 구축 (최소 권한, ACL)
   ↓
[Phase 3] 앱 실행 환경 구성 및 부트 시퀀스 5단계 [OK] 검증
   ↓
[Phase 4] 시스템 관제 자동화 스크립트(monitor.sh) 구현 및 로그 로테이션
   ↓
[Phase 5] crontab 매분 자동 실행 등록 및 로그 누적 검증
   ↓
[Phase 6] (선택) 보너스 과제 (report.sh, 시간 기반 로그 아카이빙/삭제)
   ↓
[Phase 7] 필수 증거 자료 8종 취합 및 최종 보고서/소스코드 정리
   ↓
[Phase 8] 과제 목표 6가지 자가 점검
```

---

## Phase 0. 사전 준비 및 제약 사항 확인

- [ ] **개발 환경 확인**: Ubuntu 22.04 LTS (또는 동등 Linux 환경, 컨테이너/VM) 접속
- [ ] **제공 파일 확인**: `agent-app.zip` 준비 (`agent-app-linux-x86` / `agent-app-linux-arm64` 중 아키텍처에 맞게 선택)
- [ ] **필수 패키지 확인**: `acl`, `ufw` 또는 `firewalld`, `cron`, `iproute2`(`ss`) 또는 `net-tools` 등 설치 여부 확인
- [ ] **제약 사항 확인**
  - [ ] 자동화 스크립트는 **Bash로만 작성** (Python 등 대체 금지)
  - [ ] 필요한 경우에만 `sudo` 사용 (가능한 일반 계정으로 진행)
  - [ ] 제공된 앱은 실행 대상이며, 관제/자동화 스크립트 구현에 집중

---

## Phase 1. 기본 보안 및 네트워크 설정

### 1-1. SSH 설정 (`/etc/ssh/sshd_config` 또는 `sshd_config.d/`)
- [ ] SSH 접속 포트를 `20022`로 변경 (`Port 20022`)
- [ ] Root 원격 로그인 차단 (`PermitRootLogin no`)
- [ ] SSH 데몬 재시작 (`sudo systemctl restart ssh` 또는 `sshd`)
- [ ] **[증빙 1]** `sshd` 설정 파일(`Port`, `PermitRootLogin`) 및 포트 리슨 상태 확인 (`ss -tulnp | grep 20022`)

### 1-2. 방화벽 설정 (UFW 또는 firewalld 중 택1)
- [ ] 방화벽 기본 정책 설정 (인바운드 기본 차단)
- [ ] 인바운드 허용 포트를 `TCP 20022` (SSH), `TCP 15034` (APP)만 허용
- [ ] 방화벽 활성화
- [ ] **[증빙 2]** 방화벽 규칙 및 활성화 상태 확인 (`sudo ufw status verbose` 또는 `sudo firewall-cmd --list-all`)

---

## Phase 2. 계정 / 그룹 / 권한 체계 (협업 + 최소 권한)

### 2-1. 그룹 및 계정 생성
- [ ] 그룹 생성
  - [ ] `agent-common` 생성
  - [ ] `agent-core` 생성
- [ ] 계정 생성 및 그룹 배속
  - [ ] `agent-admin` 생성 — 운영/관리, cron 실행자 (소속: `agent-common`, `agent-core`)
  - [ ] `agent-dev` 생성 — 개발/운영, `monitor.sh` 작성자 (소속: `agent-common`, `agent-core`)
  - [ ] `agent-test` 생성 — QA/테스트 (소속: `agent-common`만 포함)
- [ ] **[증빙 3]** 계정/그룹 구성 확인 (`id agent-admin`, `id agent-dev`, `id agent-test`)

### 2-2. 디렉토리 구조 및 접근 권한/ACL 설정
- [ ] 디렉토리 생성 (`$AGENT_HOME` 기준, 예: `/home/agent-admin/agent-app`)
  - [ ] `$AGENT_HOME`
  - [ ] `$AGENT_HOME/upload_files`
  - [ ] `$AGENT_HOME/api_keys`
  - [ ] `$AGENT_HOME/bin` (관제 스크립트 위치)
  - [ ] `/var/log/agent-app`
- [ ] 접근 권한 및 ACL 설정
  - [ ] `$AGENT_HOME/upload_files`: `group=agent-common`, R/W 가능 (`chmod 775` 또는 `770`, 필요 시 ACL)
  - [ ] `$AGENT_HOME/api_keys`: `group=agent-core` ONLY, R/W 가능 (`agent-test`/기타 사용자 차단, `chmod 770` 등)
  - [ ] `/var/log/agent-app`: `group=agent-core` ONLY, R/W 가능
- [ ] **[증빙 4]** 디렉토리 구조 및 소유권/권한/ACL 확인 (`ls -ld`, `getfacl`)

---

## Phase 3. 애플리케이션 실행 환경 구성 (제공 Python 앱)

### 3-1. 키 파일 생성
- [ ] 경로: `$AGENT_HOME/api_keys/t_secret.key`
- [ ] 내용: `agent_api_key_test` (1줄)
- [ ] 권한: `agent-core` 소속만 읽을 수 있도록 제한

### 3-2. 환경 변수 구성 (`/etc/environment`, `agent-admin`의 `.bashrc` 또는 실행 프로필)
- [ ] `AGENT_HOME` (예: `/home/agent-admin/agent-app`)
- [ ] `AGENT_PORT=15034`
- [ ] `AGENT_UPLOAD_DIR=$AGENT_HOME/upload_files`
- [ ] `AGENT_KEY_PATH=$AGENT_HOME/api_keys/t_secret.key`
- [ ] `AGENT_LOG_DIR=/var/log/agent-app` (미지정 시 기본값이나 지정 권장)

### 3-3. 앱 실행 및 부트 검증
- [ ] **일반 계정(`agent-admin`)**으로 앱 실행 (루트 실행 금지, 종료는 `Ctrl+C`)
- [ ] **[증빙 5]** Boot Sequence 5단계 모두 `[OK]` 및 `"Agent READY"` 출력 확인
  1. `[1/5] Checking User Account [OK]`
  2. `[2/5] Verifying Environment Variables [OK]`
  3. `[3/5] Checking Required Files [OK]`
  4. `[4/5] Checking Port Availability [OK]`
  5. `[5/5] Verifying Log Permission [OK]`
- [ ] 앱이 `0.0.0.0:15034`로 LISTEN 상태인지 확인 (`ss -tulnp | grep 15034`)

---

## Phase 4. 시스템 관제 자동화 스크립트 (`monitor.sh`) 구현

### 4-1. 파일 위치 및 권한 정책
- [ ] 경로: `$AGENT_HOME/bin/monitor.sh` (Bash로만 작성)
- [ ] 소유자: `agent-dev` / 그룹: `agent-core` / 권한: `750` (`rwxr-x---`)
- [ ] `agent-admin`이 `agent-core` 그룹 소속으로 실행 가능한지 확인

### 4-2. Health Check (실패 시 즉시 `exit 1`)
- [ ] 프로세스: `agent_app.py` (또는 제공 앱 바이너리명) 실행 상태 확인, 비정상 시 `exit 1`
- [ ] 포트: `TCP 15034` LISTEN 상태 확인, 비정상 시 `exit 1`

### 4-3. 상태 점검 (종료하지 않고 경고만 출력)
- [ ] 방화벽(UFW 또는 firewalld) 활성화 상태 점검, 비활성 시 `[WARNING]` 출력

### 4-4. 자원 수집 및 임계값 경고 (경고만 출력)
- [ ] CPU 사용률(%) 수집 → `CPU > 20%` 시 `[WARNING]`
- [ ] 메모리 사용률(%) 수집 → `MEM > 10%` 시 `[WARNING]`
- [ ] 디스크 사용률(Root partition, Used %) 수집 → `DISK_USED > 80%` 시 `[WARNING]`

### 4-5. 로그 기록 및 용량 관리
- [ ] 로그 파일: `/var/log/agent-app/monitor.log`
- [ ] 로그 포맷: `[YYYY-MM-DD HH:MM:SS] PID:... CPU:..% MEM:..% DISK_USED:..%`
- [ ] 로그 파일 용량 관리: 최대 `10MB` / `10개` 파일 유지 (`logrotate` 설정 또는 스크립트 내 로테이션 로직 구현)
- [ ] **[증빙 6]** `monitor.sh` 수동 실행 결과(프로세스/포트/리소스/경고) 콘솔 출력 확인

---

## Phase 5. 자동 실행 (`cron`) 설정 및 검증

- [ ] `agent-admin` 계정의 `crontab`에 `monitor.sh` 매분 실행 등록 (`crontab -e -u agent-admin`)
  - 예: `* * * * * /home/agent-admin/agent-app/bin/monitor.sh`
- [ ] 등록 후 1~2분 대기하여 자동 실행 동작 확인
- [ ] **[증빙 7]** `/var/log/agent-app/monitor.log` 누적 기록(최근 라인) 확인 (`tail -n 10 /var/log/agent-app/monitor.log`)
- [ ] **[증빙 8]** `crontab -l -u agent-admin` 등록 내역 및 1분 후 로그 라인 증가 확인

---

## Phase 6. 보너스 과제 (선택)

### 보너스 1 — `report.sh` 요약 리포트 자동 생성
- [ ] `monitor.log`를 분석해 CPU/MEM/DISK의 평균, 최대(발생 시각 포함), 최소(발생 시각 포함), 샘플 수를 콘솔 출력
- [ ] *(선택)* 시작/종료 시간을 인자로 입력받아 해당 구간의 로그만 필터링 분석

### 보너스 2 — 시간 기반 로그 보존 정책 (압축/아카이브/삭제)
- [ ] 7일 이상 경과한 `/var/log/agent-app/*.log` 파일 압축
- [ ] 압축 파일을 `/var/log/monitor/agent-app/archive/`로 이동
- [ ] 30일 이상 경과한 `/var/log/monitor/agent-app/archive/*.gz` 파일 삭제
- [ ] *(권장)* 예외 처리 포함 (디렉토리 미존재, 권한 부족, 대상 파일 0개 등에서 안전하게 종료/경고)

---

## Phase 7. 최종 결과물 및 필수 증거 자료 체크리스트

### 7-1. 필수 증거 자료 8종 최종 확인
- [ ] `[증빙 1]` SSH 포트 변경(`20022`) 및 Root 원격 접속 차단 설정 확인 내역
- [ ] `[증빙 2]` 방화벽(UFW 또는 firewalld) 활성화 및 `20022/tcp`, `15034/tcp`만 허용 내역
- [ ] `[증빙 3]` 계정/그룹(`agent-admin`/`dev`/`test`, `agent-common`/`core`) 생성 확인 내역
- [ ] `[증빙 4]` 디렉토리 구조 및 권한(ACL 포함) 확인 내역
- [ ] `[증빙 5]` 앱 Boot Sequence 5단계 `[OK]` 및 `"Agent READY"` 확인 내역
- [ ] `[증빙 6]` `monitor.sh` 실행 결과(프로세스/포트/리소스/경고) 내역
- [ ] `[증빙 7]` `/var/log/agent-app/monitor.log` 누적 기록 확인(최근 라인) 내역
- [ ] `[증빙 8]` `crontab` 매분 실행 등록 및 자동 실행 확인(1분 후 로그 증가) 내역

### 7-2. 제출 산출물 정리
- [ ] **요구사항 수행 내역서 (문서 1개)** 작성 (설정/명령어 기록 + 위 8종 증거 포함)
- [ ] **`monitor.sh` 소스코드** 최종 정리 및 주석 보완

---

## Phase 8. 과제 목표 자가 점검 (설명 가능 여부)

- [ ] SSH 포트 변경과 Root 원격 접속 차단이 왜 기본 보안에 해당하는지 설명할 수 있다.
- [ ] UFW 또는 firewalld 중 하나를 선택해 "필요 포트만 허용"하는 방화벽 정책을 구성하고 검증할 수 있다.
- [ ] 역할 기반 계정/그룹과 ACL을 통해 "공유 디렉토리"와 "보안 디렉토리"를 분리하는 이유를 설명할 수 있다.
- [ ] 환경 변수(`AGENT_HOME` 등)로 실행 환경을 고정하는 이유와 검증 방법을 설명할 수 있다.
- [ ] 쉘 스크립트로 프로세스/포트/리소스 상태를 수집하고, 로그로 남겨 운영 문제를 추적하는 흐름을 설명할 수 있다.
- [ ] `crontab`으로 모니터링을 주기 실행시키고, 로그 보존 정책(압축/삭제)이 왜 필요한지 설명할 수 있다.
