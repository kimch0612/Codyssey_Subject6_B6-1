# 트러블슈팅 보고서

B6-1 과제(AWS 웹 서비스 배포) 진행 중 실제로 겪은 오류들을 증상 → 가설 → 검증 → 조치 → 결과 → 재발방지 순으로 기록.

## 사례 1 — IAM 정책에 `ec2:ModifySubnetAttribute` 누락으로 서브넷 설정 변경 실패

| 항목 | 내용 |
|---|---|
| 증상 | Public Subnet의 "퍼블릭 IPv4 주소 자동 할당"을 활성화하고 저장했으나 "서브넷 설정을 변경하는 중 오류가 발생했습니다" 에러 발생. `User: arn:aws:iam::514554052648:user/charles_codyssey is not authorized to perform: ec2:ModifySubnetAttribute ... because no identity-based policy allows the ec2:ModifySubnetAttribute action.` |
| 원인 가설 | 실습용 IAM 사용자의 커스텀 인라인 정책(subject_permission)을 설계할 때 Create/Delete/Attach/Associate/Authorize 계열 액션만 포함시키고, 이미 존재하는 리소스의 속성만 바꾸는 `Modify` 계열 액션을 누락했을 것 |
| 검증 방법 | 에러 메시지에 명시된 정확한 액션명(`ec2:ModifySubnetAttribute`)과 "no identity-based policy allows the action" 문구로 정책에 해당 액션이 없음을 확인 |
| 조치 내용 | 루트 계정으로 재로그인 → IAM > Users > charles_codyssey > 권한 > `subject_permission` 인라인 정책 편집 → `ec2:ModifySubnetAttribute`를 네트워크 관련 Statement에 추가 후 저장 |
| 결과 | charles_codyssey로 재로그인 후 동일 설정 변경 재시도 → "퍼블릭 IPv4 주소 자동 할당 활성화" 정상 저장 확인 |
| 재발 방지 | IAM 최소 권한 정책 설계 시 Create/Delete(생성·삭제) 외에 Modify(속성 변경) 계열 액션까지 리소스 생명주기 전체 기준으로 점검. 이후 유사 오류 발생 시 에러 메시지의 정확한 액션명을 그대로 정책에 추가하는 방식으로 대응 |

## 사례 2 — `/health` 접속 시 파일이 렌더링되지 않고 자동 다운로드됨

| 항목 | 내용 |
|---|---|
| 증상 | Nginx에 확장자 없는 정적 파일(`/var/www/html/health`, 내용 "OK")을 만들고 브라우저로 `/health` 접속 시, 화면에 표시되지 않고 파일이 자동 다운로드됨 |
| 원인 가설 | 파일명에 확장자가 없어 Nginx가 MIME 타입을 추론하지 못하고 기본값인 `application/octet-stream`으로 응답했을 것 |
| 검증 방법 | `curl -i http://localhost/health`로 응답 헤더 확인 → `Content-Type: application/octet-stream` 확인, 가설과 일치 |
| 조치 내용 | `/etc/nginx/sites-available/default`의 `server` 블록에 `location = /health { default_type text/plain; return 200 "OK\n"; }` 추가 → `nginx -t`로 문법 검증 → `systemctl reload nginx`로 무중단 적용 |
| 결과 | `curl -i http://localhost/health` 재확인 시 `Content-Type: text/plain` 정상 응답, 브라우저에서도 다운로드 없이 "OK" 텍스트 정상 렌더링 확인. location 블록이 응답을 직접 생성하므로 더 이상 필요 없어진 `/var/www/html/health` 정적 파일은 `sudo rm health`로 정리 |
| 재발 방지 | 확장자 없는 경로로 고정 응답을 만들 때는 Nginx가 Content-Type을 올바르게 추론하지 못한다는 점을 감안, 처음부터 location 블록으로 Content-Type을 명시하거나 확장자를 붙이는 방식을 우선 고려 |

## 사례 3 — 브라우저에서 접속 시 연결 거부(ERR_CONNECTION_REFUSED)

| 항목 | 내용 |
|---|---|
| 증상 | 크롬에서 인스턴스 퍼블릭 IP로 접속 시도 시 연결이 거부됨 |
| 원인 가설 | Nginx 서비스가 정상적으로 실행되지 않았을 가능성 |
| 검증 방법 | 인스턴스 내부에서 `sudo systemctl status nginx` 실행 → `active (running)` 상태로 정상 실행 중임을 확인, 서비스 자체의 문제가 아니라고 판단해 가설 전환 |
| 조치 내용 | 접속 시도한 URL을 재확인한 결과 https(443)로 시도했음을 발견 → http(80)로 재시도 |
| 결과 | 정상적으로 페이지 로드됨 |
| 재발 방지 | 별도 인증서 설정 없이 Nginx만 설치한 상태에서는 443(HTTPS)이 응답하지 않으므로, 접속 테스트 시 반드시 http 스킴으로 시도 |

## 사례 4 — `sudo` 없이 `service nginx start` 실행 시 인증 프롬프트에 막힘

| 항목 | 내용 |
|---|---|
| 증상 | `service nginx start` 명령 실행 시 nginx가 바로 시작되지 않고, `==== AUTHENTICATING FOR org.freedesktop.systemd1.manage-units ====` / `Authentication is required to start 'nginx.service'` / `Password:` 라는 인증 프롬프트가 뜨며 진행이 막힘 |
| 원인 가설 | `sudo` 없이 `service` 명령을 실행해서, systemd가 PolicyKit(polkit)을 통해 별도의 관리자 인증을 요구했을 것 |
| 검증 방법 | 프롬프트 메시지("Authentication is required to start 'nginx.service'")로 원인이 관리자 권한 문제임을 확인 |
| 조치 내용 | `sudo service nginx start`로 재실행 |
| 결과 | 인증 프롬프트 없이 정상적으로 nginx 시작됨. 이후 `sudo systemctl status nginx`로 `active (running)` 상태 확인 |
| 재발 방지 | `service`/`systemctl` 등 시스템 서비스를 제어하는 명령은 항상 `sudo`와 함께 실행하는 습관 들이기 |
