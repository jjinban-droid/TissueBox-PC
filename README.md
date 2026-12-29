**한국어** · [English](docs/README.en.md) · [日本語](docs/README.ja.md) · [简体中文](docs/README.zh-CN.md)

[한국어 스크린샷](docs/screenshots-ko.md) · [33초 사용 영상](https://github.com/jjinban-droid/TissueBox-PC/releases/download/v1.100/TissueBox-PC-Demo-ko.mp4)

# 티슈박스 PC

**PC와 NAS에 모아둔 영상을 한눈에.**

표지를 훑으며 오늘 볼 영상을 고르고, 스토리보드로 원하는 장면을 찾고, 다시 보고 싶은 순간은 북마크로 남겨보세요. 티슈박스는 내 영상 컬렉션을 정리하고 즐기는 Windows 앱입니다.

**[Windows용 무료판 다운로드](https://github.com/jjinban-droid/TissueBox-PC/releases/latest)** · **[Gumroad에서 PRO 라이선스 구매](https://jinbanter.gumroad.com/l/jilyzo)** · [오류 제보 및 기능 제안](https://github.com/jjinban-droid/TissueBox-PC/issues)

**[Android APK 무료 다운로드](https://github.com/jjinban-droid/TissueBox-Mobile/releases/latest/download/Tissue-Box-Mobile.apk)** · **[Meta Quest 3 (VR) APK 무료 다운로드](https://github.com/jjinban-droid/TissueBox-Quest/releases/latest/download/TissueBox-Quest.apk)** · [설치 및 연결](https://github.com/jjinban-droid/TissueBox-Mobile)  
Synology NAS에 동기화한 PC 목록을 Android에서 확인하세요. 모바일은 PRO 구매 없이 무료이며 별도 편수 제한이 없습니다.

Windows x64 · 무료판에서 영상 최대 100편 등록

![내 영상 라이브러리를 표지로 둘러보기](assets/library.webp)

그룹과 태그로 정리하고, 썸네일에 마우스를 올려 재생 전에 내용을 확인할 수 있어요.

## 보고 싶은 장면으로 바로 이동

![보고 싶은 장면으로 바로 이동](assets/storyboard.webp)

스토리보드에서 시간대별 장면을 훑고, 자주 보는 부분은 장면 북마크에 모아두세요.

_스크린샷은 공개용 샘플 라이브러리로 촬영했습니다._

## 주요 기능

| 기능 | 할 수 있는 일 |
| --- | --- |
| 라이브러리 정리 | 영상 파일을 끌어다 놓아 등록하고, 제목·품번·그룹·배우·태그·별점을 관리합니다. |
| 표지와 움짤 미리보기 | 썸네일로 목록을 탐색하고, 미리보기가 만들어진 항목은 마우스를 올려 재생합니다. |
| 스토리보드와 장면 북마크 | 영상의 여러 시점을 이미지로 훑어보고, 다시 보고 싶은 재생 위치를 저장합니다. |
| 검색과 필터 | 제목이나 품번으로 검색하고, 그룹·배우·태그를 기준으로 목록을 좁힙니다. |
| 취향공유 | 고른 작품을 추천 팩으로 묶어 전달하고, 받은 팩을 별도 그룹으로 추가합니다. |
| 모바일 동기화 | PC 라이브러리 목록과 생성된 미리보기를 NAS에 내보내 연결된 티슈박스 모바일에서 확인합니다. |
| 라이브러리 백업 | 데이터베이스와 앱에 저장된 표지·미리보기 등 관련 자료를 `.tmb` 파일로 백업하고 복원합니다. |

## 설치하고 첫 영상 등록하기

1. [최신 릴리스](https://github.com/jjinban-droid/TissueBox-PC/releases/latest)의 **Assets**에서 이름이 `-64bit-Setup.exe`로 끝나는 Windows x64 설치 파일을 받습니다.
2. 설치 후 티슈박스를 열고 탐색기에서 영상 파일을 라이브러리 목록으로 끌어다 놓습니다. NAS의 영상은 PC에서 접근할 수 있는 경로로 등록합니다.
3. 항목을 선택하고 **F2**를 눌러 제목, 그룹, 배우, 태그 등을 편집합니다. **F1**을 누르면 상세 정보를 볼 수 있습니다. 영상과 같은 폴더에 파일명이 같은 표지가 있으면 등록할 때 자동으로 연결할 수 있습니다.

첫 설치는 빈 라이브러리에서 시작합니다. 설치 파일에는 샘플 라이브러리나 영상이 들어 있지 않습니다.

## 추천 팩·모바일 동기화·백업

![추천 팩에 담은 세 작품을 확인하는 취향공유 화면](assets/recommendations.webp)

마음에 드는 작품 몇 편을 골라 추천 팩으로 묶어보세요. 이 화면은 데모 라이브러리에서 세 편을 담은 모습입니다.

- **추천 팩**은 작품 정보와 등록된 표지·움짤·스토리보드를 공유합니다. 원본 영상, 메모, 장면 북마크는 제외됩니다. 받은 `.tmpack` 파일을 라이브러리 목록에 끌어다 놓거나 **취향공유**에서 가져온 뒤 그룹으로 추가할 수 있습니다.
- **모바일 동기화**는 NAS를 사용하는 환경에서 PC 라이브러리를 모바일용으로 내보내는 기능입니다. PC에서 동기화한 뒤 모바일 앱의 목록을 새로고침하세요.
- **라이브러리 백업**은 앱의 목록과 관련 데이터를 보관합니다. 원본 영상은 별도로 백업하세요.

## 무료판과 Pro

무료판은 라이브러리에 영상을 최대 **100편**까지 등록할 수 있습니다. Pro를 활성화하면 등록 제한이 해제됩니다. 받은 키가 있다면 앱의 **정보 → 라이선스 활성화**에서 입력하세요. **[Gumroad에서 티슈박스 PC PRO 구매](https://jinbanter.gumroad.com/l/jilyzo)** · 1회 구매로 Windows PC 최대 2대에서 이용할 수 있습니다. 구매 코드는 결제 영수증에서 확인할 수 있습니다.

## 지원 및 라이선스

- [GitHub Issues](https://github.com/jjinban-droid/TissueBox-PC/issues)에 오류나 개선 의견을 남겨 주세요. 앱 버전, Windows 버전, 문제가 발생한 순서를 적으면 재현에 도움이 됩니다. 스크린샷에는 개인 파일 경로와 라이선스 키가 보이지 않도록 해 주세요.
- 미리보기와 스토리보드 생성에는 FFmpeg를 사용합니다. 배포에 사용한 버전의 라이선스와 대응 소스는 [릴리스](https://github.com/jjinban-droid/TissueBox-PC/releases/latest)에서 무료로 받을 수 있습니다.
