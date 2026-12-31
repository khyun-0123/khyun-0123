# 🏋️ BarSense

> **바벨에 붙인 센서로 기울기와 반복 횟수를 확인하고, 세트·휴식·운동 기록을 앱에서 관리하는 부착형 센서·모바일 앱**

팀 프로젝트 · 2026.09.14 – 10.04 창업경진대회 · 2026.10.29 – 11.29 학술대회 · 소프트밸런스 (창업경진대회 3인 · 학술대회 2인) · **두 대회 팀장 · 소프트웨어**

🏆 **우수상** — 2026학년도 상명대학교 창업경진대회 · [Certificate](./competition-2026/award-kimjaehyun.png)  
🎓 **입선** — 2026 SMIRP 학술대회 (11/26 포스터 전시 · 11/29 영상 발표)

<p>
  <b>🔎 <a href="https://github.com/Soft-Balance/.github/blob/main/barsense/detail-barsense.md">팀 프로젝트 페이지 →</a></b> &nbsp;·&nbsp;
  <b>📄 <a href="./competition-2026/BarSense_창업경진대회_발표자료.pdf">창업경진대회 발표자료 →</a></b> &nbsp;·&nbsp;
  <b>📄 <a href="./smirp-2026/BarSense_SMIRP_2026_발표자료.pdf">학술대회 발표자료 →</a></b> &nbsp;·&nbsp;
  <b>🔒 코드 비공개</b>
</p>

<p align="left">
  <img src="./smirp-2026/prototypes.jpg" width="85%" alt="1차 시제품, 2차 시제품, PCB 기판과 앱 화면">
  <br>
  <sub>왼쪽부터 1차 시제품(Arduino 목업) · 2차 시제품(A-M7S) · 직접 설계한 PCB, 그리고 앱 화면</sub>
</p>

---

## 🔍 Project Overview

혼자 바벨 운동을 하면 봉이 기울었는지 알기 어렵고, 운동이 끝난 뒤 횟수와 세트를 다시 적어야 합니다. 이 두 가지 불편에서 프로젝트를 시작했습니다.

바벨에 붙인 센서에서 움직임을 받아

`바벨에 장치 부착` → `운동 종목 선택` → `기울기·반복 횟수 확인` → `세트 종료` → `횟수 확인·수정` → `휴식·기록 저장`

으로 이어지는 흐름을 구현했습니다. 전문 속도·파워 분석 장비보다, 일반 운동자가 쉽게 쓰는 확인·기록 기능에 초점을 두었습니다.

---

## 👨‍💻 My Role

> 구현은 AI 코딩 도구(Claude Code 등)와 협업했고, 무엇을 만들지 정하고 결과가 맞는지 확인하는 일은 직접 했습니다.

두 대회 모두 팀장으로 소프트웨어와 발표를 맡았습니다. 하드웨어·펌웨어는 이승찬이, 창업경진대회의 QA·검증 운영은 최준수가 맡았고, 학술대회는 이승찬과 둘이 진행했습니다.

- Android(Kotlin·Compose)·iOS(SwiftUI) 앱 개발 — 센서 데이터 수신, 운동 선택·세트·휴식·기록 흐름
- 센서와 앱 사이 통신 구조 설계 (Bluetooth Classic → BLE 전환)
- 1차 목업을 바탕으로 2차 시제품 PCB(KiCad)·3D 케이스·펌웨어를 AI와 협업해 구현 — 사양·예산·일정은 직접 정하고 결과는 실측으로 확인
- 사업계획서·창업경진대회 발표, 학술대회 포스터·발표 영상 제작
- 학술대회 예비 측정 설계·분석, 참가자로도 직접 참여

---

## 📱 Key Features

- 바벨의 좌우 기울기 실시간 표시
- 센서 기반 반복 횟수 확인, 세트 종료 후 실제 횟수 수정
- 운동 종목 선택, 세트 종료 후 휴식 시간 확인
- 운동별 기록 저장·조회·삭제
- 연결 상태와 센서 수신 상태를 나눠 표시

<p align="left">
  <img src="./app-start.jpg" width="40%" alt="BarSense 운동 시작 화면">
  <img src="./app-finish.jpg" width="40%" alt="BarSense 운동 종료 화면">
</p>

---

## 🛠 Prototypes

### 1차 · Arduino 목업

`MPU-6050` → `Arduino Uno` → `HC-06` → `Android 앱`

센서·LED·LCD를 Arduino Uno에 연결해 스트랩으로 바벨에 고정했습니다. 갤럭시 폰에서 기울기를 실시간으로 확인했습니다.

<p align="left">
  <img src="./current-prototype.jpg" width="42%" alt="Arduino Uno 기반 1차 시제품">
  <img src="./bench-focus.jpg" width="42%" alt="1차 시제품 벤치프레스 시연">
</p>

### 2차 · A-M7S

`BMI270` → `ESP32-C3` → `BLE` → `iOS·Android 앱`

1차 목업은 휴대하기에 너무 컸고, HC-06은 iPhone과 연결되지 않았습니다. 그래서 ESP32-C3·BMI270 PCB를 KiCad로 직접 설계·제작하고 3D 프린팅 케이스에 넣어 BLE로 바꿨습니다.

<p align="left">
  <img src="./compact-concept.png" width="70%" alt="BarSense 소형화 제품 구상">
  <br>
  <sub>최종 제품 구상 · 제작 전 개념 렌더 (실물 사진 아님)</sub>
</p>

---

## 🏆 창업경진대회 · 우수상

2026학년도 상명대학교 창업경진대회에서 사업 모델과 1차 시제품을 발표해 우수상을 받았습니다.

<p align="left">
  <a href="./competition-2026/BarSense_창업경진대회_발표자료.pdf"><img src="./competition-2026/deck-cover.jpg" width="56%" alt="창업경진대회 발표자료 표지"></a>
  <img src="./competition-2026/award-kimjaehyun.png" width="24%" alt="수상확인서">
  <br>
  <sub>📄 <a href="./competition-2026/BarSense_창업경진대회_발표자료.pdf">발표자료 PDF</a> (본편 27장, 15분 영상 발표에 쓴 최종본) · 수상확인서 (학번·생년월일 가림)</sub>
</p>

---

## 🎓 SMIRP 학술대회 · 입선

2026 SMIRP 학술대회에 연구 포스터 전시와 영상 발표로 참가해 입선했습니다.

**바벨 부착 센서의 벤치프레스 좌우 기울기 측정 예비 검증**

2차 시제품과 iPhone 앱으로 참가자 2명 × 그립 6가지 = 12세트를 쟀습니다. 그립에 따른 차이(0.1–0.3°)가 반복마다 생기는 차이(약 0.5°)보다 작아 구분되지 않았고, 대신 장착 보정·기울기 계산·자동 세트 중단 기준이라는 센서 오차 원인 3가지를 찾았습니다.

<p align="left">
  <a href="./smirp-2026/BarSense_SMIRP_2026_poster.pdf"><img src="./smirp-2026/poster-preview.jpg" width="38%" alt="학술대회 포스터"></a>
  <a href="./smirp-2026/BarSense_SMIRP_2026_발표자료.pdf"><img src="./smirp-2026/deck-cover.jpg" width="48%" alt="학술대회 발표자료 표지"></a>
  <br>
  <sub>📄 <a href="./smirp-2026/BarSense_SMIRP_2026_poster.pdf">포스터 PDF</a> · <a href="./smirp-2026/BarSense_SMIRP_2026_발표자료.pdf">발표자료 PDF</a> (17장, 영상 발표 최종본)</sub>
</p>

<p align="left">
  <img src="./smirp-2026/booth-poster.jpg" width="28%" alt="포스터와 시연 테이블">
  <img src="./smirp-2026/demo-explain.jpg" width="28%" alt="방문자에게 센서를 시연하는 모습">
  <img src="./smirp-2026/team-booth.jpg" width="28%" alt="소프트밸런스 팀 부스">
  <br>
  <sub>포스터와 시연 테이블 · 센서 시연 · 팀 부스</sub>
</p>

---

## 🧪 Next Steps

- 오차 원인 개선 후 그립 차이 재측정
- 운동별 반복 횟수 정확도, Android ↔ 2차 시제품 실기기 연결
- 배터리·충전, 스트랩 고정, 자동 세트 종료

---

## 🛠 Tech Stack

**App** `Kotlin` `Jetpack Compose` `Swift` `SwiftUI`  
**1차 시제품** `Arduino Uno` `MPU-6050` `HC-06` `Bluetooth Classic`  
**2차 시제품** `ESP32-C3` `BMI270` `BLE` `PlatformIO` `KiCad`

<sub>앱·펌웨어·하드웨어 원본은 팀 비공개 저장소에서 관리합니다. 더 자세한 내용은 <a href="https://github.com/Soft-Balance/.github/blob/main/barsense/detail-barsense.md">팀 프로젝트 페이지</a>에서 볼 수 있습니다.</sub>
