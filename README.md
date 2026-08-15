# persona-reflected-scene-generation

## 폴더 구성

- `prompt_phase1.txt`: 페르소나를 분석해 책상 장면의 객체, 배치, 분위기를 JSON으로 설계하는 프롬프트
- `prompt_phase2.txt`: Phase 1 JSON을 기반으로 책상 이미지를 생성하는 프롬프트
- `prompt_detection.txt`: 생성된 책상 이미지에서 객체 바운딩 박스를 탐지하기 위한 프롬프트
- `parameters.yaml`: 이미지 생성, 임베딩, 세그멘테이션, 3D 재구성 관련 모델과 파라미터 설정
- `LICENSE`: MIT 라이선스
