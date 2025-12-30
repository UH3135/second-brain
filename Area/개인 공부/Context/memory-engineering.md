# Memory Engineering이란
AI 에이전트가 대화 전반에 걸쳐 기억하고 학습하  고 적응할 수 있도록 하는 메모리 시스템을 설계하는 방법

## 우리가 설계할 것
1. Conversational: 스레드별 채팅 기록
2. Context Compression: 문맥 압축
3. Knowledge Store: 지식 저장소
4. ToolBox: 도구 저장소
5. Workflow: 학습된 행동 패턴
6. Entity: 사용자의 관계 정보 (id, job etc..)

### ToolBox
Toolbox Memory는 각 도구(툴)의 자연어 설명·사용법·입출력 예시 등을 임베딩(벡터화)해 벡터 스토어에 저장해 두고, 사용자의 요청이 들어오면 의미 기반 검색(semantic search)으로 가장 적합한 도구들을 찾아 에이전트에게 전달하여 호출하거나 호출 후보로 제공하는 패턴

