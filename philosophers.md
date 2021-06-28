# philosophers

[reference_github](https://github.com/Glagan/42-Philosophers)            
[evaluation](https://github.com/secondfry/school21-checklists)

문제1. 평가표 테케에서 가끔 알 수 없는 세그먼테이션 폴트 (ctrl + c 이후 실행 시 문제 가능성)

문제2. 멀티 프로세스는 힙 스택 코드 모두 각 프로세스 별 할당되는데 세마포어는 전역변수가 아니더라도 프로세스 간 소통이 되는 이유 http://egloos.zum.com/rousalome/v/10003459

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

2. **철학자들이 앉은 원형 테이블 중앙에는 a bowl of spaghetti 와 some forks 가 있음. **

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

- [detach와 join 차이점](https://noel-embedded.tistory.com/1191) , 

동기

<img src="https://media.vlpt.us/images/wonhee010/post/dd6c1aab-eeec-453d-b43c-5f3dc9db9b4c/image.png" alt="ㅁ" style="zoom:70%;" />

비동기

<img src="https://media.vlpt.us/images/wonhee010/post/132a4f9a-4468-4bce-9f49-374b2cb337bc/image.png" alt="a" style="zoom:70%;" />

### 비슷한 느낌인 blocking 과 non-blocking

- **블로킹**은 자신의 수행결과가 끝날 때까지 제어권을 갖고 있는 것을 의미합니다.
- **논블로킹**은 자신이 호출되었을 때 제어권을 바로 자신을 호출한 쪽으로 넘기며, 자신을 호출한 쪽에서 다른 일을 할 수 있도록 하는 것을 의미합니다.start_threads

### pthread_create 사용 시 주의할 점

- 메인 스레드가 먼저 끝나버리면, 실행 중이던 스레드는 종료된다. **메인 스레드에서 기다려줘야함.**
- shell 에서 출력 값을 한 줄 씩 뽑으면, 한꺼번에 모아서 출력을 한다. **출력값 볼 땐 `\n` 필수**

### 블로그에는 안나오지만, 실제 코드에 사용되는 mutex lock, unlock 심화 (필수)

```c
# include <stdio.h>
# include <stdlib.h>
# include <unistd.h>
# include <sys/time.h>
# include <pthread.h>

pthread_mutex_t mutex;
void *test(void *z)
{
    pthread_mutex_lock(&mutex);
    int i = 0;
    usleep(100);
    while (i < 3)
    {
        printf("%d\n", i);
        i++;
        sleep(1);
    }
    pthread_mutex_unlock(&mutex);
    return ((void *)0);
}

int main()
{
    pthread_t tid, tid2;

    pthread_mutex_init(&mutex, 0);
    pthread_create(&tid, NULL, test, NULL);
    pthread_mutex_lock(&mutex);
    pthread_create(&tid2, 0, &test, 0);
    for (int i = 0; i < 6; i++)
    {
        printf("main%d\n",i);
        if (i == 2 || i == 4)
            pthread_mutex_unlock(&mutex);
        if (i != 5)
            sleep(1);
    }
    pthread_join(tid, 0);
    pthread_join(tid2, 0);
}
```

---

### 필요한 뮤텍스 변수

 	1. philo 수 만큼의 philo->eat_m : 먹는 횟수 카운트
 	2. fork 수 만큼의 state->forks_m : 포크 뮤텍스를 잡기위함
 	3. write_m : 단순히 메시지 출력 시
 	4. somebody_dead : 한 사람 죽는 것 메인에서 기다림 (init 에서 잠그고 시작함)

### 코드에서 변수 mutex 의 역할 (monitor 함수와 eat 함수 안에서 쓰임)

​	자는 것과 포크를 집거나 내려놓을 때와 다르게, 먹을 때는 eating 함수 내에서 limit 변수를 갱신하기 때문에

​	monitor 함수에서 mutex_lock 를 걸어서, eat 함수가 만약 돌고 있다면, 기다려준다.

### philo->eat_m 을 먼저 lock 하는 이유

​	철학자가 3명이라고 가정함. must_monitor( )에서 3번 잠금.

​	 잠금(init) ▶ 풂(philo1) ▶ 잠금(1) ▶ 풂(philo2) ▶잠금(2) ▶ 풂(philo3) ▶ 잠금(3)

### 출력 함수에서 write_m 잠금을 하는 이유

​	하지않을 시, 출력이 뒤죽박죽이 된다.

### usleep() 은 ms 단위로 정확하지 않은 함수

​	그렇기 때문에 직접적으로 usleep()을 쓰지않고, 반복문으로 큰 단위로 usleep() 을 실행하지 않고,

​	100 처럼 작은 단위로 반복하여 사용하면 오차를 줄일 수 있다.

---

### 코드에서 눈여겨봐야 할 곳(main문부터 차례대로)

```
state 초기화 ▶ lock 모든 philo.eat_m ▶ lock sombody_dead_m ▶  lock 모든 forks_m ▶
```

(optional) 만약 must_count 가 있으면,

```
must_moniter() ▶ 모두가 카운트만큼 먹는 것을 기다림 ▶ OVER ▶ unlock someboyd_dead
```

다음

```
철학자 숫자만큼의 routine() 스레드 생성 ▶ set limit
▶ monitor ▶
▶	철학자수의 logic 들 (take_forks, eating, clean_forks, think) 무한반복
limit = last_eat + time_to_die
```

---

## 보너스

 sem_open, sem_close, sem_post, sem_wait, sem_unlink

[세마포어 강의](https://www.youtube.com/watch?v=HAbNx2RIBo8)

- 세마포어 초기화

  int sem_init(sem_t *sem, int pshared, unsigned int value);

- 세마포어 값 감소 함수

  int sem_wait(sem_t *sem);

- 세마포어 값 증가 함수

  int sem_post(sem_t *sem);

---

### 스레드와 프로세스의 차이점

- 스레드

  ​	main 스레드가 끝이나면 실행 중이던 모든 스레드는 삭제된다.

- 프로세스

  exit( ) 를 사용하여, 프로그램을 종료해도 한 개의 프로세스가 종료된 것일 뿐. 부모 프로세스(메인 프로세스) 가 종료 되더라도 자식 프로세스는 자기 할 일을 한다.

### fork() 쓰면 부모가 먼저 시작해요? 자식이 먼저 시작해요?

- fork 함수를 호출한 프로세스는 부모 프로세스가 됩니다. fork 함수가 리턴하면 부모 프로세스와 자식 프로세스가 동시에 동작하는데어느 프로세스가 먼저 실행될지는 알 수 없습니다. 유닉스 운영체제의 스케줄리에 따라 처리 순서가 달라집니다. [출처](https://12bme.tistory.com/223)

### 반복문에 fork()를 쓰면?

- 자식 프로세스가 계속해서 자식 프로세스를 낳게된다. (메인프로세스가 계속 자식을 만드는 것이 아닌, 자식이 손자(?)를 만드는 것)

### sem_open 옵션에 자주 쓰이는 두 값

| **O_CREAT** | 해당 파일이 없으면 생성합니다.O_CREAT**E** 가 아니라 끝에 E가 없는 O_CREAT 입니다.O_CREAT로 파일을 생성하게 된다면 파일의 접근권한을 지정하기 위해 접근 권한 값을 추가해야 합니다.open( "jwmx", O_WRONLY \| **OCREAT, 0644**); |
| ----------- | ------------------------------------------------------------ |
| **O_EXCL**  | O_CREAT를 사용했을 때, 파일이 이미 있어도 열기가 가능하여 쓰기를 하면 이전 내용이 사라집니다.O_CREAT를 사용할 때, O_EXCL를 함께 사용하면, 이미 파일이 있을 때에는 open() 되지 않아 이전 파일을 보존할 수 있습니다.fd = open( "./test.txt", O_WRONLY \| O_CREAT \| O_EXCL, 0644)즉, 이렇게 O_EXCL을 함께 사용하면, 파일이 없을 경우에는 O_CREAT 영향을 받아 쓰기 전용의 파일이 생성하고, 파일이 이미 존재하면 open()이 실패됩니다. |

### bonus 에서 usleep(100) 해주는 이유

​	must_moniter() 에서 계속 eat_s (세마포어) 를 기다리는데 전에 세마포어를 삭제해버리면 while 문을 혼자 다 돌고 다 먹었다고한다.

### 멀티 스레드와 멀리 프로세스의 차이점 -> [참고](https://you9010.tistory.com/136) (stack : 지역변수, heap : 동적할당)

