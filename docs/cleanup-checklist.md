# 리소스 정리 체크리스트

**상태: 아직 미실행.** 실습을 완전히 마무리하는 시점에 아래 순서대로 실제로 삭제를 진행하면서 체크할 것. (지금 이 시점엔 EC2가 살아있어야 실습/검증이 가능하므로 미리 지우면 안 됨)

## 정리 순서 (의존성 순서 — 반드시 위에서부터)

- [ ] **1. EC2 인스턴스 종료(Terminate)** — `codyssey_subject_instance`
  다른 리소스(SG, Subnet)가 이 인스턴스에 물려있어서, 이걸 먼저 지워야 나머지가 지워짐

- [ ] **2. EBS 볼륨 삭제 확인** — 위 인스턴스의 루트 볼륨(8GiB, gp3)
  "종료 시 볼륨 삭제(Delete on Termination)"가 기본값(활성)이면 인스턴스 종료와 함께 자동 삭제됨. EC2 콘솔의 "볼륨" 메뉴에서 미사용 볼륨이 남아있지 않은지 확인

- [ ] **3. Elastic IP — 해당 없음**
  별도로 EIP를 할당하지 않고 Subnet의 "퍼블릭 IPv4 자동 할당" 기능만 사용함(`13.124.27.42`). 이 주소는 인스턴스 종료 시 자동 해제되므로 별도 Release 작업 불필요 — 1번(EC2 종료)이 곧 이 비용을 끊는 조치

- [ ] **4. Security Group 삭제** — `codyssey_subject_scg` (sg-018276ca4aa325ded)
  EC2가 종료된 후에만 삭제 가능

- [ ] **5. Internet Gateway Detach 및 삭제** — `codyssey_subnect_igw` (igw-070a221afc6721a15)
  VPC에서 먼저 분리(Detach) 후 삭제

- [ ] **6. Subnet 삭제** — `codyssey_subject_psubnet` (subnet-0c2f97741f14a5436)

- [ ] **7. Route Table 삭제** — `codyssey_subject_routingtable` (rtb-0d2145eda26b0ccce)
  (VPC의 기본 라우팅 테이블은 VPC 삭제 시 자동으로 함께 삭제되므로 별도 조치 불필요)

- [ ] **8. VPC 삭제** — `codyssey_subject_vpc` (vpc-0b78b05b96efec246)

- [ ] **9. (선택) 키 페어 삭제** — `codyssey_subject_keypair`
  과금과 무관한 리소스라 필수는 아니지만, 더 이상 쓸 인스턴스가 없다면 정리해도 무방

## 해당 없음 (이번 실습에서 생성하지 않음)

- [x] NAT Gateway — 생성하지 않음 (Public Subnet만 사용)
- [x] ELB/ALB — 생성하지 않음
- [x] RDS — 생성하지 않음

## 최종 확인

- [ ] 모든 리소스 삭제 후 **Billing Dashboard**(루트 계정으로 확인)에서 과금 항목이 남지 않았는지 확인
- [ ] (선택) Billing 화면 또는 빈 리소스 목록 스크린샷을 `screenshots/`에 추가
