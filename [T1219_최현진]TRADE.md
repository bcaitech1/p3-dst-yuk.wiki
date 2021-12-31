# Dialogue State Tracking 소개
 - Dialogue State Tracking은 유저가 챗봇을 통해 숙소예약, 식당예약, 관광지검색과 같은 특정 task를 이루고 싶을 때 유저와 챗봇사이의 대화를 통해 해당 task 수행에 필요한 정보를 tracking하는 기술을 말한다.
 - 아래 예시는 숙소예약을 할 경우의 예시이다.
 
![image](https://user-images.githubusercontent.com/51700219/147436928-e5868b85-2cc5-407d-883c-9aa69861b9f0.png)
 - 예시에서 sys는 챗봇, user는 유저, B는 dialogue state를 말한다. B의 밑첨자는 turn을 의미한다. 유저와 챗봇사이의 질문과 답변 한 세트가 하나의 turn이고 전체 dialogue는 여러 turn으로 이루어진다.
 - 각 turn마다 dialogue state를 보면 숙소의 지역, 종류, 인터넷 가능 여부, 가격대 등등의 정보를 유저와 챗봇사이의 대화로부터 추출하고 있다. 이런식으로 챗봇이 유저가 원하는 숙소에 예약을 하기 위해 필요한 정보를 tracking하는 것이다.
 - 여기서 숙소의 지역, 종류 ,인터넷 가능, 가격대 등을 slot이라고 하고 서울중앙, 호텔, yes, dontcare를 각 slot에 대한 value라고 한다.
 - 정리하면 Dialogue State Tracking은 주어진 task 수행에 필요한 slot-value pair들을 찾는 기술이다.

# TRADE 모델 소개
 - TRADE는 dialogue state tracking에 쓰이는 모델중 하나이다.
 - 구조는 다음과 같다.

![image](https://user-images.githubusercontent.com/51700219/147438453-170beaa8-4e5d-40b1-b34a-957f01eaebff.png)
 - utterance encoder와 state generator는 둘다 GRU로 이루어져 있다. encoder부분은 bidirectional 이다(다만 내가 실제로 사용할 때는 encoder의 GRU를 pretrained BERT로 바꿔서 사용하였다).
 - utterance encoder가 유저와 챗봇사이의 대화를 input으로 받아서 인코딩한 후 이를 state generator에게 주면 state generator는 각 slot에 대한 value를 generate한다.
 - 즉, 유저와 챗봇사이의 대화를 보고 slot-value pair를 찾고 있는 것이다.

# 평가 metric 소개
![image](https://user-images.githubusercontent.com/51700219/147808078-711cd216-2d0d-4e82-b9c2-1c1b351204e8.png)
![image](https://user-images.githubusercontent.com/51700219/147808146-b18892ba-2603-427b-bbb6-1dce12966567.png)
 - JGA(Joint Goal Accuracy)를 이용.
 - 모든 slot에 대한 정답 value와 예측 value가 같은 데이터의 개수를 전체 데이터의 개수로 나눈다.

# 실험기록

## TRADE의 decoder를 GRU에서 Transformer decoder로 변경.
 - 일단 Transformer를 쓰면 어떨까 하는 생각의 시작은 모델이 제대로 예측하지 못하는 예시들을 보면서 시작되었다.
 - 각 slot(숙소의 지역, 종류, 인터넷 가능 여부, 가격대 등등)에 대한 value들(서울중앙, 호텔, yes, dontcare 등등)은 dialogue context(dialogue context는 유저와 챗봇사이의 대화를 뜻한다)에 그대로 드러나 있다. 근데 이렇게 대놓고 드러나 있음에도 value를 제대로 예측하지 못하는 경우가 많았다.
 - 기존 TRADE 모델은 encoder(pretrained bert)의 CLS output을 decoder인 GRU의 initial hidden state로 주고 있었다.
 - 이러한 방식은 encoder-decoder모델에서의 bottle neck문제를 야기한다. 즉, dialogue state에 있는 중요한 정보들이 CLS output 하나에 인코딩 되기에는 정보량이 너무 많아서 몇몇 중요한 정보들이 버려질 수 있다. 이러한 현상 때문에 dialogue context에 그대로 드러나있는 value들도 잘 예측하지 못하는 경우가 발생하는 것이라는 가설을 세웠다. 
 - dialogue context를 decoder에 더 잘 전달할 수 있는 방법으로 attention이 있다. Transformer구조의 decoder는 attention을 이용하여 encoder의 output들을 전부 고려하기 때문에 위에서 언급한 문제를 완화시켜줄 수 있을 것이라 생각하였다.
 - 이건 여담이지만 dialogue state tracking이라는 task가 낯설면서 복잡하기도 하고 구현자체도 많이 복잡하다. 여기에 복잡한 Transformer decoder를 적용하는 것은 매우 복잡했다. Transformer decoder는 내가 이전에 파이토치로 처음부터 구현했던 Transformer 코드에서 decoder부분만 가져왔는데 이걸 그대로 쓸 수는 없었고 TRADE에 맞게 고치는 작업이 필요했는데 이게 굉장히 복잡해서 애먹었다. 그래도 달리 방법이 없으니 계속 코드리뷰하고 데이터가 어떻게 흐르는지, .view나 .permutation, .repeat 함수들을 어떻게 해야 하는지를 A4용지에 그려가면서 구현하였다.

### overfitting issue
 - 처음에는 Transformer decoder layer를 3개 쌓고 drop out rate를 0.05로 주고 학습하였다.
 - 아래 그림에서 처럼 validation에 대한 joint goal accuracy(JGA)가 두번째 epoch부터 하락하면서 overfitting이 크게 나고 있음을 확인할 수 있었다.

![image](https://user-images.githubusercontent.com/51700219/119657475-e867f200-be66-11eb-898c-e33119e9455a.png)
 - drop out을 0.2로 해주었더니 아래처럼 약간은 나아졌으나 중간중간에 overfit이 계속 나는것이 보인다.

![image](https://user-images.githubusercontent.com/51700219/119661037-d8eaa800-be6a-11eb-8b27-ea5800fda1db.png)
 - 여기서 JGA가 0.81정도 되는 epoch의 모델을 제출해 보았다. baseline 모델(GRU를 decoder로 사용하는 모델)은 JGA가 0.75정도 였으므로 리더보드상의 성능도 오를 것으로 기대했다.
 - 그러나 제출하고 보니 기존모델보다도 낮게 나왔다. 결과는 아래와 같다.

|모델|validation JGA|leaderboard JGA|
|------|---|---|
|TRADE baseline|0.75|0.6929|
|TRADE transformer decoder|0.81|0.67|
 - validation set에 대한 결과가 더 좋은데 리더보드상의 결과는 더 나쁠 수가 있는지 생각해보았다.
 - 아마 train, validation과 리더보드 데이터가 많이 다르다면 가능할 것 같다. 
 - baseline 모델도 validation과 리더보드에 대한 JGA가 꽤 차이가 나니 그럴 수 있을 것 같다. 그렇다면 transformer decoder를 쓴 모델은 overfit이 일어난 것이라 생각해 볼 수 있다.
 - 그리고 중간중간에 validation data에 대한 JGA가 하락하는 모습도 현재의 모델이 drop out rate를 올렸음에도 아직 overfit에 취약한 모델이라는 것을 보여준다.
 - drop out을 0.4로 주고 decoder layer를 3개에서 2개로 줄였더니 validation에 대한 JGA가 아래 그림처럼 나왔다.
![image](https://user-images.githubusercontent.com/51700219/119662739-ac379000-be6c-11eb-94da-d045f832a362.png)
 - 이전보다 JGA가 더 안정적으로 오르고 있는 모습을 볼 수 있다. 이때도 JGA가 0.81일 때의 모델을 제출하였더니 리더보드 상에서는 0.71로 나왔다.  

#### 왜 overfitting이 일어났을까?
 - 일단 transformer decoder는 GRU보다 파라미터 갯수가 더 많아서 오버피팅이 일어나기 쉬울 수 있다. 다르게 얘기하면 Transformer decoder는 attention weight를 계산하는 방법도 학습해야 하기 때문에 필요한 데이터 수가 많아진다.
 - 또한 GRU를 사용할때는 teacher forcing ratio를 0.5로 주고 하였다. 근데 transformer는 모든 time step에 대한 계산을 병렬로 처리하기 때문에 어쩔 수 없이 teacher forcing ratio가 1이 된다. 학습시 teacher forcing을 항상 해준다는 것인데 이렇게 하면 학습할 때 target token값에 크게 의존하게 된다. 이 경우 test시에 특정 time step에서 target을 잘못 예측하면 이를 input으로 받는 다음 time step에서는 제대로 대응할 수 없게된다. 이를 exposure bias라 한다. 

## transformer decoder를 사용시 P^history를 제거해 보았다.
#### TRADE decoder에서의 계산 방식
 - P^vocab과 P^history는 다음과 같이 계산된다.
 
![image](https://user-images.githubusercontent.com/51700219/123916402-931a8580-d9bc-11eb-81f4-1f6f806cf4ee.png)
 - P^vocab은 j번째 slot value에 대한 k번째 decoding step의 hidden state(h_jk^dec)을 고려하여 만든다.
 - 즉, P^vocab는 현재 decoding step의 hidden state(h_jk^dec)만을 고려하여 만들어낸 (모든 토큰에 대한)확률분포 이다.
 - P^history는 dialogue context에 대한 encoder의 output(H_t)와 h_jk^dec를 이용하여 만든다.
 - 즉, P^history는 현재 h_jk^dec를 고려했을 때 dialogue context의 어느 부분에 attention을 줄 지를 계산하고 있는 것이다. 
 - P^vocab와 P^history를 이용하여 최종 output인 P^final이 다음과 같이 계산된다. P^final은 전체 vocab에 대한 최종 확률분포이다.

![image](https://user-images.githubusercontent.com/51700219/123916986-3cfa1200-d9bd-11eb-8c94-1fb3718ea3cb.png)
 - P^vocab만으로 하지 않고 P^history도 사용하는 것은 dialogue context까지 고려하여 현재 step의 토큰을 예측하겠다는 것이다.
 - 실제 코드에서는 P^history를 pytorch의 scatter_add를 통해 더한다.
 - scatter_add를 적용하는 것을 간단히 요약하면 dialogue context에 자주 등장한 토큰의 확률값을 더 올려주는 방식이라 할 수 있다.



 - Transformer의 decoder는 encoder의 output과도 attention을 수행하므로(encoder-decoder attention) 이를 통해 dialogue context를 반영할 수 있을 것이므로 P^history를 빼도 될 것이라 생각하였다.
 - 오히려 scatter_add를 통해 p^history를 최종 확률분포에 반영하는 것은 잘못된 것 같다. dialogue context에 자주 등장하는 단어의 확률을 높여주는 것이 맞는 걸까? 물론 dialogue context안에 target이 되는 value가 다른 토큰보다 자주 등장할 수 있지만 상관없는 토큰들도 자주 등장할 수 있다. 또한, value의 토큰들이 자주 등장한다고 하더라도 문제가 될 수 있다. 이미 앞에서 예측한 토큰은 다음 time step에서는 확률이 낮아야 하기 때문이다. 안그러면 똑같은 토큰이 또 예측될 수 도 있을 것이다.

 - Transformer decoder를 사용할 때 P^history를 빼고 하니(P^vocab만 계산하여 P^final로 사용하였음) validation에 대한 성능이 좋아졌다.
 - TRADE_v4 : P^history를 뺀 모델, TRADE_v5 : P^history를 사용한 모델.

![image](https://user-images.githubusercontent.com/51700219/123922679-3cfd1080-d9c3-11eb-8bc8-13db85bdcdcc.png)
![image](https://user-images.githubusercontent.com/51700219/123922736-4be3c300-d9c3-11eb-8b7a-914d0183c6e6.png)
![image](https://user-images.githubusercontent.com/51700219/123922790-58681b80-d9c3-11eb-9ae6-4a75d16d1e16.png)
