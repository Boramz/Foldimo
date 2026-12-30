<div align="center">

<img src="images/icon.png" width="96" height="96" alt="">

# Foldimo

**폴더를 지도처럼 한눈에**

[English](README.md) | **한국어**

[<img src="badges/version-ko.svg?v=0.1.4" alt="버전 0.1.4">](#버전-기록)
<img src="badges/windows.svg?v=0.1.4" alt="Windows 10, 11용">
<img src="badges/size-ko.svg?v=0.1.4" alt="파일 크기">
[<img src="badges/license-ko.svg?v=0.1.4" alt="라이선스: 개인 무료">](LICENSE.txt)

[<img src="https://img.shields.io/github/stars/Boramz/Foldimo?style=for-the-badge&label=%EB%B3%84&labelColor=555&color=ffd257" alt="GitHub 별 수">](https://github.com/Boramz/Foldimo/stargazers)
<img src="https://hits.sh/github.com/Boramz/Foldimo.svg?style=for-the-badge&label=%EB%B0%A9%EB%AC%B8&labelColor=555&color=156082" alt="이 페이지 방문 수">

[<img src="badges/store-ko.svg?v=0.1.4" alt="Microsoft Store에서 Foldimo 받기">](https://apps.microsoft.com/detail/9pnh95wcx2nk)
[<img src="badges/download-ko.svg?v=0.1.4" alt="다운로드 Foldimo.exe 0.1.4">](https://github.com/Boramz/Foldimo/raw/main/Foldimo.exe)
[<img src="badges/web-ko.svg?v=0.1.4" alt="웹페이지 열기">](https://boramz.github.io/Foldimo/)
[<img src="badges/problem-ko.svg?v=0.1.4" alt="문제나 의견 알려 주기">](https://github.com/Boramz/Foldimo/issues)
[<img src="badges/coffee-ko.svg?v=0.1.4" alt="커피 한 잔 후원하기">](https://buymeacoffee.com/Boramz)

![왼쪽에는 폴더 지도, 오른쪽에는 한 폴더의 파일이 보이는 Foldimo](images/foldimo.png)

</div>

## 시작하기

[Microsoft Store](https://apps.microsoft.com/detail/9pnh95wcx2nk)에서 받으면 Windows 경고 없이 설치되고 자동으로 업데이트됩니다. 파일 하나로 쓰려면 다음과 같이 하세요.

1. [Foldimo.exe](https://github.com/Boramz/Foldimo/raw/main/Foldimo.exe)(<!--v-->0.1.4<!--/-->)를 내려받아 두 번 클릭하세요. 설치할 필요가 없습니다.
2. 새 프로그램이라 "Windows의 PC 보호" 창이 뜰 수 있습니다. "추가 정보"를 누른 다음 "실행"을 누르세요.

64비트 Windows 10 또는 11이 필요합니다. 프로그램 화면은 아직 영어입니다.

<details><summary>내려받은 파일이 원본인지 확인하기</summary>

파일이 있는 폴더에서 PowerShell을 열고 `Get-FileHash Foldimo.exe`를 실행하세요. <!--v-->0.1.4<!--/--> 버전은 다음과 같이 나옵니다.

    aafbdc28c7027bd8b48ad615f82265e8668961318be6e401edff6a168f8142f9

</details>

## 할 수 있는 일

- **폴더 지도:** 폴더를 열면 하위 폴더가 옆으로 뻗어 나갑니다.
- **폴더 네 개까지** Alt 클릭으로 나란히 볼 수 있습니다. 배열과 크기, 자리를 바꿀 수 있고, 파일을 서로 끌어 옮기거나 지도 위로 끌어다 놓을 수 있습니다.
- **폴더 여러 개를 한 번에:** 지도에서 Ctrl이나 Shift로 선택해 원하는 곳으로 끌어다 놓으세요.
- **종류별 파일 탭**과 전체를 보는 All 탭, 북마크, 실행 취소가 있습니다.
- **이름으로 검색**하고, 찾은 파일을 원하는 곳으로 바로 끌어다 놓으세요.
- **라이트·다크 모드,** 지도와 파일 목록의 색을 따로 고를 수 있습니다.
- **정글이나 성:** 가장자리를 두르는 픽셀 아트 배경과 아래쪽을 걸어 다니는 작은 용이 있습니다. 각각 켜고 끌 수 있습니다.
- **덮어쓰지 않습니다:** 같은 이름이 있으면 새 파일은 "이름 (2)"가 됩니다.
- **개인정보:** 계정이 없고, 인터넷으로 아무것도 보내지 않습니다.

Foldimo가 마음에 드셨나요? 이 페이지 위쪽의 Star를 눌러 주시면 다른 사람이 찾는 데 도움이 됩니다. 고마움을 전하고 싶다면 [커피 한 잔을 후원](https://buymeacoffee.com/Boramz)해 주세요. 후원 여부와 상관없이 Foldimo의 기능은 모두에게 똑같습니다.

| ![분홍색 지도와 하늘색 파일 목록의 라이트 모드](images/light-colors.png) | ![라벤더색 지도와 민트색 파일 목록의 다크 모드](images/dark-colors.png) |
|---|---|
| ![가장자리를 두른 정글과 큰부리새, 보라색 아기 용](images/jungle.png) | ![밝은 하늘 아래의 성과 기사, 보물 상자](images/castle.png) |

## 버전 기록

**0.1.4**
- 북마크를 누르면 드라이브부터 그 폴더까지 지도가 펼쳐집니다. 전에는 그 폴더에서 지도가 시작됐습니다.
- 같은 드라이브의 북마크는 한 지도에 함께 펼쳐지고, 먼저 연 것도 그대로 남습니다. 다른 드라이브는 별도 탭에 열립니다.
- 열어 둔 탭이 모두 다음에 켤 때 다시 열립니다. 전에는 마지막 두 개만 열렸습니다.
- 탭과 북마크를 끌어서 원하는 순서로 놓을 수 있습니다.
- 폴더를 두 개 이상 나란히 열면 Sort by 옆에 배열 버튼이 나옵니다. 위아래, 좌우, 2×2, 또는 큰 칸 하나와 작은 칸 둘 중에서 고르세요. 마지막 버튼을 다시 누르면 큰 칸의 자리가 바뀝니다.
- 폴더 사이의 틈을 끌면 크기가 바뀌고, 폴더 번호를 다른 폴더로 끌면 서로 자리를 바꿉니다. 배열은 다음에도 그대로입니다.
- 모든 탭에서 파일마다 종류 아이콘이 보입니다.
- 목록이 좁아지면 시간, 크기, 날짜 순으로 숨겨서 파일 이름이 더 잘 보입니다.

**0.1.3**
- 검색 결과를 바로 쓸 수 있습니다. 결과를 지도, 파일 목록, 북마크로 끌어다 놓으면 옮기거나 복사할지 묻고, 다른 프로그램으로 끌면 복사됩니다. 끄는 동안 검색창은 잠시 사라집니다.
- 검색 결과를 오른쪽 클릭하거나 Ctrl+C, Ctrl+X, F2, Delete 키를 쓸 수 있습니다.
- 무엇이든 끄는 동안 닫힌 폴더 위에 잠시 머물면 폴더가 열리고, 탭 위에 머물면 그 탭으로 가며, 지도 가장자리에서는 지도가 따라 움직입니다.
- 폴더를 열었을 때 옆 폴더들의 이름을 어떻게 보일지 고를 수 있습니다. 위쪽 Folder name 버튼에서 Hidden(숨김), Full(전체), Cut(줄임)을 선택하세요. Cut은 긴 이름의 앞부분과 마지막 단어를 남깁니다.
- 위쪽 막대를 알아보기 쉽게 정리했습니다. 누를 수 있는 것은 회색이고, 설정값은 두 버튼 사이에 글자로 보입니다.
- 지도에서 Ctrl 또는 Shift를 누른 채 클릭해 폴더 여러 개를 선택하고, 그중 하나를 끌면 모두 함께 옮겨집니다.
- 폴더를 나란히 열 때는 Alt를 누른 채 클릭하거나 오른쪽 클릭 메뉴를 쓰세요. 전에는 Ctrl이었습니다.
- 전체를 보는 All 탭을 추가했습니다. 폴더와 모든 파일이 한 목록에 나와서, 종류가 다른 파일도 함께 보고 선택할 수 있습니다.
- 배경을 켰을 때 폴더와 이름 주위에 생기던 상자를 없앴습니다. 대신 그 주위의 그림이 부드럽게 옅어집니다.
- 방금 떠난 폴더로 파일 목록이 되돌아가는 문제를 고쳤습니다.

**0.1.2**
- 픽셀 아트 배경 두 가지(정글, 성)를 추가했습니다. 라이트·다크 모드 모두 되고, 창 크기와 상관없이 가장자리에만 보입니다.
- 걷고, 쉬고, 불을 뿜는 보라색 아기 용을 추가했습니다.
- 설정이 테마와 색, 배경, 캐릭터의 세 탭으로 나뉘었습니다.
- 더 안전해졌습니다. 다운로드 폴더처럼 Foldimo 옆에 있는 알 수 없는 프로그램 파일을 더 이상 불러오지 않습니다. 꼭 업데이트해 주세요.
- 프로그램을 사진처럼 보이게 하는 숨은 문자가 파일 이름에 있으면 그대로 드러내 보여 줍니다.

**0.1.1**
- 다크 모드를 추가했고, 톱니바퀴에서 지도와 파일 목록의 색을 고를 수 있습니다. 아이콘 색 바꾸기는 이것으로 대체했습니다.
- 창 크기를 바꾸는 중에 오류가 나도 Foldimo가 꺼지지 않습니다.
- 제목 표시줄을 없애고 창 버튼을 탭 줄로 옮겼습니다.
- 버전이 오른쪽 위에 항상 보입니다.
- 오류로 종료되면 그 이유를 기록합니다.

**0.1.0**
- 처음 공개한 버전입니다.

## 라이선스

Foldimo는 오픈 소스가 아닙니다. 개인은 자신의 업무용을 포함해 무료로 쓸 수 있습니다. 회사나 단체가 직원에게 배포하려면 먼저 허가가 필요하니 [Issues](https://github.com/Boramz/Foldimo/issues)에 문의해 주세요. 복제, 수정, 재판매는 허용되지 않습니다. 자세한 내용은 [LICENSE.txt](LICENSE.txt)(영어)를, 다른 곳에서 만든 구성 요소는 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)를 보세요.
