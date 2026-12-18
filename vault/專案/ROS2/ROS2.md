# ROS2
## ROS2介紹
### 摘要
ROS2 (Robot Operating System 2) 是一套建立在 DDS (Data Distribution Service) 工業標準上的分散式中繼軟體架構。其設計目標是為機器人開發提供標準化的硬體抽象化、通訊協定、開發工具以及高階演算法庫，解決現代機器人系統對於實時性 (Real-time)、安全性及跨平台協同的需求。


### 系統層次結構 (System Layers)
ROS2 的強大之處在於其多層次的抽象化設計，使開發者能從繁瑣的底層傳輸中解放：

* 應用層 (User Application Layer)：開發者撰寫的 C++ 或 Python 節點（Nodes）
* 客戶端庫 (RCL - ROS Client Libraries)：提供標準 API，如 rclcpp 或 rclpy，確保不同語言開發的節點具備相同的行為模式
* 中繼軟體抽象層 (RMW - ROS Middleware Interface)：將底層通訊邏輯抽象化，使 ROS 2 能夠在不修改應用層程式碼的情況下，抽換不同的 DDS 供應商（如 FastDDS, CycloneDDS）
* 通訊層 (DDS Layer)：負責實際的資料序列化、發現機制（Discovery）與點對點傳輸。

### 分散式通訊原語 (Communication Primitives)
ROS 2 的節點間通訊基於「去中心化」模型，主要透過以下三種原語實現數據交換：

1. Topics：資料流的異步廣播
模式：多對多 (Many-to-Many) 的 發佈/訂閱 (Pub/Sub)
    特性：無狀態性 (Stateless) 與 強即時性。發佈者不需確認訂閱者是否存在
    應用：高頻率的感測器數據流（LaserScan, IMU, Odometry）

2. Services：同步的請求與回應
    模式：一對一 (One-to-One) 的 請求/回應 (Req/Rep)。
    特性：同步阻塞 (Blocking)。發起請求的節點會等待回傳結果。
    應用：低頻率的狀態切換、參數讀取、觸發式任務。

3. Actions：可追蹤的長時程任務
模式：基於 Topic 與 Service 封裝的 目標/回饋/結果 (Goal/Feedback/Result) 機制
特性：非同步且具備回饋。支援任務搶佔 (Preemption) 與中途取消
應用：複雜導航任務、機械臂路徑規劃

### 核心組件與空間管理
1. TF2 變換系統 (Transform Tree)
在多感測器融合系統中，TF2 負責維護機器人各物理部件間的空間關係。它透過動態與靜態的座標變換（Transform），計算不同座標系間的 齊次轉換矩陣，解決「感測器看到的物體在全域地圖中何處」的核心問題。

2. QoS (Quality of Service) 服務品質設定
ROS 2 引入了 QoS 策略，允許開發者針對不同場景調整通訊品質：
    * Reliability：可設定為「可靠傳輸 (Reliable)」或「盡力而為 (Best Effort)」。
    * Durability：控制新加入的訂閱者是否能接收到過往的訊息（Transient Local）。
    * History：設定緩存深度，防止因運算延遲導致的數據丟失。

### TF機器人座標管理系統


<br/>

## 安裝方法
1. 設置編碼格式 (Locales)
確保系統使用正確的語系編碼，以避免安裝或執行時顯示語言錯誤。

    ```Bash
    sudo apt update && sudo apt install locales
    sudo locale-gen en_US en_US.UTF-8
    sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
    export LANG=en_US.UTF-8
    ```
2. 增加軟體來源 (Sources)
讓系統知道去哪裡下載 ROS 2 的安裝包，並配置安全金鑰以開啟下載權限。

    ```Bash
    # 安裝必要工具
    sudo apt install software-properties-common
    sudo add-apt-repository universe
    sudo apt update && sudo apt install curl -y

    # 下載並添加 ROS 2 官方金鑰
    sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

    # 將 ROS 2 軟體源位址加入 APT 清單
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
    ```

3. 安裝 ROS 2
更新軟體清單後，安裝桌面完整版（Desktop版）。

    ```Bash
    sudo apt update
    sudo apt upgrade
    sudo apt install ros-jazzy-desktop
    ```

4. 設置環境變數
為了讓每個新開啟的終端機都能識別 ROS 2 指令，需將環境變數寫入設定檔。

    ```Bash
    # 讓目前的終端機生效
    source /opt/ros/jazzy/setup.bash

    # 將指令寫入 .bashrc，確保以後自動載入
    echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
    ```

5. 測試
第一個終端機：啟動 Talker（發行者），這個節點會不斷地對外廣播訊息。
    ```Bash
    ros2 run demo_nodes_cpp talker
    ```
    第二個終端機：啟動 Listener（接收者），開啟另一個新的終端視窗，執行接收節點：
    ```Bash
    ros2 run demo_nodes_py listener
    ```
    如果終端機1輸出`[talker]: Publishing: 'Hello World: 1'`，終端機2輸出`[listener]: I heard: [Hello World: 1]`，表示ROS2安裝成功