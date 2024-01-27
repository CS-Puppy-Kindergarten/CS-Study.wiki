<br/>   

# ❓ 어떤 기준으로 Process를 선택하는가?

# ❤️ CPU Scheduling
## 비선점 알고리즘
- 한 프로세스가 CPU를 할당 받아 실행 중이라면 다른 프로세스들이 CPU를 강제적으로 **뺏을 수 없는** scheduling 방식   

1. FCFS(First Come First Served)
2. SJF (Shortest Job First)
3. HRN (Highest Response Ratio Next)

## 선점 알고리즘
- 한 프로세스가 CPU를 할당 받아 실행 중이더라도 다른 프로세스가 **CPU를 할당 받을 수 있는** schediling 방식   

1. Round Robin
2. SRT(Shortest Remaining Time)
3. Multi-level Feedback Queue

# 💚 비선점 알고리즘

## FCFS (First Come First Served)
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/79f6acd5-6cfa-4a0f-af0d-b8d04b3e929e)

- **대기 큐에 도착한 순서대로** CPU를 할당하는 비선점형 scheduling 기법
- 처리 시간과는 무관하게 무조건 먼저 도착했으면 처리도 먼저 해줘야 한다.
- 위 예시에서 보면 p1은 다른 프로세스보다 처리시간이 월등히 높지만 그래도 먼저 왔으니 먼저 처리해줘야 한다

### 콘 보이 효과
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/87c75e05-a3df-4d2a-976e-c075a7cdd113)

- 처리 시간이 긴 프로세스가 cpu를 차지하면 다른 프로세스의 대기 시간이 길어진다.

## SJF (Shortest Job First)
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/4fa26ce1-0640-4b88-93cc-b774ec1db739)

- 대기 큐에 있는 프로세스 중에서 **처리 시간이 가장 짧은** 프로세스부터 cpu에 할당하는 비선점형 scheduling 기법
- 위 예시를 보면 P1 다음에 실행해야 되는 프로세스는 원래 P2여야 하지만 처리 시간이 P3가 더 짧기 때문에 P3를 다음으로 실행하게 된다.
- 현실적으로 Queue에 있는 모든 프로세스들의 작업량을 알 수 있는 방법이 없다.

### Starvation(기아) 현상
- 처리시간이 긴 프로세스는 우선순위가 계속 뒤로 밀려 CPU에 올라가지 못한다.
- 계속해서 굶주리고 있는 것

## HRN(Highest Response Ration Next)
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/0faafe10-afd3-49dd-841d-e0ccc204f206)

- 대기 시간과 처리시간을 고려해 CPU를 할당하는 비선점형 scheduling 기법
우선순위 = (대기시간 + 처리시간) / 처리시간
- P1이 끝난 이후 P2와 P3의 비용을 계산해서 전체 우선순위가 큰 P2를 할당하게 됨


# 💙 선점 알고리즘
## Round Robin
- 한 프로세스가 **할당 받은 시간(time slice)**동안 작업을 하다가 작업을 완료하지 못하면 대기 큐의 맨 뒤로 가서 자기 차례를 기다리는 선정형 scheduling 기법

