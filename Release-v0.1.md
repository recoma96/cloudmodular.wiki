## v0.1.2 (2022.09.01)
## feature
* 파일을 업로드 하는 동안 각 파일들이 성공 또는 실패했는지 확인이 가능하다. ([#web-13](https://github.com/SweetCase-Cobalto/cloudmodular-web/issues/13))

## v0.1.1 (2022.08.26)
### fix
* origin에서 위반(클라이언트와 서버의 IP 위치가 다른 경우)되는 경우에 대한 공유 URL 복사 버튼이 작동하지 않는 문제 해결 ([#web-10](https://github.com/SweetCase-Cobalto/cloudmodular-web/issues/10))
* Mobile에서 특정 파일 및 디렉토리를 선택할 때 Root 경로가 보이지 않는 문제 해결 ([#web-7](https://github.com/SweetCase-Cobalto/cloudmodular-web/issues/7))
* 파일을 선택하지 않았는 데도 업로드 완료 확인 창 뜨는 문제 해결 ([#web-8](https://github.com/SweetCase-Cobalto/cloudmodular-web/issues/8))

### feature
* Mobile에서 특정 파일 및 디렉토리 선택 시 파일일 경우 파일 크기 공개 ([#web-9](https://github.com/SweetCase-Cobalto/cloudmodular-web/issues/9))
* Docker Container 생성 시, 환경 변수로 파일 업로드 크기 제한을 설정할 수 있다. 단위는 1MB ([#12](https://github.com/SweetCase-Cobalto/cloudmodular/issues/12))

## v0.1.0 (2022.08.22)
### feature
* 사용자 페이징 기능 삭제 ([#10](https://github.com/SweetCase-Cobalto/cloudmodular/issues/10))
* 해당 어플리케이션이 활용할 수 있는 공간 제한 ([#11](https://github.com/SweetCase-Cobalto/cloudmodular/issues/11))
  * 모든 사용자는 해당 스토리지가 위치해 있는 디스크 파티션의 남은 용량의 50%까지 사용할 수 있다. 그 이상일 경우 더이상 사용자를 만들 수 없다.

## v0.1.0.beta.1 (2022.08.21)
### fix
* 패스워드 암호화 저장 (bcrypt) 
### feature
* 사용자가 사용할 수 있는 용량 제한 기능 추가

## v0.1.0.alpha.1 (2022.08.03)
2022.08.03
* 최초 버전