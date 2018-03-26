## 개요 
- ChatBot 의 Builder 방법과 동작 시나리오에 대해 정리한다.

## Builder
- Builder 는 Chatbot을 등록하고 해당 Chatbot의 대사를 입력한다.
- Builder 는 Event Command 를 받을 수 있다.
- Event Command는 Open, Menu, Input이 있다.
- Input은 Type이 나뉜다 
- Input Type은 Text, Card, Template, Button 이렇게 4가지이다.
  * Text : 일반 Text 입력 방식 (기본 대화에 대한 Response 필요)
  * Template : 양식이 있는 Text 입력 ( Ex) 내가 좋아하는 그녀의 이름음 (    ) 이다 )
  * Card : N 개의 Card를 제공하고 그 중에 1개를 선택하는 방식 -> Card는 정해져 있음. (단, 섞는 것은 가능)
  * Button : N 개의 Button을 제공하고 그중에 1개를 선택 -> Button의 내용은 입력 가능
- 해당 Input들에 대해 Response를 정할 수 있다.
- Response 또한 Input과 동일하게 Text, Card, Template, Button 이렇게 4가지이다.
- Builder는 마인드맵처럼 연계해서 하나의 내용을 저장해야 한다.


## 한 ChatBot에 필요한 Builder의 내용
1. Chatbot 의 이름과 종류 그리고 설명 
2. Chatbot 이벤트 입력에 따른 Response 저장
2. Chatbot 이 할 수 있는 메뉴 설정과 그 메뉴의 시나리오

## 설정한 챗봇 동작 시나리오
1. 챗봇을 OPEN 한다 -> 정해진 대사 및 이미지를 전달한다.
2. 챗봇에 메뉴 선택을 한다 or 챗봇에 메시지를 보낸다
   * 챗봇에 메뉴 선택 -> 메뉴에서 정해진 대사 및 이미지 및 버튼 또는 카드를 전달한다.
   * 챗봇에 메시지 전송 -> 정해놓은 패턴 매칭에 도입되는 지 판단하고 없으면 Default Message를 전달한다.
  
3. 메뉴 선택 -> Client는 Server에 전달한 Local Menu Value를 내려준 Menu Value로 업데이트 
   메뉴 선택 후 -> 정해진 매뉴얼대로 Response를 내려보내고 Input에 따른 Response를 내려보낸다.

4. 메뉴 종료 -> Action 중 Close Action 을 Response 받으면 메시지 출력 후 Menu 값을 Default로 Update

if List일 경우 선택지에 따라 Button , Card List일 경우 List를 보내면 됨
버튼이든 카드든 선택을 해서 오면 그 해당 매칭되는 Action을 내려보내면 됨.