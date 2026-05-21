# UMA UID Factor Viewer

인벤 우마무스메 친구 등록 페이지에서 추출한 UID JSON 데이터를 인게임풍 계승 정보 화면으로 정리해 보여주는 단일 HTML 사이트입니다.

## 사용 방법

1. `index.html`을 브라우저에서 엽니다.
2. 인벤 페이지에서 추출한 JSON을 왼쪽 입력칸에 붙여넣습니다.
3. 오른쪽에서 계승 인자 정보를 확인합니다.
4. `리스트 사진 다운로드` 버튼으로 정리된 인자 목록을 PNG로 저장할 수 있습니다.

## GitHub Pages 배포

1. 새 GitHub repository를 만듭니다.
2. 이 ZIP 안의 `index.html`과 `README.md`를 repository 루트에 업로드합니다.
3. GitHub repository의 `Settings` → `Pages`로 이동합니다.
4. `Build and deployment`에서 `Deploy from a branch`를 선택합니다.
5. Branch를 `main` / `/root`로 설정하고 저장합니다.
6. 잠시 후 표시되는 GitHub Pages URL로 접속합니다.

## 파일 구성

- `index.html`: 실제 사이트 파일
- `README.md`: 설명 파일

## 주의

인벤 UID 추출 JSON의 `value1`, `value2`는 인벤 응답 기반으로 정리됩니다. 현재 뷰어는 `value2`를 대표 인자, `value1 - value2`를 부모·조부모 합산 인자로 해석해 표시합니다.
