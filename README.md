# 웃긴 BTI 테스트 모음

질문 8개로 알아보는 BTI 테스트 4종을 한 페이지에 모은 허브입니다.
첫 화면에서 테마를 고르고, 끝나면 내 유형과 상황별 멘트를 뽑아 볼 수 있습니다.

배포 주소: https://paengnyeon.github.io/Mbti-web-test/

## 테마 바로가기

- 핑계BTI (직장 핑계와 면접 방어력): https://paengnyeon.github.io/Mbti-web-test/#excuse
- 카톡답장BTI (읽씹, 칼답, ㅋㅋ 농도): https://paengnyeon.github.io/Mbti-web-test/#kakao
- 약속 술자리BTI (1차 칼퇴와 막차 생존): https://paengnyeon.github.io/Mbti-web-test/#drink
- 배달메뉴BTI (배달앱 40분 고민과 1분 컷): https://paengnyeon.github.io/Mbti-web-test/#delivery

## 카카오톡 공유용 링크 (테마별 OG 래퍼)

카카오톡 미리보기는 `#hash`를 구분하지 않아서, 테마별 OG 이미지와 제목을 내려주는 래퍼 페이지를 둔다.
열면 바로 `../#테마`로 이동한다.

- https://paengnyeon.github.io/Mbti-web-test/excuse/
- https://paengnyeon.github.io/Mbti-web-test/kakao/
- https://paengnyeon.github.io/Mbti-web-test/drink/
- https://paengnyeon.github.io/Mbti-web-test/delivery/

## 이미지

`images/`에 일러스트 5장(원본 PNG + 최적화 JPG)이 있다.

- `og-main.jpg` (1200x630): 허브 대표 배너이자 OG 대표 이미지
- `theme-{excuse,kakao,drink,delivery}.jpg` (640x640): 테마 카드·시작 화면·결과 화면 썸네일
- `og-{excuse,kakao,drink,delivery}.jpg` (1200x630): 테마별 공유 미리보기 이미지

## 구성

- 테스트마다 질문 8개, 결과 유형 16개
- 결과 화면에서 유형별 멘트 뽑기, 복사, 찜하기 지원
- 결과 화면 아래 "다른 테스트도 하기"로 다른 테마로 바로 전환
- 16개 유형 도감 미리보기

## 로컬에서 열기

`index.html` 파일을 브라우저로 열면 별도 서버 없이 바로 동작합니다.
로컬 서버로 열려면 이 폴더에서 아래 명령을 실행한 뒤 http://localhost:8000 로 접속하세요.

```
python3 -m http.server 8000
```
