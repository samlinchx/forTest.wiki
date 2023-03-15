修改GPIO設定舉例I2C如下:

# 1. 找出自己使用的腳位,在上面電路圖會有PIN編號

![image](https://user-images.githubusercontent.com/63649670/225214866-1f7e4227-e5e9-4efb-b4a8-4bb690dde347.png)

# 2. 將在 IMX6ULIEC 檔案內(106頁),找到Ball Name

![image](https://user-images.githubusercontent.com/63649670/225215207-1c6c1c66-8996-4a2e-85c3-12cd419ddaad.png)

# 3. 知道Ball Name就可以在imx6ulrm_Processor Reference Manual檔案內找到一推訊息

## a. 腳位 GPIO4 IO20 ALT5

![image](https://user-images.githubusercontent.com/63649670/225215625-c5a68957-6420-46f4-a179-37f4d8399041.png)

## b. 程式代碼可以看到

![image](https://user-images.githubusercontent.com/63649670/225217084-caf19f70-32f5-4254-9aa1-3815daa3dd4a.png)

![image](https://user-images.githubusercontent.com/63649670/225217314-53b79f26-58f5-4be0-a16f-ca5205d70df9.png)

# 4. 設定參數 <mux_reg, conf_reg, input_reg, mux_mode, input_val>
所以 
mux_reg : 0x1e0 位子設定的參數是 mux_mode  : 3  
conf_reg : 0x046c 位子設定的參數是 0x4001b8b0  
input_reg : 0x05ac 位子設定的參數是 input_val : 0  
![image](https://user-images.githubusercontent.com/63649670/225216561-e4174ef7-76fb-483c-989d-bc982b701f16.png)

設定完畢原則上就可以動了!!
