엑세스랩에서 제공하는 라즈베리파이가 아닌, CCCR에서 구매해준 라즈베리파이와 센서를 이용하였다.

![image](https://github.com/user-attachments/assets/a3c97298-0056-4b26-a236-55bf1651dc8b)

참고 : https://blog.naver.com/elepartsblog/221347040698

![image](https://github.com/user-attachments/assets/d0880653-e3b5-48d1-81f0-d2a8917b121e)

- 온습도

```
import time
import board
import adafruit_dht

# 데이터 핀 3번을 사용면, GPIO2로 설정
pin = board.D2
dhtDevice = adafruit_dht.DHT11(pin)

while True:
    try:
        # 온도 및 습도 값을 읽어옴
        temperature_c = dhtDevice.temperature
        temperature_f = temperature_c * (9 / 5) + 32
        humidity = dhtDevice.humidity
        print(
            "온도: {:.1f} F / {:.1f} C    습도: {}% ".format(
                temperature_f, temperature_c, humidity
            )
        )
    except RuntimeError as error:
        # 오류 발생 시 계속 진행
        print(error.args[0])
        time.sleep(2.0)
        continue
    except Exception as error:
        # 예기치 않은 오류 시 종료
        dhtDevice.exit()
        raise error
    time.sleep(2.0)
```

![image](https://github.com/user-attachments/assets/1545d8d7-45bb-4857-9a82-5a9f1f2fea8d)
- 미세먼지
- 코드는 위의 블로그 참고

## MachbaseDB로 데이터 전송
1. 온/습도 데이터 전송
- 데이터 전송을 하기 위해서는, 라즈베리파이에 VPN 설정을 먼저 진행해야한다.
```
vim dht_machbase.py
```

```
import time
import datetime
import adafruit_dht
import requests
import json
import board

# Initialize GPIO
#DATA_GPIO = "GPIO2"
#dhtDevice = adafruit_dht.DHT11(DATA_GPIO)
pin = board.D2
dhtDevice = adafruit_dht.DHT11(pin)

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

![image](https://github.com/user-attachments/assets/eb8c3515-b28a-46f6-9648-af42251000ef)

![image](https://github.com/user-attachments/assets/a2bb6d3b-90fc-4f63-a31f-a9e19accbbe6) 
- DB에 온도 23, 습도 44가 저장됨

2. 미세먼지와 통합

```
vim data.py
```

```
import time
import datetime
import adafruit_dht
import requests
import json
import board
import serial
import struct

# DHT11 센서 초기화
pin = board.D2
dhtDevice = adafruit_dht.DHT11(pin)

# PMS7003 센서 초기화
USB0 = '/dev/ttyUSB0'
UART = '/dev/ttyAMA0'
SERIAL_PORT = USB0
Speed = 9600

ser = serial.Serial(SERIAL_PORT, Speed, timeout=1)

# PMS7003 클래스 정의
class PMS7003(object):
    PMS_7003_PROTOCOL_SIZE = 32
    HEADER_HIGH = 0
    HEADER_LOW = 1
    FRAME_LENGTH = 2
    DUST_PM1_0_CF1 = 3
    DUST_PM2_5_CF1 = 4
    DUST_PM10_0_CF1 = 5
    DUST_PM1_0_ATM = 6
    DUST_PM2_5_ATM = 7
    DUST_PM10_0_ATM = 8
    DUST_AIR_0_3 = 9
    DUST_AIR_0_5 = 10
    DUST_AIR_1_0 = 11
    DUST_AIR_2_5 = 12
    DUST_AIR_5_0 = 13
    DUST_AIR_10_0 = 14
    RESERVEDF = 15
    RESERVEDB = 16
    CHECKSUM = 17

    def header_chk(self, buffer):
        return buffer[self.HEADER_HIGH] == 66 and buffer[self.HEADER_LOW] == 77

    def chksum_cal(self, buffer):
        buffer = buffer[0:self.PMS_7003_PROTOCOL_SIZE]
        chksum_data = struct.unpack('!30BH', buffer)
        chksum = 0
        for i in range(30):
            chksum += chksum_data[i]
        return chksum

    def chksum_chk(self, buffer):
        return self.chksum_cal(buffer) == struct.unpack('!H', buffer[30:self.PMS_7003_PROTOCOL_SIZE])[0]

    def protocol_size_chk(self, buffer):
        return self.PMS_7003_PROTOCOL_SIZE <= len(buffer)

    def protocol_chk(self, buffer):
        return self.protocol_size_chk(buffer) and self.header_chk(buffer) and self.chksum_chk(buffer)

    def unpack_data(self, buffer):
        buffer = buffer[0:self.PMS_7003_PROTOCOL_SIZE]
        return struct.unpack('!2B13H2BH', buffer)

    def print_serial(self, buffer):
        data = self.unpack_data(buffer)
        return {
            "PM1.0_CF1": data[self.DUST_PM1_0_CF1],
            "PM2.5_CF1": data[self.DUST_PM2_5_CF1],
            "PM10.0_CF1": data[self.DUST_PM10_0_CF1],
            "PM1.0_ATM": data[self.DUST_PM1_0_ATM],
            "PM2.5_ATM": data[self.DUST_PM2_5_ATM],
            "PM10.0_ATM": data[self.DUST_PM10_0_ATM],
        }

# DB 전송 함수
hostname = '192.168.1.40'
port = 5654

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

# 메인 루프
if __name__ == "__main__":
    dust = PMS7003()

    while True:
        try:
            # DHT11 온도 및 습도 측정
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

                # 온도 및 습도 DB 저장
                temp_query = get_data_insert_query('DHT_EXAMPLE', 'temperature', formatted_now, temperature_c)
                humidity_query = get_data_insert_query('DHT_EXAMPLE', 'humidity', formatted_now, humidity)
                set_db_http_query(temp_query)
                set_db_http_query(humidity_query)

            # PMS7003 미세먼지 측정
            ser.flushInput()
            buffer = ser.read(1024)

            if dust.protocol_chk(buffer):
                print("PMS7003 DATA read success")
                dust_data = dust.print_serial(buffer)
                for key, value in dust_data.items():
                    query = get_data_insert_query('DHT_EXAMPLE', key, formatted_now, value)
                    set_db_http_query(query)
            else:
                print("PMS7003 DATA read fail...")

            # 5초마다 실행
            time.sleep(5)

        except RuntimeError as error:
            continue
        except Exception as error:
            dhtDevice.exit()
            ser.close()
            raise error

```
![image](https://github.com/user-attachments/assets/94783543-7289-41ed-b963-fe60feb53963)


![image](https://github.com/user-attachments/assets/de361ede-a43b-4a4d-a70b-0c04cc72dd8d)

- ATM : 실제 대기 환경 -> 실외에서 모니터링할 때 참고
- CF1 : 표준 조건 -> 실내에서 모니터링할 때 참고
- 1.0 / 2.5 / 10 : 지름(um)
- 10um 이하부터 미세먼지, 2.5um 이하는 초미세먼지
- value가 0 또는 4인 것 -> 1세제곱미터당 먼지의 질량