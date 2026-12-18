# Muse Company 대시보드

`naegeon/muse-company` 보드 이슈를 상태 칼럼 칸반으로 보는 정적 대시보드입니다.

- 이 레포에는 빈 껍데기 코드(`index.html`)만 있습니다. 보드 데이터는 비공개입니다.
- 페이지를 열면 GitHub 토큰 입력을 요구합니다. 토큰은 브라우저 `localStorage`에만 저장되고,
  브라우저가 그 토큰으로 GitHub API를 직접 호출해 이슈·댓글을 읽습니다. 토큰은 코드에 없습니다.
- 토큰 권한: `naegeon/muse-company` 레포 Issues 읽기
  (fine-grained: 해당 레포 + Issues Read-only / classic: `repo` 범위).
- 기능: 상태 칸반(queued/in-progress/review/rework/blocked/done, need-decision 표시),
  팀 필터, 이슈 상세(본문·댓글, 이미지·영상·오디오 링크 렌더링), 새로고침/자동 새로고침, 반응형.
