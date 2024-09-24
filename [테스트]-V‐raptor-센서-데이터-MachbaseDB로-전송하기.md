엑세스랩에 있는 V-raptor의 센서데이터를 MachbaseDB로 전송하는 테스트를 전송하는 테스트를 진행했습니다.

- 이전에, MachbaseDB와 SSH연결을 해야한다(깃허브 참고 : https://github.com/DevelopIsHobby/CCCR_TUX/wiki/%5BTUX%5D-4.-Machbase-Installation)
```
create tag table if not exists DHT_EXAMPLE (
    name VARCHAR(20) PRIMARY KEY, 
    time DATETIME BASETIME, 
    value DOUBLE SUMMARIZED
);
```

```
vim dht_example_test.py
```

```
import time
import datetime
from adafruit_dht import adafruit_dht
import requests
import json

# Initialize GPIO
DATA_GPIO = "GPIO1A4"
dhtDevice = adafruit_dht.DHT11(DATA_GPIO)

hostname = '192.168.1.40'
port = 5654  # WebUI 포트로 지정

def set_db_http_query(request_data, timeout_sec: int = 10):
    try:
        post_res = requests.post(
            f"http://{hostname}:{port}/db/query",
            data=f"q={request_data.replace(';', '')}",
            headers={'Content-Type': 'application/x-www-form-urlencoded'},
            timeout=timeout_sec
        )
        reason = json.loads(post_res.content).get('reason', '')

        if post_res.status_code == 200:
            print("A row is inserted")
            return 0
        elif post_res.status_code == 500:
            if any(err_code in reason for err_code in ["MACH-ERR 2233", "MACH-ERR 2055", "MACH-ERR 2026", "MACH-ERR 2025", "MACH-ERR 2024"]):
                print(f"DB Query Failed, Query Drop, {reason}: {request_data}")
                return 1
            print(f"DB Query Failed, {reason}: {request_data}")
    except Exception as e:
        print(f"DB Query Error: {e}")
    return 2

def get_data_insert_query(table_name: str, name: str, timestamp: str, value: any):
    return f"""insert into {table_name} (name, time, value) values("{name}", "{timestamp}", {value});"""

if __name__ == "__main__":
    while True:
        try:
            # 온도 및 습도 값을 읽어옴
            temperature_c = dhtDevice.temperature
            humidity = dhtDevice.humidity

            if temperature_c is not None and humidity is not None:
                temperature_f = temperature_c * (9 / 5) + 32
                now = datetime.datetime.now()
                formatted_now = now.strftime("%Y-%m-%d %H:%M:%S")
                print(
                    "[{}] 온도: {:.1f} F / {:.1f} C    습도: {}% ".format(
                        formatted_now, temperature_f, temperature_c, humidity
                    )
                )
                # 올바른 순서로 쿼리 생성
                temp_query = get_data_insert_query('DHT_EXAMPLE', 'temperature', formatted_now, temperature_c)
                humidity_query = get_data_insert_query('DHT_EXAMPLE', 'humidity', formatted_now, humidity)

                set_db_http_query(temp_query)
                set_db_http_query(humidity_query)

                # 5초마다 실행
                time.sleep(5)

        except RuntimeError as error:
            continue
        except Exception as error:
            dhtDevice.exit()
            raise error

```

![image](https://github.com/user-attachments/assets/6840a8ad-5464-4b4e-b3a7-60928a7b1b04)

- 데이터 전송

![image](https://github.com/user-attachments/assets/a9bc787f-1d12-4328-9ff9-730ff57800cd)

- 마크베이스 대시보드 확인