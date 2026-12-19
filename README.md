# Muse Company 대시보드

`naegeon/muse-company` 보드 이슈를 상태 칼럼 칸반으로 보고, 대화창으로 팀 뮤즈와 주고받는 정적 대시보드입니다.

- 이 레포에는 빈 껍데기 코드(`index.html`)만 있습니다. 보드 데이터는 비공개입니다.
- 페이지를 열면 GitHub 토큰 입력을 요구합니다. 토큰은 브라우저 `localStorage`에만 저장되고,
  브라우저가 그 토큰으로 GitHub API를 직접 호출합니다. 토큰은 코드에 없습니다.
- 토큰 권한: `naegeon/muse-company` Issues 읽기+쓰기, `naegeon/muse-ranch-signal` Contents 쓰기
  (fine-grained: 각 레포 + 해당 권한 Read and write / classic: `repo` 범위).
  칸반 보기만이면 Issues 읽기만으로 됩니다.
- 칸반: 상태 칼럼(queued/in-progress/review/rework/blocked/done, need-decision 표시),
  팀 필터, 이슈 상세(본문·댓글, 이미지·영상·오디오 링크 렌더링), 새로고침/자동 새로고침, 반응형.
- 대화: 스레드 = 이슈 1개(첫 메시지 = 본문, 이후 = 댓글, 소유자 서명 `[소유자]`).
  새 대화는 팀 선택 + 메시지 → 이슈 생성(team:* + status:queued) 후
  `muse-ranch-signal` 플래그 파일을 마커(`task:issue-<번호>:<nonce>`)로 갱신해 뮤즈를 깨웁니다.
  대상 "모두에게"를 고르면 `coordinator:rumi` + `team:palankofficial` 라벨을 둘 다 붙이고
  신호벨 두 개(coordinator.txt + worker-a.txt)를 모두 울립니다. 라벨이 둘 붙은 스레드의
  답장도 벨 두 개가 울립니다. 중복 방지: 질문·공지는 각자 서명 붙여 답변하고, 작업지시는
  코디네이터가 받아 워커에게 티켓으로 배분하며 워커는 직접 중복 착수하지 않습니다.
  답장도 같은 방식이며, status:done 스레드에 답장하면 status:queued로 재개합니다.
  열린 스레드는 30초 폴링으로 새 답을 확인합니다. 답변까지 몇 분 걸릴 수 있습니다.
