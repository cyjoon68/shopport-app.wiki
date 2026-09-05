# 모바일 UX 설계

Shopport는 AI 쇼핑 에이전트의 탐색 과정을 사용자가 이해하고 제어할 수 있도록 대화와 상품 경험을 하나의 흐름으로 설계했습니다.

## 1. Quick Action으로 첫 질문 시작

빈 대화·빈 입력 상태에 가로형 Quick Action을 배치하여 입력창 중심으로 첫 질문을 시작할 수 있도록 구성

![Quick Action이 배치된 홈 화면](images/ux/01-quick-action-home.png)

## 2. AI 탐색 중 실행 제어

AI 탐색 중에도 실행을 중지할 수 있고, 취소·실패 후에는 같은 질문으로 다시 탐색하거나 질문을 수정해 이어갈 수 있도록 설계

![AI 탐색 중 응답 중지 화면](images/ux/02-ai-search-in-progress.png)

## 3. 대화와 상품 결과 전환

채팅·상품 Segmented Control과 화면 상태 보존을 적용하여 요청 내용과 상품 결과를 자유롭게 오갈 수 있도록 설계

![탐색 완료 후 상품 탭 화면](images/ux/03-product-results.png)

## 4. 작업 맥락을 유지하는 Drawer

Drawer를 overlay navigation으로 구성하여 swipe 종료 후에도 현재 탭과 작업 맥락을 유지

![Overlay Drawer 화면](images/ux/04-drawer-open.png)
