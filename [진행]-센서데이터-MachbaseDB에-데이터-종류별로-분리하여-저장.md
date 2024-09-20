## 온/습도
```
CREATE TABLE temperature_humidity_data (
    name VARCHAR(50) NOT NULL,
    time DATETIME NOT NULL,
    value DOUBLE NOT NULL
);
```

- `vim temperature_humidity.py`

```
import time
import datetime
import adafruit_dht
import requests
import json
import board

# DHT11 센서 초기화
pin = board.D2
dhtDevice = adafruit_dht.DHT11(pin)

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
                temp_query = get_data_insert_query('temperature_humidity_data', 'temperature', formatted_now, temperature_c)
                humidity_query = get_data_insert_query('temperature_humidity_data', 'humidity', formatted_now, humidity)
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

![image](https://github.com/user-attachments/assets/01ca2ac6-e2e9-46a1-9085-d3190b1248e9)
![image](https://github.com/user-attachments/assets/6cf7d201-6155-4b33-a44b-6ecd84197ea6)

## 미세먼지/초미세먼지
```
CREATE TABLE dust_sensor_data (
    name VARCHAR(50) NOT NULL,
    time DATETIME NOT NULL,
    value DOUBLE NOT NULL
);
```

- `vim dust.py`

```
import time
import datetime
import requests
import json
import serial
import struct

# PMS7003 센서 초기화
USB0 = '/dev/ttyUSB0'
Speed = 9600
ser = serial.Serial(USB0, Speed, timeout=1)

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
            # PMS7003 미세먼지 측정
            ser.flushInput()
            buffer = ser.read(1024)

            if dust.protocol_chk(buffer):
                now = datetime.datetime.now()
                formatted_now = now.strftime("%Y-%m-%d %H:%M:%S")
                print("PMS7003 DATA read success")
                dust_data = dust.print_serial(buffer)
                for key, value in dust_data.items():
                    query = get_data_insert_query('dust_sensor_data', key, formatted_now, value)
                    set_db_http_query(query)
            else:
                print("PMS7003 DATA read fail...")

            # 5초마다 실행
            time.sleep(5)

        except Exception as error:
            ser.close()
            raise error

```

![image](https://github.com/user-attachments/assets/7cc5621a-ff7c-4543-879c-8aa2f995f5b5)
![image](https://github.com/user-attachments/assets/ee397f04-6195-44d2-ab28-a561049d328a)


## CO2
```
CREATE TABLE co2_data (
    name VARCHAR(50) NOT NULL,
    time DATETIME NOT NULL,
    value DOUBLE NOT NULL
);
```

- `vim co2.py`

```
import subprocess
import time
import datetime
import requests
import json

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

# MH-Z19 센서 CO2 데이터 수집 및 반환
def get_co2_data():
    try:
        result = subprocess.run(
            ["sudo", "python3", "-m", "mh_z19"],
            capture_output=True,
            text=True,
            check=True
        )
        co2_data = json.loads(result.stdout.strip())
        return co2_data.get('co2', None)
    except subprocess.CalledProcessError as e:
        print(f"An error occurred while running the MH-Z19 command: {e}")
        return None

# 메인 루프
if __name__ == "__main__":
    while True:
        try:
            # MH-Z19 CO2 측정
            co2_level = get_co2_data()
            if co2_level is not None:
                now = datetime.datetime.now()
                formatted_now = now.strftime("%Y-%m-%d %H:%M:%S")
                print(f"CO2 level: {co2_level} ppm")
                co2_query = get_data_insert_query('co2_data', 'CO2', formatted_now, co2_level)
                set_db_http_query(co2_query)

            # 5초마다 실행
            time.sleep(5)

        except Exception as error:
            raise error
```

![image](https://github.com/user-attachments/assets/9cca39b1-1a9d-48d8-bb4e-6186a8ac1558)
![image](https://github.com/user-attachments/assets/4e0987e2-32ae-470c-aeef-06d4a44f79b1)

- 각 데이터를 로그테이블로 저장하였으므로, 스프링부트에서 가져올 때 테이블만 다르게 해서 가져오면 된다.