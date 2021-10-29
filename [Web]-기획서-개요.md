# Shell We Sound

## 0. 기획 의도
사운드 클라우드처럼 사용자가 올린 음악을 공유할수 있는 플랫폼입니다.
단순히 공유를 넘어서, 특정 사용자가 재생하고 있는 음악을 실시간으로 같이 들으며 소통할 수 있는 기능을 추가했습니다.

## 1. 주요 기능

- 사용자가 직접 음악을 업로드할 수 있습니다.
- 원하는 음악을 검색하여 재생 가능합니다.
- 공유 스트리밍 기능을 제공합니다.
    - 방을 검색하여 원하는 방에 입장 가능합니다.
    - 이 기능을 통해 다수의 사용자가 하나의 노래를 동시에 같이 청취할 수 있습니다. 
    - 채팅을 통한 의사소통도 가능합니다.

## 2. 기술스택
  - Web
    - socket
  - Front
    - React + JavaScript(TypeScript) + HTML + CSS (+ peerjs)
    - CRA 기반 
  - Back
    - Express + Node.js
  - Production
    - pm2, Nginx, nCloud, Github Action
  - DB
    - MySQL
  - 협업툴
  - Git, Github