<br/>   

# ❓ 어떤 기준으로 Process를 선택하는가?

# 💛 기본 용어

### Context switching
- 쉽게 말하면 프로세스 상태를 변경하는 것을 말한다. 스케줄러에 의해 실행 중인 코드, 자원 등을 저장하고 현재 상태를 대기 상태로 바꾼 뒤 다른 프로세스에게 CPU를 넘겨주는 것
- 이때 다음 프로세스를 실행한다는 것은 아예 처음부터 실행하는게 아니라 다음 프로세스의 PCB에서 저장된 상태 정보를 읽어와 레지스터, program counter등을 복원하는 것

### CPU 스케줄링이 발생하는 순간
1. 실행 상태에서 대기 상태(waiting)로 전환될 때 (IO 입출력 요청) - Non preemptive(비선점)
2. 실행 상태에서 준비 상태(ready)로 전환될 때 (인터럽트 발생) - Preemptive(선점)
3. 대기 상태에서 준비 상태(ready)로 전환될 때 (IO 입출력 종료)
4. 종료될 때(Terminated)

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

- aging 기법: 기아 현상을 해결하기 위한 기법으로 오랫동안 기다린 프로세스에게 기다린 시간에 비례하여 우선순위를 높여주는 기법


- 하지만 SJF와 HRN 방식은 현실적으로 프로세스마다 CPU 처리 시간이 얼마나 걸릴지 알 수 있는 방법이 없기 때문에 사용하기 어렵다.(SRT도 마찬가지)


# 💙 선점 알고리즘
## Round Robin
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/e08e9ec2-fd82-4fa1-a0a8-894d34ba127e)

- 한 프로세스가 **할당 받은 시간(time slice)** 동안 작업을 하다가 작업을 완료하지 못하면 대기 큐의 맨 뒤로 가서 자기 차례를 기다리는 선정형 scheduling 기법
- 모든 프로세스가 최초 응답 시간을 빠르게 보장받을 수 있다는 장점이 있다.
- 적당한 Time slice를 찾는게 중요함
  - 만약 time slice가 크면 콘보이 효과 동일하게 발생
  - 작으면 잦은 Context switching발생


## SRT (Shortest Remaining Time)
- SJF에 선점형 scheduling을 혼합한 방식이다.
- CPU를 점유중인 프로세스보다 남은 **CPU 처리 시간이 짧은 프로세스**가 Ready Queue에 들어올 경우 새로운 프로세스가 **CPU를 점유**할 수 있다.
- 평균 대기시간이 가장 짧은 알고리즘이지만 잦은 Context Switching이 일어나 오버헤드가 커진다.
- 때문에 starvation 현상이 더 심각하게 발생할 수 있음


## Multi-Level Feedback Queue
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/656fb801-e92d-45ae-bb32-9e33d8ca67d5)

- 여러 개의 waiting queue를 두고 각 Queue에 우선순위를 부여해 우선순위가 높은 Queue에 있는 프로세스에게 CPU를 할당하는 방식

### 동작 방식
> 1. 우선순위가 높은 Queue에 있는 프로세스가 먼저 식행된다.
> 2. 우선순위가 같은 Queue 내부에서는 Round Robin 방식을 이용한다.
> 3. 프로세스는 맨 처음 우선순위가 가장 높은 Queue로 진입한다.
> 4. 프로세스가 주어진 CPU time slice를 모두 소진하면 한 단계 낮은 Queue로 이동한다.
> 5. 프로세스가 time slice안에 CPU를 양도하면 현재 Queue에 그대로 있는다.

### Multi-Level Queue
![image](https://github.com/CS-Puppy-Kindergarten/CS-Study/assets/111109411/1263c8fd-f579-48f4-94e3-bcff3f641afd)

- 프로세스를 어떤 프로세스냐에 따라 여러 종류의 그룹으로 나누고 그룹마다 Queue를 두는 방식이다. 한마디로 여러개의 Ready Queue를 사용하는 방식
- 우선순위가 높은 큐에 먼저 CPU가 할당되고 해당 큐의 모든 프로세스가 처리 되어야 다음 큐가 실행된다.
- 한번 큐에 들어가면 **다른 큐로 이동할 수 없다**



# 면접 질문

### CPU 스케줄링이란 무엇인가요?

- CPU 스케줄링이란 각 프로세스에게 CPU를 배정하는 것을 말한다.
  - 오버헤드, 기아현상, 소요시간, 반환시간, 대기시간 낮추기
  - 처리량, 사용률, 응답 시간 높이기
- 선점 스케줄링: CPU의 사용권을 뺐을 수 있음
- 비선점 스케줄링: CPU의 사용권을 뺐을 수 없음


### CPU 스케줄링의 성능 척도에는 어떤 것들이 있나요?
- CPU Utilization(이용률) : 전체 시간 중 CPU가 놀지 않고 일한 시간, 이용률이 높을수록 좋음
- Throughput(처리량) : 단위 시간당 처리량, CPU가 얼마나 많은 일을 했는가, 높을수록 좋음
- Turnaround Time(소요시간, 반환시간) : CPU 사용한 시간 + 기다린 시간, 짧을수록 좋음
- Waiting Time(대기시간) : 프로세스가 Ready Queue에서 기다린 전체 시간의 합, 짧을수록 좋음
- Response Time(응답시간) : 프로세스가 Ready Queue에 들어가서 최초로 CPU 얻기까지의 시간, 짧을수록 좋음

### CPU 스케줄링 방법에는 대표적으로 어떤 것들이 있나요?



[CPU 스케줄러 전략](https://aeroej.tistory.com/143)
[직무 면접 대비 운영체제 면접 예상 질문](https://minhamina.tistory.com/235)
[10분 테코톡 레오, 하디의 Process Scheduling](https://www.youtube.com/watch?v=Bf2YAyFbreI)