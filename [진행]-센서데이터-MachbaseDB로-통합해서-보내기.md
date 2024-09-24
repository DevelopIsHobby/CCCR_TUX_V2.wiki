일일히 테이블 별로 데이터를 나누어서 전송하면, 백엔드에서 데이터를 가져오기 번거롭기 때문에 한번에 가져온다.

먼저 라즈베리파이와 MachbaseDB의 ssh 통신을 설정(참고 : https://github.com/DevelopIsHobby/CCCR_TUX/wiki/%5BTUX%5D-4.-Machbase-Installation)

```
# MachbaseDB에 테이블을 생성해야함
create table air_condition_data ( time varchar(50), temp float, humidity float, mini_dust float, super_mini_dust float, co2 float);
```


```
vim final_dht_machbase.py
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
        dust_mini = data[self.DUST_AIR_10_0] + data[self.DUST_AIR_5_0]
        super_mini_dust = (data[self.DUST_AIR_2_5] + data[self.DUST_AIR_1_0] +
                       data[self.DUST_AIR_0_5] + data[self.DUST_AIR_0_3])
        return {
                "dust_mini": dust_mini,
                "super_mini_dust": super_mini_dust,
                "PM1.0_ATM": data[self.DUST_PM1_0_ATM],
                "PM2.5_ATM": data[self.DUST_PM2_5_ATM],
                "PM10.0_ATM": data[self.DUST_PM10_0_ATM],
        }
# DB 전송 함수
hostname = '192.168.1.112'
port = 31122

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

def get_data_insert_query_v2(table_name: str, timestamp: str, temperature: float, humidity: float, mini_dust: float, super_mini_dust: float, co2: float):
    return f"""
    INSERT INTO {table_name} (time, temp, humidity, mini_dust, super_mini_dust, co2)
    VALUES ("{timestamp}", {temperature}, {humidity}, {mini_dust}, {super_mini_dust}, {co2});
    """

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

if __name__ == "__main__":
    dust = PMS7003()

    while True:
        try:
            # DHT11 온도 및 습도 측정
            temperature_c = dhtDevice.temperature
            humidity = dhtDevice.humidity

            # PMS7003 미세먼지 측정
            ser.flushInput()
            buffer = ser.read(1024)

            mini_dust = 0
            super_mini_dust = 0

            if dust.protocol_chk(buffer):
                print("PMS7003 DATA read success")
                dust_data = dust.print_serial(buffer)  # 데이터를 성공적으로 읽었을 때 dust_data를 할당
               
                mini_dust = dust_data["dust_mini"]
                super_mini_dust = dust_data["super_mini_dust"]
                

            else:
                print("PMS7003 DATA read fail...")

            # MH-Z19 CO2 측정
            co2_level = get_co2_data()

            if temperature_c is not None and humidity is not None and co2_level is not None:
                now = datetime.datetime.now()
                formatted_now = now.strftime("%Y-%m-%d %H:%M:%S")

                # 모든 데이터를 한 번에 DB에 저장
                query = get_data_insert_query_v2('air_condition_data', formatted_now, temperature_c, humidity, mini_dust, super_mini_dust, co2_level)
                set_db_http_query(query)

            # 5초마다 실행
            time.sleep(5)

        except RuntimeError as error:
            continue
        except Exception as error:
            dhtDevice.exit()
            ser.close()
            raise error

```

```
python3 final_dht_machabse.py
```

![image](https://github.com/user-attachments/assets/57079982-a5ba-4b31-9cdf-518391b2426f)

![image](https://github.com/user-attachments/assets/2ed196f7-19e1-4dd7-a2cb-e43a4ebb9ba6)
- mini_dust : 0.1um당 10um, 5um 이하의 입자 수
- super_mini : 0.1um당 2.5um, 1um, 0.5um, 0.3um 입자 수