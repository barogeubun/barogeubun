# 업데이트 정보 파일 (latest.json)

프로그램이 새 버전을 확인할 때 읽는 작은 공개 파일입니다. 소개 웹페이지(GitHub Pages)와 같은 곳에 있습니다.

- 위치: `https://barogeubun.github.io/update/latest.json` (저장소 `barogeubun/barogeubun.github.io`의 `main` 브랜치 `docs/update/latest.json`)
- 만드는 법: 게시 스크립트가 `publish_config.json`의 `release` 항목으로 만들고, 이 PC에만 있는 서명 키로 서명합니다. 손으로 고치지 않습니다.
- 아직 배포본이 없으면 `version`이 `null`이고, 프로그램은 아무것도 알리지 않습니다.

## 형식 (schema 1)

```json
{
  "schema": 1,
  "product": "barogeubun",
  "version": "3.1.0",
  "published": "2026-11-02",
  "notes_url": "https://github.com/barogeubun/barogeubun/releases/tag/v3.1.0",
  "downloads": [
    {
      "name": "barogeubun-3.1.0-windows-x64.zip",
      "size": 512000000,
      "sha256": "64자리 소문자 16진수",
      "urls": [
        "https://github.com/barogeubun/barogeubun/releases/download/v3.1.0/barogeubun-3.1.0-windows-x64.zip"
      ]
    }
  ],
  "manifest": {
    "product": "barogeubun",
    "version": "3.1.0",
    "published": "2026-11-02",
    "notes_url": "https://github.com/barogeubun/barogeubun/releases/tag/v3.1.0",
    "download": {
      "name": "barogeubun-3.1.0-windows-x64.zip",
      "size": 512000000,
      "sha256": "64자리 소문자 16진수",
      "url": "https://github.com/barogeubun/barogeubun/releases/download/v3.1.0/barogeubun-3.1.0-windows-x64.zip"
    },
    "scriptChanged": true
  },
  "keyId": "공개 키 SHA-256 앞 16자리",
  "signature": "Ed25519 서명(base64)"
}
```

## 서명

- 서명 대상은 `manifest`를 키 이름 순서로, 빈칸 없이 적은 UTF-8 JSON 앞에 `barogeubun-update-manifest/1` 한 줄(줄바꿈 포함)을 붙인 바이트입니다.
- 서명 방식은 Ed25519(RFC 8032)입니다. 프로그램에는 공개 키만 들어 있습니다(`kedufine_core/update_public_key.py`).
- 개인 키는 게시하는 PC의 `%USERPROFILE%\.kedufine_release\update_signing_ed25519.key`에만 둡니다. 저장소에 넣지 않습니다. 키가 없으면 게시 스크립트가 멈춥니다.
- `scriptChanged`는 이 버전에서 확장 프로그램도 바뀌었는지입니다. 바뀌었으면 업데이트 뒤 스토어가 확장 프로그램을 자동으로 업데이트한다고 안내합니다.

## 프로그램이 지킬 것

- 확인 주소는 프로그램에 고정합니다. 설정이나 이 파일이 다른 확인 주소를 지정할 수 없습니다. 확인할 때는 다른 주소로 넘겨 주는 응답(redirect)을 따르지 않습니다.
- `version`이 지금 버전보다 높을 때만 알립니다. 알림 창에서 [나중에]를 고르면 그 버전은 다시 묻지 않습니다.
- 서명이 없거나 맞지 않으면 알림 창은 다운로드 페이지만 엽니다. 스스로 설치하지 않습니다.
- 일반설정 › 도움말 및 정보 › '새 버전 자동 설치 허용'을 켜고(기본 꺼짐), 서명이 맞고, 배포판으로 실행 중일 때만 [지금 업데이트]가 보입니다.
- [지금 업데이트]는 서명된 `download.url`(정해진 GitHub 배포 주소)에서만 받습니다. GitHub가 넘겨 주는 다운로드 전용 주소(`objects.githubusercontent.com`, `release-assets.githubusercontent.com`)만 따라갑니다. 받은 파일의 크기와 SHA-256이 서명된 값과 다르면 버리고 알립니다.
- 받은 ZIP은 `kedufine_assistant` 폴더 하나와 그 안의 `바로그분.exe` 하나만 허용합니다. 새 폴더에 푼 뒤, 프로그램이 닫히면 작은 도우미가 지금 폴더를 `.old-<버전>`으로, 새 폴더를 원래 이름으로 바꾸고 새 버전을 엽니다. 실패하면 원래대로 되돌리고 이전 버전을 엽니다.
- 프로그램 데이터 폴더의 설정·CSV·로그·백업은 건드리지 않습니다. 받지 못하면(저장소가 비공개라 로그인이 필요한 경우 등) 다운로드 페이지를 엽니다. 프로그램은 GitHub 계정이나 토큰을 읽거나 저장하지 않습니다.
- 확인·내려받기는 업무 자료를 보내지 않습니다. 요청에는 지금 버전 외의 정보를 넣지 않습니다.
