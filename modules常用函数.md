## 说明

**本文档只对modules包内常用的一些函数进行说明**

##### 配置
- 根据配置名称获取配置值，配置说明可查看[wiki](https://github.com/TISUnion/most-simple-mcd/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)
```golang
func GetConfVal(confKey string) string {}
```

- 新增一个配置类型，level值为0-4，定义在constant包中[const.go](https://github.com/TISUnion/most-simple-mcd/blob/master/constant/const.go)中；description的内容会展示在管理后台的配置管理中；IsAlterable表示是否允许在管理后台中修改
```golang
func RegisterConfig(confKey, ConfVal, description string, level int, IsAlterable bool) {}
```

##### 数据库

- 设置一组键值对
```golang
func SetFromDatabase(key string, value string) {}
```

- 设置一组键值对，并设置过期时间
```golang
func SetWiteTTLFromDatabase(key string, value string, t time.Duration) {}
```

- 根据键或者值
```golang
func GetFromDatabase(key string) string {}
```

##### id生成
- 生成全局唯一id
```golang
func GetIncreateId() int {}
```

##### 定时任务
- 创建一个定时任务，interval为执行间隔，具体可以参考[CRON Expression Format](https://godoc.org/github.com/robfig/cron#hdr-CRON_Expression_Format)以及[Predefined schedules](https://godoc.org/github.com/robfig/cron#hdr-Predefined_schedules)，在constant包中[const.go](https://github.com/TISUnion/most-simple-mcd/blob/master/constant/const.go)中已经定义了一些间隔常量，可以作为参考例子；handle为定时任务执行的任务函数；isStart表示定时任务是否立即启动；**注意：有名称相同的定时任务，新创建的会覆盖旧的！**
```golang
func RegisterJob(name string, interval string, handle func(), isStart bool) error {}
```
- 获取定时任务管理器
```golang
func GetJobContainerInstance() container.JobContainer {}
```
定时管理器提供以下方法：
 - 创建一个定时任务，注意：并不启动，参数含义和上方RegisterJob相同
```golang
func (*JobContainer) RegisterJob(name string, interval string, handle func()) {}
```
 - 判断是否存在一种定时任务
```golang
func (*JobContainer) HasJob(name string) bool {}
```
 - 启动一个定时任务，已启动的不会重复启动
```golang
func (*JobContainer) StartJob(name string) error {}
```
 - 启动多个定时任务, 返回的map，键为任务名称，值为执行结果
```golang
func (*JobContainer) StartJobs(names ...string) map[string]error {}
```
 - 启动所有定时任务
```golang
func (*JobContainer) StartAll() map[string]error {}
```
 - 停止一个定时任务，已停止的任务不会重复停止
```golang
func (*JobContainer) StopJob(name string) {}
```
 - 停止多个定时任务
```golang
func (*JobContainer) StopJobs(names ...string) {}
```

##### 日志
- 写入默认日志,日志路径为工作区间下的logs文件夹内的default内，第一个参数为要写的日志内容；第二个参数为日志等级（可选，默认info），日志等级常量定义在[const.go](https://github.com/TISUnion/most-simple-mcd/blob/master/constant/const.go)中
```golang
func WriteLogToDefault(params ...string) {}
```
- 向多个日志内写入内容，第一个参数为写入日志信息；第二个参数为写入日志等级；第三个参数为要写入的日志名称
```golang
func WriteLogToChannels(msg string, level string, channels []string) {}
```
- 创建一个日志实例，第一个参数为日志名称；第二个参数为写入日志等级，不传为info；第三个参数为日志路径，不传默认在log文件夹下
```golang
func AddLog(name string, params ...string) _interface.Log {}
```
日志对象提供以下方法：
 - 写入日志
```golang
func (*Log) WriteLog(logMsg *_interface.LogMsgType){}
```
 - 修改日志拦截等级, 日志等级常量定义在[const.go](https://github.com/TISUnion/most-simple-mcd/blob/master/constant/const.go)中, 如果写入的等级比拦截等级低，就会忽略，不会被写入
```golang
func (*Log) SetLogLevel(level string) {}
```
 - 压缩日志，传空字符串就表是压缩在日志所在文件夹内
```golang
func (*Log) CompressLogs(path string) error {}
```

##### 服务端管理器
- 获取服务端管理器
```golang
func GetMinecraftServerContainerInstance() container.MinecraftContainer {}
```
服务端管理器提供以下方法：
 - 根据id获取服务端实例，**注意：这里的id不一定需要完整传入，在保证唯一的情况下，可以省略尾部若干字符，建议能完整传入就完整传入。**
```golang
func (*MinecraftServerContainer) GetServerById(id string) (server.MinecraftServer, error) {}
```
 - 根据id开启服务端
```golang
func (*MinecraftServerContainer) StartById(id string) error {}
```
 - 启动所有服务端
```golang
func (*MinecraftServerContainer) StartAll() error {}
```
 - 根据id停止服务端
```golang
func (*MinecraftServerContainer) StopById(id string) error {}
```
 - 根据id重启服务端
```golang
func (*MinecraftServerContainer) RestartById(id string) error {}
```
 - 获取所有服务端配置
```golang
func (*MinecraftServerContainer) GetAllServerConf() []*json_struct.ServerConf {}
```
 - 添加服务端，config为提供的服务端参数对象；isSave为是否保存到数据库中
```golang
func (*MinecraftServerContainer) AddServer(config *json_struct.ServerConf, isSave bool) {}
```
 - 生成服务端参数对象，filePath为服务端jar文件路径
```golang
func (*MinecraftServerContainer) HandleMcFile(filePath, name string, port, memory int) *json_struct.ServerConf {}
```
 - 关闭所有mc服务器
```golang
func (*MinecraftServerContainer) StopAll() error {}
```
 - 所有服务端配置保存到数据库中
```golang
func (*MinecraftServerContainer) SaveToDb() {}
```
 - 注册所有服务端关闭回调, 回调函数会传入服务端id
```golang
func (*MinecraftServerContainer) RegisterAllServerCloseCallback(func(string)) {}
```
 - 注册所有服务端开启回调, 回调函数会传入服务端id
```golang
func (*MinecraftServerContainer) RegisterAllServerOpenCallback(func(string)) {}
```
 - 注册所有服务端保存回调, 回调函数会传入服务端id
```golang
func (*MinecraftServerContainer) RegisterAllServerSaveCallback(func(string)) {}
```

##### 服务端实例
从服务端管理器获取单个服务端实例后，服务端实例可以调用以下方法
- 执行命令，传入的为完整的mc命令，**注意：最后不需要加换行**
```golang
func (*MinecraftServer) Command(string) error {}
```
- 执行命令，第一个参数为命令，之后的为命令参数
```golang
func (*MinecraftServer) RunCommand(string, ...string) error {}
```
- 执行tellraw命令，第一参数为发送对象，第二个参数若为string，自动封装成json，为utils.TellrowMessage 则调用json方法，其他，自动转为json字符串
```golang
func (*MinecraftServer) TellrawCommand(string, interface{}) error {}
```
- 执行tell命令，第一个参数为发送对象，第二个参数为发送内容
```golang
func (*MinecraftServer) TellCommand(string, string) error {}
```
- 执行say命令，参数为发送内容
```golang
func (*MinecraftServer) SayCommand(string) error{}
```
- 修改内存使用阈值（单位M）
```golang
func (*MinecraftServer) SetMemory(int) {}
```
- 修改服务器名称
```golang
func (*MinecraftServer) Rename(string) {}
```
- 获取当前服务端uuid
```golang
func (*MinecraftServer) GetServerEntryId() string {}
```
- 获取服务配置
```golang
func (*MinecraftServer) GetServerConf() *json_struct.ServerConf {}
```
- 修改服务配置
```golang
func (*MinecraftServer) SetServerConf(*json_struct.ServerConf) {}
```
- 获取插件配置
```golang
func (*MinecraftServer) GetPluginsInfo()[]*json_struct.PluginInfo {}
```
- 写入服务端的日志，第一个参数为日志内容， 第二个参数为日志等级
```golang
func (*MinecraftServer) WriteLog(string, string) {}
```
- 注册服务端关闭回调, 回调传入服务端id
```golang
func (*MinecraftServer) RegisterCloseCallback(func(string)) {}
```
- 注册服务端开启回调, 回调传入服务端id
```golang
func (*MinecraftServer) RegisterOpenCallback(func(string)) {}
```
- 注册服务端保存回调, 回调传入服务端id
```golang
func (*MinecraftServer) RegisterSaveCallback(func(string)) {}
```