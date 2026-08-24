# 리소스 정리 체크리스트

**상태: 완료 (2026-08-24).** 아래 순서대로 실제 삭제를 진행했고, 각 항목의 스크린샷을 `screenshots/`에 남겨뒀다.

## 정리 순서 (의존성 순서 — 위에서부터 진행)

- [x] **1. EC2 인스턴스 종료(Terminate)** — `codyssey_subject_instance`
  다른 리소스(SG, Subnet)가 이 인스턴스에 물려있어서, 이걸 먼저 지워야 나머지가 지워짐
  → [cleanup_01_ec2_terminate_menu.jpeg](../screenshots/cleanup_01_ec2_terminate_menu.jpeg), [cleanup_02_ec2_terminate_confirm.jpeg](../screenshots/cleanup_02_ec2_terminate_confirm.jpeg)

- [x] **2. EBS 볼륨 삭제 확인** — 위 인스턴스의 루트 볼륨(8GiB, gp3)
  "종료 시 볼륨 삭제(Delete on Termination)"가 기본값(활성)이라 인스턴스 종료와 함께 자동 삭제됨 (종료 확인 창에 안내 문구로 명시됨)

- [x] **3. Elastic IP — 해당 없음**
  별도로 EIP를 할당하지 않고 Subnet의 "퍼블릭 IPv4 자동 할당" 기능만 사용함(`13.124.27.42`). 인스턴스 종료로 자동 해제됨 — 1번이 곧 이 조치

- [x] **4. Security Group 삭제** — `codyssey_subject_scg` (sg-018276ca4aa325ded)
  EC2 종료 후 삭제 진행
  → [cleanup_03_sg_delete_menu.jpeg](../screenshots/cleanup_03_sg_delete_menu.jpeg), [cleanup_04_sg_delete_confirm.jpeg](../screenshots/cleanup_04_sg_delete_confirm.jpeg)

- [x] **5. Internet Gateway Detach 및 삭제** — `codyssey_subnect_igw` (igw-070a221afc6721a15)
  VPC에서 분리(Detach) 후 삭제
  → [cleanup_05_igw_detach.jpeg](../screenshots/cleanup_05_igw_detach.jpeg)

- [x] **6. Subnet 삭제** — `codyssey_subject_psubnet` (subnet-0c2f97741f14a5436)
  → [cleanup_06_subnet_delete_menu.jpeg](../screenshots/cleanup_06_subnet_delete_menu.jpeg), [cleanup_07_subnet_delete_confirm.jpeg](../screenshots/cleanup_07_subnet_delete_confirm.jpeg)

- [x] **7. Route Table 삭제** — `codyssey_subject_routingtable` (rtb-0d2145eda26b0ccce)
  (VPC의 기본 라우팅 테이블은 VPC 삭제 시 자동으로 함께 삭제되므로 별도 조치 불필요)
  → [cleanup_08_routetable_delete_menu.jpeg](../screenshots/cleanup_08_routetable_delete_menu.jpeg)

- [x] **8. VPC 삭제** — `codyssey_subject_vpc` (vpc-0b78b05b96efec246)
  → [cleanup_09_vpc_delete_menu.jpeg](../screenshots/cleanup_09_vpc_delete_menu.jpeg)

- [ ] **9. (선택) 키 페어 삭제** — `codyssey_subject_keypair`
  과금과 무관한 리소스라 필수는 아님. (미실행 — 필요 시 진행)

## 해당 없음 (이번 실습에서 생성하지 않음)

- [x] NAT Gateway — 생성하지 않음 (Public Subnet만 사용)
- [x] ELB/ALB — 생성하지 않음
- [x] RDS — 생성하지 않음

## 최종 확인

- [x] 모든 리소스 삭제 후 **Billing Dashboard**(루트 계정)에서 확인 — "비용 이상 징후 감지(MTD): None detected". 세부 비용 데이터는 콘솔 최초 방문 시 최대 24시간 처리 지연이 있다는 AWS 자체 안내가 있었으나, 프리티어 범위 내 사용 + 전체 리소스 삭제 완료로 과금 위험 없음
- [ ] (선택) Billing 화면 스크린샷 — 데이터 미집계 상태라 스크린샷은 생략
