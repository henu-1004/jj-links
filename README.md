# JJ Control Engineering

제어 엔지니어링에서 반복되는 검토·설계·문서 작업을 줄이기 위해 만든 프로젝트 모음입니다. I/O 변경 검토부터 Excel 설계 산출물, HMI 보고서, 도면과 시퀀스 추출까지 각 프로젝트가 다루는 작업을 소개합니다.

**[회사 GitHub · hyeonwooseo-jj](https://github.com/hyeonwooseo-jj)** · [개인 GitHub · henu-1004](https://github.com/henu-1004)

## 프로젝트

### [JJ Control Hub ↗](https://github.com/hyeonwooseo-jj/jj-control-hub)

**I/O 변경과 검토 이력을 한 화면에서 보는 협업 웹 프로젝트.** 공유 I/O List를 편집하고, 변경 전후 값을 비교해 검토를 요청하거나 의견을 남길 수 있습니다. 통합 시연에서는 프로젝트 문서, 일정, 시운전 체크리스트와 보고서 작성 흐름도 함께 다룹니다.

### [I/O Flow Automation ↗](https://github.com/hyeonwooseo-jj/private_io_flow_automation)

**I/O List에서 모듈 구성과 결선 목록을 만드는 Excel 자동화 프로젝트.** Excel 리본에서 신호를 검증·집계하고 Module Type, Module List, Termination List를 생성합니다. 사용자는 기존 Excel 작업 흐름을 유지하고, 반복 계산과 목록 생성은 Python 엔진이 맡습니다.

### [HMI Report Auto ↗](https://github.com/hyeonwooseo-jj/hmi-report-auto)

**HMI 화면 캡처를 Word 보고서로 정리하는 Windows 앱.** OCR로 캡처 제목을 읽어 파일명을 제안하고, 이미지를 섹션별로 배치합니다. 새 보고서를 만들거나 기존 문서의 양식과 개정 이력을 이어서 사용할 수 있습니다.

### [JJ Mimic ↗](https://github.com/hyeonwooseo-jj/JJ_Mimic)

**P&ID 도면에서 배관 연결을 추출하고 검토하는 프로토타입.** PDF의 벡터 선을 읽어 주배관과 연결된 분기 후보를 찾고, 검토 지점을 원본 위에 표시합니다. 추출한 선과 좌표는 미리보기 이미지와 JSON으로 확인할 수 있습니다.

### [SEQ/CFC Auto · SEQ Extractor ↗](https://github.com/hyeonwooseo-jj/seq-cfc-auto)

**시퀀스 플로우차트를 검토용 Excel로 변환하는 프로젝트.** CFD PDF에서 스텝, 조건, 장비 태그, 다음 스텝을 추출해 시퀀스별 시트로 정리합니다. PDF 파싱과 로컬 OCR을 사용하며 APROL 입력용 시트를 함께 만듭니다.

---

회사 프로젝트 링크는 해당 비공개 저장소에 접근 권한이 있는 계정으로 열 수 있습니다.
