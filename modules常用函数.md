## modules说明

**本文档只对modules包内常用的一些函数进行说明**

根据配置名称获取配置值，配置说明可查看[wiki](https://github.com/TISUnion/most-simple-mcd/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)
```golang
func GetConfVal(confKey string) string {}
```

新增一个配置类型，level值为0-4，定义在constant包中[const.go](https://github.com/TISUnion/most-simple-mcd/blob/master/constant/const.go)中；description的内容会展示在管理后台的配置管理中；IsAlterable表示是否允许在管理后台中修改
```golang
func RegisterConfig(confKey, ConfVal, description string, level int, IsAlterable bool) {}
```