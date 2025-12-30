## 7. 동작 흐름

1) 사용자가 thread_id와 함께 그래프 invoke

2) Checkpointer가 마지막 checkpoint 로드

3) LLM 호출 전 trim_messages로 메시지 트리밍

4) 모델 응답 및 상태 업데이트

5) Checkpointer가 새 checkpoint 저장