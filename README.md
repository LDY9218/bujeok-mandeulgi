# 소원서

전통 부적 자료를 바탕으로 소원 문구를 만들고 PNG로 저장하는 웹 앱입니다.

## 실행

Node.js 20 이상이 필요합니다. PowerShell에서 이 폴더로 이동한 뒤:

```powershell
$env:GEMINI_API_KEY = '여기에-Gemini-API-키'
npm start
```

브라우저에서 http://localhost:3000 을 엽니다. 선택 환경 변수 `PORT`로 포트를 바꿀 수 있습니다. 키는 서버 환경 변수에서만 읽으며 브라우저로 보내지 않습니다. 키를 코드나 저장소에 넣지 마세요. 실제 외부 운영 시 인증, 요청 제한과 비밀 관리가 필요합니다.

`npm test`는 외부 호출 없이 서버 검증과 모의 Gemini 응답을 테스트합니다. 실제 Gemini 호출은 유효한 키와 해당 모델 접근 권한이 필요합니다.

## 도안 자료

- 일본 쓰노다이시: Wolfgang Michel, 2012, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tsunodaishi_Myohoji.png). 저작권자가 전 세계 퍼블릭 도메인으로 제공하며 어떤 목적으로든 조건 없이 사용할 수 있다고 명시했습니다. 원본의 검정과 붉은 도안 및 종이 이미지를 유지합니다.
- 중국 영보경 부적: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lingbao_Talisman.gif), 영보오부서(靈寶五符序), 권 3. 자료 페이지는 중국에서 저작권이 만료되었다고 표시합니다. 다른 지역에서 사용할 때는 해당 지역의 저작권 상태를 별도로 확인하세요.

원본 이미지를 임의로 다시 그리지 않고, 여백을 추가하여 사용자 문구를 원본 밖에 배치합니다. 원본은 인쇄물 크기까지 충분한 고해상도는 아닙니다. AI의 일치 판정이나 번역은 사용자가 확인하고 수정해야 합니다. 생성된 소원은 Gemini API로 전송됩니다.
