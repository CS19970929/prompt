# git命令

# todo
c073 看门狗开启，会复位，具体多久不知道
030没有自动wake，目前的alarmA长期不知道靠谱不靠谱
lsi误差太大了

# prompt
- 把目录“E:\TODO\103 + 309 - 副本”的项目中的开机零电流校准移植到项目并简化，直接定位InitAFE1函数，越简单、稳定方便维护越好，
去掉不必要的逻辑，do_startup_zero是否必要？不需要运行过程中校准，每次开机校准即可

- 参考“E:\TODO\103 + 309 - 副本”项目的参数存储、通信读写逻辑，移植、重构到当前项目，注意两个项目mcu不一样，flash大小问题，最好能生成可移植模块，以后方便直接移植到旧项目，不使用eeprom存储了，全部替换成内部flash

- 完整梳理目前的低功耗休眠逻辑，新版架构使用rtc_sleep，不使用App_SleepDeal,将App_SleepDeal相关不使用的
旧休眠逻辑全部删除，然后完整梳理rtc_sleep逻辑，看是否有不合适、bug的地方，特别是rtc时钟、和周期休眠唤醒相关的
驱动，涉及到stm32 mcu底层配置的，全部需要参考C:\Users\Administrator\Downloads\STM32F0xx_StdPeriph_Lib_V1.5.0官方标准库和
例程一级stm32官方资料，不能凭空猜想
- 关于stm32f030c8t6的mcu的开发，涉及到mcu寄存器等等底层驱动的视线，全部需要参考本机的C:\Users\Administrator\Downloads\STM32F0xx_StdPeriph_Lib_V1.5.0官方标准库，
将这一点写入全局记忆以及本项目的agents.md文件。
- 梳理目前项目的时钟、外设、中断使用情况，并输出文档记录