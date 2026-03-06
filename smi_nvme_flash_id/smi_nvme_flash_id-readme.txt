Утилита предназначена для получения информации о флеше в nvme ssd на контроллерах smi.
Проверена работоспособность на sm2263xt, sm2260, sm2262, sm2262en, sm2263en, sm2267.
Работает с дисками в rom mode.

Для работы необходимы определенные версии драйверов. Проверена работоспособность со следующими драйверами:
stornvme от Windows 10 (Standard NVM Express Controller)
intel nvme 3.2, 4.0
smi nvme 1.4 - http://vlo.name:3000/tmph/smi_nvme_drv.rar

Не поддерживаются:
microsoft stornvme от w7,w8
samsung 1.4,2.3,3.0
plextor 1.4
realtek 1.4
ofa nvme 1.2-1.5

При необходимости совместимый драйвер можно временно принудительно поставить на диск(точнее дисковый контроллер) других производителей, он возможны и несовместимости.

Так же возможно подключение через usb-pcie/nvme мост JMS583 (проверено с fw.205, для более старых возможно потребуется обновление)
и ASM2362/4 (для 2362 нужна прошивка 19xxxx).

Запускать с параметром - номером диска, например:
smi_nvme_flash_id 0
smi_nvme_flash_id 1y - для отключения "press any key" перед завершением

Если запустить без параметра - будет выведен список дисков и запрос.
---
SMI NVME SSD flash id v0.223a by Ochkin Vadim
 0: KingDian S280 240GB
 1: OCZ-VERTEX4
 2: NVMe    NE-120
Please select drive number:
---

Отчет выводится на экран и сохраняется в файл smi_nvme_flash_id.txt, который перезаписывается.
В smi_nvme_flash_id_smart.txt сохраняется стандартный nvme smart.
В smi_nvme_flash_id_ec.txt сохраняется поблочный список счетчиков стирания (erase count).

Пример отчета:
---
v0.223a
OS: 10.0 build 15063 
Drive   : 4(NVME)
Scsi    : 2
Driver  : W10
Model   : NE-120
Fw      : Q1205A0 
Size    : 114473 MB
LBA Size: 512
Controller :  [SM2263] bufferless
Bank00: 0x2c,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Micron 64L(B16A) TLC 256Gb/CE 256Gb/die
Bank01: 0x2c,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Micron 64L(B16A) TLC 256Gb/CE 256Gb/die
Bank02: 0x2c,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Micron 64L(B16A) TLC 256Gb/CE 256Gb/die
Bank03: 0x2c,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Micron 64L(B16A) TLC 256Gb/CE 256Gb/die
Channel: 4
CE     : 1
Plane  : 2
Die/Ce : 1
Ch map : 0x0F
CE map : 0x01
Inter. : 1
First Fblock  :    1
Total Fblock  :  504
Total Hblock  : 1789
Fblock Per Ce :  504
Fblock Per Die:  504
Original Spare Block Count :    40
Vendor Marked Bad Block    :     0
Bad Block From Pretest     :    17
---
v0.226a
OS: 10.0 build 15063 
Drive   : 3(NVME)
Scsi    : 1
Driver  : W10
Model   : INTEL SSDPEKKW128G8                     
Fw      : 004C    
Size    : 122104 MB
LBA Size: 512
AdminCmd: 0x00 0x01 0x02 0x04 0x05 0x06 0x08 0x09 0x0A 0x0C 0x10 0x11 0x14 0x80 0x81 0x82 0x84 0xC0 0xC1 0xC2 0xD1 0xD2 0xE0
I/O Cmd : 0x00 0x01 0x02 0x04 0x05 0x08 0x09
Controller : SM2262 [SM2262AA] 
FW revision: SVN00458
ROM version: 2262ROM:SVN00235
Bank00: 0x89,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Intel 64L(B16A) TLC 256Gb/CE 256Gb/die
Bank02: 0x89,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Intel 64L(B16A) TLC 256Gb/CE 256Gb/die
Bank05: 0x89,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Intel 64L(B16A) TLC 256Gb/CE 256Gb/die
Bank06: 0x89,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Intel 64L(B16A) TLC 256Gb/CE 256Gb/die
--- Experimental ---
FlashID : 0x89,0xa4,0x8,0x32,0xa1,0x0,0x0,0x0 - Intel 64L(B16A) TLC 256Gb/CE 256Gb/die
Channel               : 4
Ch map                : 0x65
CE map                : 0x01
First Fblock          : 2
Total Fblock          : 504
Bad Block From Pretest: 6
Start TLC/MLC Fblock  : 29
DRAM Info             : [0x5F 0xD0]
DRAM Size (*)         : 512
DRAM Bus, bit         : 32
DRAM Type             : LPDDR3
DRAM Vendor           : Nanya
(*) - Possible incorrect

SM2262 Telemetry data:
VERSION                                                  :                8
Re-allocated Sector Count (TLC/MLC)                      :                0
Re-allocated Sector Count (SLC)                          :                0
Power-on Hours Count                                     :               46
Uncorrectable Error Count (XOR Fail) (TLC/MLC)           :                0
Uncorrectable Error Count (XOR Fail) (SLC)               :                0
ECCUnc (Soft LDPC fail) (TLC/MLC)                        :                0
Soft LDPC correction event count (TLC/MLC)               :                0
TLC read retry fail (TLC/MLC)                            :                0
SLC read retry fail (SLC)                                :                0
Temperature                                              :               33
RE-allocated Sector Events                               :                0
Total LBAs Written                                       :                0
Total LBAs Read                                          :              527
PS3 Count                                                :                0
PS4 Count                                                :                0
L1.2 Count                                               :                0
TLC Available Spare Blocks (TLC/MLC)                     :               29
SLC Available Spare Blocks (SLC)                         :                7
WearRangeDelta (TLC/MLC)                                 :                0
WearRangeDelta (SLC)                                     :                0
High Temp                                                :               36
Low Temp                                                 :               27
Avg Temp                                                 :               31
Recent High                                              :               33
Recent Low                                               :               27
Auto Calibration FailCount                               :                0
SLC Nand Data Read (SLC)                                 :              896
TLC Nand Data Read (TLC/MLC)                             :           308416
Valid block counts                                       :               31
SLC NAND Writes (SLC)                                    :             2048
TLC NAND writes (TLC/MLC)                                :            20672
TLC Wearing Leveling Count (TLC/MLC)                     :                0
SLC Wearing Leveling Count (SLC)                         :                0
TLC NAND writes due to Wearing Leveling (TLC/MLC)        :                0
SLC NAND writes due to Wearing Leveling (SLC)            :                0
Current TLC spare super block (TLC/MLC)                  :              466
Current SLC spare super block (SLC)                      :               15
SLC to TLC defrag count                                  :                0
TLC Defrag count                                         :                0
SLC Defrag count                                         :                0
Read back fail count                                     :                0
TLC Program Fail (TLC/MLC)                               :                0
SLC Program Fail (SLC)                                   :                0
TLC Erase Fail (TLC/MLC)                                 :                0
SLC Erase Fail (SLC)                                     :                0
TLC Erase cycle average                                  :                0
TLC Erase cycle Max                                      :                2
TLC Erase cycle Min                                      :                0
SLC Erase cycle average                                  :                0
SLC Erase cycle Max                                      :                2
SLC Erase cycle Min                                      :                0
PS0 to PS1                                               :                0
PS1 to PS0                                               :                0
PS1 to PS2                                               :                0
PS2 to PS1                                               :                0
PS2 to PS Shut Down Entry                                :                0
PS Shut Down to PS2 Exit                                 :                0
Idle Sleep Count                                         :              598
L1 event count                                           :                2
ECRC event count                                         :                0
LCRC event count                                         :                0
SLC to TLC program page cnt during Idle                  :                0
SLC to TLC program page cnt durning host activity        :                0
DRAM One Bit Error                                       :                0
SRAM One Bit Error                                       :                0
E2E detect count                                         :                0
PS3.5 count                                              :                0
Throttling light count(transit to PS1 from PS0 and PS2)  :                0
Throttling heavy count(transit to PS2 from PS1)          :                0
Throttling light duration (sec)                          :                0
Throttling heavy duration (sec)                          :                0
Retry count (retry trig)                                 :                0
Soft Decode count (LDPC fail+pass)                       :                0
total manufacture bad count(unit : plane)                :               -1
Worst manufacture bad count(unit : plane)                :               -1
SLC Valid 4K count                                       :               -1
TLC Valid 4K count                                       :               -1
SLC system block writes(sector)                          :               -1
SLC writes due to read disturb(sector)                   :               -1
TLC writes due to read disturb(sector)                   :               -1
Max Open Block SSGS Count                                :               -1
Max Closed Block SSGS Count                              :               -1
L2P table paging count                                   :               -1
QLC open WL internal pre-read disabled                   :               -1
SLC Max CW error count with RR pass                      :               -1
TLC/QLC Max CW error count with RR pass                  :               -1
Total Erase Pool Block Count                             :               -1
DSLC blocks in link table                                :               -1
Max DSLC Erase Cycle Count                               :               -1
Avg DSLC Erase Cycle Count                               :               -1
DSLC NAND write(sector)                                  :               -1
DSLC NAND read(sector)                                   :               -1
DSLC to DSLC Defrag count                                :               -1
DSLC Program Fail                                        :               -1
DSLC Erase Fail                                          :               -1
DSLC Retired Blocks                                      :               -1
DSLC Allocated Size                                      :               -1
ReconditionQlcBlocks                                     :               -1
MinDSLCEraseCount                                        :               -1
MaxTotalEraseCount                                       :               -1
MinTotalEraseCount                                       :               -1
AvgTotalEraseCount                                       :               -1
MaxOpenSsgsCount                                         :               -1
MaxClosedSsgsCount                                       :               -1
SlcDummyWrites                                           :               -1
Qlc/Tlc DummyWrites                                      :               -1
DslcDummyWrites                                          :               -1
ReconditionMaxEraseCount                                 :               -1
DummyReads                                               :               -1
CoreDumpCount                                            :               -1
Unknown                                                  :               -1
NAND Writes in TLC after POH threshold is triggered      :                0
Unknown                                                  :               -1
Unknown                                                  :               -1
Unknown                                                  :               -1
Unknown                                                  :               -1
Max POH delta value (from all TLC super blocks)          :                0
Min POH delta value (from all TLC super blocks)          :                0
Ave POH delta value (from all TLC super blocks)          :                0
Unknown                                                  :               -1
Unknown                                                  :               -1
Unknown                                                  :               -1
Unknown                                                  :               -1
Unknown                                                  :               -1
WAI_TLC                                                  :                0
WAI_TLC2                                                 :                0
WAI_SLC                                                  :                0
TLCErase                                                 :                0
SLCErase                                                 :                0
DSLCErase                                                :                0
SectorPerBlock                                           :                0
MapCnt                                                   :                0
---