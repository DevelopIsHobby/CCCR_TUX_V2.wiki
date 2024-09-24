여기에서 이어집니다.

https://github.com/DevelopIsHobby/CCCR_TUX/wiki/%5BTUX%5D-9.-Machbase-and-JDBC-drivcer-connect-for-3rd%E2%80%90party

위의 위키문서대로 진행하면, 현재 JDBC연결이 되는 것 까진 확인했다.

이제 인텔리제이에서 JDBC 연결을 해야한다.

1. Machbase SDK를 인텔리제이 디렉토리 안에 압축해제한다.

![image](https://github.com/user-attachments/assets/02c008df-663d-41e2-b95f-7e1a1e2273a8)

![image](https://github.com/user-attachments/assets/4edc2da8-2082-4eb3-ad41-d87d93ded2c0)
- machbase.jar 파일 확인

2. Gradle에 machbase.jar 모듈 추가
```
...생략...
# 실제 machbase.jar 파일이 있는 경로 입력
implementation files('/home/minseok/Documents/최종 프로젝트/chattest/machbase/lib/machbase.jar')
}
```

3. MachbaseJDBC 클래스 작성
```
package com.chattest.repository;

import com.chattest.dto.ConditionDTO;
import org.springframework.stereotype.Repository;

import java.sql.*;
import java.util.Properties;
# 여기서 import해야 연결이 이루어진다.
import com.machbase.jdbc.*;

@Repository
public class MachbaseJDBC {
    public Connection connect() {
        Connection conn = null;
        try {
            String sURL = "jdbc:machbase://192.168.1.112:31824/machbasedb";
            Properties sProps = new Properties();
            sProps.put("user", "sys");
            sProps.put("password", "manager");

            Class.forName("com.machbase.jdbc.MachDriver");
            conn = DriverManager.getConnection(sURL, sProps);
        } catch (ClassNotFoundException ex) {
            System.err.println("Exception : unable to load mach jdbc driver class");
        } catch (SQLException e) {
            System.err.println("Exception : " + e.getMessage());
        }
        return conn;
    }

    public ConditionDTO getAirConditionData() {
        ConditionDTO data = new ConditionDTO();
        String query = "SELECT TIME, TEMP, HUMIDITY, MINI_DUST, SUPER_MINI_DUST, CO2 FROM air_condition_data limit 1";

        try (Connection conn = connect(); Statement stmt = conn.createStatement(); ResultSet rs = stmt.executeQuery(query)) {
            while (rs.next()) {
                data.setTime(rs.getString("TIME"));
                data.setTemp(rs.getFloat("TEMP"));
                data.setHumidity(rs.getFloat("HUMIDITY"));
                data.setMiniDust(rs.getFloat("MINI_DUST"));
                data.setSuperMiniDust(rs.getFloat("SUPER_MINI_DUST"));
                data.setCo2(rs.getFloat("CO2"));
            }
            System.out.println("data = " + data);
        } catch (SQLException e) {
            System.err.println("Exception : " + e.getMessage());
        }
        return data;
    }
}
```

4. 컨트롤러 작성
```
@Log4j2
@Controller
@RequestMapping("/condition")
@RequiredArgsConstructor
public class ConditionController {
    private final MachbaseJDBC machbaseJDBC;

    @GetMapping("/data")
    @ResponseBody
    public ConditionDTO getData() {
        log.info("condition Controller....");
    return machbaseJDBC.getAirConditionData();
    }
}
```

5. 리액트 앱에서 데이터 가져오기
```
 const [sensorData, setSensorData] = useState(null);

  // 센서데이터 가져오기
    const fetchSensorData = () => {
      axios.get('/condition/data')
          .then(response => {
              setSensorData(response.data);
              console.log("센서데이터 : " + response.data);
          })
          .catch(error => {
              console.log("Error fetching sensor data", error);
          })
    }

        <div className="sensor">
          <Button text={"센서데이터"} type={"SENSOR"} onClick={fetchSensorData}/>
        </div>

```

![image](https://github.com/user-attachments/assets/f9698e11-4c3e-4d24-b6c0-f55047634f95)
