<p align="center">
  <img src="docs/readme/icon.webp" width="112" alt="">
</p>

<h1 align="center">KasaRig</h1>

<p align="center">내보낸 Live2D 리그를 살펴보고 고치고 움직이는 작업실.</p>

<p align="center">
  <a href="https://github.com/2rami/kasarig/releases/latest"><img src="https://img.shields.io/github/v/release/2rami/kasarig?style=flat-square&label=release&color=19B7F2&labelColor=141414" alt="릴리스"></a>
  <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows-DCF26A?style=flat-square&labelColor=141414" alt="macOS · Windows">
</p>

<p align="center">
  <a href="https://kasa.page">웹사이트</a> ·
  <a href="https://kasa.page/#launcher">다운로드</a> ·
  <a href="README.md">English</a>
</p>

카사리그(KasaRig)는 Cubism에서 내보낸 Live2D 모델(`.model3.json`)을 열어 디포머, 아트메시, 파라미터 하나하나까지 어떻게 짜였는지 보여 준다. 워프 디포머 격자를 자세마다 고치고, 같은 창에서 모션, 표정, 장면, 물리를 편집한다. 이 저장소에는 배포 파일만 올린다. 소스 코드는 공개하지 않는다.

## 설치

[카사런처](https://kasa.page/#launcher)로 설치하는 게 가장 쉽다. 설치와 업데이트를 맡는다.

직접 받으려면 [Releases](https://github.com/2rami/kasarig/releases/latest)에서 고른다.

| 플랫폼 | 파일 |
|---|---|
| macOS (Apple Silicon) | `KasaRig-<버전>-macos-arm64.dmg` |
| Windows (x64) | `KasaRig-<버전>-windows-x86_64.msi`, 관리자 승인 없이 사용자별로 설치 |

Java 런타임은 앱에 들어 있다. macOS 판은 ad-hoc 서명만 했고 공증을 받지 않았다. 처음 실행이 막히면 시스템 설정의 개인정보 보호 및 보안에서 허용한다.

## 작업 공간

### 보기

무대 위 모델이 포인터를 따라가거나, 짧게 둘러보거나, 정해 둔 각도를 유지한다. 시선, 눈깜빡임, 몸 따라오기는 따로 조절한다.

### 손보기

디포머와 아트메시를 검색할 수 있는 나무로 보여 주고, 보이기와 따로 보기, 아트메시 와이어프레임을 켠다. 파라미터 값을 바꿔 중간 자세를 본다. 워프 디포머와 키 자세를 고르면 격자 점을 끌어 고칠 수 있고, Shift를 누른 채 누르면 여러 점을 함께 옮긴다. 검사기에서 되돌리기, 다시 하기, 같은 디포머의 다른 키로 보정 복사, 격자 안쪽 다듬기, 키 비우기를 한다. 끌기를 마칠 때마다 모델 옆 `rig_edit.json`에 저장한다.

### 애니메이션

모델에 연결된 모션과 표정, 또는 디스크의 파일을 연다. 모션은 키를 끌 수 있는 도프 시트와 베지어 핸들, 스크럽과 재생, 선형, 베지어, 계단, 역계단 보간을 갖췄다. 여러 클립을 하나로 겹치고, 물리 출력을 키로 굽고, WAV를 입 모양 키로 바꾸고, 더하기, 곱하기, 덮어쓰기 섞기로 표정을 만든다.

### 장면

한 장면 문서에 모델, 이미지, 오디오를 시간 맞춘 트랙으로 쌓는다. 모델과 이미지의 위치, 크기, 회전, 불투명도에 키를 넣고, 장면 안에서 아트메시 꼭짓점을 끌어 고친다. 장면이나 CAN3 파일로 저장하거나, 오디오를 섞어 MP4나 WebM으로 내보낸다. 영상 내보내기에는 ffmpeg가 깔려 있어야 한다.

### 물리

포인터를 움직이거나 자동으로 흔들어 진자 그룹을 미리 본다. 그룹, 입력, 출력, 입자를 넣고 빼고, 표에서 값을 고친 뒤 `.physics3.json`으로 내보낸다.

## 단축키

macOS `Cmd O`, Windows `Ctrl O`로 다른 모델을 새 창에 연다. `Cmd S`나 `Ctrl S`는 지금 작업 공간을 저장한다. 편집하는 작업 공간에서는 어디서나 되돌리기가 되고, 되돌리기 단축키에 Shift를 더하면 다시 하기다. 무대의 빈 곳을 끌면 화면이 움직이고 휠로 확대한다. 나머지는 **도움말 → 키보드 단축키** 에 있다.

## Live2D Cubism Core

카사리그는 Live2D Inc.의 Live2D Cubism Core를 쓴다. 이 라이브러리는 [Live2D Proprietary Software License Agreement](https://www.live2d.com/eula/live2d-proprietary-software-license-agreement_en.html)에서 재배포를 허용한 파일로 앱에 함께 들어 있다. Cubism Core는 카사리그의 일부가 아니다.

<p align="center"><sub>
  <a href="https://kasa.page">kasa.page</a> ·
  <a href="https://kasa.page/terms/">이용약관</a> ·
  <a href="https://kasa.page/privacy/">개인정보처리방침</a> ·
  <a href="mailto:support@kasa.page">support@kasa.page</a>
</sub></p>
