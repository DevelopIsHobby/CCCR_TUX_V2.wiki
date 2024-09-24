해야할 일은 4가지이다.

DB 주소 변경

초기 데이터 입력

.jar파일로 만들고 ARM 서버에서 실행

1. DB 주소 변경
```
application.properties.yml을 다음과 같이 변경
```

```
...생략...
# mysql 컨테이너 주소로 변경(ARM 서버에 미리 mysql deployment 배포해야함)
#spring.datasource.url=jdbc:mysql://localhost:3306/react?useSSL=false&characterEncoding=UTF-8&serverTimezone=UTC
spring.datasource.url=jdbc:mysql://192.168.56.10:3306/weather?useSSL=false&characterEncoding=UTF-8&serverTimezone=UTC
spring.datasource.username=weather
spring.datasource.password=1234
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

...생략...
# Embedded Redis가 아닌 실제 Redis서버 사용(Redis Server deployment 배포해야함)
spring.data.redis.host=192.168.56.11
spring.data.redis.port=6379
```
![image](https://github.com/user-attachments/assets/9fa697d8-7b85-458c-a6a1-22ed17da0cc1)

```
RedisConfig.java
```

```
@Configuration
@RequiredArgsConstructor
public class RedisConfig {
    #EmbededRedisConfig 주석처리하고 아래 내용 RedisConfig.java에 추가
    @Value("${spring.data.redis.host}")
    private String redisHost;

    @Value("${spring.data.redis.port}")
    private int redisPort;

    /**
     * Redis ConnectionFactory 설정
     */
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        RedisStandaloneConfiguration config = new RedisStandaloneConfiguration(redisHost, redisPort);
        return new LettuceConnectionFactory(config);
    }

...생략...

```

2. 초기 데이터 입력
스프링 시큐리티를 사용했는데, 기본 로그인화면을 뺄 수가 없어서 진행하게 됨
기존엔 테스트를 이용해 초기데이터를 입력했는데 현재 ARM 서버에선 테스트 데이터 입력이 안됨
스프링부트 실행후 바로 실행되도록 CommandLineRunner 인터페이스 이용

```
DataInitializer.java
```

```
@Component
public class DataInitializer implements CommandLineRunner {
    @Autowired
    private UserRepository userRepository;

    @Autowired
    private PasswordEncoder passwordEncoder;

    @Override
    public void run(String... args) throws Exception {
        // 기본 사용자 생성
        User user = User.builder()
                .email("admin@com.chattest")
                .name("CCCR관리자")
                .password(passwordEncoder.encode("1234"))
                .build();
        User user1 = User.builder()
                .email("user1@com.chattest")
                .name("김민석")
                .password(passwordEncoder.encode("1234"))
                .build();
        User user2 = User.builder()
                .email("user2@com.chattest")
                .name("최민정")
                .password(passwordEncoder.encode("1234"))
                .build();
        User user3 = User.builder()
                .email("user3@com.chattest")
                .name("윤남석")
                .password(passwordEncoder.encode("1234"))
                .build();
        User user4 = User.builder()
                .email("user4@com.chattest")
                .name("이진우")
                .password(passwordEncoder.encode("1234"))
                .build();

        user.addUserRole(UserRole.USER);
        user1.addUserRole(UserRole.USER);
        user2.addUserRole(UserRole.USER);
        user3.addUserRole(UserRole.USER);
        user4.addUserRole(UserRole.USER);
        userRepository.save(user);
        userRepository.save(user1);
        userRepository.save(user2);
        userRepository.save(user3);
        userRepository.save(user4);
    }
}
```

3. .jar파일로 만들고 ARM 서버에서 실행
ARM 서버 컨트롤 노드에서 진행

자바 17 설치
```
sudo apt update
sudo apt upgrade -y

sudo apt install -y openjdk-17-jdk
java -version
```
![image](https://github.com/user-attachments/assets/046967b5-e790-4332-9864-c5f85929a1b0)
```
sudo update-alternatives --config java # JDK 경로 메모
vim ~/.bashrc  # 제일 아래에 추가
source ~/.bashrc
```
![image](https://github.com/user-attachments/assets/4959ccbb-1437-41d2-8e9b-978b2e0f5961)

```
echo $JAVA_HOME
```
![image](https://github.com/user-attachments/assets/ecc9c3c0-18dd-42b5-b4ba-b53fbd4027dc)

로컬의 인텔리제이로 이동

![image](https://github.com/user-attachments/assets/facfa9f2-e459-4c99-a522-9ed134025e49)

clean -> bootJar 하면 [소스파일 경로]/chattest/build/libs/chattest-0.0.1-SNAPSHOT.jar파일이 생긴다.
(clean하면 build 디렉토리가 제거됨)

이때, build 하면서 MANI 어쩌고 파일이 중복된다고 에러가 발생할 수 있는데, 
```
build.gradle
```

```
version = '0.0.1-SNAPSHOT'

bootJar {
    duplicatesStrategy = DuplicatesStrategy.EXCLUDE
}
...생략...

```
이렇게 추가해준다. .jar파일이 있는 터미널로 이동해서

![image](https://github.com/user-attachments/assets/47098436-5ff3-40c5-be05-b75334de1d3b)

```
sudo scp chattest-0.0.1-SNAPSHOT.jar  user@192.168.1.112:~/
```

![image](https://github.com/user-attachments/assets/59153b5b-ea67-4a3a-b799-84dcd568563f)


```
java -jar chattest-0.0.1-SNAPSHOT.jar
```

![image](https://github.com/user-attachments/assets/e66f7c7b-0715-4986-bef5-2a4e86a5306d)

![image](https://github.com/user-attachments/assets/c268161d-9dee-47b5-b435-988db96ca930)


이미지 파일 업로드를 위해서 다음과 같이 변경한다.
```
application.properties
```

```
com.chattest.upload.path=/home/user/upload
com.chattest.upload.url=/home/user/upload
```

![image](https://github.com/user-attachments/assets/4a153d8d-e619-4d04-b43c-4df9622d1cdc)

이미지를 등록하면 upload디렉토리가 생긴다.

4. 정상 작동하는지 확인

![image](https://github.com/user-attachments/assets/afe14ea9-cc6c-4295-a207-6a96171a7ad9)
- 프로필 사진 변경, 피드백 추가 

![image](https://github.com/user-attachments/assets/542ea2db-3388-4c4a-8b0f-eba708c650ee)

![image](https://github.com/user-attachments/assets/efc48846-52ba-4b81-8461-5c474540ab29)
- 관리자가 아닌 사용자는 공지사항 생성/수정 불가능

![image](https://github.com/user-attachments/assets/0d868c38-96bb-44e4-bad5-e22c7045059e)

![image](https://github.com/user-attachments/assets/bddfa584-7bbc-43b5-93a0-2364339128c8)

![image](https://github.com/user-attachments/assets/e2021b94-3382-4289-8519-bd54031758df)
- 채팅방도 정상작동 확인