# Humix — Main API Server

허밍을 녹음하면 AI가 편곡해 완성곡으로 만들어 주는 웹 서비스의 메인 API 서버입니다.
클라이언트 요청과 비즈니스 로직을 처리하고, 무거운 AI 음악 생성 작업은 서버리스 GPU 워커에 위임한 뒤 상태를 동기화합니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2026.04 ~ 2026.06 |
| 구분 | 영남대학교 컴퓨터공학과 전공 종합설계 (팀 프로젝트) |
| 수상 | 2026 YU 캡스톤 디자인 페어 특별상 |
| 시연 영상 | [YouTube에서 보기](https://youtu.be/Nx--KKoBPs0) |

<br/>

## Team (Backend)

| 이름 | 역할 |
|---|---|
| 김서현 | PM · 인프라 아키텍처 설계, 메인 서버 구축·운영, 공통 구조 설계, GPU 서버 설계(공동) |
| 박세은 | 메인 서버 API 개발, Librosa 기반 멜로디 추출 |
| 김서연 | AI 서버 · MusicGen 음악 생성, LLM 연동, GPU 서버 설계(공동) |

<br/>

## Tech Stack

| 구분 | 기술 |
|---|---|
| Backend | Java 21, Spring Boot 3.x |
| Database | MariaDB (Docker) |
| Infra | AWS EC2 (t4g.small, ARM64), EBS, S3, Nginx, Docker |
| AI Worker | RunPod Serverless (GPU), Job Queue |
| Melody Extraction | Librosa (메인 서버 내 독립 컨테이너) |

<br/>

## Architecture

<img width="797" height="403" alt="Humix 시스템 아키텍처" src="https://github.com/user-attachments/assets/c15b50a0-a6e7-46f0-9530-3af538ddcb4a" />

- **메인 서버(EC2)**: Nginx · Spring Boot · MariaDB · Librosa(멜로디 추출)를 각각 독립 컨테이너로 구동
- **AI 워커**: RunPod Serverless + Job Queue. GPU는 순수 AI 추론만 담당
- **스토리지**: 대용량 음원과 결과물은 S3에 두고, DB는 사용자 메타데이터 중심으로 경량화
- **계층 구조**: `Controller - Service - Repository` 레이어드 아키텍처, Nginx 리버스 프록시로 API 라우팅

<br/>

## Core Flow

1. **업로드**: 클라이언트에서 허밍 오디오(.wav)와 곡 분위기 메타데이터를 받아 원본을 S3에 저장
2. **작업 등록**: DB에 생성 작업을 `PROCESSING` 상태로 기록하고 AI 워커에 Job 위임
3. **진행률 전송**: AI 연산이 진행되는 동안 SSE(Server-Sent Events)로 클라이언트에 실시간 진행률 전송
4. **결과 동기화**: 워커의 Webhook 콜백을 받아 상태를 `COMPLETED`로 갱신하고 최종 음원 S3 URL 제공

<br/>

## Key Decisions & Troubleshooting

### 1. GPU 상시 구동 대신 서버리스 전환
- **문제**: GPU 서버를 상시 구동하면 월 약 45만 원이 필요했고, 트래픽이 이벤트성으로 몰리는 서비스라 대부분이 유휴 시간 비용이었습니다.
- **결정**: 필요할 때만 GPU를 쓰는 RunPod Serverless + Job Queue 구조를 채택했습니다. Cold Start로 첫 응답이 느려지는 단점은 비용 계산 결과를 팀과 공유한 뒤 감수하기로 했습니다.
- **결과**: 팀 전체 인프라 월 운영비를 **2만 원 이하**로 유지했습니다.

### 2. 워크로드 특성에 따른 자원 분리
- **문제**: GPU 서버 한 대에서 멜로디 추출(CPU 작업)과 AI 음악 생성(GPU 작업)이 함께 돌아 과부하가 발생했습니다.
- **해결**: 멜로디 추출을 메인 서버의 독립 컨테이너로 옮기고, GPU 서버에는 AI 추론만 남겼습니다.

### 3. 메인 서버 디스크 부족과 배포 실패 은폐
- **문제**: 멜로디 추출 컨테이너가 추가된 메모리 약 1.8GB 서버에서, 배포 때마다 서버에서 이미지를 빌드하며 메모리와 디스크가 부족해졌습니다. 디스크 여유가 1.2GB까지 줄어 빌드가 실패했지만, 배포 스크립트가 실패를 성공으로 표시해 발견이 늦어졌습니다.
- **해결**: 미사용 Docker 이미지를 정리해 약 1.7GB를 확보하고 스왑 2GB를 추가했습니다. 스왑이 다시 디스크를 차지하자 EBS를 8GB에서 20GB로 서버 중단 없이 확장했습니다.
- **재발 방지**: 실패를 성공으로 표시하던 배포 워크플로를 수정하고, 같은 상황에서 따라 할 수 있는 장애 대응 절차서를 남겼습니다. → [장애 대응 절차서](./infra/ec2/README.md)

### 4. AI 서버의 S3 접근 권한 충돌
- **문제**: 분리된 AI 서버가 S3에서 음성 파일을 가져올 때 권한 충돌로 전송이 간헐적으로 실패했습니다.
- **해결**: 외부 AI 서버에 저장소 권한을 직접 주는 대신, 메인 서버가 GET Presigned URL을 발급해 전달하는 구조로 바꿨습니다.
- **결과**: 저장소 보안을 유지하면서 파일 접근 실패율을 낮췄습니다.

<br/>

## Database Schema (Core Tables)

`Member → Humming → MelodyScore → MusicGeneration` 순서로 이어지며, 전체 컬럼과 정책은 [ERD 문서](./infra/db/ERD.md)에 정리되어 있습니다.

| Table | Description | Key Columns |
|---|---|---|
| **Member** | 기기 고유 UUID로 식별하는 게스트 사용자 | `uuid`(PK) |
| **Humming** | 사용자가 업로드한 허밍 오디오 메타데이터 | `humming_id`(PK), `uuid`(FK), `s3_file_url` |
| **MelodyScore** | 허밍에서 추출한 멜로디(악보). 웹 에디터에서 수정 가능 | `melody_id`(PK), `humming_id`(FK), `notes_data` |
| **MusicGeneration** | AI 음악 생성 결과와 버전 이력 | `generation_id`(PK), `melody_id`(FK), `parent_generation_id`, `root_generation_id`, `task_id`(UK), `status` |

**버전 관리 구조**
- 곡의 일부 구간을 다시 생성하면 원본 행을 수정하지 않고, `parent_generation_id`가 수정 대상을 가리키는 새 행을 추가합니다.
- 같은 곡의 버전은 `root_generation_id`로 묶고, 버전 번호는 별도 컬럼 없이 유효한 버전의 순서로 계산합니다.
- 이전 버전으로 되돌리면 이후 버전을 `deleted_at`으로 soft delete 처리합니다.
- 작업 상태: `PROCESSING` / `COMPLETED` / `FAILED` / `CANCELED`
