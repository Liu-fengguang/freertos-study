# FreeRTOS 学习

i.MX6ULL 上的 FreeRTOS 学习笔记与实验。

## 学习大纲

### 第一部分：RTOS 基础与移植

- [ ] RTOS 概述：裸机 vs RTOS，为什么要操作系统
- [ ] FreeRTOS 简介：特点、开源协议、版本选择
- [ ] FreeRTOS 源码结构：目录树、关键文件
- [ ] FreeRTOS 移植：i.MX6ULL 平台移植流程
- [ ] 第一个 FreeRTOS 任务：创建、运行、调度

### 第二部分：任务管理

- [ ] 任务概念：任务函数、任务句柄、任务优先级
- [ ] 任务状态：就绪、运行、阻塞、挂起
- [ ] 任务创建 API：xTaskCreate、xTaskCreateStatic
- [ ] 任务删除与挂起：vTaskDelete、vTaskSuspend、vTaskResume
- [ ] 空闲任务与定时器任务
- [ ] 任务栈：栈大小设置、栈溢出检测

### 第三部分：内核调度

- [ ] 调度器原理：抢占式、时间片轮转、协作式
- [ ] 优先级调度：高优先级抢占低优先级
- [ ] 临界区与挂起调度器：taskENTER_CRITICAL
- [ ] PendSV 与 SysTick：上下文切换的硬件基础

### 第四部分：任务间通信

- [ ] 队列：xQueueCreate、xQueueSend、xQueueReceive
- [ ] 信号量：二值、计数、互斥（优先级反转问题）
- [ ] 事件组：xEventGroupSetBits、等待事件
- [ ] 任务通知：TaskNotify 快速轻量通信
- [ ] 流/消息缓冲

### 第五部分：内存管理

- [ ] 内存分配方案：heap_1 ~ heap_5
- [ ] 静态创建 vs 动态创建
- [ ] 内存泄漏排查

### 第六部分：中断管理

- [ ] 中断优先级：FreeRTOS 中断配置
- [ ] 中断安全 API：FromISR 后缀函数
- [ ] 延迟中断处理：二值信号量同步

### 第七部分：软件定时器与低功耗

- [ ] 软件定时器：创建、回调、周期/单次
- [ ] Tickless 低功耗模式

### 第八部分：综合实验

- [ ] LED 任务实验
- [ ] 按键 + 队列实验
- [ ] 蜂鸣器 PWM 任务
- [ ] 串口任务 + 中断接收
- [ ] 多任务综合工程（BSP 结构 + FreeRTOS）

## 环境

| 项目 | 配置 |
|------|------|
| 芯片 | i.MX6ULL |
| 开发板 | 正点原子 ALPHA |
| 交叉编译器 | arm-linux-gnueabihf- |
| FreeRTOS 版本 | V10.x（按教程实际使用） |
