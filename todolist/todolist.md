# B04-01 To-Do List: 컴퓨터가 알아서 자기 상태를 점검하게 만들기

> **참고 문서**: `pdf/B04-01 컴퓨터가 알아서 자기 상태를 점검하게 만들기.pdf`  
> **분야 / 구분**: AI/SW 기초 / Linux와 OS (학습시간 40시간)  
> **개발 환경**: Ubuntu 22.04 LTS 또는 동등 리눅스 환경 (이전 미션 Linux 컨테이너/VM 사용 권장)

---

## 1. 제출 산출물 요약

- [ ] **1. 요구사항 수행 내역서 (문서 1개)**
  - 단계별 설정 및 명령어 기록 (SSH 포트, 방화벽 규칙, 계정/그룹/ACL, 디렉토리/권한, 환경 변수, cron 등록 등)
  - 필수 증거 자료 8종 포함
- [ ] **2. 자동화 스크립트 소스코드**
  - 필수: `monitor.sh` (시스템 상태 수집 및 로깅 스크립트, **Bash 전용**)
  - *(선택/보너스)*: `report.sh` (요약 리포트), 시간 기반 로그 보존 정책 스크립트

---

## 2. 전체 진행 흐름 (Roadmap)

```text
[Phase 0] 환경 준비, 제공 파일 및 제약 사항 확인
   ↓
[Phase 1] 기본 보안 및 네트워크 설정 (SSH 20022, Root 차단, 방화벽)
   ↓
[Phase 2] 계정 / 그룹 / 권한 및 디렉토리 구조 구축 (협업 + 최소 권한, ACL)
   ↓
[Phase 3] 애플리케이션 실행 환경 구성 및 Boot Sequence 5단계 [OK] 검증
   ↓
[Phase 4] 시스템 관제 자동화 스크립트(monitor.sh) 구현 및 로그 용량 관리
   ↓
[Phase 5] crontab 매분 자동 실행 등록 및 로그 자동 누적 검증
   ↓
[Phase 6] (보너스) 요약 리포트(report.sh) & 시간 기반 로그 보존 정책 구현
   ↓
[Phase 7] 최종 산출물(수행 내역서 + 스크립트) 정리 및 제출 점검
   ↓
[Phase 8] 과제 목표 6가지 자가 점검 (스스로 설명 가능 여부 확인)
```

---

## 3. 📸 스크린샷(증빙) 캡처 한눈에 보기

> 작업하면서 아래 표를 체크리스트로 활용하세요.  
> - **🔴 필수**: PDF `필수 증거 자료 체크리스트`에 명시된 8종 (누락 시 감점/미충족)  
> - **🟡 권장**: 실제 동작·권한 차단·보너스 과제를 객관적으로 증명해 문서 완성도를 높이는 항목

### 🔴 필수 캡처 (8종)

| 번호 | 단계 | 캡처 대상 | 확인 명령어 예시 | 완료 |
| :---: | :---: | :--- | :--- | :---: |
| **필수 1** | Phase 1-1 | SSH 포트(`20022`) 및 Root 원격 접속 차단 설정 + 포트 리슨 상태 | `grep -E 'Port\|PermitRootLogin' /etc/ssh/sshd_config`, `ss -tulnp \| grep 20022` | [ ] |
| **필수 2** | Phase 1-2 | 방화벽(UFW 또는 firewalld) 활성화 및 `20022/tcp`, `15034/tcp`만 허용 | `sudo ufw status verbose` 또는 `sudo firewall-cmd --list-all` | [ ] |
| **필수 3** | Phase 2-1 | 계정(`agent-admin/dev/test`) 및 그룹(`agent-common/core`) 구성 확인 | `id agent-admin; id agent-dev; id agent-test` | [ ] |
| **필수 4** | Phase 2-2 | 디렉토리 구조 및 소유권/권한(ACL 포함) 확인 | `ls -ld ...`, `getfacl ...` | [ ] |
| **필수 5** | Phase 3-3 | 앱 Boot Sequence 5단계 `[OK]` 및 `"Agent READY"` 출력 | 일반 계정(`agent-admin`) 앱 실행 화면 | [ ] |
| **필수 6** | Phase 4 | `monitor.sh` 수동 실행 콘솔 결과 (프로세스/포트/방화벽/리소스/경고) | `$AGENT_HOME/bin/monitor.sh` 실행 출력 | [ ] |
| **필수 7** | Phase 5 | `/var/log/agent-app/monitor.log` 누적 기록 확인 (최근 라인) | `tail -n 10 /var/log/agent-app/monitor.log` | [ ] |
| **필수 8** | Phase 5 | `crontab` 매분 실행 등록 내역 및 1분 후 로그 라인 증가 확인 | `crontab -l -u agent-admin` + 시간차 `tail` 비교 | [ ] |

### 🟡 권장 캡처 (검증 강화 및 보너스)

| 번호 | 단계 | 캡처 대상 | 확인 포인트 | 완료 |
| :---: | :---: | :--- | :--- | :---: |
| **권장 A** | Phase 2-2 | `agent-test`의 `api_keys` / `/var/log/agent-app` 접근 거부 테스트 | 최소 권한 정책이 실제로 차단(`Permission denied`)되는지 증명 | [ ] |
| **권장 B** | Phase 3-3 | 앱 실행 중 `0.0.0.0:15034` LISTEN 상태 확인 | `ss -tulnp \| grep 15034` 출력 | [ ] |
| **권장 C** | Phase 4-1/2 | `monitor.sh` 권한(`750`, `agent-dev:agent-core`) 및 비정상 시 `exit 1` 동작 | `ls -l $AGENT_HOME/bin/monitor.sh`, 앱 중지 시 `echo $?` = `1` | [ ] |
| **권장 D** | Phase 4-5 | 로그 용량 관리(10MB / 10개 유지) 설정 또는 로테이션 테스트 | `/etc/logrotate.d/...` 또는 스크립트 로테이션 실행 결과 | [ ] |
| **권장 E** | Phase 6-1 | *(보너스 1)* `report.sh` 콘솔 출력 (전체 요약 + 기간 필터링) | 평균/최대(시각)/최소(시각)/샘플 수 출력 확인 | [ ] |
| **권장 F** | Phase 6-2 | *(보너스 2)* 7일 경과 압축 → 아카이브 이동 → 30일 경과 삭제 + 예외 처리 | `touch -d` 시뮬레이션 및 대상 0개/경로 미존재 시 안전 종료 | [ ] |

---

## 4. 단계별 상세 To-Do List

### Phase 0. 사전 준비 및 제약 사항 확인

- [ ] **개발 환경 확인**: Ubuntu 22.04 LTS (또는 동등 Linux 환경, 컨테이너/VM) 접속 확인
- [ ] **제공 파일 확인**: `agent-app.zip` 압축 해제 및 아키텍처에 맞는 바이너리 선택
  - `agent-app-linux-x86` (x86_64) / `agent-app-linux-arm64` (ARM / Apple Silicon)
- [ ] **필수 패키지 설치 확인**: `openssh-server`, `ufw` 또는 `firewalld`, `acl`, `cron`, `iproute2`(`ss`)
- [ ] **제약 사항 숙지**
  - [ ] 자동화 스크립트는 **Bash로만 작성** (Python 등 타 언어로 대체 금지)
  - [ ] 필요한 경우에만 `sudo` 사용 (가능한 일반 계정으로 진행)
  - [ ] 제공된 앱은 실행 대상이며, 관제/자동화 스크립트 구현에 집중

> `cf)` 왜 서버 자동화에서 Python 대신 순수 Bash만으로 작성하는 제약이 걸릴까? 최소 설치된 리눅스 서버/컨테이너 환경에서는 Python이나 외부 런타임이 없을 수 있지만, POSIX 쉘/Bash와 기본 유틸리티(`ps`, `ss`, `awk`, `df`, `cron`)는 거의 항상 존재한다. 또한 습관적으로 `sudo`나 `root`를 쓰면 실수 한 번이 시스템 전체 장애로 이어지므로 "최소 권한 습관"이 필수다.

---

### Phase 1. 기본 보안 및 네트워크 설정

#### 1-1. SSH 설정 (`/etc/ssh/sshd_config` 또는 `/etc/ssh/sshd_config.d/`)
- [ ] SSH 접속 포트를 `20022`로 변경 (`Port 20022`)
- [ ] Root 원격 로그인 차단 (`PermitRootLogin no`)
- [ ] 설정 문법 점검(`sudo sshd -t`) 후 SSH 데몬 재시작 (`sudo systemctl restart ssh` 또는 `sshd`)
- [ ] **📸 [필수 캡처 1]** `sshd` 설정 파일(`Port 20022`, `PermitRootLogin no`) 및 포트 리슨 상태(`ss -tulnp | grep 20022`) 확인

> `cf)` SSH 기본 포트(22)를 `20022`로 바꾸고 `PermitRootLogin no`를 설정하는 이유는 무엇일까? 인터넷에 노출된 서버의 22번 포트에는 전 세계 봇의 무차별 대입(Brute-force) 공격이 끊임없이 들어온다. 기본 포트를 변경하면 자동화된 스캔 노이즈를 크게 줄일 수 있고, `root` 원격 로그인을 막아두면 공격자가 `root` 계정 하나로 즉시 최고 권한을 탈취하는 경로를 차단하며, 누가 어떤 일반 계정으로 접속해 `sudo`를 썼는지 감사 추적(Audit)도 가능해진다.

#### 1-2. 방화벽 설정 (UFW 또는 firewalld 중 택1)
- [ ] 방화벽 기본 정책을 **인바운드 기본 차단(Default Deny)**으로 설정
- [ ] 인바운드 허용 포트를 **TCP `20022` (SSH)**, **TCP `15034` (APP)** 2개만 허용
- [ ] 방화벽 활성화 (`sudo ufw enable` 또는 `sudo systemctl enable --now firewalld`)
- [ ] **📸 [필수 캡처 2]** 방화벽 규칙 및 활성화 상태 확인 (`sudo ufw status verbose` 또는 `sudo firewall-cmd --list-all`)

> `cf)` "필요 없는 포트를 막는 방식(Blacklist)" 대신 "기본 차단 후 필요한 포트만 허용하는 방식(Whitelist)"을 왜 기본 원칙으로 삼을까? 서버에는 개발 중 임시로 띄운 서비스나 기본 설치된 데몬이 의도치 않은 포트를 열 수 있다. 기본 차단 정책을 적용해 두면 명시적으로 허가하지 않은 공격 표면(Attack Surface)이 외부로 노출되는 사고를 원천 차단할 수 있다. (단, SSH 포트를 먼저 허용하지 않고 방화벽을 켜면 본인 접속까지 끊길 수 있으므로 적용 순서도 중요하다.)

---

### Phase 2. 계정 / 그룹 / 권한 체계 (협업 + 최소 권한)

#### 2-1. 그룹 및 계정 생성
- [ ] 그룹 생성
  - [ ] `agent-common` 생성 (공통 협업 그룹)
  - [ ] `agent-core` 생성 (핵심 운영/보안 그룹)
- [ ] 계정 생성 및 그룹 배속
  - [ ] `agent-admin` — 운영/관리, `cron` 실행자 (소속: `agent-common`, `agent-core`)
  - [ ] `agent-dev` — 개발/운영, `monitor.sh` 작성자 (소속: `agent-common`, `agent-core`)
  - [ ] `agent-test` — QA/테스트 (소속: `agent-common` **만** 포함)
- [ ] **📸 [필수 캡처 3]** 각 계정의 소속 그룹 확인 (`id agent-admin`, `id agent-dev`, `id agent-test`)

> `cf)` 왜 하나의 공용 계정으로 작업하지 않고 `admin`, `dev`, `test`로 계정을 분리할까? 역할 기반 접근 제어(RBAC)와 최소 권한 원칙(Principle of Least Privilege) 때문이다. QA/테스트 담당자(`agent-test`)가 실수하거나 계정이 탈취되더라도 운영 비밀키(`api_keys`)나 운영 로그(`/var/log/agent-app`)에 접근할 수 없도록 피해 반경(Blast Radius)을 격리하는 설계다.

#### 2-2. 디렉토리 구조 및 접근 권한 / ACL 설정
- [ ] 디렉토리 생성 (`$AGENT_HOME` 기준, 예: `/home/agent-admin/agent-app`)
  - [ ] `$AGENT_HOME`
  - [ ] `$AGENT_HOME/upload_files`
  - [ ] `$AGENT_HOME/api_keys`
  - [ ] `$AGENT_HOME/bin` (관제 스크립트 위치)
  - [ ] `/var/log/agent-app`
- [ ] 핵심 접근 권한 및 ACL 설정
  - [ ] `$AGENT_HOME/upload_files`: `group=agent-common`, R/W 가능 (`chmod 770` 또는 `2770` + 필요 시 `setfacl`)
  - [ ] `$AGENT_HOME/api_keys`: `group=agent-core` **ONLY**, R/W 가능 (`agent-test` 및 기타 사용자 차단)
  - [ ] `/var/log/agent-app`: `group=agent-core` **ONLY**, R/W 가능 (`agent-test` 및 기타 사용자 차단)
- [ ] **📸 [필수 캡처 4]** 디렉토리 구조 및 소유권/권한/ACL 확인 (`ls -ld`, `getfacl`)
- [ ] **📷 [권장 캡처 A]** `agent-test` 계정으로 `api_keys`, `/var/log/agent-app` 접근 시 `Permission denied` 확인 및 `upload_files` 쓰기 가능 확인

> `cf)` 기본 리눅스 권한(`rwx` — 소유자/그룹/기타)만으로는 부족해 **ACL(`setfacl`/`getfacl`)**이나 **SetGID(`2770`)**가 필요한 상황은 언제일까? 여러 그룹이나 특정 사용자에게 세밀하게 서로 다른 권한을 부여해야 할 때, 또는 공유 디렉토리에 새로 생성되는 파일까지 동일한 그룹 권한/기본 ACL(`default:`)을 자동 상속시키고 싶을 때 ACL과 SetGID가 핵심 역할을 한다. 또한 상위 디렉토리(`$AGENT_HOME`)에 실행(`x`) 권한이 없으면 하위 디렉토리에 진입할 수 없다는 점도 함께 이해해 두자.

---

### Phase 3. 애플리케이션 실행 환경 구성 (제공 Python 앱)

#### 3-1. 키 파일 생성
- [ ] 경로: `$AGENT_HOME/api_keys/t_secret.key`
- [ ] 내용: `agent_api_key_test` (정확히 1줄, 불필요한 공백 주의)
- [ ] 권한: `agent-core` 소속만 읽고/쓸 수 있도록 제한 (`640` 또는 `660`, 그룹 `agent-core`)

> `cf)` API 키를 소스코드 안에 직접 넣지 않고 별도 파일(`api_keys/t_secret.key`)로 분리해 권한을 잠그는 이유는 무엇일까? 코드가 Git 저장소에 올라가거나 공유되더라도 민감한 자격 증명(Secret)이 유출되지 않게 하고, 운영 환경마다 키만 안전하게 교체(Rotation)할 수 있도록 하기 위함이다.

#### 3-2. 환경 변수 구성 (`/etc/environment`, `agent-admin`의 `.bashrc` 또는 실행 프로필)
- [ ] `AGENT_HOME` (예: `/home/agent-admin/agent-app`)
- [ ] `AGENT_PORT=15034`
- [ ] `AGENT_UPLOAD_DIR=$AGENT_HOME/upload_files`
- [ ] `AGENT_KEY_PATH=$AGENT_HOME/api_keys/t_secret.key`
- [ ] `AGENT_LOG_DIR=/var/log/agent-app` (미지정 시 기본값이나 명시적 지정 권장)

> `cf)` 왜 경로와 포트 번호를 앱 내부에 하드코딩하지 않고 환경 변수(`AGENT_HOME`, `AGENT_PORT` 등)로 주입할까? 개발/스테이징/운영 서버마다 디렉토리 경로와 포트가 다를 수 있기 때문이다. 환경 변수로 설정을 외부화(12-Factor App 원칙)하면 동일한 바이너리를 재빌드 없이 어떤 환경에서도 일관되게 실행·검증할 수 있다.

#### 3-3. 앱 실행 및 부트 검증
- [ ] **일반 계정(`agent-admin`)**으로 앱 실행 (루트 실행 금지, 종료는 `Ctrl+C`)
- [ ] **📸 [필수 캡처 5]** Boot Sequence 5단계 모두 `[OK]` 및 `"Agent READY"` 출력 확인
  1. `[1/5] Checking User Account [OK]`
  2. `[2/5] Verifying Environment Variables [OK]`
  3. `[3/5] Checking Required Files [OK]`
  4. `[4/5] Checking Port Availability [OK]`
  5. `[5/5] Verifying Log Permission [OK]`
- [ ] **📷 [권장 캡처 B]** 앱이 `0.0.0.0:15034`로 LISTEN 상태인지 확인 (`ss -tulnp | grep 15034`)

> `cf)` 앱이 시작할 때 바로 요청을 받지 않고 5단계 Boot Sequence(계정→환경변수→필수파일→포트→로그권한)를 먼저 검증하는 이유는 무엇일까? Fail-Fast(빠른 실패) 원칙 때문이다. 설정 누락이나 로그 쓰기 권한 부족 상태로 서비스가 겉보기만 정상 기동되면, 실제 장애가 났을 때 로그가 한 줄도 남지 않는 최악의 상황이 발생한다. 또한 왜 `root` 실행을 앱 스스로 차단하는지도(앱 취약점 악용 시 시스템 전체 장악 방지) 같이 떠올려 보자.

---

### Phase 4. 시스템 관제 자동화 스크립트 (`monitor.sh`) 구현

#### 4-1. 파일 위치 및 권한 정책
- [ ] 경로: `$AGENT_HOME/bin/monitor.sh` (**Bash로만 작성**)
- [ ] 소유자: `agent-dev` / 그룹: `agent-core` / 권한: `750` (`rwxr-x---`)
- [ ] `agent-admin`이 `agent-core` 그룹 소속으로 실행 가능한지 확인 (`agent-test`는 실행/열람 불가)

> `cf)` 왜 스크립트 소유자는 개발자(`agent-dev`), 실행자는 운영자(`agent-admin`), 권한은 `750`(`rwxr-x---`)으로 나눌까? 개발자는 스크립트를 수정할 수 있지만(`rwx`), 운영/cron 계정은 코드를 임의로 변조하지 않고 실행만 할 수 있게(`r-x`) 하며, 외부/테스트 계정(`---`)에는 관제 로직과 경로 정보조차 노출하지 않기 위한 직무 분리(Separation of Duties)다.

#### 4-2. Health Check (실패 시 즉시 `exit 1`)
- [ ] **프로세스 확인**: `agent_app.py` (또는 실행 중인 제공 앱 바이너리명) 실행 상태 확인 → 비정상 시 `exit 1`
- [ ] **포트 확인**: `TCP 15034` LISTEN 상태 확인 → 비정상 시 `exit 1`
- [ ] **📷 [권장 캡처 C]** `monitor.sh` 권한(`ls -l`) 및 앱 중지 상태에서 실행 시 `exit 1`(`echo $?`) 반환 확인

> `cf)` 왜 프로세스만 보지 않고 포트 LISTEN 상태까지 함께 확인하며, 실패 시 왜 `exit 0`이 아니라 `exit 1`로 종료할까? 프로세스는 살아있지만 데드락이나 초기화 실패로 포트를 열지 못한 "좀비/반불능 상태"가 존재하기 때문이다. 또한 쉘에서 종료 코드(Exit Code) `0`은 정상, `1` 이상은 비정상을 의미하므로, 향후 `cron`, `systemd`, 외부 알람 도구와 연동할 때 표준 규약으로 실패를 전파하기 위해 `exit 1`을 반환한다.

#### 4-3. 상태 점검 (종료하지 않고 경고만 출력)
- [ ] 방화벽(UFW 또는 firewalld) 활성화 상태 점검 → 비활성 상태면 `[WARNING]` 출력 (스크립트는 계속 진행)

> `cf)` 프로세스/포트 장애는 즉시 `exit 1`로 중단하면서, 방화벽 비활성이나 리소스 임계값 초과는 왜 종료하지 않고 `[WARNING]`만 출력할까? 서비스 자체의 생존 여부(Critical/Fatal)와 잠재적 위험 상태(Warning)의 심각도가 다르기 때문이다. 방화벽 경고 때문에 리소스 수집과 로그 기록까지 멈춰버리면 장애 추적 데이터가 끊기므로, 치명적 장애와 경고성 이벤트를 구분해 처리해야 한다.

#### 4-4. 자원 수집 및 임계값 경고 (경고만 출력)
- [ ] CPU 사용률(%) 수집 → `CPU > 20%` 시 `[WARNING]`
- [ ] 메모리 사용률(%) 수집 → `MEM > 10%` 시 `[WARNING]`
- [ ] 디스크 사용률(Root partition `/`, Used %) 수집 → `DISK_USED > 80%` 시 `[WARNING]`

> `cf)` 서버 관제에서 가장 기본이 되는 3대 지표가 CPU, 메모리, 디스크인 이유는 무엇일까? CPU는 연산 병목, 메모리는 OOM(Out of Memory) 강제 종료 위험, 디스크(특히 루트 파티션 `/`)는 100% 도달 시 로그 기록·임시파일 생성·DB 쓰기가 모두 멈추는 치명적 장애로 직결되기 때문이다. Bash는 기본적으로 정수 연산만 지원하므로, 소수점이 포함된 CPU/MEM 값을 비교할 때 `awk`나 `bc`를 어떻게 활용하는지도 함께 정리해 두자.

#### 4-5. 로그 기록 및 용량 관리
- [ ] 로그 파일 경로: `/var/log/agent-app/monitor.log`
- [ ] 로그 포맷 준수: `[YYYY-MM-DD HH:MM:SS] PID:... CPU:..% MEM:..% DISK_USED:..%`
- [ ] **로그 파일 용량 관리**: `monitor.log`가 커지면 최대 **`10MB` / `10개`** 파일 유지 (`logrotate` 설정 또는 스크립트 내 로테이션 로직 구현)
- [ ] **📸 [필수 캡처 6]** `monitor.sh` 수동 실행 결과(프로세스/포트/방화벽/리소스/경고) 콘솔 출력 확인
- [ ] **📷 [권장 캡처 D]** `logrotate` 설정 파일 또는 스크립트 내 로테이션 동작 확인

> `cf)` 관제 로그를 남기는 스크립트 자체가 서버 장애의 원인이 되는 경우는 언제일까? 바로 **로그 로테이션(용량 제한)**이 없을 때다. 매분 쌓이는 로그를 방치하면 언젠가 디스크가 가득 차 서비스 전체가 멈춘다. 또한 타임스탬프와 `PID`, 지표 키(`CPU:`, `MEM:`, `DISK_USED:`)를 일정한 포맷으로 남겨두어야 나중에 `report.sh`나 로그 수집기가 기계적으로 파싱·분석할 수 있다.

---

### Phase 5. 자동 실행 (`cron`) 설정 및 검증

- [ ] `agent-admin` 계정의 `crontab`에 `monitor.sh` 매분 실행 등록 (`crontab -e -u agent-admin`)
  - 예: `* * * * * /home/agent-admin/agent-app/bin/monitor.sh`
- [ ] 등록 후 1~2분 대기하여 자동 실행 동작 확인
- [ ] **📸 [필수 캡처 7]** `/var/log/agent-app/monitor.log` 누적 기록 확인 (`tail -n 10 /var/log/agent-app/monitor.log`)
- [ ] **📸 [필수 캡처 8]** `crontab -l -u agent-admin` 등록 내역 및 1분 후 로그 라인 증가 확인

> `cf)` 터미널에서 수동으로 실행하면 잘 되던 스크립트가 `cron`에서는 실패하는 가장 흔한 이유는 무엇일까? `cron`은 로그인 쉘(`.bashrc` 등)을 로드하지 않고 매우 제한된 기본 `PATH`와 환경 변수로 실행되기 때문이다. 따라서 `crontab`과 스크립트 내부에서는 **절대 경로**를 사용하거나 필요한 환경 변수를 명시적으로 지정해야 한다. 또한 `root`의 crontab이 아니라 `agent-admin`의 crontab을 쓰는 이유(최소 권한 실행)도 함께 생각해 보자.

---

### Phase 6. 보너스 과제 (선택 — 빠짐없이 점검)

#### 6-1. 보너스 1 — `report.sh` 요약 리포트 자동 생성
- [ ] 경로/권한 정리 (예: `$AGENT_HOME/bin/report.sh`, Bash로만 작성)
- [ ] `/var/log/agent-app/monitor.log`를 분석하여 아래 항목을 콘솔 출력
  - [ ] CPU: 평균(Average), 최대(Maximum + 발생 시각), 최소(Minimum + 발생 시각)
  - [ ] Memory: 평균(Average), 최대(Maximum + 발생 시각), 최소(Minimum + 발생 시각)
  - [ ] Disk: 평균(Average), 최대(Maximum + 발생 시각), 최소(Minimum + 발생 시각)
  - [ ] 전체 샘플 수 (`Data Points: N samples`)
- [ ] *(선택 기능)* 시작 시간 / 종료 시간을 인자로 입력받아 해당 구간의 로그만 필터링 분석
  - 예: `./report.sh "2026-02-25 13:58:00" "2026-02-25 14:00:00"`
- [ ] **📷 [권장 캡처 E]** `report.sh` 전체 요약 출력 및 기간 필터링 실행 결과 확인

> `cf)` 원시 로그(Raw Log)가 수만 줄 쌓였을 때 사람이 눈으로 한 줄씩 훑는 것은 불가능하다. 원시 로그에서 평균·최대·최소와 **최대/최소 발생 시각**을 뽑아내는 요약 리포트가 있으면, "언제 스파이크가 발생했는지"를 몇 초 만에 특정하고 그 시점의 다른 시스템 로그와 대조할 수 있다. (시간 범위 필터링이 있으면 특정 장애 구간만 정밀 분석 가능!)

#### 6-2. 보너스 2 — 시간 기반 로그 보존 정책 (압축 / 아카이브 / 삭제)
- [ ] **7일 경과 로그 압축**: 대상 `/var/log/agent-app/*.log` 중 7일 이상 경과한 파일 (`find ... -mtime +7` + `gzip`)
- [ ] **아카이브 이동**: 압축된 파일을 `/var/log/monitor/agent-app/archive/`로 이동
- [ ] **30일 경과 아카이브 삭제**: 대상 `/var/log/monitor/agent-app/archive/*.gz` 중 30일 이상 경과한 파일 삭제 (`find ... -mtime +30`)
- [ ] **(권장) 예외 처리 포함**: 아래 상황에서도 크래시 없이 안전하게 종료/경고 출력
  - [ ] 원본 또는 아카이브 디렉토리가 존재하지 않을 때
  - [ ] 읽기/쓰기/삭제 권한이 부족할 때
  - [ ] 대상 파일이 0개일 때 (와일드카드 `*.log` / `*.gz` 매칭 실패 시 에러 방지)
- [ ] *(선택)* 주기 실행을 위해 `cron`에 일 단위 스케줄 등록 검토
- [ ] **📷 [권장 캡처 F]** `touch -d "8 days ago"` / `touch -d "31 days ago"` 등으로 테스트한 압축·이동·삭제 및 예외 처리 결과

> `cf)` Phase 4의 "용량 기반 로테이션(10MB/10개)"과 보너스 2의 "시간 기반 보존 정책(7일 압축 → 30일 삭제)"은 무엇이 다를까? 용량 기반은 디스크 폭주를 막는 안전장치이고, 시간 기반은 법적·운영 감사 보존 기간을 지키면서 스토리지 비용을 줄이는 수명주기 관리(Lifecycle Management)다. 또 Bash에서 대상 파일이 0개일 때 `*.log`가 문자열 그대로 넘어가 오류를 내는 실수는 실무에서 매우 자주 발생하므로 예외 처리가 필수다.

---

### Phase 7. 최종 결과물 정리 및 제출 체크리스트

- [ ] **요구사항 수행 내역서 (문서 1개)** 작성
  - [ ] 단계별 설정 내용 및 실행 명령어 기록
  - [ ] 필수 증거 자료 8종 (`필수 1` ~ `필수 8`) 모두 첨부 및 설명 보완
  - [ ] *(선택)* 권장 캡처 및 보너스 수행 결과 첨부
- [ ] **자동화 스크립트 소스코드 정리**
  - [ ] `monitor.sh` 최종 검토 (Bash 문법, 주석 보완, 불필요한 디버그 코드 제거)
  - [ ] *(보너스 수행 시)* `report.sh`, 로그 보존 정책 스크립트 정리

---

### Phase 8. 과제 목표 6가지 자가 점검 (스스로 설명 가능 여부)

- [ ] **1.** SSH 포트 변경(`20022`)과 Root 원격 접속 차단이 왜 기본 보안에 해당하는지 설명할 수 있다.
- [ ] **2.** UFW 또는 firewalld 중 하나를 선택해 "필요 포트만 허용"하는 방화벽 정책을 구성하고 검증할 수 있다.
- [ ] **3.** 역할 기반 계정/그룹과 ACL을 통해 "공유 디렉토리"와 "보안 디렉토리"를 분리하는 이유를 설명할 수 있다.
- [ ] **4.** 환경 변수(`AGENT_HOME` 등)로 실행 환경을 고정하는 이유와 검증 방법을 설명할 수 있다.
- [ ] **5.** 쉘 스크립트로 프로세스/포트/리소스 상태를 수집하고, 로그로 남겨 운영 문제를 추적하는 흐름을 설명할 수 있다.
- [ ] **6.** `crontab`으로 모니터링을 주기 실행시키고, 로그 보존 정책(압축/삭제)이 왜 필요한지 설명할 수 있다.
