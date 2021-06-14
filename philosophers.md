# philosophers

---

철학자 문제는 복수의 프로세스 및 스레드가 동시 동작할 때 발생하는 문제를 다룸.

1) **동시성 문제(동기화 문제)** = **자원을 공유**하는 병렬 처리 시스템에서 의도하지 않은 **데이터 변질**이 발생하는 것.
2) **교착 상태(데드락)** = 오도가도 못하고 **아무것도 못하는 상태** = 아래 4가지 조건이 **동시에 충족**할 때를 말한다.

```
   - 상호배제(Mutual exclusion) : 프로세스들이 필요로 하는 자원에 대해 배타적인 통제권을 요구한다.
   - 점유대기(Hold and wait) : 프로세스가 할당된 자원을 가진 상태에서 다른 자원을 기다린다.
   - 비선점(No preemption) : 프로세스가 어떤 자원의 사용을 끝낼 때까지 그 자원을 뺏을 수 없다.
   - 순환대기(Circular wait) : 각 프로세스는 순환적으로 다음 프로세스가 요구하는 자원을 가지고 있다.
```

1. 여러명의 철학자들이 원형 테이블에 앉아서 세가지 중에 한가지 일을 할 수 있음. (eating, thinking, sleeping)한 가지 일을 하는 중에 다른 일을 할 수 없음.

2. 철학자들이 앉은 원형 테이블 중앙에는 a bowl of spaghetti 와 some forks 가 있음. 

3. 철학자는 병신이라 포크 하나로 스파게티 못먹음. 철학자는 무조건 포크 두개를 양손에 들고 먹어야한다.

4. 철학자가 배고프게 두어선 안되고, 모든 철학자는 먹어야함.

5. 철학자들은 서로 이야기하지 않음.

6. 철학자들은 다른 철학자가 죽을 때 모른다.

7. 철학자가 eating 을 마쳤을 때, 철학자는 forks 를 떨어트리고, sleeing 시작

8. 철학자의 sleeping 이 끝나면, thinking 시작

9. 이 시뮬레이션은 한명의 철학자가 죽으면 끝이 남.

10. 아래와 같은 옵션이 있어야함.

    - **number_of_philosopher**

      철학자 인원, 포크의 개수

    - **time_to_die**

      millisecond 단위, 만약 철학자가 마지막 끼니나 시뮬레이션 시작했는데 time_to_die milisecond 가 지났는데도 먹지 않으면 죽음.

    - **time_to_eat**

      millisecond 단위, 먹는데 걸리는 시간을 뜻하며, 먹는 시간동안은 철학자는 두개의 포크가 필요함.

    - **time_to_sleep**

      ​	millisecond 단위, 철학자가 잘 시간을 뜻함.

    - **[number_of_times_each_philosopher_must_eat]**

      이 인수는 옵션이고, 이 인수만큼 모든 철학자가 먹으면 시뮬레이션은 끝이 남. 이 옵션이 없으면, 철학자 한명이 죽어야 시뮬레이션이 멈춘다.

      

11. 각 철학자는 1부터 number_of_philoospher 까지 중에 하나 숫자를 가짐.

12. 숫자 1을 가진 철학자는 number_of_philoospher 를 가진 철학자 옆에 앉아있음. (원형을 뜻한다.)

13. 철학자의 상태 변경은 다음과 같이 작성되어야 함.

    'X' 는 철학자가 가진 숫자로 대체됨. timestamp_in_ms 은 타임스템프이며, millisecond 단위임.

    - timestamp_in_ms X has taken a fork

    - timestamp_in_ms X is eating

    - timestamp_in_ms X is sleeping

    - timestamp_in_ms X is thinking

    - timestamp_in_ms X died

14. 출력된 상태는 다른 철학자와 상태와 뒤엉키거나 바뀌면 안됨.

15. 철학자 한 명이 죽으면 프로그램을 종료한다. (죽는 시간 기준10ms 안에 종료 메세지를 보내야 한다.)

16. 철학자는 죽는 것을 피해야함.

17. libft 사용 제한

해설 : philosopher with threads and mutex

- 하나의 포크가 각 철학자 사이에 있다. 그러므로, 여러명의 철학자가 있으면, 철학자들의 양 옆에 포크가 있어야함.
- 철학자들이 포크를 하지 않게 하기위해, mutex 를 이용하여 포크의 상태를 보호해야함.
- 각 철학자는 스레드로 구현해야함.

---

## 함수들

- [usleep](https://rockdrumy.tistory.com/1052) , [gettimeofday](https://mozi.tistory.com/127), [pthread_create](https://reakwon.tistory.com/56), [pthread_detach](https://bitsoul.tistory.com/161), [pthread_join](https://reakwon.tistory.com/56), [pthread_mutex_init, lock, unlock](https://bitsoul.tistory.com/172), [pthread_mutex_destroy](http://neosrtos.com/docs/posix_api/pthread_pthread_mutex_destroy.html)

- [detach와 join 차이점](https://noel-embedded.tistory.com/1191), 

동기

![ㅁ](https://media.vlpt.us/images/wonhee010/post/dd6c1aab-eeec-453d-b43c-5f3dc9db9b4c/image.png)

비동기

![a](https://media.vlpt.us/images/wonhee010/post/132a4f9a-4468-4bce-9f49-374b2cb337bc/image.png)

### 비슷한 느낌인 blocking 과 non-blocking

#### blocking

- **요청한 작업을 마칠 때까지 계속 대기**한다.
- 즉시 return한다.
- return 값을 받아야 끝난다.
- Thread 관점으로 본다면, 요청한 작업을 마칠 때까지 계속 대기하며 return 값을 받을 때까지 한 Thread를 계속 사용/대기 한다.

#### non-blocking

- **요청한 작업을 즉시 마칠 수 없다면 즉시 return**한다.
- 즉시 리턴하지 않는다. (일을 못하게 막는다.)
- Thread 관점으로 본다면, 하나의 Thread가 여러 개의 IO를 처리 가능하다.

---

https://github.com/Glagan/42-Philosophers/blob/master/philo_one/init.c