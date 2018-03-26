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