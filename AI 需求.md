# 角色
嵌入式软件工程师

## 一、总体目标
开发一个**离线网页工具**，用于分析编译器生成的map文件，帮助工程师监控和优化嵌入式系统的Flash、RAM和堆栈使用情况。工具需在本地浏览器打开，无需网络连接。

---

## 二、核心技能要求
1.  **资源用量获取**：从map文件中提取Flash、RAM、堆栈的总使用量。
2.  **空间分析**：定位占用较大的段或符号，为代码优化提供依据。
3.  **堆栈安全分析**：通过分析程序调用深度、中断嵌套、启动序等，评估栈溢出风险。


## 三、网页功能设计要求

### 1. 文件上传
- 支持**拖拽**文件或**点击**选择文件上传。
- 上传区域需有明确提示，并显示已选文件名和大小。

### 2. 编译器格式选择
- 默认选择 **IAR EWARM**。
- 预留后续兼容其他编译器（如ARMCC、GCC）的选项。

### 3. 资源总结区域
- 展示**Flash、RAM、堆栈的总使用量**（单位：KB）。
- 显示**占整个芯片资源的百分比**。
- 对于map文件中无总量总结的情况，允许**用户手动输入**芯片总量或地址范围
  - 总量和栈单位为KB，地址数据格式为16进制，二者换行显示, 并显示在资源总结区域
  - 设置总量或者地址之后，会自动更新相应数据
  - 应用设置后，重新计算总结
- 支持根据 **Unused ranges** 自动计算剩余空间，并显示剩余量。
- 明确提示**是否栈溢出**（基于阈值或分析）。


### 4. 详细分析区域
- **Flash使用情况**：列出占用最大的段（如TOP6）其余折叠，包含段名、大小、占比。
- **RAM使用情况**：类似Flash，列出最大的段。
- **堆栈调用情况**：
  - 最大调用链深度（估算）
  - 中断嵌套额外开销（字节）
  - 启动序（cstart）预估使用量
  - 实际解析出的`.stack`段大小（若有）
  - 结合上述信息评估栈溢出风险。

### 5. section/Kind/type分析区域
- **梳理map文件中所有section/kind**，生成3个下拉选择列表。
- 用户选择特定段后，展示：
  - **section/kind信息总结**：总量，占flash/ram百分比。
  - **该section/kind内所有符号列表**: 起始地址、结束地址、总大小、段(section)、类型（kind）、所在文件
  - **段特殊声明**: 注意针对于段，存有有子级，子级也需要列举出来，默认折叠

### 6. 编译器map配置区域
- 展示默认解析关键词（如Flash/RAM种类关键词）。
- 允许用户根据实际项目修改配置（如调整关键词、地址范围等）。
- 该区域设计为**不常用功能**，可采用折叠/弹框模式以保持界面简洁。

### 7. 进度条
- 针对大文件分析，提供**进度条**，实时显示解析进度（0~100%），确保用户知晓工具运行状态。

### 8. 需求
- 需求总结存在网页，供用户后续参考。默认折叠

### 9. 帮助
- 根据需求和功能点，设计用户操作流程。默认折叠

## 四、IAR map文件解析要点

### 1. map文件关键区块
- **PLACEMENT SUMMARY**：包含段（section）的名称、种类（kind）、起始地址、大小。
- **MODULE SUMMARY**：模块统计信息。
- **ENTRY LIST**：符号列表，包含名称、地址、大小、对象文件。
- **HEAP SELECTION**：堆选择信息。
- **Unused ranges**：未使用的地址范围，用于计算剩余空间。


### 2. 总结区域
- 总结区域的flash/ram主要看 ENTRY LIST 区域, stack 主要看STACK USAGE
  - flash 总使用量: readonly  code memory + readonly  data memory
  - ram 总使用量: readwrite code memory + readwrite data memory
  - stack总使用量: STACK USAGE 的 Total Use 累加
- 整个资源通过 PLACEMENT SUMMARY 的 Unused ranges 反向计算出flash、ram 总量
- 常见是0地址开始为flash空间，0x20000000开始为ram空间，允许用户自行修改设置，更新后自动重新计算百分比

### 3. 详细分析区域
- 主要是分析 PLACEMENT SUMMARY 区域
- 根据section和kind 分别筛选flash、ram 数据，默认配置
  - flash 数据: section 为 .intvec, .text, .mcal_text, .rodata, Initializer bytes等， kind 为 ro code,const 等
  - ram 数据: section 为 .mcal_data, .data, .bss, .intvec, .mcal_bss等， kind 为 inited, uninit, rw data, rw code 等
- kind 数据:
  - flash: code
  - ram: data


### 4. 段信息
1. section/king主要是分析 PLACEMENT SUMMARY 区域
2. type 主要是分析ENTRY LIST 区域
   

### 5. map配置区域
  - flash 数据: section 为 .intvec, .text等， kind 为 ro code,const 等
  - ram 数据: section 为 .data, .bss等， kind 为 rw data, rw code 等

# 其他
1. IAR 具体资料请从网上查找，或者官网资料: EWARM_DebuggingGuide
2. iar 官网链接: https://mypages.iar.com/s/technical-articles?language=en_US
