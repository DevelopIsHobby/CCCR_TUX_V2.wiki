## CO2센서 추가
![image](https://github.com/user-attachments/assets/2d342763-91fd-401d-96f9-e0e1e108da16)

- 참고 : https://github.com/UedaTakeyuki/mh-z19

```
git clone https://github.com/UedaTakeyuki/mh-z19.git
./setup.sh 
sudo pip3 install mh_z19
pip3 install mh_z19
sudo python3 -m mh_z19 
```

![image](https://github.com/user-attachments/assets/a3359fa7-94b2-48e9-910a-c32841decf58)
- 단위는 ppm이다.

```
vim data_co2.py
```

```
import subprocess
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

            # MH-Z19 CO2 측정
            co2_level = get_co2_data()
            if co2_level is not None:
                print(f"CO2 level: {co2_level} ppm")
                co2_query = get_data_insert_query('DHT_EXAMPLE', 'CO2', formatted_now, co2_level)
                set_db_http_query(co2_query)

            # 5초마다 실행
            time.sleep(5)

        except RuntimeError as error:
            continue
        except Exception as error:
            dhtDevice.exit()
            ser.close()
            raise error
```


![image](https://github.com/user-attachments/assets/ef374276-1de7-4532-8be9-767e3cfae4cb)
- `python3 data_co2.py

![image](https://github.com/user-attachments/assets/4ccd8eed-223c-450b-bbc8-f4a5278aafca)
- co2 농도가 MachbaseDB에 저장됨