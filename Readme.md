Readme.md 초안

<h4 style="color:#1565C0;">📘 3단 Git 작업 내역 요약 (test_branch2)</h4>

## 1. 개요
workspace(작업폴더) → local(로컬 저장소, commit) → remote(원격 저장소, push) 3단 구조로 진행한 작업 내역입니다.

## 2. 작업 순서

| 순서 | 일시 | 작업자 | 작업 내용 | 사용한 Git 명령 |
|:--:|:--:|:--:|------|------|
| 1 | 12-22 04:55 | woori | WC1 수정 (에이전트 자동 커밋) | add → commit → push |
| 2 | 12-22 04:56 | woori | WC2 파일 추가 | add → commit → push |
| 3 | 12-22 04:58 | woori | wc-b1 파일 작업 | add → commit → push |
| 4 | 12-22 05:05 | woori | wc_b2 수정 (에이전트 자동 커밋) | add → commit → push |
| 5 | 12-22 11:33 | woori | 새 파일(11111) 추가 | add → commit → push |
| 6 | 12-22 16:11 | 팀원 | WC1 수정 | pull → commit → push |
| 7 | 12-22 16:24 | DFmoneky | .gitignore에 3단 에이전트 제외 목록 추가 | commit |
| 8 | 12-22 16:25 | DFmoneky | test_branch2 병합 | pull → merge |
| 9 | 12-22 16:26~16:27 | DFmoneky / 팀원 | Readme.md 수정 | commit → push |
| 10 | 12-22 16:32 | DFmoneky | 3번 작업자 내용 반영 | commit → push |
| 11 | 12-22 16:35~16:36 | 팀원 | .gitignore 수정 (2회) | commit → push |
| 12 | 12-22 16:36 | 팀원 | Readme.md 수정 (2회) | commit → push |
| 13 | 12-22 16:37 | DFmoneky | Readme.md 수정 후 병합 | pull → merge → push |
| 14 | 12-22 16:38 | DFmoneky | Readme.md 내용 정리 및 문자 수정 | commit → push |

## 3. 주요 Git 명령 정리

| 작업 | 명령 | 설명 |
|------|------|------|
| 변경 파일 등록 | `git add <파일>` | 커밋할 파일 선택 |
| 저장(로컬) | `git commit -m "메시지"` | 로컬 저장소에 기록 |
| 업로드(원격) | `git push` | 원격 저장소에 반영 |
| 가져오기 | `git pull` | 원격 변경 사항을 로컬로 가져옴 |
| 병합 | `git merge <브랜치>` | 다른 브랜치 내용 합치기 |
| 상태 확인 | `git status` | 3단 상태 확인 |
| 이력 확인 | `git log` | 커밋 이력 조회 |

## 4. 작업 시 유의 사항
- 작업 전 항상 `pull`로 최신 내용을 받은 뒤 수정합니다.
- push가 거절되면 `pull` 후 다시 `push` 합니다.
- 충돌이 나면 양쪽 내용을 확인하고 합친 뒤 커밋합니다.
- 기록을 지우는 `force push`, `reset --hard`는 사용하지 않습니다.
참고로 GitHub 화면에서는 style 속성이 제거되어 제목 색이 파란색으로 보이지 않을 수 있습니다. 그 경우에도 4단계 제목(####) 형식은 유지됩니다.

마지막 작업 요약