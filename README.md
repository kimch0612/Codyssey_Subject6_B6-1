# 내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기

AWS 위에 VPC로 격리된 네트워크를 직접 구성하고, 그 안에 EC2로 웹 서버(Nginx)를 배포해 외부에서 접속 가능한 웹 서비스를 완성하는 과제.

## 이번 과제를 통해 배우는 것

- AWS의 구동 방식을 이해하기 위함
- VPC가 뭔지, AWS에서 인터넷 구성은 어떻게 하는지
- 방화벽(Security Group) 구성과 권한(IAM) 구성 방법
- 돈 안 뜯기게 조심하는 법

## 외부 접속 검증

퍼블릭 IP: `13.124.27.42`

두 가지 방식 모두로 외부 접속을 검증함.

**(A) 브라우저 접속**
`http://13.124.27.42` 접속 시 정상 페이지 표시 확인
→ 스크린샷: [screenshots/main.jpeg](screenshots/main.jpeg)

**(B) 헬스체크 호출**
`GET http://13.124.27.42/health` 호출 시 `200 OK`, 고정 응답 `OK` 확인
→ 스크린샷: [screenshots/health.jpeg](screenshots/health.jpeg)

## 산출물 체크리스트

- [x] 외부 접속 증빙 — 위 "외부 접속 검증" 섹션 + `screenshots/`
- [x] 트러블슈팅 보고서 — [docs/troubleshooting.md](docs/troubleshooting.md)
- [x] 아키텍처 다이어그램 — [docs/architecture.png](docs/architecture.png)
- [ ] 리소스 정리 체크리스트 — [docs/cleanup-checklist.md](docs/cleanup-checklist.md) (문서는 작성됨, 실습 종료 후 실제 정리 진행 예정)

## 주의해야 할 점

- 모든 리소스는 ap-northeast-2(서울) 리전에 생성
- 루트 계정 대신 별도 IAM 사용자(`charles_codyssey`, 최소 권한 정책 적용)로만 콘솔 작업 진행
