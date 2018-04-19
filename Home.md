Welcome to the nodis wiki!
# SaaS 平台 MQTT 通信协议

## 更新日志

| 时间        | 修订者  | 修订说明                               |
| --------- | ---- | ---------------------------------- |
| 2018.3.30 | 马姣   | H5 应用 MQTT 协议制定                    |
| 2018.4.11 | 谢国东  | MQTT 协议重新制定，修改所有 Topic 及相关 Payload |



## 1. 数据格

数据采用 TLV 的格式封装

| 名称     | 长度   | 字节序  | 备注                 |
| ------ | ---- | ---- | ------------------ |
| Type   | 1字节  | N/A  | 类型对应的索引值           |
| Length | 2字节  | 小端   | 数据长度，最大可表示65535个字节 |
| Value  | N字节  | 小端   | 数据内容               |



根据 T 表示的 `索引值` 不同，V 表示的数据类型也有所差异

|           | 索引值  | 占用字节数 (Byte) |            说明             |
| --------- | :--: | :----------: | :-----------------------: |
| Boolean   |  1   |      1       | 0x00 = false, 0x01 = true |
| Enum      |  2   |      1       | 每一个值表示一个对应的枚举值（0x00-0xFF） |
| Integer   |  3   |      4       |                           |
| Float     |  4   |      8       |                           |
| Buffer    |  5   |    <= 255    |                           |
| Exception |  6   |      8       |     每一位标识一个故障，最多表示64个     |
| String    |  7   |    <= 255    |         UTF-8 编码          |

## 2. SaaS MQTT 连接建立

#### 测试服务器地址 

> TCP: 172.19.3.186:26003
>
> WS: 172.19.3.186:26008/mqtt
>
> WSS: 172.19.3.186:26009/mqtt

#### Payload

**对于设备**

| 有效荷载              | Type   | Length | Value         | 说明                              |
| ----------------- | ------ | ------ | ------------- | ------------------------------- |
| Client Identifier | String | *      | 设备 SN         |                                 |
| Username          | String | *      | Connection ID | APP 通过 connection 接口创建 或者二维码中提供 |
| Password          | String | *      | Binding-Token |                                 |

**对于APP 或者 H5 应用**

| 有效荷载              | Type   | Length | Value         |
| ----------------- | ------ | ------ | ------------- |
| Client Identifier | String | *      | 用户 ID         |
| Username          | String | *      | Connection ID |
| Password          | String | *      | Accesss-Token |



## 3. PaaS Topics

### :product_id/:device_sn/sqdata `Device` `Publish`

**描述**: 用于设备上报数据

**Payload**:

`*byte 表示非SAAS平台通用TLV格式类型，而是原始二进制类型`

| 序列   | Type   | Length | Value              | 说明           |
| ---- | ------ | ------ | ------------------ | ------------ |
| 1    | *byte  | 1      | 0x02               | 设备信息         |
| 2    | *byte  | 2      | 序列3数据长度            | 高字节在前        |
| 3    | *byte  | *      | {”ds_id”:”${功能点}”} | 内容为 JSON 格式  |
| 4    | *byte  | 4      | 后续数据长度             | 高字节在前        |
| 5    | String | *      | 消息 Type            | 该消息类型，可用值见下表 |
| 6    | *      | *      | 消息体                | 结构根据 Type 变化 |

#### Types 及对应的 Payload

**will**: 设备离线消息

| 序列   | Type   | Length | Value           | 说明   |
| ---- | ------ | ------ | --------------- | ---- |
| 5    | String | *      | 'will'          | 遗嘱消息 |
| 6    | String | *      | 'disconnection' | 设备离线 |

**meta**: 设备信息上报消息

| 序列   | Type   | Length | Value          | 说明   |
| ---- | ------ | ------ | -------------- | ---- |
| 5    | String | *      | 'meta'         | 设备信息 |
| 6    | String | *      | MCU 固件版本       |      |
| 7    | String | *      | WIFI 模块型号      |      |
| 8    | String | *      | WIFI 模块 MAC 地址 |      |
| 9    | String | *      | WIFI 模块固件版本    |      |

**status**: 设备状态上报消息

| 序列   | Type   | Length | Value    | 说明   |
| ---- | ------ | ------ | -------- | ---- |
| 5    | String | *      | 'status' | 设备状态 |
| 6    | String | *      | 功能点名称    |      |
| 7    | *      | *      | 功能点值     |      |


### :product_id/:device_sn/creq/:command_id `Device` `Subscribe`

| 序列   | Type   | Length | Value   | 说明           |
| ---- | ------ | ------ | ------- | ------------ |
| 1    | String | *      | 命令 Type | 该命令类型，可用值见下表 |
| 2    | *      | *      | 命令体     | 结构根据 Type 变化 |

#### Types 及对应的 Payload

**system**: 设备绑定

| 序列   | Type   | Length | Value     | 说明   |
| ---- | ------ | ------ | --------- | ---- |
| 3    | String | *      | 'system'  | 系统命令 |
| 4    | String | *      | 'binding' | 设备绑定 |

**system**: 设备解绑

| 序列   | Type   | Length | Value       | 说明   |
| ---- | ------ | ------ | ----------- | ---- |
| 3    | String | *      | 'system'    | 系统命令 |
| 4    | String | *      | 'unbinding' | 设备解绑 |

**function**: 功能点下发

| 序列   | Type   | Length | Value      | 说明   |
| ---- | ------ | ------ | ---------- | ---- |
| 3    | String | *      | 'function' | 功能点  |
| 4    | String | *      | 功能点名称      |      |
| 5    | *      | *      | 功能点取值      |      |

### :product_id/:device_sn/crsp/:command_id `Device` `Publish`

| 序列   | Type    | Length | Value  | 说明   |
| ---- | ------- | ------ | ------ | ---- |
| 1    | Boolean | *      | 命令执行状态 |      |

## 4. SaaS Topics

#### `client/connections/:connection_id/devices` `APP` `Subscribe`

**描述**:  用于 APP 监听连接设备列表, 数据为 JSON 格式

**Payload**: 

| 属性                | 值      | 说明    |
| ----------------- | ------ | ----- |
| device.product_id | String | 产品 ID |
| device.device_id  | String | 设备 ID |

**example**:
```
[
	{"product_id": ${product_id}, "device_id": ${device_id}},
	{"product_id": ${product_id}, "device_id": ${device_id}}
]
```


#### `device/products/:product_id/devices/:device_sn/command` `Device` `Publish`

**描述**: 用于设备向 SAAS 请求 TOKEN, 数据为 TLV 格式

**Payload**:

| 序列   | Type   | Length | Value         | 说明   |
| ---- | ------ | ------ | ------------- | ---- |
| 1    | String | 5      | 'token'       | 命令类型 |
| 2    | String | *      | Connection ID |      |

#### `device/products/:product_id/devices/:device_sn/command_resp` `Device` `Subscribe`

**描述**: 用于 SAAS 向设备返回 TOKEN, 数据为 TLV 格式

| 序列   | Type   | Length | Value         |                        |
| ---- | ------ | ------ | ------------- | ---------------------- |
| 1    | String | 5      | 'token'       | 命令类型                   |
| 2    | String | *      | Connection ID |                        |
| 3    | String | *      | PaaS Token    | 连接 OneNET MQTT 的 TOKEN |

#### `client/products/:product_id/devices/:device_id/status` `Client` `Subscribe`

**描述**: 用于 client 监听设备状态, 数据为 JSON 格式

| 序列   | Type   | Length | Value | 说明   |
| ---- | ------ | ------ | ----- | ---- |
| 1    | String | *      | 功能点名称 |      |
| 2    | *      | *      | 功能点值  |      |

#### `client/products/:product_id/devices/:device_id/command` `Client` `Publish`

**描述**: 用于 client 下发命令, 数据为 JSON 格式

| 属性       | 值       | 说明    |
| -------- | ------- | ----- |
| task_id  | *UUID   | 任务 ID |
| function | *String | 功能点名称 |
| type     | *String | 功能点类型 |
| value    | *Any    | 功能点值  |

#### `client/products/:product_id/devices/:device_id/command_resp` `Client` `Publish`

**描述**: 用于 client 接受设备反馈, 数据为 JSON 格式

| 属性      | 值        | 说明    |
| ------- | -------- | ----- |
| task_id | *UUID    | 任务 ID |
| result  | *Boolean | 任务反馈  |

#### `device/products/:product_id/devices/:device_id/connection` `Client` `Subscribe`

**描述**: 用于 client 监听设备上下线, 数据为 JSON 格式

| 属性     | 值        | 说明      |
| ------ | -------- | ------- |
| status | *Boolean | 在线 \ 离线 |

#### `server/products/:product_id/devices/:device_id/exception` `Client` `Subscribe`

**描述**: 用于 SaaS 平台通知异常, 数据为 JSON 格式

| 属性      | 值       | 说明                                       |
| ------- | ------- | ---------------------------------------- |
| type    | *Enum   | 错误类型 `['ClientError','ServerError','DeviceError']` |
| message | *String | 错误信息                                     |
| topic   | String  | 相关 Topic                                 |

