## 什麼是 Connected Platform, Application, Product


#### SESIP方法論文件 v1.2 (GP_FST_070) 原文定義：

**Connected Platform:** <br>
Combination of hardware and software that provides a runtime environment for a Connected Application. A Connected Platform implements security features and makes security services available to the Connected Application.

**Connected Application:** <br>
Software developed by an IoT vendor, implementing an IoT end-user use case based on the underlying Connected Platform.

**Connected Product:** <br>
Combination of a Connected Platform and a Connected Application that a product vendor puts on the market.


#### 我的理解：
與傳統IoT生態系的元件不太一樣，SESIP的名詞定義聚焦在單一裝置元件，直接以實務上會遇到的產品來拆解，此處用智慧門鎖爲參考：

**Connected Platform -> 底層安全平台/基礎設施：** <br>
作為通用軟硬體基底，負責提供如：密碼學運算、安全啟動、安全儲存等資安功能。 <br>
主要元件包含：
- 硬體層（Hardware）
	如：MCU / SoC 、Crypto Engine、Secure Element、實體防篡改感測器、 RAM。
- 底層韌體（Immutable Firmware / Bootloader）
	如：Immutable ROM Code、Secure Boot、TrustZone。
- 作業系統與通訊協定堆疊（OS & Base SW）
	如：RTOS、Drivers、TLS/MQTT Library。

**Connected Application -> 應用程式/業務邏輯層：** <br>
由設備製造商開發，運行在 Platform 之上。應用程式層決定這台裝置“是什麼產品”，以及如何與外部系統互動。 <br>
主要元件包含：
- 應用層韌體（Application Firmware）
	負責執行特定任務。在連網門鎖中：處理指紋辨識比對邏輯、控制馬達開鎖、管理一次性密碼（OTP）生成的程式碼。
- 業務憑證與金鑰（Application Assets） 
	品牌商燒錄進去的裝置專屬憑證（Device Certificate）、連接特定雲端（如 AWS IoT）的業務金鑰。

**Connected Product -> 產品 / 完整終端設備** <br>
「Platform + Application」組合後的最終實體成品。 <br>
主要元件包含：
- 上述已認證的 **Platform** **＋** 品牌商寫好的 **Application** **＋** 外殼與周邊構造。

#### 實務上與多數情況下，SESIP主要的測試對象為 Platform，位於交界的API則視送測廠商的TOE怎麼界定邊界。
