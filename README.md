# SFDC Ops Toolkit — Releases

VS Code Extension 배포 채널입니다. 소스코드는 비공개 저장소에서 관리되며, 이 저장소에는 빌드된 `.vsix` 파일만 Release로 게시됩니다.

## 설치

1. [**Latest release**](https://github.com/Windmillsoft-Leo/sfdc-toolkit-releases/releases/latest)로 이동
2. `sfdc-ops-toolkit-X.Y.Z.vsix` 다운로드
3. VS Code → Extensions 패널 → 우상단 `...` 메뉴 → **Install from VSIX...** → 다운로드한 파일 선택

또는 명령줄:

```bash
code --install-extension sfdc-ops-toolkit-X.Y.Z.vsix
```

## 자동 업데이트

설치 후에는 새 버전이 게시되면 VS Code가 자동으로 알림을 띄웁니다 (6시간마다 체크).
즉시 확인하려면 `Ctrl+Shift+P` → **`SFDC Ops: Check for Updates`** 명령을 실행하세요.

이 저장소는 공개되어 있으므로 별도의 GitHub 토큰 설정은 필요하지 않습니다.

## 기능 요약

- Salesforce Org의 변경된 메타데이터(Custom Field / Profile / PermissionSet / Apex / LWC / Aura / Flow / Custom Label 등 14종)를 지정 기준일 기준으로 조회
- 운영이관 양식을 그대로 재현한 14시트 Excel 출력 (Summary 시트에 자동 집계 수식 포함)
- 사이드바에서 한 번에 진입 / 시트 선택 체크박스 / 진행률 표시

## 요구 사항

- VS Code 1.85+
- Salesforce CLI (`sf`) 설치 및 대상 Org 인증
