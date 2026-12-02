# QT설비 CROSS ROLL 부자재 관리 (웹 버전)

**전체판**: 부품 도면·사진(동명기계 도면, PDF 사진 16장)까지 들어 있습니다.

## GitHub에 올리는 법
1. GitHub에서 새 저장소(Repository)를 만듭니다. 예: `crossroll`
2. **Add file → Upload files** 로 이 폴더의 `index.html` 과 `README.md` 를 올리고 **Commit changes**.
3. 저장소 **Settings → Pages → Branch: `main` / `(root)` → Save**.
4. 1~2분 뒤 표시되는 주소로 엽니다: `https://<계정>.github.io/crossroll/`

## 꼭 알아 둘 점
- **저장은 PC(브라우저)마다 따로 됩니다.** GitHub Pages는 화면 파일만 보여 주고 입력을 모아 두는 서버가 없습니다.
  A PC에서 입력한 실사·교체 기록은 B PC에서 보이지 않습니다.
- 다른 PC로 옮기거나 합칠 때: 화면 위쪽 **백업 파일 저장** → 다른 PC에서 **백업 불러오기**.
- 브라우저 기록(사이트 데이터)을 지우면 입력도 지워집니다. 일주일에 한 번은 백업 파일을 저장해 두세요.
- 여러 사람이 **같은 데이터**를 함께 보려면: 사내 현장 서버(`crossroll_server.py`, 같은 사내망) 또는 Claude 앱을 쓰세요.
- **공개 저장소의 Pages 주소는 인터넷의 누구나 열 수 있습니다.** 이 판에는 **부품 도면·사진과 ERP 자재코드**가 들어 있으니, 공개 저장소에는 올리지 말고 회사 승인을 받은 비공개 환경에서만 쓰세요.

## 새 버전으로 바꿀 때
`index.html` 만 새 파일로 다시 올리면(같은 이름으로 덮어쓰기) 됩니다. 각 PC에 저장된 입력은 그대로 남습니다.

## 올리지 말 것
`crossroll_server.py`, `서버실행.bat`, `crossroll_data.json`(입력 데이터), `ERP QT 자재코드 조회.xls` 는 GitHub에 올리지 마세요.
