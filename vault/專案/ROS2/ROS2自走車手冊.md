# ROS2自走車手冊
## 一、專案總覽
### 1-1 介紹
開發一個基於ROS2的自走車專案，透過安裝在自走車上的感測器，實現室內環境的自動化巡邏與安全監測

**目標** 
1. 自主巡邏： 掃描環境並建立地圖，利用建立完成的地圖，實現穩定的自主導航與避障
2. 視覺偵測： 搭載鏡頭模組，實現即時目標物識別

### 1-2 硬體設備
* 主控端 : Raspberry Pi 5 8GB
* 底層控制端 : ESP32-WROOM32U
* 馬達驅動板 : HW-039
* 馬達 : JGB37-520 DC12V 110RPM
* IMU : MPU6050+GY521
* LCD : ST7789V 2.0"
* Lidar : RPLidar A1M8

[硬體詳細介紹](vault/專案/ROS2/硬體詳細介紹.md)

### 1-3 作業系統/模擬環境
* Ubuntu 24.04LTS
* ROS2 Jazzy

[ROS2介紹](vault/專案/ROS2/ROS2.md)

<br/>

## 二、系統架構
### 2-1 電源架構
<img src="images\電源架構圖.png" alt="" style="width: 80%; height: auto;">

* 採用動力與控制分離供電，並於動力部分加裝緊急開關，當車輛失控時，只切斷動力部分，減少對控制板的傷害

### 2-2 系統架構
<img src="images\系統架構圖.png" alt="" style="width: 80%; height: auto;">

本研究之行動機器人系統採用雙層式控制架構，將高運算負載之演算法與低延遲之硬體驅動分離，以確保系統的穩定性與即時響應

1. 主控端運算層：Raspberry Pi 5 (運算邏輯中心)
主控端負責執行複雜的環境感知與決策任務：

    * 環境感知與建圖： 透過 `/rplidar_node` 獲取 RPLIDAR A1M8 之二維掃描數據，並利用 `/slam_toolbox` 進行同步定位與地圖建構（SLAM）
    * 導航與路徑規劃： `/nav2_controller` 接收全局地圖與雷達資訊，計算最優運動軌跡，並發佈 `/cmd_vel` 速度指令控制車底移動
    * 序列通訊橋接： 透過`esp32_bridge`作為訊息中轉站。該節點將 ROS2 的控制指令轉譯為自定義串列協定傳往 ESP32，並將底層回饋的原始編碼器（Encoder）與慣性測量單元（IMU）數據封裝為標準的 `/odom` 及 `/imu_data` 訊息

2. 底層控制層：ESP32
底層控制層負責即時性硬體操作與感測器原始數據採集：

    * 底盤運動執行： 接收來自主控端的轉速指令，透過 PWM 訊號控制 HW-039 驅動模組，帶動 JGB37-520 直流馬達。系統透過馬達編碼器之脈衝訊號進行轉速回饋，確保位移精度
    * 感測器數據預處理： 整合 MPU6050 六軸感測器，於 ESP32 端先行完成零偏（Bias）校正與靜止消噪處理。此 IMU 數據鏈路設計之核心目的在於提供穩定的角速度觀測值，用以修正 SLAM 在掃描匹配（Scan Matching）過程中的旋轉偏差，提升建圖之精確度
    * 監控螢幕： 透過 4-wire SPI 驅動 ST7789V LCD，即時呈現系統狀態與感測器數值，提供開發階段之硬體診斷機制

3. 數據通訊與座標變換 (Communication & TF)
兩層級間透過全雙工 UART 進行非同步通訊。系統藉由發佈 `/tf` 維護從 map、odom 到 base_link 之動態座標變換。此架構確保了物理層的運動回饋與演算法層的空間表示在時序上的高度同步


<br/>

## 三、模擬測試
### 3-1 設計過程
1. **虛擬機配置 (VMware Workstation)**
    作業系統：Ubuntu 24.04 LTS
    資源配置：4GB RAM 與 4 個 CPU 核心、勾選Accelerate 3D graphics選項

2. **ROS2 安裝**
版本：ROS 2 Jazzy Jalisco
安裝類型：選擇ros-jazzy-desktop完整版
    * 安裝過程請至[ROS2安裝過程](vault/專案/ROS2/ROS2.md)

3. **開發工作空間 (Workspace) 建立**
建立專案資料夾並進行初始化：
    ```
    # 建立工作資料夾
    mkdir -p ~/dev_ws/src
    cd ~/dev_ws
    rosdep install --from-paths src --ignores-src -r -y
    
    # 讓系統產生必要資料夾項目
    sudo apt install python3-colcon-ros
    cd ~/dev_ws
    colcon build
    
    #設置環境變數
    echo "source ~/dev_ws/install/setup.bash" >> ~/.bashrc
    
    # 建立功能套件
    cd ~/dev_ws/src
    ros2 pkg create --build-type ament_python car
    ```
4. **更新功能套件`package.xml`和`setup.py`並編譯**
    ```
    #編譯所有套件
    cd ~/dev_ws
    colcon build
    
    # 編譯指定功能套件
    # 安裝colcon擴充功能
    sudo apt install python3-colcon-common-extensions
    
    #編譯單一功能套件
    cd ~/dev_ws
    colcon build --package-select car #只編譯功能套件
    colcon build --packages-up-to car #編譯功能套件及相關相依
    
    #清除編譯歷史
    cd ~/dev_ws
    rm -rf install/ build/ log/
    ```

5. **建立節點檔案**
    在`/src/car/car`資料夾中建立節點程式，以下是開發流程
    * 程式設計界面初始化
    * 建立節點並初始化
    * 實現節點功能
    * 銷毀節點並關閉介面 

    寫完後要在`setup.py`中更新節點的入口，這裡建立了一個motor_bridge的節點，並告訴setup.py要執行main函式
    ```python
    entry_points={
        'console_scripts': [
            'motor_bridge = car.motor_bridge:main',
        ],
    },
    ```

6. **編譯並執行節點**
    ```bash
    #編譯
    cd ~/dev_ws
    colcon build
    
    #執行
    ros2 run car esp32_bridge
    ```
    可以觀察節點的資訊
    ```
    ros2 node list                  # 查看節點列表
    ros2 node info <node_name>      # 查看節點資訊
    ros2 run rqt_graph rqt_graph    # 利用圖像化顯示node與topic的關係
    ```
    
7. **建立launch檔**
建立launch檔，以後要開啟機器人模擬時，只需輸入一行啟動指令，即可開啟所有需要的功能，不用每次開啟都輸入很多指令至終端機中，簡化執行流程
    * 建立car.launch.py在launch資料夾下，同時setup.py中也要設定檔案位置
        ```python
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py'))
        ```
    * 模擬的launch檔內的流程為
        1. 解析 Robot Xacro：將機器人模型檔案轉換為系統可讀取的 XML 格式。
        2. 解析 World Xacro：動態生成模擬環境地圖檔（SDF）。
        3. 環境變數配置：設定模型路徑與圖形加速，確保模擬器正常渲染。
        4. 啟動模擬器與通訊橋樑：開啟 Gazebo 並建立 ROS 2 雙向資料傳輸通道（Bridge）
        5. 延遲生成機器人：等到模擬環境穩定後載入模型，並同步啟動RViz2與EKF定位節點
    * 可以透過以下程式在終端機中執行launch
        ```bash
        ros2 launch car car.launch.py    # 執行launch程式
        ```
    
8. **Gazebo 模擬器與插件**
安裝 Gazebo(Harmonic/Sim)，此為 ROS2 Jazzy 官方建議版本，為了模擬現實生活中的機器人參數，與驗證程式是否符合預期，可以使用Gazebo模擬機器人並設立障礙物，同時Gazebo也會發布與真實機器人相同的topic，節省轉換時需要的時間
    ```
    # 安裝 Gazebo 模擬器
    sudo apt install ros-jazzy-ros-gz -y

    # 安裝 Gazebo 與 ROS 2 之間的通訊套件
    sudo apt install ros-jazzy-gazebo-ros-pkgs -y
    ```

9. **安裝Xacro解析套件**
用於解析與簡化機器人模型檔案（.xacro）
    ```bash
    # 安裝 Xacro (模型解析工具)
    sudo apt install ros-jazzy-xacro -y
    ```

10. **編寫URDF/Xacro**
    * 使用URDF/Xacro定義機器人幾何外型與輪徑，以及車體重量、輪子對地板的摩擦力等物理參數，並配置TF座標樹，精確設定底盤中心（base_link）至雷達（laser_frame）與IMU的空間偏移量。
    * 並整合 Gazebo 插件模擬 RPLIDAR A1M8的掃描特性與 10Hz 更新頻率，模擬現實車子的情形
    * URDF的檔案可以增加xacro工具，透過類似函數及變數的方式，可以簡化URDF的複雜程度，也可以加入STL檔案，將真實的3D物件匯入進模擬環境中
<img src="images\3.png" alt="" style="width: 40%; height: auto;">
    


11. **測試機器人各節點**
啟動ROS2的內建遙控進行測試，驗證Differential Drive是否正確訂閱`/cmd_vel`主題，確保後續在操作機器人上，能夠按照程式要求進行移動。
    ```
    ros2 run teleop_twist_keyboard teleop_twist_keyboard
    ```

1.  **測試Lidar有看到周圍環境**
於場景佈置障礙物，透過RViz2監控雷達回傳數據，當RViz2上有出現紅色雷達點，表示感測器資訊能正確回傳至機器人全局座標系。
<img src="images\2.png" alt="" style="width: 80%; height: auto;">

1.  **建立模擬地圖**
同樣透過URDF/Xacro編碼，建立機器人的模擬環境，讓機器人可以在自定義的環境中測試，並建立根據機器人回傳值回傳資訊給RVIZ


14. **下載slam-toolbox**
Slam-toolbox用於同步或非同步建圖
    ```
    # 安裝 Slam-toolbox (建圖)
    sudo apt install ros-jazzy-slam-toolbox -y
    
    # 安裝EKF
    sudo apt install ros-jazzy-robot-localization
    ```


15. **開啟Slam建立地圖**
```ros2 launch slam_toolbox online_async_launch.py```
執行Slam-toolbox建圖，機器人移動時，演算法結合雷達數據及IMU(透過EKF融合)進行掃描匹配以修正里程計誤差，觀察機器人轉向時地圖特徵是否與空間保持一致，確保定位與建圖過程穩定，完成建立地圖後會長的像圖片這樣呈現灰色狀態
<img src="images\1.png" alt="" style="width: 60%; height: auto;">

16. **儲存地圖**
使用以下指令儲存建圖成果，將地圖輸出為 .yaml 與 .pgm 檔案，提供給導航系統路徑搜尋
```ros2 run nav2_map_server map_saver_cli -f ~/my_patrol_map```

17. **安裝導航套件**
Navigation 2 (Nav2)：負責路徑規劃與避障功能。
    ```
    # 安裝 Navigation 2 (導航)
    sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup -y
    ```

18. **啟動自動導航nav2**
設定目標點 (Goal Pose)，測試機器人在模擬環境中避障與路徑規劃的能力，透過調整膨脹半徑等參數，優化機器人在狹窄路徑中的通行效率與安全性


### 3-2 TF樹
可在終端機中，輸入`ros2 run tf2_tools view_frame`，5秒後會在資料夾中生成目前TF樹，可用於檢查topic是否有斷裂
<img src="images\TF.png" alt="" style="width: 100%; height: auto;">

### 3-3 程式連結
[github程式連結](https://github.com/andy3162584/ROS2_robot_simulation.git)

<br/>

## 四、實際製作    
### 4-1 車體結構
<img src="images\0C06F000-1109-4792-95A8-85FBAC364C69.jpg" alt="" style="width: 60%; height: auto;">

本專案之機器人車體採用模組化與高擴展性的設計理念，確保系統運作時的物理穩定性與後續升級空間。

1. **主支撐架構**
採用2020鋁擠型材作為整體框架支撐，構建出 $30 \times 40 \times 25$ (cm) 的立體車架，利用鋁擠型材特有的滑軌設計，可隨時根據測試需求調整感測器的安裝位置，具備極高的硬體擴展彈性。
1. **底盤與動力配置**
於車架底部安裝四組JGB37-520直流減速馬達，動力系統與重型組件皆配置於車架底層，使重心下移，有效提升機器人在轉向與高速行駛時的穩定性。
1. **內部配置**
內部安置Raspberry Pi 5主控板、ESP32控制電路及馬達驅動模組，搭載高容量鋰電池組，提供系統長時間運行所需的電力。
1. **感知系統與外部防護**
頂部配置RPLIDAR A1M8雷射雷達，置於最高點以確保 $360^\circ$ 掃描場域無任何物理遮擋，達成全方位環境感知。
1. **外部封裝**
車體四周與頂部採用白色壓克力板進行封裝，保護內部核心電路免受碰撞、灰塵及異物影響，壓克力材質使整體外觀簡潔統一，呈現產品的完整。

<br/>

### 4-2 整合板電路圖

<br/>

### 4-3 實驗過程
1. 透過raspberry Pi OS安裝Ubuntu24.04 LTS在SD card上
[Raspberry Pi OS官方網站](https://downloads.raspberrypi.com/raspios_arm64/images/raspios_arm64-2026-04-14/2026-04-13-raspios-trixie-arm64.img.xz)

2. **開啟遠端桌面功能**
第一次開啟時，可以透過SSH或是HDMI進入樹梅派設定，進入到setting -> system -> remote Desktop -> remote login -> 開啟並設定帳號密碼


3. 透過指令`ip a`觀看樹梅派的ip位置，並於電腦的遠端桌面連線輸入ip，連線後輸入樹梅派設定的帳號密碼，即可進入ubuntu鎖定畫面
<img src="images\upload_96342cd8f321ccfc133d035efac47c4c.jpg" alt="" style="width: 60%; height: auto;">

4. **ROS2 安裝**
版本：ROS 2 Jazzy Jalisco
安裝類型：選擇ros-jazzy-desktop完整版
    * 安裝過程請至[ROS2補充](vault/專案/ROS2/ROS2.md)

5. **開發工作空間 (Workspace) 建立**
建立專案資料夾並進行初始化：
    ```
    # 建立工作資料夾
    mkdir -p ~/dev_ws/src
    cd ~/dev_ws
    rosdep install --from-paths src --ignores-src -r -y
    
    # 讓系統產生必要資料夾項目
    sudo apt install python3-colcon-ros
    cd ~/dev_ws
    colcon build
    
    #設置環境變數
    echo "source ~/dev_ws/install/setup.bash" >> ~/.bashrc
    
    # 建立功能套件
    cd ~/dev_ws/src
    ros2 pkg create --build-type ament_python car
    ```
    
6. **更新功能套件`package.xml`和`setup.py`並編譯**
    ```
    #編譯所有套件
    cd ~/dev_ws
    colcon build
    
    # 編譯指定功能套件
    # 安裝colcon擴充功能
    sudo apt install python3-colcon-common-extensions
    
    #編譯單一功能套件
    cd ~/dev_ws
    colcon build --package-select car #只編譯功能套件
    colcon build --packages-up-to car #編譯功能套件及相關相依
    
    #清除編譯歷史
    cd ~/dev_ws
    rm -rf install/ build/ log/
    ```

7. **編寫ESP32的程式架構**
包含螢幕畫面、馬達控制、編碼器讀取、IMU讀取、與樹莓派UART的傳輸格式等功能，並逐一測試功能正常

8. **建立節點檔案**
    * 在`/src/car/car`資料夾中建立節點程式，以下是開發流程
        1. 程式設計界面初始化
        2. 建立節點並初始化
        3. 實現節點功能
        4. 銷毀節點並關閉介面
    * 節點檔案
        1. esp32_bridge : 透過UART與esp32溝通，並發布`motor_pos`、`imu_data`，同時接收`cmd_vel`的資料回傳給esp32
        2. odom_pub : 接收`motor_pos`、`imu_data`的資料，並發布`odom`
        3. tf_pub : 將廣播tf的功能從odom中分離，主要是為了後續串接EKF可以快速更改TF的發布者
    * 寫完後要在`setup.py`中更新節點的入口，這裡建立了一個esp32_bridge的節點，並告訴setup.py要執行main函式
    ```python
    entry_points={
        'console_scripts': [
            'esp32_bridge = car.esp32_bridge:main',
            'odom_pub = car.odom_pub:main',
            'tf_pub = car.tf_pub:main',
        ],
    },
    ```

9. **編譯並執行節點**
    ```bash
    #編譯
    cd ~/dev_ws
    colcon build
    
    #執行
    ros2 run car esp32_bridge
    ```
    可以觀察節點的資訊
    ```
    ros2 node list                  # 查看節點列表
    ros2 node info <node_name>      # 查看節點資訊
    ros2 run rqt_graph rqt_graph    # 利用圖像化顯示node與topic的關係
    ```
    
10. **安裝RPLidar套件**
    ```bash
    cd ~/robot_ws/src
    # 複製官方倉庫
    git clone https://github.com/Slamtec/sllidar_ros2.git

    # 回到根目錄編譯
    cd ~/robot_ws
    colcon build --symlink-install --packages-select sllidar_ros2

    # 刷新環境
    source install/setup.bash
    
    # 加入群組
    sudo usermod -a -G dialout $USER

    # 賦予裝置讀寫權限
    sudo chmod 666 /dev/ttyUSB0
     ```
     
11. **環境感知與雷達數據校驗**
    * 在現實場域佈置障礙物，透過 RViz2 遠端監控雷達回傳之數據點，確認 RViz2 上顯示的紅色雷達點雲能精確對應現實環境中的牆壁與障礙物位置，且雷達數據能正確轉換至機器人全局座標系。
     
12. **導航與建圖套件**
    Slam-toolbox：用於同步或非同步建圖。
    Navigation 2 (Nav2)：負責路徑規劃與避障功能。
    Xacro：用於解析與簡化機器人模型檔案（.xacro）。
    ```
    # 安裝 Slam-toolbox (建圖)
    sudo apt install ros-jazzy-slam-toolbox -y

    # 安裝 Navigation 2 (導航)
    sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup -y

    # 安裝 Xacro (模型解析工具)
    sudo apt install ros-jazzy-xacro -y
    ```
    
13. **建立launch檔**
建立launch檔，以後要開啟機器人模擬時，只需輸入一行啟動指令，即可開啟所有需要的功能，不用每次開啟都輸入很多指令至終端機中，簡化執行流程
    * 建立car.launch.py在launch資料夾下，同時setup.py中也要設定檔案位置
        ```python
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py'))
        ```
    * 模擬的launch檔內的流程為
        1. 解析 Robot Xacro：將機器人模型檔案轉換為系統可讀取的 XML 格式。
        2. 解析 World Xacro：動態生成模擬環境地圖檔（SDF）。
        3. 環境變數配置：設定模型路徑與圖形加速，確保模擬器正常渲染。
        4. 啟動模擬器與通訊橋樑：開啟 Gazebo 並建立 ROS 2 雙向資料傳輸通道（Bridge）
        5. 延遲生成機器人：等到模擬環境穩定後載入模型，並同步啟動RViz2與EKF定位節點
    * launch檔案
        1. `rsp.launch.py` : 開啟URDF的車體架構模擬檔
        2. `hardware.launch.py` : 啟動rsp、啟動雷達、開啟節點與EKF
        3. `slam.launch.py` : 啟動hardware、啟動slam建圖與RVIZ
        4. `nav2.launch.py` : 啟動hardware、啟動nav2與RVIZ
    * 可以透過以下程式在終端機中執行launch
        ```bash
        ros2 launch car hardware.launch.py    # 執行launch程式
        ```

14. **執行 SLAM 同步定位與建圖**
    ```Bash
    ros2 launch car slam.launch.py
    ```
    * 手動遙控機器人在場域內緩慢移動。Slam-toolbox 演算法將結合現實雷達數據經過IMU資訊進行掃描匹配，並觀察機器人旋轉時，地圖特徵是否發生重疊或飄移，確保建圖過程穩定，產出之灰色地圖應與實體空間幾何特徵吻合。
    * 可以透過改變yaml的參數檔，調整IMU、編碼器、雷達掃描的權重及更新頻率等，使地圖繪製出來更加準確，可以很明顯從底下兩張圖看出，左側為未調整參數前，右側為調整參數後，可以發現地圖的掃描過程變精準了
    <img src="images\SLAM1.png" alt="" style="width: 60%; height: auto;">
    <img src="images\SLAM2.png" alt="" style="width: 60%; height: auto;">

    * 目前透過以下幾個規則可以有效的將地圖調整好
        1. 透過調整 Variance Penalty（誤差懲罰項），在直走時增加對里程計位移的信任
        2. 而在轉彎時，因考慮輪胎打滑的因素，調高角度懲罰值，強迫系統以 IMU 數據與 Scan Matching 作為姿態修正的主要來源
        3. 提升地圖更新速度，並降低車子移動速度
        4. 加入回環檢測，會自動重新調整走過位置的地圖
        5. 將雷達掃描數據（Scan Matching）的權重設為最高，強制系統以環境特徵對齊地圖
    * 如果加入EKF(卡爾曼濾波)，他會將IMU與odom的資料整合後取代TF，對比直接改變slam-toolbox的參數檔，在IMU的權重上會比slam-toolbox還要高，因此具有更高的建圖能力，且會讓地圖變得更穩定

15. **地圖資料儲存**
    * 當場域掃描完整且閉環（Loop Closure）成功後，使用以下指令將成果儲存，生成的 .yaml 與 .pgm 檔案將作為導航系統進行全局路徑搜尋的基礎底圖。

    ```Bash
    ros2 run nav2_map_server map_saver_cli -f ~/my_real_map
    ```
    
16. **開啟slam導航**
    ```bash
    ros2 launch car nav2.launch.py
    ```

### 4-4 實際成果
* 整合板電路
<img src="images\IMG_7131_0.jpg" alt="" style="width: 60%; height: auto;">
<img src="images\IMG_7133_0.jpg" alt="" style="width: 60%; height: auto;">


### 4-5 程式連結
[github程式連結](https://github.com/andy3162584/ROS2_robot.git)


<br/>

## 五、結論與未來展望
### 5-1 結論
本專題深入實踐了將 ROS 2 (Jazzy) 佈署於 Raspberry Pi 5 運算平台的自主移動機器人架構。開發流程之核心在於「功能解耦」與「嵌入式效能優化」：透過模組化設計，將雷達驅動、TF 座標變換定義與導航演算法獨立拆分，確保在調整硬體參數或物理座標偏置時，不影響核心邏輯運算，大幅提升了單機調試的效率。此外，在 Ubuntu 24.04 環境下，針對底層感測數據與高層軟體運算的協作進行優化，捨棄過於沈重的通訊套件，改採自定義通訊架構以降低 CPU 負擔。此設計使系統在無外部電腦輔助運算的條件下，仍能充分發揮 Pi 5 的效能，確保 SLAM 建圖與路徑規劃任務在複雜環境下的穩定性與擴展性。

### 5-2 未來展望
本次開發經驗不僅強化了筆者在嵌入式機器人領域之軟硬體整合能力，更對系統架構設計中之模組化與高容錯通訊機制有了深刻體悟。展望未來，計畫持續發揮 ROS 2 之分散式通訊優勢，將現有架構水平擴展至多元化感測模組與異質無人設備之協作系統（如 UAV-UGV 空地協同作業）。透過建構具備高度彈性與跨平台通訊能力之機器人網路，期許能將此技術應用於災害搜救等複雜環境中，藉由多維度之資訊同步與群體協同，克服傳統搜救方式之侷限，為急難救助領域提供更具效率且精準之自動化解決方案。

<br/>

## 狀況記錄
[研發狀況記錄](vault/專案/ROS2/研發狀況記錄.md)

<br/>

## 除錯指令
```bash
# 查看所有活動節點
ros2 node list

# 檢查話題數據
ros2 topic echo /odom
ros2 topic echo /imu/data_raw

# 確認話題頻率
ros2 topic hz /scan

# 圖形化查看 TF 樹
ros2 run tf2_tools view_frames

# 檢查特定坐標轉換
ros2 run tf2_ros tf2_echo base_link laser_frame

# 確認序列埠裝置
ls -l /dev/ttyUSB*

# 權限排除
sudo usermod -a -G dialout $USER

# 直接讀取原始數據
screen /dev/ttyUSB0 115200

# 啟動 Rviz2
ros2 run rviz2 rviz2
```

<br/>

## 參考資料
1.	Roumeliotis, S. I., & Bekey, G. A. (2002). Distributed multirobot localization. IEEE Transactions on Robotics and Automation, 18(5), 781–795. https://doi.org/10.1109/TRA.2002.803461
2.	Raspberry pi ltd. (2023). Raspberry Pi Documentation. Raspberry Pi Documentation. https://www.raspberrypi.com/documentation/
3.	Sestiano. (2024). ubuntu-guide-24.04.02-lts [GitHub repository]. https://github.com/Sestiano/ubuntu-guide-24.04.02-lts.git
4.	Haward79. (2021, September 14). Day2 - 樹莓派碰上 Ubuntu. IT邦幫忙. https://ithelp.ithome.com.tw/m/articles/10263585
5.	Kuo, C. Y. (n.d.). ROS2 筆記. https://ros2.tw/
6.	上海思嵐科技有限公司 (2020, October 15)。《思嵐科技開發者文檔：RPLIDAR A 系列》。思嵐科技官方網站。https://www.slamtec.com/cn/Support#rplidar-a-series
7.	胡春旭、李喬龍（2025）。了解物理世界的 AI：搶先了解 ROS2 智慧機器人 OS 開發（初版）。深智數位股份有限公司。
8.	Golucky_sir. (2022, September 20). URDF語法. IT邦幫忙. https://ithelp.ithome.com.tw/articles/10291410
9.	Open Robotics. (2026). ROS 2 Documentation: Jazzy documentation. Retrieved from https://docs.ros.org/en/jazzy/index.html
10.	Macenski, S. (2026). slam_toolbox [Computer software]. GitHub. https://github.com/SteveMacenski/slam_toolbox
11.	Macenski, S., & Jambrecic, I. (2021). SLAM Toolbox: SLAM for the dynamic world. Journal of Open Source Software, 6(61), 2783. https://doi.org/10.21105/joss.02783
12.	Raspberry Pi Ltd. (2023, October). *Raspberry Pi 5 product brief*. https://pip-assets.raspberrypi.com/categories/892-raspberry-pi-5/documents/RP-008348-DS-6-raspberry-pi-5-product-brief.pdf?disposition=inline
13. 樂鑫科技. (2025). *ESP32-WROOM-32D & ESP32-WROOM-32U 技術規格書* (版本 2.6). https://documentation.espressif.com/esp32-wroom-32d_esp32-wroom-32u_datasheet_cn.pdf
14. 台灣物聯科技. (n.d.). *InvenSense GY-521 MPU6050 6DOF 陀螺儀+加速度模組（附排針）*. https://www.taiwaniot.com.tw/product/invensense-gy-521-mpu6050-mpu-6050-6dof-%E9%99%80%E8%9E%BA%E5%84%80%E5%8A%A0%E9%80%9F%E5%BA%A6%E6%A8%A1%E7%B5%84%EF%BC%88%E9%99%84%E6%8E%92%E9%87%9D%EF%BC%89/?srsltid=AfmBOop7pSrdX2g2QTIMXoDlIItov6HZs367x7OhT5L7GwaxmSEes_IJ
15. Waveshare. (n.d.). *2inch LCD module user manual*. Waveshare Wiki. https://www.waveshare.com/wiki/2inch_LCD_Module
16. Stack Exchange Inc. (2026). Robotics Stack Exchange. https://robotics.stackexchange.com/
17. Sestiano. (2026). ubuntu-guide-24.04.02-lts [Computer software]. GitHub. https://github.com/Sestiano/ubuntu-guide-24.04.02-lts
18. 機器人玩家. (2025, December 3). ROS2 Nav2 流程介紹. Medium. https://medium.com/@tonytsai225/ros2-nav2-%E6%B5%81%E7%A8%8B%E4%BB%8B%E7%B4%B9-0f498d34f78b
19. Open Robotics. (n.d.). Open Robotics Discourse. https://discourse.openrobotics.org/






