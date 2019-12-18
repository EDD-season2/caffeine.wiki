## 타임아웃에 영향을 주는 요소 파악하기

### 테스트 상황

- 타임아웃 == 1분 (SseEmitter 생성자에서 타임아웃을 설정)

목적
- 타임아웃 간격 사이에 emitter.send 를 할 경우 타임아웃이 갱신되는지

결과
- 타임아웃은 고정됨 (send 를 한다고 시간이 초기화되지 않음)

```
17:25:51.109 [DEBUG] [http-nio-8080-exec-5] [c.w.c.a.s.CustomerNotificationService] [subscribe] - customerId: 113
17:26:51.845 [INFO ] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onTimeout$2] - Client[113] is on timeout
17:26:51.846 [DEBUG] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onTimeout$2] - removed: SseEmitter@5689b61b
17:26:51.849 [INFO ] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onComplete$1] - Client[113] is on complete
17:26:51.849 [DEBUG] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onComplete$1] - removed: null
17:26:54.858 [DEBUG] [http-nio-8080-exec-7] [c.w.c.a.s.CustomerNotificationService] [subscribe] - customerId: 113

17:27:29.500 [DEBUG] [http-nio-8080-exec-8] [c.w.c.a.s.CustomerNotificationService] [sendAll] - message: send message 2019-12-16T17:27:29.500560
17:27:37.389 [DEBUG] [http-nio-8080-exec-9] [c.w.c.a.s.CustomerNotificationService] [sendAll] - message: send message 2019-12-16T17:27:37.389330
17:27:44.148 [DEBUG] [http-nio-8080-exec-10] [c.w.c.a.s.CustomerNotificationService] [sendAll] - message: send message 2019-12-16T17:27:44.148247

17:27:55.848 [INFO ] [http-nio-8080-exec-1] [c.w.c.a.s.NotificationInternalService] [lambda$onTimeout$2] - Client[113] is on timeout
17:27:55.849 [DEBUG] [http-nio-8080-exec-1] [c.w.c.a.s.NotificationInternalService] [lambda$onTimeout$2] - removed: SseEmitter@70801a5f
17:27:55.851 [INFO ] [http-nio-8080-exec-1] [c.w.c.a.s.NotificationInternalService] [lambda$onComplete$1] - Client[113] is on complete
17:27:55.852 [DEBUG] [http-nio-8080-exec-1] [c.w.c.a.s.NotificationInternalService] [lambda$onComplete$1] - removed: null
17:27:58.908 [DEBUG] [http-nio-8080-exec-2] [c.w.c.a.s.CustomerNotificationService] [subscribe] - customerId: 113
```

## 알림을 구독하는 프론트에서 종료 했을 경우

### 테스트 상황

목적
- 타임아웃 간격이 끝나기 전에 '알림을 구독하던 프론트'가 정상 종료했을 경우

결과
- 서버에서 타임아웃 처리 이후, 새로운 구독이 오지 않음 (정상종료)
```
17:30:03.850 [INFO ] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onTimeout$2] - Client[113] is on timeout
17:30:03.851 [DEBUG] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onTimeout$2] - removed: SseEmitter@584e42ba
17:30:03.853 [INFO ] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onComplete$1] - Client[113] is on complete
17:30:03.854 [DEBUG] [http-nio-8080-exec-6] [c.w.c.a.s.NotificationInternalService] [lambda$onComplete$1] - removed: null


```