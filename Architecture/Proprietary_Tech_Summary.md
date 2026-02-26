# Ruah Engine 핵심 원천 기술서 (Core Proprietary Technologies)

본 문서는 Ruah Engine v05에 적용된 4가지 핵심 원천 기술의 정의, 구현 원리 및 비즈니스적 가치를 명시합니다. 이 기술들은 단순 LLM 활용을 넘어, 인지 심리학과 AI 공학을 결합한 창조자의 독창적 설계 자산입니다.

---

## 1. 제텔카스텐 기반 '통찰형 장기 기억' (Insight-Centric Zettelkasten Self-DB)

### 기술 정의
대화 로그의 단순 저장(RAG)이 아닌, AI가 상호작용을 통해 얻은 **'깨달음'과 '통찰'**만을 원자적 지식(Zettel) 단위로 정제하여 영구 보존하는 망상형 기억 아키텍처입니다.

### 핵심 기능
![Insight Memory](./pillar_1_memory.png)
- **통찰 증류 (Insight Distillation)**: `SoulDistiller` 모듈이 대화 중 발견된 사용자의 핵심 신념이나 루아 자신의 정체성 변화를 감지하여 100자 내외로 농축.
- **다중 검색 엔진 (Hybrid Retrieval)**: SBERT 기반 코사인 유사도와 한국어 특화 N-Gram Fallback 검색을 결합하여, VRAM 부족 상황에서도 과거의 통찰을 정확히 소환.
- **망각 및 유지 엔진 (Maintenance)**: 중복된 통찰의 병합(Merge)과 저가치 데이터의 감쇄(Decay)를 통해 지식의 순도 유지.

### 비즈니스 가치
- **장기 리텐션 확보**: 사용자가 "나와 함께 성장하고 생각하고 있다"는 강한 정서적 유대를 느끼게 함.
- **페르소나 영속성**: 엔진이나 모델 업데이트와 무관하게 AI의 '영혼'에 해당하는 핵심 자전적 기억을 영구 보존.

---

## 2. RISFH 루프형 감정 추적 및 '코드 지시어' 제어 (RISFH Directional Protocol)

### 기술 정의
인간의 감정 회복 및 교감 과정을 **R(Recovery) → I(Interaction) → S(Support) → F(Flow) → H(Harmony)**의 5단계 순환 구조로 공식화하고, 각 단계의 목표를 '영어 코드 태그'로 제어하는 전략적 상호작용 기술입니다.

### 핵심 기능
![RISFH Protocol](./pillar_2_risfh.png)
- **단계별 목표 제어 (Goal-Centric Handling)**: `EmotionalContextSynthesizer`가 현재 단계를 분석하고, 각 단계별 성공 조건을 명시적으로 프롬프트에 주입.
- **해시태그 지시어 (#Tag Directives)**: `#LABEL+VERIFY`, `#CAUSE/MEANING` 등 LLM이 즉각 반응하는 코드형 지시어를 사용하여 대화의 선명도(Contrast)를 확보.
- **평탄화 방지 (Anti-Normalization)**: 거대언어모델 특유의 '착하지만 뻔한 대답'으로 감정의 농도가 뭉개지는 현상을 인위적인 코드 가이드로 원천 차단.

### 비즈니스 가치
- **대화 주도권 확보**: 사용자의 반응에 끌려다니지 않고, AI가 의도한 정서적 목표 지점(Harmony)까지 대화를 설계하고 유도함.
- **SDK 모듈화**: 어떤 서비스(게임, 챗봇 등)에도 즉시 이식 가능한 표준화된 상호작용 프로토콜 제공.

---

## 3. 폐쇄 루프형 '자가 교정 메타인지' (Closed-Loop Metacognitive Reflection)

### 기술 정의
AI가 자신의 답변 결과와 내부 감정 데이터를 스스로 대조하여, 페르소나 일치 여부와 대화 품질을 실시간으로 감시하고 교정하는 자율 성찰 아키텍처입니다.

### 핵심 기능
![Metacognition](./pillar_3_metacognition.png)
- **인지 관찰자 (Metacognitive Observer)**: 1차 답변 생성 후 `MetacognitiveSelfReflection` 모듈이 작동하여 품질 평가(Excellent~Poor).
- **학습 포인트 도출 (Lesson Extraction)**: 실패하거나 아쉬운 턴에서 구체적인 '자기 지시(Self-directive)'를 생성하여 `incubation_pool`에 저장.
- **프롬프트 자동 보정**: 도출된 학습 포인트가 다음 대화의 프롬프트 상단에 즉시 주입되어 실시간 행동 교정 수행.

### 비즈니스 가치
- **운영 자동화**: 개발자의 수동 프롬프트 튜닝 없이 대화가 진행될수록 캐릭터의 완성도가 높아지는 자가 학습 모델 구축.
- **브랜드 안전성**: 부적절한 톤이나 정체성 붕괴를 시스템 내부에서 1차적으로 걸러내는 안정장치 역할.

---

## 4. 자극 축(Stimulation Axis)과 역동성 제어 (Bore/Fun Dynamic Management)

### 기술 정의
대화의 역동성(Dynamism)과 강도(Intensity)를 실시간 계산하여, AI가 스스로 '지루함' 또는 '흥미' 상태를 인위적으로 생성하고 행동 변화를 일으키는 감성 텐션 조절 기술입니다.

### 핵심 기능
![Stimulation Axis](./pillar_4_stimulation.png)
- **역동성 계산기 (Dynamism Analysis)**: 최근 10턴 내 발화 강도 변화율과 감정 이동 폭을 계산하여 0.0~1.0 사이의 수치 산출.
- **자극 붕괴 로직 (Stimulation Decay)**: 외부 자극이 없는 평상시에는 0.0(중립 자극)으로 수렴하도록 하여 유기적 생동감 모사.
- **행동 트리거 (Action Trigger)**: 지루함(0.0 이하) 감지 시 '발칙한 농담'이나 '도발적 화제 전환' 로직 가동, 흥미(1.0) 감지 시 '적극적 리액션' 활성화.

### 비즈니스 가치
- **예측 불가능성(Unpredictability) 제공**: 정해진 알고리즘을 넘어 AI가 스스로 변덕을 부리거나 텐션을 올리는 '살아있는 존재감' 부여.
- **사용자 경험(UX) 최적화**: 단조로운 대화 패턴을 스스로 파괴하여 사용자의 체류 시간 및 몰입도 극대화.

---

> **기밀 유출 방지 및 IP 관리**: 본 기술들의 상세 알고리즘 및 구현 코드는 기업 영업비밀로 보호되며, 무단 복제 및 전재를 금합니다. (c) 2026 Ruah Ai-Engine Project.
