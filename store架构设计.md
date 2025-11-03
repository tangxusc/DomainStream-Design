# Store架构设计

## 概述
Store是数据存储组件,负责数据的持久化存储、压缩、索引创建和查询服务。Store采用多segment存储架构,支持append、insert、delete、subscribe操作。

## 核心职责
1. **数据存储**: 持久化存储事件数据
2. **数据压缩**: 定期压缩合并segment,提高存储效率
3. **索引管理**: 为每个segment创建稀疏索引
4. **默克尔树生成**: 在压缩时为segment生成默克尔树,供monitor验证数据一致性
5. **数据查询**: 提供append、insert、delete、subscribe操作

## 架构组件

### 1. 存储引擎

#### Segment存储结构
- **大小限制**: 每个segment按照128MB存储
- **文件头**: 每个segment写入文件头,包含存储版本信息
- **命名规则**: segment名称为其中存储的第一个数据的EventId
- **类型**:
  - Data Segment: 存储实际数据(多个entry)
  - Link Segment: 存储指向data segment起始位置的指针

#### Entry结构
- 数据长度
- 删除标记
- CRC32校验
- 数据内容

#### SkipList索引
- **用途**: 快速定位segment
- **数据结构**: 跳表,按EventId倒序排列
- **初始化**: 启动时扫描所有datadir,提取文件名称存储到skiplist中
- **更新**: 压缩完成后替换skiplist中的节点

### 2. 数据操作

#### Append操作
- **功能**: 顺序追加数据
- **流程**:
  1. 根据EventId在跳表(倒序排列)中查询到segment
  2. 写入segment
  3. 返回eventId,crc32,offset
- **使用场景**: 新数据的顺序写入

#### Insert操作
- **功能**: 在已存在的segment中插入数据
- **流程**:
  1. 根据EventId查找已存在的segment
  2. 依次写入data-segment,link-segment
  3. 返回eventId,crc32,offset
- **示例**: 
  - data-segment{1,2,5},data-segment{10} 
  - insert 3: 写入data-segment{3},写入link-segment{指向5},写入跳表3

#### Delete操作
- **功能**: 逻辑删除数据
- **流程**:
  1. 根据eventId查找到segment
  2. 更改其删除标记
  3. 返回eventId
- **特点**: 逻辑删除,不立即物理删除数据

#### Subscribe操作
- **功能**: 订阅数据流
- **流程**:
  1. 根据订阅的表达式确定读取范围
  2. 先根据offset读取历史数据
  3. 然后再读取当前数据
- **特点**: 
  - 依次读取segment中entry
  - 跳过delete的entry
  - 校验crc不符合则打印告警

### 3. 压缩模块

#### 压缩策略
- **触发机制**: 每10分钟对segment进行一次压缩合并
- **参考**: 参照leveldb的压缩策略
- **流程**:
  1. 压缩时创建新的segment
  2. 合并多个segment的数据
  3. 压缩完成后替换skiplist中的节点
  4. 删除旧的segment文件
- **可用性**: 压缩期间保持append/insert/read/delete可用

#### 压缩流程
```
原segment1, segment2, segment3 -> 压缩 -> 新segment -> 替换skiplist -> 删除旧segment
```

### 4. 索引管理

#### 稀疏索引
- **数据结构**: store-segment-index.db
- **内容**: 为每个segment创建稀疏索引
- **刷盘策略**: 每5分钟刷盘一次
- **同步**: 同步刷盘offset

#### 索引更新
- 订阅所有segment,为每个segment维护索引
- 数据写入时更新索引
- 压缩时重建索引

### 5. 默克尔树生成

#### 生成时机
- 在压缩时为压缩后的segment创建默克尔树
- 文件格式: `默克尔树.mkdb`

#### 用途
- 供monitor读取验证数据一致性
- 用于反熵操作对比不同节点的数据

#### 存储位置
- 与segment文件同目录
- 文件名: `{segmentName}.mkdb`

### 6. 数据一致性

#### CRC校验
- 每个entry包含CRC32校验
- 读取时校验CRC
- 校验不符合则打印告警

#### 数据完整性
- 删除标记: 逻辑删除,保留数据用于恢复
- 链接segment: 维护数据的逻辑顺序

### 7. 启动流程

#### 初始化步骤
1. 扫描所有datadir
2. 提取文件名称
3. 存储到skiplist中倒序排列
4. 启动压缩goroutine
5. 订阅所有segment,创建索引

## 数据流

### 写入流程
```
Broker请求 -> Store路由 -> 查找segment -> 写入entry -> 更新索引 -> 返回结果
```

### 压缩流程
```
定时触发 -> 选择segment -> 创建新segment -> 合并数据 -> 生成默克尔树 -> 替换skiplist -> 删除旧segment
```

### 读取流程
```
订阅请求 -> 根据offset定位segment -> 读取entry -> 跳过删除 -> CRC校验 -> 返回数据
```

## 存储布局

```
datadir/
├── segment-{EventId1}.data
├── segment-{EventId1}.mkdb
├── segment-{EventId2}.data
├── segment-{EventId2}.mkdb
├── store-segment-index.db
└── ...
```

## 性能优化

### 写入优化
- SkipList快速定位segment
- 批量写入减少IO
- 异步索引更新

### 读取优化
- 稀疏索引快速定位数据
- 预读取机制
- SkipList优化查找

### 压缩优化
- 后台异步压缩
- 压缩期间不影响读写操作
- 增量压缩减少开销

## 容错机制

### 数据恢复
- 删除标记保留数据,支持恢复
- CRC校验检测数据损坏
- 索引损坏时重建

### 压缩保护
- 压缩创建新文件,成功后替换
- 压缩失败不影响原数据
- 支持压缩回滚

## 监控指标

- Segment数量
- Segment大小分布
- 压缩耗时
- 索引更新延迟
- CRC校验失败次数
- 存储空间使用率

