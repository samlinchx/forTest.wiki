目前 NXP 架構 第一層 是由以下組成:

```
sources(.repo)
    |_meta-*(A.git)
    |       |_ recipse-*/(.conf、.bb、.bbappend、.bbclass 和 files )
    |       |_ recipse-*/(.conf、.bb、.bbappend、.bbclass 和 files )
    |       |_ conf/
    |_ca-setup-release.sh
```

***

而其中ca-setup-release.sh檔案內,目前設計是由  
META_FSL_BSP_RELEASE="${CWD}/sources/meta-imx/meta-bsp" 做基底  
進入docker設定環境變數  

>- <font color="red">$MACHINE=v3m4 DISTRO=ctos . ca-setup-release.sh -b build</font>

***

而其中 **meta-*(meta-castles)** 由一個 git 管理，  
主要管理 .conf、.bb、.bbappend 和 .bbclass

1. conf/layer.conf 將會執行以下的 ``recipes-*/*/*.bb  和 recipes-*/*/*.bbappend"``內容如下:(要追加尋找執行什麼就這裡追加)
```
# We have a packages directory, add to BBFILES
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"
```

2. .bb 檔案是在抓去下一個檔案來源程式(個人定義,抓去現階段沒有支援的檔案)  
```
例如:(個人battery gague ic : rt9426a 就沒列入kernel driver 內)
一般會是使用**git方式**抓取遠端庫，而目前開發階段通常可以使用file方式先做，擺放架構如下:
meta-*_
  |_ recipes-kernel/
     |_battery/
       |_kernel-module-rt9426a.bb
       |_files/
         |_Makefile
         |_rt942x_battery.c
         |_rt942x_battery.h

kernel-module-rt9426a.bb 重要參數

inherit module                  //<---- 繼承 driver 格式
SRC_URI = " \                   //<---- 使用 files/檔案名子，不然會抓不到
     file://rt942x_battery.c \  //      如果要改使用file://${WORKDIR}/xxxx/rt942x_battery.c , 下指令 devtool modify kernel-module-rt9426a
     file://rt942x_battery.h \  //      會當下檔案抓到\build\workspace\sources\底下的時候，會變成 \home\sam\NXP\.... 整個路徑都進去
     file://castDriverName.h \  //      最終在編譯階段會出錯,
     file://Makefile \          //      也嘗試修改"file://xxxx/rt942x_battery.c"結果出現 /xxxxx/rt942x_battery.c
     file://Kconfig \           //      最終在編譯階段會出錯,找不到Makefile
"
SRCREV = "${AUTOREV}"           //<---- 這代表會抓最新檔案,如果是 GIT 就是 commit 77b1axxx 哪個版本
S = "${WORKDIR}"                //<---- 這個可以刪除抓下來的檔案,但是有時候會失敗,不知道原因.
                                //      舉例 "SRC_URI = file://xxxx/rt942x_battery.c" + "S = "${WORKDIR}"/xxxx/ "
                                //      照理說在\build\workspace\sources\底下因該就會少掉 /xxxx/ 資料夾,才能成功找到Makefile(但最終失敗忘記原因)
EXTRA_OEMAKE += "CONFIG_BATTERY_RT9426A=m"  //<---- 這邊一進去後,最終會在機器看到/lib/modules/5.15.52+g637e68b7705f/extra/bq942x_battery.ko
                                            //      搭配device tree 開機就會跑起來

RPROVIDES:${PN} += "kernel-module-rt9426a"  //<---- "kernel-module-" 因為繼承 driver 格式必須要由這開頭才可以
```
3. .bbappend 目的是修改當下有的檔案
```
例如:(個人battery gague ic : rt9426a 就沒列入kernel driver tree內)
meta-imx
  |_meta-bsp
    |_ recipes-kernel/
       |_linux/
         |_linux-imx_%.bbappend           //<---- 將會指向要追加的 xxxx.patch
         |_linux-imx/
           |_0002-add-rt9426a-dtsi.patch
```

***

當有 driver 就可以製作so,而so是由.bb檔案所指git倉庫管理
```
例如 : 打以下指令將會執行 ctos.bb or kernel-module-rt9426a.bb 檔案
```
  
 >- $devtool modify ctos  
or  
 >- $devtool modify kernel-module-rt9426a
```
這時候將會將檔案複製到
build(.repo)
    |_ workspace
      |_ sources
        |_ ctos(B.git)  <---- 這層以下檔案
        |   |_ libraries
        |     |_ libcapmipc
        |     |_ libcauart
        |     |_ libctos
        |_ kernel-module-rt9426a(C.git)
           |_ XXXX

所以可以直接在ctos(B.git)做修改,再做出git diff xxxx.patch 提供審核commit.
```
最後下達build,檔案 workspace\sources\ctos\複製到 tmp 底下尋找 Makefile 編譯
>- $devtool build -d ctos  
>- $devtool build -d kernel-module-rt9426a  
```
build(.repo)
    |_ tmp
      |_ work
        |_ v3m4-poky-linux-gnueabi
          |_ 底下做編譯
```
最後將所有的檔案打包
>- $devtool build-image ca-image

產生\build\tmp\deploy\images\v3m4 , 此檔案複製到windows上,再放入uuu.exe檔案,準備燒入  
>- $uuu -b emmc_all .\u-boot-tagged.imx  .\ca-image-v3m4.wic.zst