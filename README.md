# 카드 지원금 트래커 (GitHub Pages 업로드용)

압축을 푼 뒤 아래 파일들을 그대로 GitHub 저장소 루트에 업로드하세요.

- `index.html`: 메인 웹앱 화면
- `manifest.json`: 홈 화면 설치(PWA) 설정
- `sw.js`: 오프라인 실행용 서비스 워커
- `icon.svg`: 앱 아이콘

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소(Public) 생성 (`card-tracker` 등)
2. **`uploading an existing file`** 클릭 → ZIP 압축을 푼 5개 파일을 그대로 드래그 앤 드롭 → **Commit changes**
3. **Settings → Pages → Branch**에서 `main` / `/ (root)` 선택 후 **Save**
4. 1~2분 뒤 생성된 `https://본인아이디.github.io/저장소이름/` 주소를 휴대폰으로 열어 **홈 화면에 추가**

## 참고
- 입력한 카드 기록은 휴대폰 브라우저에만 저장되며 GitHub에는 올라가지 않습니다.
- 내려받은 백업(`.json`) 파일은 저장소에 업로드하지 마세요.
