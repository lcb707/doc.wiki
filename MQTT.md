## MQTT란  

MQTT 란 Message Queuing Telemetry transport 의 약자로 최소한의 전력과 패킷량으로 원격 제어, 원격 측정을 위한 통신하는 프로토콜이다.   

### MQTT 구조

MQTT는 발행/구독의 메시지 큐로 일반적인 구조는 발행자가 토픽을 발생하면 브로커가 이를 중개하고, 구독자는 브로커를 통해 관심 있는 토픽을 구독하는 것 이다.  발행자와 구독자가 직접 메시지를 주고 받지 않기 때문에 비동기 방식이면서, 메시지 큐 방식, 발행/구독 혹은 출판/가입 방식아라고도 한다.  

![](https://github.com/lcb707/doc/blob/6d7d36b7409e17a7c0f49bd6ae154374e1f1b1bf/mqtt_str.PNG) 

Publisher는 Topic을 발행(publish) 하고, Subscriber는 Topic에 구독(subscribe)합니다. Broker는 이들을 중계하는 역할을 하며, 단일 Topic에 여러 Subscriber가 구독할 수 있기 때문에, 1:N 통신 구축에도 매우 유용하다.  

#### QoS  

QoS 는 Quality of Service의 약자로 MQTT 에서 발행/구독되는 메세지릐 신뢰성을 위해 제공되며, 이로 인해 반드시 전달되어야 하는 중요한 메시지에 대해 전달을 보장하고 있다.  
  
- QoS 0 - 메세지는 한번만 전달되며, 전달이후의 수신과정을 체크하지 않는다.
![](https://github.com/lcb707/doc/blob/6d7d36b7409e17a7c0f49bd6ae154374e1f1b1bf/Qos0.PNG) 
- QoS 1 - 메세지는 한번 이상 전달되고, 핸드셰이킹 과정을 추적하나, 엄격하게 추적하지 않기 때문에 중복수신의 가능성이 있다. 
![](https://github.com/lcb707/doc/blob/6d7d36b7409e17a7c0f49bd6ae154374e1f1b1bf/Qos1.PNG) 
- QoS 2 - 메세지는 한번만 전달되고, 핸드셰이킹의 모든 과정을 체크한다. 
![](https://github.com/lcb707/doc/blob/6d7d36b7409e17a7c0f49bd6ae154374e1f1b1bf/Qos2.PNG) 
 
QoS는 발행자와 구독자를 모두 지정 가능하며, 이떄 발행자가 지정한 최대 QoS수준이 우선 시 된다.  

### MQTT 포맷

- 고정 헤더
- 가변 헤더
- 페이로드

![](https://github.com/lcb707/doc/blob/6d7d36b7409e17a7c0f49bd6ae154374e1f1b1bf/mqtt_message_format.PNG)    

### 구독  
- 단기 구독
![](https://github.com/lcb707/doc/blob/6d7d36b7409e17a7c0f49bd6ae154374e1f1b1bf/transient1.PNG) 
- 장기 구독
![](https://github.com/lcb707/doc/blob/6d7d36b7409e17a7c0f49bd6ae154374e1f1b1bf/transient2.PNG) 