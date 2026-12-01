# 🏋️ BarSense

> **바벨에 부착해 운동 중 기울기와 반복 횟수를 확인하고, 세트·휴식·운동 기록을 관리하는 센서와 앱**

BarSense는 혼자 바벨 운동을 할 때 봉의 기울기를 확인하기 어렵고,
운동 후 반복 횟수와 세트를 다시 기록해야 하는 불편에서 시작한 프로젝트입니다.

바벨에 부착한 센서에서 움직임 데이터를 수집하고,
모바일 앱에서 기울기와 반복 횟수를 확인한 뒤 운동 기록으로 저장하는 흐름을 구현했습니다.

Arduino 목업(1차 시제품)에서 시작해 ESP32-C3·BMI270 기반으로 직접 설계한 BLE 보드(2차 시제품)까지 만들었고,
이 센서로 벤치프레스 좌우 기울기를 측정한 예비 실험을 **2026 SMIRP 학술대회**에서 포스터로 전시·발표했습니다.

<p align="left">
  <img src="./compact-concept.png" width="85%">
  <br>
  <sub>BarSense 소형화 제품 구상 · 제작 전 개념 렌더</sub>
</p>

---

## 🔍 Project Overview

BarSense의 기본 사용 흐름은 다음과 같습니다.

`바벨에 장치 부착`
→ `운동 종목 선택`
→ `기울기와 반복 횟수 확인`
→ `사용자가 세트 종료`
→ `실제 횟수 확인 및 수정`
→ `휴식 및 운동 기록 저장`

전문적인 속도·파워 분석 장비보다
일반 운동자가 쉽게 사용할 수 있는 운동 확인과 기록 기능에 초점을 두었습니다.

---

## 🛠 1st Prototype · Arduino 목업

초기 기능 검증 목업은 다음 부품으로 구성했습니다.

- Arduino Uno
- MPU-6050 관성 센서
- HC-06 Bluetooth Classic 모듈
- NeoPixel LED
- LCD
- 스트랩 기반 바벨 부착 구조
- USB 전원

<p align="left">
  <img src="./current-prototype.jpg" width="75%">
  <br>
  <sub>Arduino Uno와 센서로 제작한 실제 기능 검증 목업</sub>
</p>

센서에서 측정한 바벨의 Y/Z축 기울기와 누적 반복 횟수를
Android 앱으로 전송하는 구조입니다.

`MPU-6050` → `Arduino Uno` → `HC-06` → `Android App`

이 목업에서는 갤럭시 기기와 연결해 기울기 변화를 실시간으로 확인하고,
운동 선택부터 세트 종료·휴식·기록 저장까지 이어지는 흐름을 구현했습니다.

<p align="left">
  <img src="./bench-focus.jpg" width="75%">
</p>

---

## 📱 Key Features

- 바벨의 Y/Z축 기울기 실시간 표시
- 센서 기반 누적 반복 횟수 확인
- 운동 종목 수동 선택
- 사용자가 직접 세트를 종료하는 기록 방식
- 실제 수행 횟수 확인 및 수정
- 세트 종료 후 휴식 시간 확인
- 운동별 기록 저장·조회·삭제
- Bluetooth 연결 상태와 센서 데이터 수신 상태 구분
- LED와 LCD를 활용한 장치 상태 표시

<p align="left">
  <img src="./app-start.jpg" width="42%">
  <img src="./app-finish.jpg" width="42%">
</p>

---

## 🖥 Mobile Applications

### Android

Kotlin과 Jetpack Compose를 사용해
실제 센서 연결이 가능한 Android 앱을 개발했습니다.

- HC-06 Bluetooth Classic 연결
- 센서 데이터 파싱
- 기울기와 반복 횟수 표시
- 운동 선택 및 세트 진행
- 수동 세트 종료
- 휴식 및 기록 관리

### iOS

SwiftUI를 사용해 동일한 운동 흐름과 UI 구조를 구현했습니다.

2차 시제품(A-M7S)은 BLE로 기울기·가속도 데이터를 보내며,
학술대회 예비 측정에서는 iPhone 앱으로 데이터를 받아 기록했습니다.

---

## 👨‍💻 My Role

프로젝트에서 **대표와 소프트웨어 개발**을 담당했습니다.

### Development

- Android 앱 기능 개선
- iOS 앱 화면과 운동 기록 흐름 구현
- 센서 데이터와 앱 사이의 통신 구조 설계
- 운동 선택·세트 종료·휴식·기록 저장 흐름 구성
- 실제 수행 횟수 확인 및 수정 방식 설계

### Product Planning

- 프로젝트 일정과 사업화 방향 정리
- 사업계획서와 발표자료 제작
- 제품 원가와 초기 검증 계획 수립
- 실제 목업과 향후 제품 설계 범위 구분

---

## 🔄 Challenges & Iteration

### Bluetooth Platform Difference

현재 사용한 HC-06은 Bluetooth Classic 모듈이기 때문에
Android 연결에는 사용할 수 있지만 iPhone의 BLE 통신에는 그대로 사용할 수 없습니다.

따라서 2차 시제품에서는
ESP32-C3 기반 BLE 구조로 전환했습니다.

### Manual Set Completion

현재 센서 데이터에는 자동 세트 종료를 안정적으로 판단하는 데 필요한
원시 가속도·자이로 데이터와 시간 정보가 포함되지 않습니다.

정확도가 확인되지 않은 자동화 기능을 먼저 적용하기보다,
사용자가 세트를 직접 종료하고 실제 반복 횟수를 확인하는 방식을 MVP에 적용했습니다.

### Prototype Size

현재 목업은 Arduino Uno·브레드보드·USB 전원을 사용하기 때문에
실제 휴대 제품으로 사용하기에는 크기가 큽니다.

이를 개선하기 위해 ESP32-C3와 BMI270을 사용하는 PCB를 직접 설계·제작하고,
3D 프린팅 케이스에 넣어 봉에 스트랩으로 고정하는 2차 시제품을 만들었습니다.

---

## 🚀 2nd Prototype & Productization

2차 시제품(A-M7S)과 이후 제품의 목표 구조는 다음과 같습니다.

- ESP32-C3 기반 BLE 통신
- BMI270 6축 IMU
- 직접 설계·제작한 PCB (KiCad)
- 3D 프린팅 케이스와 스트랩 고정
- 약 90×32×20mm 본체 목표
- 독립 스트랩 2개
- 바벨 회전을 줄이기 위한 접촉 리브
- 배터리와 USB-C 충전 구조

상단 대표 이미지는 실제 완성품 사진이 아닌 **제작 전 소형화 개념 렌더**입니다.
실제 2차 시제품과 PCB 기판은 아래 학술대회 사진에서 볼 수 있습니다.

---

## 🎓 2026 SMIRP 학술대회 · 포스터 전시와 발표

**바벨 부착 센서의 벤치프레스 좌우 기울기 측정 예비 검증**

- **포스터 전시 · 2026-11-26**: 포스터와 함께 1차 시제품(Arduino 목업)·2차 시제품(A-M7S)·PCB 기판, 앱 화면을 두고 방문자에게 시연·설명했습니다.
- **발표 · 2026-11-29**: 현장 발표가 영상 제출로 바뀌어, 10분 발표 영상을 녹화해 제출했습니다.
- **연구 질문**: 센서로 잰 반복별 좌우 기울기가 그립 차이를 구분할 만큼 안정적인가?
- **방법**: 참가자 2명 × 그립 6가지 = 12세트, 가속도·자이로 초당 25회 기록
- **결과**: 그립을 바꾼 차이(0.1–0.3°)가 같은 그립 안 반복 차이(약 0.5°)보다 작아 이번 측정으로는 구분되지 않았습니다. 대신 장착 보정, 기울기 계산 방식, 자동 세트 중단 기준이라는 센서 오차 원인 3가지를 찾았습니다.

<p align="left">
  <a href="./smirp-2026/BarSense_SMIRP_2026_poster.pdf"><img src="./smirp-2026/poster-preview.jpg" width="60%" alt="BarSense 학술대회 포스터"></a>
  <br>
  <sub>학술대회 포스터 · 이미지를 누르면 <a href="./smirp-2026/BarSense_SMIRP_2026_poster.pdf">PDF</a>로 볼 수 있습니다</sub>
</p>

<p align="left">
  <img src="./smirp-2026/booth-poster.jpg" width="42%" alt="BarSense 포스터와 시연 테이블">
  <img src="./smirp-2026/prototypes.jpg" width="42%" alt="1차 시제품, 2차 시제품, PCB 기판과 앱 화면">
  <br>
  <sub>포스터와 시연 테이블 · 1차 시제품, 2차 시제품(A-M7S), PCB 기판</sub>
</p>

<p align="left">
  <img src="./smirp-2026/visitors-poster.jpg" width="28%" alt="포스터를 보는 방문자들">
  <img src="./smirp-2026/demo-explain.jpg" width="28%" alt="방문자에게 센서를 시연하는 모습">
  <img src="./smirp-2026/tablet-explain.jpg" width="28%" alt="태블릿으로 앱 화면을 설명하는 모습">
  <br>
  <sub>포스터 앞 방문자 · 센서 시연 · 태블릿으로 앱 화면 설명</sub>
</p>

<p align="left">
  <img src="./smirp-2026/team-booth.jpg" width="42%" alt="소프트밸런스 팀 부스 사진">
  <br>
  <sub>소프트밸런스 팀 부스</sub>
</p>

---

## 🧪 Validation Status

### 현재까지 확인한 내용

- Arduino 센서 목업 제작
- Android 앱과 Y/Z축 기울기 실시간 연동
- 운동 선택·수동 세트 종료·휴식·기록 흐름 구현
- 벤치프레스와 스쿼트 시연 자료 확보
- iOS와 Android 앱 UI 구현
- Arduino 펌웨어와 모바일 앱 소스 정리
- ESP32-C3·BMI270 기반 2차 시제품(A-M7S) PCB·케이스 제작
- 2차 시제품과 iPhone 앱의 BLE 연결, 예비 측정 12세트 기록
- 학술대회 포스터로 예비 측정 결과와 센서 오차 원인 정리

### 추가 검증이 필요한 내용

- 운동별 반복 횟수 정확도
- 장시간 Bluetooth 연결 안정성
- 장착 보정·기울기 계산 개선 후 그립 차이 재측정
- Android와 2차 시제품의 실기기 BLE 연결
- 배터리와 충전 회로
- 금속 바벨에 부착했을 때의 BLE 수신 안정성
- 스트랩의 회전·풀림·진동 안전성
- 자동 세트 종료 기능

---

## 📌 Result

- 바벨 부착형 센서 목업 제작
- Android 실시간 기울기 연동 구현
- 운동 세트·휴식·기록 관리 앱 개발
- iOS·Android·Arduino 소스 구성
- 소형화 제품 개념 설계와 2차 시제품(A-M7S) PCB·케이스 제작
- 사업계획서와 제품화 검증 계획 수립
- **2026학년도 상명대학교 창업경진대회 우수상 수상** 🏆
- **2026 SMIRP 학술대회 포스터 전시(11/26)·발표 영상 제출(11/29)**

<p align="left">
  <img src="./award-barsense-invention.png" width="32%">
</p>

---

## 🛠 Tech Stack

**Application**  
`Kotlin` `Jetpack Compose` `Swift` `SwiftUI`

**Embedded & Hardware**  
`Arduino Uno` `Arduino C++` `MPU-6050` `HC-06` `NeoPixel` `LCD`

**Design & Product Planning**  
`Bluetooth Classic` `KiCad` `Hardware Prototyping`

**2nd Prototype (A-M7S)**  
`ESP32-C3` `BLE` `BMI270` `PlatformIO` `KiCad`
