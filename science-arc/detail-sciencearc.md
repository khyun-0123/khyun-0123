# 🧪 Science Arc VR

> **스토리 기반의 초등학생용 VR 과학 교육 콘텐츠**

팀 프로젝트 · 2026.06.17 – 08.27 · 2026 AI·가상융합(XR) 서비스 개발자 경진대회 출품 · 팀 「왜안되지연구소」 · **생명과학 구역 개발 · XR 상호작용 · 실기기 QA**

<p>
  <b>▶ <a href="https://youtu.be/yarv2uz097o">데모 영상 (2분) →</a></b> &nbsp;·&nbsp;
  <b>▶ <a href="https://youtu.be/BjZi0REktIc">전체 플레이 영상 (32분) →</a></b>
</p>

<p align="left">
  <a href="https://youtu.be/yarv2uz097o"><img src="./scene-logo.jpg" width="70%" alt="Science Arc 로고와 중앙 연구소의 태양계 모형"></a>
  <br>
  <sub>Science Arc 중앙 연구소 · 이 페이지의 장면은 데모 영상과 전체 플레이 영상에서 캡처했습니다</sub>
</p>

Science Arc는 초등학생을 대상으로,
가상 연구소를 탐험하며 과학 원리를 직접 체험하는 VR 교육 프로젝트입니다.

플레이어는 연구원이 되어 여러 과학 구역을 탐험하고,
오브젝트를 직접 잡고 배치하거나 장치를 조작하며
각 구역의 에너지 코어를 복구해 나갑니다.

과학 개념을 단순히 설명하는 방식에서 벗어나,
**VR의 공간감과 상호작용을 활용해 직접 관찰하고 조작하며 학습하는 경험**을 목표로 개발했습니다.

<p align="left">
  <img src="./scene-intro.jpg" width="42%" alt="안내 캐릭터가 사이언스 아크를 소개하는 장면">
  <img src="./scene-story.jpg" width="42%" alt="연구소 문 앞에서 안내 패널과 함께 탐험을 시작하는 장면">
  <br>
  <sub>안내 캐릭터의 소개 · 스토리를 따라 연구소를 탐험</sub>
</p>

---

## 🔍 Project Overview

Science Arc는 중앙 연구소를 중심으로
네 개의 과학 구역을 선택해 체험하는 허브형 구조로 구성했습니다.

- 🔥 **불꽃색 & 빛**
  - 불꽃반응 관찰
  - 렌즈와 거울을 활용한 빛의 반사·굴절 체험

<p align="left">
  <img src="./scene-flame.jpg" width="42%" alt="불꽃색 구역: 연소와 빛의 굴절을 체험하는 구역">
  <img src="./scene-light.jpg" width="42%" alt="고대 렌즈 장치로 빛의 굴절을 관찰">
</p>

- ⚡ **전기**
  - 도체와 부도체 구분
  - 전지 직렬 연결과 전자석의 힘 변화 체험

<p align="left">
  <img src="./scene-electric.jpg" width="42%" alt="전기 구역 입구: 배선과 장비가 놓인 방">
  <img src="./scene-circuit.jpg" width="42%" alt="전지를 끼워 회로를 잇는 퍼즐">
</p>

- 🪐 **태양계**
  - 행성의 특징과 순서 학습
  - 행성 모형을 올바른 궤도에 직접 배치

<p align="left">
  <img src="./scene-solar.jpg" width="42%" alt="행성 모형을 받침대에 올려 태양계 모형을 완성">
</p>

- 🫀 **생명과학**
  - 구강 → 식도 → 위 → 소장 → 대장
  - 인체 내부를 이동하며 소화 과정 체험 (제가 담당한 구역 · [아래 장면](#-life-science-area))

각 구역에서 획득한 에너지 코어는 중앙 연구소의 진행 상태에 반영되며,
네 개의 코어를 모두 모으면 최종 코어 복원 단계로 이어집니다.

---

## 🎮 Key Features

플레이어가 단순히 콘텐츠를 감상하는 것이 아니라,
직접 행동하며 과학 원리를 체험할 수 있도록 구성했습니다.

- VR 오브젝트 Grab / Release
- 버튼 및 장치 조작
- 오브젝트 배치 기반 퍼즐
- Trigger 기반 이벤트 진행
- Portal을 통한 구역 이동
- 정답·오답에 따른 시각·음향·대사 피드백
- 주요 실험 오브젝트 분실 시 자동 복귀
- 구역별 진행 상태 저장 및 복원
- 새로운 과학 구역 확장이 가능한 모듈형 구조

---

## 🫀 Life Science Area

제가 담당한 생명과학 구역은
플레이어가 인체 내부로 들어가 소화 과정을 직접 체험하는 형태로 구성했습니다.

`구강`
→ `식도`
→ `위`
→ `소장`
→ `대장`

각 기관을 단순히 설명하는 대신,
플레이어가 직접 이동하고 오브젝트를 조작하면서
소화 과정과 각 기관의 역할을 자연스럽게 경험하도록 설계했습니다.

- 기관별 체험 흐름 구성
- Grab, Trigger, 버튼, Portal 등 XR 상호작용 구현
- 플레이어 행동과 미션 진행 조건 연동
- 구역별 피드백 및 진행 로직 구성
- 기관 간 이동과 전체 플레이 흐름 조정

<p align="left">
  <img src="./life-mouth.jpg" width="42%" alt="구강: 치아가 음식물을 잘게 부수는 저작 작용 안내">
  <img src="./life-chew.jpg" width="42%" alt="구강: 망치 도구로 음식물을 직접 부수는 상호작용">
  <br>
  <sub>① 구강 — 치아의 저작 작용을 설명하고, 플레이어가 도구로 음식물을 직접 부숩니다</sub>
</p>

<p align="left">
  <img src="./life-esophagus.jpg" width="42%" alt="식도: 고리 모양 통로를 따라 다음 기관으로 이동">
  <img src="./life-stomach.jpg" width="42%" alt="위: 음식물을 소화액과 섞는 MIX 미션 진행 표시">
  <br>
  <sub>② 식도 — 통로를 따라 이동 · ③ 위 — 음식물을 섞는 미션 (MIX 1/3)</sub>
</p>

<p align="left">
  <img src="./life-small-intestine.jpg" width="42%" alt="소장: 융털 모형에서 당·단백질·지방 영양소를 흡수 경로에 배치">
  <img src="./life-large-intestine.jpg" width="42%" alt="대장: 수분을 흡수하고 에너지 코어를 찾는 안내">
  <br>
  <sub>④ 소장 — 융털에서 당·단백질·지방 영양소 흡수 · ⑤ 대장 — 수분을 흡수하고 에너지 코어 찾기</sub>
</p>

<p align="left">
  <img src="./life-ending.jpg" width="42%" alt="네 구역의 코어를 모두 모은 뒤 임무 종료 화면">
  <br>
  <sub>코어를 모두 모으면 중앙 연구소에서 임무 종료</sub>
</p>

<sub>▶ 생명과학 구역을 포함한 전체 플레이 영상 (약 32분): <a href="https://youtu.be/BjZi0REktIc?t=1630">27:10부터 생명과학 구역 보기</a></sub>

---

## 👨‍💻 My Role

> 구현은 AI 코딩 도구(Claude Code 등)와 협업했고, 무엇을 만들지 정하고 결과가 맞는지 확인하는 일은 직접 했습니다.

프로젝트에서 **생명과학 구역 개발과 XR 상호작용 구현**을 중심으로 담당했습니다.

### Development
- 생명과학 구역의 전체 플레이 흐름 구현
- VR 오브젝트 상호작용 및 미션 로직 개발
- Trigger, Grab, 버튼, Portal 등 XR 기능 구현
- 플레이 중 발생하는 진행 오류 및 상호작용 문제 수정

### 3D Asset
- 생명과학 구역에 필요한 3D 모델 수정 및 가공
- 기존 Blender 에셋을 프로젝트 환경에 맞게 조정
- Unity 적용을 고려한 오브젝트 구조 정리

### QA
- 콘텐츠 기능 및 플레이 흐름 검수
- 상호작용, 충돌, 이동, UI, 진행 조건 점검
- 개발 후반 Meta Quest 실기기 기반 테스트 및 최종 검수

또한 팀 공통 작업으로
과학 학습 주제 선정, 스토리 구성,
3D 에셋 제작 및 선정, 코드 설계와 디버깅에도 참여했습니다.

---

## 🤖 AI-assisted Development

개발 과정에서는 생성형 AI를 단순한 질의 도구가 아니라
**실제 개발 워크플로우에 연결하는 방식**으로 활용했습니다.

### Blender + Codex + MCP
- Codex와 MCP를 연동한 Blender 작업
- 기존 3D 모델 수정 및 가공
- 생명과학 구역에 필요한 모델 형태 조정
- 반복적인 모델 수정 작업 자동화 및 보조

### Unity + Codex
- Unity 코드 설계 및 기능 구현 보조
- XR 상호작용 로직 수정
- 오류 원인 분석 및 디버깅
- 반복적인 기능 수정과 코드 개선

이를 통해

`3D 모델 수정`
→ `Unity 적용`
→ `기능 구현`
→ `테스트`
→ `문제 수정`

으로 이어지는 반복 개발 과정에 AI를 활용했습니다.

---

## 🧪 QA & Validation

개발 후반에는 팀 내 Meta Quest 장비를 활용해
**실기기 기반 QA와 최종 검수**를 담당했습니다.

- Meta Quest 실기기 빌드 및 반복 테스트
- Grab, Trigger, Portal, UI 등 주요 XR 기능 검수
- 전체 플레이 동선 및 미션 진행 조건 확인
- 오브젝트 충돌 및 위치 이탈 문제 점검
- 진행 불가능 상황 및 예외 상황 확인
- PC 환경과 실제 VR 기기 간 동작 차이 검토
- 발견된 문제 수정 후 재테스트

VR 콘텐츠는 Unity Editor에서 정상적으로 동작하더라도
실제 기기에서는 조작성이나 위치, 상호작용에 차이가 발생할 수 있어,
**구현된 기능을 실제 사용자 환경에서 반복 검증하고 다시 개발 과정에 반영했습니다.**

---

## 📌 Result

- 4개 과학 구역으로 구성된 스토리 기반 VR 교육 콘텐츠 구현
- 생명과학 구역 및 소화 과정 체험 콘텐츠 개발
- XR 상호작용 및 플레이어 체험 기능 구현
- Codex + MCP 기반 Blender / Unity 개발 워크플로우 활용
- Meta Quest 실기기 기반 QA 및 최종 검수
- 진행 상태 저장 및 복원이 가능한 콘텐츠 구조 구현
- 새로운 과학 분야를 추가할 수 있는 모듈형 구조 구성
- **2026 AI·가상융합(XR) 서비스 개발자 경진대회 출품**

---

## 🛠 Tech Stack

**Development**  
`Unity` `XR Interaction Toolkit` `Blender`

**AI-assisted Workflow**  
`Codex` `MCP`

**Data / System**  
`JSON`

**Platform**  
`Meta Quest 2` `Meta Quest 3` `Meta Quest 3S`
