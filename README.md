# AI 개발환경 도우미 — 설치 파일

분야와 AI 경험을 고르면 필요한 AI 도구를 골라 두고, 버튼 한 번으로 설치해 주는 Windows 앱입니다.
이 저장소에는 **설치 파일만** 올립니다. 이미 설치한 앱은 설정 → "앱 업데이트"에서 여기 올라온 새 버전을 받아 갑니다.

## 받는 법

1. 오른쪽 **Releases** 의 가장 위 버전에서 `ai-devkit-setup-<버전>.exe` 를 받습니다.
2. 실행하면 Windows 가 "알 수 없는 게시자" 경고를 띄웁니다(코드 서명이 없어서). **추가 정보 → 실행**을 누릅니다.
3. 그 뒤로는 앱 안에서 업데이트합니다.

## 받은 파일이 맞는지 확인

- 같은 버전에 있는 `SHA256SUMS.txt` 의 지문과 받은 파일의 지문이 같은지 봅니다.
  PowerShell: `Get-FileHash .\ai-devkit-setup-<버전>.exe -Algorithm SHA256`
- 앱 안 업데이트는 `latest.yml` 에 붙은 서명(`latest.yml.sig`)과 설치 파일의 지문을 스스로 확인하고, 맞을 때만 설치합니다.

## 올라가는 파일

| 파일 | 무엇 |
|---|---|
| `ai-devkit-setup-<버전>.exe` | 설치 파일 (Windows 10 · 11, 64비트) |
| `latest.yml` | 버전 · 크기 · 지문(SHA-512) |
| `latest.yml.sig` | `latest.yml` 의 서명 (Ed25519) |
| `SHA256SUMS.txt` | 설치 파일의 지문 (SHA-256) |