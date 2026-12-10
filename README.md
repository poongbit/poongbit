<img width="100%" alt="문제를 지표로 확인하고 끝까지 고치는 AI 서비스 개발자 — 김용휘 · Young Hwi Kim" src="https://capsule-render.vercel.app/api?type=soft&color=123F33&height=230&section=header&text=%EB%AC%B8%EC%A0%9C%EB%A5%BC%20%EC%A7%80%ED%91%9C%EB%A1%9C%20%ED%99%95%EC%9D%B8%ED%95%98%EA%B3%A0-nl-%EB%81%9D%EA%B9%8C%EC%A7%80%20%EA%B3%A0%EC%B9%98%EB%8A%94%20AI%20%EC%84%9C%EB%B9%84%EC%8A%A4%20%EA%B0%9C%EB%B0%9C%EC%9E%90&fontSize=36&fontColor=FFFFFF&fontAlignY=34,56&desc=%EA%B9%80%EC%9A%A9%ED%9C%98%20%C2%B7%20Young%20Hwi%20Kim&descSize=18&descAlignY=82&animation=fadeIn">

<p align="center">
  청년취업사관학교 해커톤 우수상 수상작으로, 로고 한 장으로 한글 2,350자 폰트를 만드는 서비스를 직접 개발해 배포했습니다.<br>
  한국사 학습 서비스에서는 RAG 검색 구조를 다시 설계해 Precision@5를 0.90에서 0.95로 높였습니다.
</p>

<p align="center">
  <a href="mailto:rladydgnj@gmail.com"><img alt="이메일 rladydgnj@gmail.com" src="https://img.shields.io/badge/rladydgnj%40gmail.com-123F33?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://solved.ac/profile/poongbit"><img alt="solved.ac 프로필 poongbit" src="https://img.shields.io/badge/solved.ac_poongbit-123F33?style=flat-square"></a>
  <a href="https://github.com/poongbit/BaekJoonCodingTest"><img alt="알고리즘 풀이 저장소" src="https://img.shields.io/badge/%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98_%ED%92%80%EC%9D%B4-123F33?style=flat-square&logo=github&logoColor=white"></a>
</p>

<table>
  <tr>
    <td align="center" width="25%"><h3>6.4분</h3><sub>한글 2,350자 폰트 한 벌 생성<br>로고체 · 목표 15분</sub></td>
    <td align="center" width="25%"><h3>0.90 → 0.95</h3><sub>RAG 검색 Precision@5<br>한국사기꾼</sub></td>
    <td align="center" width="25%"><h3>46.8MB → 4.1MB</h3><sub>온디바이스 모델 크기, 정확도 유지<br>Recipic</sub></td>
    <td align="center" width="25%"><h3>우수상</h3><sub>2026 청년취업사관학교 해커톤<br>로고체</sub></td>
  </tr>
</table>

## 프로젝트

<table>
  <tr>
    <td width="46%">
      <a href="https://github.com/poongbit/logoche"><img src="assets/logoche-sign.jpg" alt="로고체로 만든 폰트를 간판에 얹은 화면"></a>
    </td>
    <td>
      <img alt="대표" src="https://img.shields.io/badge/%EB%8C%80%ED%91%9C-123F33?style=flat-square"> <b><a href="https://github.com/poongbit/logoche">로고체</a></b> — 가게 전용 한글 폰트<br>
      <sub>2026.10–11 · 2인 · 기획·개발·배포 · 청년취업사관학교 해커톤 우수상</sub><br><br>
      로고 한 장을 올리면 AI가 한글 2,350자를 그려, 바로 쓸 수 있는 폰트 파일로 만들어 주는 웹 서비스.<br><br>
      • 이미지 AI(그리기) · LLM(검사) · Python 엔진(변환)으로 역할을 나눈 생성 파이프라인<br>
      • 생성 방식을 같은 기준으로 네 번 바꿔 외곽선 일치도 <b>0.74~0.83 → 0.97~0.99</b><br>
      • 2,350자 약 <b>6.4분</b> · 실제 쓰는 글자 <b>99.9%</b> 포함<br><br>
      <sub>Next.js · FastAPI · OpenCV · fontTools · AWS EC2</sub>
    </td>
  </tr>
  <tr>
    <td width="46%">
      <a href="https://github.com/ms-project2nd"><img src="assets/hansagikkun.jpg" alt="한국사기꾼의 시대별 맞춤 문제 생성 화면"></a>
    </td>
    <td>
      <img alt="대표" src="https://img.shields.io/badge/%EB%8C%80%ED%91%9C-123F33?style=flat-square"> <b><a href="https://github.com/ms-project2nd">한국사기꾼</a></b> — 한국사 AI 학습 서비스<br>
      <sub>2025.04 · 3주 · 9인 · 팀장(백엔드) · MS AI School</sub><br><br>
      필기 노트를 요약해 음성으로 들려주고, 고른 시대에 맞춰 AI가 문제를 내는 학습 웹 서비스.<br><br>
      • 검색 자료를 제목·분류·태그·본문 필드로 나누고 가중치를 조정<br>
      • Precision@5 <b>0.90 → 0.95</b> · MRR <b>0.741 → 0.787</b><br>
      • 문제 생성 API, 오답노트 DB, GitHub Actions 자동 배포<br><br>
      <sub>Azure OpenAI · Azure AI Search · FastAPI · MySQL</sub> · <a href="https://youtube.com/shorts/21AjsP_mD0w">시연 영상</a>
    </td>
  </tr>
  <tr>
    <td width="46%">
      <a href="https://github.com/poongbit/Recipic_final_presentation"><img src="assets/recipic-screens.jpg" alt="Recipic 앱 화면: 홈, 식재료 인식, 레시피 추천"></a>
    </td>
    <td>
      <img alt="대표" src="https://img.shields.io/badge/%EB%8C%80%ED%91%9C-123F33?style=flat-square"> <b><a href="https://github.com/poongbit/Recipic_final_presentation">Recipic</a></b> — 식재료 인식 레시피 앱<br>
      <sub>2023.05–2024.06 · 2인 · 팀장 · 졸업 프로젝트 A+</sub><br><br>
      냉장고 속 재료를 카메라로 찍으면 종류를 인식하고, 만들 수 있는 레시피를 추천하는 모바일 앱.<br><br>
      • 직접 찍은 사진과 공개 데이터 1,253장으로 분류 모델을 학습해 15종 정확도 <b>92%</b><br>
      • TensorFlow Lite로 변환해 인터넷 없이 스마트폰 안에서 인식<br>
      • 2026.11 독립 테스트셋으로 모델 4종 재검증: 생재료 정확도 92.6% → 93.6%, 크기 <b>46.8MB → 4.1MB</b> (앱 연동 전)<br><br>
      <sub>Flutter · EfficientNet-Lite · TensorFlow Lite · Firestore</sub> · <a href="https://youtu.be/OP4nHafBLCU">졸업 발표 영상</a>
    </td>
  </tr>
  <tr>
    <td width="46%">
      <a href="https://github.com/wasseobi/seobi-frontend"><img src="assets/seobi-screens.jpg" alt="Seobi의 채팅, 자동 업무, 리포트 화면"></a>
    </td>
    <td>
      <img alt="보조" src="https://img.shields.io/badge/%EB%B3%B4%EC%A1%B0-6B7770?style=flat-square"> <b><a href="https://github.com/wasseobi/seobi-frontend">Seobi (서비)</a></b> — 스스로 일하는 AI 비서<br>
      <sub>2025.04–06 · 7인 · 앱 담당 · MS AI School 최종</sub><br><br>
      AI 에이전트가 일정·업무를 처리하는 비서 앱. 에이전트는 백엔드 팀이 만들었고, 앱 화면을 담당했습니다.<br><br>
      • AI 답변을 조각 단위로 받아 생성되는 대로 화면에 표시<br>
      • 음성 대화, 리포트·작업 화면 연동<br><br>
      <sub>Flutter</sub>
    </td>
  </tr>
</table>

그 외: [상처 케어 관리 서비스](https://github.com/poongbit/WoundManagement) (2025.01–02, 팀장) — Azure Custom Vision 상처 분류, 데이터 증강으로 정밀도 93.5% → 99.4%

## 기술 역량

<table>
  <tr>
    <td><b>AI · 비전</b></td>
    <td>
      <img alt="Python" src="https://img.shields.io/badge/Python-123F33?style=flat-square&logo=python&logoColor=white">
      <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-123F33?style=flat-square&logo=pytorch&logoColor=white">
      <img alt="YOLOv5" src="https://img.shields.io/badge/YOLOv5-123F33?style=flat-square">
      <img alt="TensorFlow Lite" src="https://img.shields.io/badge/TensorFlow_Lite-123F33?style=flat-square&logo=tensorflow&logoColor=white">
      <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-123F33?style=flat-square&logo=opencv&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>LLM · 검색</b></td>
    <td>
      <img alt="Azure OpenAI (GPT-4o)" src="https://img.shields.io/badge/Azure_OpenAI_%28GPT--4o%29-123F33?style=flat-square">
      <img alt="Azure AI Search" src="https://img.shields.io/badge/Azure_AI_Search-123F33?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td>
      <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-123F33?style=flat-square&logo=fastapi&logoColor=white">
      <img alt="REST API" src="https://img.shields.io/badge/REST_API-123F33?style=flat-square">
      <img alt="JWT" src="https://img.shields.io/badge/JWT-123F33?style=flat-square&logo=jsonwebtokens&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Web · App</b></td>
    <td>
      <img alt="Next.js" src="https://img.shields.io/badge/Next.js-123F33?style=flat-square&logo=nextdotjs&logoColor=white">
      <img alt="React" src="https://img.shields.io/badge/React-123F33?style=flat-square&logo=react&logoColor=white">
      <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-123F33?style=flat-square&logo=typescript&logoColor=white">
      <img alt="Flutter" src="https://img.shields.io/badge/Flutter-123F33?style=flat-square&logo=flutter&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>Infra · Data</b></td>
    <td>
      <img alt="AWS EC2" src="https://img.shields.io/badge/AWS_EC2-123F33?style=flat-square">
      <img alt="Azure" src="https://img.shields.io/badge/Azure-123F33?style=flat-square">
      <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-123F33?style=flat-square&logo=githubactions&logoColor=white">
      <img alt="MySQL" src="https://img.shields.io/badge/MySQL-123F33?style=flat-square&logo=mysql&logoColor=white">
    </td>
  </tr>
  <tr>
    <td><b>평가 지표</b></td>
    <td>MRR · Precision@5 · ROUGE-L · 정확도</td>
  </tr>
</table>

## 교육

- **SeSAC 강동** · Claude Code 마스터 포트폴리오 과정 (2026.08–2027.01, 수강 중)
- **Microsoft AI School 6기** · 머신러닝·딥러닝, 풀스택 개발 (2024.12–2025.06, 수료)
- **LG Aimers 4기** · Data Intelligence (2024.01–02, 수료)
- **홍익대학교** · 컴퓨터공학·경영학 복수전공 (2018.03–2025.02, 졸업)

## 자격 · 활동

- 2026 청년취업사관학교 해커톤 **우수상** — 로고체
- Microsoft Azure AI Fundamentals (AI-900) · 2025.05
- DeepLearning.AI Convolutional Neural Networks · 2024.08
- 인액터스 — SAP 지원 프로그램 우수상
- 경영학회 하이브레인 IT 분과장 (2021.03–2024.09)
- 로컬푸드 데이터 분석 공모전 본선 진출

## 알고리즘

[![solved.ac](https://mazassumnida.wtf/api/v2/generate_badge?boj=poongbit)](https://solved.ac/profile/poongbit)

풀이 기록: [BaekJoonCodingTest](https://github.com/poongbit/BaekJoonCodingTest) — solved.ac 통계가 자동으로 갱신됩니다.

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=rect&color=123F33&height=24&section=footer">
