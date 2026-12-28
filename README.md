# AIssue

**GitHub 저장소와 이슈를 분석해 오픈소스 기여를 돕는 AI 웹서비스**입니다. 2025년 한국소프트웨어저작권협회(SPC)의 생성형 AI 기반 실용 웹서비스 개발자 양성과정에서 Mai-Nova 팀이 개발했습니다.

- **서비스:** https://aissue.c99-dev.com
- **코드:** [c99-dev/AIssue](https://github.com/c99-dev/AIssue)

이 저장소는 2025년 팀 프로젝트의 이슈와 wiki, 자료 위치를 모아 둔 안내용 저장소입니다. 지금의 구조, 실행 방법, 배포 방식은 코드 저장소에 있습니다.

## 지나온 과정

| 시기 | 내용 |
|---|---|
| 2025년 4~7월 | Mai-Nova 팀이 기획·개발·발표. Flask, Express, React 저장소 세 개로 개발 |
| 2025년 이후 | 당시 서버와 자동 배포 종료 |
| 2026년 9월 | Mai-Nova 조직의 저장소 6개를 `c99-dev` 계정으로 이전 |
| 2026년 12월 | c99-dev가 세 저장소를 커밋 기록과 함께 [하나로 합치고](https://github.com/c99-dev/AIssue) 구조, 검색 방식, 보안을 고쳐 다시 배포 |

## 저장소와 자료

| 자료 | 내용 |
|---|---|
| [AIssue](https://github.com/c99-dev/AIssue) | 화면(React), 웹 API(Express), 분석 서버(Flask), 배포 구성 |
| [2025년 개발 기록](https://github.com/c99-dev/AIssue/blob/main/docs/2025/README.md) | 합치기 전 세 저장소의 PR과 리뷰 152개 |
| [AIssue-Overview](https://github.com/c99-dev/AIssue-Overview) | 프로젝트 안내, 2025년 전체 이슈와 wiki |
| [AIssue-Meeting-Minutes](https://github.com/c99-dev/AIssue-Meeting-Minutes) | 기획·기술 선택·역할 분담 회의록 |
| [AIssue-Team-Profile](https://github.com/c99-dev/AIssue-Team-Profile) | 팀 소개, 아키텍처·ERD, 원본 발표자료 |

- [프로젝트 보드](https://github.com/users/c99-dev/projects/3)
- [Overview Wiki](https://github.com/c99-dev/AIssue-Overview/wiki)
- [팀 소개와 발표 PDF](https://github.com/c99-dev/AIssue-Team-Profile/blob/main/profile/README.md)
- [시연 영상](https://www.youtube.com/watch?v=ps95XQiVXHI)

## 2025년에 담당한 부분

| 작업 | 관련 PR |
|---|---|
| Flask RAG·임베딩과 검색 | [Flask #6](https://github.com/c99-dev/AIssue/blob/main/docs/2025/ai-server.md#pr-6), [#22](https://github.com/c99-dev/AIssue/blob/main/docs/2025/ai-server.md#pr-22) |
| 인덱싱의 백그라운드 처리와 상태 전달 | [Flask #8](https://github.com/c99-dev/AIssue/blob/main/docs/2025/ai-server.md#pr-8), [#27](https://github.com/c99-dev/AIssue/blob/main/docs/2025/ai-server.md#pr-27) |
| Express 저장소·이슈·AI 분석 연동 | [Express #27](https://github.com/c99-dev/AIssue/blob/main/docs/2025/backend.md#pr-27), [#41](https://github.com/c99-dev/AIssue/blob/main/docs/2025/backend.md#pr-41) |
| GitHub Actions 배포 구성과 React 결과 화면 | [React #11](https://github.com/c99-dev/AIssue/blob/main/docs/2025/frontend.md#pr-11), [#41](https://github.com/c99-dev/AIssue/blob/main/docs/2025/frontend.md#pr-41), [#55](https://github.com/c99-dev/AIssue/blob/main/docs/2025/frontend.md#pr-55) |

당시 인덱싱은 요청 처리와 분리한 백그라운드 스레드에서 실행했고, 서버를 재시작하면 작업 상태가 사라졌습니다. 2026년 12월에 작업 상태를 파일에 저장해 이어서 처리하도록 고쳤습니다.

## 팀원

Mai-Nova는 **최성호(c99-dev), 민유진(gnxm37), 김지은(Pracrobo), 나상현(Soberanalysts)** 네 명이 함께한 팀입니다. 민유진은 로그인·JWT 인증·결제를, 김지은은 분석 완료 알림·DB ERD 등을 담당했습니다. 역할 분담과 작업 과정은 발표자료와 회의록, 합친 저장소의 커밋과 PR 기록에 남아 있습니다.

## 라이선스

각 저장소의 LICENSE를 따릅니다. 합친 저장소에서는 `backend/`에 Apache License 2.0이 적용됩니다.
